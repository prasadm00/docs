# sendPushNotifications: NGA API Understanding Guide (A001 and GEN001)

> Scope: `src/handlers/sendPushNotifications/sendPushNotifications.ts`, specifically the NGA alert codes **A001** (desired temperature reached) and **GEN001** (equipment disconnected).
> Repository: `platform-fluidra-core-push-notifications-api` (branch analysed: `release-test-2026.4.1.1`).
>
> Evidence markers used throughout:
> - ✅ **Confirmed from code**: read directly in this repo
> - 🤔 **Inferred**: a reasonable reading of the code, but not stated explicitly
> - ❓ **Needs confirmation**: can't be determined from this repo

---

## Table of Contents

1. [API Overview](#1-api-overview)
2. [Big Picture](#2-big-picture)
3. [Entry Point](#3-entry-point)
4. [Complete Execution Flow](#4-complete-execution-flow)
5. [Call Graph](#5-call-graph)
6. [Request](#6-request)
7. [Response](#7-response)
8. [Validation](#8-validation)
9. [Business Logic](#9-business-logic)
10. [Data Flow](#10-data-flow)
11. [Dependencies](#11-dependencies)
12. [Configuration](#12-configuration)
13. [AWS Resources](#13-aws-resources)
14. [Security](#14-security)
15. [Error Handling](#15-error-handling)
16. [Logging](#16-logging)
17. [Common Debugging Guide](#17-common-debugging-guide)
18. [Performance](#18-performance)
19. [Sequence Diagram](#19-sequence-diagram)
20. [Source Code Index](#20-source-code-index)
21. [Learning Guide](#21-learning-guide)
22. [Cheat Sheet](#22-cheat-sheet)
23. [Knowledge Check](#23-knowledge-check)
24. [Open Questions](#24-open-questions)

---

## 1. API Overview

### In one sentence
`sendPushNotifications` is a **background worker** (an AWS Lambda), not an HTTP API. It reads "something happened" events from an SQS queue, works out **who** should be told, builds a **localized phone notification**, and sends it through **Amazon SNS** to Apple (APNs) or Google (FCM).

### Analogy
Think of it as a **post office sorting room**:
- The **SQS queue** is the inbox where letters (alert events) arrive.
- The **Lambda** is the sorter. It checks the letter is properly addressed (validation), finds the recipients (users for the site), checks whether they've asked not to get this kind of mail (preferences), and writes the final message from a template.
- **SNS** is the courier that delivers to each phone (each registered device).
- For GEN001 it also drops a copy in the user's **in-app mailbox** (AppSync `postAlertEvent`).

### Purpose ✅
Turn backend alert events into mobile push notifications for Fluidra Pool / Fluidra Pro app users.

### Business problem it solves ✅/🤔
NGA pool equipment produces alerts. Two of them matter to end users in real time:

| Alert code | Meaning (from `src/services/utils/constants.ts`) | What the user sees |
|---|---|---|
| `A001` | Desired temperature reached | **Title:** "Your Pool is ready" · **Body:** "Water temperature is now 92.1°" |
| `GEN001` | Equipment disconnected (NGA "Pro" devices: vsPump, sanitizer, sanitizerGen2, heatPump, orpSensor, phSensor, gasHeater) | **Title/Body:** "Kshitij Site vsPump disconnected" |

Without this worker, users would only find these alerts by opening the app.

### When it is used ✅
Every time a message lands on the SQS queue `iot2-push-notifications-queue`. Lambda polls the queue and invokes the handler with up to **10 messages per batch**.

### Who calls it
- ✅ **AWS Lambda's SQS event source mapping** invokes it. No human or app calls it directly.
- ✅ **`processBufferedNotifications`** (same repo) forwards buffered payloads into the same queue every 5 minutes.
- ❓ **Upstream producers** (the NGA alert pipeline) that publish A001/GEN001 events. They live outside this repo. Code comments say the producer "resolves userId upstream" for GEN001 and "sends empty spaceId/spaceName" for GEN001.

### What it returns ✅
An `SQSBatchResponse`:
```json
{ "batchItemFailures": [ { "itemIdentifier": "<sqs messageId>" } ] }
```
This tells SQS which messages to **retry**. Everything not listed is treated as done and deleted from the queue. The user-visible output is the push notification on their phone, not this return value.

### Explaining it to a new developer
> "`sendPushNotifications` is the Lambda that consumes our push-notification SQS queue. For NGA events it works per site, not per device. For **A001** (temperature reached), it scans the preferences table for every user who has that site, checks each user's notification toggles, then sends a 'Your [space] is ready' push to each of their registered phones via SNS. For **GEN001** (equipment disconnected), if the event already names a `userId`, it skips preferences entirely and pushes straight to that user's phones, then also writes the alert to AppSync so the app updates in real time. If there's no `userId`, it falls back to the same site-scan path as A001. Bad messages are dropped. Temporary failures are returned to SQS for retry (3 attempts, then DLQ)."

---

## 2. Big Picture

```mermaid
flowchart TD
    DEV["NGA Equipment<br/>(pump, heater, sensors)"] -->|telemetry / alerts| UP["❓ Upstream alert pipeline<br/>(outside this repo)"]
    UP -->|SendMessage JSON event| Q[["SQS: iot2-push-notifications-queue"]]
    BUF["Lambda: processBufferedNotifications<br/>(cron every 5 min)"] -->|SendMessage buffered payload| Q
    Q -->|batch of up to 10| L["Lambda: iot2-0-sendPushNotificationsHandler<br/>sendPushNotifications.ts"]
    Q -.->|after 3 failed receives| DLQ[["SQS DLQ: iot2-push-notifications-dlq<br/>(14 days)"]]

    L -->|Scan by site| PREF[("DynamoDB<br/>IoT2-user-notification-preferences")]
    L -->|Query by userId| REG[("DynamoDB<br/>IoT2-push-notification-registration")]
    L -->|read bundled JSON| TPL["Static templates<br/>nga-notification-templates.json"]
    L -->|Publish TargetArn=endpoint| SNS["Amazon SNS<br/>Platform Endpoints"]
    L -->|"GEN001 + userId only<br/>postAlertEvent, SigV4"| APPSYNC["AWS AppSync<br/>(❓ owned by another stack)"]
    L -->|stale endpoint cleanup| SNS
    L -->|stale endpoint cleanup| REG

    SNS --> APNS["Apple APNs"]
    SNS --> FCM["Google FCM"]
    APNS --> PHONE["📱 Fluidra Pool / Pro app"]
    FCM --> PHONE
    APPSYNC -->|subscription| PHONE
```

### Every box
| Box | What it is | Evidence |
|---|---|---|
| NGA Equipment | Physical pool equipment raising alerts | 🤔 from comments in `constants.ts` |
| Upstream alert pipeline | Whatever service turns raw alerts into the JSON event shape | ❓ not in this repo |
| SQS queue | Durable buffer between producers and this worker | ✅ `lib/...-messaging-stack.ts` |
| DLQ | Holds messages that failed 3 times, kept 14 days | ✅ `messaging-stack.ts` |
| processBufferedNotifications | Cron Lambda that re-queues buffered alerts within user working hours | ✅ `src/handlers/processBufferedNotifications/...` |
| sendPushNotifications Lambda | The code this guide covers | ✅ |
| Preferences table | Per-user toggles plus the list of sites a user has | ✅ `preferencesHelper.ts` |
| Registration table | One row per phone/app install with its SNS endpoint ARN | ✅ `registrationHelper.ts` |
| Templates | Title/body text with placeholders, bundled into the Lambda | ✅ `templateHelper.ts` |
| SNS | Delivers to APNs/FCM through platform endpoints | ✅ |
| AppSync | GraphQL API whose `postAlertEvent` mutation feeds in-app real-time alerts | ✅ call exists; ❓ API definition lives elsewhere |

### Every arrow
- **Producer → SQS**: JSON event as the message body.
- **SQS → Lambda**: event source mapping, batch size 10, `reportBatchItemFailures: true`.
- **SQS → DLQ**: after `maxReceiveCount = 3`.
- **Lambda → Preferences (Scan)**: "which users have this `siteId` in their `sites` map?"
- **Lambda → Registrations (Query)**: "which phones does this user have?"
- **Lambda → SNS Publish**: one publish per phone.
- **Lambda → AppSync**: only for GEN001 with a `userId`.
- **Lambda → SNS DeleteEndpoint / DynamoDB Delete**: only when SNS reports the endpoint is dead.

---

## 3. Entry Point

| Item | Value | Evidence |
|---|---|---|
| Trigger | SQS event source (no HTTP route, no GraphQL resolver) | ✅ `lib/platform-fluidra-core-push-notifications-lambda-stack.ts` |
| Queue | `iot2-push-notifications-queue` (`config.PUSH_NOTIFICATIONS_QUEUE_NAME`) | ✅ `config/*.json` |
| Lambda name | `iot2-0-sendPushNotificationsHandler` | ✅ lambda stack |
| CDK construct | `SendPushNotificationsFunction` (`NodejsFunction`, esbuild-bundled) | ✅ |
| Runtime | Node.js 22.x | ✅ |
| Timeout / memory | 120 s / 256 MB (from config) | ✅ |
| Batch size | 10, with partial batch responses | ✅ |
| File | `src/handlers/sendPushNotifications/sendPushNotifications.ts` | ✅ |
| Exported function | `handler(event: SQSEvent): Promise<SQSBatchResponse>` (line ~429) | ✅ |
| Network | Runs inside a VPC (`config.VPC_ID`) | ✅ |

### How execution reaches this code
1. A producer calls `sqs:SendMessage` with a JSON body.
2. The Lambda service long-polls the queue and receives up to 10 messages.
3. It invokes `handler` with an `SQSEvent` (`event.Records[]`, each with `messageId` and `body`).
4. During processing the messages are invisible to other consumers for 720 s (the visibility timeout).
5. When the handler returns, Lambda deletes every message **not** listed in `batchItemFailures`. Listed ones reappear after the visibility timeout and are retried.

---

## 4. Complete Execution Flow

### 4.1 Routing decision (the most important picture)

```mermaid
flowchart TD
    A["handler(SQSEvent)"] --> B["For each record in parallel:<br/>parseAndValidateEvent(body)"]
    B -->|invalid| X1["PermanentNotificationError<br/>log + discard"]
    B -->|valid| C["processNotificationEvent(event)"]
    C --> D{"eventType?"}
    D -->|"A001 or GEN001"| E["processSiteScopedEvent(event)"]
    D -->|"anything else"| Z["Device path: getUsersForDevice()<br/>(not covered here)"]

    E --> F{"GEN001 AND userId present?"}
    F -->|yes| G["sendDirectNotificationToUser()<br/>NO preference check"]
    G --> G2["publishNotificationToAppSync()<br/>(non-fatal)"]
    F -->|"no (A001, or GEN001 without userId)"| H["getPreferencesBySite(siteId)<br/>DynamoDB Scan"]
    H -->|0 users| X2["log 'No users have preferences for site' → done"]
    H -->|N users| I["for each user (sequential):<br/>processUserNotification(event, userId, prefs)"]
    I --> J["getUserRegistrations(userId)"]
    J --> K{"shouldSendNotification()?"}
    K -->|false| X3["log 'suppressed by preferences'"]
    K -->|true| L["for each registration (parallel):<br/>publishToEndpoint()"]
    G --> L
    L --> M["fetchTemplate → render title/body →<br/>buildSnsPayload → SNS Publish"]
```

### 4.2 Sequence diagram, A001

```mermaid
sequenceDiagram
    autonumber
    participant SQS as SQS Queue
    participant H as handler()
    participant V as parseAndValidateEvent()
    participant P as processNotificationEvent()
    participant S as processSiteScopedEvent()
    participant PH as preferencesHelper
    participant DDB as DynamoDB
    participant U as processUserNotification()
    participant NH as notificationHelper
    participant PE as publishToEndpoint()
    participant TH as templateHelper
    participant SNS as Amazon SNS

    SQS->>H: SQSEvent (≤10 records)
    H->>V: record.body
    V-->>H: NotificationEvent (A001, spaceId/spaceName required)
    H->>P: event
    P->>S: eventType == A001
    S->>PH: getPreferencesBySite(siteId)
    PH->>DDB: Scan IoT2-user-notification-preferences<br/>filter sk=NOTIFICATION_PREFERENCES AND sites.siteId exists (paginated)
    DDB-->>PH: [prefs...]
    PH-->>S: NotificationPreferences[]
    loop each user (sequential)
        S->>U: event, userId, preloaded prefs
        U->>DDB: Query IoT2-push-notification-registration (userId)
        DDB-->>U: PushRegistration[]
        U->>NH: shouldSendNotification(event, prefs, siteId)
        NH-->>U: true / false
        alt willSend and has registrations
            par each registration
                U->>PE: event, userId, registration
                PE->>TH: fetchTemplate("A001", lang)
                TH-->>PE: NGA-001 (en fallback)
                PE->>PE: replace [space name], [temperature]
                PE->>NH: buildSnsPayload(platform, title, body, data)
                NH-->>PE: SNS JSON message
                PE->>SNS: Publish(TargetArn=endpointArn)
                SNS-->>PE: MessageId or error
            end
        end
    end
    H-->>SQS: { batchItemFailures: [...] }
```

### 4.3 Sequence diagram, GEN001 with `userId`

```mermaid
sequenceDiagram
    autonumber
    participant SQS as SQS Queue
    participant H as handler()
    participant S as processSiteScopedEvent()
    participant D as sendDirectNotificationToUser()
    participant DDB as DynamoDB
    participant PE as publishToEndpoint()
    participant SNS as Amazon SNS
    participant AS as appsyncNotificationHelper
    participant AP as AWS AppSync

    SQS->>H: SQSEvent
    H->>H: parseAndValidateEvent (spaceId/spaceName NOT required)
    H->>S: GEN001 event
    S->>D: event, event.userId (preferences bypassed)
    D->>DDB: Query registrations by userId
    DDB-->>D: PushRegistration[]
    par each registration
        D->>PE: publish
        PE->>PE: fetchTemplate("GEN001") → NGA-002<br/>replace [site name], [equipment name]
        PE->>SNS: Publish
    end
    D-->>S: done (or throws transient error)
    S->>AS: publishNotificationToAppSync(event, userId)
    AS->>AS: build AlertEventInput, SigV4 sign
    AS->>AP: POST mutation postAlertEvent
    AP-->>AS: data / errors (errors logged, never thrown)
    H-->>SQS: batchItemFailures
```

### 4.4 Step-by-step (every function)

| # | File | Function | Responsibility |
|---|---|---|---|
| 0 | `sendPushNotifications.ts` (module scope) | `requestHandler`, `dynamoClient`, `snsClient` | Created once per container with HTTPS keep-alive and reused across invocations |
| 1 | `sendPushNotifications.ts` | `handler` | Loops all records with `Promise.all`, classifies errors as permanent or transient, builds `batchItemFailures` |
| 2 | `sendPushNotifications.ts` | `parseAndValidateEvent` | `JSON.parse`, then required-field checks. Space fields are skipped for GEN001 |
| 2a | `sendPushNotifications.ts` | `isSpaceScopedEvent` | Returns `false` only for `GEN001` |
| 3 | `sendPushNotifications.ts` | `processNotificationEvent` | Routes `A001`/`GEN001` to the site-scoped path; everything else goes to the device path |
| 4 | `sendPushNotifications.ts` | `processSiteScopedEvent` | GEN001 + `userId` → direct send + AppSync. Otherwise scans preferences by site |
| 4a | `preferencesHelper.ts` | `getPreferencesBySite` | Paginated DynamoDB **Scan** with filter `sk = NOTIFICATION_PREFERENCES AND attribute_exists(sites.<siteId>)` |
| 5 | `sendPushNotifications.ts` | `processUserNotification` | Runs prefs (preloaded) and registrations in parallel, applies the preference gate, fans out to endpoints |
| 5a | `registrationHelper.ts` | `getUserRegistrations` | DynamoDB **Query** on `userId` (not paginated; 🤔 fine below 1 MB of rows per user) |
| 5b | `notificationHelper.ts` | `shouldSendNotification` | AND-chain: app → site → category/subCategory toggle. Missing values default to `true`. Unknown category returns `false` |
| 6 | `sendPushNotifications.ts` | `sendDirectNotificationToUser` | Same as step 5 minus preferences (GEN001 + `userId` only) |
| 7 | `sendPushNotifications.ts` | `publishToEndpoint` | Template lookup, title/body rendering, data payload, SNS publish, stale endpoint cleanup |
| 7a | `templateHelper.ts` | `fetchTemplate` / `findTemplate` | alert code → notificationId (`constants.ts`) → template by language, with English fallback |
| 7b | `notificationHelper.ts` | `buildSnsPayload` | Builds `{default, APNS, APNS_SANDBOX}` or `{default, GCM}` plus the deep link |
| 7c | `sendPushNotifications.ts` | `isStaleSnsEndpoint` | Decides whether an SNS error means "this phone is gone" |
| 7d | `registrationHelper.ts` | `deleteStaleRegistration` | `SNS DeleteEndpoint` plus DynamoDB `Delete` of the registration. Each step swallows its own errors |
| 8 | `appsyncNotificationHelper.ts` | `publishNotificationToAppSync` | Builds `AlertEventInput` and calls `sendNotificationToAppsync`. Never throws |
| 8a | `appsyncNotificationHelper.ts` | `buildTimestampAlertId`, `computeExpiresAt`, `toAwsJsonString`, `safeNumber` | Key formatting, 14-day TTL, AWSJSON serialisation, NaN protection |
| 8b | `appsyncNotificationHelper.ts` | `sendNotificationToAppsync` | SigV4-signs and POSTs the `postAlertEvent` mutation with `fetch`. Throws on GraphQL errors |

---

## 5. Call Graph

```mermaid
flowchart TD
    H["handler(SQSEvent)<br/><i>sendPushNotifications.ts</i>"]

    H --> P["parseAndValidateEvent(body)"]
    H --> PN["processNotificationEvent(event)"]

    P --> P1["JSON.parse<br/>→ INVALID_JSON (permanent)"]
    P --> P2["isSpaceScopedEvent(eventType)<br/>decides if spaceId/spaceName required"]

    PN --> PS["[A001 | GEN001]<br/>processSiteScopedEvent(event)"]

    PS --> D{"GEN001 && userId?"}
    PS --> S{"A001 | GEN001<br/>without userId"}

    %% Direct notification branch
    D -->|yes| DN["sendDirectNotificationToUser(event, userId)"]
    D -->|yes| AS["publishNotificationToAppSync()<br/><i>appsyncNotificationHelper.ts</i>"]

    DN --> GR1["getUserRegistrations()<br/><i>registrationHelper.ts</i><br/>→ DynamoDB Query"]
    DN --> PE1["publishToEndpoint() × N<br/>(parallel)"]

    AS --> AS1["safeNumber / buildTimestampAlertId /<br/>computeExpiresAt / toAwsJsonString"]
    AS --> AS2["sendNotificationToAppsync()<br/>→ SigV4 + fetch → AppSync"]

    %% Preference-based branch
    S --> GP["getPreferencesBySite(siteId)<br/><i>preferencesHelper.ts</i><br/>→ DynamoDB Scan (paged)"]
    S --> PU["processUserNotification() × users<br/>(sequential)"]

    PU --> GR2["getUserRegistrations()<br/>→ DynamoDB Query"]
    PU --> SSN["shouldSendNotification()<br/><i>notificationHelper.ts</i>"]
    PU --> PE2["publishToEndpoint() × N<br/>(parallel)"]

    %% publishToEndpoint internals
    PE1 -.->|see below| PE
    PE2 --> PE["publishToEndpoint() internals"]

    PE --> T["fetchTemplate(eventType, lang)<br/><i>templateHelper.ts</i><br/>→ constants.ts map + JSON"]
    PE --> PR["placeholder replacement (inline)"]
    PE --> BP["buildSnsPayload()<br/><i>notificationHelper.ts</i>"]
    PE --> SNS["SNS PublishCommand"]
    PE --> ST{"stale endpoint?"}

    ST -->|yes| IS["isStaleSnsEndpoint()<br/>→ deleteStaleRegistration()"]
    IS --> DE["SNS DeleteEndpoint"]
    IS --> DD["DynamoDB Delete"]

    %% Styling
    classDef entry fill:#1f6feb,stroke:#0b3d91,color:#fff
    classDef dynamo fill:#fde9b8,stroke:#b7791f,color:#000
    classDef sns fill:#d6f5d6,stroke:#2f855a,color:#000
    classDef appsync fill:#e6d9f7,stroke:#6b46c1,color:#000
    classDef decision fill:#fff,stroke:#555,stroke-dasharray: 4 3,color:#000

    class H entry
    class GR1,GR2,GP,DD dynamo
    class SNS,DE,BP sns
    class AS,AS1,AS2 appsync
    class D,S,ST decision
```

```mermaid
sequenceDiagram
    participant SQS
    participant H as handler
    participant DDB as DynamoDB
    participant SNS

    SQS->>H: SQSEvent
    H->>H: parseAndValidateEvent
    H->>DDB: Scan preferences by siteId (paged)
    loop each user (sequential)
        H->>DDB: Query registrations
        H->>H: shouldSendNotification
        par each endpoint (parallel)
            H->>H: fetchTemplate + buildSnsPayload
            H->>SNS: Publish
            opt stale endpoint
                H->>SNS: DeleteEndpoint
                H->>DDB: Delete registration
            end
        end
    end
```

Why each function exists:
- **parseAndValidateEvent**: stops malformed events early so they don't burn retries.
- **isSpaceScopedEvent**: GEN001 is equipment-level and has no space. Requiring space fields would reject every GEN001.
- **processNotificationEvent**: one place for "how do I find recipients?" NGA events have no device→user association, so they're resolved by site.
- **processSiteScopedEvent**: holds the GEN001 "must deliver to this user" shortcut and the site fan-out.
- **getPreferencesBySite**: the preferences table is the only place that links users to sites (there's no siteId index).
- **processUserNotification**: per-user preference gate and fan-out to phones.
- **sendDirectNotificationToUser**: GEN001 is targeted and must-deliver, so preference toggles don't apply.
- **publishToEndpoint**: per-phone, because language and platform differ per registration.
- **fetchTemplate**: keeps copy text out of code and supports translations with an English fallback.
- **buildSnsPayload**: APNs and FCM need different JSON shapes.
- **isStaleSnsEndpoint / deleteStaleRegistration**: self-healing. Uninstalled apps get cleaned up instead of failing forever.
- **publishNotificationToAppSync**: in-app real-time alert feed for GEN001.

---

## 6. Request

The "request" is the **SQS message body** (a JSON string). Type: `NotificationEvent` in `src/types/notification.ts`.

| Field | Type | Required (A001) | Required (GEN001) | Description | Validation | Where it's used |
|---|---|---|---|---|---|---|
| `eventId` | string | ✅ | ✅ | Unique alert ID | non-empty | Logs, SNS `data.eventId`, AppSync `alertId` and `timestampAlertId` |
| `eventType` | string | ✅ `"A001"` | ✅ `"GEN001"` | Alert code | non-empty; must exist in `alertToNotificationTemplateMap` or the per-endpoint publish fails permanently | Routing, template lookup, title logic, AppSync `deviceType` |
| `category` | string | ✅ | ✅ | Preference category: `CRITICAL_ALERTS` or `SITE_ACTIVITY` | non-empty (value checked only in `shouldSendNotification`) | Preference gate (site-scan path only) |
| `subCategory` | string | ✅ | ✅ | `EQUIPMENT_ERRORS`, `WATER_QUALITY`, `EQUIPMENT_ACTIVITY`, `SITE_UPDATES` | non-empty; unknown value → notification blocked | Preference gate |
| `deviceId` | string | ✅ | ✅ | Equipment/gateway ID | non-empty | SNS `data.deviceId`, AppSync `deviceId`, logs |
| `siteId` | string | ✅ | ✅ | Site UUID | non-empty | **Recipient lookup (Scan)**, preference gate, deep link, AppSync |
| `siteName` | string | ✅ | ✅ | Display name of the site | non-empty | GEN001 `[site name]`, SNS `data.siteName` |
| `spaceId` | string | ✅ | ❌ (send `""`) | Space (pool/spa) UUID | non-empty for A001 | Deep link `/spaces/<id>`, AppSync `spaceId` |
| `spaceName` | string | ✅ | ❌ (send `""`) | Display name, e.g. "Pool" | non-empty for A001 | A001 `[space name]` |
| `eventTimestamp` | number \| string | ✅ | ✅ | **Unix seconds** (🤔 per AppSync helper, which multiplies by 1000) | non-empty | AppSync `timestamp`, `createdAt`, `expiresAt` |
| `userId` | string | ignored | optional | Recipient Cognito user ID | none | GEN001: if present, direct send + AppSync |
| `sourceService` | string | optional | optional | Producer name | none | Not used by this handler |
| `correlationId` | string | optional | optional | Trace ID | none | Logged in "Processing notification event" |
| `payload.parameters.temperature` | string | recommended | – | Reached temperature, e.g. `"92.1"` | none | A001 body `[temperature]`; SNS `data.temperature`; enables `data.type` |
| `payload.parameters.unit` | string | optional | – | `F` or `C`, default `F` | none | SNS `data.unit` (the NGA-001 template has no `[unit]` placeholder) |
| `payload.parameters.siteId` | string \| number | optional | optional | Legacy numeric site ID, e.g. `777` | none | Overrides SNS `data.siteId` (not the deep link) |
| `payload.parameters.equipment` | string | – | recommended | Equipment name/type, e.g. `"vsPump"` | none | GEN001 `[equipment name]` |
| `payload` (whole object) | object | optional | optional | Arbitrary | none | AppSync `payload` (AWSJSON string) |

### Example: A001 ✅ (shape taken from `test/sendPushNotifications.test.ts`)
```json
{
  "eventId": "evt-nga-001",
  "eventType": "A001",
  "category": "SITE_ACTIVITY",
  "subCategory": "SITE_UPDATES",
  "deviceId": "ATEB03060112250017",
  "siteId": "019f6bd3-6952-73f3-8240-ae93158b5ccb",
  "siteName": "Kshitij Site",
  "spaceId": "98389ba9-026e-43d7-a6f2-0fc8a29d5e12",
  "spaceName": "Pool",
  "eventTimestamp": 1790240286,
  "payload": {
    "parameters": { "siteId": 777, "temperature": "92.1", "unit": "F" }
  }
}
```

### Example: GEN001 (🤔 shape built from the code; ❓ confirm the real producer's `category`/`subCategory` and `equipment` values)
```json
{
  "eventId": "evt-gen-001",
  "eventType": "GEN001",
  "category": "CRITICAL_ALERTS",
  "subCategory": "EQUIPMENT_ERRORS",
  "deviceId": "ATEB03060112250017",
  "siteId": "019f6bd3-6952-73f3-8240-ae93158b5ccb",
  "siteName": "Kshitij Site",
  "spaceId": "",
  "spaceName": "",
  "eventTimestamp": 1790240286,
  "userId": "a1b2c3d4-0000-1111-2222-333344445555",
  "payload": { "parameters": { "equipment": "vsPump" } }
}
```

The raw Lambda input wraps this in SQS:
```json
{ "Records": [ { "messageId": "059f36b4-...", "body": "<the JSON above as a string>", "eventSource": "aws:sqs" } ] }
```

---

## 7. Response

### 7.1 Lambda return value ✅
| Field | Description | Produced by | Used by |
|---|---|---|---|
| `batchItemFailures[]` | Messages to retry | `handler` (transient errors only) | Lambda SQS poller |
| `batchItemFailures[].itemIdentifier` | SQS `messageId` | `handler` | SQS retry / DLQ counting |

Success (all done, or permanently discarded):
```json
{ "batchItemFailures": [] }
```
Partial failure (one message hit a transient error, such as SNS throttling or a DynamoDB error):
```json
{ "batchItemFailures": [ { "itemIdentifier": "059f36b4-87a3-44ab-83d2-661975830a7d" } ] }
```

### 7.2 What the phone receives (the real output). ✅ Generated by running `buildSnsPayload` locally

**A001 → iOS** (`MessageStructure: "json"`):
```json
{
  "default": "Water temperature is now 92.1°",
  "APNS": "{\"aps\":{\"alert\":{\"title\":\"Your Pool is ready\",\"body\":\"Water temperature is now 92.1°\"},\"sound\":\"default\"},\"data\":{\"siteId\":777,\"siteName\":\"Kshitij Site\",\"spaceId\":\"98389ba9-...\",\"deviceId\":\"ATEB03060112250017\",\"eventId\":\"evt-nga-001\",\"deepLink\":\"fluidrapool://sites/019f6bd3-.../spaces/98389ba9-...\",\"type\":\"space_temperature_reached\",\"temperature\":\"92.1\",\"unit\":\"F\"}}",
  "APNS_SANDBOX": "<same as APNS>"
}
```

**GEN001 → Android**:
```json
{
  "default": "Kshitij Site vsPump disconnected",
  "GCM": "{\"notification\":{\"title\":\"Kshitij Site vsPump disconnected\",\"body\":\"Kshitij Site vsPump disconnected\"},\"data\":{\"siteId\":\"019f6bd3-...\",\"siteName\":\"Kshitij Site\",\"spaceId\":\"\",\"deviceId\":\"ATEB03060112250017\",\"eventId\":\"evt-gen-001\",\"deepLink\":\"fluidrapool://sites/019f6bd3-...\"}}"
}
```

| Push field | Description | Produced by | Used by |
|---|---|---|---|
| `aps.alert.title` / `notification.title` | Rendered title | `publishToEndpoint` | OS notification UI |
| `aps.alert.body` / `notification.body` | Rendered body | `publishToEndpoint` | OS notification UI |
| `default` | Fallback text, required by SNS JSON structure | `buildSnsPayload` | SNS |
| `data.siteId` | `payload.parameters.siteId` if present, else `siteId` | `buildSnsPayload` | App (🤔 legacy numeric ID) |
| `data.siteName`, `spaceId`, `deviceId`, `eventId` | Context | `publishToEndpoint` | App |
| `data.deepLink` | `fluidrapool://sites/<siteId>[/spaces/<spaceId>]`. GEN001 stops at the site | `buildSnsPayload` | App navigation |
| `data.type` | `space_temperature_reached` (A001 with temperature only) | `publishToEndpoint` | App |
| `data.temperature`, `data.unit` | A001 only | `publishToEndpoint` | App |

### 7.3 AppSync mutation input (GEN001 + userId only) ✅
```json
{
  "deviceId": "ATEB03060112250017",
  "timestampAlertId": "1790240286#evt-gen-001",
  "alertId": "evt-gen-001",
  "context": null,
  "createdAt": "2026-09-24T08:58:06.000Z",
  "dataModelVersion": 1,
  "deviceType": "GEN001",
  "expiresAt": 1791449886,
  "isRead": false,
  "siteId": "019f6bd3-6952-73f3-8240-ae93158b5ccb",
  "spaceId": null,
  "timestamp": 1790240286,
  "payload": "{\"parameters\":{\"equipment\":\"vsPump\"}}",
  "userId": "a1b2c3d4-0000-1111-2222-333344445555"
}
```

---

## 8. Validation

| Layer | Where | What | On failure |
|---|---|---|---|
| Authentication | SQS / IAM | Only IAM principals allowed by the queue/role can send or consume. No user auth in the handler | n/a in code |
| Authorization | ❌ none in handler | The handler trusts the producer's `siteId`/`userId` | – |
| JSON syntax | `parseAndValidateEvent` | `JSON.parse(body)` | `PermanentNotificationError('INVALID_JSON')` → discarded, not retried |
| Required fields | `parseAndValidateEvent` | 8 fields always; plus `spaceId`, `spaceName` unless `eventType === 'GEN001'`. Rejects `undefined`, `null`, `""` | `PermanentNotificationError('INVALID_SCHEMA')` → discarded |
| Alert code mapping | `fetchTemplate` | `eventType` must be in `alertToNotificationTemplateMap` | `TEMPLATE_NOT_FOUND`, permanent per endpoint. Logged; message still counts as success |
| Template language | `fetchTemplate` | Preferred language, else `en` | Falls back to `en` (NGA only has `en`) |
| Business: recipients | `processSiteScopedEvent` | Users must have a preferences row containing the site | Skipped silently (info log) |
| Business: preferences | `shouldSendNotification` | `appNotificationsEnabled` → `sites[siteId].enabled` → category toggle | Suppressed (info log) |
| Business: category | `shouldSendNotification` | Unknown `category`/`subCategory` | **Blocked** (`return false`) |
| Business: registrations | `processUserNotification` / `sendDirectNotificationToUser` | User must have ≥1 registration | Skipped (info log) |

Important nuances:
- ✅ **GEN001 with `userId` bypasses all preference checks**, including `appNotificationsEnabled=false`. This is intentional per the docstring on `sendDirectNotificationToUser` ("must-deliver").
- ✅ **A001 ignores `userId`** even when it's present. Recipients always come from the site scan.
- ✅ `eventType` values that aren't strings skip the space check, but `eventType` is in `REQUIRED_FIELDS` so empty values still fail.

---

## 9. Business Logic

### Step 1: Parse and validate
- **Purpose:** reject garbage cheaply and permanently.
- **Input:** `record.body` (string). **Output:** `NotificationEvent`.
- **Files:** `sendPushNotifications.ts → parseAndValidateEvent`, `isSpaceScopedEvent`.
- **Decision:** GEN001 isn't space-scoped, so space fields are optional.
- **Example:** A001 with `spaceName: ""` → `Missing required field: spaceName` → discarded.

### Step 2: Route
- **Purpose:** choose how to find recipients.
- **Input:** event. **Output:** call into `processSiteScopedEvent`.
- **Decision:** exact string match on `"A001"` or `"GEN001"`. NGA devices aren't in `IoT1.5-user-devices-association`, so they're resolved by site.
- **Note:** there are TODO comments `// add a001 enum` and `// use switch case use a001 and gen001`. 🤔 A refactor is planned.

### Step 3: Resolve recipients
- **GEN001 + userId:** recipient = `[event.userId]`. Preferences are skipped.
- **Otherwise:** `getPreferencesBySite(siteId)` → every preferences row where `sites.<siteId>` exists.
- **Files:** `processSiteScopedEvent`, `preferencesHelper.getPreferencesBySite`.
- **Decision:** users with site access but **no preferences row are never notified** (helper docstring). The preferences row is created/synced by the GET preferences API (`syncSitesWithAccountInfo`).
- **Example:** 3 users have site `019f...` → 3 `processUserNotification` calls, **one after another**.

### Step 4: Preference gate (site-scan path only)
- **Input:** `category`, `subCategory`, preferences, `siteId`. **Output:** boolean.
- **File:** `notificationHelper.shouldSendNotification`.
- **Rules (AND-chain, missing = true):**

```mermaid
flowchart LR
    A{"appNotificationsEnabled?"} -->|false| N["❌ suppress"]
    A -->|true / missing| B{"sites[siteId].enabled?"}
    B -->|false| N
    B -->|true / missing| C{"category / subCategory"}
    C -->|"CRITICAL_ALERTS / EQUIPMENT_ERRORS"| D["criticalAlerts.equipmentErrors ?? true"]
    C -->|"CRITICAL_ALERTS / WATER_QUALITY"| E["criticalAlerts.waterQuality ?? true"]
    C -->|"SITE_ACTIVITY / EQUIPMENT_ACTIVITY"| F["siteActivity.equipmentActivity ?? true"]
    C -->|"SITE_ACTIVITY / SITE_UPDATES"| G["siteActivity.siteUpdates ?? true"]
    C -->|"anything else"| N
```

- **Example:** A001 is sent as `SITE_ACTIVITY / SITE_UPDATES` in tests, so a user with `siteUpdates=false` won't get "Your Pool is ready".

### Step 5: Load registrations
- `getUserRegistrations(userId)`: Query by `userId`. Each row = one phone/app install (`platform`, `preferredLanguage`, `endpointArn`).
- 🤔 Rows don't record **which app** (Pool or Pro). A user with both apps gets the push on both.

### Step 6: Render title and body (per registration)
File: `publishToEndpoint`.

| | A001 (`NGA-001`) | GEN001 (`NGA-002`) |
|---|---|---|
| Template title | `Your [Space name] is ready` | `[site name] [equipment name] disconnected` |
| Template body | `Water temperature is now [temperature]°` | `[site name] [equipment name] disconnected` |
| Title prefix `(siteName)` | No (`isNgaEvent`, since it starts with `A`) | No (`isGen001Event`) |
| Placeholders | `[space name]` (case-insensitive) in title; `[space name]`, `[temperature]`, `[unit]` in body | `[site name]`, `[equipment name]` (case-insensitive) in both |
| Missing data | No `temperature` → body becomes `Your <spaceName> has achieved desired temperature` | Missing `equipment` → `"Kshitij Site  disconnected"` (double space; `trim()` only trims the ends) |
| Example | "Your Pool is ready" / "Water temperature is now 92.1°" | "Kshitij Site vsPump disconnected" (both) |

Note: the NGA-001 body has no `[unit]` token, so `unit` only reaches the app via `data.unit`.

### Step 7: Build the data payload
- Always: `siteId, siteName, spaceId, deviceId, eventId`.
- `notificationSiteId = payload.parameters.siteId` when present → becomes `data.siteId` in the push.
- A001 with temperature: `type = "space_temperature_reached"`, `temperature`, `unit` (default `F`).
- 🤔 `isNgaEvent = eventType.startsWith('A')`, so any future `A…` code would also get these fields.

### Step 8: Build the SNS message and publish
- `buildSnsPayload(platform, title, body, data)`: iOS → `APNS` + `APNS_SANDBOX`; Android → `GCM`.
- Deep link: `fluidrapool://sites/<siteId>/spaces/<spaceId>` (A001), `fluidrapool://sites/<siteId>` (GEN001, empty spaceId).
- `SNS Publish { TargetArn: endpointArn, MessageStructure: 'json' }`.

### Step 9: Self-heal stale endpoints
- If SNS says the endpoint is disabled or invalid (`isStaleSnsEndpoint`), delete the SNS endpoint and the DynamoDB row. Don't fail the message.

### Step 10: AppSync (GEN001 + userId only)
- After the push attempt succeeds, call `postAlertEvent` so the in-app alert list updates live.
- Never causes a retry. Every error is logged and swallowed.
- 🤔/❓ A001 and GEN001 without `userId` do **not** publish to AppSync. Confirm whether that's intended.

---

## 10. Data Flow

```mermaid
flowchart LR
    subgraph IN["Input"]
        B["SQS body (JSON string)"]
    end
    subgraph T["Transformations"]
        E["NotificationEvent"]
        R["Recipients: userIds"]
        G["willSend?"]
        TP["Template (title/body)"]
        RT["Rendered title/body"]
        DP["NotificationPayload (data)"]
        M["SNS JSON message"]
        AI["AlertEventInput"]
    end
    subgraph READS["Reads"]
        PT[("Preferences table<br/>Scan")]
        RG[("Registration table<br/>Query")]
        TJ["Template JSON + alert map"]
    end
    subgraph WRITES["Writes / external"]
        SNS["SNS Publish"]
        DEL["SNS DeleteEndpoint +<br/>DynamoDB Delete (stale only)"]
        AS["AppSync postAlertEvent"]
        RESP["batchItemFailures"]
    end

    B -->|JSON.parse + validate| E
    E -->|siteId| PT --> R
    E -->|"userId (GEN001)"| R
    R --> RG
    PT --> G
    E --> G
    RG -->|preferredLanguage| TP
    TJ --> TP
    TP -->|placeholders from event| RT
    E --> DP
    RT --> M
    DP --> M
    RG -->|platform, endpointArn| M
    M --> SNS
    SNS -->|stale error| DEL
    E -->|GEN001 + userId| AI --> AS
    SNS -->|transient error| RESP
```

| Aspect | Details |
|---|---|
| Source | SQS message body |
| Transformations | parse → validate → resolve users → gate → template → render → payload → SNS JSON |
| DB reads | Preferences **Scan** (site path), Registration **Query** (every user) |
| DB writes | Only `Delete` on the registration table for stale endpoints |
| External calls | SNS Publish, SNS DeleteEndpoint, AppSync (HTTPS + SigV4) |
| Messaging | SQS in. No SNS topics or EventBridge in this path. No MQTT |
| Final output | Push on the phone, optional AppSync record, `batchItemFailures` |

---

## 11. Dependencies

| Dependency | Purpose | File | Failure impact |
|---|---|---|---|
| SQS `iot2-push-notifications-queue` | Event source | `messaging-stack.ts` | No events → no pushes |
| SQS DLQ `iot2-push-notifications-dlq` | Poison/failed message parking | `messaging-stack.ts` | Lost visibility of failures |
| DynamoDB `IoT2-user-notification-preferences` | Recipients by site plus toggles | `preferencesHelper.ts` | Throws → transient → retry |
| DynamoDB `IoT2-push-notification-registration` | Phones per user | `registrationHelper.ts` | Throws → transient → retry (whole message) |
| SNS (platform endpoints) | Delivery to APNs/FCM | `sendPushNotifications.ts` | Stale → cleanup; other → retry |
| AppSync `postAlertEvent` | Real-time in-app alert (GEN001) | `appsyncNotificationHelper.ts` | Logged only, never retried |
| Templates JSON | Copy text | `src/static/templates/nga-notification-templates.json` | Missing → `TEMPLATE_NOT_FOUND`, push silently not sent |
| Alert map | Code → template ID | `src/services/utils/constants.ts` | Missing code → `TEMPLATE_NOT_FOUND` |
| `winston` logger | JSON logs | `src/services/utils/logger.ts` | – |
| `@smithy/node-http-handler` + `https.Agent keepAlive` | Connection reuse | handler | Performance only |
| `@aws-sdk/signature-v4`, `@aws-crypto/sha256-js`, `credential-provider-node` | AppSync SigV4 | AppSync helper | AppSync publish fails (non-fatal) |
| Global `fetch` | HTTP to AppSync | AppSync helper | Needs Node 18+ (runtime is 22 ✅) |
| VPC networking | Reach AWS APIs from inside the VPC | lambda stack | ❓ Needs NAT or VPC endpoints for DynamoDB, SNS, AppSync |

---

## 12. Configuration

All keys in `config/<NODE_ENV>.json` are copied into **every** Lambda's environment by `createEnvironment()` in the lambda stack. ✅

| Configuration | Used where | Purpose | Impact if wrong |
|---|---|---|---|
| `NODE_ENV` | `logger.ts`, CDK | Log level: `info` for `dev`, `dev-integration`, `test`; **`warn` otherwise** | In stage/prod, **every `logger.info` is hidden**. Only errors and warnings show |
| `APPSYNC_URL` | AppSync helper (read at module load) | GraphQL endpoint | Missing → AppSync skipped with a warning. Wrong → error log, push still sent |
| `AWS_ACCOUNT_REGION` / `AWS_REGION` | AppSync helper | SigV4 region | Wrong region → AppSync 403 (logged) |
| `PUSH_NOTIFICATIONS_QUEUE_NAME` | messaging + IAM stacks | Queue name | Deploy/permission mismatch |
| `PUSH_NOTIFICATIONS_DLQ_NAME` | messaging + IAM stacks | DLQ name | Same |
| `PUSH_NOTIFICATIONS_BATCH_SIZE` (10) | lambda stack | Records per invoke | Larger means more parallel work per invocation |
| `PUSH_NOTIFICATIONS_VISIBILITY_TIMEOUT_SECONDS` (720) | messaging stack | Retry delay / in-flight lock | Shorter than Lambda timeout → duplicate processing |
| `PUSH_NOTIFICATIONS_DLQ_MAX_RECEIVE_COUNT` (3) | messaging stack | Attempts before DLQ | – |
| `PUSH_NOTIFICATIONS_LAMBDA_TIMEOUT_SECONDS` (120) | lambda stack | Lambda timeout | Big site scans may time out → whole batch retried |
| `PUSH_NOTIFICATIONS_LAMBDA_MEMORY_MB` (256) | lambda stack | Memory/CPU | – |
| `VPC_ID` | lambda stack | VPC placement | No egress → all AWS calls time out |
| `PUSH_NOTIFICATIONS_QUEUE_URL` | `processBufferedNotifications` | Producer side | Buffered alerts never arrive |
| Table names | **Hard-coded** enum `dynamoDBTables` in `constants.ts` | Table names | Not env-configurable |
| Templates / alert map | Bundled files | Copy text and mapping | Changes need a redeploy |

No SSM parameters, Secrets Manager reads, or feature flags are used in this path. ✅

---

## 13. AWS Resources

| Resource | Why | When | Input → Output | Permission | Failure cases |
|---|---|---|---|---|---|
| **Lambda** `iot2-0-sendPushNotificationsHandler` | Runs the worker | Per SQS batch | `SQSEvent` → `SQSBatchResponse` | Role `platform-push-notifications-lambda-role` | Timeout → whole batch retried |
| **SQS** queue + DLQ | Decoupling and retries | Continuously | Message → Records | `sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes/ChangeMessageVisibility` | Poison messages → DLQ after 3 |
| **DynamoDB** preferences (`pk=USER#<id>`, `sk=NOTIFICATION_PREFERENCES`) | Recipients and toggles | A001; GEN001 without userId | Scan + filter → items | `dynamodb:Scan` | Throttling → retry |
| **DynamoDB** registration (`userId`, `pushNotificationToken`) | Endpoints | Every recipient | Query → items; Delete on stale | `dynamodb:Query`, `DeleteItem` | Throttling → retry |
| **SNS** platform endpoints | Push delivery | Per registration | `Publish` → `MessageId` | `sns:Publish`, `sns:DeleteEndpoint` | `EndpointDisabled` → cleanup; throttling → retry |
| **AppSync** | Real-time in-app alert | GEN001 + userId | `postAlertEvent(input)` | `appsync:GraphQL` on `apis/*/types/Mutation/fields/postAlertEvent` | Logged, swallowed |
| **CloudWatch Logs** | Logs | Always | winston JSON | `AWSLambdaBasicExecutionRole` | – |
| **VPC / ENI** | Network placement | Always | – | `AWSLambdaVPCAccessExecutionRole` | No egress → timeouts |

Not used in this path: IoT Core, SSM, Secrets Manager, Private CA, S3, EventBridge. (EventBridge only schedules `processBufferedNotifications`.) ✅

---

## 14. Security

**Trust boundaries**

```mermaid
flowchart LR
    P["Producer (❓ other service)"] -- "IAM: sqs:SendMessage" --> Q["SQS"]
    Q -- "IAM role" --> L["Lambda"]
    L -- "IAM role" --> D["DynamoDB"]
    L -- "IAM role" --> S["SNS"]
    L -- "SigV4 / IAM" --> A["AppSync"]
    S -- "APNs/FCM credentials held by SNS platform app" --> PH["Phones"]
```

- **Authentication:** none at the message level. Anyone who can `SendMessage` to the queue can trigger pushes to any site or user. The queue relies only on IAM. ✅ No queue resource policy in the messaging stack. ❓ Who else in the account has `sqs:SendMessage`?
- **Authorization:** the handler doesn't verify that `userId` has access to `siteId`. For GEN001 + `userId`, the producer is fully trusted, and preferences are bypassed by design.
- **Certificates:** APNs/FCM credentials live in the SNS platform applications (`APPLE_PLATFORM*`, `GOOGLE_PLATFORM*` ARNs used at registration time). This Lambda never touches them. ✅
- **IAM:** one role shared by **all** Lambdas in the stack. It's broad: `sns:*Endpoint/Publish` on `*`, `lambda:InvokeFunction` on `function:*`, `secretsmanager:GetSecretValue` on `*`. 🤔 Least-privilege for this Lambda would be `dynamodb:Scan/Query/DeleteItem` on 2 tables, `sns:Publish/DeleteEndpoint`, `appsync:GraphQL`, and the SQS consume actions.
- **Encryption:** SQS, DynamoDB, and SNS use AWS defaults (❓ no explicit KMS config in CDK). AppSync uses HTTPS.
- **Secrets:** `createEnvironment()` copies **all** config keys, including credential-type keys such as `MQ_PASSWORD`, into every Lambda's plaintext environment variables. 🤔 Move them to Secrets Manager.
- **Input validation:** presence only. No type, length, or format checks. Values are inserted into notification text unescaped (they're JSON-encoded by `JSON.stringify`, so no injection into the SNS structure, but arbitrary text can appear in a push).
- **PII in logs:** in dev/test log levels the handler logs the **full event** (`Received event notification`), **full registrations** (push token, endpoint ARN), and **full preferences**. Keep this in mind before raising prod log levels.

---

## 15. Error Handling

### Classification rule ✅
- `PermanentNotificationError` → **log and discard** (message deleted, no retry).
- Any other error that reaches `handler` → **transient** → `batchItemFailures` → retried after 720 s, up to 3 receives, then DLQ.
- Per-endpoint publishes use `Promise.allSettled`. Permanent errors are swallowed. The **first transient error** is re-thrown after all endpoints are tried.

| Error | Cause | Where thrown | User sees | Recovery |
|---|---|---|---|---|
| `INVALID_JSON` | Body isn't JSON | `parseAndValidateEvent` | Nothing | Fix producer; message discarded |
| `INVALID_SCHEMA` `Missing required field: X` | Missing/empty field (spaceId/spaceName for A001) | `parseAndValidateEvent` | Nothing | Fix producer |
| `TEMPLATE_NOT_FOUND` (mapping) | `eventType` not in `alertToNotificationTemplateMap` | `fetchTemplate` | Nothing; message counted as **success** | Add the mapping and redeploy |
| `TEMPLATE_NOT_FOUND` (language) | No template in language or `en` | `fetchTemplate` | Nothing | Add the template |
| DynamoDB Scan/Query error | Throttling, network, IAM | helpers | Delayed push | Auto-retry ×3 → DLQ |
| SNS stale endpoint (`EndpointDisabledException`, `InvalidParameterValueException`, "no endpoint", "endpoint…disabled") | App uninstalled / token expired | `publishToEndpoint` | Nothing on that phone | Auto cleanup; not retried |
| SNS other error (throttle, 5xx, `AuthorizationError`) | AWS-side or IAM | `publishToEndpoint` | Delayed push / duplicates | Retry ×3 → DLQ |
| Cleanup failure | SNS/DynamoDB delete failed | `deleteStaleRegistration` | – | Logged; retried on the next push |
| AppSync error | Bad URL, 4xx/5xx, GraphQL `errors` | `sendNotificationToAppsync` | No real-time in-app alert | Logged only. **No retry** |
| Lambda timeout | Huge scans or slow network | runtime | Delayed push | **Whole batch** retried |

### Partial failures and duplicates ⚠️ (important)
- There's **no idempotency or deduplication** on `eventId`. ✅
- Users in the site path are processed **sequentially**. If user 3 of 5 hits a transient SNS error, the message is retried and **users 1 and 2 get the push again**.
- Inside one user, phones that succeeded will receive it again on retry.
- GEN001 + userId: if the push fails transiently, AppSync is **not** called (the throw happens first). On retry both run again.
- No rollback. SNS publishes can't be undone.

---

## 16. Logging

> ⚠️ Log level is `info` only when `NODE_ENV` is `dev`, `dev-integration`, or `test`. In any other environment only `warn` and `error` are emitted ✅ (`logger.ts`). Most `[STEP]` and `[TRACE]` lines below **won't appear in prod**.

| Message | Level | When | Meaning / debugging use |
|---|---|---|---|
| `SQS batch received` | info | Start | `recordCount` |
| `Received event notification` | info | After parse | Full event body. Check the exact producer payload |
| `[STEP] Event validation complete` | info | Valid | eventId, eventType, siteId, spaceId, userId |
| `Processing notification event` | info | Routing | Includes `correlationId` |
| `[STEP] GEN001 event with userId — sending directly...` | info | GEN001 direct path | Confirms the preference bypass |
| `[STEP] sendDirectNotificationToUser: bypassing preferences lookup` | info | Same | – |
| `[TRACE][DynamoDB][getPreferencesBySite] response` | info | After scan | `count`, `userIds` |
| `[STEP] Fetched site preferences` | info | After scan | `userCount` |
| `No users have preferences for site, skipping` | info | 0 recipients | **The #1 reason A001 "does nothing"** |
| `[STEP][shouldSendNotification] Starting evaluation` | info | Gate | – |
| `[shouldSendNotification] BLOCKED: category/subCategory did not match any known rule` | info | Unknown category | Producer sent the wrong category |
| `[TRACE][preferences] decision` | info | Gate result | `willSend` |
| `Notification suppressed by preferences` | info | willSend=false | User toggle |
| `No push registrations found for user, skipping` | info | 0 phones | User never registered / logged out |
| `Processing push notification for registration` | info | Per phone | Full registration (platform, language, ARN) |
| `Template not found for preferred language, falling back to English` | info | Non-`en` user | Expected for NGA |
| `Notification message \| apnsContent:` | info | iOS | Exact APNs payload |
| `Push notification published` | info | SNS OK | `messageId`. Proof SNS accepted it |
| `SNS endpoint is stale, cleaning up` | info | Stale | – |
| `Deleted stale SNS endpoint` / `Deleted stale registration record` | info | Cleanup OK | – |
| `Failed to delete stale ...` | error | Cleanup failed | – |
| `Failed to publish notification to endpoint` | **error** | Per-phone failure | Includes `TEMPLATE_NOT_FOUND` messages |
| `Finished processing notification for user` / `...direct notification for user` | info | User done | – |
| `[APPSYNC] 📝 GraphQL Query` | info | Before call | Variables |
| `[APPSYNC] Successfully published to AppSync` | info | OK | – |
| `[APPSYNC] APPSYNC_URL not configured; skipping AppSync publish` | **warn** | Missing config | – |
| `[APPSYNC] AppSync HTTP error` / `GraphQL errors from AppSync` / `Error sending to AppSync` / `Failed to publish to AppSync (non-fatal)` | **error** | AppSync failure | Status and GraphQL errors |
| `Permanent failure, message discarded` | **error** | Permanent | `reason` (`INVALID_JSON`/`INVALID_SCHEMA`) |
| `Transient failure, message will retry` | **error** | Transient | `messageId`, error |
| `SQS batch complete` | info | End | total/failed/succeeded |

### Useful CloudWatch Logs Insights queries
Log group: `/aws/lambda/iot2-0-sendPushNotificationsHandler`

```sql
-- Everything for one alert
fields @timestamp, level, message, @message
| filter @message like /evt-nga-001/
| sort @timestamp asc
```
```sql
-- All A001/GEN001 events received (dev/test log levels)
fields @timestamp, parsed.eventType, parsed.siteId, parsed.userId
| filter message = "Received event notification" and parsed.eventType in ["A001","GEN001"]
```
```sql
-- Failures only (visible in every environment)
fields @timestamp, message, reason, error, messageId
| filter level = "error"
| sort @timestamp desc
```
```sql
-- Sites with no recipients
fields @timestamp, siteId, eventId
| filter message = "No users have preferences for site, skipping"
```

Search terms: `"Push notification published"`, `"Permanent failure"`, `"Transient failure"`, `"TEMPLATE_NOT_FOUND"`, `"suppressed by preferences"`, `"[APPSYNC]"`, `"stale"`.

---

## 17. Common Debugging Guide

### 17.1 A001 sent but nobody gets a push
- **Likely cause:** no preferences row contains `sites.<siteId>` (the user never opened the notification settings screen, so `syncSitesWithAccountInfo` never ran), **or** the `siteId` format differs (UUID vs numeric).
- **Logs:** `[STEP] Fetched site preferences` `userCount: 0`, or `No users have preferences for site`.
- **DB:** preferences table: `pk = USER#<userId>`, `sk = NOTIFICATION_PREFERENCES`. Check that `sites` has a key **exactly equal** to the event's `siteId`.
- **Fix:** call `GET /preferences/{userId}` for the user (it syncs sites), or fix the producer's siteId.
- **Verify:** re-send. Expect `userCount ≥ 1` and `Push notification published`.

### 17.2 Push suppressed
- **Logs:** `[TRACE][preferences] decision willSend:false`, or `BLOCKED: category/subCategory did not match`.
- **Cause:** a user toggle is off, or the producer sent an unknown `category`/`subCategory`.
- **Fix:** correct the producer value, or ask the user to enable the toggle.

### 17.3 "No push registrations found for user"
- **DB:** registration table, `userId = <id>`. Note it's the **raw** id, without the `USER#` prefix.
- **Cause:** the app never called register, or the user logged out (deregister), or a stale endpoint was cleaned.
- **Fix:** re-open the app / re-register.

### 17.4 SNS says published but the phone shows nothing
- **Check:** SNS endpoint attributes (`Enabled`, `Token`), SNS delivery status logs for the platform application (❓ whether delivery logging is enabled), wrong app (Pool vs Pro endpoint), iOS sandbox vs production.
- **Logs:** `Push notification published` with a `messageId`. That's where this Lambda's responsibility ends.

### 17.5 GEN001 text looks wrong ("Kshitij Site  disconnected")
- **Cause:** `payload.parameters.equipment` missing.
- **Fix:** producer must send `equipment`. ❓ Is it the type code (`vsPump`) or a friendly name?

### 17.6 A001 body says "Your Pool has achieved desired temperature"
- **Cause:** `payload.parameters.temperature` missing or empty. The fallback text is used.

### 17.7 GEN001 shows no in-app alert (AppSync)
- **Check:** `event.userId` present? (Without it, AppSync isn't called at all.) `APPSYNC_URL` set? IAM `appsync:GraphQL`? Network egress from the VPC?
- **Logs:** `[APPSYNC] ...` error lines. Look for GraphQL `errors`, such as a schema mismatch on `AlertEventInput`.

### 17.8 Message in DLQ / users get duplicates
- **Cause:** repeated transient failure (SNS throttling, DynamoDB throttling, Lambda timeout on a big scan).
- **Logs:** `Transient failure, message will retry`.
- **Fix:** find the root error, then redrive from the DLQ (SQS console "Start DLQ redrive"). Expect duplicates for users already notified.

### 17.9 Every event discarded with INVALID_SCHEMA
- **Cause:** A001 producer sends empty `spaceId`/`spaceName`, or any producer omits `siteName`/`eventTimestamp`.
- **Logs:** `Permanent failure, message discarded` with `reason: INVALID_SCHEMA`, and the field name in `error`.

### How to reproduce locally
```bash
# Unit tests (mocks DynamoDB/SNS)
npx jest test/sendPushNotifications.test.ts
```
Against a dev account, send a test message (replace the URL and IDs):
```bash
aws sqs send-message \
  --queue-url "https://sqs.<region>.amazonaws.com/<account>/iot2-push-notifications-queue" \
  --message-body file://a001-sample.json
```
⚠️ This sends real pushes to real users of that site. Use a test site.

---

## 18. Performance

| Operation | Cost | Notes |
|---|---|---|
| `getPreferencesBySite` **Scan** | **O(table size)** per A001/GEN001-without-userId event | Reads the whole preferences table on every event (the filter runs after the read, so you pay full RCUs). Biggest bottleneck |
| Users processed **sequentially** | Latency grows with users per site | `for … await` in `processSiteScopedEvent` |
| Registrations Query | 1 per user | Cheap |
| SNS Publish | 1 per phone, parallel per user | SNS account throughput limits apply |
| AppSync | 1 per GEN001 + userId | SigV4 signing + HTTPS |
| Records in a batch | Up to 10 in parallel (`Promise.all`) | 10 parallel scans at once |
| Connection reuse | HTTPS keep-alive agent for DynamoDB and SNS | ✅ Good |
| Template lookup | In-memory `Array.find` | Negligible |
| Caching | Clients reused across warm invocations. No data caching | – |

**Optimisations:**
1. Add a site → user index (GSI or a separate `SITE#<siteId>` / `USER#<userId>` item) and **Query** instead of Scan.
2. Process users with bounded concurrency (for example 5 at a time) instead of strictly sequentially.
3. Add idempotency (for example a DynamoDB conditional put on `eventId#userId#endpoint` with a TTL) to stop duplicate pushes on retry.
4. Optionally set `maxConcurrency` on the event source to protect DynamoDB and SNS.

---

## 19. Sequence Diagram (complete, both alerts)

```mermaid
sequenceDiagram
    autonumber
    participant PR as Producer (❓)
    participant Q as SQS Queue
    participant L as handler
    participant DDB as DynamoDB
    participant SNS as SNS
    participant APN as APNs / FCM
    participant APP as Mobile App
    participant AS as AppSync

    PR->>Q: SendMessage(NotificationEvent)
    Q->>L: SQSEvent (batch ≤ 10)
    L->>L: parseAndValidateEvent
    alt invalid
        L->>L: log "Permanent failure, message discarded"
    else eventType = GEN001 and userId present
        L->>DDB: Query registrations(userId)
        DDB-->>L: registrations
        loop each registration (parallel)
            L->>L: fetchTemplate(GEN001) → NGA-002, render
            L->>SNS: Publish
            alt stale endpoint
                L->>SNS: DeleteEndpoint
                L->>DDB: Delete registration
            else ok
                SNS->>APN: deliver
                APN->>APP: "Kshitij Site vsPump disconnected"
            end
        end
        L->>AS: postAlertEvent (SigV4)
        AS-->>APP: subscription update
    else A001 / GEN001 without userId
        L->>DDB: Scan preferences (sites.siteId exists)
        DDB-->>L: preferences[]
        loop each user (sequential)
            L->>DDB: Query registrations(userId)
            L->>L: shouldSendNotification
            opt willSend
                loop each registration (parallel)
                    L->>L: fetchTemplate → NGA-001 / NGA-002, render
                    L->>SNS: Publish
                    SNS->>APN: deliver
                    APN->>APP: "Your Pool is ready"
                end
            end
        end
    end
    L-->>Q: batchItemFailures (transient only)
    Q->>Q: delete successes, retry failures (×3 → DLQ)
```

---

## 20. Source Code Index

| File | Why it matters | Functions |
|---|---|---|
| `src/handlers/sendPushNotifications/sendPushNotifications.ts` | The worker | `handler`, `parseAndValidateEvent`, `isSpaceScopedEvent`, `processNotificationEvent`, `processSiteScopedEvent`, `processUserNotification`, `sendDirectNotificationToUser`, `publishToEndpoint`, `isStaleSnsEndpoint` |
| `src/services/helpers/preferencesHelper.ts` | Recipients by site | `getPreferencesBySite`, `getPreferences`, `syncSitesWithAccountInfo` (populates sites; called from the GET preferences API) |
| `src/services/helpers/registrationHelper.ts` | Phones and cleanup | `getUserRegistrations`, `deleteStaleRegistration`, `getUsersForDevice` (non-NGA) |
| `src/services/helpers/notificationHelper.ts` | Gate and payload | `shouldSendNotification`, `buildSnsPayload`, `renderTemplate` |
| `src/services/helpers/templateHelper.ts` | Templates | `fetchTemplate`, `findTemplate` |
| `src/services/helpers/appsyncNotificationHelper.ts` | Real-time alert | `publishNotificationToAppSync`, `sendNotificationToAppsync`, `buildTimestampAlertId`, `computeExpiresAt`, `toAwsJsonString`, `safeNumber` |
| `src/services/utils/constants.ts` | Alert map and table names | `alertToNotificationTemplateMap`, `dynamoDBTables` |
| `src/static/templates/nga-notification-templates.json` | NGA-001, NGA-002 text | – |
| `src/types/notification.ts` | Event, registration, payload types; `PermanentNotificationError` | – |
| `src/types/preferences.ts` | Preferences model | – |
| `src/services/utils/logger.ts` | Log level per env | – |
| `lib/platform-fluidra-core-push-notifications-lambda-stack.ts` | Lambda and SQS trigger | `createEnvironment` |
| `lib/platform-fluidra-core-push-notifications-messaging-stack.ts` | Queue and DLQ | – |
| `lib/platform-fluidra-core-push-notifications-iam-role-stack.ts` | Permissions | – |
| `lib/platform-fluidra-core-push-notifications-dynamodb-stack.ts` | Table keys | – |
| `src/handlers/processBufferedNotifications/processBufferedNotifications.ts` | Second producer to the queue | `pushToQueue` |
| `src/handlers/registerDevice/register.ts` | Creates registrations and SNS endpoints | – |
| `test/sendPushNotifications.test.ts` | Has an A001 test; **no GEN001 test** | – |

---

## 21. Learning Guide

**Reading order**
1. `src/types/notification.ts` and `src/types/preferences.ts`: learn the shapes first.
2. `src/services/utils/constants.ts` and `nga-notification-templates.json`: what A001 and GEN001 mean.
3. `sendPushNotifications.ts`, **bottom-up**: `handler` → `processNotificationEvent` → `processSiteScopedEvent` → `processUserNotification` / `sendDirectNotificationToUser` → `publishToEndpoint`.
4. `notificationHelper.ts`: the gate and payload format.
5. `preferencesHelper.getPreferencesBySite`, then `syncSitesWithAccountInfo` (how `sites` gets populated).
6. `registrationHelper.ts`, then `registerDevice/register.ts` (how endpoints get created).
7. `appsyncNotificationHelper.ts`.
8. CDK: messaging stack → lambda stack → IAM stack.
9. `test/sendPushNotifications.test.ts` (`makeNgaBody`, "NGA event handling").

**AWS concepts to learn:** SQS visibility timeout, DLQ, partial batch responses (`ReportBatchItemFailures`), DynamoDB Scan vs Query, SNS mobile push (platform application vs endpoint, `MessageStructure: json`), AppSync IAM auth with SigV4, Lambda in a VPC.

**Data model to understand:**
- Preferences item: `{ pk: "USER#<id>", sk: "NOTIFICATION_PREFERENCES", userId, appNotificationsEnabled, sites: { "<siteUuid>": { enabled, criticalAlerts{equipmentErrors, waterQuality}, siteActivity{equipmentActivity, siteUpdates} } } }`
- Registration item: `{ userId, pushNotificationToken, platform, preferredLanguage, endpointArn, createdAt, updatedAt }`

---

## 22. Cheat Sheet

```
PURPOSE      SQS → find users → check prefs → render template → SNS push (+ AppSync for GEN001)
ENTRY        Lambda iot2-0-sendPushNotificationsHandler · handler() in
             src/handlers/sendPushNotifications/sendPushNotifications.ts
TRIGGER      SQS iot2-push-notifications-queue · batch 10 · partial failures · 3 tries → iot2-push-notifications-dlq

A001         "Desired temperature reached" → NGA-001
             Recipients: Scan prefs where sites.<siteId> exists  (userId ignored)
             Prefs gate: YES · Requires spaceId + spaceName
             Text: "Your <spaceName> is ready" / "Water temperature is now <temp>°"
             data.type = space_temperature_reached, temperature, unit · AppSync: NO
GEN001       "Equipment disconnected" → NGA-002
             userId present → direct send, NO prefs gate, + AppSync postAlertEvent
             userId absent  → same as A001 path (prefs gate, no AppSync)
             Space fields optional · Text: "<siteName> <equipment> disconnected" · deep link to site

KEY FUNCS    parseAndValidateEvent · processSiteScopedEvent · processUserNotification
             sendDirectNotificationToUser · publishToEndpoint · shouldSendNotification
             buildSnsPayload · fetchTemplate · getPreferencesBySite · publishNotificationToAppSync
TABLES       IoT2-user-notification-preferences (pk USER#id, sk NOTIFICATION_PREFERENCES)
             IoT2-push-notification-registration (userId, pushNotificationToken)
ENV          NODE_ENV (log level!) · APPSYNC_URL · AWS_ACCOUNT_REGION
ERRORS       INVALID_JSON / INVALID_SCHEMA → discard · TEMPLATE_NOT_FOUND → silent skip
             SNS stale → cleanup · other SNS / DynamoDB → retry (duplicates possible)
LOGS         "Push notification published" · "No users have preferences for site"
             "suppressed by preferences" · "Permanent failure" · "Transient failure" · "[APPSYNC]"

DEBUG CHECKLIST
 [ ] Event reached the queue? (SQS metrics / "SQS batch received")
 [ ] Passed validation? (no "Permanent failure")
 [ ] Recipients found? (userCount > 0, or userId for GEN001)
 [ ] Prefs allowed it? (willSend true; category/subCategory valid)
 [ ] Registrations exist? (registration table by raw userId)
 [ ] SNS accepted? ("Push notification published" + messageId)
 [ ] Endpoint enabled / correct app (Pool vs Pro) / sandbox vs prod?
 [ ] GEN001 AppSync: userId present, APPSYNC_URL set, no [APPSYNC] errors
 [ ] Prod? → info logs hidden (NODE_ENV not dev/test)
```

---

## 23. Knowledge Check

### Beginner
1. What triggers this Lambda?
2. What does `A001` mean, and which template does it use?
3. What does `GEN001` mean, and which template does it use?
4. Which AWS service actually delivers the push?
5. What's the difference between the preferences table and the registration table?
6. What does the handler return?
7. Which fields are required for A001 but not for GEN001?
8. What happens if the message body isn't valid JSON?
9. What happens when a user's preferred language is `es`?
10. Where do the title/body texts come from?

### Intermediate
1. Why are A001/GEN001 resolved by site instead of `getUsersForDevice`?
2. A user has `appNotificationsEnabled=false`. Do they get A001? GEN001 with their `userId`?
3. What body is sent for A001 when `temperature` is missing?
4. Why does `data.siteId` show `777` while the deep link has a UUID?
5. Which SNS errors trigger cleanup, and what gets deleted?
6. Why is `TEMPLATE_NOT_FOUND` not retried, and how does the message end up?
7. Why don't you see `[STEP]` logs in production?
8. What's the GEN001 deep link and why?
9. Does an AppSync failure cause an SQS retry?
10. What happens to an A001 event whose `category` is `"NGA"`?

### Advanced (scenarios)
1. A site has 5 users. User 4's SNS publish is throttled. What happens to users 1 to 3 on the retry?
2. A GEN001 event arrives without `userId`. Walk through the path and say whether AppSync is called.
3. Product says "A001 never arrives for new users." What's the most likely root cause, and how would you fix it permanently?
4. The preferences table grows to 2M rows. What breaks first, and how would you redesign it?
5. Someone adds `A002` to the alert map. Which code paths does it take, and what bug might appear?
6. A producer sends `eventTimestamp` in milliseconds. What's wrong in AppSync?
7. A user has both the Pool and Pro apps on one phone. What do they receive?
8. The Lambda times out while processing a batch. What happens to the 10 messages?
9. A security review asks "who can make us push to any user?" What's your answer, and how would you mitigate it?
10. You need GEN001 to respect `criticalAlerts.equipmentErrors` even when `userId` is present. What's the minimal change, and which test would you add?

### Answers

**Beginner**
1. The SQS event source mapping on `iot2-push-notifications-queue`.
2. Desired temperature reached → `NGA-001`.
3. Equipment disconnected → `NGA-002`.
4. Amazon SNS (to APNs/FCM).
5. Preferences = who wants what and which sites they have. Registration = which phones and endpoints a user has.
6. `{ batchItemFailures: [...] }` listing message IDs to retry.
7. `spaceId` and `spaceName`.
8. `PermanentNotificationError('INVALID_JSON')`: logged and discarded.
9. It falls back to the `en` template (NGA only has English).
10. `src/static/templates/nga-notification-templates.json`, mapped via `constants.ts`.

**Intermediate**
1. NGA devices aren't in the device→user association table. Users are linked to sites in the preferences table.
2. A001: no (the gate fails). GEN001 with `userId`: **yes**, because preferences are bypassed.
3. `Your <spaceName> has achieved desired temperature`.
4. `buildSnsPayload` uses `notificationSiteId ?? siteId` for `data.siteId`, but the deep link always uses `payload.siteId` (the UUID).
5. `EndpointDisabledException`, `InvalidParameterValueException`, `InvalidParameterException` containing "no endpoint", or a message containing "endpoint" and "disabled". It deletes the SNS endpoint and the DynamoDB registration row.
6. It's a `PermanentNotificationError` caught per endpoint by `allSettled` and not re-thrown, so the message completes as a success. It's only visible as an error log.
7. `logger.ts` sets the level to `warn` unless `NODE_ENV` is dev, dev-integration, or test.
8. `fluidrapool://sites/<siteId>`, because `spaceId` is empty.
9. No. Errors are logged and swallowed (twice: inside the helper and in the caller).
10. `shouldSendNotification` returns `false` (BLOCKED log), so nobody gets it.

**Advanced**
1. User 4's error is re-thrown after its endpoints settle. User 5 is never processed in that attempt. The message is retried, and users 1 to 3 receive **duplicates** (no idempotency).
2. Validate (no space fields needed) → `processSiteScopedEvent` → the `userId` check fails → `getPreferencesBySite` → per-user gate → publish. **AppSync isn't called.**
3. New users have no preferences row with `sites.<siteId>` until `GET /preferences/{userId}` runs `syncSitesWithAccountInfo`. Fix: maintain a site→user mapping from the source of truth (accountInfo) or a GSI, and create default preferences at onboarding.
4. The Scan reads the whole table per event, so latency, RCU cost, and the 120 s timeout break first (whole-batch retries). Redesign: a GSI or adjacency items `SITE#<id>` → users, then Query.
5. `processNotificationEvent` only routes exact `A001`, so `A002` goes to the **device path** (`getUsersForDevice`), which likely finds no users. Separately, `publishToEndpoint` treats it as NGA (`startsWith('A')`). Fix routing, ideally with the planned enum/switch.
6. The helper multiplies by 1000 again, so a ms value like `1790240286000` becomes a date around the year 58,700. `timestamp`, `timestampAlertId`, `createdAt`, and `expiresAt` are all wrong, but nothing throws (still within JS Date range), so the bad record is written silently.
7. Both apps have separate registrations with no app-type field, so both get the push.
8. The handler never returns, so all 10 messages become visible again after 720 s and are retried, including ones already pushed (duplicates).
9. Anyone with `sqs:SendMessage` on the queue (IAM in the account). Mitigate with a queue resource policy restricted to known producer roles, plus validation that `userId` belongs to `siteId`.
10. In `processSiteScopedEvent`, call `getPreferences(userId)` and `shouldSendNotification` before `sendDirectNotificationToUser` (or swap in `processUserNotification(event, userId)`). Add a test asserting that `publish` isn't called when `equipmentErrors=false`, and that AppSync behaviour matches the product decision.

---

## 24. Open Questions

| # | Question | Why it matters |
|---|---|---|
| 1 | Which service(s) produce A001 and GEN001 messages, and what's their exact schema? | `category`/`subCategory`, `equipment`, and `eventTimestamp` units drive behaviour |
| 2 | What `category`/`subCategory` does the producer send for GEN001? | Decides which toggle applies on the site-scan path |
| 3 | Is `payload.parameters.equipment` a type code (`vsPump`) or a user-facing name? | GEN001 text quality |
| 4 | Should A001 and GEN001-without-userId also publish to AppSync? | Feature parity in the in-app feed |
| 5 | Is bypassing preferences for GEN001 + userId an approved product decision? | Users can't opt out |
| 6 | Where are the stage/prod configs (only dev, dev-integration, test exist here)? | Log level, region, AppSync URL |
| 7 | Does the VPC have NAT or VPC endpoints for DynamoDB, SNS, and AppSync? | Otherwise calls time out |
| 8 | Who owns the AppSync API and the `AlertEventInput` schema? | Schema drift breaks the mutation |
| 9 | Is SNS delivery-status logging enabled on the platform applications? | Needed to debug "published but not received" |
| 10 | Should a push go to both the Pool and Pro apps for the same user? | No app-type field on registrations |
| 11 | Should NGA templates have translations? | Currently English only |
| 12 | Does FCM accept a numeric `data.siteId` (777) through SNS's GCM payload? | 🤔 FCM data values are normally strings; verify on Android |

### Known gaps found during analysis
- No unit test covers GEN001 (direct path, AppSync, text rendering).
- `test/templateHelper.test.ts` has 9 failing Orion tests (stale expectations around ORN-E003/E011–E016). They're unrelated to A001/GEN001, but CI may be red.
- TODO comments in the handler: `// add a001 enum` and `// use switch case use a001 and gen001`.
- Redundant `try/catch` around `publishNotificationToAppSync` (the helper never throws). Harmless.
