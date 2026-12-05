# NGA Alerts Flow for GEN001 and A001 — End-to-End Technical Deep Dive

**Entry point:** `lambda/iot2-nga-iot-alert-processor.ts` → `handler`
**Repository:** `platform-nga-alert-management`
**Verified against code on:** 5 Dec 2026 (files read, plus a Jest run of the three related test files)

**Legend used in this document**

| Mark | Meaning |
|---|---|
| ✅ Confirmed | Directly visible in the code or CDK configuration I read |
| 🤔 Inference | My reasoning from the code. Not stated anywhere |
| ❓ Not confirmed from the provided code | Needs a file, system or person outside this repo |

> All IDs, names and values in the examples are made up. No real secrets, account IDs or user data are included.

---

## Table of contents

1. [Purpose and outcome](#1-purpose-and-outcome)
2. [One-minute explanation](#2-one-minute-explanation)
3. [Big-picture architecture](#3-big-picture-architecture)
4. [Important concepts and terminology](#4-important-concepts-and-terminology)
5. [End-to-end flow](#5-end-to-end-flow)
6. [Data and state changes](#6-data-and-state-changes)
7. [Error handling and failure scenarios](#7-error-handling-and-failure-scenarios)
8. [Security and reliability](#8-security-and-reliability)
9. [Observability and testing](#9-observability-and-testing)
10. [Important design decisions and trade-offs](#10-important-design-decisions-and-trade-offs)
11. [Code map](#11-code-map)
12. [Interview questions and answers](#12-interview-questions-and-answers)
13. [Quick revision sheet](#13-quick-revision-sheet)
14. [Accuracy and open questions](#14-accuracy-and-open-questions)

---

## 1. Purpose and outcome

### The problem in plain words

Pool and spa equipment (the "NGA" product line) reports problems as alert messages. The platform has to do three things with every alert:

1. **Keep a record** of it so the app can show an alert history.
2. **Tell open apps right now** so the screen updates live.
3. **For a few important alerts, send a phone push notification.**

This Lambda does all three. This document focuses on the two alert codes that can trigger a push:

| Alert code | What the code tells us | Push path |
|---|---|---|
| `GEN001` | Category `CRITICAL_ALERTS` / sub-category `EQUIPMENT_ERRORS`. Only for 7 equipment types. The code comments call it a "VSP disconnect" style alert ("Pro" alert) | **Per-user flow**: find users, check working hours, throttle, send or buffer |
| `A001` | Category `SITE_ACTIVITY` / sub-category `SITE_UPDATES` | **Direct flow**: enrich with site/space/temperature, send one message to the push queue |

❓ **Not confirmed from the provided code:** the business meaning of `A001` (what physical event it represents). The code only shows its category mapping.

### Who or what starts it

A batch of records arriving on an **Amazon Kinesis Data Stream** (a managed, ordered, temporary log of messages). The stream is fed by **AWS IoT Core rules** that match MQTT topics published by NGA devices. ✅

### What success looks like

For one record, success means:

- The alert exists in the DynamoDB table `iot2_alerts` (or was already there).
- An AppSync publish was attempted (its failure does not fail the record).
- For eligible alerts, a push message was placed on SQS queue `iot2-push-notifications-queue`, or buffered/throttled by rule (GEN001 only).
- The record is **not** returned in `batchItemFailures`.

✅ Important: the push part is *best effort*. A push failure is logged and the record still counts as successful.

---

## 2. One-minute explanation

> "Devices publish alert messages over MQTT. AWS IoT Core rules copy them into a Kinesis stream, partitioned by device ID so each device's alerts stay ordered. A Lambda, `iot2-nga-iot-alert-processor`, reads batches of up to 100 records. For each record it validates the JSON, writes it to DynamoDB with a conditional put so duplicates don't overwrite, and publishes it to AppSync so apps update live. Then it decides about push notifications. Only `A001`, and `GEN001` for seven supported equipment types, are eligible. `A001` is enriched with site, space and latest water temperature, then sent straight to an SQS push queue. `GEN001` goes through a per-user flow. The Lambda looks up the site's users in RDS, checks each user's working hours, throttles to one notification per 10 minutes, and either enqueues the push or buffers it in DynamoDB. The Lambda uses partial batch responses, so only records that failed validation or the DynamoDB write get retried. Push and AppSync problems are deliberately non-fatal."

---

## 3. Big-picture architecture

### Components and responsibilities

| Component | Real name in project | Responsibility |
|---|---|---|
| Device | NGA equipment/controller | Publishes alert JSON on MQTT topics. ❓ Device firmware is outside this repo |
| IoT rule | `EquipmentAlertsRule`, `SystemAlertsRule` (`lib/alert-mgmt-iot-rules-stack.ts`) | Copies matching MQTT messages to Kinesis with partition key `${deviceId}`. Failed rule actions go to SQS rule DLQs |
| Kinesis stream | `iot2-nga-iot-alert-kinesis-ds-<stage>` (`alert-mgmt-kinesis-stack.ts`) | 24 h retention, on-demand mode. Buffer between IoT Core and Lambda |
| Event source mapping | `KinesisEventSource` in `alert-mgmt-lambda-stack.ts` | Batch 100, 2 s window, `LATEST`, `bisectBatchOnError`, `retryAttempts: 3`, `reportBatchItemFailures` |
| Lambda | `iot2-nga-iot-alert-processor-<stage>` | Orchestrates the whole flow. Node.js 22, 512 MB, 30 s timeout, inside a VPC |
| Alert store | DynamoDB `iot2_alerts` (imported, not created, by `alert-mgmt-dynamo-stack.ts`) | Permanent record with 14-day TTL |
| AppSync | GraphQL mutation `postAlertEvent` (`appSync/sendCurrentStatetoAppSync.ts`) | Real-time fan-out to apps. Signed with SigV4 |
| Push eligibility rules | `lib/shared/utils/NgaAlertConfig.ts` | Which alert codes and equipment types may push, and their category |
| Business logic | `lib/shared/utils/alertService.ts` | Write, publish, push, working hours, throttle, buffer |
| Device state | DynamoDB `iot2_device_current_state` | Space name → space UUID lookup (A001) |
| Telemetry | DynamoDB `iot2_telemetry_data` | Latest water temperature (A001) |
| NGA database | RDS MySQL via `services/ngaDbService.ts` | Site name/address, site users (`site`, `site_user` tables), site time zone |
| Working-hours config | DynamoDB `iot2_push_notification_workinghours_config` | Per-user working window (GEN001) |
| Buffer table | DynamoDB `iot2_push_notification_buffer` | Holds `PENDING` (buffered) and `SENT` (throttle log) notifications |
| Push queue | SQS `iot2-push-notifications-queue` | Hand-off to the push consumer. ❓ Consumer is not in this repo |
| Secrets Manager | DB secret (id from env `FLUIDRA_DATABASE_SECRET`) | RDS credentials |

### Diagram 1: components

```mermaid
flowchart LR
    DEV["NGA device"] -->|MQTT alert| RULE["IoT Rule<br/>EquipmentAlertsRule"]
    RULE -->|partition key deviceId| KDS[("Kinesis stream")]
    RULE -. rule error .-> RDLQ[["Rule DLQ (SQS)"]]
    KDS -->|batch 100 / 2s| LAM["Lambda<br/>iot2-nga-iot-alert-processor"]
    LAM -->|1 conditional put| ALERTS[("DynamoDB<br/>iot2_alerts")]
    LAM -->|2 postAlertEvent| APPSYNC["AppSync"]
    LAM -->|3 push decision| PUSH{"A001 or GEN001?"}
    PUSH -->|A001| ENR["Enrich: device state,<br/>RDS, telemetry"]
    ENR --> SQS[["SQS<br/>iot2-push-notifications-queue"]]
    PUSH -->|GEN001| PERUSER["Per-user flow"]
    PERUSER -->|send| SQS
    PERUSER -->|buffer / SENT log| BUF[("DynamoDB<br/>push_notification_buffer")]
    SQS -.-> CONS["Push consumer<br/>(not in this repo)"]
```

### Diagram 2: data sources used for push

```mermaid
flowchart TB
    LAM["Lambda"] --> DS[("iot2_device_current_state<br/>space UUID")]
    LAM --> TD[("iot2_telemetry_data<br/>water temperature")]
    LAM --> RDS[("RDS: site, site_user<br/>names, address, users, time zone")]
    LAM --> WH[("workinghours_config<br/>per-user window")]
    LAM --> BF[("push_notification_buffer<br/>throttle + pending")]
    LAM --> SM["Secrets Manager<br/>DB credentials"]
```

---

## 4. Important concepts and terminology

| Term | Simple meaning |
|---|---|
| **Alert event** (`AlertEvent` type in `alertService.ts`) | The JSON message from the device. Required: `deviceType`, `deviceId`, `alertId`, `timestamp` (epoch milliseconds), `payload`. Optional: `siteId`, `siteName`, `context`, `alertCode`, `userId`, `dataModelVersion` |
| **`alertCode`** | Code such as `GEN001`, `A001`. Read as `evt.alertCode ?? evt.payload?.alertCode` |
| **`equipmentType`** | Read from `evt.payload.equipmentType`. Matters only for GEN001 |
| **Push-eligible** | `isNgaPushEligible(alertCode, equipmentType)` returns true |
| **"Pro" alert code** | Name for codes in `NGA_PRO_PUSH_ALERT_CODES`. Today only `GEN001`. These use the per-user flow |
| **Category / subCategory** | Labels set by `getNgaAlertCategory`: `CRITICAL_ALERTS/EQUIPMENT_ERRORS` (GEN001), `SITE_ACTIVITY/SITE_UPDATES` (A001). Added to the push message |
| **`siteId`** | The site **UUID** from the device message. (Different from the numeric `site_id` in RDS) |
| **Space** | A pool/spa area in a site. A001 carries a display name in `payload.parameters.space`, such as `Spa(1)`. It is mapped to a `spaceId` UUID |
| **`timestampAlertId`** | DynamoDB sort key built by `buildTimestampAlertId`: `TS#<13-digit-millis>#ALERT#<alertId>` |
| **`proUserId`** | The user ID taken from `site_user.pro_user_id`. Used as the recipient and as the key in the working-hours and buffer tables |
| **Working hours** | A user's allowed window: `isActive`, `days[]`, `startTime`, `endTime`. Time zone comes from the site, not from this config |
| **Throttle window** | 10 minutes by default (`PUSH_THROTTLE_WINDOW_MS`). Minimum gap between notifications per user |
| **Buffer table** | `iot2_push_notification_buffer`. Key: `userId` (partition) + `timestamp` (ISO string, sort). Stores `PENDING` and `SENT` rows |
| **`batchItemFailures`** | Lambda's return value that lists only the records to retry (identified by Kinesis sequence number) |
| **TTL** (time to live) | `expiresAt` attribute. DynamoDB deletes items after it. Default 14 days (`TTL_DAYS`) |
| **SQS `DelaySeconds`** | Hides an SQS message for up to 15 min. See the known gap in §7 |
| **SigV4** (Signature Version 4) | AWS request signing. Used when calling AppSync with IAM credentials |

---

## 5. End-to-end flow

### Diagram 3: main successful path (GEN001)

```mermaid
sequenceDiagram
    participant IoT as IoT Rule
    participant K as Kinesis
    participant H as handler
    participant D as DynamoDB iot2_alerts
    participant A as AppSync
    participant R as RDS
    participant W as DynamoDB config/buffer
    participant Q as SQS push queue

    IoT->>K: put record (key = deviceId)
    K->>H: batch of up to 100 records
    H->>H: decode base64 JSON, validateAlertEvent
    H->>D: PutItem (conditional)
    H->>A: postAlertEvent (errors swallowed)
    H->>H: isNgaPushEligible, set category
    H->>R: getSiteUsersBySiteUuid
    loop each proUserId
        H->>W: GetItem working hours
        H->>W: Query last buffer item (throttle)
        H->>Q: SendMessage (userId set)
        H->>W: PutItem status SENT
    end
    H-->>K: { batchItemFailures: [] }
```

### Stage 1. Ingest: device → IoT rule → Kinesis

- **Trigger:** device publishes on a topic matching the filter.
- **Handler:** AWS IoT rule `EquipmentAlertsRule` (and `SystemAlertsRule`) in `alert-mgmt-iot-rules-stack.ts`.
- **Input:** MQTT message. In `config/dev.json` the topic filters are `alert/nga/+/system` and `alert/nga/+/equipment/+/+`. ✅
- **Action:** SQL `SELECT *, deviceId as deviceId FROM '<filter>'`, then write to Kinesis with partition key `${deviceId}`. ✅
- **Failure:** the rule's `errorAction` sends the failed message to an SQS rule DLQ (dead-letter queue). ✅ Nobody reads that DLQ in this repo.
- 🤔 The partition key keeps all alerts for one device on one shard, so they are delivered in order.
- ❓ The meaning of each `+` in the topic is not documented in the code.

### Stage 2. Receive the batch

- **Trigger:** Kinesis event source mapping (100 records or 2 s, whichever first). ✅
- **Handler:** `handler(event)`. It loops over `event.Records` **one by one, sequentially**.
- **Record ID for failures:** `record.kinesis.sequenceNumber`, else `record.eventID`, else `"unknown"`.
- Each record sits in its own `try/catch`. A throw adds the ID to `batchItemFailures`. The loop continues with the next record. ✅

### Stage 3. Decode and validate

- **Function:** `decodeKinesisJson` (base64 → UTF-8 → `JSON.parse`), then `validateAlertEvent`.
- **Checks (any failure throws → record fails):**
  - `kinesis.data` is a non-empty string
  - the parsed value is an object
  - `deviceType`, `deviceId`, `alertId` are non-empty strings
  - `timestamp` is a finite number greater than 0 (milliseconds)
  - `payload` is not `undefined`/`null`
- **Only a warning:** an object payload without `alertCode` logs `payload.alertCode missing/empty`.
- **Not validated:** `siteId`, `alertCode` type, `equipmentType`, payload shape. ✅

### Stage 4. Store the alert (fatal if it fails)

- **Function:** `writeToDynamo(evt)` in `alertService.ts`.
- **Item written:** `deviceId` (partition key), `timestampAlertId` (sort key), `timestamp` (ms), `alertId`, `deviceType`, `context`, `siteId` (or `null`), `spaceId` (or `null`), `dataModelVersion` (default 1), `payload`, `isRead: false`, `expiresAt`, `createdAt` (ISO), plus `alertCode`, `category`, `subCategory` when present.
- **Condition:** `attribute_not_exists(deviceId) AND attribute_not_exists(timestampAlertId)`. So the same device + timestamp + alertId cannot be written twice.
- **Duplicate:** `ConditionalCheckFailedException` → logs "Duplicate event, skipping put" and **continues to the next stages**. ✅
- **Other error:** rethrown → record added to `batchItemFailures`.

### Stage 5. Publish to AppSync (non-fatal)

- **Function:** `publishToAppSync(evt)` → `sendAlertNotificationToAppsync`.
- Skips with a warning if `APPSYNC_URL` or region is empty. Warns if `siteId` is missing (site-based subscriptions may not fire).
- Builds `AlertEventInput`. Note `timestamp` here is in **seconds** and `payload` is an AWS JSON string (`toAwsJsonString`). The DynamoDB item keeps milliseconds. ✅
- Sends GraphQL mutation `postAlertEvent`, signed with SigV4, using `cross-fetch`.
- **Failure:** the handler wraps it in try/catch (non-fatal). In addition, `sendAlertNotificationToAppsync` has its own try/catch that logs and swallows errors, so the handler's catch rarely fires. ✅

### Stage 6. Push decision

- **Function:** handler block "3) Send push notification".
- `alertCode = evt.alertCode ?? evt.payload?.alertCode`, `equipmentType = evt.payload?.equipmentType`.
- `isNgaPushEligible(alertCode, equipmentType)`:
  - normalizes the code with `trim().toUpperCase()`
  - `GEN001` → true only if `equipmentType` is in `NGA_GEN001_EQUIPMENT_TYPES` (case-insensitive): `vsPump`, `sanitizer`, `sanitizerGen2`, `heatPump`, `orpSensor`, `phSensor`, `gasHeater`
  - `A001` → true (equipment type ignored)
  - anything else → false
- **Not eligible:** logs "Alert not push-eligible; skipping push notification". The record still succeeds. ✅
- **Eligible:** sets `evt.category` / `evt.subCategory` from `getNgaAlertCategory` (warns if no mapping). Then creates `payload.parameters` if missing.

### Stage 7a. Enrichment for A001 (and any non-exact-`GEN001` code)

The handler uses `isGen001 = alertCode === "GEN001"` (**exact**, no trimming or upper-casing). Everything else takes this branch.

1. Require `payload.parameters.space` and `evt.siteId`. If missing, throws inside an inner try/catch (see failure below).
2. `getSiteDetailsByDeviceIdForNga(deviceId, spaceName, siteId)` (`services/orionShadowStateService.ts`):
   - Query `iot2_device_current_state` with `id = deviceId` and sort key `begins_with "nga#spaces#"`.
   - Parse each item's `payload` JSON, find the one whose `displayName === spaceName`, take its `spaceId` as the space UUID.
   - Query RDS (`site` table, parameterized `?`) by `site_uuid` for `site_name` and `site_address1`.
   - Returns `siteUuid` (= input `siteId`), `spaceUuid`, `siteName`, `siteAddress`, and the numeric `siteId`.
3. Writes to the event: `evt.siteId`, `evt.spaceId`, `evt.siteName ??=`, `evt.spaceName ??=`, and in `payload.parameters`: `space ??=`, `siteName ??=`, `siteAddress ??=`, `siteId ??=` (this one gets the **numeric** RDS site ID unless already set).
4. Temperature: `getLatestTemperatureByDeviceId(deviceId, spaceId)` queries `iot2_telemetry_data` for keys starting `EquipmentData#watertempSensor#`, keeps rows whose payload `spaceId` matches, picks the newest `timestamp`. If unit is `deciDegreesC`, converts to Fahrenheit with one decimal (`487` → `48.7 °C` → `119.7 F`). Other units: value ÷ 10 labelled `C`. Sets `parameters.temperature ??=` and `parameters.unit ??=`.
5. **Failure handling:**
   - Temperature fails → warn, continue without it.
   - Site/space enrichment fails (missing space, missing site, no device state, space not found, RDS error) → warn "proceeding with available data" and **still sends the push**.

### Stage 7b. GEN001 field preparation (no lookups)

For exact `GEN001`, the handler **skips** site/space/temperature enrichment and sets:

`evt.spaceId = ""`, `evt.spaceName = ""`, `params.space = ""`, `params.siteName = evt.siteName ?? ""`, `params.siteAddress = ""`, `params.siteId = evt.siteId ?? ""`.

So the site name only appears if the device already sent `siteName`.

### Stage 8a. A001 push (direct)

- `isNgaProPushAlertCode("A001")` is false → `sendPushNotification(evt)`.
- `buildNotificationEvent(evt, undefined)` builds the message (see §6).
- `SendMessageCommand` to `PUSH_NOTIFICATION_QUEUE_URL`. If the URL is empty it warns and skips.
- ✅ **No user lookup, no preference check, no throttle, no working-hours check.**
- ✅ The message has **no `userId`** (unless the event itself carries a top-level `userId`). Who receives it is decided downstream. ❓ Consumer not in repo.
- Any exception is caught by the handler (`Push notification send failed (non-fatal)`).

### Stage 8b. GEN001 push (per-user flow)

`processPushNotificationsForUsers(evt)` in `alertService.ts`:

```mermaid
flowchart TD
    S["evt with GEN001"] --> U["resolveRegisteredUsers<br/>RDS site_user, pro_user_id not null"]
    U -->|none| N["Return [] and log info"]
    U -->|users| TZ["timezone = first user's timeZoneId or UTC"]
    TZ --> L{"For each proUserId"}
    L --> WH["evaluatePushDecisionForUser<br/>working hours"]
    WH --> TH["evaluateThrottle<br/>last buffer item"]
    TH -->|within 10 min| T["action: throttled (nothing saved)"]
    TH -->|allowed| IN{"Within working hours?"}
    IN -->|yes| SEND["sendPushNotification then<br/>record SENT"]
    IN -->|no| BUF["bufferPushNotification<br/>status PENDING"]
```

1. **Resolve users:** `resolveRegisteredUsers` → `getUserPreferencesBySiteId` → `getSiteUsersBySiteUuid(siteId)`. SQL joins `site_user` and `site`, filtered by `site_uuid = ?` and `pro_user_id IS NOT NULL`. Empty or missing `siteId` returns no users. ✅
2. **Time zone:** `registeredUsers[0]?.timeZoneId || "UTC"`. All users share the site, so one value is used.
3. **Working hours** (`evaluatePushDecisionForUser` → `getPushWorkingHoursConfig`, a `GetItem` by `userId`):
   - No config, or `isActive !== true` → send now.
   - Otherwise `isWithinWorkingHours`: converts the alert timestamp to the site's local weekday and minutes. If `days` is non-empty and today is not in it → outside. If start/end is missing or invalid → treated as inside. Overnight windows (e.g. 22:00–06:00) are handled. The window end is inclusive.
4. **Throttle** (`evaluateThrottle` → `getLastNotificationTimestamp`): queries the user's newest buffer-table row (`ScanIndexForward=false`, `Limit=1`) regardless of status.
   - No row → first notification, allowed.
   - Elapsed ≤ 0 (clock skew) or > 10 min → allowed.
   - Otherwise → `throttled`: skipped for this user, **not buffered, not sent, nothing written**.
5. **Within working hours:** `delaySeconds` = 300 for a first notification, else 0. Calls `sendPushNotification(evt, { delaySeconds, proUserId })`. Then `recordNotificationForUser(..., { status: "SENT" })` (failure only warns).
6. **Outside working hours:** `bufferPushNotification` writes a `PENDING` row containing the full SQS message body. ❓ Whatever later delivers `PENDING` rows is not in this repo.
7. Returns `UserPushResult[]`. The handler only logs when the list is empty.

### Stage 9. Return

`return { batchItemFailures }`. Kinesis retries only those records (see §7).

---

## 6. Data and state changes

### Example A: GEN001 (fictional values)

**Input (decoded Kinesis record):**

```json
{
  "deviceType": "nga",
  "deviceId": "DEVICE-0001",
  "alertId": "11111111-aaaa-bbbb-cccc-222222222222",
  "timestamp": 1780516800000,
  "siteId": "site-uuid-1",
  "siteName": "Example Pool",
  "payload": {
    "alertCode": "GEN001",
    "equipmentType": "vsPump",
    "equipmentId": "eq-1",
    "alertLevel": "Action_Required",
    "parameters": { "equipment": "Pool Pump" }
  }
}
```

**Output on the SQS queue (one message per allowed user):**

```json
{
  "eventId": "11111111-aaaa-bbbb-cccc-222222222222",
  "eventType": "GEN001",
  "category": "CRITICAL_ALERTS",
  "subCategory": "EQUIPMENT_ERRORS",
  "deviceId": "DEVICE-0001",
  "siteId": "site-uuid-1",
  "userId": "pro-user-1",
  "spaceId": "",
  "siteName": "Example Pool",
  "siteAddress": "",
  "eventTimestamp": 1780516800,
  "payload": {
    "alertCode": "GEN001",
    "equipmentType": "vsPump",
    "parameters": {
      "equipment": "Pool Pump", "space": "", "siteName": "Example Pool",
      "siteAddress": "", "siteId": "site-uuid-1",
      "temperature": "", "unit": "F"
    }
  }
}
```

Notes: `spaceName` is **absent** because `buildNotificationEvent` uses `firstNonEmpty(parameters.space, evt.spaceName)`, both are empty strings, and `JSON.stringify` drops `undefined`. `eventTimestamp` is in seconds. `unit` defaults to `"F"` even when there is no temperature. ✅ (derived from `buildNotificationEvent`)

### Example B: A001 (fictional values; the sample payload is illustrative)

**Input:** `payload.alertCode = "A001"`, `siteId = "site-uuid-2"`, `payload.parameters.space = "Spa(1)"`.
**Lookups:** device-state row with `displayName "Spa(1)"` → `spaceId "space-uuid-9"`. RDS gives site name and address. Telemetry value `385` with unit `deciDegreesC` gives `101.3` F.

**Output on the SQS queue (single message, no `userId`):**

```json
{
  "eventId": "<alertId>",
  "eventType": "A001",
  "category": "SITE_ACTIVITY",
  "subCategory": "SITE_UPDATES",
  "deviceId": "<deviceId>",
  "siteId": "site-uuid-2",
  "spaceId": "space-uuid-9",
  "spaceName": "Spa(1)",
  "siteName": "<from RDS>",
  "siteAddress": "<from RDS>",
  "eventTimestamp": 1780516800,
  "payload": { "...": "...", "parameters": { "space": "Spa(1)", "temperature": "101.3", "unit": "F", "siteId": 123 } }
}
```

`parameters.siteId` is the numeric RDS ID here, but for GEN001 it is the UUID. This inconsistency is in the code. ✅

### Records written

| Store | Key | Notable fields | When |
|---|---|---|---|
| `iot2_alerts` | `deviceId` + `timestampAlertId` | `payload`, `isRead=false`, `expiresAt`, `createdAt`, optional `alertCode`, `category`, `subCategory` | Stage 4, once per unique alert |
| `iot2_push_notification_buffer` | `userId` + `timestamp` (ISO) | `deviceId`, `siteId`, `alertId`, `payload` (full SQS body), `status`, `expiresAt` | GEN001 only: `PENDING` (buffered) or `SENT` (after enqueue) |
| SQS `iot2-push-notifications-queue` | n/a | Body = `buildNotificationEvent` JSON | A001 once; GEN001 once per user |
| AppSync | n/a | `postAlertEvent` input, timestamp in seconds | Stage 5 |

⚠️ **Ordering gotcha:** stages 4 and 5 run **before** category and space enrichment (stage 6–7). So the stored and published alert has the original `spaceId` (often `null`) and **no category**, even though the push message has them. ✅ (visible from the handler order)

### Status of a buffer row

```mermaid
stateDiagram-v2
    [*] --> PENDING: outside working hours
    [*] --> SENT: enqueued to SQS
    PENDING --> Unknown: delivery not in this repo
    SENT --> [*]: TTL expiry (14 days)
    PENDING --> [*]: TTL expiry (14 days)
```

✅ This repo only ever **creates** rows. Nothing here moves `PENDING` to another status. ❓ Not confirmed from the provided code: who delivers `PENDING` rows and what status they get afterwards.

### Per-user outcome (not persisted)

| Outcome | Condition | Persisted? |
|---|---|---|
| `throttled` | Last buffer row less than 10 min old | No |
| `sent` | Allowed and within working hours (or config inactive/missing) | SQS message plus `SENT` row |
| `buffered` | Allowed and outside working hours | `PENDING` row |

---

## 7. Error handling and failure scenarios

| Scenario | What the code does | Record retried? |
|---|---|---|
| `kinesis.data` missing, bad JSON, bad base64 | Throws → `batchItemFailures` | ✅ Yes (up to the mapping's retries) |
| Validation failure (missing field, bad timestamp, null payload) | Throws → `batchItemFailures` | ✅ Yes |
| DynamoDB put throttled / error (not conditional) | Rethrown → `batchItemFailures` | ✅ Yes |
| Duplicate alert (conditional check fails) | Logged, **processing continues** | No |
| AppSync failure | Swallowed (twice) | No |
| Not push-eligible | Info log | No |
| A001 enrichment fails (no space, no siteId, space not found, RDS down) | Warn, **push still sent** with whatever fields exist | No |
| Temperature lookup fails | Warn, push sent without temperature | No |
| `PUSH_NOTIFICATION_QUEUE_URL` empty | Warn, push skipped | No |
| SQS send fails | Caught in handler: `Push notification send failed (non-fatal)` | No, **push lost** |
| GEN001 has no `siteId` or no users | `[]` returned, info log, no push | No |
| GEN001 RDS user lookup throws | Caught as non-fatal, no push | No, **push lost** |
| GEN001 error for one user mid-loop | Exception leaves the loop. Remaining users get nothing | No, **partial delivery** |
| Recording the `SENT` row fails | Warn only. Later throttling may miss it | No |
| Buffer `PENDING` put fails | Exception → caught as non-fatal | No, **push lost** |

### Retry and dead-letter behavior

- ✅ Mapping config: `retryAttempts: 3`, `bisectBatchOnError: true`, `reportBatchItemFailures: true`.
- AWS behavior (not from this code): with partial batch responses, Lambda retries starting at the **lowest failed sequence number**. Records after it in the batch are re-delivered too, even if they already succeeded. After the retries are used up the records are dropped (stream retention is 24 h) unless an on-failure destination exists.
- ✅ **No on-failure destination is configured** on the `KinesisEventSource`. The function-level `deadLetterQueue` (`iot2-nga-lambda-alert-processor-dlq-<stage>`) is set, but 🤔 by AWS design it applies to asynchronous invocations, so it likely does **not** capture Kinesis failures. ❓ Verify in the AWS console or by a test.
- ✅ A permanently bad record (for example malformed JSON) is retried 3 times and then dropped. 🤔 With bisect it also causes batch splitting.

### Duplicates and replays: the important weak spot

✅ A duplicate only skips the DynamoDB put. AppSync publish and push logic still run. Combined with AWS re-delivering earlier records in a retried batch (see above):

- **A001** has no throttle, so a replay can enqueue the same push again. Also, no dedupe on `alertId` before sending to SQS in this repo.
- **GEN001** is partly protected: a `SENT`/`PENDING` row less than 10 minutes old throttles it. Outside that window, or if the `SENT` write failed, it can repeat.
- ❓ Whether the push consumer de-duplicates on `eventId` is not in this repo.

### Known gaps in the push path (found while tracing)

| # | Finding | Where |
|---|---|---|
| 1 | `DelaySeconds` is **commented out** in `sendPushNotification`. The 5-minute "first notification delay" is computed and logged but not applied. The first GEN001 push is sent immediately | `alertService.ts` |
| 2 | **No user preference is checked** for either code. `isUserRegisteredForAlert` exists but has no callers. Comments in `resolveRegisteredUsers` still describe preference filtering. "Registered" now means "has a `site_user` row with `pro_user_id`" | `alertService.ts` |
| 3 | A001 has no throttle, no working hours and no user in the message | handler / `sendPushNotification` |
| 4 | Throttle reads the newest buffer row of **any** status, so a `PENDING` row also throttles | `getLastNotificationTimestamp` |
| 5 | Throttled GEN001 alerts are dropped for that user, not buffered | `processPushNotificationsForUsers` |
| 6 | `isGen001` is exact-match while eligibility and pro detection normalize. A code like `"gen001"` would be eligible, take the **A001-style enrichment branch**, and then still go through the per-user flow | handler vs `NgaAlertConfig.ts` |
| 7 | `payload.alertCode` is trusted only if top-level `alertCode` is `null`/`undefined`. An empty-string top-level code would hide the nested one (`??`) | handler |
| 8 | `resolvePushConfigUserIds` maps `r.userId`, but the live flow uses `proUserId`. This helper (and `shouldSendPushNotificationNow`) is unused by the live flow | `alertService.ts` |
| 9 | Sequential processing of up to 100 records with several network calls each, under a 30 s timeout | handler |

Items 1, 2 and 6 were checked directly in code. 🤔 Items 5 and 9 are my reading of the code and the config.

---

## 8. Security and reliability

### Confirmed

| Area | Evidence |
|---|---|
| **Service identity** | Lambda uses its own IAM role `AlertProcessorRole`. Policies are scoped per table or queue ARN (e.g. `sqs:SendMessage` on the push queue, `appsync:GraphQL` on one API, `secretsmanager:GetSecretValue` on one secret) |
| **AppSync auth** | SigV4-signed requests with the Lambda's credentials (`SignatureV4`, service `appsync`) |
| **Secrets** | RDS credentials are fetched from Secrets Manager (`loadNgaDbSecret`) and cached in memory. Only the secret **id** is in an environment variable |
| **SQL safety** | All RDS queries use `?` placeholders (`getSiteUsersBySiteUuid`, `getSiteDetailsByDeviceIdForNga`, `getSiteByUuid`) |
| **Network** | Lambda runs in a VPC, private subnets with egress, with a security group |
| **Idempotent storage** | Conditional put on `(deviceId, timestampAlertId)` |
| **Data expiry** | `expiresAt` TTL on alerts and buffer rows |
| **Input validation** | Required-field checks (Stage 3). Limited |
| **Ordering** | Partition key `${deviceId}` in the IoT rule |
| **Partial retries** | `reportBatchItemFailures` |

### Not present or not confirmed

- ❌ **No end-user authorization** in this flow. It is event-driven, so there is no caller to authorize. Who may receive a push is "any `site_user` with a `pro_user_id`" (GEN001) or "decided downstream" (A001).
- ❌ **No preference or opt-out check** (see §7).
- ❌ **No schema validation** beyond required fields. `payload` can be any non-null value.
- ❌ No idempotency on the push step (see duplicates).
- ⚠️ **Logging of payloads:** `sendAlertNotificationToAppsync` logs the GraphQL variables (alert payload) and, on error, the whole input. `info` logs are hidden at non-dev stages because the winston logger level is `warn` there, but `console.log`/`console.error` are not filtered. 🤔 Check what the alert payload may contain before logging it in production.
- ❓ Encryption settings (KMS keys, SQS/Kinesis encryption) are not defined in the stack files I read.
- ❓ Who authenticates the **devices** on MQTT (IoT policies/certificates) is outside this repo.
- 🤔 The role also grants `dynamodb:Scan` on the preferences table, which the current code no longer uses. That is more permission than the flow needs.

---

## 9. Observability and testing

### Logs

- Mixed use of `console.log/warn/error` and a winston `logger` (JSON, level `info` in `dev`, `dev-integration`, `test`; `warn` elsewhere).
- Key messages: `Received N Kinesis record(s)`, `Validated alert event`, `Stored to DynamoDB`, `Duplicate event, skipping put`, `AppSync publish failed (non-fatal)`, `Alert not push-eligible…`, `Site/space enrichment failed…`, `Temperature enrichment failed…`, `No registered users for alert…`, `Push notification send failed (non-fatal)`, `Failed processing record:`.
- ⚠️ Per-user results from `processPushNotificationsForUsers` (sent, buffered, throttled) are **returned but not logged** by the handler, except the empty case. So a throttled or buffered alert leaves no log line from the handler.

### Metrics, traces, alarms

✅ None defined in the stack files I read. No custom metrics, no X-Ray setting, no CloudWatch alarm on `batchItemFailures`, iterator age, or DLQ depth. ❓ They may exist in another repo or account.

### Tests

I ran Jest on the three related files: **63 passed, 18 failed**.

| Test file | Covers | State |
|---|---|---|
| `test/iot-alert-processor.test.ts` | Validation, DynamoDB write, duplicates, AppSync non-fatal, GEN001 buffer/send/unsupported equipment, batching | 2 GEN001 tests fail |
| `test/NgaAlertConfig.test.ts` | GEN001 equipment matching (case-insensitive) | Pass |
| `test/alertService.test.ts` | Working hours, throttle, SQS delay, per-user flow | 16 fail |

🤔 The failures look stale rather than a runtime bug. The tests still mock a DynamoDB preference scan and expect `DelaySeconds`. The code now reads users from RDS and has `DelaySeconds` commented out. I did not debug each failing test.

**Gaps:**

- ✅ **No A001 test** exists in `test/`.
- No test for the A001 enrichment branch, temperature conversion, or `getSiteDetailsByDeviceIdForNga` through the handler.
- No test for a duplicate alert followed by a repeated push.
- No test for the exact-match `isGen001` vs normalized code mismatch.
- No test that proves what happens when a user fails mid-loop.

**Useful test cases to add:** A001 happy path with a known SQS body; A001 missing `space`; A001 temperature failure; GEN001 with two users where the first throws; GEN001 throttled second alert within 10 min; duplicate record replay; `"gen001"` lowercase.

---

## 10. Important design decisions and trade-offs

| Decision | Likely benefit | Trade-off or risk | Basis |
|---|---|---|---|
| Kinesis between IoT Core and Lambda | Absorbs bursts, 24 h replay window, ordered per device | Shard-level head-of-line blocking: one poison record can stall a shard until retries end | 🤔 inference |
| Partition key `${deviceId}` | Per-device ordering | A very chatty device can make a hot shard | ✅ config, 🤔 reason |
| Partial batch response + bisect | Only bad records retried | Re-delivery of earlier records can cause repeat pushes (side effects not idempotent) | ✅ config |
| Conditional put in DynamoDB | Cheap idempotent store | Does not protect the later steps | ✅ code |
| AppSync and push are non-fatal | An outage in a "nice to have" path doesn't block the store | Silent loss of pushes. No retry or DLQ for push | ✅ code. Intent 🤔 |
| Store and publish before enrichment | Fast, store always happens | Stored alert lacks category and `spaceId` | ✅ order. Intent ❓ |
| GEN001 per-user flow vs A001 direct | Per-recipient control for user-facing critical alerts | Two code paths, inconsistent behavior (no throttle, no user for A001) | ✅ code. Intent 🤔 |
| Users from RDS `site_user` instead of preferences table | Single source of truth for site membership | Preference filtering was lost (see git history below) | ✅ (git) |
| Working-hours + buffer in DynamoDB | Simple, serverless | Delivery of buffered items is outside the repo. Nothing here guarantees it | ✅ code |
| Throttle via last buffer row | No extra table | Counts `PENDING` rows too. Drops, rather than defers, throttled alerts | ✅ code |
| Time zone from the site (first user's row) | Windows in site-local time | Falls back to UTC if missing. Wrong zone gives a wrong window | ✅ code |

**Git history (confirmed):** commit `74fe48d` (IQ-16433 #95) filtered users by preferences. Commit `a5ace80` (IQ-16433 #100) replaced that with the RDS lookup, and the preference filter was dropped. Commits `78dac44` and `8782d43` already sent A001 directly.

**Alternatives an interviewer may raise:** SQS in front of the Lambda for push retries; a dedupe key (`eventId`) in the push step; Step Functions or EventBridge Scheduler for buffered delivery; an on-failure destination for the Kinesis mapping; schema validation (for example Zod or JSON Schema); a CloudWatch alarm on iterator age.

---

## 11. Code map

| File path | Function / class / config | Responsibility in this flow |
|---|---|---|
| `lambda/iot2-nga-iot-alert-processor.ts` | `handler` | Loop over records, orchestrate store, publish, push |
| `lambda/iot2-nga-iot-alert-processor.ts` | `validateAlertEvent` | Required-field validation |
| `lib/shared/utils/alertService.ts` | `decodeKinesisJson` | Base64 → JSON |
| `lib/shared/utils/alertService.ts` | `writeToDynamo`, `buildTimestampAlertId`, `computeExpiresAt`, `isConditionalCheckFailed` | Idempotent store, key format, TTL |
| `lib/shared/utils/alertService.ts` | `publishToAppSync`, `toAwsJsonString` | Build AppSync input (seconds timestamp, JSON payload) |
| `lib/shared/utils/alertService.ts` | `buildNotificationEvent` | Single definition of the SQS message shape |
| `lib/shared/utils/alertService.ts` | `sendPushNotification` | Send to SQS (`DelaySeconds` line commented out) |
| `lib/shared/utils/alertService.ts` | `processPushNotificationsForUsers` | GEN001 per-user orchestration |
| `lib/shared/utils/alertService.ts` | `resolveRegisteredUsers`, `getUserPreferencesBySiteId` | Users via RDS |
| `lib/shared/utils/alertService.ts` | `evaluatePushDecisionForUser`, `getPushWorkingHoursConfig`, `isWithinWorkingHours` | Working-hours decision |
| `lib/shared/utils/alertService.ts` | `evaluateThrottle`, `getLastNotificationTimestamp` | 10-minute throttle |
| `lib/shared/utils/alertService.ts` | `recordNotificationForUser`, `bufferPushNotification` | Write `SENT` / `PENDING` rows |
| `lib/shared/utils/alertService.ts` | `isUserRegisteredForAlert`, `resolvePushConfigUserIds`, `shouldSendPushNotificationNow` | **Unused** by the live flow |
| `lib/shared/utils/NgaAlertConfig.ts` | `NGA_PUSH_ALERT_CODES`, `NGA_PRO_PUSH_ALERT_CODES`, `NGA_GEN001_EQUIPMENT_TYPES` | Config lists |
| `lib/shared/utils/NgaAlertConfig.ts` | `isNgaPushEligible`, `isNgaProPushAlertCode`, `getNgaAlertCategory` | Eligibility, flow choice, category |
| `lib/shared/utils/Constant.ts` | `AlertCategory`, `AlertSubCategory` | Category enums |
| `services/orionShadowStateService.ts` | `getSiteDetailsByDeviceIdForNga` | Space UUID and site details for A001 |
| `services/orionShadowStateService.ts` | `getLatestTemperatureByDeviceId` | Latest water temperature |
| `services/ngaDbService.ts` | `getSiteUsersBySiteUuid`, `connectToNgaDatabase`, `loadNgaDbSecret` | RDS users, pool, credentials |
| `appSync/sendCurrentStatetoAppSync.ts` | `sendAlertNotificationToAppsync` | SigV4 GraphQL call (swallows errors) |
| `lib/alert-mgmt-lambda-stack.ts` | `AlertProcessorFn`, `KinesisEventSource`, `AlertProcessorRole` | Runtime, env vars, IAM, retry settings |
| `lib/alert-mgmt-iot-rules-stack.ts` | `EquipmentAlertsRule`, `SystemAlertsRule` | MQTT → Kinesis |
| `lib/alert-mgmt-kinesis-stack.ts` | `AlertKinesisStream` | Stream, 24 h retention |
| `config/dev.json` (and other stage files) | `iot.*TopicFilter`, `dynamo.*`, `lambda.*` | Topics, table and function names |
| `test/iot-alert-processor.test.ts`, `test/NgaAlertConfig.test.ts`, `test/alertService.test.ts` | Jest tests | Coverage (see §9) |

**Environment variables used:** `ALERTS_TABLE_NAME`, `APPSYNC_URL`, `AWS_REGION`, `PUSH_NOTIFICATION_QUEUE_URL`, `FLUIDRA_DATABASE_SECRET`, `DEVICE_CURRENT_STATE_TABLE_NAME`, `TELEMETRY_DATA_TABLE_NAME`, `PUSH_WORKING_HOURS_CONFIG_TABLE_NAME`, `PUSH_NOTIFICATION_BUFFER_TABLE_NAME`, `TTL_DAYS` (default 14), `PUSH_FIRST_NOTIFICATION_DELAY_SECONDS` (default 300), `PUSH_THROTTLE_WINDOW_MS` (default 600000), `STAGE`.

---

## 12. Interview questions and answers

> ⚠️ Where an answer needs personal experience or facts outside this repo, I flag it. Do not claim any of that without checking.

### Q1. Walk me through this flow.

**Say aloud:** "Devices publish alerts over MQTT. An IoT rule writes them to Kinesis, partitioned by device ID. A Lambda reads batches of up to 100. For each record it validates, does a conditional put into DynamoDB, publishes to AppSync, and then decides about push. Only `A001` and `GEN001` (for seven equipment types) can push. `A001` is enriched and sent straight to an SQS queue. `GEN001` goes through a per-user flow with working hours, a 10-minute throttle and a buffer table. The Lambda returns `batchItemFailures` so only bad records are retried."

**Follow-ups:** Why Kinesis? What is in a record? What does `reportBatchItemFailures` do?
**Mention:** order of steps, non-fatal AppSync/push, partition key.

### Q2. What did you personally build or change?

**Say aloud:** "[add your exact contribution]."
⚠️ I cannot know this. Git history shows commits `78dac44`, `8782d43`, `74fe48d`, `a5ace80` touched these files. Check `git log --author` to see which ones are yours before you claim them.

### Q3. How do you handle duplicates?

**Say aloud:** "The DynamoDB write is conditional on device ID plus timestamp-and-alert-ID, so a duplicate is detected and skipped. But I should be honest that the duplicate only skips the write. AppSync and push still run. GEN001 is partly protected by the 10-minute throttle. A001 has no throttle, so a replay could send a second push unless the consumer de-duplicates on `eventId`."

**Follow-ups:** How would you fix it? (Skip push on duplicate, or a conditional write on a push-sent marker.)
⚠️ Whether the consumer de-duplicates is unknown from this repo.

### Q4. Why do AppSync and push failures not fail the record?

**Say aloud:** "The alert record is the source of truth. If AppSync or SQS has an issue, failing the whole record would retry the DynamoDB write and block the shard. The cost is that a push can be silently lost, because there is no retry or DLQ for it."
**Marked 🤔:** the intent is inferred. No comment states it.
**Follow-up:** How would you make push reliable? (SQS/outbox, retry, alarm.)

### Q5. Explain the difference between A001 and GEN001.

**Say aloud:** "Both are push-eligible. `A001` is a site-activity alert. The Lambda looks up the space UUID from the device-state table, site name and address from RDS, and the latest water temperature from telemetry, then sends one message with no user ID. `GEN001` is a critical equipment alert, only for seven equipment types. It skips those lookups, uses empty space fields, finds users from RDS, and per user applies working hours and throttling before sending or buffering."

### Q6. How does the GEN001 throttle and working-hours logic work?

**Say aloud:** "For each user I read their working-hours config. If inactive or missing, they are always in hours. Otherwise I convert the alert time to the site's time zone and check the day and the start/end window, including overnight windows. Then I check the user's newest buffer row. If it is under 10 minutes old, I skip. Otherwise inside hours I enqueue and write a `SENT` row, outside hours I write a `PENDING` row."
**Mention:** time zone comes from the site (first user's row), UTC fallback; the throttle reads rows of any status.

### Q7. What are the biggest weaknesses you see?

**Say aloud:** "Four things. The first-notification delay is computed but `DelaySeconds` is commented out. No user preferences are checked, so a user who turned notifications off can still get a push. A001 has no throttle and no recipient. And Kinesis failures have no on-failure destination, so after three retries bad records are dropped."
**Mention:** these are ✅ confirmed from code. The preference point is from comments that still describe a filter that was removed in `a5ace80`.

### Q8. What happens if the Lambda times out?

**Say aloud:** "Timeout is 30 seconds, and records are processed one at a time. If the invocation times out, the whole batch is treated as failed and retried, bisecting the batch. Because earlier records already stored and may have pushed, replays can repeat side effects."
**Marked 🤔:** timeout behavior is AWS-defined, not code. I did not measure typical durations.

### Q9. How is it secured?

**Say aloud:** "Least-privilege IAM role scoped to specific tables, queue, AppSync API and secret. AppSync calls use SigV4. DB credentials come from Secrets Manager, not code. SQL uses parameter placeholders. The Lambda sits in a VPC. There is no end-user auth because it is event-driven."
**Be careful:** don't claim encryption at rest or device authentication. ❓ Not in this repo.

### Q10. How would it scale?

**Say aloud:** "Kinesis on-demand scales shards. Each shard is processed by one Lambda invocation at a time (the mapping does not set a parallelization factor), so throughput per shard is limited by sequential processing. RDS connections are pooled with a limit of 10 per Lambda instance, which could pressure RDS at high concurrency."
**Marked 🤔:** the shard behavior is AWS default. The 10-connection limit is ✅ in `ngaDbService.ts`.

### Q11. How would you test it?

**Say aloud:** "Unit tests with mocked AWS SDK clients, as in `iot-alert-processor.test.ts`. I would add A001 tests, duplicate-replay tests, and a multi-user GEN001 test. Today 18 tests fail because they still mock the old preferences scan and expect `DelaySeconds`, so I would fix those first."

### Q12. Why is the stored alert missing category and spaceId?

**Say aloud:** "The handler writes to DynamoDB and AppSync before enrichment, so the stored record is the raw device data. Enrichment values go only into the push message."
**Follow-up:** Is that intentional? ❓ Unknown. Do not claim it was.

### Q13. What would you change first?

**Say aloud:** "I would fix the first-notification delay, restore a preference filter using the right field per category, skip push on duplicates, make push delivery retryable with an alarm, and add an on-failure destination to the Kinesis mapping."
**Marked 🤔:** these are recommendations, not existing behavior.

---

## 13. Quick revision sheet

### The flow in 8 steps

1. Device MQTT alert → IoT rule → Kinesis (key = `deviceId`).
2. Lambda gets up to 100 records and processes them one by one.
3. Decode base64 JSON, validate required fields (fail → retry).
4. Conditional `PutItem` to `iot2_alerts` (duplicate → skip put, keep going).
5. `postAlertEvent` to AppSync (errors swallowed).
6. `isNgaPushEligible`: `A001`, or `GEN001` with one of 7 equipment types.
7. A001: enrich and send to SQS. GEN001: per-user (RDS users → working hours → throttle → send or buffer).
8. Return `batchItemFailures` (only validation or DynamoDB write failures).

### Components

| Component | One-line job |
|---|---|
| IoT rule | MQTT → Kinesis |
| Kinesis | Ordered buffer, 24 h |
| Lambda | Orchestrator |
| `iot2_alerts` | Alert history, 14-day TTL |
| AppSync | Live updates |
| `NgaAlertConfig.ts` | Who may push, category |
| RDS | Users, site name/address, time zone |
| Buffer table | `PENDING` and `SENT` rows, throttle source |
| SQS push queue | Hand-off to consumer |

### Key data and state

- Sort key: `TS#<13-digit ms>#ALERT#<alertId>`
- Buffer row status: `PENDING` (outside hours) or `SENT` (enqueued)
- GEN001 outcome: `sent` / `buffered` / `throttled`
- A001 SQS message has **no `userId`**. GEN001 has `userId = proUserId`.
- DynamoDB timestamp in ms. AppSync and SQS in seconds.

### Top failure cases and protections

| Failure | Result |
|---|---|
| Bad JSON, missing field, DynamoDB error | Retried (3×, bisect), then dropped. No DLQ |
| AppSync or SQS error | Logged only. Push lost |
| Duplicate alert | Put skipped, push may repeat |
| Enrichment failure (A001) | Push still sent with partial data |
| GEN001, no users | No push |

### Five facts to remember

1. A001 is direct (no user, no throttle). GEN001 is per-user (working hours, 10-min throttle, buffer).
2. `isGen001` is an exact string match. Eligibility normalizes case.
3. `DelaySeconds` is commented out, so no 5-minute delay is applied.
4. No user notification preferences are checked anywhere in the live flow.
5. Only validation and DynamoDB write failures are retried. Push and AppSync failures are not.

### Active-recall quiz

1. Which two alert codes can push, and which one needs an equipment type?
2. What condition makes a duplicate alert skip the DynamoDB write?
3. What does the Lambda return so Kinesis retries only some records?
4. How long is the throttle window, and which table does it read?
5. Does an A001 message contain a `userId`?
6. What happens to a throttled GEN001 alert?
7. Name two things the handler does *before* enrichment that therefore don't contain enriched fields.
8. Is there a failure destination on the Kinesis mapping?

#### Check your answers

1. `A001` and `GEN001`. GEN001 needs one of `vsPump`, `sanitizer`, `sanitizerGen2`, `heatPump`, `orpSensor`, `phSensor`, `gasHeater`.
2. `attribute_not_exists(deviceId) AND attribute_not_exists(timestampAlertId)` fails, raising `ConditionalCheckFailedException`.
3. `{ batchItemFailures: [{ itemIdentifier }] }`.
4. 10 minutes (`PUSH_THROTTLE_WINDOW_MS`). It reads the user's newest row in `iot2_push_notification_buffer`.
5. No, unless the event itself has a top-level `userId`.
6. It is skipped for that user. Nothing is sent, buffered or written.
7. The DynamoDB write and the AppSync publish.
8. No. Only the function-level `deadLetterQueue`, which likely does not apply to Kinesis.

### 30-second interview summary

"IoT alerts flow through an IoT rule into Kinesis, keyed by device. One Lambda validates each record, stores it idempotently in DynamoDB, publishes it to AppSync, and then handles push for two codes. A001 is enriched with site, space and temperature and sent to an SQS push queue. GEN001 resolves site users from RDS, applies working hours and a 10-minute throttle, then sends or buffers per user. The Lambda uses partial batch responses, and push failures are non-fatal. I know the gaps: the delay isn't applied, preferences aren't checked, and replays can repeat pushes."

---

## 14. Accuracy and open questions

| # | Open item | Where to confirm |
|---|---|---|
| 1 | Business meaning of `A001` and `GEN001` ("VSP disconnect" is only from code comments) | Product or alert catalog documentation |
| 2 | Exact device message schema and what each `+` in `alert/nga/+/equipment/+/+` means | Device/firmware repo, IoT topic docs |
| 3 | Who consumes `iot2-push-notifications-queue`, how it picks recipients for A001 (no `userId`), and whether it dedupes on `eventId` | Push-notifications-api repo |
| 4 | Who delivers `PENDING` buffer rows and what status they get | Repo that owns `iot2_push_notification_buffer` |
| 5 | Whether the function-level DLQ ever receives Kinesis failures | AWS console, or a test with a poison record |
| 6 | CloudWatch alarms, dashboards, X-Ray | Monitoring repo or AWS account |
| 7 | Encryption settings (KMS, SQS/Kinesis SSE), device authentication | Infra repos, AWS console |
| 8 | Table key schemas for `iot2_alerts` and the buffer table (imported, not defined here) | Table owner's stack. I inferred keys from the code |
| 9 | Whether skipping the preference filter in commit `a5ace80` was intentional | Ticket IQ-16433 and the team |
| 10 | Why `DelaySeconds` was commented out | Ticket history, author |
| 11 | Config for stages other than `dev` (I read `config/dev.json` only) | `config/*.json` per stage |
| 12 | Cause of the 18 failing tests (inferred as stale mocks, not debugged) | Run Jest with full output |
| 13 | Real payload sizes and typical Lambda duration (relevant to the 30 s timeout) | CloudWatch Logs Insights |
