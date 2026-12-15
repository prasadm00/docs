# CnC Send-Command — End-to-End Technical Deep Dive

> **Scope:** the in-house Command and Control (CnC) command lifecycle: a client sends a command, the cloud stores it and delivers it to the device, and the device's reply comes back to the client.
> **Out of scope:** the schedule features (HPB / EXR / VRR / CYCR / ORN), `exrShadowSync`, `listSchedules`, and the older CDF-based variant (`resources/cdfbased`). They are mentioned only where they share code with this flow.
> **Basis:** everything below comes from reading this repository (`platform-nga-cnc-api`). Where the code does not say, the text says **"Not confirmed from the provided code."**

---

## 1. Purpose and outcome

**The problem.** A pool app (for example "Fluidra Pool") needs to tell a device "do this now" (start a cycle, change a mode, and so on). The app and the device are not directly connected. The cloud has to:

1. Check that the caller is allowed to talk to that device.
2. Check that the request is well formed and is not a repeat.
3. Remember that the request happened.
4. Deliver it to the device over MQTT (a lightweight publish/subscribe messaging protocol used by IoT devices).
5. Accept the device's answer later and pass it back to the app.

**Who starts it.** A client application calling `POST /cnc/v1/devices/{deviceId}/sendCommand` (path from `documentation/inhouse/send-command-api-spec-inhouse.yml`).

**What success looks like.**

| Step | Success outcome |
|---|---|
| Request | HTTP `200` with body `{"message":"Command sent successfully"}` |
| Storage | One DynamoDB item in `iot2_command_details` with `key = C:::<commandRequestId>` and `status = SENT` |
| Delivery | One MQTT message published to `cmd/<namespace>/cac/<deviceId>/<commandRequestId>` |
| Reply | One DynamoDB item with `key = R:::<commandRequestId>:::<createdAtMs>`, and (unless the command was an internal `cloud_` one) a GraphQL mutation `insertDeviceReply` sent to AppSync |

> **Important:** a `200` means "stored and published". It does not mean "the device executed it". The device's result arrives later and asynchronously (stage 7).

---

## 2. One-minute explanation

"The CnC API lets Fluidra apps send commands to pool devices. The app calls an API Gateway endpoint, `POST /v1/devices/{deviceId}/sendCommand`, protected by a custom Lambda authorizer. The `ngaSendCommand` Lambda validates the body, rejects duplicate `CommandRequestId`s by querying DynamoDB, checks that the user belongs to the site that owns the device using an RDS (MySQL) lookup, and maps the `service` name to a namespace such as `nga`. It then writes the command to the `iot2_command_details` DynamoDB table with status `SENT` and, in parallel, publishes it to AWS IoT Core on `cmd/<namespace>/cac/<deviceId>/<commandRequestId>`. The message carries the reply and rejected topics. The device answers on one of those topics, an IoT Rule invokes the `commandResponseHandler` Lambda, which stores the reply in the same table and pushes it to the app through AppSync. An older design that used SQS plus a `requestHandler` Lambda is still deployed, but the current handler no longer uses it."

---

## 3. Big-picture architecture

### 3.1 Components and responsibilities

| Component | Type | Responsibility in this flow |
|---|---|---|
| Client app | External | Calls the REST API with a Cognito bearer token. |
| API Gateway (`ngaSendcommandApi`, custom domain base path `cnc`) | AWS | Routes `POST /v1/devices/{deviceId}/sendCommand`, runs the authorizer. |
| `nga_custom_lambda_authorizer` | Existing Lambda (code **not** in this repo) | Validates the token and supplies identity fields (`userId`, `username`, `originFrom`, `fname`, `lname`, `email`). |
| `ngaSendCommand` Lambda (`resources/inhouse/lambda/sendCommand/handler.ts`) | Lambda | Entry point. Checks body and `deviceId`, calls `CommandService`, optionally logs to Firehose, maps errors to HTTP. |
| `CommandService` | Class | Orchestrates validation, dedupe, access check, DB write, and MQTT publish. |
| DynamoDB `iot2_command_details` | NoSQL table | Stores command (`C:::`) and reply (`R:::`) items. |
| RDS MySQL (via `dbService.ts`, secret in Secrets Manager) | Relational DB | Looks up site ownership and user membership for the access check. |
| AWS IoT Core | MQTT broker | Delivers commands to devices and receives replies. |
| NGA device / edge device | Device | Executes the command and replies. |
| IoT Topic Rule `commandResponseRule` | IoT rule | Matches reply topics and invokes `commandResponseHandler`. |
| `commandResponseHandler` Lambda (`responseHandler/handler.ts`) | Lambda | Stores the reply, optionally logs to Firehose, notifies AppSync. |
| AWS AppSync | GraphQL API | Receives `insertDeviceReply` so the app can be notified (subscription behaviour is **not confirmed** from this repo). |
| Firehose streams `iot2-nga-cnc-command-request` / `-response` | Optional logging | Archives requests and responses when `enableS3Logging` is true. |
| SQS `IoT2-Commands` + DLQ `IoT2-CommandsDLQ`, KMS key, `commandRequestHandler` Lambda | **Legacy path** | Still deployed. Not used by the current `sendCommand` handler (see 5.9). |

### 3.2 Component diagram

```mermaid
flowchart LR
    App[Client app] -->|POST sendCommand| APIGW[API Gateway]
    APIGW -->|token| Auth[nga_custom_lambda_authorizer]
    APIGW --> SCH[ngaSendCommand Lambda]
    SCH --> CS[CommandService]
    CS -->|query dup / put C item| DDB[(DynamoDB iot2_command_details)]
    CS -->|site access check| RDS[(RDS MySQL)]
    CS -->|publish MQTT| IOT[AWS IoT Core]
    IOT --> Dev[NGA device]
    Dev -->|reply / rejected| IOT
    IOT -->|Rule commandResponseRule| RH[commandResponseHandler Lambda]
    RH -->|put R item| DDB
    RH -->|insertDeviceReply| AS[AppSync]
    SCH -.optional.-> FH[Firehose]
    RH -.optional.-> FH
```

### 3.3 Legacy path (still deployed, not used by current handler)

```mermaid
flowchart LR
    X[Not called by current handler] -.-> SQS[SQS IoT2-Commands]
    SQS --> CRH[commandRequestHandler Lambda]
    CRH --> IOT[AWS IoT Core]
    SQS -->|3 failed receives| DLQ[IoT2-CommandsDLQ]
```

---

## 4. Important concepts and terminology

| Term | Plain meaning | Where in code |
|---|---|---|
| **CnC** | Command and Control. The product module name (`product_module: CnC` in tags). | config tags |
| **NGA** | The product family name in the tags (`product_type: NGA`). Expansion **not confirmed from the provided code.** | config tags |
| `deviceId` | Device serial number. Comes from the URL path. Used as the DynamoDB partition key `id` and as the IoT "thing name". | `event.pathParameters.deviceId` |
| `service` | Request field such as `NGA_CnC_Service`. Must exist in the service map. | `getServiceToNamespaceMapping.ts` |
| `namespace` | Short code from the service map (`nga`, `exr`, `hpb`, `vrr`, `cycr`, `orn`, `CNH4`). Used inside the MQTT topic. | `getNamespace.ts` |
| `CommandRequestId` | Client-generated unique ID of one command. The idempotency key and the correlation ID. Required header. | `validateRequest.ts` |
| `correlationId` | The same value, as seen on the device and response side. | `transformMessage.ts` |
| `C:::<id>` key | Sort key of the stored command item. | `CommandService.ts` |
| `R:::<id>:::<ms>` key | Sort key of a stored reply item. The timestamp lets several replies to one command coexist. | `insertCommandResponse.ts` |
| `originFrom` | Authorizer field saying which app family the caller is from: `fluidraPool`, `fluidraPro`, `CXPortal`, or absent. | `assertDeviceSiteAccess.ts` |
| `reply` / `rejected` topics | Topics the device should publish to. They are sent inside every command message. | `transformMessage.ts` |
| `cloud_` prefix | A `correlationId` starting with `cloud_` marks an internal cloud-originated command. Its reply is not sent to AppSync. | `responseHandler/handler.ts` |
| `status` | `SENT` on command items, `REPLY` on reply items. | see section 6 |

**Service-to-namespace map (confirmed):**

| `service` | `namespace` |
|---|---|
| `NGA_CnC_Service`, `NGA_Example_Service` | `nga` |
| `CNH4_Example_Service` | `CNH4` |
| `VRR_CnC_Service` | `vrr` |
| `CYCR_CnC_Service` | `cycr` |
| `ORN_CnC_Service` | `orn` |
| `EXR_CnC_Service` | `exr` |
| `HPB_CnC_Service` | `hpb` |

The map is hard-coded, with a `TODO` in the code to store it properly later.

---

## 5. End-to-end flow

### 5.0 Correction to the existing diagram

`diagrams/inhouse/NGASendCommandInHouseSequenceScript.uml` shows: store with status `RECEIVED` → SQS → `requestHandler` → publish → update to `SENT`. **The current code does not do this.**

| Diagram says | Code says |
|---|---|
| Status `RECEIVED` first | The string `RECEIVED` does not appear in the code. The item is written once with `status: "SENT"`. |
| Send via SQS | `processCommandRequest` calls `sendCommandToMqtt` directly. `sendCommandToSqs` exists but nothing calls it. |
| `requestHandler` updates to `SENT` | `requestHandler` never updates status. `updateCommandStatus` is not imported by any non-test file. |

Treat the `.uml`/`.png` as the older design.

### 5.1 Main successful path

```mermaid
sequenceDiagram
    participant C as Client app
    participant G as API Gateway
    participant A as Lambda authorizer
    participant S as ngaSendCommand
    participant CS as CommandService
    participant D as DynamoDB
    participant R as RDS MySQL
    participant I as IoT Core
    participant V as Device
    participant H as commandResponseHandler
    participant P as AppSync
    C->>G: POST /v1/devices/{id}/sendCommand
    G->>A: Authorization header
    A-->>G: allow + userId, originFrom, etc.
    G->>S: event
    S->>CS: processCommandRequest()
    CS->>CS: validateRequest
    CS->>D: query C:::id (duplicate?)
    CS->>R: site access check
    CS->>CS: isCommandValid(service)
    par in parallel
        CS->>D: put C item status SENT
    and
        CS->>I: publish cmd/ns/cac/id/reqId
    end
    CS-->>S: 200 Command sent successfully
    S-->>C: 200
    I->>V: command
    V->>I: publish .../reqId/reply
    I->>H: rule commandResponseRule
    H->>D: query C:::reqId
    H->>D: put R:::reqId:::ms status REPLY
    H->>P: insertDeviceReply
```

### Stage 1 — Authenticate at API Gateway

| Aspect | Detail |
|---|---|
| Trigger | HTTP `POST` on `v1/devices/{deviceId}/sendCommand`. |
| Handler | API Gateway `TokenAuthorizer` using the existing Lambda `nga_custom_lambda_authorizer` (`SendCommandStack.ts`). |
| Input | Header `Authorization` (`identitySource: method.request.header.Authorization`). |
| Validates | Token validity. The authorizer logic is **not confirmed from the provided code**. |
| Result cache | `resultsCacheTtl = 0` seconds, so the authorizer runs on every request. |
| Output | Context fields read later: `userId`, `username`, `originFrom`, `fname`, `lname`, `email`. |
| Failure | API Gateway rejects the call (standard `401`/`403`). Exact behaviour **not confirmed** (authorizer code not present). |

### Stage 2 — Handler basic checks (`sendCommand/handler.ts`)

- Throws at cold start if `process.env.CONFIG` is missing.
- No `event.body` → `400` `Request body is missing.`
- No `pathParameters.deviceId` → `400` `Path parameter "deviceId" is missing.`
- Creates `new CommandService(event)` and calls `processCommandRequest()`.
- Any thrown error → `500` `An unexpected error occurred. Internal Server Error`.
- Note: the `CommandService` constructor does `JSON.parse(event.body)`. A malformed JSON body therefore throws inside the `try` and returns `500`, not `400`.

### Stage 3 — Validate the request (`validateRequest`)

Required fields: `service`, `payload`, `payload.command`, `payload.commandDetails`, `payload.headers`. Headers may be an array of `"Key: value"` strings or an object (`parseHeaders` converts the array form).

- `CommandRequestId` header is required.
- Edit/delete schedule commands need a schedule ID in the command.
- Extra rules for `orn`, `exr`, `hpb` device types (schedule-specific, out of scope here).
- Failure → `400` `Missing fields: a, b, c`.

### Stage 4 — Duplicate check (`isDuplicateCommandRequest`)

- Queries `iot2_command_details` for `id = deviceId AND key = C:::<CommandRequestId>`.
- If any item exists → `400` `Duplicate Command Request`.
- If the DynamoDB query fails, the function throws, which becomes a `500` from the handler.
- The table name `"iot2_command_details"` is hard-coded here, while the later write uses `process.env.COMMAND_TABLE`. They match in `dev.json`; other environments are **not confirmed**.

### Stage 5 — Site access check (`assertDeviceSiteAccess`)

Reads `originFrom` and `username` from the authorizer context.

| `originFrom` | Behaviour |
|---|---|
| absent | Allowed. The comment says "direct Lambda-to-Lambda internal call". |
| `CXPortal` | Allowed, unless the user is internal (`user_role_id = 5` via `support_user_role_mapping`). Internal users are blocked. |
| `fluidraPool` | Finds the device's `site_id` in `site_controller`, then checks `site_user` for the user (looked up from `user.user_id_sub`). |
| `fluidraPro` | Same site lookup, then checks `site_user.pro_user_id`. |
| anything else | Denied (`false`). |

- Missing `username` for pool/pro → denied.
- No site found for the device → denied.
- Denied → `403` `Access denied: user is not associated with the site for this device`.
- All SQL uses `?` placeholders (parameterized). The pool has `connectionLimit: 5` and is cached across invocations.
- The DB credentials are read from Secrets Manager using `RDS_SECRET_NAME`.
- A database error throws, which becomes a `500`.

### Stage 6 — Validate service, prepare data, write and publish (`CommandService.processCommandRequest`)

1. `isCommandValid(service)` → must exist in the service map, else `400` `Invalid command service name.`
2. Normalize headers:
   - Parse array headers to an object.
   - Add `requestedFName`, `requestedLName`, `requestedEmail` from the authorizer context.
   - `convertHeadersToCamelCase` lowercases the first letter of each key (`CommandRequestId` → `commandRequestId`).
   - Write the result back into `body.payload.headers`.
3. `namespace = getNamespace(service)`.
4. Build the item:

```ts
const item = {
  id: this.deviceId,
  key: `C:::${commandRequestId}`,
  namespace, deviceId: this.deviceId,
  status: "SENT",
  payload: this.body.payload,
  createdAt: timestamp, updatedAt: timestamp,
  requestedFrom: requestedFrom ?? "",
  userId: this.userId,
};
```

5. Branch on `commandDetails.deviceType`:
   - **Not in** `["orn","vrr","cycr","exr","hpb"]` (this includes plain NGA commands) → **5a below**.
   - In that list → shadow/schedule path (out of scope, see header note). It returns the same `200` message.
6. **5a. Plain/NGA path:** `Promise.all([ docClient.put(...), sendCommandToMqtt(...) ])`.
   - For `deviceType: nga` with schedule-style commands (`POST /api/v1/schedules`, `PUT/DELETE /api/v1/schedules/{deviceId}`), a few fields are removed from `commandDetails` before saving and publishing.
   - A commented-out block (AppSync schedule event for NGA) is dead code.
7. Success → `200` `Command sent successfully`.
8. Any error in the `try` block → logged and `400` `Error processing command request`.

**MQTT publish (`sendCommandToMqtt` → `transformMessage` → `publishToIoTCore`):**

```ts
// topic
`cmd/${namespace}/cac/${deviceId}/${commandRequestId}`
// message body
{
  operation: 'NGA_CnC_Service',      // hard-coded for every namespace
  payload,                            // body.payload incl. normalized headers
  correlationId: commandRequestId,
  topics: { rejected: '<topic>/rejected', reply: '<topic>/reply' }
}
```

`publishToIoTCore` uses `AWS.IotData.publish` with `qos: 0` (at most once, no broker acknowledgement to the publisher). The endpoint comes from `IOT_ENDPOINT`.

### Stage 7 — Device executes and replies

- The device subscribes to its command topic and publishes the result on the `reply` or `rejected` topic from the message.
- What the device-side firmware does is **not confirmed from the provided code**. The UML says the NGA device forwards the command to an edge device.

### Stage 8 — IoT Rule invokes the response Lambda

- Rule `commandResponseRule` (created in `responseHandlerStack.ts`, SQL from config):

```sql
SELECT topic(4) as thingName, topic(5) as correlationId, topic(6) as action, *
FROM 'cmd/nga/cac/+/+/+'
```

- Topic segments: `cmd`(1) / `nga`(2) / `cac`(3) / `<deviceId>`(4) / `<commandRequestId>`(5) / `reply|rejected`(6).
- The outgoing command topic has only 5 segments, so the rule does not re-trigger on the command itself.
- The pattern is fixed to namespace `nga`. Replies for other namespaces (`exr`, `hpb`, …) are not matched by this rule. Other rules for them are **not confirmed from the provided code**.
- `*` copies the device's message body into the Lambda event next to the three added fields.

### Stage 9 — Store the reply (`responseHandler/handler.ts`)

1. `fetchCommandRecord(thingName, correlationId, table)` queries `id = thingName AND key = C:::<correlationId>`. If not exactly one item is found, it throws.
2. Deletes `event.payload.headers` (the code marks this as a workaround `TODO`).
3. Builds `commandResponseItem = { id, correlationId, action, payload, deviceId, timestamp, namespace, userId }`. `namespace` and `userId` come from the stored command item.
4. `insertCommandResponse` does an `UpdateItem` with key `R:::<correlationId>:::<Date.now()>`, setting `status = 'REPLY'`, `action`, `payload`, `eventTimestamp`, `createdAt`, `deviceId`.
5. If `ENABLE_S3_LOGGING === 'true'`, writes the item to the Firehose stream `commandResponseStream`.
6. If `correlationId` starts with `cloud_`, stops here ("internal cloud command").
7. Otherwise `sendCommandResponseToAppsync` sends a signed (AWS SigV4) GraphQL mutation `insertDeviceReply(input: DeviceReplyInput!)` with `deviceId, commandRequestId, userId, namespace, payload (stringified), timestamp`.

The whole handler is wrapped in `try/catch` that only logs (`console.log('Error: ', err)`). It never rethrows.

### 5.9 Legacy SQS branch (for completeness)

`requestHandler/handler.ts`, triggered by SQS `IoT2-Commands` (`batchSize: 1`):

1. `JSON.parse(event.Records[0].body)` (only the first record is read).
2. `isMessageValid` checks that `deviceId` and `commandRequestId` are non-empty strings. If invalid it returns silently (comment: "No retry if the structure is invalid").
3. `transformMessage` and `publishToIoTCore` to `cmd/<namespace>/cac/<deviceId>/<commandRequestId>`.
4. Errors are caught and logged, never rethrown.

Whether any other service still sends to this queue is **not confirmed from the provided code**.

---

## 6. Data and state changes

### 6.1 Request body (sample, from the API spec)

```json
{
  "service": "NGA_CnC_Service",
  "payload": {
    "headers": {
      "CommandRequestId": "ece59775-bf04-4dea-a6f4-bea9ca32c6cb",
      "RequestedBy": "Alex Adams",
      "RequestedFrom": "Fluidra Pool 1.0.0"
    },
    "command": "POST /v1/command",
    "commandDetails": {
      "jsonrpc": "2.0",
      "method": "start",
      "params": { "outcomeId": "1670e3d2-860f-44d0-8779-3038a84fc6fb" },
      "id": "ece59775-bf04-4dea-a6f4-bea9ca32c6cb"
    }
  }
}
```

### 6.2 What goes to the device (MQTT)

Topic: `cmd/nga/cac/<deviceId>/ece59775-bf04-4dea-a6f4-bea9ca32c6cb`

```json
{
  "operation": "NGA_CnC_Service",
  "payload": {
    "headers": {
      "commandRequestId": "ece59775-...",
      "requestedBy": "Alex Adams",
      "requestedFrom": "Fluidra Pool 1.0.0",
      "requestedFName": "<from token>", "requestedLName": "<from token>", "requestedEmail": "<from token>"
    },
    "command": "POST /v1/command",
    "commandDetails": { "...": "as sent" }
  },
  "correlationId": "ece59775-...",
  "topics": {
    "rejected": "cmd/nga/cac/<deviceId>/ece59775-.../rejected",
    "reply": "cmd/nga/cac/<deviceId>/ece59775-.../reply"
  }
}
```

### 6.3 DynamoDB table `iot2_command_details`

Partition key `id` and sort key `key` are inferred from every query and key used in the code. The table definition itself is **not in this repo** (it is imported with `fromTableName`).

| Item | `id` | `key` | Fields |
|---|---|---|---|
| Command | `<deviceId>` | `C:::<commandRequestId>` | `namespace`, `deviceId`, `status="SENT"`, `payload`, `createdAt`, `updatedAt`, `requestedFrom`, `userId` |
| Reply | `<deviceId>` (thingName) | `R:::<commandRequestId>:::<createdAtMs>` | `deviceId`, `action` (`reply`/`rejected`), `status="REPLY"`, `payload`, `eventTimestamp`, `createdAt` |

Relationship: one command item has zero or more reply items, linked by the `commandRequestId` embedded in the sort key. A query with `begins_with(key, 'R:::<id>')` would list replies (this query is not in the code; it is a suggestion).

### 6.4 Other data sources (read only)

| Source | Used for |
|---|---|
| RDS tables `site_controller`, `user`, `site_user`, `support_user_role_mapping` | Site-ownership and role checks (`assertDeviceSiteAccess.ts`). |
| Authorizer context | Identity (`userId`, `username`, `originFrom`, `fname`, `lname`, `email`). |

### 6.5 State diagram

```mermaid
stateDiagram-v2
    [*] --> SENT: C item written and MQTT published (same step)
    SENT --> SENT: no change when a reply arrives
    [*] --> REPLY: R item created per device response
```

Reading it: the command item is written once as `SENT` and is never updated by the current flow. Each device response creates a new item whose status is `REPLY`. `RECEIVED`, `FAILED`, `DELIVERED` or `COMPLETED` do not exist in the code. The `updateCommandStatus` helper (which would set `SENT`) is unused.

---

## 7. Error handling and failure scenarios

| Scenario | What the code does | HTTP |
|---|---|---|
| Missing body or `deviceId` | Returns an error. | 400 |
| Malformed JSON body | Constructor throws, caught by handler. | 500 |
| Missing fields/headers | `Missing fields: …`. | 400 |
| Duplicate `CommandRequestId` | `Duplicate Command Request`. | 400 |
| Duplicate-check DynamoDB error | Throws, caught by handler. | 500 |
| User not on the device's site | `Access denied…`. | 403 |
| RDS/Secrets error during access check | Throws, caught by handler. | 500 |
| Unknown `service` | `Invalid command service name.` | 400 |
| DynamoDB put **or** MQTT publish fails | `Error processing command request`. | **400** |
| Device never replies | Nothing. No timeout, no status change. | n/a |
| Reply arrives for an unknown command | `fetchCommandRecord` throws, handler logs and ends. | n/a |
| AppSync call fails | Logged, swallowed. The reply is already stored. | n/a |
| Firehose fails | `putFirehoseRecord` logs and swallows. | n/a |

**Partial failure (important).** The put and the publish run in `Promise.all` with no transaction and no rollback.
- If the publish fails but the put succeeds, the item stays as `SENT` although the device never got the command. The client gets `400`. A retry with the same `CommandRequestId` is then rejected as a duplicate.
- If the put fails but the publish succeeds, the device may run a command the cloud has no record of. Its reply would then fail `fetchCommandRecord`.

**Duplicate check race.** The check is "query, then put" with no `ConditionExpression` on the put. Two simultaneous requests with the same `CommandRequestId` can both pass. Confirmed from the code.

**Retries.**
- No retry logic in the REST path. The client has to retry.
- `qos: 0` on publish means no delivery guarantee.
- `responseHandler`: errors are swallowed, so Lambda reports success and nothing is retried.
- Legacy SQS path: the main queue has `maxReceiveCount: 3` with DLQ `IoT2-CommandsDLQ` (retention 14 days = 1209600 s). The handler catches every error, so it never causes a redelivery. A redelivery would only follow a timeout or crash. The Lambda `deadLetterQueue` setting on `requestHandler` applies to async invocations, not to SQS-triggered runs. Whether anyone monitors the DLQ is **not confirmed**.

**Rejected commands.** A `rejected` reply is stored the same way as `reply` (`status = 'REPLY'`, `action = 'rejected'`). Nothing marks the command as failed.

**Recovery / resume.** No reconciler, scheduler, or replay job exists in the provided code.

---

## 8. Security and reliability

| Topic | Confirmed from code |
|---|---|
| Authentication | API Gateway `TokenAuthorizer` on `sendCommand` and `schedules`. Cache TTL 0. |
| Authorization | `assertDeviceSiteAccess` (site membership via RDS). See stage 5. |
| Input validation | `validateRequest`, `isCommandValid`, `isMessageValid` (legacy). |
| SQL injection | RDS queries use `?` parameters. |
| Secrets | RDS credentials come from Secrets Manager (`RDS_SECRET_NAME`). No secrets in code. The GitHub workflow uses `secrets.AWS_ACCESS_KEY_ID_*` style values. |
| Encryption | SQS queues and DLQ use a customer KMS key (`IoT2CommandsKey`). Encryption of the DynamoDB table is **not confirmed** (table is external). |
| Least privilege | Lambda role limits DynamoDB actions to the two tables, `iot:Publish` to `cmd/*`, AppSync to two mutations. Exceptions: `kms:Decrypt` on `*` in `requestHandlerStack`, and `AWSAppSyncInvokeFullAccess` managed policy for `responseHandler`. |
| Network | `ngaSendCommand` runs in a VPC with a configured security group (to reach RDS). |
| Idempotency | Duplicate check on `CommandRequestId` (not atomic, see section 7). |

**Gaps seen in the code (worth knowing for interviews):**
- `assertDeviceSiteAccess` allows the call if `originFrom` is absent. The safety of this depends on the authorizer always setting it. **Not confirmed from the provided code.**
- `assertPoolUserSiteAccess` writes `console.log` lines with `userIdSub`, row data, and `siteId`. This is sensitive-ish data in logs.
- User first name, last name and email are copied into the command headers, stored in DynamoDB, and published to the device topic.
- `ENABLE_S3_LOGGING` logs the full request body to Firehose.
- The response path has no check that the reply's device matches the command's device other than the shared topic segment. IoT-level device authorization (policies per thing) is **not confirmed from the provided code**.
- `publish` at `qos: 0`.

---

## 9. Observability and testing

**Logging (confirmed):**
- `loggingService.createLogger()` creates a `winston` JSON logger on the console, used by `CommandService`, access check, and others.
- Many other places use `console.log` / `console.error`.
- Lambda role includes `AWSLambdaBasicExecutionRole`, which lets logs reach CloudWatch Logs.

**Metrics, traces, alarms:** none defined in this repo (no CloudWatch alarm, X-Ray, or custom metric code found). Confirmed absence in `lib/` and `resources/`.

**Request/response archive:** Firehose streams → S3 data lake, only when `enableS3Logging` is true (it is `True` in `dev.json`).

**Tests (Jest + ts-jest, `test/unit`, 22 files).** Relevant to this flow:

| Test file | Covers |
|---|---|
| `CommandService.test.ts` | `processCommandRequest`, `sendCommandToSqs`, `sendCommandToMqtt` (including MQTT error → `400`). |
| `validateRequest.test.ts`, `validationService.test.ts` | Request and service validation. |
| `isDuplicateCommandRequest.test.ts` | Duplicate query. |
| `transformMessage.test.ts`, `getServiceToNamespaceMapping.test.ts`, `parseHeaders.test.ts`, `isMessageValid.test.ts` | Utils. |
| `publishToIotCore.test.ts` | Publish wrapper. |
| `fetchCommandRecord.test.ts`, `insertCommandResponse.test.ts`, `updateCommandStatus.test.ts`, `sendCommandReponseToAppsync.test.ts`, `responseService.test.ts` | Response path and helpers. |

`jest.config.ts` sets a global coverage threshold of 90% (statements, branches, functions, lines).

**Gaps (confirmed by file list):**
- No tests for the three Lambda handlers (`sendCommand`, `requestHandler`, `responseHandler`).
- No tests for `assertDeviceSiteAccess`, `dbService`, `firehoseService`.
- No integration or end-to-end test.
- `.github/workflows/main.yml` has no test step. It runs `cdk deploy`.

**Good test cases to describe:** duplicate ID returns 400; user without site membership returns 403; unknown `service` returns 400; publish failure returns 400 while the item already exists; reply for unknown command; `cloud_` reply skips AppSync.

---

## 10. Important design decisions and trade-offs

| Decision | Evidence | Benefit | Cost / interviewer follow-up |
|---|---|---|---|
| Publish directly to MQTT from the API Lambda instead of using SQS | `Promise.all([put, mqtt])`; `sendCommandToSqs` unused | Lower latency, fewer moving parts. | No buffer or retry. Partial failure possible. |
| Write `SENT` before knowing delivery | Item built with `status: "SENT"` | One write, simple. | Status can be wrong. No `DELIVERED` / `FAILED` state. |
| Async reply via IoT Rule → Lambda | `commandResponseRule` | Decouples request from device latency. | Client must wait for AppSync push. No timeout handling. |
| Single table with `C:::` and `R:::` sort keys | Key formats | One partition per device, easy to query a command with its replies. | Hot partition for very chatty devices (inference). |
| Client-supplied `CommandRequestId` as idempotency key | `validateRequest` | Simple dedupe, also used as correlation ID. | Check is not atomic. Retry after partial failure is blocked. |
| Authorization in the service via RDS | `assertDeviceSiteAccess` | Fine-grained, per-site check. | Extra DB hop and VPC networking. Cold-start cost for the pool. |
| Hard-coded service map | `TODO` in code | Fast, no I/O. | Code change needed for every new service. |
| Swallow errors in response handler | `try/catch` log only | Avoids poison retries. | Failures are silent. No DLQ or alarm. |
| Keep legacy SQS stack deployed | `SqsStack`, `RequestHandlerStack` | Easy rollback (inference). | Confusing for new engineers. Rationale **not confirmed**. |

Everything under "Benefit" and "Cost" is my reasoning. The code has only the two `TODO` comments and the "No retry if the structure is invalid" and "Legacy SQS path" comments as stated rationale.

---

## 11. Code map

| File path | Function / class / config | Responsibility |
|---|---|---|
| `bin/nga-cnc-api.ts` | CDK app | Instantiates `SqsStack`, `SendCommandStack`, `RequestHandlerStack`, `ResponseHandlerStack`, `ExrShadowSyncStack`, optional `FirehoseStack`. |
| `lib/inhouse/stacks/SendCommandStack.ts` | `SendCommandStack` | API Gateway, authorizer, `ngaSendCommand` Lambda, IAM role, VPC, env vars. |
| `lib/inhouse/stacks/responseHandlerStack.ts` | `ResponseHandlerStack` | `commandResponseHandler` Lambda, IoT rule `commandResponseRule`, permissions. |
| `lib/inhouse/stacks/requestHandlerStack.ts` | `RequestHandlerStack` | Legacy SQS-triggered Lambda. |
| `lib/inhouse/stacks/sqsStack.ts` | `SqsStack` | SQS queue, DLQ, KMS key. |
| `lib/inhouse/config/*.json`, `config.ts` | `config` | Per-environment settings, picked by `NODE_ENV` (default `dev`). |
| `resources/inhouse/lambda/sendCommand/handler.ts` | `handler` | Entry point and HTTP error mapping. |
| `resources/inhouse/services/CommandService.ts` | `processCommandRequest`, `sendCommandToMqtt`, `sendCommandToSqs` | Orchestration. |
| `resources/inhouse/services/validateRequest.ts` | `validateRequest` | Required fields and headers. |
| `resources/inhouse/services/isDuplicateCommandRequest.ts` | `isDuplicateCommandRequest` | Duplicate lookup. |
| `resources/inhouse/services/assertDeviceSiteAccess.ts` | `assertDeviceSiteAccess` | Site-based authorization. |
| `resources/inhouse/services/dbService.ts` | `getDbPool` | MySQL pool using Secrets Manager. |
| `resources/inhouse/services/validationService.ts` | `isCommandValid` | Is `service` known. |
| `resources/inhouse/utils/getServiceToNamespaceMapping.ts`, `getNamespace.ts` | mapping | `service` → `namespace`. |
| `resources/inhouse/utils/parseHeaders.ts` | `parseHeaders`, `convertHeadersToCamelCase` | Header normalization. |
| `resources/inhouse/utils/transformMessage.ts` | `transformMessage` | Builds device message. |
| `resources/inhouse/services/publishToIotCore.ts` | `publishToIoTCore` | IoT publish, QoS 0. |
| `resources/inhouse/services/responseService.ts` | `badRequest`, `forbiddenResponse`, `internalServerError`, `successResponse` | HTTP response builders. |
| `resources/inhouse/services/firehoseService.ts` | `putFirehoseRecord` | Optional archive. |
| `resources/inhouse/lambda/responseHandler/handler.ts` | `handler` | Reply processing. |
| `resources/inhouse/services/fetchCommandRecord.ts` | `fetchCommandRecord` | Reads `C:::` item. |
| `resources/inhouse/services/insertCommandResponse.ts` | `insertCommandResponse` | Writes `R:::` item. |
| `resources/inhouse/services/sendCommandReponseToAppsync.ts` | `sendCommandResponseToAppsync` | SigV4-signed GraphQL mutation. |
| `resources/inhouse/lambda/requestHandler/handler.ts` | `handler` | Legacy SQS consumer. |
| `resources/inhouse/utils/isMessageValid.ts` | `isMessageValid` | Legacy message check. |
| `resources/inhouse/services/updateCommandStatus.ts` | `updateCommandStatus` | Sets `SENT`. **Unused** by source. |
| `documentation/inhouse/send-command-api-spec-inhouse.yml` | OpenAPI | Request and response contract. |
| `diagrams/inhouse/NGASendCommandInHouseSequenceScript.uml` | PlantUML | Older design (see 5.0). |

---

## 12. Interview questions and answers

> Placeholders like **[add your exact contribution]** are for you to fill in. I did not find who wrote what in the provided code.

**Q1. Walk me through what happens when an app sends a command to a device.**
*Answer:* "The app calls `POST /v1/devices/{deviceId}/sendCommand`. API Gateway runs a custom Lambda authorizer. The `ngaSendCommand` Lambda validates required fields and the `CommandRequestId` header, checks DynamoDB for a duplicate, and verifies in RDS that the user belongs to the device's site. It maps the `service` name to a namespace, then writes the command to `iot2_command_details` as `C:::<id>` with status `SENT` and publishes to IoT Core on `cmd/<namespace>/cac/<deviceId>/<id>` in parallel. The device replies on a reply topic, an IoT Rule triggers `commandResponseHandler`, which stores an `R:::` item and sends the reply to AppSync."
*Follow-ups:* What does 200 guarantee? How does the app learn the result?
*Mention:* 200 means stored and published, not executed. Reply is asynchronous.

**Q2. Why is the `CommandRequestId` important?**
*Answer:* "It is generated by the client and used three ways: the duplicate check, part of the DynamoDB sort key, and the correlation ID on the MQTT topic and message. The response handler uses it to find the original command."
*Follow-ups:* Is the dedupe race-free? (No: query then put, no condition expression.) What if the client retries after a `400` caused by a failed publish? (It is rejected as a duplicate.)

**Q3. How do you handle partial failure between DynamoDB and MQTT?**
*Answer:* "Honestly, the current code runs both in `Promise.all` and has no rollback. If either fails the client gets a 400, but the other side may have succeeded. I'd improve it by writing `PENDING` first, publishing, then updating to `SENT` with a conditional write, or by putting the publish behind SQS with retries."
*Warning:* the improvement is your suggestion, not existing behaviour.

**Q4. What changed from the SQS design?**
*Answer:* "The diagram shows API → SQS → `requestHandler` → IoT, with `RECEIVED` then `SENT`. The current code publishes directly from the API Lambda and writes `SENT` at once. The SQS stack and `requestHandler` are still deployed and `sendCommandToSqs` is still in the class but unused."
*Warning:* Why it changed is **not confirmed from the provided code.** Say "I don't know the exact reason" unless you do. **[add what you know]**

**Q5. How is authorization done?**
*Answer:* "Authentication is the Lambda authorizer on API Gateway. Authorization is in the service. `assertDeviceSiteAccess` uses `originFrom`: pool and pro users must be linked to the site that owns the device in RDS; CXPortal users are allowed except internal-role users."
*Follow-ups:* What if `originFrom` is missing? (Allowed, per the code comment about internal calls.) Is that safe? (Depends on the authorizer; not confirmed.)

**Q6. How does the device reply reach the app?**
*Answer:* "The command message contains `topics.reply` and `topics.rejected`. The device publishes to one. IoT Rule `commandResponseRule` matches `cmd/nga/cac/+/+/+`, extracts `thingName`, `correlationId`, `action` from the topic and invokes `commandResponseHandler`. It looks up the command, stores a reply item, and calls AppSync `insertDeviceReply` signed with SigV4."
*Mention:* The rule only matches the `nga` namespace.

**Q7. What happens if the device never answers?**
*Answer:* "Nothing in this code detects it. The `C:::` item stays `SENT`. There is no timeout job."
*Warning:* Whether the app or another service handles timeouts is not confirmed.

**Q8. Scalability?**
*Answer:* "All pieces are managed and serverless (API Gateway, Lambda, DynamoDB, IoT Core), so they scale horizontally. The likely limit is RDS: the access check opens a connection pool with `connectionLimit: 5` per Lambda instance, so high concurrency means many connections. This is my inference; there is no load-test data in the repo."

**Q9. Security concerns you'd raise?**
*Answer:* "PII (name, email) is copied into command headers that are stored and published. `console.log` of user subs and rows in the access check. `kms:Decrypt` on `*`. Missing `originFrom` skips the check. QoS 0 publish. Failures in the response handler are swallowed."

**Q10. How is it tested?**
*Answer:* "Jest unit tests with a 90% coverage threshold for services and utilities. Handlers, the access check, and the DB pool have no unit tests, and CI doesn't run tests before deploy."

**Q11. What was your contribution?**
*Answer:* **[add your exact contribution]**. The git history shows commits like "Added: security check", "Added: DB layer", "Update : status code 403", "updated: vpcid", "increase: memory limit". Check `git log --author` to see which are yours before claiming them.

**Q12. Why return 400 when MQTT or DynamoDB fails?**
*Answer:* "Confirmed: the catch block returns `badRequest("Error processing command request")`. A `500` would be more accurate for server-side failures. The test `should... MQTT error` asserts 400. I'd flag it as a known inconsistency."

---

## 13. Complete revision kit

### A. One-page flow recap

1. **Authenticate:** API Gateway `TokenAuthorizer` → `nga_custom_lambda_authorizer` → context (`userId`, `username`, `originFrom`).
2. **Entry:** `ngaSendCommand` `handler` checks body and `deviceId`, calls `CommandService.processCommandRequest`.
3. **Validate:** `validateRequest` (fields, `CommandRequestId`), `isDuplicateCommandRequest` (key `C:::<id>`), `assertDeviceSiteAccess` (RDS), `isCommandValid(service)`.
4. **Prepare:** normalize headers to camelCase, add user name/email, `getNamespace(service)`.
5. **Write + publish in parallel:** DynamoDB put `C:::<id>` with `status=SENT`, and `publishToIoTCore` on `cmd/<ns>/cac/<deviceId>/<id>` with `transformMessage` body. Return `200`.
6. **Device replies:** publishes to `.../reply` or `.../rejected`.
7. **Rule + response Lambda:** `commandResponseRule` → `commandResponseHandler` → `fetchCommandRecord` → `insertCommandResponse` (`R:::<id>:::<ms>`, `REPLY`).
8. **Notify:** `sendCommandResponseToAppsync` (`insertDeviceReply`), skipped for `cloud_` IDs.

### B. Visual maps

**Mind map**

```mermaid
mindmap
  root((CnC send-command))
    Entry
      API Gateway
      Lambda authorizer
      ngaSendCommand
    Checks
      validateRequest
      Duplicate CommandRequestId
      Site access RDS
      Service to namespace
    Storage
      iot2_command_details
      C::: SENT
      R::: REPLY
    Delivery
      IoT Core MQTT
      cmd/ns/cac/deviceId/reqId
      reply and rejected topics
    Response
      IoT Rule
      commandResponseHandler
      AppSync insertDeviceReply
    Legacy
      SQS
      requestHandler
      DLQ
```

**Flowchart with branches**

```mermaid
flowchart TD
    A[POST sendCommand] --> B{Authorized by authorizer?}
    B -- no --> X1[API Gateway rejects]
    B -- yes --> C{Body and deviceId present?}
    C -- no --> E400[400]
    C -- yes --> D{validateRequest ok?}
    D -- no --> E400
    D -- yes --> F{Duplicate?}
    F -- yes --> E400
    F -- no --> G{Site access?}
    G -- no --> E403[403]
    G -- yes --> H{Service known?}
    H -- no --> E400
    H -- yes --> I[Put C item SENT + publish MQTT]
    I -- fails --> E400
    I -- ok --> OK[200]
    OK --> J[Device reply]
    J --> K[Rule - responseHandler]
    K --> L[Put R item + AppSync]
```

State changes: see the diagram in section 6.5.

### C. Key components and data

**Components:** `ngaSendCommand` (entry), `CommandService` (orchestrator), `assertDeviceSiteAccess` (authorization), `publishToIoTCore` (delivery), `commandResponseRule` (reply routing), `commandResponseHandler` (reply storage and notify), `iot2_command_details` (storage).

**Remember:**
- `CommandRequestId` = idempotency key = `correlationId`.
- Topic: `cmd/<ns>/cac/<deviceId>/<id>` (+ `/reply`, `/rejected`).
- Keys: `C:::<id>`, `R:::<id>:::<ms>`.
- Statuses: `SENT` (command), `REPLY` (response). Nothing else.
- `cloud_` prefix → skip AppSync.
- `originFrom`: `fluidraPool`, `fluidraPro`, `CXPortal`, absent.

### D. Failure and recovery recap

| Failure | Handling | Recovery |
|---|---|---|
| Invalid input / duplicate | 400 | Client fixes and resends (new ID for duplicate). |
| No site access | 403 | None needed. |
| DB / RDS error | 500 | Client retry. |
| Put or publish fails | 400, no rollback | **Not confirmed.** Retry with same ID is blocked as duplicate. |
| No device reply | Item stays `SENT` | **Not confirmed.** No timeout job. |
| Reply lookup fails | Logged, dropped | **Not confirmed.** No DLQ. |
| AppSync fails | Logged, dropped | **Not confirmed.** The reply is already in DynamoDB. |

### E. Five facts to remember

1. The current code writes `SENT` and publishes MQTT **in parallel**. There is no `RECEIVED` state and SQS is not used.
2. A `200` means "stored and published", not "device executed".
3. `CommandRequestId` doubles as idempotency key, sort-key part, and `correlationId`. The dedupe check is not atomic.
4. The IoT Rule only matches `cmd/nga/cac/+/+/+`, and every reply is stored with `status = REPLY`, even `rejected`.
5. Both the put/publish failure and the response-handler errors have no rollback and no retry.

### F. Active-recall quiz

1. What topic does the cloud publish a command to, and what are its parts?
2. Which two things happen in parallel in `processCommandRequest`?
3. What do the sort keys `C:::` and `R:::` mean?
4. Which `originFrom` values exist and how is each treated?
5. What does the IoT Rule SQL extract, and from which topic segments?
6. What happens if MQTT publish fails after the DynamoDB write succeeded?
7. Why is `RECEIVED` in the diagram but not in the code?
8. When is the AppSync call skipped?

#### Check your answers

1. `cmd/<namespace>/cac/<deviceId>/<commandRequestId>`; replies go to the same topic + `/reply` or `/rejected`.
2. The DynamoDB `put` of the `C:::` item and the MQTT publish (`Promise.all`).
3. `C:::<id>` is the command; `R:::<id>:::<ms>` is a device reply (one command can have many).
4. `fluidraPool` and `fluidraPro` need site membership in RDS; `CXPortal` allowed unless internal role 5; absent → allowed; others denied.
5. `thingName` = segment 4, `correlationId` = segment 5, `action` = segment 6, from `cmd/nga/cac/+/+/+`.
6. The client gets 400, the item stays `SENT`, no rollback. A retry with the same ID is rejected as duplicate.
7. The diagram shows the older SQS design. The current code never writes `RECEIVED`.
8. When `correlationId` starts with `cloud_` (internal cloud command). It is also never reached if an earlier step throws, because the handler only logs the error.

### G. Interview refresh

**30 seconds:** "Apps call an authenticated REST endpoint. A Lambda validates the request, blocks duplicates, checks site access in RDS, stores the command in DynamoDB as `SENT` and publishes it to the device over IoT Core MQTT. The device's reply triggers an IoT Rule and a second Lambda, which stores the reply and pushes it to the app through AppSync."

**1 minute:** Use the section 2 text, then add: "The older SQS design is still deployed but unused. Gaps are partial-failure handling and no timeout for silent devices."

**Follow-ups:**
1. *What if the publish fails after the write?* → 400, item stays `SENT`, no rollback, retry blocked by duplicate check. Improvement: pending state or SQS with retry.
2. *How do you prevent duplicate commands?* → `CommandRequestId` query before put. Not atomic; use a conditional put to harden.
3. *How does the app get the result?* → IoT Rule → `commandResponseHandler` → DynamoDB `R:::` item → AppSync `insertDeviceReply`.

---

## 14. Accuracy and open questions

| Open question | What is needed to confirm |
|---|---|
| How the authorizer validates tokens and what happens with a missing `originFrom` | Code of `nga_custom_lambda_authorizer` |
| DynamoDB table schema, TTL, encryption, capacity | The infrastructure that creates `iot2_command_details` (not in this repo) |
| Why the design moved from SQS to direct MQTT | Git history, PRs, design notes |
| Whether anything still writes to `IoT2-Commands` | Other repos that reference the queue |
| Device-side behaviour and exact reply payload shape | Firmware code and device contract; code uses `event.payload`, `event.timestamp` |
| How AppSync pushes to clients (subscriptions, schema) | AppSync schema for `insertDeviceReply` |
| Reply routing for non-`nga` namespaces | Other IoT rules or stacks (only `cmd/nga/...` is matched here) |
| IoT policies for devices (who may publish/subscribe) | IoT policy definitions |
| Monitoring of the DLQ, alarms, dashboards | CloudWatch / monitoring repo |
| Meaning of the "NGA" acronym | Project documentation |
| Meaning of the exact duplicate table name in other environments | `test.json`, `stage.json`, `main.json` vs. the hard-coded `"iot2_command_details"` |
| Whether CI runs tests anywhere | Other pipelines (the workflow shown only deploys) |
