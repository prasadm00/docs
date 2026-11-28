# NGA alerts and push notifications — a practical flow guide

**Primary entry point:** `lambda/iot2-nga-iot-alert-processor.ts`  
**Source:** code pasted in this conversation, reviewed 1 November 2026  
**Purpose:** explain the behavior, decisions, data, failure paths and operational checks without repeatedly tracing the source.

> **The central idea:** an incoming alert can create three different outcomes: a stored alert, a realtime AppSync event, and a request for mobile push. Those outcomes are separate. A stored alert does not prove a push was queued; a queued push does not prove a phone displayed it.

## Contents

1. [Scope and the most important findings](#1-scope-and-the-most-important-findings)
2. [Big picture and terminology](#2-big-picture-and-terminology)
3. [Infrastructure and trigger](#3-infrastructure-and-trigger)
4. [Main handler, step by step](#4-main-handler-step-by-step)
5. [Input validation and alert storage](#5-input-validation-and-alert-storage)
6. [Realtime publication through AppSync](#6-realtime-publication-through-appsync)
7. [Push eligibility and enrichment](#7-push-eligibility-and-enrichment)
8. [How Pro recipients are selected](#8-how-pro-recipients-are-selected)
9. [Working-hours rules](#9-working-hours-rules)
10. [Throttling, first notifications and buffering](#10-throttling-first-notifications-and-buffering)
11. [Exact SQS payload and handoff](#11-exact-sqs-payload-and-handoff)
12. [Worked scenarios](#12-worked-scenarios)
13. [Failures, retries and duplicates](#13-failures-retries-and-duplicates)
14. [Data stores, configuration and permissions](#14-data-stores-configuration-and-permissions)
15. [Troubleshooting playbook](#15-troubleshooting-playbook)
16. [Review findings and focused tests](#16-review-findings-and-focused-tests)
17. [Function reference](#17-function-reference)
18. [Interview explanations and revision](#18-interview-explanations-and-revision)
19. [What completes the consumer documentation](#19-what-completes-the-consumer-documentation)
20. [Evidence and service references](#20-evidence-and-service-references)

---

## 1. Scope and the most important findings

The supplied material contains the alert infrastructure stack, the NGA Kinesis handler, its alert/push helpers, SQL user lookup and AppSync sender. Several functions are pasted twice; this document treats matching copies as one implementation. Escaped characters and formatting artifacts are treated as paste formatting, not intentional TypeScript syntax.

**The current push-consumer implementation is not included.** The verified path ends at an SQS `SendMessage` call or a DynamoDB buffer write. Endpoint registration, consumer validation, final preferences, SNS/FCM/APNs delivery and buffer release cannot be established from these snippets. Earlier documentation or comments are not substituted for the missing current implementation.

### Read these before relying on comments or logs

| What might be assumed | What the pasted implementation actually does |
|---|---|
| The first push waits five minutes | Computes a default 300-second delay, but the `DelaySeconds` field in `SendMessageCommand` is commented out. This code does not apply a per-message delay. The queue could have a separate default delay; its definition is missing. |
| “Registered users” passed preferences and mobile registration checks | Returns SQL site users with non-null `pro_user_id`. The shown path does not call `isUserRegisteredForAlert` or check mobile endpoint registration. |
| Buffered alerts automatically send next morning | Writes a `PENDING` row. No worker that reads/releases that row is supplied. |
| `SENT` means delivered to the phone | Normally means the enqueue helper returned and a bookkeeping row was written. With a missing queue URL, it can even be recorded without an enqueue. |
| A duplicate stored alert will not generate another notification | Only the duplicate DynamoDB put is skipped. AppSync and push processing continue. |
| “Published to AppSync” proves success | The HTTP helper catches errors internally and does not check HTTP status or GraphQL `errors`. Its caller can log success despite rejection/failure. |
| Working hours use the current time | They use the alert's timestamp. Throttling uses the current processing time. |
| The throttle is per site or per equipment | The query is keyed only by Pro user ID. Different sites/devices share that user's recent-history window. |
| The configured Lambda DLQ catches exhausted Kinesis records | The function has a DLQ, but the shown Kinesis event source has no `onFailure` destination. These are different mechanisms. [AWS references](#20-evidence-and-service-references) explain the distinction. |

**Reading rule:** statements about the supplied functions describe observed behavior. Risks describe possible consequences, not confirmed production incidents. Proposed fixes are explicitly labeled recommendations.

## 2. Big picture and terminology

Think of an alert-processing office:

- **Alert storage** is the incident register: “This happened.”
- **AppSync** is a live announcement to connected applications.
- **Push preparation** decides whether to request a phone notification.
- **SQS** is the handoff tray for a separate delivery worker.
- **The buffer table** is a pending-work register and recent-notification history.

The register, announcement and handoff tray do not update atomically. One can succeed while another fails.

```mermaid
flowchart TD
  K["Kinesis alert batch"] --> L["NGA alert processor"]
  L --> D["DynamoDB alert record"]
  L --> A["AppSync mutation"]
  L --> E{"Push eligible?"}
  E -->|"No"| X["Finish without push"]
  E -->|"Yes"| R{"Pro per-user route?"}
  R -->|"No"| Q["Push SQS queue"]
  R -->|"Yes"| U["SQL users and per-user decisions"]
  U -->|"Send"| Q
  U -->|"Outside hours"| B["PENDING buffer record"]
  U -->|"Throttled"| T["Skip this push"]
  Q -.-> C["Consumer and mobile delivery: not supplied"]
  B -.-> W["Buffer release worker: not supplied"]
```

The three branches above describe responsibilities. The actual handler performs storage, AppSync and push preparation **in that order**, not in parallel.

| Term | Meaning in this flow |
|---|---|
| Alert | The original event, with `alertId`, device identity, timestamp and payload |
| Push-eligible | The code/equipment combination passes `isNgaPushEligible` |
| Pro route | An eligible alert code also passes `isNgaProPushAlertCode` |
| Recipient | In the Pro route, the SQL row's `proUserId` |
| Working hours | A user's configured days/time range, evaluated in the site's timezone |
| Throttled | Skipped because a recent history record exists for that user |
| Buffered | Saved as `PENDING`; no immediate enqueue is performed |
| Enqueued | SQS accepted a notification request; downstream result is separate |
| Realtime event | The AppSync publication, independent of push delivery |

**Memory aid:** **Store → announce → decide → hand off.** Each step needs its own evidence.

## 3. Infrastructure and trigger

### Main NGA Lambda

| Setting | Supplied value | Practical meaning |
|---|---|---|
| Entry point | `lambda/iot2-nga-iot-alert-processor.ts` | The handler documented here |
| Export | `handler` | Lambda entry function |
| Runtime | Node.js 22 | Configured Lambda runtime |
| Memory | 512 MB | Capacity setting, not measured performance |
| Timeout | 30 seconds | Entire invocation must complete within this limit |
| Network | Imported VPC, specified security group, private subnets with egress | SQL and outbound AWS/API connectivity must work |
| Bundle | Minified, source maps enabled, no external modules specified | Dependencies are bundled according to build configuration |
| Stream start | `LATEST` | A newly created mapping starts from recent records rather than replaying the full retained history |
| Maximum batch size | 100 | One invocation can contain multiple records |
| Batch window | Up to 2 seconds | Polling may collect records before invocation |
| Retry attempts | 3 | Configured stream failure retry limit |
| Partial failures | Enabled | Handler reports failed record sequence numbers |
| Bisect on failure | Enabled | Stream error handling can split retry work |

Records are processed sequentially inside the invocation. Pro users for each record are also processed sequentially. A batch with many records and recipients can consume the timeout through accumulated network waits. No throughput measurement is provided.

### Other functions in the same stack

| Function | Trigger shown | Relationship to this guide |
|---|---|---|
| NGA alert processor | Main Kinesis stream | Primary scope |
| Orion alert processor | Separate Orion Kinesis stream | Shares role/DLQ and some settings; handler body not supplied |
| Alert counter handler | Alerts-table DynamoDB stream, batch 50, three retries | Counter behavior cannot be derived from the stack alone |
| Robot alert processor | IoT and Scheduler invocation permissions; comments describe direct rules and delayed robot checks | Separate path; not the NGA Pro buffer-release worker |

The robot comments about a 200-minute schedule do **not** establish a scheduler for NGA `PENDING` push records. The two features must not be conflated.

### DLQ distinction

The stack creates a 14-day-retention SQS queue, retained outside `dev`, and assigns it as the Lambda function's `deadLetterQueue`. The NGA stream mapping does not show an event-source `onFailure` destination. For Kinesis, inspect/configure that event-source destination explicitly before expecting exhausted stream failures to appear in the DLQ. The function DLQ configuration alone does not establish that behavior.

## 4. Main handler, step by step

For every record in `event.Records ?? []`:

1. Choose a record identifier: Kinesis sequence number, else `eventID`, else `"unknown"`.
2. Require non-empty `kinesis.data`.
3. Base64-decode the data, convert UTF-8 text and parse JSON.
4. Validate the minimum alert fields.
5. Attempt the conditional DynamoDB insert.
6. If the item already exists, skip only that put and continue. For another database error, fail the record.
7. Attempt AppSync publication. The handler treats thrown publication errors as non-fatal.
8. Resolve alert code and equipment type; check push eligibility.
9. If eligible, assign the mapped category/subcategory and prepare/enrich the event.
10. Choose Pro per-user handling or direct SQS handling.
11. Catch push-stage errors as non-fatal, subject to the boundaries described below.
12. If an exception reaches the outer record catch, append the record identifier to `batchItemFailures`.
13. Continue with later records, then return the failure list.

```mermaid
flowchart TD
  S["Next Kinesis record"] --> V["Decode and validate"]
  V --> P["Conditional alert put"]
  P -->|"Inserted"| A["Attempt AppSync"]
  P -->|"Duplicate"| A
  P -->|"Other error"| F["Report record failure"]
  V -->|"Error"| F
  A --> E{"Push eligible?"}
  E -->|"No"| N["Next record"]
  E -->|"Yes"| H["Assign category and enrich"]
  H --> R{"Pro alert code?"}
  R -->|"Yes"| U["Per-user decisions"]
  R -->|"No"| Q["Direct SQS send"]
  U --> N
  Q --> N
  F --> N
```

AppSync and push helper failures are mostly swallowed at their respective boundaries. The diagram's ordinary continuation does not mean every side effect succeeded.

### A subtle catch boundary

`const params = (evt.payload.parameters ??= {})` is outside the push-send `try/catch`. Validation only requires payload to be non-null. An eligible event with a primitive payload can fail when assigning `parameters`, after storage/AppSync have already been attempted. That exception reaches the **outer** catch and reports a record failure. “Push errors are non-fatal” is therefore not a statement about every line after the push-eligibility check.

### Missing event records

An event with no `Records` becomes an empty batch and returns `{ "batchItemFailures": [] }`. That is not evidence that a valid Kinesis event was processed.

## 5. Input validation and alert storage

### Required input

| Field | Actual validation | Not guaranteed by that validation |
|---|---|---|
| `deviceType` | Non-empty trimmed string test | A known device family; the value itself is not normalized |
| `deviceId` | Non-empty string | A provisioned Thing or authorized device |
| `alertId` | Non-empty string | UUID format or globally unique identity |
| `timestamp` | Finite number greater than zero | Integer milliseconds, plausible date, or even a value within JavaScript Date range |
| `payload` | Exists and is not null | Object shape, nested parameter types or a valid alert code |
| `payload.alertCode` | Warning if missing on an object payload | Required status; processing is not rejected just for this warning |
| `siteId`, `spaceId` | Not required here | A complete AppSync or push audience |

The timestamp validator's name says epoch milliseconds, but a positive seconds value can pass it. The rest of the code then treats it as milliseconds, producing wrong dates, expiry and working-hours decisions.

### Example incoming alert

The identifiers below are fictional. `A001` is shown because its category mapping is supplied; its inclusion in the omitted eligibility set still needs confirmation.

```json
{
  "deviceType": "nga",
  "deviceId": "CTRL-DEMO-001",
  "alertId": "alert-demo-001",
  "timestamp": 1793613600000,
  "siteId": "site-demo-uuid",
  "dataModelVersion": 39,
  "payload": {
    "alertCode": "A001",
    "equipmentType": "gasHeater",
    "parameters": {
      "space": "Spa"
    }
  }
}
```

This example timestamp is **2 November 2026, 10:00 UTC**. A Kinesis record carries the base64 encoding of this JSON text in `record.kinesis.data`, not this object directly at the handler's top level.

### Alert table key and item

Partition key: `deviceId`.

Sort key: `timestampAlertId`, constructed as:

```text
TS#1793613600000#ALERT#alert-demo-001
```

The timestamp text is padded to at least 13 characters; it is not truncated to 13. The validator does not enforce the intended timestamp range or width.

| Stored field | Value/source |
|---|---|
| `timestamp` | Original milliseconds |
| `alertId`, `deviceType`, `context` | Input event |
| `siteId`, `spaceId` | Input values or null |
| `dataModelVersion` | Input or 1 via nullish fallback |
| `payload` | Original payload at write time |
| `isRead` | false |
| `createdAt` | ISO datetime from original timestamp |
| `expiresAt` | Epoch seconds: floor(timestamp / 1000 + TTL days × 86400) |
| `alertCode` | Truthy top-level code, else truthy nested code |
| `category`, `subCategory` | Stored only if already truthy on input |

Default TTL interval is 14 days. The code writes an expiry attribute; actual automatic deletion also requires table TTL configuration, which is not included. Alert expiry is based on **event time**; buffer expiry is based on **processing time**.

### What the condition deduplicates

```text
attribute_not_exists(deviceId) AND attribute_not_exists(timestampAlertId)
```

The condition prevents replacing an item at the same composite key. It does not prevent all alerts for that device, and it does not deduplicate an `alertId` sent with a different timestamp.

A duplicate exception is explicitly handled and processing continues. Consequently:

- Same device + same timestamp + same alert ID: no second alert insert, but another publication/push attempt is possible.
- Same alert ID + changed timestamp: a different key, so another alert row can be stored.
- Same key + modified payload: original stored payload remains, but the replayed event's payload can still be published downstream.

## 6. Realtime publication through AppSync

AppSync publication occurs **before** category assignment and push enrichment.

```mermaid
sequenceDiagram
  participant H as Alert handler
  participant D as Alert table
  participant P as AppSync helper
  participant A as AppSync API
  participant Q as Push preparation
  H->>D: Conditional put of original event
  D-->>H: Inserted or duplicate
  H->>P: Publish original event fields
  P->>A: Signed postAlertEvent mutation
  A-->>P: HTTP response and GraphQL body
  P-->>H: Returns even after caught errors
  H->>Q: Add category and enrich for push
```

### AppSync input conversions

| Input concept | AppSync representation |
|---|---|
| Millisecond timestamp | `Math.floor(evt.timestamp / 1000)` seconds |
| Payload object | AWSJSON string |
| Created datetime | ISO string |
| Missing site/space/context | null |
| Data-model version | Input or 1 |
| Expiry | Epoch seconds |
| Read state | false |

`toAwsJsonString` preserves a string that is already valid JSON, JSON-encodes an ordinary string, and JSON-encodes other values. Therefore the GraphQL variable's `payload` is serialized JSON, not the original JavaScript object.

The HTTP helper builds the `postAlertEvent(input: AlertEventInput!)` mutation and signs the HTTP request with AWS Signature Version 4 using default credentials, service `appsync` and the supplied region. The selected mutation fields include device/alert IDs, context, dates, site/space and payload. Category/subcategory are not included in the shown mutation input builder.

### Skip and failure behavior

- Empty `APPSYNC_URL`: warn and return.
- Empty region: warn and return.
- Missing site ID: warn but still attempt publication.
- Network/signing/JSON-read errors inside the helper's `try`: caught and logged, not rethrown.
- HTTP response with a GraphQL error body: no explicit rejection check.
- Malformed URL: `new URL(...)` is outside the helper's `try`; it can escape to the handler's non-fatal AppSync catch.

**Operational consequence:** a success-looking log is weaker evidence than a verified GraphQL response and subscriber receipt.

### Why the alert row and push payload can differ

At the first write and AppSync call, the original event may have no `spaceId`, mapped category or temperature. Those fields are assigned later, only to the in-memory event used for push. There is no second alert-table update shown. Do not expect the stored alert to automatically acquire push enrichment.

## 7. Push eligibility and enrichment

### Eligibility is a separate decision from category mapping

The helper trims and uppercases its input code for the decision:

1. Non-string alert code → false.
2. Normalized `GEN001` → call `isNgaGen001EquipmentEligible(equipmentType)`.
3. Any other code → membership in `NGA_PUSH_ALERT_CODE_SET`.

The full membership sets and the equipment-eligibility helper are absent. It is not possible to list every supported alert/equipment pair from this paste.

| Mapping explicitly provided | Category enum | Subcategory enum |
|---|---|---|
| `A001` | `AlertCategory.SITE_ACTIVITY` | `AlertSubCategory.SITE_UPDATES` |
| `GEN001` | `AlertCategory.CRITICAL_ALERTS` | `AlertSubCategory.EQUIPMENT_ERRORS` |

The **serialized enum values** are not shown. Names above are source symbols, not guaranteed literal values in SQS JSON. An eligible code with no category mapping logs a warning and can continue with undefined or preexisting category fields.

### Code selection and normalization mismatch

The handler selects `evt.alertCode ?? evt.payload?.alertCode`. A top-level empty string wins over a valid nested code because `??` only falls back on null/undefined. The storage helper instead uses truthiness for code fallback. This can yield a stored nested code but a failed eligibility decision.

Also, the handler's `isGen001` uses exact equality with `"GEN001"`. Eligibility and category helpers normalize, but the special enrichment branch does not. For example, `" gen001 "` may pass eligibility and mapping while taking the **non-GEN001 enrichment branch**. The outgoing event type is not normalized either.

### GEN001 branch

For exact `GEN001`, the handler:

- Sets `evt.spaceId` and `evt.spaceName` to empty strings.
- Sets `parameters.space` and `parameters.siteAddress` to empty strings.
- Sets parameter site name and site ID from the event or empty strings.
- Skips site/space lookup and temperature enrichment.

These are assignments, not nullish defaults: existing space-related values can be overwritten. The notification builder later omits a top-level `spaceName` if neither candidate is non-empty. Whether the consumer accepts that shape must be checked in its actual validator.

### Other eligible alerts: site and space

```mermaid
flowchart TD
  E["Eligible non-GEN001 alert"] --> V{"Space name and site ID present?"}
  V -->|"No"| F["Log enrichment failure; retain available data"]
  V -->|"Yes"| D["Query current-state spaces for device"]
  D --> M{"Exact displayName match with spaceId?"}
  M -->|"No"| F
  M -->|"Yes"| R["Query SQL site by site UUID"]
  R -->|"Query error"| F
  R -->|"Success, including no row"| S["Assign space UUID and available site details"]
  S --> T["Try latest water temperature"]
  T --> P["Continue to push routing"]
  F --> P
```

The current-state query uses partition `id = deviceId` and key prefix `nga#spaces#`. For each returned item, its payload is parsed if it is a JSON string. Invalid JSON entries are skipped.

The first payload whose `displayName === spaceName` is selected. Matching is exact and case-sensitive. A missing `payload.spaceId` is an error. Duplicate display names are ambiguous: the first matching returned item wins. No pagination loop is shown.

The SQL query is parameterized:

```sql
SELECT site_id AS siteId,
       site_name AS siteName,
       site_address1 AS siteAddress
FROM site
WHERE site_uuid = ?
LIMIT 1;
```

Its parameter is the incoming site UUID, not the device ID. The helper does not independently prove that this device belongs to that site. That relationship must be validated upstream or separately.

A SQL exception causes enrichment to fail; the connection is released in `finally` after acquisition. No SQL row is a warning, not an exception: the helper returns empty site details alongside the supplied UUID and resolved space.

### Two meanings of siteId

| Location | Meaning after enrichment |
|---|---|
| `evt.siteId` and notification top-level `siteId` | Site UUID |
| `parameters.siteId` filled from SQL | Numeric SQL site ID |
| `spaceId` | Space UUID |
| SQL recipient query input | Site UUID |

Do not interchange the numeric ID and UUID. Nested parameter values can differ from the top-level routing identifier.

Most enrichment uses `??=`. It fills only null/undefined, not empty strings. An existing empty parameter can therefore block a useful database-derived value. By contrast, `buildNotificationEvent` uses a non-empty-string fallback for site/space names.

### Latest temperature

1. Query telemetry using device partition and prefix `EquipmentData#watertempSensor#`.
2. Parse each payload, skipping invalid JSON.
3. Retain payloads with exactly matching `spaceId`.
4. Sort those payloads by descending `timestamp`, using zero when missing/falsy.
5. Use the first payload's `value` and `unit`.
6. Return a string temperature with one decimal place and a display unit.

No pagination, maximum reading age, sensor-quality filter, explicit `currentTemperature` suffix filter or finite numeric-value check is shown. “Latest” means latest among matching items in the retrieved page, not a proven fresh physical measurement.

| Raw unit | Calculation | Example |
|---|---|---|
| `deciDegreesC`, also the fallback when unit is falsy | `(value / 10) × 9/5 + 32`; output `F` | 300 → 30°C → `"86.0"`, `"F"` |
| Any other unit | `value / 10`; output `C` | 300 → `"30.0"`, `"C"`, regardless of what the original unit actually meant |

Temperature failure is explicitly tolerated. The event can continue without a reading. Existing non-null temperature/unit parameters are preserved; the query can still run before that nullish-assignment decision.

## 8. How Pro recipients are selected

After eligibility/enrichment, `isNgaProPushAlertCode` checks normalized membership in `NGA_PRO_PUSH_ALERT_CODES`. The set is not supplied. Do not infer the whole Pro-code list from the VSP-disconnect comments.

For a Pro-routed alert, the call chain is:

```mermaid
flowchart TD
  P["processPushNotificationsForUsers"] --> R["resolveRegisteredUsers"]
  R --> S{"Non-empty top-level siteId?"}
  S -->|"No"| Z["Return empty recipient list"]
  S -->|"Yes"| G["getUserPreferencesBySiteId"]
  G --> J["SQL site and site_user JOIN"]
  J --> U["Rows with non-null pro_user_id"]
  U --> T["Use first row timezone or UTC"]
  T --> L["Process each proUserId sequentially"]
```

### Exact recipient query

```sql
SELECT su.site_user_id,
       su.site_id,
       su.user_id,
       su.pro_user_id,
       su.user_role_id,
       s.site_name,
       s.time_zone_id
FROM site_user su
INNER JOIN site s ON su.site_id = s.site_id
WHERE s.site_uuid = ?
  AND su.pro_user_id IS NOT NULL;
```

The parameter is the alert's top-level site UUID. The result is mapped to camel-case fields such as `userId`, `proUserId`, `siteName` and `timeZoneId`.

### What this query proves—and does not prove

It proves that a returned row joins the requested site UUID and has a non-null Pro ID. The shown query does not:

- Check whether the mobile app has registered an SNS endpoint/token.
- Check app-level notification preferences.
- Check site-level enablement or category preferences.
- Deduplicate repeated Pro IDs.
- Exclude empty-string Pro IDs.
- Filter an active/deleted membership flag or specific user role.

Whether such constraints exist in the database or elsewhere is not supplied.

### The misleading preference helper name

`getUserPreferencesBySiteId` currently returns SQL membership rows. It does not read preference documents. `isUserRegisteredForAlert` exists and would require app, site and equipment-error preference booleans to be true, but it is **not called by the shown main recipient path**.

Likewise, comments claiming explicit `evt.userId` takes precedence are stale for `resolveRegisteredUsers`: the actual implementation requires top-level `siteId` and does not use that override.

### User identity differences

| Path | Identity it uses |
|---|---|
| Active `processPushNotificationsForUsers` | `proUserId` for working hours, throttle, buffer and explicit notification `userId` |
| Alternate `resolvePushConfigUserIds` | Maps SQL `userId` instead |
| Alternate `shouldSendPushNotificationNow` | Uses that alternate `userId` list; not called from the shown handler |
| Payload builder | Explicit non-empty user argument, else non-empty `evt.userId` |

This distinction matters if ordinary user IDs and Pro IDs are different namespaces. The active and alternate helpers can read different configuration rows for the same person.

### Timezone lookup is part of the same SQL call

`processPushNotificationsForUsers` takes `registeredUsers[0]?.timeZoneId || "UTC"`. It does not call `getSiteByUuid` or implement a cross-invocation timezone cache. Comments claiming an extra cached lookup after recipient discovery do not match this implementation. The membership SQL query already fetched the timezone—even when it ultimately returns no recipients.

## 9. Working-hours rules

Working-hours config is read from DynamoDB with `Key: { userId: proUserId }` in the active path. The configured window is flat on the item.

```json
{
  "userId": "pro-demo-001",
  "isActive": true,
  "days": ["mon", "tue", "wed", "thu", "fri"],
  "startTime": "09:00",
  "endTime": "17:00"
}
```

The timezone is not stored in this model. It comes from the site's SQL row.

### Decision rules in evaluation order

| Condition | Actual result |
|---|---|
| Config missing or `isActive !== true` | `shouldSend = true`; working-hours gating is bypassed |
| Start/end missing or invalid | Return true before checking days or timezone |
| Valid times, invalid IANA timezone | `Intl.DateTimeFormat` can throw; not treated as UTC fallback |
| Empty/missing day list | Every day is allowed |
| Specified day list does not include event's local day | false |
| Start before end | Current minute must be between both endpoints, inclusive |
| Start after end | Current minute at/after start **or** at/before end |
| Start equals end | All minutes on an allowed day pass |

Named days use the first three lowercased characters. Numeric days map `0 = Sunday` through `6 = Saturday`. Unexpected element types can throw because the helper assumes a string or number.

### Three clocks—keep them separate

| Clock | Used for | Consequence |
|---|---|---|
| Alert time, `evt.timestamp` | Working-hours decision, alert dates/TTL | Delayed/replayed events retain their original working-hours classification |
| Processing time, `Date.now()` | Throttle comparison and buffer timestamps/TTL | Queue delay/backlog changes the time used for rate limiting |
| Consumer/mobile delivery time | Not shown | No recheck at actual delivery is established |

Example: an alert created at 16:59 and processed at 20:00 can pass a 09:00–17:00 window because the decision uses 16:59. It does not imply a phone will be notified during working hours.

### Overnight-window caveat

For `days: ["fri"]`, `startTime: "22:00"`, `endTime: "06:00"`:

- Friday 23:00 passes.
- Saturday 02:00 fails because Saturday is not in `days`.
- Friday 02:00 passes, even though it precedes Friday night's start.

The time range wraps midnight, but the day filter uses the current local calendar day. If the business rule means “Friday's shift continuing into Saturday,” the implementation needs different day ownership logic.

Seconds are discarded during hour/minute extraction. A normal window ending 17:00 includes the entire 17:00 minute. Test midnight formatting in the deployed Node/ICU runtime: `hour12: false` is not an explicit guarantee that the formatted hour is always 00 rather than 24.

**Important distinction:** working-hours config missing/inactive does not bypass throttling. It only makes the working-hours decision true.

## 10. Throttling, first notifications and buffering

```mermaid
flowchart TD
  U["One SQL Pro user"] --> H["Evaluate event-time working hours"]
  H --> T["Query latest buffer history for user"]
  T --> A{"Throttle allows?"}
  A -->|"No"| X["Return throttled; no new record"]
  A -->|"Yes"| W{"Within working hours?"}
  W -->|"No"| B["Write PENDING with complete notification payload"]
  W -->|"Yes"| Q["Call SQS sender"]
  Q --> R["Best-effort SENT history write"]
  R --> S["Return sent result"]
```

### Finding the last notification

The buffer/history query uses:

- Partition key `userId`.
- Descending sort order: `ScanIndexForward: false`.
- `Limit: 1`.
- Projection of `timestamp` only.

The expected sort key is ISO-8601 timestamp text. Query ordering relies on the actual table schema matching that assumption. The parser also accepts a numeric returned timestamp, but that does not establish support for mixed DynamoDB sort-key types.

No filter on status, site, device, alert code or delivery success is applied. Both `PENDING` and `SENT` records can block another notification.

### Exact throttle decision

Default window: **600,000 ms, or 10 minutes**.

Let `elapsed = processingNow - lastRecordedTimestamp`.

| History / elapsed | Allowed? | First? |
|---|---|---|
| No record, or latest timestamp cannot be parsed | Yes | Yes |
| `elapsed < 0` | Yes | No |
| `elapsed = 0` | Yes | No |
| `0 < elapsed < 600000` | No | No |
| `elapsed = 600000` | No | No |
| `elapsed > 600000` | Yes | No |

The comparison is **strictly greater than** 10 minutes, not greater than or equal. Future/equal timestamps intentionally allow rather than throttle. That choice can permit bursts under clock anomalies or same-millisecond processing.

### First-notification semantics

“First” means no usable latest history row was found. It does not reliably mean first ever: table cleanup, TTL expiry, malformed timestamps or missing history can make a returning user appear first again.

The orchestration chooses 300 seconds for first notifications and zero for later allowed ones. The sender clamps a supplied delay to 0–900, then does not include it in the request because this line is commented:

```typescript
// ...(delaySeconds !== undefined ? { DelaySeconds: delaySeconds } : {}),
```

Therefore the returned `delaySeconds: 300` and text “First notification sent with delay” describe an intended option, not an applied SQS message timer. Enabling the field would be a code change; it has not been made by this documentation task.

### Buffer/history item

| Field | Value |
|---|---|
| `userId` | Active path's Pro ID |
| `timestamp` | Processing-time ISO string |
| `deviceId`, `siteId`, `alertId` | Event identity |
| `payload` | Full `buildNotificationEvent` output, including resolved recipient |
| `status` | `PENDING` or `SENT` |
| `expiresAt` | Processing time plus configured TTL days, in seconds |

The conditional put prevents replacing an item at the same user/timestamp key. It is not an event-ID deduplication guard. Two alerts for one user recorded in the same millisecond can collide; repeating the same alert at a different timestamp can create another row.

### Buffering does not preserve every alert

Throttle is evaluated **before** deciding between enqueue and buffer. Outside working hours:

1. An allowed alert creates a `PENDING` row.
2. Another alert for that user within the window is `throttled`.
3. The second alert does not get its own pending notification record.

Both original alert events can still exist in the alert table. The policy loses push requests within the throttle window; it is not an implemented summary/digest or aggregation feature.

### Concurrency and delivery limitations

- History query then send/write is not atomic. Concurrent invocations can both see no recent row and both enqueue.
- The query does not request a strongly consistent read. A recent write may not be observed immediately.
- `SENT` history is written after the send helper returns and is best-effort. If that history write fails, future alerts can bypass the intended throttle.
- Missing queue URL makes the sender return normally. The caller can then record `SENT` and return `action: "sent"` without an SQS message.
- A failure during working-hours read, throttle query, enqueue or `PENDING` write escapes the per-user loop. Later users are not processed. The outer push catch logs it as non-fatal for the Kinesis record.
- A failed `SENT` history write is the exception: it is caught locally and later users continue.

## 11. Exact SQS payload and handoff

### One builder, two destinations

`buildNotificationEvent` is used for both the immediate SQS message and the buffer record's nested payload. This avoids two separate payload-building implementations. The values can still change if the mutable event changes between calls; it is not a transactional consistency guarantee.

| Outgoing field | Source or conversion |
|---|---|
| `eventId` | `evt.alertId` |
| `eventType` | Top-level alertCode if non-null, else nested alertCode; not normalized |
| `category`, `subCategory` | Event values, usually assigned by mapping |
| `deviceId`, `siteId`, `spaceId` | Event values |
| `userId` | First non-empty explicit recipient, else `evt.userId`; omitted if neither |
| `spaceName` | First non-empty `parameters.space`, else `evt.spaceName` |
| `siteName` | First non-empty `parameters.siteName`, else `evt.siteName` |
| `siteAddress` | `parameters.siteAddress ?? ""` |
| `eventTimestamp` | Floor of event milliseconds / 1000; a number |
| `payload` | Spread original payload, with a rebuilt parameters object |
| `payload.parameters.temperature` | Original truthy value, else `""` |
| `payload.parameters.unit` | Original truthy value, else `"F"` |

The builder is not a validator. `undefined` object properties disappear when JSON-serialized, while null and empty strings remain. `firstNonEmpty` tests trimmed length but returns the original value; it does not trim whitespace from the returned string.

Numeric temperature `0` becomes an empty string due to `||`. String `"0"` or `"0.0"` is preserved. The builder does not add equipment type at the top level; it remains inside `payload` if present there. It does not add `sourceService` or `correlationId`.

### Illustrative enriched message

This example shows the transport shape. Category/subcategory placeholders must be replaced with the actual enum values before using it as a fixture. The recipient illustrates the explicit-recipient builder option, not a claim that A001 belongs to the missing Pro set.

```json
{
  "eventId": "alert-demo-001",
  "eventType": "A001",
  "category": "<serialized SITE_ACTIVITY value>",
  "subCategory": "<serialized SITE_UPDATES value>",
  "deviceId": "CTRL-DEMO-001",
  "siteId": "site-demo-uuid",
  "userId": "pro-demo-001",
  "spaceId": "space-demo-uuid",
  "spaceName": "Spa",
  "siteName": "Demo Pool Site",
  "siteAddress": "Demo address",
  "eventTimestamp": 1793613600,
  "payload": {
    "alertCode": "A001",
    "equipmentType": "gasHeater",
    "parameters": {
      "space": "Spa",
      "siteName": "Demo Pool Site",
      "siteAddress": "Demo address",
      "siteId": 42,
      "temperature": "86.0",
      "unit": "F"
    }
  }
}
```

### Exact GEN001 empty-space consequence

With no usable event-level space name, `spaceId` remains `""` but top-level `spaceName` is omitted after serialization. The shape can resemble:

```json
{
  "eventId": "alert-demo-002",
  "eventType": "GEN001",
  "category": "<serialized CRITICAL_ALERTS value>",
  "subCategory": "<serialized EQUIPMENT_ERRORS value>",
  "deviceId": "CTRL-DEMO-001",
  "siteId": "site-demo-uuid",
  "userId": "pro-demo-001",
  "spaceId": "",
  "siteName": "Demo Pool Site",
  "siteAddress": "",
  "eventTimestamp": 1793613600,
  "payload": {
    "alertCode": "GEN001",
    "equipmentType": "<eligible equipment type>",
    "parameters": {
      "space": "",
      "siteName": "Demo Pool Site",
      "siteAddress": "",
      "siteId": "site-demo-uuid",
      "temperature": "",
      "unit": "F"
    }
  }
}
```

The comment saying the consumer requires all fields to be non-empty conflicts with this producer branch. The consumer code is needed to determine whether this is accepted, rejected or specially handled.

### SQS send

The actual call contains `QueueUrl` and `MessageBody: JSON.stringify(notificationEvent)`. No message-specific delay, message attributes, FIFO group ID or deduplication ID is sent in this snippet. The configured queue name has no `.fifo` suffix; its actual resource definition is not supplied here.

If SQS rejects the send, the sender throws and the handler's push catch logs a non-fatal error. If the queue URL is missing/blank, the sender only warns and returns.

### The missing consumer boundary

```mermaid
flowchart TD
  Q["SQS message body: verified producer output"] --> C["Consumer handler: code needed"]
  C --> V["Validate fields and choose recipients"]
  V --> P["Apply final preferences and resolve endpoints"]
  P --> M["Build platform-specific message"]
  M --> S["Push provider request"]
  S --> R{"Delivery attempt outcome"}
  R --> O["Accepted by provider"]
  R --> F["Retry, discard or endpoint cleanup"]
```

Everything after SQS in this diagram is a **documentation checklist**, not a verified implementation. Provider acceptance still would not establish display/read by a human.

## 12. Worked scenarios

These scenarios assume valid input, successful dependencies and an alert/equipment pair in the missing eligibility sets unless a failure is explicitly introduced. They explain current behavior, not desired behavior.

### Scenario A — an eligible direct-route alert

A controller reports that the spa reached its target temperature.

1. Kinesis delivers the encoded event.
2. The alert is inserted with the input site ID and any original space ID.
3. AppSync is attempted using those pre-enrichment fields.
4. Category mapping runs.
5. The named space is resolved from current state; SQL provides site display information; telemetry optionally supplies temperature.
6. The code is assumed not to be in the Pro set, so `sendPushNotification(evt)` is called directly.
7. No working-hours or throttle check occurs in this route.
8. No `SENT` buffer/history record is written by this direct call.
9. The message has an explicit user ID only if one was already on the event. Any later recipient discovery is the consumer's responsibility.

**What you can claim:** a successfully completed SQS request was handed off. **What you cannot claim:** the intended customer was selected or notified by the missing consumer.

### Scenario B — first Pro notification during working hours

Assume the site timezone is UTC, the event occurs Monday at 10:00, the user allows 09:00–17:00, and the history query returns no item.

| Step | Result |
|---|---|
| SQL membership lookup | Returns `pro-demo-001` |
| Working-hours lookup | Active; event is inside the window |
| History lookup | No row |
| Throttle | Allowed, first notification |
| Orchestration option | `delaySeconds = 300` |
| Actual SQS request | No `DelaySeconds` field |
| History | Best-effort `SENT` record at processing time |
| Per-user result | `action: "sent"`, `isFirstNotification: true`, `delaySeconds: 300` |

The result object can report a delay that was not applied. It is also returned to the caller without being comprehensively logged there: the shown handler only checks `results.length === 0`. Do not assume every per-user result appears in logs.

### Scenario C — two sites, one Pro user

- 10:00: an allowed alert for Site A writes history for Pro user P.
- 10:04: an unrelated alert for Site B resolves the same P.
- Its history query uses P alone and finds the 10:00 record.
- The Site B push is throttled; it is neither queued nor buffered by this path.

This may or may not match the product requirement. It is the scope of the current key/query.

### Scenario D — after hours

- At 20:00, an otherwise allowed Pro alert is outside 09:00–17:00.
- The code writes a `PENDING` item with the full notification payload.
- At 20:03, another alert for the same user is throttled and does not create another pending item.
- At 09:00 next day, this supplied code alone does nothing: no timer or release worker has been shown.

Do not document a guaranteed morning delivery without the component that performs it.

### Scenario E — three recipients, middle recipient fails

```mermaid
sequenceDiagram
    participant Handler as Alert Handler
    participant Processor as User Push Processor
    participant Queue as SQS Queue
    participant History as Notification History

    Handler->>Processor: Process users A, B and C

    Processor->>Queue: Enqueue notification for A
    Queue-->>Processor: Success
    Processor->>History: Record A with status SENT
    History-->>Processor: Success

    Processor->>Queue: Enqueue notification for B
    Queue-->>Processor: Send fails

    Note over Processor: Processing stops before user C
    Processor-->>Handler: Error propagates to push catch
    Handler->>Handler: Log non-fatal push failure

    Note over Handler: This push error is not added to batchItemFailures
```

A may receive a push; B's enqueue failed; C was never attempted. The push-stage error by itself does not request a Kinesis retry.

### Scenario F — duplicate after storage succeeds

The same input arrives twice with the same device, timestamp and alert ID.

- First processing stores the alert and attempts notifications.
- Second processing hits the conditional exception and logs “Duplicate event, skipping put.”
- It still attempts AppSync again.
- A direct-route push can be queued again.
- A Pro push might be throttled, but that is time-based user suppression, not reliable event deduplication.

A replay much later can pass throttling and send again. Conversely, a legitimate different alert soon afterward can be throttled. Deduplication and throttling solve different problems.

## 13. Failures, retries and duplicates

### Failure matrix

| Stage / condition | Local behavior | Record added to failure list? | Consequence |
|---|---|---|---|
| Missing Kinesis data | Throw | Yes | No normal alert processing |
| Invalid decoded JSON or required field | Throw | Yes | Deterministically invalid records can consume retry budget |
| Non-duplicate alert put error | Throw | Yes | AppSync/push not reached for that attempt |
| Duplicate alert put | Log and continue | No, solely for duplicate | Downstream work can repeat |
| Missing AppSync URL/region | Warn and return | No | Realtime update skipped |
| AppSync network or response-read error in inner helper | Catch/log | No | Caller may still log published |
| GraphQL `errors` or HTTP error with JSON body | Not checked | No | Rejection may look successful |
| Missing/nonmatching space or SQL enrichment error | Catch/warn | No | Push may lack useful fields |
| Temperature error | Catch/warn | No | Push can continue without temperature |
| Unsafe payload assignment before enrichment try | Outer catch | Yes | Replay can repeat prior store/AppSync side effects |
| Pro user query / config / throttle error | Escapes Pro loop, caught by handler push catch | No | No automatic retry requested for push; later users skipped |
| Pro SQS send error | Same | No | Earlier recipients may already be queued |
| `PENDING` write error | Same | No | Alert exists but pending push may be lost |
| `SENT` history write error | Local catch/warn | No | Queue may contain message, throttle history missing |
| Missing queue URL | Warn/return | No | Can falsely record `SENT` in Pro path |
| Lambda timeout | Invocation ends; no returned failure list | Runtime failure handling | Prior successful side effects can repeat |

A “non-fatal” error means this handler does not deliberately report failure for that error. It does not mean the operation worked or that later stream replay is impossible.

### Kinesis partial failures are checkpoints

The return shape is:

```json
{
  "batchItemFailures": [
    { "itemIdentifier": "12345678901234567890" }
  ]
}
```

The value must be the Kinesis sequence number. The fallback `eventID` or `"unknown"` is useful as a log identifier but is not a safe substitute for a valid stream checkpoint.

With the configured partial-batch mode, Lambda uses the lowest reported failing sequence as the retry checkpoint. Later records can be retried even if this invocation already processed them. With bisection enabled, retry handling splits at the reported sequence. This is why side effects need replay protection. [AWS partial-batch semantics](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-batchfailurereporting.html)

Example: records 101, 102 and 103 are processed. 102 fails; 103 succeeds. The handler reports 102. Work at/after that checkpoint can repeat, including 103's successful notification attempts.

### Three separate reliability problems

| Problem | Current protection | Gap |
|---|---|---|
| Duplicate alert rows | Conditional put for composite alert key | Same ID with changed timestamp is a new key |
| Duplicate delivery attempts | User-level throttle only in Pro route | Not event-specific; can race; direct route has no shown guard |
| Lost handoff after alert storage | Non-fatal catch/log | No durable recovery record for failed enqueue is shown |

**Recommended design options:** define a durable notification intent per event/recipient; use explicit enqueue status and retry ownership; enforce a deliberate atomic throttle policy; make consumer sends idempotent where possible. A transactional outbox or DynamoDB-stream-driven handoff can reduce the database-to-queue failure gap, but neither makes external phone delivery magically exactly once.

## 14. Data stores, configuration and permissions

### Data dependencies

```mermaid
flowchart TD
  P["NGA alert processor"] --> A["Alerts table: incident record"]
  P --> C["Current state: named space lookup"]
  P --> T["Telemetry: optional temperature"]
  P --> S["SQL site and site_user"]
  S --> U["Site UUID, Pro users and timezone"]
  U --> W["Working-hours table: userId"]
  W --> B["Buffer table: userId and timestamp"]
  B --> D{"Per-user outcome"}
  D --> Q["SQS enqueue"]
  D --> N["PENDING write or throttle skip"]
```

| Store | Access pattern | Notes |
|---|---|---|
| Alerts | Put at `deviceId + timestampAlertId` | Preserves original/pre-enrichment event |
| `iot2_device_current_state` default | Query device partition and `nga#spaces#` prefix | Exact display-name selection |
| `iot2_telemetry_data` default | Query device and water-temperature-sensor prefix | Space filtering/sorting in application code |
| `iot2_push_notification_workinghours_config` default | Get `{ userId: proUserId }` | Strict boolean activation |
| `iot2_push_notification_buffer` default | Put user/time item; query latest per user | Shared pending queue state and throttle history |
| SQL `site` | Lookup by UUID | Display metadata and timezone |
| SQL `site_user` joined to `site` | Rows with non-null Pro ID | Membership, not endpoint/preferences proof |
| `IoT2-user-notification-preferences` default | Configured name and scan permission | No read in the supplied active Pro recipient chain |

Table names are defaults or injected settings, not proof of a particular deployed environment.

### Environment settings

| Setting | Source/default | Used for |
|---|---|---|
| `ALERTS_TABLE_NAME` | Required/injected | Alert writes |
| `APPSYNC_URL` | Config endpoint or empty | Realtime publish; empty skips |
| `AWS_REGION` / `REGION` | Runtime/override lookup | AppSync signing |
| `STAGE` | Stack stage | Environment identity |
| `CONFIG_PARAM_NAME` | `/nga/alert-mgmt/{stage}/config` | SSM configuration reference; loading code not supplied |
| `PUSH_NOTIFICATION_QUEUE_URL` | Region/account queue URL composed in stack | SQS handoff |
| `FLUIDRA_DATABASE_SECRET` | Config `secretkey` fallback to `secretKey` | SQL connection dependency |
| Current-state / telemetry table variables | Configured names with defaults | Enrichment |
| Working-hours / buffer table variables | Configured names with defaults | Pro decisions and history |
| `USER_NOTIFICATION_PREFERENCES_TABLE_NAME` | Default/config name | Present but not used by shown membership lookup |
| `TTL_DAYS` | 14 | Alert and buffer expiry computation |
| `PUSH_FIRST_NOTIFICATION_DELAY_SECONDS` | 300 | Calculated first-delay option, currently not sent |
| `PUSH_THROTTLE_WINDOW_MS` | 600000 | Strict elapsed-time threshold |

The stack does not explicitly set the final three override variables, so their defaults apply to this code unless configured elsewhere. `parseInt` is used without finite/range validation; malformed or negative values can produce nonsensical behavior. For example, a NaN throttle threshold makes a positive elapsed comparison fail rather than expressing a valid time policy.

### Permission intent

| Permission group | Purpose in the stack |
|---|---|
| DynamoDB put/update/batch/query/get on alerts | Alert persistence and shared-role needs |
| DynamoDB query on state and telemetry | Enrichment |
| DynamoDB get/put/query on working-hours and buffer | User decisions/history |
| DynamoDB scan on preference table | Granted, but not used by the active shown chain |
| Kinesis read operations | Stream consumption |
| AppSync `GraphQL` on configured API ARN | Signed mutation |
| SQS send to push queue and DLQ | Notification handoff / DLQ permissions |
| Secrets Manager read | Database credentials |
| SSM parameter read | Shared configuration |
| Lambda basic/VPC policies | Logs and network-interface operations |

An IAM grant does not prove that code invokes the corresponding service. The role is shared with Orion, so apparently unused permissions cannot be removed safely without reviewing those paths. Likewise, VPC IAM permission alone does not prove routes, DNS, endpoints, NAT or database security-group rules are correct.

## 15. Troubleshooting playbook

Start with `alertId`, device ID, site UUID, Pro user ID, event timestamp, processing time and Kinesis sequence number. These identifiers join different stages; they are not interchangeable.

### “The alert is visible, but no push arrived”

1. **Confirm storage versus delivery.** A visible alert proves neither eligibility nor SQS handoff.
2. **Check chosen code.** Inspect top-level and nested alertCode, case and whitespace. Top-level empty string can block the nested code.
3. **Check eligibility.** Obtain the actual code/equipment allowlists. A category mapping alone is insufficient.
4. **Check route.** Direct and Pro routes have different recipient/throttle behavior.
5. **For Pro, inspect SQL membership.** Verify site UUID and returned non-null Pro IDs. An empty result skips push.
6. **Inspect working-hours config using the Pro ID.** Convert the alert timestamp into the returned site timezone.
7. **Inspect latest history for that Pro ID.** Include other sites and both statuses. Apply the exact strict-greater-than throttle rule.
8. **Inspect queue configuration and send outcome.** A blank URL can be silently skipped. SQS errors are non-fatal to the alert record.
9. **For buffered output, locate the release worker.** `PENDING` alone does not schedule delivery.
10. **After proven enqueue, move to the consumer.** Its code/logs must establish validation, preferences, endpoints, provider response and retries.

### Symptom-to-cause map

| Symptom | First places to inspect |
|---|---|
| First notification arrives sooner than five minutes | Commented `DelaySeconds`; queue-level default |
| No push after working hours end | PENDING row and missing/failed release mechanism |
| Different site's alert suppressed | Global per-Pro-user history query |
| Existing preference says disabled but producer still queues | Active SQL membership path does not call preference helper |
| Published log but no realtime update | HTTP status / GraphQL errors; site audience; actual subscription contract |
| Repeated push for same alert | Conditional duplicate handling continues; replay and throttle races |
| First user succeeds, later users do not | Uncaught per-user dependency error stops the loop |
| `SENT` row but no queue message | Blank queue URL; missing send telemetry; do not rely on status name |
| Wrong temperature | Raw unit fallback, stale reading, first query page, mismatched timestamp/value type |
| Missing space info | Exact display name, missing `spaceId`, pagination, GEN001 branch, nullish defaults |
| Date near 1970 | Seconds passed where milliseconds expected |
| Throttle unexpectedly allows | No history, bad timestamp, equal/future timestamp, stale read, race |
| Configured weekday appears wrong for overnight shift | Calendar-day filter is evaluated before the wrapping time range |

### Logs available and logs missing

The code logs batch count, validated identity, put success/duplicate, AppSync messages, skip/warning/error paths and some recipient resolution. It does not establish end-to-end delivery tracing. The main handler does not log every returned `UserPushResult`, and `sendPushNotification` does not retain/log the SQS result in the supplied implementation.

Recommended outcome fields are `stage`, `alertId`, `deviceId`, site UUID, Pro ID, reason, source sequence, enqueue message ID and processing timestamp. Avoid copying access tokens, mobile tokens or secrets into logs. The existing AppSync helper logs full variables/payloads; review that against data minimization requirements.

Useful operational signals: stream iterator age, Lambda duration/timeouts, invalid-record count, non-fatal publish/send failures, throttled count, pending age/count and missing recipient count. Consumer queue age and provider failures require the missing downstream components.

## 16. Review findings and focused tests

These are source-based review findings, not confirmed production incidents. No application code was modified.

| Finding | Why it matters | Recommended focused check |
|---|---|---|
| Calculated delay not sent | Actual timing differs from comments/results | Assert first-send command contains `DelaySeconds: 300` once behavior is intentionally fixed |
| Preference helper unused | Producer may queue for users without allowed preferences | Disabled app/site/category fixtures; decide which service owns final gating |
| No shown buffer drain | Pending records may never become messages | Identify worker, trigger, query/index, claim strategy and post-send transition |
| Misleading SENT outcome on blank URL | False success can suppress later alerts | Blank URL must produce an explicit skipped/error outcome, not sent |
| AppSync success unchecked | Failures hidden by success logs | HTTP 403, HTTP 200 with GraphQL errors, malformed response and network failure |
| Per-user failures stop later users | Partial recipient delivery is not recovered | A/B/C recipients with B failing at each dependency |
| Throttle query and side effects not atomic | Concurrent notifications can both pass | Concurrent invocations for same Pro ID with a controlled history store |
| Duplicate alert still publishes | Event replay repeats delivery attempts | Process same key twice; assert separate store/publish/send outcomes |
| Unnormalized GEN001 branch | Similar codes take different enrichment paths | `GEN001`, `gen001`, spaces and conflicting top-level/nested values |
| Primitive payload accepted | Failure can occur after successful earlier effects | String, number, array and malformed parameter payloads |
| UserId versus ProUserId helper drift | Different config partitions can be used | Different ordinary/Pro IDs; assert active and alternate caller intent |
| Working-hours event time vs delivery time | Off-hours delivery can still occur | Delayed processing and buffer release at a different local time |
| Overnight day ownership | Friday shift may not cover Saturday morning | Friday-only 22:00–06:00 before/after midnight |
| Missing pagination/freshness rules | Incomplete or stale enrichment | Relevant space/sensor on second page; very old reading |
| GEN001 empty fields vs consumer comment | Potential contract mismatch | Producer-shaped GEN001 through actual consumer validation |
| No Kinesis onFailure shown | Exhausted records may not reach expected DLQ | Inspect synthesized mapping and failure destination |

### Minimal behavioral test matrix

| Test | Expected result under current code |
|---|---|
| No working config, no history | Working-hours pass; first-send path, without applied per-message delay |
| Active valid window, event outside | PENDING write if throttle allows |
| Invalid times with disallowed day | Working-hours returns true before day filter |
| Equal start/end, allowed day | All-day pass |
| Exactly 10 minutes elapsed | Throttled |
| 10 minutes plus 1 ms | Allowed |
| Last timestamp equal/future | Allowed, not first |
| Recent PENDING history | Throttled just like recent SENT history |
| Missing site ID on Pro route | No recipients returned |
| Duplicate Pro membership rows | No explicit deduplication; later iteration behavior depends on history/read timing |
| SQS failure for user B | Exception exits loop; user C not attempted |
| SENT history write failure | Warn; user loop continues |
| SQL enrichment returns no site row | Helper returns empty display fields; does not throw just for no row |
| Telemetry `deciDegreesC` value 300 | `"86.0"`, `"F"` |
| Telemetry other unit value 300 | `"30.0"`, `"C"` |
| Top-level code empty, nested A001 | Storage can record nested code; eligibility sees empty top-level code |
| Eligible primitive payload | Can fail at parameters assignment after earlier side effects |

These are proposed tests derived from the pasted functions. They are not reported as executed application tests.

### Improvement order

1. Define the shared producer/consumer contract, actual enum values, code lists and ownership of preference checks.
2. Make success truthful: distinguish skipped, buffered, enqueued, provider-accepted and displayed/read if client receipts exist.
3. Resolve the disabled delay and identify/implement the pending-release mechanism.
4. Introduce explicit retry/recovery for failed notification handoffs without blindly replaying all successful recipients.
5. Define atomic throttle/deduplication policy and intended scope: per user, per site, per equipment or per event.
6. Normalize and validate input at one boundary, including units, timestamps, payload structure and identifiers.
7. Add behavioral tests and failure metrics before changing production routing.

## 17. Function reference

| Function | Plain-English responsibility | Important detail |
|---|---|---|
| `handler` | Processes Kinesis records and coordinates all stages | Sequential records; returns partial failures |
| `decodeKinesisJson` | Base64 → UTF-8 → JSON | JSON parse can throw; not a schema validator |
| `validateAlertEvent` | Checks minimum required fields | Payload object shape and timestamp units not enforced |
| `isNonEmptyString` | Checks string with non-whitespace content | Does not transform the value |
| `isValidEpochMillis` | Checks positive finite number | Name promises more than implementation verifies |
| `buildTimestampAlertId` | Builds alert sort key | Timestamp plus alert ID determines duplicate key |
| `computeExpiresAt` | Calculates epoch-second expiry | Source time differs for alerts and buffer rows |
| `isConditionalCheckFailed` | Recognizes duplicate put exception | Name takes precedence over code via nullish fallback |
| `writeToDynamo` | Stores original alert conditionally | Runs before push enrichment |
| `publishToAppSync` | Builds realtime input and calls sender | Skip conditions; millisecond-to-second conversion |
| `toAwsJsonString` | Serializes payload for AWSJSON | Valid JSON strings preserved; ordinary strings encoded |
| `sendAlertNotificationToAppsync` | Signs and sends GraphQL HTTP request | Does not check success; catches many errors |
| `isNgaPushEligible` | Routes supported code/equipment combinations | Full sets/helper not supplied |
| `getNgaAlertCategory` | Maps normalized code to enum pair | A001 and GEN001 mappings supplied |
| `getSiteDetailsByDeviceIdForNga` | Resolves space and site display details | Device spaces plus separate site UUID SQL query |
| `getLatestTemperatureByDeviceId` | Selects matching latest returned sensor payload | Optional enrichment; simplistic unit conversion |
| `isNgaProPushAlertCode` | Selects per-Pro-user route | Membership list missing |
| `resolveSiteId` | Uses non-empty top-level site ID | No payload fallback |
| `resolveRegisteredUsers` | Resolves SQL membership rows | No active preference filtering or explicit event-user override |
| `getUserPreferencesBySiteId` | Delegates to SQL membership lookup | Misleading historical name |
| `getSiteUsersBySiteUuid` | Joins site and site_user | Returns ordinary and Pro IDs plus timezone |
| `getSiteByUuid` | Reads site identity/name/timezone | Present, but not called in shown Pro path |
| `isUserRegisteredForAlert` | Strict app/site/equipment-error preference check | Present but unused in shown active chain |
| `resolvePushConfigUserIds` | Maps returned ordinary user IDs | Alternate path differs from active Pro IDs |
| `getPushWorkingHoursConfig` | Reads one user's window | Key is `userId` |
| `getLocalDateParts` | Gets local weekday and minute | Timezone errors can propagate |
| `normalizeDay` | Normalizes day labels/numbers | Numeric Sunday starts at zero |
| `parseTimeToMinutes` | Parses valid HH:MM | Rejects 24:00 and out-of-range minutes |
| `isMinuteWithinRange` | Checks normal/overnight range | Inclusive bounds; equal endpoints mean all day |
| `isWithinWorkingHours` | Combines valid times, local day and range | Invalid times fail open before day validation |
| `evaluatePushDecisionForUser` | Applies active-config gate | Inactive/missing means hours pass |
| `shouldSendPushNotificationNow` | Evaluates alternate user-ID list concurrently | Not called by shown main handler; does not throttle or send |
| `getLastNotificationTimestamp` | Reads latest user history timestamp | No status/site filter |
| `evaluateThrottle` | Allows first or sufficiently separated history | Strict greater-than; nonpositive elapsed allowed |
| `recordNotificationForUser` | Writes complete payload and status to history | Conditional on processing-time key, not event ID |
| `bufferPushNotification` | Writes PENDING history | No scheduling by itself |
| `processPushNotificationsForUsers` | Runs active sequential per-Pro-user decisions | One uncaught user failure stops later users |
| `buildNotificationEvent` | Creates the shared transport payload | Not validation; undefined fields can vanish |
| `sendPushNotification` | Enqueues JSON to SQS | Blank URL skips; computed delay unused |

## 18. Interview explanations and revision

### A clear two-minute explanation

“Our NGA alert processor consumes batches from Kinesis. For each record it decodes and validates the event, stores the alert conditionally in DynamoDB, and attempts a realtime AppSync update. It then checks whether the alert is eligible for mobile push and enriches applicable alerts with site, space and optional water temperature data.

“For the Pro route, it finds site users through a SQL join, uses each Pro user's working-hours configuration, and checks recent notification history. Allowed alerts go to SQS during working hours or into a pending table outside those hours. Recent alerts can be throttled. Other eligible alerts go directly to SQS.

“The delivery worker is a separate service. Storage, realtime publication and push handoff are independent outcomes. In this snapshot, the first-message delay is calculated but not sent to SQS, preference filtering is not called in the producer's active recipient path, and the pending-release worker is not included. Those details matter when explaining or troubleshooting the actual implementation.”

### Interview questions and grounded answers

**1.
```js
console.log("Hello, Markdown!");
```

```js
console.log("Hello, Markdown!");
```

```bash
npm run dev
```

---

 Why use both AppSync and push?**  
They serve different channels. AppSync publishes realtime application events; the push queue hands off a mobile-notification request to another service. Neither replaces the alert history record.

**2. Why introduce SQS?**  
It separates alert processing from delivery work so the producer need not wait for every mobile-provider operation. However, this producer still needs reliable handling when enqueue itself fails; a queue cannot recover a message that was never successfully handed to it.

**3. Is this system exactly once?**  
No. The alert put has composite-key duplicate protection, but downstream publication continues on duplicate input. Stream replay, non-atomic throttling and consumer behavior can produce repeated attempts.

**4. Are preferences checked before sending?**  
Not in the supplied active producer chain. It resolves SQL Pro memberships. A preference predicate exists but is unused here. Final consumer filtering is unknown until that source is supplied.

**5. What happens outside working hours?**  
If throttling allows, a PENDING row is written with the full transport payload. No release mechanism is present in these snippets, so next-window delivery cannot be promised.

**6. Does the first notification wait five minutes?**  
Not because of the shown per-message option: the request field is commented out. A separate queue delay could apply, but its definition is absent.

**7. What is the difference between deduplication and throttling?**  
Deduplication recognizes the same logical event. Throttling limits frequency, even for different events. This throttle can suppress a new alert and still allow an old duplicate outside its window.

**8. Why can a stored alert and its push have different fields?**  
The handler stores and publishes before enrichment. Later additions are used for push but are not written back to the original alert in this flow.

**9. What would you improve first?**  
Clarify the transport contract and preference ownership, fix misleading enqueue outcomes/delay behavior, establish pending release and recovery, then add race-safe throttle/delivery dedupe according to explicit product requirements.

**10. How would you debug a missing push?**  
Follow the correlation chain: input alert → stored row → eligibility/route → SQL recipient → hours/history decision → SQS acceptance or PENDING row → consumer validation/preferences/endpoints → provider response. Do not stop at a success-looking producer log.

### One-page mental checklist

| Question | Answer to remember |
|---|---|
| What starts the flow? | A Kinesis batch, not a direct mobile API request |
| What happens first? | Decode/validate and conditional alert storage |
| What happens before enrichment? | Alert write and AppSync attempt |
| Who receives Pro push requests? | SQL memberships' Pro IDs, absent later consumer filtering |
| Which time controls hours? | Original event timestamp in site timezone |
| Which time controls throttling? | Processing time compared to latest user history |
| What counts as history? | Latest record regardless of SENT/PENDING or site |
| When is another push allowed? | No usable history, nonpositive elapsed, or elapsed strictly over the window |
| Is first delay applied? | No per-message delay field is sent |
| Does buffering schedule work? | No scheduler/worker is shown |
| Does duplicate storage stop delivery? | No |
| Does SENT prove delivery? | No |
| Where does verified code coverage end? | SQS handoff / buffer write |

### Teach-back and practice

Without reopening the flow, answer:

1. Explain the three outputs—storage, AppSync and push—to a new engineer.
2. Why can Site B's notification be suppressed by Site A's recent alert?
3. What happens at exactly 600,000 ms since the latest history row?
4. Why can a Friday overnight schedule fail on Saturday morning?
5. What happens when the second of three recipients has an SQS failure?
6. Which log messages could claim success without proving the underlying operation?
7. How would you avoid replaying already successful recipients while recovering a failed enqueue?
8. What evidence would you need to assert that a phone actually displayed the notification?

For each answer, identify the trigger, decision, side effect and failure boundary. If you cannot explain one, revisit only its linked section rather than rereading the whole document.

### Review schedule

| When | Exact practice |
|---|---|
| After 10 minutes | Redraw the three-output architecture and explain store versus enqueue versus delivery |
| 1 day | Trace one direct-route and one Pro-route alert from memory |
| 3 days | Solve exact-boundary throttle, overnight-hours and duplicate replay scenarios |
| 7 days | Diagnose missing push with the troubleshooting chain; explain the five misleading success/comment cases |
| 14 days | Design per-recipient recovery and discuss throttle scope tradeoffs |
| 30 days | Give the two-minute explanation, then answer the ten interview questions without notes |
| 90 days | Compare against current code, especially consumer contract, delay field, preferences and pending release |

No understanding score is assigned without evaluating your answers. A useful target is being able to explain an unfamiliar failure scenario and identify what evidence is missing.

## 19. What completes the consumer documentation

The supplied producer coverage is usable now. To finish the actual end-to-end delivery guide, the missing current source needs to establish:

| Needed source | Questions it resolves |
|---|---|
| Push SQS Lambda handler | Required fields, empty GEN001 handling, per-message error classification |
| Push queue/event-source infrastructure | Queue-level delay, visibility timeout, retries, partial failures and DLQ |
| Recipient-selection helpers | Explicit userId priority, direct-route recipient discovery, Pro/customer distinction |
| Preference lookup/evaluation helpers | App, site and category checks; absent-preference defaults |
| Registration/endpoint helpers | Token-to-user mapping, platform/app selection, stale/disabled endpoint cleanup |
| Notification templates/payload builders | Title/body localization, nested parameters, deep links, FCM/APNs formatting |
| SNS/provider sender | Publish request, success checks, partial recipient failure and retry behavior |
| Pending-buffer release worker and trigger | When PENDING is read, claimed, enqueued and marked complete; expired/recovered alert policy |
| Alert constants/enums | Full eligible codes/equipment, Pro code set and serialized category values |
| Upstream IoT rule | Exact MQTT-to-Kinesis topic/event contract and trusted identity fields |
| AppSync schema/subscription resolvers | Audience filters, authorization and consumer field contracts |

A complete delivery guide should also explain whether pending alerts are revalidated for current site membership, preferences, recovered equipment state and current working hours. None of those behaviors should be inferred just because a stored payload is available.

## 20. Evidence and service references

### Code evidence

This document is grounded in the pasted `AlertMgmtLambdaStack`, NGA handler, validation/storage/AppSync helpers, enrichment functions, SQL membership lookup, working-hours/throttle/buffer helpers and notification builder/sender. Function names in the reference table are the source anchors. File/line links are not fabricated because full current files were not attached to this request.

The user-provided stack references other handlers, but their implementation was not supplied. Repeated snippets were consolidated. Comments were compared with executed statements; mismatches are called out throughout.

### AWS references checked for runtime semantics

- [Kinesis partial batch failure reporting](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-batchfailurereporting.html): sequence-number checkpoints, successful-record replay possibility and bisection interaction.
- [Kinesis discarded-record destinations](https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html): event-source mapping failure destination.
- [Lambda asynchronous destinations and dead-letter queues](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html): function-level asynchronous failure mechanisms.
- [SQS message timers](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-timers.html): per-message timer versus queue delay; maximum 15 minutes and FIFO limitations.

### Validation and limits

This is a static documentation review, not a live deployment test. No AWS resource, SQL row, source repository or notification endpoint was changed. No application test suite was executed. Examples use fictional identifiers. Diagrams describe source behavior or are explicitly marked as missing-component checklists. Markdown structure, internal links and JSON examples were checked; Mermaid diagrams are provided as editable source and were not browser-rendered as part of validation.

Use this guide to avoid repeated code tracing, but treat it as a snapshot. When the code changes, update the contract tables and branch/failure descriptions before relying on it for production decisions.
