# platform-nga-appsync-services

The real-time messaging layer of the NGA (IoT 2.0) platform. It is an **AWS AppSync GraphQL API**, defined with **AWS CDK (TypeScript)**, that turns "something happened" (a pump disconnected, a device replied, a schedule changed) into a **live push** to the right user's app.

> **One sentence to remember:**
> *Backends call a **mutation** to post a message. AppSync **broadcasts** it to every **subscription** whose arguments match the message. This repo defines the schema, the auth, and the wiring. It stores nothing.*

---

## Table of contents

1. [The 60-second mental model](#1-the-60-second-mental-model)
2. [Vocabulary you must know](#2-vocabulary-you-must-know)
3. [Big picture architecture](#3-big-picture-architecture)
4. [End-to-end flow: an alert reaches a phone](#4-end-to-end-flow-an-alert-reaches-a-phone)
5. [The golden rule of subscription filtering](#5-the-golden-rule-of-subscription-filtering)
6. [The bug we fixed (case study)](#6-the-bug-we-fixed-case-study)
7. [Repository tour](#7-repository-tour)
8. [How the CDK stack is built](#8-how-the-cdk-stack-is-built)
9. [Every API operation in this service](#9-every-api-operation-in-this-service)
10. [Two kinds of resolvers: VTL and JS](#10-two-kinds-of-resolvers-vtl-and-js)
11. [Authentication and authorization](#11-authentication-and-authorization)
12. [Configuration and environments](#12-configuration-and-environments)
13. [Deployment pipeline](#13-deployment-pipeline)
14. [Local development](#14-local-development)
15. [Troubleshooting playbook](#15-troubleshooting-playbook)
16. [Known gotchas in this repo](#16-known-gotchas-in-this-repo)
17. [Interview Q&A](#17-interview-qa)
18. [Memory cheat sheet](#18-memory-cheat-sheet)

---

## 1. The 60-second mental model

Think of a **radio station**.

| Radio world | AppSync world |
|---|---|
| A reporter calls the station with a news item | A backend Lambda calls a **mutation** (`postAlertEvent`) |
| The station broadcasts it | AppSync **publishes** the mutation result |
| Listeners tune in to a channel ("only traffic for Route 5") | Clients open a **subscription** with arguments (`userId: "78e1..."`) |
| A listener only hears news on their channel | AppSync **filters** by matching arguments to result fields |
| The station keeps no archive | The `NONE` data source stores nothing |

Three jobs, three places:

```mermaid
flowchart LR
    P["Publisher<br/>(Lambda in another repo)"] -->|"mutation"| A["AppSync API<br/>(THIS repo)"]
    A -->|"WebSocket push"| S["Subscriber<br/>(mobile / web app)"]
```

---

## 2. Vocabulary you must know

| Term | Plain meaning | Example here |
|---|---|---|
| **GraphQL** | A query language where the client asks for exactly the fields it wants | `{ alertId siteId }` |
| **Schema** | The contract: which types, fields, operations exist | `lib/schema/schema.graphql` |
| **Query** | Read data | `getCommand` |
| **Mutation** | Change or post data. Here it also triggers broadcasts | `postAlertEvent` |
| **Subscription** | "Keep me posted" over a WebSocket | `alertUpdatesSub` |
| **`@aws_subscribe`** | Links a subscription to the mutation(s) that feed it | `@aws_subscribe(mutations: ["postAlertEvent"])` |
| **Resolver** | Code that runs when a field is requested | `postAlertEventResolver.ts` |
| **Data source** | What a resolver talks to (DynamoDB, Lambda, HTTP, or nothing) | `NoneDataSource` |
| **NONE data source** | A pass-through. No database call. Used when you only want to relay data | all resolvers here |
| **VTL** | Velocity Template Language. The older resolver format | `postAlertEventResolver.ts` |
| **APPSYNC_JS** | The newer JavaScript resolver runtime | `resolvers/js/*.js` |
| **Selection set** | The list of fields in `{ ... }` after an operation | the fields under `postAlertEvent(...)` |
| **SigV4** | AWS request signing, used for IAM auth | the publisher Lambda signs its call |
| **Lambda authorizer** | A Lambda that decides if a caller may use the API | `nga_custom_lambda_authorizer` |
| **CDK** | Infrastructure as code. TypeScript that generates CloudFormation | `bin/`, `lib/` |

---

## 3. Big picture architecture

```mermaid
flowchart TB
    subgraph Producers["Producers (other repos)"]
        DEV["Devices / IoT Core"]
        SQS["SQS queue"]
        LAM["Notification Lambda<br/>builds input + SigV4 signs"]
        DEV --> SQS --> LAM
    end

    subgraph This["THIS REPO: platform-nga-appsync-services"]
        DOM["Custom domain<br/>iot2-appsync.fluidra-io-dev.com"]
        API["AppSync GraphQL API<br/>CncAppsyncAPI"]
        AUTHZ["Lambda authorizer<br/>nga_custom_lambda_authorizer"]
        SCH["Schema<br/>schema.graphql"]
        RES["Resolvers<br/>VTL + APPSYNC_JS"]
        NONE["NONE data source<br/>no storage"]
        DOM --> API
        API --- SCH
        API --> AUTHZ
        API --> RES --> NONE
    end

    subgraph Consumers["Consumers"]
        APP["Mobile / Web apps<br/>WebSocket subscriptions"]
    end

    LAM -->|"HTTPS mutation<br/>IAM / SigV4"| DOM
    APP -->|"HTTPS + WebSocket<br/>Lambda authorizer token"| DOM
    API -.->|"push matching events"| APP
```

Key facts:

- **No database.** Every resolver is attached to `NoneDataSource`. A mutation's input is echoed back as its result, and that result is what gets broadcast.
- **Two ways in.** Backends use **IAM (SigV4)**. End-user apps use the **Lambda authorizer** (the default mode).
- **One custom domain** fronts the API, so clients never see the raw `*.appsync-api.amazonaws.com` URL.

---

## 4. End-to-end flow: an alert reaches a phone

Real example from the logs: *"VSFHP270DV2A(6) Disconnected"* at site *Arman PM 10111*.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Device / Backend
    participant Q as SQS
    participant L as Notification Lambda
    participant AS as AppSync (this repo)
    participant R as postAlertEvent resolver
    participant App as User app (subscriber)

    App->>AS: subscribe alertUpdatesSub(userId: "78e1...")
    Note over AS: Stores a filter: userId == "78e1..."

    Dev->>Q: alert event (GEN001 disconnected)
    Q->>L: SQS batch
    L->>L: build AlertEventInput<br/>(timestampAlertId, expiresAt, payload as JSON string, userId)
    L->>L: sign request with SigV4 (service: appsync)
    L->>AS: POST /graphql mutation postAlertEvent(input)
    AS->>R: run request mapping template
    R-->>AS: payload echoed (NONE data source)
    AS->>AS: response = AlertEvent object
    AS-->>L: 200 { data: { postAlertEvent: {...} } }
    L->>Q: message succeeded (batch complete)

    AS->>AS: for each open subscription:<br/>does result.userId == filter.userId ?
    AS-->>App: push AlertEvent over WebSocket (only matching fields)
```

### Step by step, in words

1. **Subscribe first.** The app opens a WebSocket and registers `alertUpdatesSub(userId: ...)`. AppSync remembers: "deliver `postAlertEvent` results where `userId` equals this value."
2. **Event occurs.** A device alert lands on SQS.
3. **Lambda prepares the input.** It builds `AlertEventInput`. Notable details:
   - `timestampAlertId = "<seconds>#<alertId>"` is a unique sort key.
   - `expiresAt` is the event time plus 14 days, in seconds.
   - `payload` is an `AWSJSON` field, so the variable must be a **JSON string**, not an object.
   - `userId` is included so per-user routing works.
4. **Lambda signs and sends.** It uses SigV4 with service `appsync` and POSTs to the custom domain.
5. **Resolver runs.** The VTL template copies each input field into `payload`. The response template returns it unchanged.
6. **AppSync broadcasts.** Because `alertUpdatesSub` is declared with `@aws_subscribe(mutations: ["postAlertEvent"])`, AppSync checks every open subscription of that type.
7. **Filter decides.** Only subscribers whose argument values match the result fields receive the message.
8. **Lambda is non-fatal on failure.** Publish errors are logged, never thrown, so an AppSync outage never causes the SQS message to retry forever.

---

## 5. The golden rule of subscription filtering

```mermaid
flowchart TD
    A["Mutation runs and returns a result"] --> B{"For each open subscription:<br/>take each ARGUMENT the subscriber passed"}
    B --> C{"Is a field with the same name<br/>in the mutation RESULT?"}
    C -- "No" --> D["No value to compare<br/>message is NOT delivered"]
    C -- "Yes" --> E{"Do the values match exactly?"}
    E -- "No" --> F["Not delivered"]
    E -- "Yes" --> G["Delivered to this subscriber"]
```

Memorize these four lines:

1. A subscription argument is a **filter**.
2. The filter compares against fields in the **mutation's returned object**.
3. So the field must exist on the **output type** and be **selected by the mutation**.
4. Arguments the subscriber leaves out are **not** filtered.

> **Mnemonic: "Input in, output out."**
> A field that only exists on the `Input` type can go *into* the mutation but can never be used to route the message *out*.

Also remember: a subscriber receives only the fields **both** the mutation selected **and** the subscriber asked for.

---

## 6. The bug we fixed (case study)

**Symptom.** Lambda logs showed a perfect publish (`postAlertEvent` returned data, `userId` correct). The subscriber with `userId: "78e1..."` received nothing.

**Root cause.** `userId` existed on `AlertEventInput` but **not** on the `AlertEvent` output type.

```mermaid
flowchart LR
    subgraph BEFORE["BEFORE (broken)"]
        direction TB
        I1["AlertEventInput<br/>userId: String"] --> M1["postAlertEvent"]
        M1 --> O1["AlertEvent<br/>NO userId"]
        O1 --> X1["Filter userId == 78e1...<br/>nothing to compare"]
        X1 --> N1["Not delivered"]
    end
    subgraph AFTER["AFTER (fixed)"]
        direction TB
        I2["AlertEventInput<br/>userId: String"] --> M2["postAlertEvent"]
        M2 --> O2["AlertEvent<br/>userId: String"]
        O2 --> X2["Filter userId == 78e1...<br/>match"]
        X2 --> N2["Delivered"]
    end
```

**The fix (two parts).**

1. This repo: added `userId: String` to `type AlertEvent` in `lib/schema/schema.graphql`. Then deploy.
2. Publisher repo: add `userId` to the mutation's selection set so the result actually carries it:

```graphql
mutation postAlertEvent($input: AlertEventInput!) {
  postAlertEvent(input: $input) {
    deviceId
    timestampAlertId
    alertId
    context
    createdAt
    dataModelVersion
    deviceType
    expiresAt
    isRead
    siteId
    spaceId
    timestamp
    payload
    userId
  }
}
```

**Why it was hard to spot.** Nothing errored. A publish with no matching subscribers is a valid success. The failure is silent by design.

---

## 7. Repository tour

```
platform-nga-appsync-services/
├── bin/
│   └── platform-nga-appsync-services.ts   # CDK app entry. Instantiates the one stack
├── lib/
│   ├── platform-nga-appsync-services-stack.ts   # THE wiring: authorizer -> API -> data source -> resolvers
│   ├── graphqlApi/graphqlApi.ts           # Creates the API, auth modes, custom domain link
│   ├── lambdaFunctions/lambdaAuthorizer.ts# Imports the EXISTING authorizer Lambda by name
│   ├── dataSources/noneDataSource.ts      # Adds the NONE data source
│   ├── schema/schema.graphql              # The GraphQL contract
│   ├── resolvers/
│   │   ├── *Resolver.ts                   # VTL resolvers (inline templates)
│   │   ├── publishEntityEventResolver.ts  # APPSYNC_JS resolver definition
│   │   ├── onEntityEventSubResolver.ts    # APPSYNC_JS subscription filter definition
│   │   ├── publishScheduleEventResolver.ts / onScheduleEventResolver.ts
│   │   ├── alertUpdateSubResolver.ts      # NOT wired into the stack (see gotchas)
│   │   └── js/                            # The actual APPSYNC_JS code files
│   │       ├── publishEntityEvent.js  onEntityEvent.js
│   │       └── publishScheduleEvent.js onScheduleEvent.js
│   └── config/
│       ├── config.ts                      # Loads <NODE_ENV>.json
│       └── dev.json test.json stage.json main.json dev-integration.json
├── test/                                  # Jest unit tests
├── .github/workflows/main.yml             # CI/CD deploy
├── cdk.json  tsconfig.json  jest.config.js  spectaql.yml
└── cdk.out/  coverage/  .history/         # generated or editor artifacts
```

Note: `.js` and `.d.ts` files next to the `.ts` files are `tsc` build output.

---

## 8. How the CDK stack is built

`PlatformNgaAppsyncServicesStack` runs in this order. The order matters because each step needs the previous result.

```mermaid
flowchart TD
    A["bin/*.ts<br/>new PlatformNgaAppsyncServicesStack"] --> B["createLambdaAuthorizer<br/>Function.fromFunctionName(...)<br/>IMPORTS existing Lambda"]
    B --> C["createGraphqlApi<br/>GraphqlApi + schema file + auth modes"]
    C --> D["CfnDomainNameApiAssociation<br/>binds custom domain to API"]
    C --> E["createNoneDataSource<br/>api.addNoneDataSource"]
    E --> F["noneDataSource.createResolver x N<br/>attach each resolver to Type.field"]
    F --> G["Tags.of(this).add(...)<br/>from config.tags"]
```

Things worth knowing:

- The authorizer Lambda is **imported**, not created here. It must already exist in the target account, or deploy fails.
- The schema is loaded from `./lib/schema/schema.graphql` at synth time, relative to the working directory. Run CDK from the repo root.
- `createResolver('MutationPostAlertEvent', {...})` takes a unique construct id plus `typeName` and `fieldName`. The field **must exist** in the schema or CloudFormation fails.

---

## 9. Every API operation in this service

### Mutations (producers call these, mostly via IAM)

| Mutation | Feeds subscription | Resolver type |
|---|---|---|
| `insertDeviceReply` | `cmdRespSub` | VTL |
| `updateDeviceState` | `stateUpdatesSub` | VTL |
| `updateTelemetryData` | `dataUpdatesSub` | VTL |
| `updateEventStatus` | `eventUpdatesSub` | VTL |
| `postErrorNotification` | `errorUpdatesSub` | VTL |
| `postAlertEvent` | `alertUpdatesSub` | VTL |
| `publishEntityEvent` | `onEntityEvent` | APPSYNC_JS |
| `publishScheduleEvent` | `onScheduleEvent` | APPSYNC_JS |

### Subscriptions (apps listen to these)

| Subscription | Arguments (filters) | How filtering happens |
|---|---|---|
| `cmdRespSub` | `deviceId!`, `userId` | VTL response template compares `deviceId` |
| `stateUpdatesSub` | `deviceId!` | Built-in argument matching |
| `dataUpdatesSub` | `deviceId!` | Built-in argument matching |
| `eventUpdatesSub` | `deviceId!` | Built-in argument matching |
| `errorUpdatesSub` | `deviceId!` | Built-in argument matching |
| `alertUpdatesSub` | `deviceId`, `siteId`, `userId` (all optional) | Built-in argument matching |
| `onEntityEvent` | `businessId`, `proUserId`, `poolUserId`, `entityId[]`, `entityType` | Dynamic filter set in JS (`setSubscriptionFilter`) |
| `onScheduleEvent` | `siteUuid!` | Dynamic filter set in JS |

### Query

| Query | Note |
|---|---|
| `getCommand(id, key)` | Declared in the schema. No resolver is attached in the stack |

### Data domain map

```mermaid
flowchart LR
    subgraph Device["Device-centric"]
        DR["DeviceReply / cmdRespSub"]
        DS["DeviceState / stateUpdatesSub"]
        TD["TelemetryData / dataUpdatesSub"]
        ES["EventStatus / eventUpdatesSub"]
        EN["ErrorNotification / errorUpdatesSub"]
    end
    subgraph User["User-centric"]
        AL["AlertEvent / alertUpdatesSub<br/>deviceId, siteId, userId"]
    end
    subgraph Business["Business and site"]
        EE["EntityEvent / onEntityEvent<br/>business, pro, pool, entity"]
        SE["ScheduleEvent / onScheduleEvent<br/>siteUuid"]
    end
```

---

## 10. Two kinds of resolvers: VTL and JS

This repo uses both. Know the difference.

```mermaid
flowchart LR
    subgraph VTL["VTL (MappingTemplate.fromString)"]
        V1["request template<br/>builds payload"] --> V2["NONE data source<br/>echoes it"] --> V3["response template<br/>$util.toJson($ctx.result)"]
    end
    subgraph JS["APPSYNC_JS (Code.fromAsset)"]
        J1["request(ctx)<br/>returns { payload }"] --> J2["NONE data source"] --> J3["response(ctx)<br/>returns result or sets filter"]
    end
```

### VTL mutation example (`postAlertEventResolver.ts`)

```velocity
{
  "version": "2018-05-29",
  "payload": {
    "deviceId": $util.toJson($ctx.args.input.deviceId),
    ...
    "userId":   $util.toJson($ctx.args.input.userId)
  }
}
```

`$util.toJson(...)` turns a value into valid JSON text. If a value is `NaN` or empty, the template becomes invalid JSON. That is why the publisher guards numbers and stringifies the payload.

### JS subscription filter example (`onScheduleEvent.js`)

```javascript
export function response(ctx) {
  extensions.setSubscriptionFilter(
    util.transform.toSubscriptionFilter({ siteUuid: { eq: ctx.args.siteUuid } })
  );
  return null;
}
```

This is an **enhanced subscription filter**. The filter is applied by AppSync itself. It supports operators like `eq` and `in`, which is how `onEntityEvent` filters `entityId` against a list.

### Classic vs enhanced filtering

| | Classic (no resolver / VTL) | Enhanced (`setSubscriptionFilter`) |
|---|---|---|
| Rule | Subscription args must equal same-named result fields | Any filter you define |
| Operators | equality only | `eq`, `in`, `contains`, and more |
| Used by | `alertUpdatesSub`, `stateUpdatesSub`, ... | `onEntityEvent`, `onScheduleEvent` |

---

## 11. Authentication and authorization

```mermaid
flowchart TD
    REQ["Incoming request"] --> WHO{"Which credentials?"}
    WHO -- "Signed with SigV4<br/>(backend Lambda)" --> IAM["IAM auth mode<br/>checks the caller's IAM policy<br/>appsync:GraphQL"]
    WHO -- "Authorization token<br/>(app user)" --> LA["Default mode: Lambda authorizer<br/>nga_custom_lambda_authorizer<br/>decides allow / deny"]
    IAM --> OK["Allowed fields: those marked @aws_iam"]
    LA --> OK2["Allowed fields: those allowed for Lambda auth"]
```

- **Default mode:** `AuthorizationType.LAMBDA` using the imported authorizer.
- **Additional mode:** `AuthorizationType.IAM` for service-to-service calls.
- **Per-field control:** directives such as `@aws_iam`, `@aws_lambda`, `@aws_cognito_user_pools` on types and fields. For example, `publishScheduleEvent` allows IAM, Lambda and Cognito callers, while `postAlertEvent` is IAM only, so only backends can post alerts.

The publisher's signing code uses `service: 'appsync'` and the Lambda's execution role credentials. Its role needs `appsync:GraphQL` on this API.

---

## 12. Configuration and environments

`lib/config/config.ts` loads `lib/config/<NODE_ENV>.json` (defaults to `dev`).

| Key | Meaning |
|---|---|
| `lambdaAuthorizerName` | Name of the existing authorizer Lambda to import |
| `graphqlApiName` | Display name of the API |
| `customDomainName` | Custom domain to associate (for dev: `iot2-appsync.fluidra-io-dev.com`) |
| `tags` | Tags applied to every resource in the stack |

Environments available: `dev`, `dev-integration`, `test`, `stage`, `main` (config files). The CI pipeline deploys to `dev`, `man`, `test`, `prod`, `stage`, `dev-integration`.

---

## 13. Deployment pipeline

```mermaid
flowchart TD
    T1["Push to branch dev"] --> J["GitHub Actions: deploy job"]
    T2["Manual: workflow_dispatch<br/>choose environment + region"] --> J
    J --> S1["checkout"] --> S2["Node 22"] --> S3["npm install"] --> S4["npm i -g aws-cdk"]
    S4 --> D{"Which environment?"}
    D -- "push to dev" --> E1["dev / us-west-2<br/>secrets *_DEV"]
    D -- "man" --> E2["us-east-1<br/>secrets *_MAN"]
    D -- "test" --> E3["us-east-1<br/>secrets *_TEST"]
    D -- "stage" --> E4["us-east-1<br/>secrets *_STAGE"]
    D -- "prod" --> E5["us-east-1<br/>secrets *_PROD"]
    D -- "dev-integration" --> E6["us-east-1<br/>secrets *_DEV_INT"]
    E1 & E2 & E3 & E4 & E5 & E6 --> CMD["cdk deploy --all --require-approval never --context env=..."]
```

- Only a push to `dev` deploys automatically. Every other environment is a **manual** run.
- Each environment has its own AWS credentials stored as GitHub secrets.
- `NODE_ENV` selects which `*.json` config is loaded.
- `--require-approval never` means no human confirmation for IAM or security changes. Treat PR review as the control.

---

## 14. Local development

```bash
npm install                      # dependencies (Node >= 22)
npm run build                    # tsc compile
npm test                         # jest
NODE_ENV=dev npx cdk synth       # generate CloudFormation, check for errors
NODE_ENV=dev npx cdk diff        # see what would change
NODE_ENV=dev npx cdk deploy      # deploy (needs AWS credentials)
```

Test a subscription in the AWS AppSync console (**Queries** page, choose the right auth mode):

```graphql
subscription {
  alertUpdatesSub(userId: "78e1e310-b031-700f-13e2-85ce49b49536") {
    alertId siteId timestampAlertId userId
  }
}
```

Then, in a second tab, run a `postAlertEvent` mutation with the same `userId` in the input and with `userId` in its selection set.

API docs can be generated with `spectaql spectaql.yml -D ./docs`.

---

## 15. Troubleshooting playbook

**Symptom: the publisher logs success, but the subscriber gets nothing.** Walk this tree:

```mermaid
flowchart TD
    S["Subscriber gets nothing"] --> Q1{"Is the subscription connected<br/>and authorized?"}
    Q1 -- "No" --> A1["Check auth mode, token, WebSocket errors,<br/>and @aws_* directives on the field"]
    Q1 -- "Yes" --> Q2{"Is the filter argument a field<br/>on the OUTPUT type?"}
    Q2 -- "No" --> A2["Add the field to the type<br/>(this was our bug). Redeploy"]
    Q2 -- "Yes" --> Q3{"Does the mutation SELECT that field?"}
    Q3 -- "No" --> A3["Add it to the mutation selection set"]
    Q3 -- "Yes" --> Q4{"Do the values match exactly?<br/>case, spaces, null"}
    Q4 -- "No" --> A4["Fix the value sent by publisher or subscriber"]
    Q4 -- "Yes" --> Q5{"Is @aws_subscribe pointing at<br/>the right mutation name?"}
    Q5 -- "No" --> A5["Fix the mutations list"]
    Q5 -- "Yes" --> Q6{"Does the subscription have a resolver<br/>that returns null or compares other args?"}
    Q6 -- "Yes" --> A6["Review the resolver. It may drop the message"]
    Q6 -- "No" --> A7["Enable AppSync logging and field logs"]
```

**Other common errors**

| Error | Likely cause |
|---|---|
| `Unable to parse the JSON document` (MappingTemplate) | A VTL value was empty or `NaN`. Send finite numbers and a JSON **string** for `AWSJSON` |
| Timestamps show 1970 | A value in seconds was treated as milliseconds, or the reverse |
| `Unauthorized` on mutation | Lambda role lacks `appsync:GraphQL`, wrong region or service in SigV4, or the field is not `@aws_iam` |
| Deploy fails on a resolver | The `fieldName` is not in the schema, or the JS file path is wrong |
| Deploy fails on authorizer | The Lambda named in config does not exist in that account or region |

---

## 16. Known gotchas in this repo

These come from reading the code. Verify them before relying on them.

1. **`alertUpdateSubResolver.ts` is not registered in the stack.** That is why `alertUpdatesSub` currently works with plain argument matching. If someone registers it, its template returns the result only when `deviceId == args.deviceId`. A subscriber using only `userId` or `siteId` would then get `null`. Do not wire it up as written.
2. **Compiled `.js` and `.d.ts` files sit beside the `.ts` sources.** They are `tsc` output and can drift. Prefer building from `.ts`.
3. **The previous README was out of date.** It described DynamoDB and `sendCommand` / `updateCommand` resolvers that are not in the current stack. This file replaces it.
4. **`getCommand` has no resolver** in the stack, so calling it will not return data.
5. **Schema directives are inconsistent.** Some subscriptions carry `@aws_iam @aws_lambda @aws_cognito_user_pools`, others have none, and `AlertEvent` is `@aws_iam` only. Which auth mode the app uses for `alertUpdatesSub` should be confirmed in the target environment.
6. **Silent success.** A publish with zero matching subscribers still returns success. Add field-level logging when debugging.
7. **Config file names do not match the pipeline's environment names.** The workflow sets `NODE_ENV` to `man` and `prod`, but `lib/config/` only has `dev`, `dev-integration`, `main`, `stage` and `test` JSON files. `config.ts` throws if `<NODE_ENV>.json` is missing, so the `man` and `prod` runs would fail unless those files exist elsewhere. Confirm before a manual deploy.
8. **Changing the schema is a contract change.** Adding a field is safe. Removing or renaming one breaks existing clients.

---

## 17. Interview Q&A

### Fundamentals

**Q1. What does this service do?**
It is the real-time notification backbone. Backend services publish events through GraphQL mutations. AppSync pushes them over WebSockets to apps that subscribed with matching arguments. There is no database. The `NONE` data source relays data.

**Q2. Why GraphQL subscriptions and not polling?**
Polling wastes requests and adds latency. Subscriptions hold a WebSocket, so the server pushes the moment an event happens. AppSync manages the connections, scaling and fan-out.

**Q3. How does a mutation trigger a subscription?**
Through `@aws_subscribe(mutations: [...])` on the subscription field. When the named mutation completes, AppSync evaluates all open subscriptions linked to it and delivers to those that match.

**Q4. What is a NONE data source and why use it here?**
A data source that performs no I/O. The resolver only transforms input into output. It fits "relay" use cases where the mutation exists purely to trigger a subscription. It is cheap, fast and needs no IAM role for storage.

**Q5. VTL vs APPSYNC_JS?**
VTL is the older template language. APPSYNC_JS is a JavaScript runtime that is easier to read and test, and it supports `extensions.setSubscriptionFilter`. This repo uses VTL for the older resolvers and JS for entity and schedule events.

### Subscription filtering (the favorite topic)

**Q6. How does AppSync decide who receives a message?**
It matches the subscriber's arguments against same-named fields in the mutation result. Equal values deliver. A missing field means no match. Arguments not supplied are ignored.

**Q7. Describe the bug you fixed.**
Subscribers filtering by `userId` got nothing even though publishes succeeded. `userId` was on `AlertEventInput` but not on the `AlertEvent` output type, so the result had no `userId` to compare. I added the field to the output type and to the mutation's selection set. The key lesson: *input in, output out*.

**Q8. Why did it fail silently?**
A mutation with no matching subscribers is a valid success. No error is raised anywhere.

**Q9. What are enhanced subscription filters?**
Filters defined in the subscription resolver with `extensions.setSubscriptionFilter`, supporting operators such as `eq`, `in` and `contains`. `onEntityEvent` uses `in` to match a list of entity IDs, which classic equality filtering cannot do.

**Q10. Can a subscriber receive fields it did not ask for?**
No. It receives only the fields in its own selection set. And a field must be in the mutation's selection set to be available at all. The usable set is the intersection.

**Q11. If a subscriber omits an optional argument, what happens?**
That argument is not used as a filter. Passing only `userId` on `alertUpdatesSub` filters on `userId` alone.

### Security

**Q12. How is the API secured?**
Default mode is a Lambda authorizer for end users. IAM is the additional mode for backends. Per-field directives like `@aws_iam` restrict which mode may call which operation. `postAlertEvent` is IAM only.

**Q13. How does the publisher authenticate?**
It signs the HTTP request with SigV4 (`service: appsync`, region of the API) using its Lambda role credentials from the default credential provider chain. The role needs `appsync:GraphQL` permission.

**Q14. Why not give end users the right to call mutations?**
Mutations here create broadcasts. If any user could call `postAlertEvent`, they could spoof alerts to other users. Restricting to IAM keeps publishing trusted.

**Q15. How do you prevent one user from subscribing to another user's alerts?**
The authorizer must validate that the requested `userId` matches the caller's identity. The schema alone does not enforce this. That check belongs in the authorizer or in a resolver.

### Infrastructure and operations

**Q16. Why CDK?**
Infrastructure is versioned, reviewed and reproducible. TypeScript gives type safety, and one codebase deploys every environment with a different config file.

**Q17. How are environments separated?**
`NODE_ENV` picks a config JSON. The pipeline uses separate AWS credentials per environment, so each deploy targets its own account.

**Q18. What happens if the authorizer Lambda does not exist?**
The stack imports it by name (`fromFunctionName`). Deployment fails because the name cannot be resolved or permissions cannot be attached.

**Q19. Why a custom domain?**
Stable, branded URL that does not change when the API is recreated. Clients use `iot2-appsync.fluidra-io-dev.com`, and `CfnDomainNameApiAssociation` binds it to the API.

**Q20. Why is the Lambda publisher "non-fatal"?**
The alert is already processed. If AppSync is down and the Lambda threw, SQS would retry the whole message, causing duplicates and blocking the queue. Logging and moving on is the safer trade-off. The cost is that a real-time push can be lost, which is acceptable because the alert is stored elsewhere.

### Design and trade-offs

**Q21. What are the downsides of NONE-datasource pub/sub?**
No persistence or replay. A client that is offline misses events. The fix is a separate store (such as DynamoDB) that the app queries on reconnect.

**Q22. How would you scale this?**
AppSync scales connections and fan-out automatically. The main levers are narrower filters (so fewer messages are evaluated and sent), small payloads, and avoiding per-subscription resolvers that add work.

**Q23. How would you add a new real-time event type?**
1. Add `type`, `input`, a `Mutation` field, and a `Subscription` field with `@aws_subscribe` to the schema.
2. Make sure every filter argument is a field on the **output** type.
3. Write a resolver file (VTL or JS) and attach it in the stack with `createResolver`.
4. Deploy, then publish and subscribe to test.

**Q24. How would you test this?**
Unit tests with Jest on CDK assertions (resources and resolvers exist). Integration tests in the AppSync console or with a WebSocket client: subscribe, publish, confirm delivery, and also confirm a non-matching subscriber receives nothing.

**Q25. Why is `payload` an `AWSJSON` and what does it require?**
`AWSJSON` is a scalar that holds JSON. As a GraphQL **variable** it must be a JSON string, so the publisher uses `JSON.stringify`. An object or an empty value breaks the mapping template.

### Scenario questions

**Q26. "Subscribers get nothing, but publishes succeed. What do you check?"**
Use the troubleshooting tree: connected and authorized, filter arg is on the output type, mutation selects it, values match exactly, `@aws_subscribe` mutation name correct, no resolver dropping the message.

**Q27. "Subscribers get `null` data."**
A subscription resolver is returning `null`, or the message arrives with a field marked non-null that is missing. In this repo, the unused `alertUpdateSubResolver` would do that for `userId`-only subscribers.

**Q28. "You added a field to the schema and the old mobile app broke."**
Adding optional fields should not break clients. Breakage usually comes from adding a non-null (`!`) field, renaming, or removing. Make new fields nullable and deprecate before removing.

---

## 18. Memory cheat sheet

```
PUBLISH   mutation  ->  resolver (NONE)  ->  result object
FILTER    subscription args  ==  result fields
DELIVER   WebSocket push to matches only

INPUT IN, OUTPUT OUT
  filter field must be on the OUTPUT type
  and in the mutation's SELECTION set

AUTH      backend = IAM (SigV4)      app = Lambda authorizer
DATA      none stored. Offline = missed
DEPLOY    push to dev = auto.  Others = manual workflow
```

**Five questions to ask yourself before any new subscription:**

1. Is the filter field on the **output** type?
2. Does the mutation **select** it?
3. Does `@aws_subscribe` name the **right mutation**?
4. Is the **auth mode** allowed on this field?
5. Did I **deploy** the schema?

---

*Content in sections 3 to 16 was derived from the code in this repository. Items marked as "verify" depend on the deployed AWS environment, which was not inspected.*
