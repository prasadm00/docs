# AppSync Full Flow (NGA IoT Alert Processor → AppSync → Subscribers) — End-to-End Technical Deep Dive

**Entry point:** `lambda/iot2-nga-iot-alert-processor.ts` → `handler` → step "2) Publish to AppSync (non-fatal)"
**Repositories read:**
- `platform-nga-alert-management` (the publisher side, called "alert repo" below)
- `platform-nga-appsync-services` (the AppSync API side, called "AppSync repo" below)

**Legend**

| Mark | Meaning |
|---|---|
| ✅ Confirmed | Directly visible in code or CDK config I read |
| 🤔 Inference | My reasoning from the code. Not written anywhere |
| ❓ Not confirmed from the provided code | Needs something outside these two repos |

> All IDs and values in examples are made up. No secrets, account IDs or user data are included.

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
13. [Complete revision kit](#13-complete-revision-kit)
14. [Accuracy and open questions](#14-accuracy-and-open-questions)

---

## 1. Purpose and outcome

### The problem in plain words

When a pool or spa device raises an alert, the platform must do two separate things:

1. **Save it** (DynamoDB), so the app can show alert history later.
2. **Tell any app that is open right now**, so the screen updates live, without the app polling.

This document covers the second part: the **real-time publish through AWS AppSync**. AppSync is a managed GraphQL service. It can keep WebSocket connections open to apps, and push data to them when a "mutation" happens.

### Who or what starts it

A batch of records from a **Kinesis Data Stream** triggers the Lambda `iot2-nga-iot-alert-processor-<stage>`. For each record, after the DynamoDB write, the handler calls `publishToAppSync(evt)`. ✅

### What success looks like

- The Lambda signs and sends a GraphQL mutation `postAlertEvent` to the AppSync endpoint.
- AppSync runs the mutation (a pass-through resolver) and returns the same data.
- Because `alertUpdatesSub` is linked to `postAlertEvent`, AppSync pushes the alert to every subscriber whose filter arguments match.

### Important correction to a common assumption

> **"AppSync publish failed (non-fatal)" in the handler does not mean AppSync failures are reliably visible there.**
> The inner function `sendAlertNotificationToAppsync` has its own `try/catch` that **swallows** network errors and never re-throws. GraphQL errors returned in a normal HTTP 200 body are also only logged. So the handler's `catch` fires only for early failures (see [section 7](#7-error-handling-and-failure-scenarios)). ✅

---

## 2. One-minute explanation

> "Device alerts arrive on a Kinesis stream from AWS IoT rules. Our Lambda `iot2-nga-iot-alert-processor` validates each record, writes it to DynamoDB with a conditional put for idempotency, then calls `publishToAppSync`. That builds an `AlertEventInput`, with a sort key `TS#<13-digit-ms>#ALERT#<alertId>`, the timestamp converted to seconds and the payload turned into an AWS JSON string. It then calls `sendAlertNotificationToAppsync`, which signs a `postAlertEvent` GraphQL mutation with SigV4 using the Lambda's IAM role and POSTs it to the AppSync custom domain. In the separate `platform-nga-appsync-services` CDK repo, `postAlertEvent` uses a NONE data source with a VTL resolver that just echoes the input. The schema links the `alertUpdatesSub` subscription to that mutation with `@aws_subscribe`, so AppSync pushes the alert to subscribed apps over WebSocket, filtered by `deviceId`, `siteId` and `userId`. The publish is best-effort. A failure never fails the Kinesis record, because DynamoDB is the source of truth."

---

## 3. Big-picture architecture

### Components

| Component | Where | Responsibility |
|---|---|---|
| AWS IoT Core topic rules (`SystemAlertsRule`, `EquipmentAlertsRule`) | alert repo `lib/alert-mgmt-iot-rules-stack.ts` | Match MQTT alert topics and write to Kinesis, partition key `${deviceId}`. Failed rule actions go to an SQS DLQ |
| Kinesis stream `AlertKinesisStream` | alert repo `lib/alert-mgmt-kinesis-stack.ts` | Buffer alerts. On-demand mode, 24 h retention |
| Lambda `iot2-nga-iot-alert-processor` | alert repo `lambda/iot2-nga-iot-alert-processor.ts` | Validate, write to DynamoDB, publish to AppSync, then handle push |
| `publishToAppSync` | alert repo `lib/shared/utils/alertService.ts` | Build the `AlertEventInput` (convert timestamp, JSON-encode payload, build sort key) |
| `sendAlertNotificationToAppsync` | alert repo `appSync/sendCurrentStatetoAppSync.ts` | Build the GraphQL mutation, sign with SigV4, POST with `fetch` |
| IAM policy `appsync:GraphQL` | alert repo `lib/alert-mgmt-lambda-stack.ts` | Allows the Lambda role to call this AppSync API |
| AppSync GraphQL API `CncAppsyncAPI` | AppSync repo `lib/graphqlApi/graphqlApi.ts` | Hosts schema, auth modes and the custom domain |
| Custom domain `iot2-appsync.fluidra-io.com` | AppSync repo config + `CfnDomainNameApiAssociation` | Friendly URL used by `APPSYNC_URL` |
| `schema.graphql` | AppSync repo `lib/schema/schema.graphql` | Defines `postAlertEvent` and `alertUpdatesSub` |
| NONE data source `NoneDataSource` | AppSync repo `lib/dataSources/noneDataSource.ts` | No backend. Just lets a resolver run and echo data |
| `postAlertEventResolver` (VTL) | AppSync repo `lib/resolvers/postAlertEventResolver.ts` | Copies `input.*` into the payload and returns it as the result |
| Lambda authorizer `nga_custom_lambda_authorizer` | Imported by name in AppSync repo | Default auth for non-IAM callers. Its code is not in these repos |
| Subscribers (mobile / web apps) | Outside both repos | Open WebSocket and call `alertUpdatesSub`. ❓ Not confirmed from the provided code |

### Component diagram

```mermaid
flowchart LR
    DEV["NGA device"] -->|"MQTT alert topic"| IOT["IoT Core rules"]
    IOT -->|"partitionKey deviceId"| KDS["Kinesis AlertKinesisStream"]
    KDS -->|"batch up to 100"| LMB["Lambda iot2-nga-iot-alert-processor"]
    LMB -->|"1 conditional put"| DDB[("DynamoDB alerts table")]
    LMB -->|"2 publishToAppSync"| PUB["sendAlertNotificationToAppsync SigV4 + fetch"]
    PUB -->|"HTTPS POST postAlertEvent"| APS["AppSync CncAppsyncAPI"]
    APS --> RES["VTL resolver on NONE data source"]
    RES -->|"@aws_subscribe fan-out"| SUB["alertUpdatesSub subscribers"]
    LMB -->|"3 push flow"| PUSH["SQS push queue"]
```

### Where the two repos meet

```mermaid
flowchart TB
    subgraph ALERT["platform-nga-alert-management"]
        A1["publishToAppSync"] --> A2["sendAlertNotificationToAppsync"]
        A3["config.appsync graphqlEndpoint + apiId"]
        A4["IAM appsync:GraphQL on apis/apiId/*"]
    end
    subgraph APPS["platform-nga-appsync-services"]
        B1["schema.graphql: postAlertEvent, alertUpdatesSub"]
        B2["postAlertEventResolver VTL"]
        B3["IAM auth mode + Lambda authorizer default"]
    end
    A2 -->|"GraphQL over HTTPS"| B1
    A3 -.->|"must match deployed API"| B3
    A4 -.->|"permits"| B3
    B1 --> B2
```

The only link between the repos is **configuration and the GraphQL contract**. There is no code import. The alert repo hardcodes the mutation text, and the AppSync repo owns the schema. If the schema changes without the publisher changing, nothing in CI catches it. 🤔

---

## 4. Important concepts and terminology

| Term | Simple meaning | Where in code |
|---|---|---|
| **AppSync** | AWS managed GraphQL service with built-in WebSocket pub/sub | AppSync repo |
| **Mutation** | A GraphQL call that "changes something". Here it is the trigger for broadcasting | `postAlertEvent` |
| **Subscription** | A long-lived GraphQL query over WebSocket: "send me future results" | `alertUpdatesSub` |
| **`@aws_subscribe(mutations: [...])`** | Schema directive: "when this mutation runs, deliver its result to this subscription's subscribers" | `schema.graphql` |
| **Resolver** | The code AppSync runs for a field | `postAlertEventResolver.ts` |
| **VTL** | Velocity Template Language. Older resolver format using `$ctx` and `$util` | `postAlertEventResolver.ts` |
| **NONE data source** | A data source that talks to nothing. The resolver output becomes the result | `noneDataSource.ts` |
| **SigV4** | AWS Signature Version 4. A way to sign an HTTP request with IAM credentials | `SignatureV4` in `sendCurrentStatetoAppSync.ts` |
| **IAM auth mode** | AppSync checks the caller's IAM policy (`appsync:GraphQL`) | `AuthorizationType.IAM` |
| **`AWSJSON`** | AppSync scalar. A JSON value sent as a **string** | `payload` field |
| **`AWSTimestamp`** | AppSync scalar. Integer **seconds** since epoch | `timestamp`, `expiresAt` |
| **`timestampAlertId`** | Sort key `TS#<13-digit-ms>#ALERT#<alertId>` | `buildTimestampAlertId` |
| **`siteId` / `spaceId`** | Site and space the alert belongs to. Used for subscription filtering | `AlertEvent` type |
| **Non-fatal** | A failure that is logged but does not fail the Kinesis record | handler `catch` |
| **Subscription filter (classic)** | Subscription argument must equal the same-named field in the mutation result | `alertUpdatesSub(deviceId, siteId, userId)` |

---

## 5. End-to-end flow

### Stage 0. Upstream: how the record gets to the Lambda

| Item | Detail |
|---|---|
| Trigger | Device publishes MQTT on a topic matching `alert/nga/+/system` or `alert/nga/+/equipment/+/+` (from `config/main.json`) ✅ |
| Handler | IoT rules `SELECT *, deviceId as deviceId FROM '<topic filter>'` → Kinesis action, `partitionKey: '${deviceId}'` ✅ |
| Failure | Rule `errorAction` sends the message to an SQS DLQ (`useBase64: false`) ✅ |
| Lambda event source | `KinesisEventSource`: `startingPosition: LATEST`, `batchSize: 100`, `maxBatchingWindow: 2s`, `bisectBatchOnError: true`, `retryAttempts: 3`, `reportBatchItemFailures: true` ✅ |

Same device ID → same partition key → same shard → ordered per device. 🤔

### Stage 1. Decode and validate

| | |
|---|---|
| Handler | `handler` in `iot2-nga-iot-alert-processor.ts` |
| Input | Kinesis `Records[]`, each with base64 `kinesis.data` |
| Does | `decodeKinesisJson` (base64 → UTF-8 → `JSON.parse`), then `validateAlertEvent` |
| Validates | Object; non-empty `deviceType`, `deviceId`, `alertId`; `timestamp` is a positive finite number; `payload` not null/undefined. Missing `payload.alertCode` only warns |
| Failure | Any throw → the record's `sequenceNumber` is added to `batchItemFailures` |

### Stage 2. Write to DynamoDB (precondition for AppSync)

| | |
|---|---|
| Function | `writeToDynamo(evt)` in `alertService.ts` |
| Writes | Item with `timestampAlertId`, `isRead: false`, `expiresAt`, `createdAt` and so on (see [section 6](#6-data-and-state-changes)) |
| Idempotency | `ConditionExpression: attribute_not_exists(deviceId) AND attribute_not_exists(timestampAlertId)` |
| Duplicate | `ConditionalCheckFailedException` → logged "Duplicate event, skipping put" and **the handler continues**, so AppSync is still called ✅ |
| Other DynamoDB error | Re-thrown → record fails → Kinesis retry. AppSync is **not** called |

### Stage 3. `publishToAppSync(evt)` — build the AppSync input

File: `lib/shared/utils/alertService.ts`.

| Step | What happens |
|---|---|
| Guard 1 | If `APPSYNC_URL` empty: warn and **return** (skip silently) |
| Guard 2 | If `AWS_REGION`/`REGION` empty: warn and return |
| Guard 3 | If `siteId` empty: **warn only**. Still publishes. The warning says site-based subscribers may not receive it |
| Sort key | `buildTimestampAlertId(ts, alertId)` → `TS#0001730000000000#ALERT#a-1` style |
| Timestamp | `Math.floor(evt.timestamp / 1000)` (ms → seconds, to fit `AWSTimestamp`) |
| Payload | `toAwsJsonString(evt.payload)`: null → `"null"`; valid JSON string stays as-is; plain string gets `JSON.stringify`; object gets `JSON.stringify` |
| Expiry | `computeExpiresAt(ts)` = ts seconds + `TTL_DAYS` (default 14) days |

Resulting input object (real field names):

```ts
{
  deviceId, timestampAlertId, alertId,
  context: evt.context ?? null,
  createdAt: new Date(evt.timestamp).toISOString(),
  dataModelVersion: evt.dataModelVersion ?? 1,
  deviceType,
  expiresAt,
  isRead: false,
  siteId: evt.siteId ?? null,
  spaceId: evt.spaceId ?? null,
  timestamp: <seconds>,
  payload: <AWS JSON string>
}
```

Explanation: this is the exact shape of `AlertEventInput` in the schema. `userId` is **not set** here. ✅

### Stage 4. `sendAlertNotificationToAppsync` — sign and send

File: `appSync/sendCurrentStatetoAppSync.ts`.

| Step | What happens |
|---|---|
| Config check | Throws `"Missing configuration in environment variables"` if URL/region empty (this throw is **outside** the try/catch, so it propagates) |
| Mutation text | `mutation postAlertEvent($input: AlertEventInput!) { postAlertEvent(input: $input) { deviceId timestampAlertId alertId context createdAt dataModelVersion deviceType expiresAt isRead siteId spaceId timestamp payload } }` |
| Request | `HttpRequest` POST to `url.pathname`, JSON body, headers `Content-Type` and `host` |
| Signing | `SignatureV4` with `service: "appsync"`, `region`, `Sha256`, `credentials: defaultProvider()` (the Lambda's role credentials) |
| Send | `fetch` (`cross-fetch`) with signed headers and body |
| Read | `await fetchResponse.json()`, then logs "Successfully sent to appsync" with the response |
| Errors | `catch` logs the full input and the error, **does not re-throw** |

Note: the selection set does **not** include `userId`. ✅ (see [section 7](#7-error-handling-and-failure-scenarios), subscription gap)

### Stage 5. AppSync receives and resolves (AppSync repo)

| Step | What happens |
|---|---|
| Auth | Request is signed by IAM. API has default auth `LAMBDA` plus additional `IAM`. `postAlertEvent` is annotated `@aws_iam` only, so only IAM callers (backends) can post alerts |
| Authorization | AppSync checks that the caller's role allows `appsync:GraphQL` on `apis/<apiId>/*` |
| Resolver | `postAlertEventResolver`: request template builds `"payload": { deviceId, timestampAlertId, ..., userId }` using `$util.toJson($ctx.args.input.<field>)`. Response template: `$util.toJson($ctx.result)` |
| Data source | `NoneDataSource`. No database write in AppSync. The payload becomes the result |
| Return | HTTP 200 with `data.postAlertEvent` containing the selected fields |

### Stage 6. Fan-out to subscribers

| Step | What happens |
|---|---|
| Link | `alertUpdatesSub(deviceId: String, siteId: String, userId: String): AlertEvent @aws_subscribe(mutations: ["postAlertEvent"])` |
| Matching | For each open subscription of this type, AppSync compares the subscription arguments to fields in the mutation **result**. Arguments the subscriber omitted are not filtered |
| Delivery | AppSync pushes the matching subscribers the fields they asked for, over WebSocket |
| No subscribers | The mutation still succeeds. Nothing is delivered. No error |

This matching rule comes from the AppSync repo README ("Input in, output out"). It is AppSync's built-in behavior. The code in this repo does not implement it. ✅ (README) / ❓ (behavior itself is AWS-managed)

### Sequence diagram (main successful path)

```mermaid
sequenceDiagram
    autonumber
    participant K as Kinesis
    participant H as handler
    participant S as alertService
    participant P as sendAlertNotificationToAppsync
    participant A as AppSync CncAppsyncAPI
    participant R as postAlertEvent resolver
    participant C as Subscriber app

    C->>A: subscribe alertUpdatesSub with siteId filter
    K->>H: batch of Kinesis records
    H->>H: decodeKinesisJson + validateAlertEvent
    H->>S: writeToDynamo
    S-->>H: stored or duplicate
    H->>S: publishToAppSync(evt)
    S->>S: build AlertEventInput
    S->>P: input, APPSYNC_URL, REGION
    P->>P: SigV4 sign with Lambda role
    P->>A: POST mutation postAlertEvent
    A->>R: resolve on NONE data source
    R-->>A: echo of input
    A-->>P: 200 data.postAlertEvent
    A-->>C: push AlertEvent where args match
    P-->>H: returns normally
    H->>H: continue to push notification step
```

### Branch diagram (what stops or skips the publish)

```mermaid
flowchart TD
    A["publishToAppSync called"] --> B{"APPSYNC_URL set?"}
    B -- no --> X1["warn and return"]
    B -- yes --> C{"Region set?"}
    C -- no --> X2["warn and return"]
    C -- yes --> D{"siteId set?"}
    D -- no --> W["warn, continue"]
    D -- yes --> E["build input"]
    W --> E
    E --> F["sendAlertNotificationToAppsync"]
    F --> G{"Network or sign error?"}
    G -- yes --> L["log error, swallow"]
    G -- no --> H{"HTTP 200 with GraphQL errors?"}
    H -- yes --> L2["logged as success, not detected"]
    H -- no --> OK["delivered to subscribers"]
```

### Stage 7. After the publish

The handler continues to step 3 (push notification eligibility, enrichment, SQS). This is outside the AppSync flow. See `docs/nga-gen001-a001-alert-flow-deep-dive.md`. One consequence worth noting: the AppSync publish happens **before** site/space enrichment, so AppSync receives the `siteId` and `spaceId` as they arrived from the device, not the enriched `siteUuid` / `spaceUuid`. ✅ (order in the handler; `evt.siteId` is overwritten later at `evt.siteId = details.siteUuid`)

---

## 6. Data and state changes

### Field mapping across the three shapes

| Field | Kinesis event (`AlertEvent`) | DynamoDB item | AppSync `AlertEventInput` |
|---|---|---|---|
| `deviceId` | string | same | same |
| `alertId` | string | same | same |
| `timestamp` | **epoch ms** number | **ms** | **seconds** (`floor(ms/1000)`) |
| `timestampAlertId` | not present | `TS#<13-digit ms>#ALERT#<alertId>` | same value |
| `createdAt` | not present | ISO string | ISO string |
| `payload` | object | object (native map) | **JSON string** (`AWSJSON`) |
| `siteId`, `spaceId` | optional | `?? null` | `?? null` |
| `context` | optional | as given | `?? null` |
| `dataModelVersion` | optional | `?? 1` | `?? 1` |
| `isRead` | not present | `false` | `false` |
| `expiresAt` | not present | seconds, TTL 14 d default | same |
| `alertCode`, `category`, `subCategory` | optional | stored if present | **not sent** |
| `userId` | optional | not stored | **not sent** |

### Schema in the AppSync repo

```graphql
type AlertEvent @aws_iam {
  deviceId: String!  timestampAlertId: String!  alertId: String!
  context: String  createdAt: String  dataModelVersion: Int  deviceType: String
  expiresAt: AWSTimestamp  isRead: Boolean  siteId: String  spaceId: String
  timestamp: AWSTimestamp  payload: AWSJSON  userId: String
}
```

Explanation: `AlertEvent` is both the mutation's return type and the subscription's payload type. The required fields (`!`) are `deviceId`, `timestampAlertId`, `alertId`. If any is missing, AppSync rejects the call with a GraphQL error. ✅

### Example

Input (decoded Kinesis record, made-up):

```json
{
  "deviceType": "pump", "deviceId": "dev-001", "alertId": "alert-abc",
  "siteId": "site-1", "timestamp": 1730000000123,
  "payload": { "alertCode": "GEN001", "parameters": { "space": "Pool" } }
}
```

Variables sent to AppSync (derived from the code):

```json
{
  "deviceId": "dev-001",
  "timestampAlertId": "TS#1730000000123#ALERT#alert-abc",
  "alertId": "alert-abc",
  "context": null,
  "createdAt": "2024-10-27T03:33:20.123Z",
  "dataModelVersion": 1,
  "deviceType": "pump",
  "expiresAt": 1731209600,
  "isRead": false,
  "siteId": "site-1",
  "spaceId": null,
  "timestamp": 1730000000,
  "payload": "{\"alertCode\":\"GEN001\",\"parameters\":{\"space\":\"Pool\"}}"
}
```

Expected AppSync response (shape): `{ "data": { "postAlertEvent": { ...same selected fields... } } }`.

### State

There is **no status lifecycle** for the AppSync publish. AppSync stores nothing (NONE data source). The only state field is `isRead`, which is always `false` at publish time. A state diagram is not applicable. ✅

---

## 7. Error handling and failure scenarios

| Scenario | What the code does | Result |
|---|---|---|
| `APPSYNC_URL` or region missing | `publishToAppSync` warns and returns | Silent skip, record succeeds |
| `siteId` missing | Warns, still publishes | Delivered, but site-filtered subscribers will not match |
| Invalid `APPSYNC_URL` (`new URL` throws) or empty config in `sendAlertNotificationToAppsync` | Throws before the inner try | Handler `catch` logs "AppSync publish failed (non-fatal)". Record still succeeds |
| Signing failure, network error, DNS error, TLS error, non-JSON body | Inner `catch` logs two errors and swallows | Handler never sees it. **No retry** |
| AppSync returns HTTP 200 with `errors` (schema validation, auth denied returns 401 or similar) | Body is parsed and logged under "Successfully sent to appsync" | **Not detected as a failure** |
| AppSync slow or hanging | `fetch` has no explicit timeout in the code | Bounded only by the Lambda timeout (30 s) |
| No subscribers online | Mutation succeeds | Nothing delivered. No replay |
| Subscriber offline or reconnecting | ❓ Not confirmed from the provided code | AppSync does not store missed events (NONE data source). Apps should read missed alerts from the alerts table API 🤔 |
| DynamoDB duplicate | Skip put, **still publish** | Subscribers may receive the same alert again |
| Lambda crash or timeout mid-batch | Kinesis retries the batch (`retryAttempts: 3`, `bisectBatchOnError`) | Reprocessed records re-publish to AppSync, so duplicates are possible 🤔 |
| Retries exhausted | No `onFailure` destination appears in the `KinesisEventSource` config | ❓ Not confirmed what happens to the records afterward (the function-level `deadLetterQueue` applies to async invokes, not stream sources 🤔) |

### Subscription gap for `userId` (confirmed from both repos)

- `alertUpdatesSub` accepts `userId`, and the AppSync README says the schema's `AlertEvent` was fixed to include `userId` so filtering works.
- But the alert repo's mutation selection set has **no `userId`**, and `publishToAppSync` never sets `userId` on the input.
- So with this publisher, a subscriber that filters by `userId` would not receive these alerts. A subscriber filtering by `deviceId` or `siteId` can. ✅ (code) / 🤔 (impact for a given app version)

The AppSync README itself says the publisher repo must add `userId` to the selection set. The NGA processor path shows it has not been done here. ✅

### Dead code

`appSync/alertSyncAppPublisher.ts` is a second Lambda-style handler that calls the same sender. Nothing in `lib/`, `bin/`, `lambda/` or `services/` references it, and no CDK `entry` points to it. It is not part of the live flow. ✅ (by search)

### Other callers (not the NGA processor)

`services/orionHelper.ts` and `services/rioHelper.ts` also call `publishToAppSync`. So the same AppSync path is shared by Orion and Rio alerts. ✅

---

## 8. Security and reliability

| Topic | What the code shows |
|---|---|
| Caller authentication | SigV4 using `defaultProvider()` credentials, so the Lambda execution role. No static keys in code ✅ |
| Caller authorization (IAM) | `appsync:GraphQL` on `arn:aws:appsync:<region>:<account>:apis/<apiId>/*` in `alert-mgmt-lambda-stack.ts` ✅. Wildcard covers all types and fields of that API 🤔 |
| API-side authorization | `postAlertEvent` and `AlertEvent` are `@aws_iam`. Non-IAM users cannot post alerts ✅ |
| Default auth for apps | Lambda authorizer `nga_custom_lambda_authorizer`. Imported by name, code not here ❓ |
| Subscriber access to `alertUpdatesSub` | The field has no auth directive, so it falls to the default (Lambda) mode, while its return type `AlertEvent` is `@aws_iam` only. ❓ Not confirmed from the provided code how apps are authorized to receive `AlertEvent` (needs the authorizer and app auth setup) |
| Network | Lambda runs in a VPC, private subnets with egress, so AppSync is reached over the internet path (NAT) 🤔 ✅ for `PRIVATE_WITH_EGRESS` |
| Transport | HTTPS endpoint from config ✅ |
| Secrets | None for AppSync. The DB secret is used for other flows |
| Input validation | Handler validates the event. GraphQL types validate again on AppSync |
| Idempotency | DynamoDB conditional put. **Not** applied to AppSync, so duplicates are possible |
| Sensitive logging | `logger.info("GraphQL variables:", ...)` logs the entire payload at info level, and the error path logs the whole input. Payload could contain site or user data. Review log policy ⚠️ |
| Deployment control | CI uses `cdk deploy --all --require-approval never` (AppSync README), so IAM changes are not gated by a prompt |
| Environment endpoints | `main.json` and `dev.json` hold `graphqlEndpoint` and `apiId`. These are config values, not secrets |

---

## 9. Observability and testing

### Logs (all CloudWatch via Lambda)

| Message | Where | Meaning |
|---|---|---|
| `APPSYNC_URL missing; skipping AppSync publish` | `publishToAppSync` | Env var not set |
| `siteId missing; AppSync site-based subscription may not receive event` | `publishToAppSync` | Warning with `deviceId`, `alertId`, `alertCode` |
| `GraphQL variables:` | sender | Full input logged |
| `Successfully sent to appsync` | sender | **Printed even if the response contains `errors`** |
| `Published to AppSync` | `publishToAppSync` | Printed after the sender returns, **even if the sender swallowed an error** |
| `Error sending data to AppSync:` / `Appsync Error in sending alert notification` | sender | Real failure. Search these for debugging |
| `AppSync publish failed (non-fatal):` | handler | Early failures only |

Metrics, traces and alarms for AppSync publish: ❓ Not confirmed from the provided code. AppSync has `xrayEnabled: false` ✅. No custom metric is emitted. 🤔 CloudWatch AppSync metrics (4XX, 5XX, latency) would exist by default in AWS, but no alarm is defined in these repos.

### Existing tests

Alert repo:

| Test file | Covers |
|---|---|
| `test/iot-alert-processor.test.ts` (`describe("AppSync publish")`) | Publishes after DynamoDB write; record does not fail when AppSync rejects (Error and string); input has `isRead false`, `deviceType`, `siteId`, numeric `timestamp`, `timestampAlertId` format |
| `test/alertService.test.ts` | `publishToAppSync` input, skip when URL or region missing, still publishes without `siteId`, null `spaceId`, payload serialisation (null, JSON string, plain string) |

AppSync repo:

| Test file | Covers |
|---|---|
| `test/lib/resolvers/resolvers.test.ts` | `postAlertEventResolver` returns `Mutation` / `postAlertEvent` and templates (with mocked `MappingTemplate`) |
| `test/lib/graphqlApi/graphqlApi.test.ts` | API created with Lambda default auth |

### Gaps

- No test for `sendCurrentStatetoAppSync.ts` itself (signing, GraphQL error body, swallow behavior). The processor tests mock it away.
- No contract test between the hardcoded mutation and `schema.graphql`.
- No test for VTL output content, only the resolver shape.
- No test for the missing `userId` path.
- No end-to-end test with a real subscription.

Useful test cases to add: GraphQL `errors` in a 200 body should be detected; `fetch` timeout; selection set includes `userId` when needed; duplicate DynamoDB event publishes once.

---

## 10. Important design decisions and trade-offs

| Decision | Benefit | Cost or risk | Rationale |
|---|---|---|---|
| Publish **after** DynamoDB write | History is the source of truth. A live-update failure cannot lose data | An alert can be stored but not pushed live | ✅ comment "non-fatal"; 🤔 intent |
| Failure is non-fatal | Kinesis batch is not retried because a UI notification failed | Silent loss of live events, no retry | ✅ comment; 🤔 trade-off |
| Inner function swallows errors | Never blocks the Lambda | Handler `catch` is mostly unreachable, hides failures, no alerting | 🤔 |
| NONE data source + pass-through resolver | No extra database or Lambda. Lowest latency and cost. AppSync is a pure pub/sub relay | No persistence or replay in AppSync | 🤔 |
| `@aws_subscribe` classic filtering | Zero code for filtering | Filters must be fields of the result and must be selected. This caused the `userId` bug (AppSync README) | ✅ (README case study) |
| IAM auth for publishers | No tokens to manage. Role-based | Wildcard `apis/<id>/*` is broad | ✅ code |
| Payload as `AWSJSON` string | Flexible payload structure across alert types | Consumers must parse. Needs `toAwsJsonString` care | ✅ code |
| Seconds vs milliseconds conversion | Matches `AWSTimestamp` | Two units across DynamoDB and AppSync can confuse | ✅ code |
| Two repos | Independent deploys of API and publisher | Schema/mutation drift, no shared contract | 🤔 |
| Publish before enrichment | Fast, small live update | Live event lacks enriched `siteUuid`, `spaceUuid`, `category` | ✅ order; 🤔 intent |

Alternatives an interviewer may raise: publish to SNS or EventBridge and let another service call AppSync; use DynamoDB Streams to trigger the publish so it only happens after a successful write and is retried; add an outbox pattern; add an `onFailure` SQS destination on the Kinesis source; detect GraphQL `errors` and fail or retry.

---

## 11. Code map

| File | Function / config | Responsibility |
|---|---|---|
| `platform-nga-alert-management/lambda/iot2-nga-iot-alert-processor.ts` | `handler`, `validateAlertEvent` | Entry. Validates, writes to DynamoDB, calls `publishToAppSync` in a try/catch |
| `.../lib/shared/utils/alertService.ts` | `publishToAppSync` | Guards, builds `AlertEventInput`, calls sender |
| same | `buildTimestampAlertId`, `computeExpiresAt`, `toAwsJsonString`, `writeToDynamo`, `isConditionalCheckFailed` | Helpers and idempotent write |
| `.../appSync/sendCurrentStatetoAppSync.ts` | `sendAlertNotificationToAppsync` | Builds the mutation, signs with SigV4, POSTs, logs, swallows errors |
| `.../appSync/alertSyncAppPublisher.ts` | `handler` | Unused alternative publisher. Not wired |
| `.../lib/alert-mgmt-lambda-stack.ts` | `AlertProcessorFn`, `KinesisEventSource`, env `APPSYNC_URL`, `appsync:GraphQL` policy | Deploy config, retries and IAM |
| `.../lib/alert-mgmt-iam-stack.ts` | `alertProcessorRole` policy | Another `appsync:GraphQL` grant |
| `.../lib/alert-mgmt-iot-rules-stack.ts` | `SystemAlertsRule`, `EquipmentAlertsRule` | IoT → Kinesis |
| `.../lib/alert-mgmt-kinesis-stack.ts` | `AlertKinesisStream` | Stream definition |
| `.../config/main.json`, `dev.json`, `bin/platform-nga-alert-management.ts` | `appsync.graphqlEndpoint`, `appsync.apiId` | Endpoint and API ID per stage. Build fails if `apiId` missing |
| `.../services/orionHelper.ts`, `rioHelper.ts` | calls to `publishToAppSync` | Other alert sources sharing the same path |
| `platform-nga-appsync-services/lib/platform-nga-appsync-services-stack.ts` | `PlatformNgaAppsyncServicesStack` | Wires authorizer, API, data source and resolvers |
| `.../lib/graphqlApi/graphqlApi.ts` | `createGraphqlApi` | API with Lambda default auth, IAM additional auth, custom domain association |
| `.../lib/lambdaFunctions/lambdaAuthorizer.ts` | `createLambdaAuthorizer` | Imports existing authorizer function by name |
| `.../lib/dataSources/noneDataSource.ts` | `createNoneDataSource` | NONE data source |
| `.../lib/schema/schema.graphql` | `AlertEvent`, `AlertEventInput`, `Mutation.postAlertEvent`, `Subscription.alertUpdatesSub` | The contract and the subscription link |
| `.../lib/resolvers/postAlertEventResolver.ts` | `postAlertEventResolver` | VTL request and response templates |
| `.../lib/resolvers/alertUpdateSubResolver.ts` | `alertUpdatesSubResolver` | **Not wired** into the stack. Would filter only on `deviceId` |
| `.../lib/config/main.json`, `config.ts` | `customDomainName`, `lambdaAuthorizerName` | Environment config |
| `.../.github/workflows/main.yml` | deploy job | `cdk deploy`, auto on push to `dev`, manual for others |

---

## 12. Interview questions and answers

### Q1. Walk me through how an alert gets to the app in real time.
**Answer (say aloud):** "Alerts land on Kinesis from IoT rules. Our processor Lambda validates the record, writes it to DynamoDB with a conditional put, then calls AppSync. It sends a signed `postAlertEvent` mutation. AppSync has a pass-through resolver, and the schema ties the `alertUpdatesSub` subscription to that mutation, so AppSync pushes the alert to subscribed apps over WebSocket."
**Follow-ups:** Why a mutation to publish? What is a NONE data source? How do you filter?
**Mention:** `timestampAlertId`, seconds vs ms, `AWSJSON`, SigV4.

### Q2. Why is the AppSync publish non-fatal?
**Answer:** "DynamoDB is the source of truth. A failed UI push should not make Kinesis retry the whole batch. So the handler catches errors from `publishToAppSync` and continues."
**Follow-ups:** What do you lose? Is it actually caught?
**Mention:** The inner sender already swallows errors, so most failures are only logged, and GraphQL `errors` inside a 200 are not detected. There are no retries. ⚠️ Be honest that this is a gap.

### Q3. How does authentication work for the publish?
**Answer:** "The Lambda's execution role signs the request with SigV4. The role has `appsync:GraphQL` on the API's ARN. The AppSync API has Lambda default auth and IAM as an additional mode, and `postAlertEvent` is `@aws_iam` only."
**Follow-ups:** Least privilege? How do apps authenticate? 
**Mention:** The wildcard `apis/<id>/*`. App auth: ❓ answer only what you know ([add your exact contribution]).

### Q4. How do you avoid duplicate alerts?
**Answer:** "DynamoDB uses `attribute_not_exists` on `deviceId` and `timestampAlertId`, so duplicates are skipped. But the AppSync publish still happens for duplicates, and on batch retries, so subscribers can see duplicates. The `timestampAlertId` lets clients dedupe."
**Follow-up:** How would you fix it? Publish only on a successful new insert, or use a DynamoDB Stream.
⚠️ "Clients dedupe" is my inference, not confirmed.

### Q5. A subscriber says they get no alerts. How do you debug?
**Answer:** "First check Lambda logs for `Error sending data to AppSync`, `APPSYNC_URL missing`, and `siteId missing`. Then confirm the subscription args match fields in the result. A publish with no matching subscriber still succeeds. Specifically, `userId` was a known case: it must be on the `AlertEvent` output type and selected by the mutation."
**Mention:** In this code the processor never sends `userId`.

### Q6. Why a NONE data source?
**Answer:** "We only need AppSync as a relay. Persistence is in DynamoDB. A NONE data source avoids an extra backend and keeps latency low."
**Follow-up:** What do you lose? Replay and history in AppSync.

### Q7. Why is `timestamp` in seconds for AppSync but in milliseconds in the stream?
**Answer:** "`AWSTimestamp` is integer seconds, so `publishToAppSync` uses `Math.floor(ms/1000)`. The `timestampAlertId` keeps the 13-digit millisecond value so the sort key stays unique and sortable."

### Q8. What happens if AppSync is down or slow?
**Answer:** "Errors are logged and swallowed, so the alert is stored but not pushed live. There is no explicit `fetch` timeout, so a hang is bounded by the 30 s Lambda timeout. In a batch of up to 100, that could time out the Lambda and cause a retry."
⚠️ The last point is my inference.

### Q9. Scalability?
**Answer:** "Kinesis is on-demand. Lambda processes records in a batch **sequentially**, one `await` per record, so AppSync latency adds up per batch. AppSync scales the WebSocket fan-out. I would consider limiting concurrency or batching if latency grows."
Mention: Sequential `for...of` loop ✅. AppSync limits ❓ not in code.

### Q10. How is the AppSync API deployed?
**Answer:** "CDK in `platform-nga-appsync-services`. GitHub Actions deploys automatically on push to `dev` and manually for other environments, using `cdk deploy --all`."

### Q11. What was your contribution?
**Answer:** "[add your exact contribution]". Do not claim the `userId` fix or design unless you made it.

### Q12. What would you improve?
**Answer points:** Detect GraphQL `errors` and add a timeout; add `userId` or confirm it is not needed; publish only for new inserts; add a metric and alarm on failures; add a contract test between mutation and schema; avoid logging whole payloads; wire or delete `alertSyncAppPublisher.ts` and `alertUpdateSubResolver.ts`.

---

## 13. Complete revision kit

### A. One-page flow recap

1. **Kinesis → Lambda**: `handler` receives up to 100 records (`batchSize: 100`).
2. **Validate**: `decodeKinesisJson`, `validateAlertEvent` (deviceType, deviceId, alertId, timestamp ms, payload).
3. **Store**: `writeToDynamo` with `attribute_not_exists` condition. Duplicate is skipped.
4. **Build**: `publishToAppSync` → `AlertEventInput` (`timestampAlertId`, seconds timestamp, `AWSJSON` payload, `isRead false`).
5. **Sign and send**: `sendAlertNotificationToAppsync` → SigV4, `postAlertEvent` mutation to `APPSYNC_URL`.
6. **Resolve**: `postAlertEventResolver` (VTL) on `NoneDataSource` echoes the input.
7. **Fan-out**: `alertUpdatesSub` with `@aws_subscribe(mutations:["postAlertEvent"])` pushes to subscribers whose `deviceId`/`siteId`/`userId` args match.
8. **Continue**: push-notification step. AppSync errors never fail the record.

### B. Visual maps

```mermaid
mindmap
  root((AppSync flow))
    Publisher
      handler step 2
      publishToAppSync
      sendAlertNotificationToAppsync
      SigV4 + IAM role
    AppSync API
      CncAppsyncAPI
      Lambda default auth
      IAM additional auth
      postAlertEvent aws_iam
      NONE data source
      VTL resolver
    Subscribers
      alertUpdatesSub
      deviceId siteId userId
      aws_subscribe
    Data
      timestampAlertId
      seconds vs ms
      AWSJSON payload
    Risks
      errors swallowed
      duplicates
      no userId sent
      no replay
```

```mermaid
flowchart LR
    S["Kinesis record"] --> V{"valid?"}
    V -- no --> F["batchItemFailures"]
    V -- yes --> D["DynamoDB put"]
    D -->|"dup"| P
    D -->|"ok"| P["publishToAppSync"]
    D -->|"other error"| F
    P --> G{"URL and region?"}
    G -- no --> N["skip"]
    G -- yes --> M["POST postAlertEvent"]
    M --> R["resolver echo"]
    R --> U["subscribers matching args"]
    M -->|"error"| L["log only"]
```

No state diagram applies (see section 6).

### C. Key components and data

| Component | Job |
|---|---|
| `publishToAppSync` | Build input |
| `sendAlertNotificationToAppsync` | Sign, send, swallow errors |
| `postAlertEventResolver` | Echo input |
| `schema.graphql` | `@aws_subscribe` link and types |
| `nga_custom_lambda_authorizer` | Default auth (code elsewhere) |

Remember: `deviceId`, `alertId`, `timestampAlertId = TS#<13-digit ms>#ALERT#<alertId>`, `timestamp` (seconds in AppSync), `siteId`, `spaceId`, `payload` (JSON string), `isRead=false`, `expiresAt`, `APPSYNC_URL`, `appsync.apiId`.

### D. Failure and recovery recap

| Failure | Handling | Recovery |
|---|---|---|
| Config missing | Warn and skip | None. Fix env var |
| Network or sign error | Swallowed and logged | None. No retry ❓ |
| GraphQL `errors` in 200 | Logged as success | None, not detected |
| No subscribers | Success, no delivery | None. No replay |
| DynamoDB duplicate | Skip put, still publish | Duplicates possible |
| Lambda failure | Kinesis retry 3x with bisect | Re-publish may duplicate. Final fate of exhausted records ❓ |

### E. Five facts to remember

1. The publish happens **after** the DynamoDB write and **before** push enrichment.
2. `sendAlertNotificationToAppsync` swallows errors, so the handler's "non-fatal" catch rarely fires.
3. AppSync gets **seconds**, DynamoDB gets **milliseconds**. Payload is a JSON **string**.
4. `postAlertEvent` is `@aws_iam` only and uses a NONE data source. AppSync stores nothing.
5. The NGA processor does not send or select `userId`, so `userId`-filtered subscriptions will not match.

### F. Active-recall quiz

1. Which function builds the AppSync input, and which one sends it?
2. How is the request authenticated?
3. What links `postAlertEvent` to `alertUpdatesSub`?
4. What is a NONE data source and why is it used here?
5. Does a failed AppSync call fail the Kinesis record? Why or why not?
6. What are the units of `timestamp` in DynamoDB and in AppSync?
7. What is missing from the NGA processor's mutation for `userId` subscriptions?
8. What happens on a DynamoDB duplicate?

#### Check your answers

1. `publishToAppSync` (alertService.ts) builds. `sendAlertNotificationToAppsync` (sendCurrentStatetoAppSync.ts) sends.
2. SigV4 signing with the Lambda role credentials, service `appsync`. Role has `appsync:GraphQL`.
3. `@aws_subscribe(mutations: ["postAlertEvent"])` on `alertUpdatesSub` in `schema.graphql`.
4. A data source with no backend. The VTL resolver output is the result. AppSync is only a relay.
5. No. Errors are caught, mostly inside the sender. DynamoDB is the source of truth.
6. DynamoDB: milliseconds. AppSync: seconds (`AWSTimestamp`). `timestampAlertId` uses 13-digit ms.
7. `userId` is neither set on the input nor in the selection set.
8. Put is skipped via `ConditionalCheckFailedException`. The handler still publishes to AppSync.

### G. Interview refresh

**30 seconds:** "After the Lambda stores an alert in DynamoDB, it sends a SigV4-signed `postAlertEvent` mutation to AppSync. AppSync has a pass-through resolver and a schema that links `alertUpdatesSub` to that mutation, so subscribed apps get the alert in real time. It is best-effort and never fails the record."

**1 minute:** Use section 2.

**Follow-ups:**
- *Is it reliable?* No retry, errors swallowed, no replay. DynamoDB is the source of truth, so apps can reload history. (Replay path ❓.)
- *How is it secured?* IAM SigV4, role limited to the API ARN, `@aws_iam` on the mutation.
- *How would you improve it?* Detect GraphQL errors, add timeout and metrics, avoid duplicates, add contract tests.

---

## 14. Accuracy and open questions

| Item | Status | What is needed to confirm |
|---|---|---|
| How subscribing apps authenticate for `alertUpdatesSub` and read `AlertEvent` (typed `@aws_iam`) | ❓ Not confirmed from the provided code | Authorizer code, app auth config, deployed schema permissions |
| Authorizer logic (`nga_custom_lambda_authorizer`) | ❓ | Its own repository |
| Whether `userId` is intentionally absent from the NGA processor publish | ❓ | Product decision, or the Orion/Rio paths' behavior in `orionHelper.ts` / `rioHelper.ts` |
| What happens to Kinesis records after retries are exhausted | ❓ | Deployed Lambda event source mapping config (`onFailure`, `maximumRecordAgeInSeconds`) |
| AppSync CloudWatch metrics and alarms | ❓ | Account-level monitoring config |
| How apps recover missed alerts after reconnect | ❓ | Mobile/web app code and the `get-alerts-by-siteID` API |
| Actual `fetch` timeout/retry behavior of `cross-fetch` | ❓ | Library docs. No timeout is set in the code |
| Behavior of AppSync fan-out filtering | ✅ per repo README, but AWS-managed | AWS AppSync docs |
| `alertUpdateSubResolver.ts` wiring | ✅ Not wired | `platform-nga-appsync-services-stack.ts` |
| `alertSyncAppPublisher.ts` usage | ✅ Not referenced | Repo-wide search done |
| `.history/` and compiled `.js` files | Ignored. Source is the `.ts` files | n/a |
