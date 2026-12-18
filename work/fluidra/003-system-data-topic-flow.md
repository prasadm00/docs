# Flow of MQTT topic `data/+/+/system`

This document explains what happens when a device publishes to `data/nga/{deviceId}/system`.

Repos involved:

| Repo | Role |
|---|---|
| `4-nga-telemetry` (platform-nga-telemetry-service) | Receives the message and decides where it goes |
| `3-activity-data-mgmt` (platform-nga-activity-data-management) | Stores activities in MySQL and Firehose |
| `8-appsync` (platform-nga-appsync-services) | Pushes live data to the app |
| `5-state-management` | Has a publisher for this topic, but it is switched off |

---

## 1. Big picture

```mermaid
flowchart LR
    D[Device / Controller] -->|MQTT data/nga/deviceId/system| R[IoT Rule<br/>NGASystemDataHandler]
    R --> L[Lambda<br/>systemDataHandler]
    L -->|name = ActivityData| A[Activity path]
    L -->|any other name| B[AppSync path]
    A --> DB[(MySQL activity_log)]
    A --> FH[Firehose / S3 data lake]
    B --> AS[AppSync<br/>updateTelemetryData]
    AS --> APP[Mobile / Web app<br/>live update]
```

The Lambda checks one field, `name`. It sends the event down one of two paths.

| Path | Stored? | Live push to app? |
|---|---|---|
| `ActivityData` | Yes. MySQL `activity_log`, plus Firehose when configured | No |
| Anything else | No | Yes, through AppSync (pass-through, nothing saved) |

---

## 2. Activity path in detail

Example: a user changes the VS pump speed. The device reports `filtrationPumpSpeedChanged`.

```mermaid
flowchart TD
    S([systemDataHandler receives event]) --> C{name = ActivityData?}
    C -- No --> X[Send to AppSync]
    C -- Yes --> V{All required fields present?<br/>who, where, what, action,<br/>when, timestamp, deviceId}
    V -- No --> DROP1([Drop and log warning])
    V -- Yes --> SP{Space activity from<br/>fluidraPool / fluidraPro / CXPortal?}
    SP -- Yes --> DROP2([Skip: API already logged it])
    SP -- No --> M[Map activityType to an activity name<br/>e.g. filtrationPumpSpeedChanged]
    M --> K{Supported type?}
    K -- No --> DROP3([Drop: Unsupported activity])
    K -- Yes --> SITE[Find siteId in MySQL<br/>site_controller by serial number<br/>cached 60 s]
    SITE --> HS{Device has a site?}
    HS -- No --> DROP4([Drop: no site])
    HS -- Yes --> U[Find user info<br/>Pool DB or Cognito<br/>failure is not fatal]
    U --> INV[Invoke Lambda<br/>nga-ActivityDataQueueHandler]
    INV --> Q[Validate fields and send to SQS]
    Q --> MGR[ActivityDataManager<br/>SQS consumer]
    MGR --> INS[(INSERT into activity_log)]
    MGR --> FIRE[Firehose putRecord<br/>best effort]
```

### Which activity types are mapped

Handlers are in `resources/lambda/systemDataHandler/handlers/`.

| `activityType` | Handler | Examples of resulting activity |
|---|---|---|
| outcome | handleOutcomeEvent | filtrationTurnedOn / Off, filtrationPumpSpeedChanged, waterfeatureTurnedOn, outcomeCreated |
| thermostat | handleThermostatEvent | thermostatTurnedOn, headSetPointUpdated |
| lightgroup | handleLightGroupEvent | lightGroupColorChanged, lightGroupTurnedOn |
| scene | handleSceneEvent | sceneStarted, sceneStopped |
| schedule | handleScheduleEvent | scheduleCreated, scheduleUpdated |
| space | handleSpaceEvent | spaceCreated, spaceUpdated |
| equipmentAvailable / equipmentUnavailable | handleEquipmentEvents | equipmentConnected, equipmentDisconnected |
| system, systemConnected, systemDisconnected, enterServicemode, exitServicemode, factoryReset | handleSystemEvent | systemConnected, systemServiceModeOn |
| other | handleOtherEvent | other activities |

---

## 3. Sequence for a pump speed change

```mermaid
sequenceDiagram
    participant Dev as Controller
    participant IoT as IoT Core Rule
    participant Sys as systemDataHandler
    participant DB as MySQL
    participant Q as ActivityDataQueueHandler
    participant SQS as SQS
    participant Mgr as ActivityDataManager
    participant FH as Firehose

    Dev->>IoT: publish data/nga/ID/system (ActivityData)
    IoT->>Sys: invoke Lambda
    Sys->>Sys: validate and map to filtrationPumpSpeedChanged
    Sys->>DB: SELECT site_id FROM site_controller
    Sys->>Sys: get user info (Pool DB or Cognito)
    Sys-)Q: async invoke
    Q->>SQS: sendMessage
    SQS->>Mgr: deliver message
    Mgr->>DB: INSERT INTO activity_log
    Mgr-)FH: putRecord (best effort)
```

---

## 4. Switched-off publisher

`5-state-management` has `publishEvent()`. It would publish `systemConnected` or `systemDisconnected` to `data/nga/{deviceId}/system`. The call in `connectionStatusHandler.ts` (line 93) is commented out. Today only the device publishes to this topic.

---

## 5. Things to know

- Drops are silent. Missing fields, unsupported types or a device with no site only produce a log line.
- The Lambda catches its own errors, so there are no retries on the system-data Lambda. Failures there don't reach its DLQ.
- Retries and the DLQ apply only after the message is in SQS (ActivityDataManager).
- The non-activity path calls `updateTelemetryData`. Older docs say `updateDeviceState`, which is wrong.
- Current device state (for example the pump's present speed) is not stored by this topic. It is stored by the docsync and fullsync path in `5-state-management`.

## 6. Key files

| File | Purpose |
|---|---|
| `4-nga-telemetry/.../lib/platform-nga-system-data-service-stack.ts` | IoT rule and Lambda definition |
| `4-nga-telemetry/.../resources/lambda/systemDataHandler/src/systemDataHandler.ts` | Entry point and the ActivityData check |
| `.../services/processActivityData.ts` | Validation, site and user lookup |
| `.../services/activityProcessor.ts` | Maps activity type to handler |
| `.../services/sendSystemDataToAppsync.ts` | AppSync path |
| `3-activity-data-mgmt/.../lambda/ActivityDataQueueHandler.ts` | Validates and queues |
| `3-activity-data-mgmt/.../lambda/ActivityDataManager.ts` | Writes MySQL and Firehose |
