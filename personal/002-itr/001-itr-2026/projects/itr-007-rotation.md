# Certificate Rotation: End-to-End (NGA Core and Gen2)

This document matches the current code:

| Stage | File |
| --- | --- |
| Device Defender trigger | `backend/lambda/rotation_trigger/rotation_trigger.py` |
| CreateCertificate | `backend/lambda/create_certificate/create_certificate.py` |
| CommitCertificate | `backend/lambda/commit_certificate/commit_certificate.py` |
| JobExecutionTerminal | `backend/lambda/job_execution_terminal/job_execution_terminal.py` |
| Shared contract | `backend/lambda/lib/rotation_contract.py` |
| DynamoDB and PCA helpers | `backend/lambda/lib/manufacture_utils.py` |
| Infrastructure | `backend/lib/certificate-rotator-stack.ts`, `backend/lib/config/<env>.json` |

---

## 1. Purpose

Rotate device certificates automatically, before they expire, for two device types:

- **NGA Core**: a Greengrass device that connects to AWS IoT directly.
- **Gen2 client**: a device (Speedset+, DCT, IHD, SWCG2) behind a Core. It never connects to AWS IoT itself.

| | Detail |
| --- | --- |
| Core flow | Rotates through `ROTATE_CERTIFICATE` jobs. |
| Gen2 flow | Used when the parent IoT Job and the request carry `equipmentIdentificationData`. |
| Security guarantee | A private key never leaves the device that owns it. The cloud only sees the CSR (public key). |

## 2. Context

The Core is an authenticated bridge for Gen2:

- The cloud Job targets the parent Core Thing.
- The Job document names the Gen2 client.
- Core translates the Job for the client and tunnels Job messages.
- Core forwards create and commit messages between the client and the cloud MQTT topics.
- The client owns key generation, CSR, certificate install, backup, restart, rollback and final Job completion.

### Core vs Gen2 at a glance

| | NGA Core | Gen2 client |
| --- | --- | --- |
| Registry `device_type` | `nga` | `ssp`, `dct`, `ihd`, `swcg2` |
| Connects to AWS IoT | Directly | Through Core |
| Job target | The Core Thing | The parent Core Thing |
| Job operation | `ROTATE_CERTIFICATE` | `ROTATE_EQUIPMENT_CERTIFICATE` |
| Job document | From the Job Template | Built inline by the trigger |
| Target identity | Core Thing name | Serial number in `equipmentIdentificationData` |
| Issuer | PCA, or AWS IoT if no PCA is configured | PCA only (required) |
| Cert registered in AWS IoT | Yes | Yes |
| Cert attached to | Core Thing | Gen2 Thing (named by the serial number), so Device Defender can audit it |
| Rotation registry `id` | Core Thing name | Equipment UUID, else serial number |
| Thing holding the certs during rotation | Core Thing (old + new) | Gen2 Thing (old + new). Core keeps its own single cert. |

---

## 3. End-to-end sequence

Four Lambdas drive the cloud side. The device and Core handle everything local (key generation, install, backup, restart, reconnect).

| Lambda | Role |
| --- | --- |
| RotationTrigger | Reacts to the Device Defender audit and creates the rotation Job. |
| CreateCertificate | Validates the CSR request, issues the new certificate, sends it back. |
| CommitCertificate | Validates that the device installed the certificate, marks the Job committed. |
| JobExecutionTerminal | On a final Job state, cleans up certificates and updates the manufacturing database. |

```mermaid
sequenceDiagram
    autonumber
    participant DD as Device Defender
    participant SNS as SNS audit topic
    participant RT as RotationTrigger
    participant JOB as AWS IoT Jobs
    participant CORE as NGA Core
    participant GEN as Gen2 client
    participant CC as CreateCertificate
    participant CM as CommitCertificate
    participant JET as JobExecutionTerminal
    participant DB as Manufacturing DynamoDB

    DD->>SNS: Audit complete (one message)
    SNS->>RT: Invoke
    RT->>RT: Findings, cert to Thing, device_type, template
    RT->>JOB: CreateJob (target = Core Thing)
    JOB-->>CORE: jobs/notify-next
    CORE-->>GEN: Translated job (Gen2 only)
    GEN->>JOB: IN_PROGRESS (started), via Core
    GEN->>CC: certificate/create (jobId, CSR)
    CC->>CC: 3 checks, issue cert, attach to Thing
    CC->>JOB: statusDetails = created
    CC->>DB: stage created
    CC-->>GEN: create/accepted
    GEN->>GEN: Backup, install, restart
    GEN->>CM: certificate/commit
    CM->>CM: 3 checks
    CM->>JOB: statusDetails = committed
    CM->>DB: stage committed
    CM-->>GEN: commit/accepted
    GEN->>JOB: SUCCEEDED
    JOB->>JET: Terminal event
    JET->>JET: Delete old cert
    JET->>DB: success + update device registry
```

Rotation checkpoint carried in the Job `statusDetails`:

| Stage | Written by | Job status | `certificateRotationProgress` |
| --- | --- | --- | --- |
| Start | Device | IN_PROGRESS | `started` (Core), or `progress: "0"` (Gen2 native) |
| Created | CreateCertificate | IN_PROGRESS | `created` |
| Committed | CommitCertificate | IN_PROGRESS | `committed` |
| End | Device, or IoT on timeout | SUCCEEDED / FAILED / TIMED_OUT | last checkpoint |

---

## 4. Device Defender check (how a rotation starts)

Lambda: `RotationTrigger` (Python 3.12, 60 s, runs in the VPC so it can reach Aurora/RDS).

### 4.1 Why SNS

Device Defender audits can only notify through Amazon SNS. There is no EventBridge audit event and no direct Lambda target. The path is:

audit → SNS topic `AWSLabsCertificateRotator-<env>AuditNotification` → RotationTrigger.

One audit run sends one SNS message for the whole account. It does not list devices, so the Lambda reads the findings itself.

### 4.2 Step by step

1. SNS invokes the Lambda. The audit task id is read from `Records[].Sns.Message` (`taskId`, `auditTaskId` or `taskID`).
   If there is no task id, the Lambda returns `jobsCreated: 0`. A fallback to the latest completed audit exists in the file but is currently commented out.
2. `ListAuditFindings` for the task, check `DEVICE_CERTIFICATE_EXPIRING_CHECK`, 100 per page.
3. Each finding gives a `deviceCertificateId`.
4. `DescribeCertificate` gives the ARN. `ListPrincipalThings` gives the Thing. One cert should map to one Thing. If more than one is returned, a warning is logged and the first is used. Things are de-duplicated.
   Gen2 certs are attached to the Gen2 Thing at create time, so an expiring Gen2 cert resolves to the Gen2 serial number.
5. Optional cap `MAX_THINGS_PER_RUN` (config `maxThingsPerRun`, default `0` = no limit). Things are sorted, the first N are kept.
6. For each Thing, the following checks run in order:

| Step | Core (`nga`) | Gen2 (`ssp`, `dct`, `ihd`, `swcg2`) |
| --- | --- | --- |
| a. Device type | Query `iot2_global_device_registry` by `id`. In `dev` it uses the Lambda's own credentials, otherwise it assumes the manufacturing role. No type or unknown type: skip. | Same |
| b. Template | Core Job Template `AWSLabsCertificateRotator-<env>` | Gen2 flow (inline document) |
| c. Validate equipment | Not needed | RDS: `site_equipment` joined to `site_controller` on the serial. Needs a row, a parent `core_serial` and an `equipment_uuid`, or the Thing is skipped. Then a best-effort `get_item` on `iot2_device_current_state`. A missing live record is not a failure. |
| d. Job target | The Thing itself | The parent Core serial. There is no fallback to the Gen2 Thing. |

### 4.3 Creating the job

Job ID: `cert-rotation-<core|gen2>-<thing>-<first 12 chars of cert id>`, cut to 64 chars. The cert id suffix makes it unique per rotation cycle, so a later cycle never collides with an old completed job.

| | Core | Gen2 |
| --- | --- | --- |
| Source | `jobTemplateArn` | Inline `document` (a custom template cannot take document parameters) |
| Document | `{"operation":"ROTATE_CERTIFICATE"}` | See below |
| Rollout / timeout | 100 per minute, 5 minute in-progress timeout (from the Core template) | Not set |

Gen2 document:

```json
{
  "operation": "ROTATE_EQUIPMENT_CERTIFICATE",
  "equipmentIdentificationData": {
    "serialNumber": "000002",
    "equipmentId": "6a7a8444-79ec-4a64-a8eb-d01f9d846d72"
  }
}
```

`serialNumber` is always set. `equipmentId` (the RDS `equipment_uuid`) is optional.

Existing job handling (`_existing_job_disposition`, checked on the target Thing):

| Situation | Decision |
| --- | --- |
| No job with that ID | Create |
| Job exists, no execution yet | Skip |
| Execution QUEUED, IN_PROGRESS or SUCCEEDED | Skip |
| Execution FAILED, TIMED_OUT, REJECTED or CANCELED | Retry: force-delete the old job, create the new one on the next audit run |
| Unknown status or describe error | Skip, to avoid duplicates |

`ResourceAlreadyExistsException` on create also deletes the job (force) and skips until the next run.

### 4.4 Decision flow

```mermaid
flowchart TD
    A[SNS audit message] --> B{task id present?}
    B -- no --> Z[Return jobsCreated 0]
    B -- yes --> C[ListAuditFindings]
    C --> D[cert id to ARN to Thing]
    D --> E[Dedupe, apply MAX_THINGS_PER_RUN]
    E --> F[Registry device_type]
    F --> G{device_type}
    G -- unknown --> S[Skip]
    G -- nga --> H[Target = Thing, Core template]
    G -- ssp/dct/ihd/swcg2 --> I[RDS validate, get parent core serial]
    I -- invalid --> S
    I -- ok --> J[Target = parent Core, inline Gen2 document]
    H --> K{Existing job?}
    J --> K
    K -- active or succeeded --> S
    K -- failed or timed out --> R[Delete old job, retry next run]
    K -- none --> L[CreateJob]
```

### 4.5 One-time enablement (per account and region)

The audit settings are account-level and not in CDK. The stack creates the SNS topic, the publish permission for Device Defender and the Lambda subscription. The topic ARN is a stack output (`...AuditNotificationTopicArn`).

```bash
# 1. Enable the check and set the window (example 45 days)
aws iot update-account-audit-configuration --region us-west-2 \
  --role-arn arn:aws:iam::<ACCOUNT>:role/AWSIoTDeviceDefenderAudit \
  --audit-check-configurations \
  '{"DEVICE_CERTIFICATE_EXPIRING_CHECK":{"enabled":true,"configuration":{"CERT_EXPIRATION_THRESHOLD_IN_DAYS":"45"}}}'

# 2. Send audit notifications to the stack topic
aws iot update-account-audit-configuration --region us-west-2 \
  --audit-notification-target-configurations \
  '{"SNS":{"enabled":true,"targetArn":"<AuditNotificationTopicArn>","roleArn":"arn:aws:iam::<ACCOUNT>:role/<DeviceDefenderAuditNotificationRole>"}}'

# 3. Schedule it
aws iot create-scheduled-audit --region us-west-2 \
  --scheduled-audit-name nga-cert-expiry-daily \
  --frequency DAILY --target-check-names DEVICE_CERTIFICATE_EXPIRING_CHECK

# 4. Test now
aws iot start-on-demand-audit-task --region us-west-2 \
  --target-check-names DEVICE_CERTIFICATE_EXPIRING_CHECK
```

A device with an expiring cert shows up in every audit until it is rotated. The job-ID and existing-job rules above keep repeated audits safe. The audit can produce a large batch at once, so use `maxThingsPerRun` for canary rollouts.

---

## 5. Certificate rotation message flows

### 5.1 Cloud Job document

Direction: cloud to Core, topic `$aws/things/<coreThing>/jobs/notify-next`.

Core job:

```json
{ "operation": "ROTATE_CERTIFICATE" }
```

Gen2 job:

```json
{
  "operation": "ROTATE_EQUIPMENT_CERTIFICATE",
  "equipmentIdentificationData": {
    "serialNumber": "000002",
    "equipmentId": "6a7a8444-79ec-4a64-a8eb-d01f9d846d72"
  }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `operation` | Yes | `ROTATE_EQUIPMENT_CERTIFICATE` for Gen2, `ROTATE_CERTIFICATE` for Core. |
| `equipmentIdentificationData.serialNumber` | Gen2 | Serial of the client. Core uses it to forward the Job to the right client. |
| `equipmentIdentificationData.equipmentId` | No | Device UUID. When present it is the registry key. Otherwise the serial is used. |

Job translation: Core changes the operation to `ROTATE_CERTIFICATE` and removes `equipmentIdentificationData` before forwarding. The Gen2 client sees a job it already understands.

### 5.2 Create request

Direction: client (via Core) to cloud, topic `awslabs/things/<coreThing>/certificate/create`.

```json
{
  "jobId": "cert-rotation-gen2-000002-1a2b3c4d5e6f",
  "csr": "-----BEGIN CERTIFICATE REQUEST-----\n...\n-----END CERTIFICATE REQUEST-----",
  "equipmentIdentificationData": { "serialNumber": "000002" }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `jobId` | Yes | Job to look up and validate. |
| `csr` | Yes | PEM CSR. Public key only. |
| `equipmentIdentificationData.serialNumber` | Gen2 only | Stamped by Core. A Core request must not include `equipmentIdentificationData`. |

### 5.3 Create accepted

Topic: `awslabs/things/<coreThing>/certificate/create/accepted`. Core routes it to the client.

Gen2:

```json
{
  "equipmentIdentificationData": { "serialNumber": "000002" },
  "certificatePem": "-----BEGIN CERTIFICATE-----...",
  "CAChain": "-----BEGIN CERTIFICATE-----..."
}
```

Core:

```json
{
  "certificatePem": "-----BEGIN CERTIFICATE-----...",
  "caChainPem": "-----BEGIN CERTIFICATE-----...",
  "AWSRootCA": "-----BEGIN CERTIFICATE-----..."
}
```

| Field | Applies to | Description |
| --- | --- | --- |
| `certificatePem` | Both | New certificate. |
| `CAChain` | Gen2 | Issuing CA chain from PCA. |
| `caChainPem` | Core | Issuing CA chain (PCA path), or `null` on the AWS IoT path. |
| `AWSRootCA` | Core | `AmazonRootCA1.pem` from S3 (`AWS_ROOT_CA_S3_BUCKET` / `AWS_ROOT_CA_S3_KEY`, Lambda's own role, cached while warm). `null` if the fetch fails. |
| `equipmentIdentificationData.serialNumber` | Gen2 | Echoed so Core can route the reply. |

The old certificate chain is not returned any more. The new cert is signed by the same PCA, so the chain the device already trusts validates it. The `SSM_OLD_CERTIFICATE_CHAIN_PARAM` env var and its IAM grant are still deployed but unused by the code.

Create rejected:

```json
{ "errorMsg": "Pre-conditions not met", "equipmentIdentificationData": { "serialNumber": "000002" } }
```

Gen2 includes the serial. Core does not. Issuance errors use a more specific `errorMsg` (for example "Private CA is required for equipment certificate rotation").

### 5.4 Commit request

Topic: `awslabs/things/<coreThing>/certificate/commit`.

```json
{ "equipmentIdentificationData": { "serialNumber": "000002" } }
```

| Field | Required | Description |
| --- | --- | --- |
| `jobId` | No | If missing, the backend uses `$next` (see 7.4). |
| `equipmentIdentificationData.serialNumber` | Gen2 only | Must match the serial in the Job. |

Warning: with `$next`, keep one rotation Job IN_PROGRESS per Core until firmware sends `jobId`.

### 5.5 Commit accepted and rejected

Topics: `.../certificate/commit/accepted` and `.../certificate/commit/rejected`. Core forwards to `awslabs/things/<clientSerial>/certificate/commit/accepted`.

| Result | Gen2 payload | Core payload |
| --- | --- | --- |
| Accepted | `{"equipmentIdentificationData":{"serialNumber":"000002"}}` | `{}` |
| Rejected | `{"errorMsg":"Pre-conditions not met","equipmentIdentificationData":{"serialNumber":"000002"}}` | `{"errorMsg":"Pre-conditions not met"}` |

After accepted, the client erases its backup and publishes SUCCEEDED, which Core tunnels to the cloud.

---

## 6. CreateCertificate Lambda

### 6.1 Responsibility

Validate the request, issue a new certificate, attach it, move the Job to `created`, record it, and reply. Timeout 60 s.

### 6.2 Trigger

IoT Topic Rule on `awslabs/things/+/certificate/create`:

```sql
SELECT *, topic(3) AS thingName, topic() as topic, clientid() AS clientId, principal() AS principal
FROM 'awslabs/things/+/certificate/create'
```

`thingName`, `topic`, `clientId` and `principal` come from the MQTT connection, not the JSON payload, so a device cannot forge them.

### 6.3 Full flow

```mermaid
flowchart TD
    A[IoT Rule invokes Lambda] --> B[List principals on Core Thing]
    B --> C[Assume manufacturing role]
    C --> D{valid_job_execution?}
    D -- no --> X[Pre-conditions not met]
    D -- yes --> E{Core Thing has exactly 1 cert?}
    E -- no --> X
    E -- yes --> F{clientId = thingName and principal matches the cert?}
    F -- no --> X
    F -- yes --> G{Gen2 and no PCA?}
    G -- yes --> Y[Error: PCA required]
    G -- no --> H{PCA configured?}
    H -- no --> I[AWS IoT CreateCertificateFromCsr]
    H -- yes --> J[PCA issue, wait, get, RegisterCertificateWithoutCA]
    I --> K{Gen2?}
    J --> K
    K -- yes --> L[Attach to Gen2 Thing, delete cert if attach fails]
    K -- no --> M[Copy old cert policies, attach to Core Thing]
    L --> N[Job: IN_PROGRESS, created]
    M --> N
    N --> O[DynamoDB: created]
    O --> P[Publish create/accepted]
    X --> R[DynamoDB: creation_failed, publish rejected]
    Y --> R
```

**Step 1: Device sends a request.** `jobId` and `csr`, plus the serial for Gen2. The IoT Rule adds `thingName`, `topic`, `clientId`, `principal`.

**Step 2: Three security checks (all must pass).**

1. Valid Job: an IN_PROGRESS execution exists for the Core Thing at a valid start stage (details in 6.4).
2. Valid certificate count: the Core Thing has exactly one principal and it is a certificate. Two would mean a rotation is already part-way. This applies to Core and Gen2, because Gen2 traffic uses the Core connection.
3. Valid identity: `clientId == thingName` and the Core Thing's attached cert ends with the trusted `principal`. This prevents impersonation.

Any failure gives `Pre-conditions not met`, a `creation_failed` record and a `/rejected` reply.

**Step 3: Issue the new certificate.**

| | AWS IoT path | PCA path |
| --- | --- | --- |
| Used when | Core and no `PCA_CA_ARN` | `PCA_CA_ARN` set (required for Gen2) |
| Calls | `CreateCertificateFromCsr(setAsActive=True)` | `IssueCertificate`, waiter (1 s delay, 30 attempts), `GetCertificate`, then `RegisterCertificateWithoutCA(status=ACTIVE)` |
| Credentials | Lambda role | Assumed manufacturing role (PCA is in the manufacturing account) |
| Settings | n/a | `PCA_SIGNING_ALGORITHM` (dev: `SHA256WITHRSA`), `PCA_VALIDITY_IN_DAYS` (dev: `1826`), UUID idempotency token |

Missing PCA settings give "Missing Private CA certificate generation configuration".

**Step 4: Attach the new cert.**

| | Core | Gen2 |
| --- | --- | --- |
| Thing | Core Thing | Gen2 Thing (serial). The parent Core is never touched. |
| Policies | Copy every policy from the old cert to the new cert | None |
| Result | Core Thing temporarily holds old + new | Gen2 Thing holds old + new (if it had one) |
| On attach failure | n/a | New cert is deactivated and deleted, request fails |

**Step 5: Advance the Job.** Status stays IN_PROGRESS, `statusDetails` becomes:

Core (2 entries):

```json
{ "certificateRotationProgress": "created", "newCertificateId": "new-iot-cert-id" }
```

Gen2 (3 entries):

```json
{
  "certificateRotationProgress": "created",
  "equipmentSerialNumber": "000002",
  "newCertificateId": "new-iot-cert-id"
}
```

`oldCertificateId` is no longer stored. The terminal Lambda works it out later (section 8.4).

**Step 6: Save the rotation record** (`iot2_rotation_registry`, key `id` + `rotationJobId`, manufacturing account):

| Field | Value |
| --- | --- |
| `id` | Core Thing name (Core), equipment UUID or serial (Gen2). Never the Core Thing for Gen2. |
| `rotationJobId` | IoT Job ID |
| `certificateRotationProgress` | `created` |
| `newCertificateId` | IoT certificate id |
| `newCsr`, `newCertificatePem`, `newCaChainPem` | CSR, issued cert, CA chain |
| `createdAt`, `updatedAt` | Epoch seconds |

On failure `creation_failed` is written with the error text.

**Step 7: Reply over MQTT** to `.../create/accepted` or `.../create/rejected`. Order on success is: Job update, DynamoDB write, publish.

### 6.4 Validation checks (`valid_job_execution`)

| Check | What it verifies | Why |
| --- | --- | --- |
| Job exists | An execution exists for `jobId` + `thingName` | Blocks phantom requests |
| IN_PROGRESS | The Job is running | Blocks finished or cancelled Jobs |
| Type recognized | Core: document equals `{"operation":"ROTATE_CERTIFICATE"}` exactly. Gen2: `operation` is `ROTATE_EQUIPMENT_CERTIFICATE` with a non-empty `serialNumber`. | Known rotation type only |
| Request matches Job | Core: request has no `equipmentIdentificationData`. Gen2: request serial equals Job serial. | One device cannot hijack another's Job |
| Start stage, Core | `statusDetails` is exactly `{certificateRotationProgress: started}` | Fresh start, blocks replays |
| Start stage, Gen2 | `statusDetails` is exactly `{progress: "0"}` (native) or exactly `{certificateRotationProgress: started}` (legacy/simulator) | Accepts native Gen2 reporting |

### 6.5 Issuance: Core vs Gen2

| | Core | Gen2 |
| --- | --- | --- |
| Issuer | PCA or AWS IoT | PCA only |
| Registered in AWS IoT | Yes | Yes |
| Attached to | Core Thing | Gen2 Thing |
| IoT policies | Copied from old cert | None |
| Cert ID recorded | AWS IoT certificate ID | AWS IoT certificate ID |
| `statusDetails` entries | 2 | 3 |

### 6.6 MQTT responses

Success and failure payloads are in 5.3. The error text is generic for precondition failures. Details go to the Lambda logs only.

---

## 7. CommitCertificate Lambda

### 7.1 Responsibility

Confirm the new certificate is in place, move the Job to `committed`, record it, and reply. Timeout 10 s.

### 7.2 Trigger

IoT Topic Rule on `awslabs/things/+/certificate/commit`, with the same SQL shape as Create (adds `thingName`, `topic`, `clientId`, `principal`).

### 7.3 Full flow

```mermaid
flowchart TD
    A[IoT Rule invokes Lambda] --> B{jobId in event?}
    B -- yes --> C[DescribeJobExecution with jobId]
    B -- no --> D[DescribeJobExecution with $next]
    C --> E[Read real jobId from execution]
    D --> E
    E --> F[List principals on Core Thing]
    F --> G{valid_job_execution?}
    G -- no --> X[Pre-conditions not met]
    G -- yes --> H{valid_thing_principals?}
    H -- no --> X
    H -- yes --> I{valid_client?}
    I -- no --> X
    I -- yes --> J[Job: IN_PROGRESS, committed]
    J --> K[DynamoDB: committed]
    K --> L[Publish commit/accepted]
    X --> M[DynamoDB: commit_failed, publish rejected]
```

**Step 1: Device sends a commit.** `jobId` is optional. Gen2 includes the serial. The Rule adds the trusted fields.

**Step 2: Fetch state.** The Job execution (with the document), the real Job ID, the Core Thing's certificates, and a `RotationService` with the manufacturing role.

**Step 3: Three security checks (all must pass).**

1. Valid Job (`valid_job_execution`):

| Check | Core | Gen2 |
| --- | --- | --- |
| Status | IN_PROGRESS | IN_PROGRESS |
| Document recognized and request matches Job | Yes | Yes (serial must match) |
| `certificateRotationProgress` | `created` | `created` |
| `newCertificateId` present | Yes | Yes |
| `equipmentSerialNumber` present and equal to Job serial | n/a | Yes |
| `statusDetails` entries | exactly 2 | exactly 3 |

2. Valid Thing principals (`valid_thing_principals`):

| | Core | Gen2 |
| --- | --- | --- |
| Certs on Core Thing | Exactly 2, all certificates (old + new) | Exactly 1, a certificate (Core's own) |
| Extra check | None | Gen2 Thing (serial) must have `newCertificateId` attached |

3. Valid client (`valid_client`):

| | Core | Gen2 |
| --- | --- | --- |
| `clientId == thingName` | Required | Required |
| Connecting `principal` attached to the Core Thing | Required | Required |
| `principal == newCertificateId` | Required. Proves the device now connects with the new cert. | Not applicable. The cloud cannot see the client's cert. This is trust in the authenticated parent Core. |

**Step 4: Advance the Job.** `certificateRotationProgress` becomes `committed`, the other keys are kept, status stays IN_PROGRESS.

Core:

```json
{ "certificateRotationProgress": "committed", "newCertificateId": "xyz..." }
```

Gen2:

```json
{
  "certificateRotationProgress": "committed",
  "equipmentSerialNumber": "000002",
  "newCertificateId": "xyz..."
}
```

**Step 5: Save to DynamoDB.** Stage `committed` plus timestamp. On failure, `commit_failed` with the error text.

**Step 6: Reply.** `/accepted` with the serial (Gen2) or `{}` (Core). On failure, `/rejected` with `errorMsg`.

### 7.4 The `$next` fallback

```python
requested_job_id = event.get('jobId', '$next')
```

`$next` returns the Core Thing's current IN_PROGRESS execution. The Lambda then takes the real Job ID from that execution for all updates and DB writes. This only works safely with one active rotation Job per Core.

### 7.5 Certificate count and client proof

| Rotation | Core Thing certs expected | Proof of new cert in use |
| --- | --- | --- |
| Core | Exactly 2 | Yes, `principal == newCertificateId` |
| Gen2 | Exactly 1 (and new cert on the Gen2 Thing) | No, delegated to Core and the client |

---

## 8. JobExecutionTerminal Lambda

### 8.1 Responsibility

When a Job ends, clean up certificates, record the outcome in the manufacturing database, and send SNS alerts on problems. Timeout 30 s.

### 8.2 Trigger

IoT Rule on job execution events:

```sql
SELECT * FROM '$aws/events/jobExecution/#'
WHERE (isUndefined(statusDetails.certificateRotationProgress) = false
       OR isUndefined(statusDetails.progress) = false)
AND (status = 'SUCCEEDED' OR status = 'FAILED' OR status = 'TIMED_OUT' OR status = 'REJECTED')
```

The `progress` branch catches a Gen2 client that ends the Job with its own status (for example `{"progress":"100"}`).

### 8.3 Full flow

**Step 1: Validate the Job and rebuild state.**

1. Fetch the Job document (`GetJobDocument`) and classify it. Unrelated Jobs are ignored.
2. Pick identities:

| | Core | Gen2 |
| --- | --- | --- |
| Registry id | Core Thing (from `thingArn`) | Equipment UUID, else serial |
| Thing whose certs are cleaned | Core Thing | Gen2 Thing (serial). Never the parent Core. |

3. Gen2 state recovery (`recover_equipment_state`). IoT Jobs replaces `statusDetails` on each update, so when the client finishes with its own details the `created`/`committed` checkpoint is lost. The Lambda reads the rotation record for this id and Job and restores `certificateRotationProgress` and `newCertificateId` when the record says `created` or `committed`.
4. Progress detection: `certificateRotationProgress` if present. If only `progress == 0`, it is mapped to `equipment_started`.
5. If progress is `created` or `committed`, the Gen2 serial in `statusDetails` must match the Job (`status_matches_job`). Otherwise the event is ignored.

**Step 2: Branch by outcome.**

| Status | Progress | Certificate action | SNS | Rotation record |
| --- | --- | --- | --- | --- |
| SUCCEEDED | `committed` | Delete the old cert | No | `success` |
| SUCCEEDED | other | None | Yes, contradicting progress | `partial_success` |
| FAILED | `created` | Delete the new cert | Yes | `failed` |
| FAILED | other | None | Yes | `failed` |
| TIMED_OUT | `committed` | None, keep both. Manual action. | Yes, indeterminate state | `failed` |
| TIMED_OUT | `created` | Delete the new cert | Yes, rotation cancelled | `failed` |
| TIMED_OUT | before `created` | None | Yes, rotation cancelled | `failed` |
| REJECTED | any | None | No | No change (see section 10) |

The rules are the same for Core and Gen2. The only difference is which Thing is cleaned. After a Gen2 timeout past commit, the message says the parent Core cert was not changed.

**Step 3: DynamoDB updates.** On `success` (`rotation_success`):

1. Read the device record from `iot2_global_device_registry` by `id`. If missing, log a warning and stop.
2. Write the rotation record: stage `success` plus `oldCertificatePem`, `oldCaChainPem`, `oldCsr` taken from the current device record.
3. Update the device registry with `device_certificate`, `certificate_chain`, `csr`, `certificate_id`, `cert_rotated_at`.

### 8.4 IoT certificate cleanup (`delete_certificate`)

Runs for Core and Gen2, always against the rotated Thing (Core Thing, or the Gen2 Thing).

1. List the Thing's principals. Safe state means exactly 2 and both are certificates.
2. Resolve the target:
   - New cert: `statusDetails.newCertificateId`.
   - Old cert: the attached principal that is not the new cert.
3. Confirm the target is one of the two principals and describe it (status, ARN).
4. If ACTIVE, set INACTIVE.
5. Detach it from the Thing.
6. Detach all of its policies.
7. Delete the certificate.

If the Thing does not have exactly two certs, nothing is deleted and the log says "Did not delete certificate because of invalid thing state". The Lambda does not fail the record because of this.

### 8.5 Outcomes: Core vs Gen2

| Outcome | Core | Gen2 |
| --- | --- | --- |
| SUCCEEDED (committed) | Old cert deleted from Core Thing. Registry updated. | Old cert deleted from Gen2 Thing. Registry updated. |
| FAILED at `created` | New cert deleted from Core Thing. Old stays active. | New cert deleted from Gen2 Thing. Old stays active. |
| TIMED_OUT at `created` | New cert deleted | New cert deleted |
| TIMED_OUT after commit | Both certs kept, manual fix | Both certs kept on Gen2 Thing, Core cert unchanged, manual fix |

### 8.6 Database writes

| Outcome | `iot2_rotation_registry` | `iot2_global_device_registry` |
| --- | --- | --- |
| SUCCEEDED (committed) | `success` + archived old cert | Updated with the new cert data |
| SUCCEEDED (not committed) | `partial_success` | No change |
| FAILED | `failed` + message | No change |
| TIMED_OUT | `failed` + message | No change |
| REJECTED | No change (not handled) | No change |

### 8.7 Terminal decision flow

```mermaid
flowchart TD
    A[Job execution terminal event] --> B{Job document recognized?}
    B -- no --> Z[Ignore]
    B -- yes --> C[Pick ids, recover Gen2 state, read progress]
    C --> D{Status}
    D -- SUCCEEDED --> E{progress = committed?}
    E -- yes --> F[Delete old cert, record success, update device registry]
    E -- no --> G[SNS, record partial_success]
    D -- FAILED --> H{progress = created?}
    H -- yes --> I[Delete new cert]
    H -- no --> J[No cleanup]
    I --> K[SNS failed, record failed]
    J --> K
    D -- TIMED_OUT --> L{progress = committed?}
    L -- yes --> M[Keep both certs, SNS manual action, record failed]
    L -- no --> N{progress = created?}
    N -- yes --> O[Delete new cert]
    N -- no --> P[No cleanup]
    O --> Q[SNS cancelled, record failed]
    P --> Q
```

---

## 9. Rotation record stages

Table `iot2_rotation_registry`, key `id` + `rotationJobId`.

| Stage | Written by | Meaning |
| --- | --- | --- |
| `created` | Create | Cert issued and attached |
| `creation_failed` | Create | Request rejected or issuing failed |
| `committed` | Commit | Commit accepted |
| `commit_failed` | Commit | Commit rejected |
| `success` | Terminal | SUCCEEDED after commit, old cert removed |
| `partial_success` | Terminal | SUCCEEDED with contradicting progress |
| `failed` | Terminal | FAILED or TIMED_OUT |
| `rollback` | `rotation_rollback()` | Defined but not called by any Lambda |

## 10. Known gaps

1. REJECTED executions match the IoT Rule, but the terminal handler has no REJECTED branch. Nothing is cleaned up, recorded or alerted. Treat it like FAILED if that is the intent.
2. The trigger's fallback to the latest completed audit is commented out. A SNS message without a task id is a no-op.
3. The `_thing_for_certificate` docstring and the dev-only `dynamodb:Scan` IAM grant describe an older registry-scan design. The code uses `ListPrincipalThings`.
4. `SSM_OLD_CERTIFICATE_CHAIN_PARAM` and its IAM grant are unused by Create.
5. Commit without `jobId` relies on `$next`.
6. Gen2 commit does not prove the client uses the new cert. It proves the authenticated Core forwarded the commit.
7. Terminal cleanup needs exactly two certs on the rotated Thing. Any other state skips deletion with only a log line.

## 11. What changed from the earlier draft

| Earlier draft | Current code |
| --- | --- |
| Gen2 cert not registered in IoT, not attached | Registered in IoT and attached to the Gen2 Thing |
| Gen2 reply includes `AWSRootCA` | Core reply has `AWSRootCA`. Gen2 reply has `certificatePem` and `CAChain` only. |
| Core reply includes `oldCertificateChain` | Not returned |
| Core `statusDetails` has `oldCertificateId` (3 entries) | Core has 2 entries, no `oldCertificateId` |
| Commit: Gen2 accepts any cert count | Core Thing must have exactly 1 cert, new cert must be on the Gen2 Thing |
| Terminal never touches IoT certs for Gen2 | Terminal deletes old/new certs on the Gen2 Thing |
| REJECTED handled like FAILED | No REJECTED branch |
| Trigger: one fixed job per Thing | Job ID includes template label and cert id. Device-type routing, RDS validation, retry logic. |
| PCA IDs use ARN last segment for Gen2 | The IoT certificate id is used for both |
