# NGA Core Device Certificate Rotation — End-to-End Technical Deep Dive

> **Scope.** This document covers only the **NGA Core device** rotation (job operation `ROTATE_CERTIFICATE`, registry `device_type == 'nga'`). It focuses on the **cloud backend** (AWS Lambda, AWS IoT, DynamoDB, Private CA). The device side (Greengrass component) is explained only as far as needed to understand the backend's decisions.
> Gen2 client rotation (`ROTATE_EQUIPMENT_CERTIFICATE`) is a separate flow. It is mentioned only where it shares code with Core, so you can answer "how is Core different?" in an interview. See `certificate-rotation-end-to-end.md` in this folder for the combined view.
>
> **Evidence labels used below**
> - **Confirmed** = read directly in the code or config in this repository.
> - **Inference** = my reasoning from the code. It may be wrong.
> - **Not confirmed from the provided code** = depends on something outside this repo.

---

## 1. Purpose and outcome

### The problem
Every NGA Core device (a Linux box running AWS IoT Greengrass) authenticates to AWS IoT with an X.509 device certificate. Certificates expire. If one expires, the device can no longer connect and someone has to fix it by hand. Fleet-wide, that is not workable.

### What the flow does
It replaces the device certificate **before it expires**, automatically, with no human step, and it is safe against failure. If anything goes wrong, the device keeps (or returns to) its old working certificate.

### Who or what starts it
1. **AWS IoT Device Defender** runs a scheduled audit with the check `DEVICE_CERTIFICATE_EXPIRING_CHECK`. *(The schedule and the "expires within N days" window are configured in the AWS account, not in this repo's code: Not confirmed from the provided code. The sibling doc `device-defender-rotation-flow.md` shows an example with 45 days.)*
2. When the audit completes, Device Defender publishes to an **SNS topic** (Simple Notification Service, AWS's pub/sub service).
3. The **`RotationTrigger` Lambda** is subscribed to that topic. It creates one **IoT Job** per expiring Core device.

### What success looks like (Confirmed)
- The Core device holds a **new certificate** issued by the Private CA (or AWS IoT if no CA is configured), and has reconnected to AWS IoT with it.
- The **old certificate** is deactivated, detached from the Thing and its policies, and deleted in AWS IoT.
- The IoT Job execution is `SUCCEEDED` with `statusDetails.certificateRotationProgress = "committed"`.
- The rotation history table has a record for this Job at stage `success`, and the global device registry holds the new certificate, chain and CSR.

---

## 2. One-minute explanation

> "Device Defender audits our fleet on a schedule and flags certificates that are about to expire. It sends the audit task id to an SNS topic. A trigger Lambda reads the findings, maps each certificate to a Thing, looks up the device type in our device registry, and for NGA Core devices it creates an IoT Job from a job template with the document `{"operation":"ROTATE_CERTIFICATE"}`.
>
> The Greengrass component on the device picks up the job and runs a small state machine. It marks the job `IN_PROGRESS`, builds a CSR, and publishes it to an MQTT topic. An IoT Rule invokes a Create Lambda. The Lambda checks that the job, the Thing's certificates, and the MQTT identity all agree. Then it issues a new certificate through AWS Private CA, registers it in IoT, copies the old policies to it, and attaches it to the Thing. At this point the Thing has two certificates. The Lambda writes `created` into the job's `statusDetails` and replies on MQTT.
>
> The device swaps the certificate, restarts, and reconnects using the new certificate. It then sends a commit message. The Commit Lambda checks that the MQTT connection really used the **new** certificate, and moves the job to `committed`. The device then marks the job `SUCCEEDED`. A Terminal Lambda, triggered by job-execution events, deletes the old certificate and updates the DynamoDB records.
>
> If anything fails or times out, the device rolls back, the new cert is deleted when it is safe to do so, and SNS notifies operators."

---

## 3. Big-picture architecture

### 3.1 Components and responsibilities

| Component | Where | Responsibility in Core rotation |
|---|---|---|
| **AWS IoT Device Defender audit** | AWS account (outside repo) | Detects expiring certificates, publishes "audit completed" to SNS. |
| **Audit SNS topic** `<stack>AuditNotification` | `certificate-rotator-stack.ts` → `createRotationTrigger` | Carries the audit task id. Only `iot.amazonaws.com` (same account) may publish. |
| **RotationTrigger Lambda** | `lambda/rotation_trigger/rotation_trigger.py` | Turns audit findings into IoT Jobs. Runs in a VPC. |
| **IoT Job Template** `<stack>` | `createJobTemplate()` | Defines the Core job document, rollout rate and in-progress timeout. |
| **AWS IoT Jobs** | AWS service | Delivers the job to the device (`notify-next`), stores `statusDetails` checkpoints, emits job-execution events. |
| **Greengrass component** `fluidra.nga.CertificateRotator` | `artifacts/*.py` | Device state machine: CSR, swap cert, restart, commit, rollback. |
| **IoT Topic Rules** (3) | `createRule()` | Turn MQTT messages and job events into Lambda invocations. |
| **CreateCertificate Lambda** | `lambda/create_certificate/create_certificate.py` | Validates, issues and attaches the new cert, writes checkpoint `created`. |
| **CommitCertificate Lambda** | `lambda/commit_certificate/commit_certificate.py` | Proves the device is using the new cert, writes checkpoint `committed`. |
| **JobExecutionTerminal Lambda** | `lambda/job_execution_terminal/job_execution_terminal.py` | On terminal job state: cleans up certificates, notifies, finalizes records. |
| **Shared libs** | `lambda/lib/rotation_contract.py`, `lambda/lib/manufacture_utils.py` | Job-document classification and request matching. Cross-account role assumption and DynamoDB writes. |
| **AWS Private CA (PCA)** | Manufacturing account | Signs the CSR (when `PCA_CA_ARN` is set). |
| **DynamoDB: device registry** (`iot2_global_device_registry`) | Manufacturing account (dev: same account) | Holds `device_type` and the device's current certificate data. |
| **DynamoDB: rotation registry** (`iot2_rotation_registry`) | Manufacturing account | Per-rotation history record. |
| **RDS "FluidraPoolDatabase"** | VPC | Used by RotationTrigger **only for Gen2**. Not used by the Core path. |
| **S3 bucket (Root CA)** | Same account | Source of the Amazon Root CA PEM sent in the create reply. |
| **Notification SNS topic** `<stack>Notification` | Stack | Operator alerts. Only the Terminal Lambda may publish. |

### 3.2 Architecture diagram

```mermaid
flowchart LR
    DD["Device Defender<br/>scheduled audit"] -->|"task id"| ATOPIC["SNS<br/>AuditNotification"]
    ATOPIC --> RT["RotationTrigger<br/>Lambda"]
    RT -->|"device_type?"| REG[("Device registry<br/>DynamoDB")]
    RT -->|"create_job"| JOBS["AWS IoT Jobs<br/>+ Job Template"]
    JOBS -->|"notify-next"| DEV["NGA Core<br/>Greengrass component"]
    DEV -->|"MQTT create"| R1["IoT Rule<br/>CreateCertificate"]
    DEV -->|"MQTT commit"| R2["IoT Rule<br/>CommitCertificate"]
    R1 --> CL["CreateCertificate<br/>Lambda"]
    R2 --> CM["CommitCertificate<br/>Lambda"]
    CL --> PCA["AWS Private CA"]
    CL --> IOT["AWS IoT<br/>certs, policies, Things"]
    CM --> IOT
    CL & CM & TL --> ROT[("Rotation registry<br/>DynamoDB")]
    JOBS -->|"job execution events"| R3["IoT Rule<br/>JobExecutionTerminal"]
    R3 --> TL["JobExecutionTerminal<br/>Lambda"]
    TL --> IOT
    TL --> NTOPIC["SNS<br/>Notification"]
    TL --> REG
    CL -->|"accepted / rejected"| DEV
    CM -->|"accepted / rejected"| DEV
```

---

## 4. Important concepts and terminology

| Term | Meaning in this project |
|---|---|
| **NGA Core** | A Greengrass device that connects to AWS IoT directly. In the device registry its `device_type` is `nga` (`CORE_DEVICE_TYPE` in `rotation_trigger.py`). |
| **Thing** | The AWS IoT registry object for a device. For a Core, the Thing name is the device serial number and also equals the registry `id`. |
| **Principal** | An identity attached to a Thing. Here: an X.509 certificate ARN, `arn:aws:iot:<region>:<acct>:cert/<certificateId>`. |
| **Old / new certificate** | During rotation the Thing temporarily has **two** certificate principals. |
| **CSR** | Certificate Signing Request. Contains the device **public** key and subject. The private key never leaves the device. |
| **IoT Job / job execution** | The Job is the fleet-level task. The *job execution* is one device's copy of it, with its own status and `statusDetails`. |
| **Job template** | Stored job definition. Core uses `jobTemplateId = <stackName>`, document `{"operation":"ROTATE_CERTIFICATE"}`. |
| **`statusDetails`** | Free-form key/value map on a job execution. This project uses it as a **durable checkpoint** of the rotation protocol. |
| **`certificateRotationProgress`** | The checkpoint value: `started` → `created` → `committed`. |
| **`newCertificateId`** | The ID of the new certificate, stored in `statusDetails` at the `created` stage. Used later to find and delete the right certificate. |
| **`thingName`, `topic`, `clientId`, `principal`** | Fields **added by the IoT Rule** to the device message (see rule SQL below). They are trusted because they come from the MQTT connection, not from the device payload. |
| **Rotation registry record** | DynamoDB item keyed by `id` (device id) + `rotationJobId` (job id). History of one rotation. |
| **Manufacturing role** | Cross-account IAM role (`ROTATION_ROLE_ARN`) assumed by Lambdas to reach Private CA and the two DynamoDB tables. |
| **PCA** | AWS Private Certificate Authority. |
| **Backup (device)** | Files/HSM objects saved by the device before swapping the certificate. Their existence tells the device "a rotation is half-done". |
| **HSM** | Hardware Security Module. The device may keep its private key and certificate in one (PKCS#11 interface). |

### 4.1 MQTT topics (Confirmed: `topic_base.py`, stack rules)

| Direction | Topic | Purpose |
|---|---|---|
| Cloud → device | `$aws/things/<thing>/jobs/notify-next` | New job available |
| Device → cloud | `$aws/things/<thing>/jobs/<jobId>/update` and `.../$next/get` | Job status updates and job fetch |
| Device → cloud | `awslabs/things/<thing>/certificate/create` | Request: `{jobId, csr}` |
| Cloud → device | `.../certificate/create/accepted` or `/rejected` | Reply with the new certificate |
| Device → cloud | `awslabs/things/<thing>/certificate/commit` | Request: `{jobId}` |
| Cloud → device | `.../certificate/commit/accepted` or `/rejected` | Reply |

### 4.2 IoT Rule SQL (Confirmed: `certificate-rotator-stack.ts`)

```sql
SELECT *, topic(3) AS thingName, topic() AS topic,
       clientid() AS clientId, principal() AS principal
FROM 'awslabs/things/+/certificate/create'      -- and .../commit
```

`topic(3)` is the third segment of the topic, the Thing name. `clientid()` and `principal()` are values from the **authenticated MQTT connection**. The Lambdas compare them with the job and Thing state. A device cannot forge them by editing its JSON payload.

The third rule listens to `$aws/events/jobExecution/#` and only passes events where `statusDetails.certificateRotationProgress` **or** `statusDetails.progress` is defined **and** status is `SUCCEEDED`, `FAILED`, `TIMED_OUT` or `REJECTED`. A custom resource (`createJobExecutionEventsCustomResource`) turns on `JOB_EXECUTION` events for the account/region, otherwise this rule would never fire.

---

## 5. End-to-end flow

### 5.1 Summary diagram (main successful path)

```mermaid
sequenceDiagram
    autonumber
    participant DD as Device Defender
    participant SNS as SNS audit topic
    participant RT as RotationTrigger
    participant JOB as IoT Jobs
    participant DEV as NGA Core (Greengrass)
    participant CR as CreateCertificate
    participant PCA as Private CA
    participant IOT as AWS IoT control plane
    participant CM as CommitCertificate
    participant TL as JobExecutionTerminal
    participant DDB as DynamoDB (rotation + registry)

    DD->>SNS: audit completed (taskId)
    SNS->>RT: invoke
    RT->>IOT: list findings, cert to Thing
    RT->>JOB: create_job (core template)
    JOB->>DEV: notify-next (QUEUED)
    DEV->>JOB: update IN_PROGRESS {progress: started}
    JOB-->>DEV: update/accepted
    DEV->>CR: MQTT create {jobId, csr}
    CR->>JOB: describe_job_execution
    CR->>IOT: list_thing_principals (old cert only)
    CR->>PCA: issue_certificate
    CR->>IOT: register cert, attach policies, attach to Thing
    CR->>JOB: update {progress: created, newCertificateId}
    CR->>DDB: stage created
    CR-->>DEV: create/accepted {certificatePem, caChainPem, AWSRootCA}
    Note over DEV: backup, swap cert, restart, reconnect with NEW cert
    DEV->>CM: MQTT commit {jobId}
    CM->>JOB: describe_job_execution
    CM->>IOT: list_thing_principals (old + new)
    CM->>JOB: update {progress: committed}
    CM->>DDB: stage committed
    CM-->>DEV: commit/accepted
    DEV->>JOB: update SUCCEEDED
    JOB->>TL: job execution event
    TL->>IOT: deactivate, detach, delete OLD cert
    TL->>DDB: stage success, update device registry
```

### 5.2 Stage 0: Audit and SNS

| | |
|---|---|
| Trigger | Scheduled Device Defender audit finishes. |
| Handler | AWS-managed. SNS topic policy in `createRotationTrigger()` allows `sns:Publish` from `iot.amazonaws.com` with `aws:SourceAccount = this account`. |
| Output | SNS message JSON. The Lambda reads the task id from the keys `taskId`, `auditTaskId` or `taskID`. |
| Config on the AWS side | Not confirmed from the provided code (needs the account's `UpdateAccountAuditConfiguration` and scheduled-audit settings). |

### 5.3 Stage 1: RotationTrigger creates the job

**Handler:** `handler(event, context)` in `rotation_trigger.py`. Timeout 60 s, `retryAttempts: 0`, VPC-attached (needed only for RDS/Gen2).

Step by step, for the Core path:

1. **Config guard.** If neither `JOB_TEMPLATE_ARN` nor `GEN2_JOB_TEMPLATE_ARN` is set, `raise ValueError`.
2. **Task id.** `_task_id_from_sns(event)` loops over `event['Records']`, parses `Sns.Message` as JSON, returns the first non-empty id. **If there is none, the handler returns `{'status': 200, 'jobsCreated': 0}`.** The fallback `_latest_completed_audit_task(iot)` exists but its call is **commented out** in the current working tree (`# or _latest_completed_audit_task(iot)`). So the module docstring ("falling back to the latest completed audit") is out of date.
3. **Findings.** `_iter_audit_findings(iot, task_id)` calls `iot.list_audit_findings(taskId, checkName='DEVICE_CERTIFICATE_EXPIRING_CHECK', maxResults=100)` and follows `nextToken` until done.
4. **Certificate → Thing.** For each finding:
   - `_certificate_id_from_finding` reads `nonCompliantResource.resourceIdentifier.deviceCertificateId`.
   - `_thing_for_certificate` calls `describe_certificate` (to get the ARN), then `list_principal_things(principal=arn, maxResults=2)`. No Thing → skip. More than one → log a warning and use the first (the code assumes one certificate per device).
   - Results go into the dict `target_things[thing_name] = certificate_id` (one entry per Thing, so duplicates collapse).
5. **Blast-radius cap.** Things are sorted. If `MAX_THINGS_PER_RUN > 0` only the first N are processed. Default `0` means no cap (`config.maxThingsPerRun ?? '0'`).
6. **Device type.** `_device_type_for_thing(thing_name)` queries the registry table by partition key `id`, and takes `items[0]['device_type']`. Missing entry, missing `device_type`, or any exception → returns `None` → **skip** (counted in `skipped`).
7. **Template.** `_template_for_device_type`:
   - `'nga'` → `('core', JOB_TEMPLATE_ARN)`.
   - `ssp/dct/ihd/swcg2` → Gen2 path (out of scope here).
   - Anything else → `None` → skip.
8. **Target.** For Core, `target_thing_name = thing_name` (the device itself).
9. **`_create_rotation_job(...)`**:
   - **Job id:** `f'cert-rotation-core-{thing_name}-{certificate_id[:12]}'[:64]`.
     Example: `cert-rotation-core-NGA000123-a1b2c3d4e5f6`. The first 12 characters of the expiring certificate id make the id unique per rotation cycle. The same expiring cert always yields the same id (duplicate protection within a cycle). A future cycle has a new cert, so it gets a new id.
   - **Existing job check** `_existing_job_disposition`:

     | Situation | Result |
     |---|---|
     | `describe_job` says not found | `create` |
     | Job exists, no execution for this Thing yet | `skip` |
     | Execution `QUEUED`, `IN_PROGRESS`, `SUCCEEDED` | `skip` |
     | Execution `FAILED`, `TIMED_OUT`, `REJECTED`, `CANCELED` | `retry` |
     | Unknown status, or describe call errors | `skip` (fail safe, avoid duplicates) |

     On `retry` the code calls `delete_job(jobId, force=True)` and **returns False**. The job is recreated on the **next audit run**, not in the same run.
   - **Create:** `iot.create_job(jobId, targets=[thingArn], description=..., jobTemplateArn=JOB_TEMPLATE_ARN)`. Core uses the template as-is (no inline document).
   - `ResourceAlreadyExistsException` → delete the existing job (async) and return False; retried on the next run.
   - Any other exception → logged, returns False. The loop continues with the next Thing.
10. **Result:** `{'status': 200, 'auditTaskId', 'expiringThings', 'jobsCreated', 'skipped'}`.

**Registry location rule** (`_get_registry_table`): if `ENV == 'dev'`, read the registry with the Lambda's own credentials. Otherwise assume the manufacturing role (`EnviromentHelper`) and read in `MANUFACTURE_REGION`. The table object is cached in a module global for warm invocations.

### 5.4 Stage 2: IoT Jobs delivers the job

The template (`createJobTemplate()`) sets:

| Setting | Value |
|---|---|
| `document` | `{"operation":"ROTATE_CERTIFICATE"}` |
| `jobExecutionsRolloutConfig` | max 100/min, exponential rollout base 100/min, factor 1.2, increase after 100 succeeded Things |
| `timeoutConfig.InProgressTimeoutInMinutes` | **5** |

The 5-minute in-progress timeout is what eventually produces `TIMED_OUT` for stuck devices.

### 5.5 Stage 3: Device starts and sends the CSR (summary of the edge side)

Confirmed in `artifacts/state_*.py`. The state machine has these states: `StateGettingJob`, `StateIdle`, `StateUpdatingJob`, `StateCreatingCertificate`, `StateCommittingCertificate`. Every non-idle state arms a **30-second timer** (`StateMachine.change_state`).

1. On start, the component subscribes to the job and certificate topics, enters `StateGettingJob`, and publishes `$next/get`.
2. If it receives a `QUEUED` execution whose document has `operation == 'ROTATE_CERTIFICATE'`, it publishes `update` with `{'status': 'IN_PROGRESS', 'statusDetails': {'certificateRotationProgress': 'started'}}` and moves to `StateUpdatingJob`.
3. On `update/accepted` it calls `pki.create_csr()` and publishes `{jobId, csr}` to `.../certificate/create`, moving to `StateCreatingCertificate`.

> The backend relies on step 2: `statusDetails` must be **exactly** one key, `certificateRotationProgress: 'started'` (see `_is_core_rotation_start`).

### 5.6 Stage 4: CreateCertificate Lambda

**Trigger:** IoT Rule on `awslabs/things/+/certificate/create`. **Handler:** `handler` in `create_certificate.py`. Timeout 60 s.

**Input event** (device fields + rule fields; values are illustrative):
```json
{
  "jobId": "cert-rotation-core-NGA000123-a1b2c3d4e5f6",
  "csr": "-----BEGIN CERTIFICATE REQUEST-----...",
  "thingName": "NGA000123",
  "topic": "awslabs/things/NGA000123/certificate/create",
  "clientId": "NGA000123",
  "principal": "<old certificate id>"
}
```

**Sub-steps:**

1. **Setup.** Builds the `iot` client and an `iot-jobs-data` client against the account's `iot:Jobs` endpoint. Calls `list_thing_principals(thingName)`.
2. **`valid_job_execution(iot_jobs_data, event)`** returns a rotation context only when **all** of these hold:
   - `describe_job_execution(jobId, thingName, includeJobDocument=True)` succeeds.
   - Execution `status == 'IN_PROGRESS'`.
   - `classify_job_document(doc, JOB_DOCUMENT)` recognises the document. For Core it must **equal** the `JOB_DOCUMENT` env var `{"operation":"ROTATE_CERTIFICATE"}` → `{"rotationType": "core"}`.
   - `request_matches_job`: for Core the request must **not** contain `equipmentIdentificationData`.
   - `statusDetails` is a dict with exactly one entry, `certificateRotationProgress == 'started'`.
3. **Build the rotation helper.** `RotationService(ROTATION_ROLE_ARN, target_device_id, jobId)`. This calls STS `assume_role` (session `CertificateRotatorSession`, ExternalId present in code) and creates DynamoDB resources. For Core, `target_device_id = event['thingName']` (via `response_equipment(event)` returning `None`).
4. **Pre-condition checks** (all must pass, otherwise `error_msg = 'Pre-conditions not met'`):
   - `valid_thing_principals`: exactly **one** principal and its ARN contains `cert`. This is the old certificate. Two certificates would mean another rotation already ran.
   - `valid_client`: `thing_principals[0].endswith(event['principal'])` **and** `event['clientId'] == event['thingName']`. So the request really came over MQTT using the Thing's current certificate, under the Thing's own client id.
5. **`create_certificate(...)`** for Core:
   1. `pca_ca_arn = PCA_CA_ARN` env. **If empty** → `create_iot_certificate`: `iot.create_certificate_from_csr(csr, setAsActive=True)`. **If set** → `create_pca_certificate`.
   2. `create_pca_certificate`: assumes the manufacturing role and builds an `acm-pca` client. `issue_certificate(CertificateAuthorityArn, Csr, SigningAlgorithm, Validity={Value: days, Type: 'DAYS'}, IdempotencyToken=<random uuid>)`. Then waits using the `certificate_issued` waiter (delay 1 s, max 30 attempts). Then `get_certificate`. Then `iot.register_certificate_without_ca(certificatePem, status='ACTIVE')`. The response is normalised to include `certificatePem` and `caChainPem`.
   3. **Copy policies.** `list_principal_policies(old cert)` then `attach_policy` for each one to the **new** certificate ARN. The new cert gets the same permissions as the old one.
   4. **Attach to Thing.** `attach_thing_principal(thingName, newCertArn, thingPrincipalType='EXCLUSIVE_THING')`. The Thing now has old + new.
   5. **Checkpoint.** `status_details = {'certificateRotationProgress': 'created', 'newCertificateId': <id>}`. Written with `iot_jobs_data.update_job_execution(..., status='IN_PROGRESS', statusDetails=status_details)`.
   6. Stores values on the helper: new certificate id, status, CSR, certificate PEM, CA chain PEM (for the DynamoDB write).
6. **Reply.**
   - **Error:** topic `<request topic>/rejected`, payload `{"errorMsg": "..."}`. `rotation_helper.certificate_create_fail(reply)` writes stage `creation_failed`.
   - **Success (Core):** fetches the Amazon Root CA via `get_aws_root_ca()` (S3 object, cached per warm container). If the fetch fails it is logged and sent as `null`; the reply is **still accepted**. Payload:
     ```json
     { "certificatePem": "-----BEGIN CERTIFICATE-----...",
       "caChainPem": "-----BEGIN CERTIFICATE-----...",
       "AWSRootCA": "-----BEGIN CERTIFICATE-----..." }
     ```
     Topic `<request topic>/accepted`. `certificate_create_success()` writes stage `created` plus new certificate id, CSR, certificate PEM and CA chain PEM to the rotation registry.
   - `publish_reply` resolves the `iot:Data-ATS` endpoint and publishes with `qos=0`. The Lambda's return value is **not** what the device receives.

> **Important Core vs Gen2 difference (Confirmed):** only the Gen2 branch calls `discard_certificate()` if attaching fails. The Core branch has no such cleanup around `attach_policy` and `attach_thing_principal`.

### 5.7 Stage 5: Device swaps the certificate and restarts

(Edge side, summarised from `state_creating_certificate.py`, `pki_file.py`, `pki_hsm.py`, `main.py`, `recipe.yaml`.)

1. On `create/accepted`, `pki.rotate(certificatePem, caChainPem, awsRootPem)` backs up the current files/objects and writes the new ones.
2. `StateCreatingCertificate` then calls `self._context.stop()` (even if `rotate` returned False, it only prints an error).
3. `main.py` exits. In `recipe.yaml` (amd64 manifest), exit code 0 triggers `pkill mosquitto` and a Greengrass loader restart so Greengrass reconnects with the new certificate.
4. After restart, `StateMachine.start()` subscribes and publishes `$next/get`. If the job is `IN_PROGRESS` and a backup exists, the device moves to `StateCommittingCertificate` and publishes `{jobId}` to `.../certificate/commit`. If no backup exists, it fails the job.

**Two things to know for interviews:**
- **Key handling differs by storage.** `PKIFile.create_csr()` **generates a new private key** and `rotate()` overwrites the key file. `PKIHSM.create_csr()` builds the CSR from the **existing** key's public key, and `rotate()` replaces only the certificate object (it keeps label and ID). `FLUIDRA_README.md` states the private key is intentionally not rotated, which matches the HSM path but not the file path.
- **Root CA key name mismatch (Confirmed).** The backend sends the Root CA under `AWSRootCA`. The device reads `message.get('awsRootPem')` in `state_creating_certificate.py`. Because the keys differ, `new_aws_root_pem` is `""` and the device never updates its root CA file from this message. See Section 14.

### 5.8 Stage 6: CommitCertificate Lambda

**Trigger:** IoT Rule on `awslabs/things/+/certificate/commit`. **Handler:** `handler` in `commit_certificate.py`. Timeout **10 s**.

This stage is the **proof that the new certificate works**. The device just reconnected, and this message arrives on the new connection.

1. `requested_job_id = event.get('jobId', '$next')`. Reads the job execution (`describe_job_execution`) with the document. Lists the Thing's principals.
2. **`valid_job_execution`**: execution `IN_PROGRESS`; document recognised; request matches job; `statusDetails` is a dict with `certificateRotationProgress == 'created'`, a `newCertificateId` key, and **exactly 2 keys** for Core (`len(status_details) != 2` → reject).
3. **`valid_thing_principals`** (Core): every principal contains `cert` and there are **exactly 2**.
4. **`valid_client`** (Core):
   - `event['clientId'] == event['thingName']`.
   - `event['principal']` is a non-empty string and matches one of the Thing's principals (`endswith`).
   - `event['principal'] == statusDetails['newCertificateId']`. This is the key check: **the MQTT connection used the new certificate**.
5. **Success:** set `statusDetails['certificateRotationProgress'] = 'committed'` and call `update_job_execution(status='IN_PROGRESS', ...)`. Stage `committed` is written to DynamoDB. Reply `{}` on `.../commit/accepted`.
6. **Failure:** reply `{"errorMsg": "Pre-conditions not met"}` on `.../commit/rejected` and write stage `commit_failed`.

The device on `commit/accepted` deletes its backup and publishes job status `SUCCEEDED`. On `commit/rejected` it fails the job, rolls back to the old certificate and stops (restarts).

### 5.9 Stage 7: JobExecutionTerminal Lambda

**Trigger:** the third IoT Rule when a job execution reaches a terminal status. **Handler:** `handler` in `job_execution_terminal.py`. Timeout 30 s.

1. **`valid_job(event)`:** `iot.get_job_document(jobId)` and `classify_job_document(...)` against `JOB_DOCUMENT`. Anything else is ignored; the handler returns `{'status': 200}` and does nothing.
2. For Core: `core_thing_name = event["thingArn"].split("thing/")[-1]`. This is both the registry id and the Thing whose certificates are rotated.
3. `get_rotation_progress(event)` reads `statusDetails.certificateRotationProgress`.
4. Branch on `event['status']`:

| Status | Progress | Action |
|---|---|---|
| `SUCCEEDED` | `committed` | `delete_certificate(OLD, ...)`; log success; `rotation_helper.rotation_success()`. |
| `SUCCEEDED` | anything else | **Do not delete anything.** SNS: "SUCCEEDED but rotation progress was contradicting ... Old certificate is still active." Stage `partial_success`. |
| `FAILED` | `created` | `delete_certificate(NEW, ...)`. Then SNS + stage `failed`. |
| `FAILED` | other | SNS + stage `failed` (no deletion). |
| `TIMED_OUT` | `committed` | **Keep both certificates.** SNS "Manual intervention required". Stage `failed`. |
| `TIMED_OUT` | `created` | `delete_certificate(NEW, ...)`, SNS "Rotation cancelled", stage `failed`. |
| `TIMED_OUT` | `started` or other | SNS + stage `failed`. |
| `REJECTED` or other | | No branch in the handler. Nothing happens (test `test_job_invalid_status`). |

**`delete_certificate(certificate, event, thing_name)`** (Confirmed):
- Lists the Thing's principals. It proceeds only if there are **exactly 2**, both contain `cert`.
- **NEW:** certificate id = `statusDetails.newCertificateId`.
- **OLD:** the principal that does **not** end with `newCertificateId` (no old id is stored in `statusDetails` any more).
- If safe: `describe_certificate`; if `ACTIVE` → `update_certificate(INACTIVE)`; `detach_thing_principal`; `list_principal_policies` and `detach_policy` for each; `delete_certificate`.
- If the state looks wrong it prints `Did not delete certificate because of invalid thing state` and returns without raising.

**`RotationService.rotation_success()`** (`manufacture_utils.py`):
1. Queries the device registry for `id == device_id`; takes `devices[0]`. If no device is found it logs a warning and **returns** (the rotation stage is not changed to `success`).
2. Calls `update_rotation_stage("success", oldCertificatePem=..., oldCaChainPem=..., oldCsr=...)` copying the old data from the registry item into the rotation record.
3. Updates the registry item (`id`, `key` from the queried item) with `certificate_chain`, `certificate_id`, `csr`, `device_certificate`, `cert_rotated_at` from the new values stored on the rotation record.

### 5.10 Failure branches at a glance

```mermaid
flowchart TD
    A["Create request arrives"] --> B{"Job IN_PROGRESS,<br/>doc = core,<br/>progress = started?"}
    B -- no --> R1["rejected + creation_failed"]
    B -- yes --> C{"Exactly 1 cert on Thing<br/>and principal + clientId match?"}
    C -- no --> R1
    C -- yes --> D{"PCA / IoT issues cert?"}
    D -- no --> R1
    D -- yes --> E["policies copied, attached,<br/>progress = created"]
    E --> F["accepted, device swaps + restarts"]
    F --> G{"Commit: 2 certs and<br/>principal == newCertificateId?"}
    G -- no --> H["commit rejected, device rolls back,<br/>job FAILED, new cert deleted"]
    G -- yes --> I["progress = committed"]
    I --> J{"Device sends SUCCEEDED<br/>before 5 min timeout?"}
    J -- yes --> K["old cert deleted, stage success"]
    J -- no --> L["TIMED_OUT after commit:<br/>keep both certs, SNS, manual fix"]
```

---

## 6. Data and state changes

### 6.1 Job execution checkpoint (`statusDetails`) for Core

| Written by | Status | `statusDetails` | Validated later by |
|---|---|---|---|
| Device | `IN_PROGRESS` | `{ "certificateRotationProgress": "started" }` | Create (exactly 1 key) |
| CreateCertificate | `IN_PROGRESS` | `{ "certificateRotationProgress": "created", "newCertificateId": "<id>" }` | Commit (exactly 2 keys), Terminal |
| CommitCertificate | `IN_PROGRESS` | `{ "certificateRotationProgress": "committed", "newCertificateId": "<id>" }` | Terminal |
| Device | `SUCCEEDED` | (checkpoint remains) | Terminal |

```mermaid
stateDiagram-v2
    [*] --> QUEUED: RotationTrigger create_job
    QUEUED --> started: Device update IN_PROGRESS
    started --> created: CreateCertificate OK
    created --> committed: CommitCertificate OK
    committed --> SUCCEEDED: Device update SUCCEEDED
    started --> FAILED: Device / create rejected
    created --> FAILED: Device rollback
    started --> TIMED_OUT: 5 min
    created --> TIMED_OUT: 5 min
    committed --> TIMED_OUT: 5 min
    SUCCEEDED --> [*]: old cert deleted
    FAILED --> [*]: new cert deleted if created
    TIMED_OUT --> [*]
```

`started`, `created`, `committed` are `certificateRotationProgress` values inside an `IN_PROGRESS` job execution. The other labels are IoT Jobs statuses.

### 6.2 Rotation registry record (`iot2_rotation_registry`)

Primary key: `id` (Thing name) + `rotationJobId` (Job id). Written by `RotationRegDatabaseHelper.update` as a dynamic `SET` expression that skips `None` values and the key fields, and always sets `updatedAt` (epoch seconds).

| Attribute | Set when | Source |
|---|---|---|
| `certificateRotationProgress` | every stage | Stage name (see 6.3) |
| `newCertificateId`, `newCsr`, `newCertificatePem`, `newCaChainPem` | `created` | Issued cert and device CSR |
| `createdAt` | `created` | epoch seconds |
| `details` | failures | Error message |
| `oldCertificatePem`, `oldCaChainPem`, `oldCsr` | `success` | Copied from the device registry item |
| `updatedAt` | every write | epoch seconds |

```mermaid
stateDiagram-v2
    [*] --> creation_failed: create rejected
    [*] --> created: create accepted
    created --> committed: commit accepted
    created --> failed: job FAILED / TIMED_OUT
    [*] --> commit_failed: commit rejected
    committed --> success: job SUCCEEDED
    committed --> failed: job FAILED / TIMED_OUT
    created --> partial_success: SUCCEEDED without committed
```

`rotation_rollback()` (stage `rollback`) exists but **no code calls it** (grep over `backend/lambda` and `tests`).

### 6.3 Device registry (`iot2_global_device_registry`)

Composite key `id` + `key`. After a successful rotation the item gets:

| Attribute | New value |
|---|---|
| `certificate_chain` | `newCaChainPem` |
| `certificate_id` | `newCertificateId` |
| `csr` | `newCsr` |
| `device_certificate` | `newCertificatePem` |
| `cert_rotated_at` | epoch seconds |
| `updated_at` | UTC ISO timestamp (added by `DeviceRegDatabaseHelper.update`) |

### 6.4 AWS IoT resources: what changes

| Moment | Thing principals | Policies |
|---|---|---|
| Before | old | on old |
| After create | old + **new** | same policies on old and new |
| After commit | old + new (device now uses new) | |
| After success | **new** only (old deactivated, detached, deleted) | old's detached before deletion |
| After failure at `created` | **old** only (new deleted) | |

### 6.5 Configuration used (Confirmed from `lib/config/dev.json`, values generalised)

| Setting | Dev value (example) | Lambda env var |
|---|---|---|
| `pcaCaArn` | a Private CA ARN in the manufacturing account | `PCA_CA_ARN` |
| `pcaValidityInDays` | `1826` (about 5 years) | `PCA_VALIDITY_IN_DAYS` |
| `pcaSigningAlgorithm` | `SHA256WITHRSA` | `PCA_SIGNING_ALGORITHM` |
| `deviceRegistryTable` | `iot2_global_device_registry` | `MANUFACTURE_DEVICE_REGISTRY_TABLE` |
| `certificateRotationRegistry` | `iot2_rotation_registry` | `MANUFACTURE_CERTIFICATE_ROTATION_REGISTRY_TABLE` |
| `manufactureRegion` | `us-east-1` | `MANUFACTURE_REGION` |
| `manufacturingRole` | cross-account role ARN | `ROTATION_ROLE_ARN` |
| `awsRootCaS3Bucket`, `awsRootCaKey` | bucket and object holding Amazon Root CA | `AWS_ROOT_CA_S3_BUCKET`, `AWS_ROOT_CA_S3_KEY` |
| (stack constant) | `{"operation":"ROTATE_CERTIFICATE"}` | `JOB_DOCUMENT` |

---

## 7. Error handling and failure scenarios

| # | Scenario | What the code does | Recovery |
|---|---|---|---|
| 1 | **No task id in SNS message** | `RotationTrigger` returns `jobsCreated: 0`. Latest-audit fallback is commented out. | Wait for the next audit. |
| 2 | **Certificate not in IoT / not attached to a Thing** | Logged, skipped. | None needed. |
| 3 | **Registry has no entry / no `device_type`** | `skipped += 1`, no job. A registry lookup exception is swallowed and treated as missing. | Fix the registry data; next audit. |
| 4 | **Job already exists and is active** | `skip` (no duplicate). | n/a |
| 5 | **Previous job ended FAILED / TIMED_OUT / REJECTED / CANCELED** | Delete the old job, return False. | New job is created on the next audit run (**Inference:** audits are periodic; schedule not in this repo). |
| 6 | **Create pre-conditions fail** (wrong status, wrong progress, 0 or 2 certs, wrong principal or client id) | Reply `.../create/rejected`, stage `creation_failed`. Device fails the job. | Job ends `FAILED`. Old cert stays active. |
| 7 | **PCA / IoT issuance fails** (including waiter timeout of 30 attempts) | Caught, `error_msg` set, rejected reply, `creation_failed`. | Same as 6. |
| 8 | **Exception in policy copy or Thing attach (Core)** | **Not caught** in `create_certificate`. The Lambda raises, no reply is published, and the Lambda has `retryAttempts: 0`. | Device waits 30 s (`StateCreatingCertificate.on_timeout`) then fails the job. The already-issued new certificate is not discarded by this code path (**Inference:** it can remain in IoT; whether another process cleans it is Not confirmed). |
| 9 | **Create takes longer than the device's 30 s timer** (PCA can wait up to 30 s) | Device times out and fails the job; the Lambda may keep running. | **Inference:** a certificate could be created after the job is terminal. Not tested in the repo. |
| 10 | **Commit pre-conditions fail** (e.g. device still on old cert so `principal != newCertificateId`) | `.../commit/rejected`, stage `commit_failed`. Device fails the job, rolls back, restarts. | Terminal sees `FAILED` at `created` → deletes **new** cert. |
| 11 | **Device never reconnects / commit times out** | Device `StateCommittingCertificate.on_timeout` rolls back and stops. If nothing sent, the job reaches `TIMED_OUT` with `created`. | Terminal deletes the **new** cert; SNS "Rotation cancelled". |
| 12 | **Timeout after commit** | Cloud cannot know which cert the device uses. | **Both certs kept**, SNS asks for manual cleanup, stage `failed`. |
| 13 | **SUCCEEDED without `committed`** | No deletion. SNS and stage `partial_success`. The code has a `# TODO - Not sure which action to take`. | Manual. |
| 14 | **`delete_certificate` sees invalid Thing state** | Prints a message and does nothing. For `SUCCEEDED` the handler **still** calls `rotation_success()` afterwards. | Old cert could remain while DDB says success (**Inference** from control flow). |
| 15 | **DynamoDB rotation update fails** | `RotationRegDatabaseHelper.update` catches the exception, logs a warning, returns `None`. Rotation continues. | History may be incomplete. Also `rotation_success` stops before updating the device registry when the update returned nothing. |
| 16 | **Duplicate / replayed create or commit message** | Create requires progress exactly `started` and exactly 1 certificate; a replay after `created` fails these checks. Commit requires progress `created` and 2 certs. | Rejected. (The reply is then also `rejected`, so a retry by the device after a lost reply is not supported by the backend.) |
| 17 | **Device loses power during swap** | Device-side backups plus `backup_exists()` at start. `start()` rolls back if subscriptions fail with a backup. `StateGettingJob` handles `IN_PROGRESS` + backup → commit, or `IN_PROGRESS` + no backup → fail job. | Device-side logic. |
| 18 | **Device reports `REJECTED` job status** | Terminal rule matches it, but the handler has no branch. | Not confirmed. |

**Retries in the backend (Confirmed):** the only built-in retry is `_db_query` in RotationTrigger (one retry on a fresh RDS connection, **Gen2 path only**). All Lambdas are created with `retryAttempts: 0` and `maxEventAge: 60 s`. There is **no dead-letter queue** or destination configured in the stack. Retry of a whole rotation relies on the job being recreated by the next audit.

---

## 8. Security and reliability

### Security controls (Confirmed)

| Area | What the code does |
|---|---|
| **Device identity** | Rule SQL injects `clientid()` and `principal()` from the real MQTT connection. Lambdas require `clientId == thingName` and that the principal is attached to the Thing. |
| **Binding the request to the job** | Create and Commit re-read the job execution for **that Thing** and check status, document (`classify_job_document`), `request_matches_job` and exact `statusDetails`. |
| **Proof of new cert** | Commit requires `principal == newCertificateId` for Core. |
| **Exact principal counts** | Create: 1 certificate. Commit and cleanup: 2 certificates. Anything else is refused. |
| **Policy parity** | New cert gets only the old cert's policies (`list_principal_policies` → `attach_policy`). |
| **Private key** | Never sent to the cloud. Only the CSR. |
| **Cross-account access** | `sts:AssumeRole` on the manufacturing role (with `ExternalId`). Lambdas' own role has only `sts:AssumeRole` on that single role ARN for this purpose. PCA permissions live on the assumed role. |
| **Least privilege IAM** | Dedicated inline policies per Lambda. Publish is limited to the exact `create/accepted`, `create/rejected`, `commit/accepted`, `commit/rejected` topics. The Terminal Lambda alone may publish to the notification topic. |
| **Rule → Lambda** | Lambda permission scoped to `iot.amazonaws.com` with `aws:SourceArn` = the rule and `aws:SourceAccount`. |
| **SNS encryption** | Both topics use `alias/aws/sns` as `masterKey`. |
| **Secrets** | Core path has none in code. (RDS secret is in Secrets Manager, Gen2 only.) Role ARNs and ids sit in `lib/config/<env>.json`. |
| **Static analysis** | `cdk-nag` (`NagSuppressions`) is used with documented suppressions. |
| **Input validation** | `rotation_contract.py` parses and validates job and request shapes (`parse_job_document`, `equipment_identification`). |

### Reliability protections

- **Idempotent job ids** and `describe_job` check prevent duplicate jobs for the same expiring certificate.
- **Checkpointing in IoT Jobs `statusDetails`** lets each Lambda be stateless.
- **Two-phase rotation** (create, then commit after reconnecting) so a bad new certificate cannot strand a device.
- **Fail-safe skips** in `_existing_job_disposition` prefer "do nothing" over duplicates.
- **Rollout config** (100 per minute) and optional **`MAX_THINGS_PER_RUN`** limit blast radius.
- **Fail-safe on SUCCEEDED**: old cert is deleted only when progress is `committed` and exactly two certs exist.

### Gaps (do not claim these as protections)

- No DLQ, no Lambda retries, no alarms (see Section 9).
- PCA `IdempotencyToken` is a **fresh random UUID per call**, so it does not de-duplicate across separate invocations.
- `PCA_CA_ARN`, `PCA_SIGNING_ALGORITHM`, `PCA_VALIDITY_IN_DAYS` are read from env; if missing, `create_pca_certificate` returns an error string.
- The device-side IoT policy (what a device may publish/subscribe) is Not confirmed from the provided code. Only the Greengrass IPC access control in `recipe.yaml` is visible.
- `rotation_trigger.py` logs RDS query parameters and connection metadata (Gen2 path). The password is not logged.

---

## 9. Observability and testing

### Logs (Confirmed)
Every Lambda uses `print()` and so writes to CloudWatch Logs. Log groups are `/aws/lambda/<stack><Name>`, the role may create the group and streams (see `createLambdaBasicRole`). Useful prefixes:

| Lambda | Prefixes |
|---|---|
| RotationTrigger | `[rotation_trigger]`, `[trigger][...]`, `[WARN]`, `[ERROR]` |
| Create | `[create_certificate] request:` and `response:` (full payload, including the certificate PEMs) |
| Commit | `[commit_certificate] request:` / `response:` |
| Terminal | `[job_execution_terminal] request:` / `response:` |
| Rotation DynamoDB | `[DDB] Updating rotation <id>/<jobId>: {...}` |

> Note the Create Lambda logs the `csr` request and the response payload. These are public material (CSR and certificates), not private keys.

### Notifications
`send_notification()` publishes to the `<stack>Notification` SNS topic with subject `AWS Labs Certificate Rotator Notification`. Sent on: FAILED, TIMED_OUT (all variants), and `SUCCEEDED` with contradicting progress. **Not sent on a clean success.** Whether any email/chat subscription exists on this topic: Not confirmed from the provided code (no subscription is added to it in the stack).

### Metrics, traces, alarms
No custom metrics, X-Ray tracing, or CloudWatch alarms are defined in the provided code. Operators must rely on logs, the SNS alerts, IoT Jobs console, and the `iot2_rotation_registry` table.

### Tests (Confirmed)

| Layer | Files | What they cover for Core |
|---|---|---|
| Lambda unit tests (pytest) | `tests/backend/test_lambda_create_certificate.py` | Success via AWS IoT and via PCA; failure on IoT/PCA error; wrong status; wrong document; extra status details; 0, 2 or non-cert principals; wrong principal; wrong client id. |
| | `tests/backend/test_lambda_commit_certificate.py` | Success; missing execution; wrong status/document/progress; extra key; missing `newCertificateId`; principal count and type; wrong principal/client. |
| | `tests/backend/test_lambda_job_execution_terminal.py` | SUCCEEDED deletes active/inactive old cert; invalid principals; failed after create/commit; timed out before create / after create / after commit; invalid status. |
| | `tests/backend/test_lambda_gen2_certificate_rotation.py` | Gen2 only (contrasts with Core). |
| CDK tests (Jest) | `backend/test/certificate-rotator.test.ts` | Resource counts (5 Lambdas, 3 topic rules, 1 job template, 2 SNS topics), env vars, rule SQL, etc. |
| Integration (Robot) | `robot/suites/2-rotation-aws-private-ca.robot`, `3-rotation-aws-iot-ca.robot`, `4-rotation-failures.robot` | End-to-end rotation with PCA (6 signing algorithms) and AWS IoT CA; create times out; reconnect fails (new certs deactivated) and rolls back; commit times out and rolls back. |
| Device unit tests | `tests/artifacts/test_state_*.py`, `test_pki_*.py` | Edge state machine and PKI. |

### Gaps visible from the code
- **No tests for `rotation_trigger.py`** (no file in `tests/backend` references it). This includes disposition logic, job-id building, and the Core/Gen2 template choice.
- **No test asserts the Root CA key name** (`AWSRootCA` vs `awsRootPem`). The create test only checks the cloud side, the edge test uses `awsRootPem` on its own.
- No test for an exception in `attach_policy` / `attach_thing_principal` on the Core path.
- No test for `RotationService` DynamoDB behaviour (`rotation_success` with no device record).

### Suggested test cases to add
1. Trigger: duplicate audit message for the same cert (expect `skip`).
2. Trigger: terminal-failed prior job (expect delete then recreate on next call).
3. Create: `attach_policy` raises (expect rejected reply and discard of the new cert).
4. Create: PCA waiter exceeds 30 attempts.
5. Terminal: `SUCCEEDED` with `committed` but a third principal on the Thing.
6. Contract test: Create's accepted payload keys match what the edge parser reads.

---

## 10. Important design decisions and trade-offs

| Decision | Why (Confirmed vs Inference) | Trade-off / alternative |
|---|---|---|
| **Audit → SNS → Lambda** | **Confirmed** by the module docstring: Device Defender audits can only notify via SNS. | Extra hop. The audit finds all expiring certs in one run, so one message fans out to many jobs. |
| **IoT Jobs as the control channel** | Inference: gives per-device delivery, offline queueing, status, timeouts and rollout rate for free. | Job lifecycle limits (in-progress timeout 5 min) force the protocol to be short. |
| **Two-phase protocol (create + commit)** | **Confirmed** by the Terminal Lambda comments and tests. Commit proves the new cert can authenticate. | More states and more edge cases (see Section 7). |
| **`statusDetails` as the checkpoint, Lambdas stateless** | Inference. | `statusDetails` is replaced on update (the code comments say so for Gen2). Anyone who updates without the keys erases the checkpoint. |
| **Trust `clientid()` / `principal()` from the rule** | **Confirmed** by the comment in `valid_client`. | Requires correct rule SQL. |
| **Keep old certificate until success** | **Confirmed** by the comments in the Terminal Lambda. | Two certificates exist for a while. Manual cleanup on post-commit timeouts. |
| **Private CA (PCA) as issuer, IoT CA as fallback** | **Confirmed**: `PCA_CA_ARN` empty means IoT. Inference: devices must chain to the manufacturer's CA. | PCA issuance is async (up to 30 s polling) inside a 60 s Lambda and a 30 s device timer. |
| **Do not return old CA chain** | **Confirmed** by the comment: new cert is signed by the same CA, so the device's chain still validates. | If the issuing CA changes, the device will not get a new chain from the old-chain parameter (unused). |
| **Cross-account role for registry and PCA** | **Confirmed**. Inference: manufacturing data is isolated in another account. | Extra STS call on each invocation (`RotationService.__init__`). |
| **Deterministic job id per `(thing, cert)`** | **Confirmed** by comments. | Retry only happens on the next audit, not immediately. |
| **`retryAttempts: 0` on Lambdas** | Inference: avoids duplicate certificate issuance. | A transient AWS error aborts the step. The device times out and the job fails. |
| **History in DynamoDB, best-effort writes** | **Confirmed** (update swallows exceptions). | History can be incomplete. Rotation continues. |
| **Core vs Gen2 in one set of Lambdas** | **Confirmed**: `rotation_contract.classify_job_document`. | More branching and shared state. |

**A question an interviewer might ask:** why use a CSR instead of letting the cloud create the key pair (for example `CreateKeysAndCertificate`)? Answer: with a CSR the private key never leaves the device (see Q9 in Section 12). That the project chose CSR for this reason is an Inference; the code only shows that the CSR path is used.

---

## 11. Code map

| File | Function / config | Responsibility |
|---|---|---|
| `backend/lib/certificate-rotator-stack.ts` | `CertificateRotatorStack` constructor | Wires everything together. |
| | `createJobTemplate()` | Job template, rollout, 5 min timeout. |
| | `createRule()` + SQL strings | The 3 IoT Rules and Lambda permissions. |
| | `createRotationTrigger()` | Audit SNS topic, trigger Lambda, env vars, subscription. |
| | `rotationTriggerLambdaPolicy()` | IAM for the trigger. |
| | `createCertificateLambdaPolicy()`, `commitCertificateLambdaPolicy()`, `jobExecutionTerminalLambdaPolicy()` | Least-privilege IAM. |
| | `createJobExecutionEventsCustomResource()` | Enables `JOB_EXECUTION` events. |
| | `createLambda()` | Python 3.12, `retryAttempts: 0`, `maxEventAge: 60 s`, timeouts 60/10/30/60 s. |
| `backend/lib/config/<env>.json` | Per-environment settings | PCA, tables, roles, region. |
| `backend/lambda/rotation_trigger/rotation_trigger.py` | `handler` | Orchestrates audit → job. |
| | `_task_id_from_sns`, `_iter_audit_findings` | Read audit. |
| | `_certificate_id_from_finding`, `_thing_for_certificate`, `_certificate_arn` | Certificate → Thing. |
| | `_device_type_for_thing`, `_get_registry_table` | Registry lookup (cross-account except dev). |
| | `_template_for_device_type` | `nga` → Core template. |
| | `_existing_job_disposition`, `_create_rotation_job`, `_thing_arn` | Dedup/retry and `create_job`. |
| `backend/lambda/create_certificate/create_certificate.py` | `handler`, `valid_job_execution`, `valid_thing_principals`, `valid_client` | Validate the request. |
| | `create_certificate`, `create_pca_certificate`, `create_iot_certificate` | Issue, attach, checkpoint. |
| | `get_aws_root_ca`, `publish_reply` | Root CA from S3, reply over MQTT. |
| `backend/lambda/commit_certificate/commit_certificate.py` | `handler`, `valid_job_execution`, `valid_thing_principals`, `valid_client` | Verify new cert in use. |
| `backend/lambda/job_execution_terminal/job_execution_terminal.py` | `handler`, `valid_job`, `get_rotation_progress`, `delete_certificate`, `send_notification` | Terminal clean-up and alerts. |
| `backend/lambda/lib/rotation_contract.py` | `classify_job_document`, `request_matches_job`, `status_matches_job`, `response_equipment` | Core vs Gen2 contract. |
| `backend/lambda/lib/manufacture_utils.py` | `EnviromentHelper`, `RotationService`, `RotationRegDatabaseHelper`, `DeviceRegDatabaseHelper` | Role assumption and DynamoDB writes. |
| `artifacts/state_machine.py` | `StateMachine` | Device state machine, 30 s timers, subscriptions. |
| `artifacts/state_getting_job.py`, `state_idle.py`, `state_updating_job.py`, `state_creating_certificate.py`, `state_committing_certificate.py` | State classes | Device protocol steps. |
| `artifacts/pki_file.py`, `pki_hsm.py`, `pki.py` | `create_csr`, `rotate`, `rollback`, `backup_exists` | Certificate and key handling. |
| `recipe.yaml` | Greengrass component recipe | IPC topic permissions, restart on exit code 0. |
| `tests/backend/*.py`, `backend/test/certificate-rotator.test.ts`, `robot/suites/*.robot` | Tests | See Section 9. |

---

## 12. Interview questions and answers

> Where an answer needs details about *your* role, replace the placeholder. Do not claim work you did not do.

### Q1. Walk me through the flow.
**Say:** Use the Section 2 explanation.
**Details to mention:** Device Defender → SNS → RotationTrigger → IoT Job → device state machine → create Lambda → restart and reconnect → commit Lambda → job SUCCEEDED → terminal Lambda cleanup.
**Likely follow-ups:** Who calls whom? Which parts are synchronous? (All Lambdas are invoked asynchronously by IoT Rules/SNS; the MQTT reply is a separate publish.)

### Q2. Why two phases (create and commit)?
**Say:** "Issuing a certificate does not prove the device can use it. The device could swap and then fail to connect. So the cloud first attaches the new cert alongside the old one. Only after the device reconnects with the new cert and sends a commit does the cloud mark it committed. Commit checks `principal == newCertificateId`, so it proves the new cert authenticated over mTLS."
**Follow-ups:** What if the device never commits? (Job times out, new cert deleted, old stays.) What if the timeout happens after commit? (Both certs kept, SNS, manual.)

### Q3. How do you make sure a device cannot ask for a certificate for another device?
**Say:** "IoT rules add `clientid()`, `principal()` and `topic(3)` from the authenticated connection. The Lambda requires `clientId == thingName`, that the principal is the Thing's only attached certificate, and that the job execution for that Thing is `IN_PROGRESS` with the right document and checkpoint."
**Mention:** The payload only supplies `jobId` and `csr`.
**Warning:** The device IoT policy that restricts which topics a device can publish to is Not confirmed from the provided code.

### Q4. How do you avoid duplicate jobs?
**Say:** "The job id is `cert-rotation-core-<thing>-<first 12 chars of cert id>`. Before creating, the trigger calls `describe_job`. If a job exists and is queued, in progress or succeeded, we skip. If it ended in failure, we delete it and recreate it on the next run. A new rotation cycle has a new expiring cert, so a new id."
**Follow-up:** Why not recreate immediately? (Code returns False after delete; Inference: delete is asynchronous so the same id cannot be reused right away. The code comment says "async".)

### Q5. What happens when something fails mid-way?
**Say:** Use the table in Section 7. Key points: before create, nothing changes. After create, the new cert exists on the Thing, so FAILED/TIMED_OUT at `created` deletes it. After commit and timeout, the cloud cannot know, so it keeps both and alerts.
**Follow-up:** What is not handled? (Core path exception in attach, no DLQ, no alarms, REJECTED ignored.)

### Q6. Why use `statusDetails` as state instead of a database?
**Say:** "The job execution is already per device and per rotation, and IoT enforces it. The Lambdas become stateless. DynamoDB is used for history, not control flow. The downside: a status update that omits the keys replaces them. That is why the Gen2 path restores state from DynamoDB (`recover_equipment_state`)."

### Q7. How is Core different from Gen2?
**Say:** Core connects directly; the job targets the Core Thing itself; the job document comes from the template; issuance may use IoT CA or PCA; 2 certificates are on the Core Thing during rotation. Gen2 sits behind a Core, the job is built inline, PCA is required, the new cert is attached to the Gen2 Thing, and validation needs RDS. `rotation_contract.classify_job_document` decides which.

### Q8. Which AWS services are involved and why?
IoT Core (rules, jobs, certificates), IoT Device Defender, SNS, Lambda, DynamoDB, ACM Private CA, STS (cross-account), S3 (root CA), CloudWatch Logs. RDS and Secrets Manager only for Gen2.

### Q9. Security: where is the private key?
**Say:** "On the device. The cloud only gets a CSR." **Mention:** with an HSM the device keeps the same private key and only replaces the certificate. With the file-based PKI a new key is generated per rotation (`PKIFile.create_csr`).

### Q10. Scalability?
**Say:** "Job template rollout is capped at 100 per minute (exponential, factor 1.2). The trigger has an optional `MAX_THINGS_PER_RUN`. Lambdas are stateless, so they scale with MQTT volume."
**Honest caveats:** the trigger processes things sequentially in one 60 s Lambda and issues several IoT API calls per Thing (describe, list, describe_job, create_job). Large fleets may exceed 60 s. **Inference**; no load test is in the repo. Each Lambda also does an STS `assume_role` on each invocation.

### Q11. What would you improve?
Good, code-backed candidates:
1. Add discard of the new certificate on Core attach failure (Gen2 already does).
2. Fix the Root CA key mismatch.
3. Add a DLQ or alarm and unit tests for the trigger.
4. Handle `REJECTED` in the terminal Lambda.
5. Make `rotation_success` set the record to `success` before it depends on the registry record.

### Q12. Testing strategy?
Unit tests with mocked boto3 for each Lambda; CDK assertion tests for infrastructure; Robot tests for end-to-end on real devices including failure injection (disable create, disable commit, deactivate new certs). See Section 9.

### Q13. What was your contribution?
**[add your exact contribution]**. Do not state which files you wrote unless you did. Things you could honestly say you understand: the protocol, the checkpoint model, the failure matrix.

### Q14. Why is `retryAttempts` zero? What are the risks?
**Say:** "Re-running create would try to issue a second certificate. A new random PCA idempotency token would not stop it. So retries are avoided and the device timer plus the next audit act as the retry." The reasoning is **Inference**; the code only shows `retryAttempts: 0`.

**Warnings:** Questions about volumes, SLAs, number of devices, incident history, and how the audit schedule is set need details you have not provided.

---

## 13. Complete revision kit

### A. One-page flow recap

1. **Audit** → Device Defender runs `DEVICE_CERTIFICATE_EXPIRING_CHECK`, publishes `{taskId}` to the audit SNS topic.
2. **`RotationTrigger.handler`** → `list_audit_findings` → `deviceCertificateId` → `list_principal_things` → `device_type == 'nga'` → `create_job(jobTemplateArn)` with id `cert-rotation-core-<thing>-<cert12>`.
3. **Device state machine** → `notify-next` → job `IN_PROGRESS {certificateRotationProgress: started}` → CSR → MQTT `certificate/create {jobId, csr}`.
4. **`CreateCertificate.handler`** → checks (job `started`, one old cert, `principal`, `clientId`) → PCA/IoT issue → copy policies → attach new cert (Thing has 2) → `statusDetails {created, newCertificateId}` → reply `create/accepted {certificatePem, caChainPem, AWSRootCA}`.
5. **Device** → backup, swap cert, exit code 0 → Greengrass restart → reconnect with new cert → MQTT `certificate/commit {jobId}`.
6. **`CommitCertificate.handler`** → checks (progress `created`, 2 certs, `principal == newCertificateId`) → `statusDetails {committed}` → reply `commit/accepted`.
7. **Device** → delete backup → job `SUCCEEDED`.
8. **`JobExecutionTerminal.handler`** → progress `committed` → `delete_certificate(OLD)` → `rotation_success()` → rotation record `success`, device registry updated.

### B. Visual maps

#### Mind map

```mermaid
mindmap
  root((NGA Core rotation))
    Trigger
      Device Defender audit
      SNS audit topic
      RotationTrigger
      device_type nga
    Control channel
      IoT Job template
      ROTATE_CERTIFICATE
      statusDetails checkpoint
      5 min timeout
    Create
      CreateCertificate Lambda
      Private CA or IoT CA
      copy policies
      Thing has 2 certs
    Commit
      CommitCertificate Lambda
      principal equals newCertificateId
    Cleanup
      JobExecutionTerminal
      delete old or new cert
      SNS Notification
    Data
      iot2_rotation_registry
      iot2_global_device_registry
```

#### End-to-end flowchart

```mermaid
flowchart TD
    A["Audit finding"] --> B["RotationTrigger<br/>create_job"]
    B --> C["Device: started"]
    C --> D["Create Lambda<br/>progress = created"]
    D -->|"rejected / timeout"| X["FAILED or TIMED_OUT<br/>new cert deleted"]
    D --> E["Device swaps cert, restarts"]
    E --> F["Commit Lambda<br/>progress = committed"]
    F -->|"rejected"| X
    F --> G["Device: SUCCEEDED"]
    F -->|"timeout"| H["Keep both certs<br/>SNS, manual"]
    G --> I["Terminal Lambda<br/>delete old cert,<br/>stage success"]
```

State changes: see the state diagrams in Section 6.

### C. Key components and data

| Component | One-line job |
|---|---|
| `RotationTrigger` | Audit → job |
| `CreateCertificate` | Validate, issue, attach, checkpoint `created` |
| `CommitCertificate` | Prove new cert, checkpoint `committed` |
| `JobExecutionTerminal` | Cleanup + alert + DB finalise |
| `rotation_contract` | Core vs Gen2 classification |
| `manufacture_utils` | Assume role + DynamoDB |
| Device state machine | CSR, swap, restart, commit, rollback |

**Remember these values**

| Item | Value |
|---|---|
| Job document | `{"operation":"ROTATE_CERTIFICATE"}` |
| Job id | `cert-rotation-core-<thing>-<first 12 of cert id>` (max 64 chars) |
| Checkpoints | `started` → `created` → `committed` |
| Rotation record key | `id` + `rotationJobId` |
| Rotation stages | `created`, `creation_failed`, `committed`, `commit_failed`, `success`, `partial_success`, `failed` |
| Topic base | `awslabs/things/<thing>/certificate/{create,commit}` + `/accepted` or `/rejected` |
| Rule-added fields | `thingName`, `topic`, `clientId`, `principal` |
| Timeouts | Job in-progress 5 min. Device state timer 30 s. Lambdas: Create 60 s, Commit 10 s, Terminal 30 s, Trigger 60 s. |
| Principal counts | Create: 1. Commit and delete: 2. |

### D. Failure and recovery recap

| Failure | Code behaviour | Recovery |
|---|---|---|
| Create rejected / issuance error | `creation_failed`, rejected reply, device fails job | Old cert kept |
| Create Lambda crashes after issuing (Core) | No reply, no discard | Device times out (30 s). New cert cleanup **not confirmed** |
| Commit rejected | `commit_failed`, device rolls back | Terminal deletes new cert |
| Timeout before commit | Terminal deletes new cert if `created` | Old cert kept |
| Timeout after commit | Both kept, SNS | **Manual** |
| SUCCEEDED without `committed` | No delete, `partial_success`, SNS | **TODO in code** |
| Old job failed | Delete job, recreate next audit | Next audit |

### E. Five facts to remember

1. **`statusDetails.certificateRotationProgress`** (`started → created → committed`) is the protocol's state. The Lambdas hold none.
2. **Commit proves the new cert**: `event.principal == statusDetails.newCertificateId`.
3. **Thing certificate counts are exact**: 1 at create, 2 at commit and cleanup.
4. **Core job = template, Gen2 job = inline document.** `device_type == 'nga'` chooses Core.
5. **Known defect:** backend sends `AWSRootCA`, device reads `awsRootPem`, so the Root CA is never updated on the device from this message.

### F. Active-recall quiz

1. What starts the flow, and why SNS in the middle?
2. How is the job id built, and why?
3. List the three checkpoint values and which component writes each.
4. Which exact condition does the Commit Lambda use to prove the new certificate works?
5. How many certificates does the Thing have at create time, at commit time, and after success?
6. What does the Terminal Lambda do for `TIMED_OUT` after `committed`, and why?
7. Which fields are added by the IoT Rule and why can they be trusted?
8. Name two gaps visible in the current code.

#### Check your answers

1. A Device Defender audit with `DEVICE_CERTIFICATE_EXPIRING_CHECK`. Audits can only notify via SNS, so the trigger Lambda subscribes to an SNS topic.
2. `cert-rotation-core-<thing>-<first 12 chars of cert id>`, cut to 64 characters. Unique per rotation cycle, stable within one cycle for duplicate protection.
3. `started` (device), `created` (CreateCertificate), `committed` (CommitCertificate).
4. `event.principal == job_execution.statusDetails.newCertificateId`, plus `clientId == thingName`, plus exactly 2 certificates on the Thing.
5. Create: 1 (old). Commit: 2 (old + new). After success: 1 (new).
6. Keeps both certificates, sends SNS, marks `failed`. The cloud cannot know which certificate the device is using.
7. `thingName` (topic segment 3), `topic`, `clientId` (`clientid()`), `principal` (`principal()`). They come from the authenticated MQTT connection, not from the device JSON.
8. Any two: no tests for `rotation_trigger`; Root CA key mismatch; Core attach failure has no discard; no DLQ/alarms; `REJECTED` ignored; `partial_success` has a TODO.

### G. Interview refresh

**30 seconds.** "Device Defender flags expiring certificates and notifies SNS. A trigger Lambda creates an IoT Job for each NGA Core device. The device sends a CSR, a Lambda issues a new cert from Private CA and attaches it next to the old one. The device swaps, restarts, reconnects with the new cert and sends a commit. A second Lambda verifies the connection used the new cert. When the job succeeds, a third Lambda deletes the old cert. Failures roll back to the old cert."

**1 minute.** Add: job state kept in `statusDetails` (`started/created/committed`); identity from rule-injected `clientid()` and `principal()`; exact certificate counts; policies copied to the new cert; DynamoDB history and registry update; SNS for failures; both certs retained when timeout happens after commit.

**Follow-ups**
1. *Why not rotate in one step?* No proof the new cert works; two phases give safe rollback.
2. *What if the device is offline?* IoT Jobs keeps it `QUEUED`; if it ends failed, the next audit deletes and recreates the job. Template in-progress timeout is 5 min.
3. *What are the weak spots?* Core attach failure leaves no cleanup, no DLQ/alarms, no trigger tests, Root CA key mismatch.

---

## 14. Accuracy and open questions

| # | Item | Status | What is needed to confirm |
|---|---|---|---|
| 1 | **Root CA key mismatch:** backend `reply["AWSRootCA"]` (`create_certificate.py`) vs device `message.get('awsRootPem')` (`state_creating_certificate.py`). | **Confirmed from code** that names differ. Whether another component updates the root CA is Not confirmed. | Test on a device, or check the intended contract with the firmware team. |
| 2 | Audit schedule and "expires within N days" window | Not confirmed from the provided code | AWS account audit configuration (`UpdateAccountAuditConfiguration`, scheduled audit). |
| 3 | Any subscribers on the `<stack>Notification` topic | Not confirmed (no subscription in the stack) | AWS console / other stacks. |
| 4 | Device IoT policy (allowed topics for the device) | Not confirmed | Policy attached to NGA Core certificates. |
| 5 | Whether `update_job_execution` without `statusDetails` keeps the old ones (affects Core `FAILED` handling after `fail_the_job()`) | Not confirmed from the provided code. The device sends `{'status': 'FAILED'}` only. The IoT Jobs API documentation should be checked. | AWS IoT Jobs API reference or a device test. |
| 6 | Cleanup of a new Core certificate when `attach_policy` / `attach_thing_principal` fail | No cleanup in Core code. | Decide and add (as Gen2 does), or confirm an external cleanup. |
| 7 | `_thing_for_certificate` docstring says it resolves the Thing from the registry (scan on `certificate_id`). The code uses IoT `list_principal_things`. The IAM comment in the stack also mentions `Scan`. | Docs and comments are stale. Code is authoritative. | Update comments. |
| 8 | `rotation_trigger.py` has uncommitted changes in the working tree (staged diff removes the `_current_state_equipment_record` call from the Gen2 validation; the latest-audit fallback is commented out). | Observed in `git diff HEAD`. | Confirm with the owner before the document is treated as release-accurate. |
| 9 | Behaviour of `REJECTED` job executions | The rule passes them; no handler branch. Intended? Not confirmed. | Product decision. |
| 10 | `rotation_success` when the device registry has no record | Returns without setting `success`. Intent unknown. | Owner. |
| 11 | Scale numbers (fleet size, audit frequency, Lambda concurrency) | Not confirmed from the provided code | Operational data. |
| 12 | aarch64 manifest of `recipe.yaml` | Not read in detail. The amd64 manifest is described. | Read the aarch64 section. |
| 13 | Your own contribution | **[add your exact contribution]** | You. |
| 14 | `prod.json`, `stage.json`, `test.json`, `dev-integration.json` | Not inspected. Only `dev.json` values are described. | Read those files. |

**Corrected misconceptions**
- "The private key is rotated on every rotation": **only for file-based PKI.** The HSM path reuses the key (`pki_hsm.py` builds the CSR from the existing public key).
- "A Lambda return value reaches the device": **no.** The Lambda publishes `accepted` or `rejected` itself (`publish_reply`).
- "The old certificate id is stored in `statusDetails`": **not any more.** It is derived as the principal that is not `newCertificateId`.
- "The trigger falls back to the latest audit when SNS has no task id": **not in the current code** (the call is commented out).
