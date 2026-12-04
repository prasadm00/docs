# OTA Event Handler — End-to-End Technical Deep Dive

> Repo: `platform-nga-ota-service`. Everything below comes from the code in this repo (branch state at commit `1ee7469`).
> Anything I could not verify is marked **"Not confirmed from the provided code."**
> Labels used: **[Confirmed]** = read in code/config. **[Inference]** = my reasoning, verify before stating as fact.

---

## 1. Purpose and outcome

**Problem.** NGA devices (edge controllers running AWS IoT Greengrass, which is software that runs on the device) receive firmware updates "over the air" (OTA). The update is delivered as an **AWS IoT Job**. The mobile or web apps and the backend need to know, in near real time, what is happening to that update on each device: *available, in progress, delayed, succeeded, failed, ...*.

**What this flow does.** One AWS Lambda, `platform-nga-ota-events-service-handler`, listens to three kinds of MQTT messages. MQTT is the lightweight publish/subscribe protocol that devices use with AWS IoT. For each message the Lambda does two things:

1. Keeps a small **OTA status record** per device and job in DynamoDB (table `iot2_ota_status` in dev).
2. Pushes a **status event** to the apps through an **AppSync** GraphQL mutation (`updateEventStatus`). AppSync is the AWS managed GraphQL service.

It also handles one housekeeping event, "system reset completed", by wiping a device's data. It forwards any other device event to AppSync without saving it.

**Who starts it.** Not an HTTP caller. Three **AWS IoT Topic Rules** invoke the Lambda. Rules are created in `lib/platform-nga-ota-service-stack.ts`.

**What success looks like.**

| Trigger | Success outcome |
|---|---|
| New IoT Job queued for a device | A new row in `iot2_ota_status` with status `otaUpdateAvailable`, and an AppSync event. |
| Device reports "in progress" or "delayed" | The row is updated, and an AppSync event is sent. |
| IoT Job ends (succeeded, failed, ...) | An AppSync event is sent and the row is **deleted**. Optionally a retry job is created. |
| Other device event | An AppSync event is sent. Nothing is stored. |
| System reset completed | The device's rows are removed from DynamoDB and MySQL tables. |

> **Correction of a likely misconception.** The README and the diagrams in `documentation/LLD/` talk about Greengrass *deployments* as well. **The Lambda code in this repo only handles IoT Jobs.** There is no Greengrass-deployment branch in `otaEventsHandler.ts` or the services it calls. The `.puml` diagrams also differ from the code (see section 14).

---

## 2. One-minute explanation

"We have one Lambda, the OTA events handler. Three AWS IoT rules route MQTT messages to it. Each message carries an `eventSource` tag added by the rule SQL. The handler looks that tag up in a small map and calls one processor.

- **`IOT_JOB_NOTIFY`**: AWS IoT tells us which jobs are queued for a device. We check the device is a supported type. We skip jobs already in our `iot2_ota_status` DynamoDB table. For each new job we read the job document and tags, pick a parser (`Release`, `CombinedFwAndApp` or `TypeC`), save the record as `otaUpdateAvailable`, and send it to AppSync.
- **`EVENT_CHANNEL`**: custom events published by the device. `otaUpdateInprogress` and `otaUpdateDelayed` update the stored record and notify AppSync. `systemResetCompleted` wipes device data. Anything else goes to AppSync only.
- **`IOT_JOB_EXECUTION`**: AWS IoT's own job-result events. We map the status to our internal status, notify AppSync, delete the record, and, if enabled, create a retry job (up to 3 by default).

The handler catches all errors and only logs them. So there is no Lambda-level retry, and a failure means a lost event."

---

## 3. Big-picture architecture

### Components

| Component | Responsibility |
|---|---|
| **Device (NGA controller) + Greengrass custom component** | Receives the IoT Job and publishes custom events to `event/nga/...`. [Confirmed from rule SQL; component code is **not in this repo**.] |
| **AWS IoT Core** | Publishes `jobs/notify` and `jobExecution` events. Runs the three topic rules. |
| **IoT Topic Rules** `IoTJobsOTANotificationRule`, `customEventsRule`, `otaJobExecutionEventsRule` | Filter MQTT topics, add `eventSource` (and `deviceId`, `namespace`, `context`), and invoke the Lambda. |
| **Lambda `otaEventsHandler.ts` (`handler`)** | Single entry point. Dispatches by `eventSource` through the `eventProcessors` map. |
| **Processors** `processIotJobNotifyEvent`, `processIotJobExecutionEvent`, `processEventChannelEvent` | One per event source. Hold the business logic. |
| **`processIotJobItem` + `JobProcessorFactory` + `jobTypes/*`** | Read a job document and turn it into a normalized record. |
| **`processOTAJobStatusUpdate`, `processGenericEvent`, `processSystemResetEvent`** | Sub-handlers for event-channel event types. |
| **`ioTJobRetryService`** | Creates a retry IoT Job after failure, with a limit. |
| **DynamoDB `iot2_ota_status`** | Current OTA record per device and job. |
| **DynamoDB `device_details`** | Used to read the device's `deviceType`. |
| **AppSync (`APPSYNC_ENDPOINT`)** | Receives the `updateEventStatus` mutation. It then notifies clients [Inference: via subscriptions; the AppSync schema is not in this repo]. |
| **Amazon Data Firehose `nga-custom-events-firehose`** | Copies raw custom events to S3, if `enableS3DataLogging` is on. Does not go through the Lambda. |
| **Aurora/MySQL (via Secrets Manager)** | Cleaned up on system reset. Engine is **[Inference]** from the secret name `AuroraClusterSecret...`; the code uses `mysql2`. |

### Component diagram

```mermaid
flowchart LR
    Dev["NGA device<br/>(Greengrass)"] -->|"event/nga/#43;/#43;/#43;"| IoT["AWS IoT Core"]
    IoTSvc["IoT Jobs service"] -->|"jobs/notify<br/>jobExecution events"| IoT
    IoT --> R1["IoTJobsOTANotificationRule"]
    IoT --> R2["customEventsRule"]
    IoT --> R3["otaJobExecutionEventsRule"]
    R1 --> L["Lambda<br/>otaEventsHandler"]
    R2 --> L
    R3 --> L
    R2 -.->|"if enableS3DataLogging"| FH["Firehose -> S3"]
    L --> DDB[("DynamoDB<br/>iot2_ota_status")]
    L --> DD[("DynamoDB<br/>device_details")]
    L --> AS["AppSync<br/>updateEventStatus"]
    L --> IoTAPI["IoT API<br/>GetJobDocument / Tags / CreateJob"]
    L --> SQL[("MySQL<br/>reset only")]
```

### Inside the Lambda

```mermaid
flowchart TD
    H["handler(event)"] --> M{"eventProcessors[event.eventSource]"}
    M -->|IOT_JOB_NOTIFY| N["processIotJobNotifyEvent"]
    M -->|IOT_JOB_EXECUTION| X["processIotJobExecutionEvent"]
    M -->|EVENT_CHANNEL| E["processEventChannelEvent"]
    M -->|other| U["log 'Unsupported' and return"]
    N --> I["processIotJobItem"]
    I --> F["JobProcessorFactory"]
    X --> RT["iotJobRetryService"]
    E --> P["processOTAJobStatusUpdate"]
    E --> S["processSystemResetEvent"]
    E --> G["processGenericEvent"]
```

---

## 4. Important concepts and terminology

| Term | Meaning in this project |
|---|---|
| **OTA** | Over-the-air update. Here it means a firmware or app update pushed to an NGA controller. |
| **IoT Job** | An AWS IoT Jobs task sent to devices. The job has a `jobId` and a **job document** (JSON describing the update). |
| **Job execution** | One device's run of one job. AWS IoT emits events when it changes state. |
| **`eventSource`** | A tag added by the rule SQL. It is the routing key: `IOT_JOB_NOTIFY`, `IOT_JOB_EXECUTION` or `EVENT_CHANNEL` (`Constants.EVENT_SOURCES`). |
| **Event channel** | Our name for the MQTT topics `event/nga/<x>/<deviceId>/<context>` on which devices publish custom events. |
| **`eventType`** | Event name in custom events, for example `otaUpdateInprogress`, `otaUpdateDelayed`, `systemResetCompleted`. |
| **`deviceId`** | The device's IoT thing name (also the controller serial number: `site_controller.controller_serialNumber` is queried with it). |
| **`deviceType`** | Attribute in `device_details`. Must be in `SUPPORTED_DEVICE_TYPES` (default `["nga"]`). |
| **Namespace** | Constant `"nga"` (`Constants.NGA_NAMESPACE`). Part of the DynamoDB sort key. |
| **Context** | `"system"` by default (`Constants.SYSTEM_CONTEXT`). Carried through to AppSync. |
| **`otaUpdateId`** | In device events this is the IoT `jobId`. |
| **Job document formats** | Three parsers: `RELEASE`, `COMBINED_FW_AND_APP` (new spec, `$schema: otaUpdate_20250807...`) and `TYPE_C` (initial spec, has an `instructions` block). |
| **`jobScheduling`** (stored as `jobType`) | `IMMEDIATE_UPDATE` or `DEFERRABLE_UPDATE`. Older names: `FORCE_UPDATE`, `DELAYABLE_UPDATE`. |
| **Retry job** | A new IoT Job with id `RETRY-<originalJobId>-<timestamp>` and tags `RetryJobNumber`, `RetriesLeft`, `OriginalJobId`. |
| **Thing ARN** | `arn:aws:iot:<region>:<acct>:thing/<name>`. The code takes `split("/")[1]` as the device id. |

### Internal OTA statuses (`Constants.OTA_STATUS`)

`otaUpdateAvailable`, `otaUpdateTargeted`, `otaUpdateInprogress`, `otaUpdateDelayed`, `otaUpdateSucceeded`, `otaUpdateFailed`, `otaUpdateRejected`, `otaUpdateRemoved`, `otaUpdateCanceled`, `otaUpdateTimedOut`.

`otaUpdateTargeted` is defined but not used anywhere in this flow's code.

### IoT status to internal status (`Constants.OTA_STATUS_MAPPING`)

| IoT status | Internal status |
|---|---|
| `QUEUED` | `otaUpdateAvailable` |
| `SUCCEEDED` | `otaUpdateSucceeded` |
| `FAILED` | `otaUpdateFailed` |
| `REJECTED` | `otaUpdateRejected` |
| `REMOVED` | `otaUpdateRemoved` |
| `CANCELED` | `otaUpdateCanceled` |
| `TIMED_OUT` | `otaUpdateTimedOut` |
| anything else | **`otaUpdateFailed`** (fallback in `mapIoTJobStatusToOtaStatus`) |

---

## 5. End-to-end flow

### Stage 0. Routing: IoT rule to Lambda

- **Trigger.** An MQTT message matches a rule's SQL filter. [Confirmed: `lib/config/*.json`.]

| Rule | Topic filter | Fields added by SQL |
|---|---|---|
| `IoTJobsOTANotificationRule` | `$aws/things/+/jobs/notify` | `deviceId = topic(3)`, `eventSource = 'IOT_JOB_NOTIFY'` |
| `customEventsRule` | `event/nga/+/+/+` | `namespace = topic(2)`, `deviceId = topic(3)`, `context = topic(4)`, `eventSource = 'EVENT_CHANNEL'` |
| `otaJobExecutionEventsRule` | `$aws/events/jobExecution/+/+` | `eventSource = 'IOT_JOB_EXECUTION'` |

All rules use `SELECT *`, so the original payload is passed along with the added fields. `customEventsRule` has a second action, Firehose, only when `enableS3DataLogging` is true.

- **Permission.** `eventsHandlerLambda.addPermission("AllowIoTInvoke", ...)` lets `iot.amazonaws.com` invoke the Lambda.
- **Lambda setup** (`lib/platform-nga-ota-service-stack.ts`): Node.js 22, timeout 30 s, in a VPC, configuration passed as env variables.

### Stage 1. `handler` (`handlers/otaEventsHandler.ts`)

1. Logs the entire event (`Event Received: ...`).
2. `eventProcessors[event.eventSource]` selects the function.
3. **No processor found**: logs `Unsupported event type`, returns `undefined`.
4. Otherwise `await processor(event)`.
5. **Any thrown error is caught and logged** with `console.error`. The handler does **not** rethrow, so Lambda sees a successful invocation.

### Main happy path: three sub-flows

#### Sub-flow A. Job notification (`IOT_JOB_NOTIFY`): "a new update exists for this device"

**Input.** Example event (fake values):

```json
{
  "eventSource": "IOT_JOB_NOTIFY",
  "deviceId": "ATEB0306XXXXXXXX",
  "timestamp": 1764011200,
  "jobs": {
    "QUEUED": [
      { "jobId": "TEST_OTA_2501_11_0", "queuedAt": 1764011190, "lastUpdatedAt": 1764011190,
        "executionNumber": 1, "versionNumber": 1 }
    ]
  }
}
```

Function `processIotJobNotifyEvent`:

| # | Step | Detail | On failure / stop |
|---|---|---|---|
| A1 | Check `jobs.QUEUED` | `if (!jobs?.QUEUED)` | Log and return. Note an **empty array is truthy**, so it continues. |
| A2 | `getDeviceDetails(deviceId)` | DynamoDB `get` on `device_details`, key `{id: deviceId}` | No row or no `deviceType`: log and return. |
| A3 | `isDeviceTypeSupported` | `deviceType` in `SUPPORTED_DEVICE_TYPES` | Log `Device type not supported` and return. |
| A4 | `queryOtaStatus(deviceId)` | DynamoDB `query` on `iot2_ota_status` by partition key `id` | DynamoDB error: throw. |
| A5 | Filter new jobs | `createJobMapWithJobList` builds a `Set` of existing `jobId`s. `filterJobQueueWithMap` keeps jobs not in the set. | Nothing new: nothing happens. |
| A6 | `Promise.all(newJobQueue.map(processIotJobItem))` | Jobs processed in parallel | If one rejects, `Promise.all` rejects and the whole event is logged as failed. Other jobs may already have been saved. |

Function `processIotJobItem(deviceId, pendingJobExecution)`:

1. If no `jobId`: log and return.
2. In parallel: `getJobDocument(jobId)` (IoT `GetJobDocument`) and `listTagsIoTResource(arn:aws:iot:<region>:<account>:job/<jobId>)`.
3. No `document`: log and return.
4. Convert tags `[{Key,Value}]` to an object (or `undefined` if no tags).
5. `JobProcessorFactory.create(pending, JSON.parse(document), tags)` picks the parser:
   - `updates[0].otaUpdate.updateType == "COMBINED_FW_AND_APP"` gives `CombinedFwAndAppProcessor`.
   - `"RELEASE"` gives `ReleaseProcessor`.
   - Otherwise, if the document has `instructions`, gives `TypeCProcessor`.
   - Otherwise **throws** `Unsupported job document format`. (The `if (!iotJob)` check after it can never be reached.)
6. Builds `processedEvent` with: `status = "otaUpdateAvailable"`, `jobId`, `timestamp` (= `queuedAt`), `fwVersion`, `releaseVersion`, `dataModelVersion`, `version`, `context "system"`, `namespace "nga"`, `otaUpdateMethod "IOT_JOBS"`, `jobType` (scheduling), `updateType`, and `payload` (a JSON string `{otaUpdateId,status,timestamp}`).
7. `Promise.all([updateOtaStatus(...), sendEventStatusUpdatesToAppsync(...)])`: save and notify **in parallel**.

**What each parser returns**

| Field | `ReleaseProcessor` | `CombinedFwAndAppProcessor` | `TypeCProcessor` |
|---|---|---|---|
| `updateType` | `RELEASE` | `COMBINED_FW_AND_APP` | `TYPE_C` |
| `releaseVersion` | `updates[0].otaUpdate.completionCriteria.version` | tag `releaseVersion`, else `0.0.0` | tag `releaseVersion`, else `0.0.0` |
| `fwVersion` | same as releaseVersion | same as releaseVersion | tag `fwVersion` |
| `dataModelVersion` | tag `dataModelVersion` or `0` | tag or `'0'` | `completionCriteria.targetDataModelVersion` |
| `jobScheduling` | `jobDoc.jobScheduling` | `jobDoc.jobScheduling` | `DELAYABLE_UPDATE` becomes `DEFERRABLE_UPDATE`, else `IMMEDIATE_UPDATE` |
| `timestamp` | `queuedAt` | `queuedAt` | `queuedAt` |

```mermaid
sequenceDiagram
    participant IoT as AWS IoT (rule)
    participant H as handler
    participant N as processIotJobNotifyEvent
    participant DD as DynamoDB device_details
    participant OS as DynamoDB iot2_ota_status
    participant J as processIotJobItem
    participant API as IoT API
    participant AS as AppSync
    IoT->>H: event {eventSource: IOT_JOB_NOTIFY, deviceId, jobs.QUEUED}
    H->>N: processor(event)
    N->>DD: get {id: deviceId}
    DD-->>N: deviceType = nga
    N->>OS: query id = deviceId
    OS-->>N: existing jobIds
    N->>J: for each new job (parallel)
    J->>API: GetJobDocument + ListTagsForResource
    API-->>J: document, tags
    J->>J: JobProcessorFactory.create(...)
    par save and notify
        J->>OS: UpdateItem (status otaUpdateAvailable)
        J->>AS: mutation updateEventStatus
    end
```

#### Sub-flow B. Event channel (`EVENT_CHANNEL`): events from the device

Function `processEventChannelEvent`:

| `eventType` | Handler | Effect |
|---|---|---|
| missing | none | Logs `unsupported event from event cheannel` (typo in the code), returns. |
| `otaUpdateInprogress` or `otaUpdateDelayed` | `processOTAJobStatusUpdate` | Update the stored record and notify AppSync. |
| `systemResetCompleted` | `processSystemResetEvent` | Clear DynamoDB and MySQL data for the device. |
| anything else | `processGenericEvent` | Notify AppSync only. **Not stored.** |

**Example input** (from the comment in `processOTAJobStatusUpdate.ts`; rule-added fields omitted):

```json
{
  "eventSource": "EVENT_CHANNEL",
  "deviceId": "ATEB0306XXXXXXXX",
  "context": "system",
  "dataModelVersion": 31,
  "eventType": "otaUpdateInprogress",
  "payload": { "otaUpdateId": "TEST_OTA_2501_11_0", "otaUpdateMethod": "IOT_JOBS",
               "status": "IN_PROGRESS",
               "statusDetails": { "detailsMap": { "progress": 1, "updateStage": "CORE_STARTS_DOWNLOAD" } } },
  "timestamp": 1764011280907
}
```

**B1. `processOTAJobStatusUpdate`**

1. No `payload`, or no `deviceId`, or no `payload.otaUpdateId`: throw `Required params are missing`.
2. `getOtaStatus(deviceId, "nga", otaUpdateId)` is a DynamoDB `get` with key `{id: deviceId, key: "OTA#nga#<jobId>"}`.
3. **No record**: log `Source record not found for the update`, return. This means events for jobs we never saved are ignored. It also means events arriving after the record was deleted (job finished) are ignored.
4. Build `processedEvent`: `status = eventType`, `context = currentRecord.context` (stored value wins), `timestamp = event.timestamp || Date.now()`, `version = 1`, and `payload = JSON.stringify(payload)`.
5. `Promise.all([updateOtaStatus, sendEventStatusUpdatesToAppsync])`.

`updateOtaStatus` builds a dynamic DynamoDB `UpdateItem`. It sets **only truthy fields**, always sets `updatedAt`, and sets `createdAt` with `if_not_exists`. So a partial event updates only some attributes and keeps the rest of the stored row (`fwVersion`, `jobType`, ...).

**B2. `processSystemResetEvent`** calls, in sequence:

1. `resetDynamoDbTables(deviceId)`: for `IOT2_TELEMETRY_DATA` and then `IOT2_DEVICE_CURRENT_STATE`, `deleteDynamoDbItemsByDeviceId` queries all items with `id = deviceId` and deletes them with `batchWrite` in chunks of 25.
2. `resetSqlDbTables(deviceId)`:
   - Read the DB credentials from Secrets Manager (cached in a module variable).
   - Use a pooled MySQL connection.
   - Look up `site_controller` by `controller_serialNumber` and read `site_controller_id` and `site_id`.
   - Look up `space_uuid`s in `space_controller`.
   - Delete from `space_equipment_mapping` and `space` (by the `space_uuid` list), then from `site_equipment` (by `site_controller_id`) and `favorite_items` (by `site_id`).
   - The statements that delete `space_controller` rows and reset the `site_controller` site link are **commented out** in the code.

**B3. `processGenericEvent`.** Builds `{deviceId, payload (stringified), status = eventType, timestamp (default now), version = dataModelVersion || 1, context (default "system"), namespace (default "nga"), eventType}` and calls AppSync. The imported `updateOtaStatus` is unused here, and the comment says "without saving".

```mermaid
sequenceDiagram
    participant Dev as Device
    participant IoT as AWS IoT (customEventsRule)
    participant H as handler
    participant E as processEventChannelEvent
    participant P as processOTAJobStatusUpdate
    participant OS as DynamoDB iot2_ota_status
    participant AS as AppSync
    Dev->>IoT: publish event/nga/x/deviceId/context
    IoT->>H: event + eventSource EVENT_CHANNEL
    H->>E: processor(event)
    E->>P: eventType = otaUpdateInprogress / Delayed
    P->>OS: get OTA#nga#jobId
    OS-->>P: record (or none: stop)
    par update and notify
        P->>OS: UpdateItem (status = eventType)
        P->>AS: updateEventStatus
    end
```

#### Sub-flow C. Job execution result (`IOT_JOB_EXECUTION`)

**Example input** (fields from `JobExecutionEvent`; values fake):

```json
{
  "eventSource": "IOT_JOB_EXECUTION",
  "eventType": "JOB_EXECUTION",
  "jobId": "TEST_OTA_2501_11_0",
  "thingArn": "arn:aws:iot:us-west-2:111122223333:thing/ATEB0306XXXXXXXX",
  "status": "FAILED",
  "timestamp": 1764011300
}
```

`processIotJobExecutionEvent`:

1. `deviceId = thingArn.split("/")[1]`. If `deviceId`, `jobId`, `timestamp` or `status` is missing, throw `Required parameters are missing`.
2. `getOtaStatus(deviceId, "nga", jobId)`. **No record**: log and return. This is the filter that ignores jobs not tracked by us.
3. `mapIoTJobStatusToOtaStatus(status)` gives the internal status (fallback `otaUpdateFailed`).
4. `timestamp * 1000` (seconds to milliseconds).
5. In parallel: `sendEventStatusUpdatesToAppsync(processedEvent)` and `deleteOtaStatus(processedEvent)`.
6. **Retry**: if `status` is `FAILED`, `TIMED_OUT` or `REJECTED` **and** `config.IOT_JOBS_RETRY_ENABLED`, call `iotJobRetryService(thingArn, jobId, timestamp)`.

`SUCCEEDED`, `REMOVED`, `CANCELED` never retry.

```mermaid
sequenceDiagram
    participant IoT as AWS IoT (jobExecution rule)
    participant H as handler
    participant X as processIotJobExecutionEvent
    participant OS as DynamoDB iot2_ota_status
    participant AS as AppSync
    participant R as iotJobRetryService
    IoT->>H: event {eventSource: IOT_JOB_EXECUTION, jobId, thingArn, status}
    H->>X: processor(event)
    X->>OS: get OTA#nga#jobId
    OS-->>X: record (or none: stop)
    par notify and delete
        X->>AS: updateEventStatus (mapped status)
        X->>OS: delete record
    end
    opt FAILED / TIMED_OUT / REJECTED and retry enabled
        X->>R: iotJobRetryService
    end
```

#### Retry subflow: `iotJobRetryService`

```mermaid
flowchart TD
    A["start"] --> B{"deviceType in<br/>RETRY_ACCEPTED_TYPES?"}
    B -->|no| Z1["return null"]
    B -->|yes| C["describeJob(jobId)"]
    C --> D{"jobArn present?"}
    D -->|no| Z2["return"]
    D -->|yes| E["getRetryJobCount: RetryJobNumber tag"]
    E --> F{"count == max (3)?"}
    F -->|yes| Z3["stop: log max reached"]
    F -->|no| G["copy job document + tags,<br/>add retry tags"]
    G --> H["createIotJob: RETRY-orig-timestamp,<br/>target = thingArn, SNAPSHOT"]
```

- The retry job gets the **same document** (`deriveJobDocument` returns it unchanged; comment says "for phase one full job will be retried"), the original `timeoutConfig.inProgressTimeoutInMinutes` and `presignedUrlConfig` if present, and tags: existing tags plus `Name=RetryJob`, `OriginalJobId`, `RetryJobNumber`, `RetriesLeft`.
- The new job is a normal IoT Job, so the device receives a new `jobs/notify`. Sub-flow A then registers it as `otaUpdateAvailable`. This is how the loop closes. [Inference from the design; not tested here.]

---

## 6. Data and state changes

### DynamoDB table `iot2_ota_status` (name from `OTA_STATUS_TABLE`)

| Attribute | Source |
|---|---|
| `id` (partition key) | `deviceId` |
| `key` (sort key) | `OTA#nga#<jobId>` |
| `namespace`, `jobId`, `deviceId`, `context` | event / constants |
| `status` | internal OTA status |
| `payload` | JSON **string** `{otaUpdateId, status, timestamp}` (for in-progress events, the device's full payload) |
| `timestamp`, `version` | event time; `version` is the parser's `getJobVersion()` (`"1"`) |
| `jobType`, `updateType`, `otaUpdateMethod` | scheduling, parser type, `IOT_JOBS` |
| `fwVersion`, `releaseVersion`, `dataModelVersion` | from job document or tags |
| `createdAt`, `updatedAt` | set by `updateOtaStatus` (`createdAt` only if not present) |

`updateOtaStatus` also accepts `deploymentId`, `parentDeploymentId`, `parentJobId` and `deploymentName`, but no code in this flow sets them (likely leftovers from the Greengrass-deployment flow; [Inference]).

Primary-key shape (`id` + `key`) is confirmed from the code. The table definition itself is **not** in this repo (the stack imports table names only).

### AppSync mutation payload (`updateEventStatus`)

| Field | Source |
|---|---|
| `deviceId` | event |
| `payload` | JSON string |
| `context` | `"system"` or stored context |
| `eventType` | internal status or device event name |
| `dataModelVersion` | the `version` field of the processed event |

### Record lifecycle

```mermaid
stateDiagram-v2
    [*] --> otaUpdateAvailable: jobs/notify (new QUEUED job)
    otaUpdateAvailable --> otaUpdateInprogress: device event
    otaUpdateAvailable --> otaUpdateDelayed: device event
    otaUpdateDelayed --> otaUpdateInprogress: device event
    otaUpdateInprogress --> otaUpdateDelayed: device event
    otaUpdateAvailable --> Deleted: jobExecution event
    otaUpdateInprogress --> Deleted: jobExecution event
    otaUpdateDelayed --> Deleted: jobExecution event
    Deleted --> [*]
```

- `Deleted` covers all terminal IoT statuses: `SUCCEEDED`, `FAILED`, `REJECTED`, `REMOVED`, `CANCELED`, `TIMED_OUT`. Each one is **sent to AppSync** with its mapped status, then the row is removed. So the table holds only *active* jobs. History is not kept here.
- The arrows between `Inprogress` and `Delayed` come from the code accepting both event types at any time. No guard checks the current status. The real order of device events is **not confirmed** from the provided code.

---

## 7. Error handling and failure scenarios

| Scenario | Behavior | Source |
|---|---|---|
| Unknown `eventSource` | Log and return. | `otaEventsHandler.ts` |
| Any exception in a processor | Logged by the processor, rethrown, then caught by `handler` and logged again. The Lambda returns success. **No retry, no DLQ (dead-letter queue) configured in the stack.** | `otaEventsHandler.ts`, stack file |
| Missing fields (`deviceId`, `jobId`, `status`, `otaUpdateId`) | Throws `Required...missing`. Ends up only in logs. | processors |
| Device unknown, or type unsupported | Log and skip. Silent from the outside. | `processIotJobNotifyEvent` |
| Job already stored | Filtered out (`filterJobQueueWithMap`). This gives idempotency for **repeated notifies**. | `otaStatusHelper.ts` |
| Unknown job-document format | `JobProcessorFactory` throws. Fails the notify event. Sibling jobs in the same `Promise.all` may still be saved. | `JobProcessorFactory.ts` |
| Job has no tags | `listTags` may return no tags, so `tags` is `undefined`. `CombinedFwAndAppProcessor` and `TypeCProcessor` use `this.tags.releaseVersion` (no `?.`) and would throw. `ReleaseProcessor` uses `tags?.`. [Reading of code; not tested.] | `jobTypes/*` |
| Event for a job with no stored record | Ignored (log). This protects against late, out-of-order, or foreign events. | `processOTAJobStatusUpdate`, `processIotJobExecutionEvent` |
| Partial failure (DynamoDB OK, AppSync fails) | `Promise.all` rejects. The DB write is **not rolled back**. The error is only logged. For notify events, the next `jobs/notify` will skip the job (record exists), so the AppSync event is lost. | `processIotJobItem` |
| Partial failure on terminal event (AppSync OK, delete fails, or reverse) | Both run in parallel with no compensation. If the delete succeeds and AppSync fails, the notification is lost. If the delete fails, a stale row stays, and a later notify treats the job as known. | `processIotJobExecutionEvent` |
| AppSync returns an HTTP error or GraphQL `errors` | **Not detected.** The code parses the JSON and logs it. It throws only if `fetch`/signing throws. | `sendEventStatusUpdatesToAppsync.ts` |
| Duplicate / concurrent notify events | Two parallel invocations can both see "no record" and both save and notify. The DB write is an upsert, so the row is fine. AppSync may get two events. [Inference from code; no locking or conditional write.] | `updateOtaStatus` |
| Timeout | Lambda timeout is 30 s. Nothing in the code handles it. Behavior on timeout: **Not confirmed from the provided code.** | stack file |
| Retry limit reached | `retryJobCnt == maxRetryCnt` stops creation. | `ioTJobRetryService` |
| Retry: device type not eligible, or `jobArn` missing | Return without a new job. | `ioTJobRetryService` |
| System reset: `site_controller` row not found | `siteControllerIdQueryResult[0].site_controller_id` throws a `TypeError`. DynamoDB tables were already cleared (no cross-store rollback). | `resetSqlDbTables.ts` |
| System reset: large data | `deleteDynamoDbItemsByDeviceId` does one `query` with no pagination, and ignores `UnprocessedItems` from `batchWrite`. | `deleteDynamoDbData.ts` |

**Recovery.** There is no replay mechanism in this repo. Recovery depends on the next event (for example the next `jobs/notify`, or the terminal job execution event). Manual replay is **not confirmed**.

---

## 8. Security and reliability

| Topic | What the code shows |
|---|---|
| **Who may call the Lambda** | Only `iot.amazonaws.com` (`addPermission("AllowIoTInvoke")`). No source ARN or account condition is set in this call. |
| **AppSync auth** | Requests are signed with **AWS SigV4** (service `appsync`) using the Lambda role credentials. |
| **Secrets** | MySQL credentials come from Secrets Manager (`getSecretValue`, `parseSecretValue`) and are cached in memory. IAM allows `secretsmanager:GetSecretValue` only on the configured secret ARN. No secrets are in code. |
| **SQL injection** | Queries use `?` placeholders (parameterized). |
| **Network** | Lambda runs in a VPC with a configured security group. `allowPublicSubnet: true` is set. |
| **Input validation** | Light: presence checks only. Fields are not validated for format or length. The device id comes from the MQTT topic (`topic(3)`), set by the rule SQL, not by the payload. [Whether device identity is enforced by IoT policies is **not confirmed from the provided code**.] |
| **IAM breadth** | The Lambda role has the AWS managed policies `AmazonDynamoDBFullAccess`, `AWSAppSyncInvokeFullAccess`, `AWSGreengrassFullAccess`, `AWSIoTConfigAccess`, plus `ec2:*NetworkInterface` on `*`, `iot:ListTagsForResource`/`TagResource` on `*`, and `iam:PassRole` for the presign role. These are **broader than least privilege**. |
| **`iam:PassRole` / presign role** | `platform-nga-ota-service-fw-presigning-role`, assumable by `iot.amazonaws.com`, has `AmazonS3ReadOnlyAccess`. The retry job copies `presignedUrlConfig` so devices can download from S3 with it. |
| **Encryption** | Not configured in this repo. Platform defaults (TLS, encryption at rest) are **not confirmed from the provided code**. |
| **Idempotency** | Notify: yes, by skipping known `jobId`s. Upsert writes are repeat-safe. Not safe: concurrent duplicates, AppSync de-duplication. |
| **Retry safety** | `maxRetryCount` (default 3) limits loops. Retry is off in every config file (`iotJobsRetryEnabled: "false"` in dev, dev-integration, test, stage, main). |
| **Logging risk** | The full inbound event and DynamoDB params are logged. Review for personal data. The Lambda logs job documents' parameters and the secret *name* (not the value). |

---

## 9. Observability and testing

**Logging.** Only `console.log` / `console.error` to CloudWatch Logs. Each step logs a message and often the parameters. Failures print `error occured while processing ...`.

**Metrics, traces, alarms, DLQ.** Not defined in `lib/platform-nga-ota-service-stack.ts` (no alarms, no X-Ray setting, no DLQ). The tag `devsecopsmonitoring` is `"false"` in `dev.json`. Anything configured outside this repo is **not confirmed**.

**Because the handler swallows errors, a failed event looks like a success in Lambda's own `Errors` metric.** You would need log-based filters to detect failures.

**Tests.**
- Jest + `ts-jest`. About 30 files under `test/` cover services, job processors and utils.
- GitHub workflow `.github/workflows/tests.yml` runs `jest --coverage` with an **80% global threshold** on branches, functions, lines and statements.
- Related tests: `processIotJobNotifyEvent`, `processIotJobItem`, `processIotJobExecutionEvent`, `processEventChannelEvent`, `processOTAJobStatusUpdate`, `processGenericEvent`, `processSystemResetEvent`, `ioTJobRetryService`, `JobProcessorFactory`, and the three job type classes.
- **Gap.** There is no `test/handlers/` test, so the `handler` dispatch and its catch-all are not unit tested.
- No integration or end-to-end tests are visible.

**Useful test cases to add or check**
1. Unknown `eventSource` returns without error.
2. Processor throws: handler still resolves (documents the swallow behavior).
3. Notify with empty `QUEUED` array.
4. Job with no tags for each parser.
5. AppSync returning a GraphQL `errors` body.
6. Job ids containing `-` in the retry service.
7. Execution event with an unmapped status such as `IN_PROGRESS` (maps to `otaUpdateFailed` and deletes the row).

---

## 10. Important design decisions and trade-offs

| Decision | Benefit | Drawback | Rationale status |
|---|---|---|---|
| **One Lambda with a dispatch map** (`eventProcessors`) | Simple deployment. One IAM role. Easy to add a source. | Single blast radius. A broad role is shared by all flows. | Inference. |
| **IoT rule SQL adds `eventSource`** | Routing is cheap and done in the platform. | Logic is split between the CDK/JSON config and code. | Confirmed mechanism; reasons inferred. |
| **Direct rule-to-Lambda, no queue** | Low latency, no extra component. | No buffering, no replay, no DLQ. Handler swallows errors, so events can be lost. | Confirmed absence of a queue; reasons inferred. |
| **Store only *active* OTA jobs** (delete on terminal) | Small table. Cheap "is there a pending job?" queries. Natural filter that drops late events. | No history in this table. Delete + notify not atomic. | Confirmed behavior. |
| **Query by device, then filter in memory** for new jobs | One query per notify. Simple. | Reads all of a device's rows. Fine for few jobs per device. | Inference. |
| **Parser per job-document format (factory)** | Old and new job formats coexist (`TYPE_C`, `RELEASE`, `COMBINED_FW_AND_APP`). Constants mention phasing out old flags. | Each new format = new class. Inconsistent null handling. | Constants.ts comment confirms migration. |
| **Save and notify in parallel (`Promise.all`)** | Lower latency. | No ordering or transaction. Partial failures (section 7). | Inference. |
| **Retry by creating a *new* job** | Works with IoT Jobs semantics. `SNAPSHOT` job targets one device. Original job unchanged. | Retry count is stored in **tags**, so it needs extra API calls. A tag-based limit depends on correct tag copying. | Confirmed mechanism. |
| **Feature flag for retry** (`IOT_JOBS_RETRY_ENABLED`) | Safe rollout. | Off everywhere in the checked-in config. | Confirmed. |

**Alternatives an interviewer may raise:** SQS/EventBridge between IoT and Lambda with a DLQ; throw errors so Lambda or the queue retries; conditional writes (`attribute_not_exists`) for idempotency; DynamoDB Streams to drive AppSync; Step Functions for retry; least-privilege IAM; keeping job history with a status field and TTL instead of deleting.

---

## 11. Code map

| File | Name | Responsibility |
|---|---|---|
| `lib/platform-nga-ota-service-stack.ts` | `PlatformNgaOtaServiceStack` | Creates the Lambda, 3 IoT rules, permissions, optional Firehose, env vars. |
| `lib/platform-nga-ota-service-iam-role-stack.ts` | `PlatformNgaOtaServiceIamRoleStack` | Presign role used for firmware download URLs. |
| `lib/config/*.json` (`dev`, `dev-integration`, `test`, `stage`, `main`) | rule SQL, retry flags, table names | Per-environment configuration. |
| `resources/lambda/src/handlers/otaEventsHandler.ts` | `handler`, `eventProcessors` | Entry point and dispatcher. |
| `resources/lambda/src/constants/Constants.ts` | `Constants` | Event sources, statuses, mapping, prefixes. |
| `resources/lambda/src/config/config.ts` | `config`, `parseListEnv`, `parseBooleanEnv` | Reads env variables with defaults. |
| `.../services/processIotJobNotifyEvent.ts` | `processIotJobNotifyEvent` | Notify flow: device check, find new jobs. |
| `.../services/processIotJobItem.ts` | `processIotJobItem` | Read job document and tags, build record, save + notify. |
| `.../services/JobProcessorFactory.ts` | `JobProcessorFactory.create` | Choose parser by document format. |
| `.../jobTypes/ReleaseProcessor.ts`, `CombinedFwAndAppProcessor.ts`, `TypeCProcessor.ts` | classes implementing `IJobProcessor` | Extract versions, scheduling, update type. |
| `.../services/processEventChannelEvent.ts` | `processEventChannelEvent` | Route device events by `eventType`. |
| `.../services/processOTAJobStatusUpdate.ts` | `processOTAJobStatusUpdate` | Update record and notify for in-progress/delayed. |
| `.../services/processGenericEvent.ts` | `processGenericEvent` | Forward generic events to AppSync. |
| `.../services/processSystemResetEvent.ts` | `processSystemResetEvent` | Orchestrates the reset. |
| `.../services/resetDynamoDbTables.ts`, `deleteDynamoDbData.ts` | `resetDynamoDbTables`, `deleteDynamoDbItemsByDeviceId` | Delete device rows from telemetry and current-state tables. |
| `.../services/resetSqlDbTables.ts`, `connectToDatabase.ts`, `queryDatabase.ts`, `getSecretValue.ts`, `secretsManager.ts`, `utils/parseSecretValue.ts` | same names | MySQL cleanup using Secrets Manager credentials. |
| `.../services/processIotJobExecutionEvent.ts` | `processIotJobExecutionEvent` | Terminal job status: notify, delete, retry. |
| `.../services/ioTJobRetryService.ts` | `iotJobRetryService` | Create retry job with limits. |
| `.../services/getIoTJobRetryCount.ts` | `getRetryJobCount` | Reads `RetryJobNumber` tag (paged). |
| `.../services/createIotJob.ts`, `describeJob.ts`, `getIotJobDocument.ts`, `listTagsIoTResource.ts` | thin IoT SDK wrappers | IoT API calls. |
| `.../services/getDeviceDetails.ts` | `getDeviceDetails` | Read `device_details`. |
| `.../services/getOtaStatus.ts`, `queryOtaStatus.ts`, `updateOtaStatus.ts`, `deleteOTAStatus.ts` | same names | CRUD on `iot2_ota_status`. |
| `.../services/sendEventStatusUpdatesToAppsync.ts` | `sendEventStatusUpdatesToAppsync` | SigV4-signed GraphQL mutation. |
| `.../utils/otaStatusHelper.ts` | `mapIoTJobStatusToOtaStatus`, `getThingNameByThingARN`, `convertToMilliseconds`, `filterJobQueueWithMap`, `createJobMapWithJobList`, `isDeviceTypeSupported`, `isDeviceTypeRetryEligbale` | Pure helpers. |
| `.../models/jobEvents.ts`, `models/IotJobs.ts` | event interfaces, `IJobProcessor` | Types. |
| `documentation/LLD/*.puml` | sequence/activity diagrams | Design notes; **partly out of date** (section 14). |
| `test/**` | Jest tests | Unit tests per service. |

The Lambda source folder also contains compiled `.js` and `.d.ts` files next to the `.ts` files. The CDK `entry` points at the `.ts` file.

`removeThingFromGroup.ts` and `describeJobExecution.ts` exist but are not called by this flow's code.

---

## 12. Interview questions and answers

> Do not claim ownership of anything unless it is true. Replace each **[add your exact contribution]**.

### Q1. Walk me through the OTA event handler.
**Answer:** "It's one Lambda behind three AWS IoT topic rules. The rule SQL adds an `eventSource` field. The handler looks it up in a map and runs one processor. For a new job, it checks the device type, finds jobs we haven't stored, parses the job document, stores an `otaUpdateAvailable` record in DynamoDB and sends an AppSync mutation. Device events like in-progress update that record. When the job reaches a terminal state we notify, delete the record and optionally create a retry job."
- **Follow-ups:** Why a map and not a switch? How do you add a new event source?
- **Mention:** `eventProcessors`, `Constants.EVENT_SOURCES`, rule SQL, `iot2_ota_status` key `OTA#nga#<jobId>`.

### Q2. Why one Lambda for three event types?
**Answer:** "They share the same data (OTA table, device table, AppSync) and the same IAM and VPC setup. One deployable keeps things simple. The cost is a shared blast radius and a broad role."
- **Follow-up:** When would you split it? (Different scaling, different permissions, or team ownership.)
- **Warning:** The code does not state the team's reasoning. Say "I believe" for motivation.

### Q3. What was your contribution?
**Answer:** "[add your exact contribution]". Tie it to specific files, e.g. `processIotJobExecutionEvent.ts` or the retry service, only if true.

### Q4. How do you avoid processing the same job twice?
**Answer:** "On each notify I query the device's rows in `iot2_ota_status` and drop jobs whose `jobId` is already stored. Writes are `UpdateItem` upserts with `createdAt` set `if_not_exists`. It is not a strict guarantee: two concurrent invocations could both pass the check, because there is no conditional write or lock."
- **Follow-up:** How would you make it strict? A conditional `attribute_not_exists(key)` put, or a DynamoDB transaction.

### Q5. What happens if AppSync is down?
**Answer:** "If the call throws, `Promise.all` rejects, the handler catches and logs, and the Lambda still returns success. No retry. The DynamoDB write may already have happened, so later notifies skip the job and the app never sees that event. A bad HTTP status or GraphQL error is not even treated as failure, since the code only logs the response."
- **Mention:** this is a known gap. Fixes: rethrow plus DLQ/queue, check `response.errors`, outbox pattern.

### Q6. Why does the handler swallow errors?
**Answer:** "The `try/catch` logs and returns. That avoids Lambda re-running a half-done event. But it also removes automatic retry and hides failures from Lambda metrics."
- **Warning:** Whether this was intentional is **not confirmed from the provided code**.

### Q7. How does retry work?
**Answer:** "Only on `FAILED`, `TIMED_OUT` or `REJECTED`, and only if `IOT_JOBS_RETRY_ENABLED` is true (it's false in all checked-in configs). We check the device type is allowed, read the failed job's `RetryJobNumber` tag, and stop at `IOT_JOBS_MAX_RETRY_COUNT` (default 3). Otherwise we create a new job `RETRY-<original>-<timestamp>` with the same document, the merged tags and the same timeout and presigned URL config, targeting that device with `SNAPSHOT` selection."
- **Follow-ups:** Why a new job? How do you stop infinite loops? What if the job id has a hyphen? (Code uses `split('-')[1]`, so ids with hyphens would give the wrong "original" id. Existing tags like `RetryJobNumber` are also copied, so a second retry may send duplicate tag keys. Not confirmed whether IoT rejects it. Verify before saying.)

### Q8. Why delete the OTA record instead of keeping a status?
**Answer:** "The table represents *currently active* updates. Deleting on any terminal status keeps it small and makes late device events harmless, since they find no record and are ignored. History, if needed, has to live elsewhere (AppSync consumers, or the Firehose-to-S3 path for custom events)."
- **Trade-off:** no audit trail in this table; delete and notify aren't atomic.

### Q9. How do you support different job document formats?
**Answer:** "`JobProcessorFactory.create` looks at `updates[0].otaUpdate.updateType`. `RELEASE` and `COMBINED_FW_AND_APP` are the new spec. Anything with `instructions` is the older Type C. Each class implements `IJobProcessor`, so downstream code just calls getters."
- **Gotcha:** Unknown format throws. Missing tags can break two parsers.

### Q10. Security of this flow?
**Answer:** "IoT is the only invoker. Calls to AppSync are SigV4-signed with the Lambda role. DB credentials come from Secrets Manager and SQL is parameterized. The weak spot is IAM: the role uses full-access managed policies for DynamoDB and Greengrass. I'd scope it down."
- **Warning:** Device-level authorization (IoT policies) is outside this repo.

### Q11. How would this scale?
**Answer:** "Lambda scales per message. DynamoDB access is by partition key `id` (device), which spreads load. Pain points: the MySQL pool in a Lambda, a full-device query per notify, and no buffering during bursts, for example many devices notified at once for a big rollout."
- **Detail:** `connectToDatabase` has a bug: `(config.CONNECTION_LIMIT || '0', 10)` uses the comma operator, so the limits are always `10`, ignoring config. And `resetSqlDbTables` never calls `connection.release()`.
- **Warning:** Real traffic numbers are not in the repo. Don't quote any.

### Q12. How is it tested?
**Answer:** "Jest unit tests per service with mocked AWS calls, and an 80% global coverage gate in the GitHub Action. I'd add a handler test and an integration test with a real IoT rule."
- **Gap:** No test for `otaEventsHandler.ts`.

### Q13. What would you improve first?
**Answer (pick what you believe):** rethrow errors into a queue/DLQ, check AppSync response errors, conditional writes, least-privilege IAM, alarms on log error patterns, fix `eventSource`-level inconsistencies such as unit handling of timestamps.

### Q14. What happens on a system reset?
**Answer:** "`systemResetCompleted` triggers a cleanup. We delete the device's rows from two DynamoDB tables, then delete related rows in MySQL (`space_equipment_mapping`, `space`, `site_equipment`, `favorite_items`). The commented-out statements for `space_controller` and the site link are not active."
- **Failure:** DynamoDB is cleared first. If MySQL fails, there is no rollback. The MySQL deletes are not in a transaction. [Confirmed from reading: no `BEGIN`/`COMMIT`.]

### Q15. Where might data be wrong?
**Answer:** "Timestamps: execution events are multiplied by 1000, but notify uses `queuedAt` as given, and device events use the device's `timestamp` (the sample is in milliseconds). The unit of `queuedAt` is **not confirmed** from the code. Also, an unrecognized IoT status is mapped to `otaUpdateFailed` and deletes the record."

---

## 13. Quick revision sheet

### The flow in 7 steps
1. IoT rule matches a topic and adds `eventSource`, then invokes the Lambda.
2. `handler` looks up `eventProcessors[eventSource]`. Unknown: log and return. Errors: log only.
3. **Notify:** device supported? Filter new jobIds. Parse job document. Save `otaUpdateAvailable` and send to AppSync.
4. **Event channel:** `otaUpdateInprogress` / `otaUpdateDelayed` update the record and notify. `systemResetCompleted` wipes data. Others go to AppSync only.
5. **Job execution:** map status, send to AppSync, delete the record.
6. If `FAILED`, `TIMED_OUT` or `REJECTED` and retry is enabled: create `RETRY-<id>-<ts>` (max 3).
7. The new job produces a new notify, and the cycle repeats.

### Components
- **IoT rules**: route + tag. **Lambda handler**: dispatch. **Processors**: logic. **Factory + parsers**: read the job document. **DynamoDB `iot2_ota_status`**: active jobs. **`device_details`**: device type. **AppSync**: notify apps. **`iotJobRetryService`**: retry.

### Data and status changes
- Key: `id = deviceId`, `key = OTA#nga#<jobId>`.
- `QUEUED` → row created as `otaUpdateAvailable`.
- Device events → `otaUpdateInprogress` / `otaUpdateDelayed`.
- Terminal → AppSync event with mapped status, row **deleted**.
- Unknown IoT status → `otaUpdateFailed`.

### Top failure cases and protections
| Failure | Protection / behavior |
|---|---|
| Duplicate notify | Skip stored `jobId`s |
| Late or unknown event | Ignored if no record |
| Retry loop | Max count (3), flag off by default, device-type allow list |
| Any exception | Logged only. **No retry, no DLQ.** |
| AppSync failure | Event lost; DB not rolled back |

### Five key facts
1. The handler never throws to Lambda.
2. `eventSource` is added by IoT rule SQL, not by the device.
3. The OTA table holds only active jobs.
4. Retry is disabled in all checked-in configs.
5. Only IoT Jobs are handled in code. No Greengrass-deployment path exists here.

### Active-recall quiz
1. What field decides which processor runs, and who sets it?
2. What status does a `QUEUED` job get?
3. What happens to the row when a job `SUCCEEDED`?
4. Which three IoT statuses can trigger a retry, and what two conditions must hold?
5. What does `processGenericEvent` store?
6. What does an unmapped IoT status become?
7. Name one reason the same event could be notified to AppSync twice or lost.

### Check your answers
1. `eventSource`, added by the IoT rule SQL (`IOT_JOB_NOTIFY`, `IOT_JOB_EXECUTION`, `EVENT_CHANNEL`).
2. `otaUpdateAvailable`.
3. AppSync gets `otaUpdateSucceeded` and the row is deleted.
4. `FAILED`, `TIMED_OUT`, `REJECTED`; retry flag enabled, and the device type is in `RETRY_ACCEPTED_TYPES` (and the count is below max).
5. Nothing. It only forwards to AppSync.
6. `otaUpdateFailed`.
7. Concurrent invocations (duplicate), or AppSync failure after the DB write with errors swallowed (lost).

### 30-second interview summary
"Our OTA events handler is a single Lambda fed by three IoT rules. It tracks active firmware updates per device in DynamoDB and pushes status to the apps through AppSync. New jobs become `otaUpdateAvailable`, device events move them to in-progress or delayed, and terminal job events notify, delete the record and can trigger a limited retry. It's simple and low-latency, but errors are logged and swallowed, so there's no automatic retry or DLQ. I'd add those first. [add your exact contribution]"

---

## 14. Accuracy and open questions

| Item | Status | What is needed to confirm |
|---|---|---|
| Greengrass-deployment handling | **Not present** in the Lambda code, despite README, `AWSGreengrassFullAccess` and `.puml` diagrams. | Check whether another repo/service owns it. |
| LLD `.puml` files vs code | Diagrams mention default `FORCE_UPDATE`, Greengrass branches, a notification flag, and Greengrass retry. None are in code. | Update diagrams or confirm they describe another version. |
| Device-side component and publish topics | `event/nga/<x>/<deviceId>/<context>` is from rule SQL. The 5th segment and the publisher are **not confirmed**. | Device component repo. |
| Unit of `queuedAt` and execution-event `timestamp` | Execution `* 1000` suggests seconds. `queuedAt` is used unchanged. **Not confirmed.** | A real event sample from CloudWatch. |
| Whether IoT sends `IN_PROGRESS`/`DELETED` to `$aws/events/jobExecution/+/+` | Code would map unknown statuses to `otaUpdateFailed` and delete the row. | AWS IoT Jobs events documentation and logs. |
| How the IoT rule invokes the Lambda (sync/async) and retry on error | Not in repo. Handler swallows errors anyway. | AWS docs and Lambda invoke config. |
| AppSync schema, auth mode, subscriptions, consumers | **Not confirmed.** | AppSync API repo. |
| DynamoDB table definitions (keys, TTL, streams, encryption) | Only key usage in code. | Table IaC. |
| DB engine and schema for reset | `mysql2` used. Aurora is inferred from the secret name. | DB IaC. |
| Why the handler swallows errors | **Not confirmed from the provided code.** | Team decision / PR history. |
| Alarms, dashboards, DLQ | None in this repo. | Platform monitoring config. |
| `enableS3DataLogging` for `main`/`stage` | `main.json` has no such key in my search. Behavior depends on `lib/config/config.ts`. Not verified. | Read `lib/config/config.ts` and `main.json`. |
| Duplicate tag keys on second retry | Possible by code reading. **Not confirmed** that IoT rejects it. | Test a second retry in dev. |
| Retry original-id parsing with hyphens | `split('-')[1]` by code reading. | Unit test with hyphenated ids. |
| Actual traffic/scale, SLAs | Not in repo. | Ops data. |
| Production IoT retry state | Config files show `false`. Runtime value in prod not confirmed. | Deployed Lambda env vars. |
