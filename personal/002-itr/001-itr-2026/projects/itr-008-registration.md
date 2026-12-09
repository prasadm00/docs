# NGA Manufacturing APIs: Register and Certificate

Complete study guide for:

- `POST {baseUrl}/manufacturing/v1/register`
- `POST {baseUrl}/manufacturing/v1/certificate` (optional query `?ct=rsa|ec|all`)

Everything here was read from the source code (handlers, services, utils, `serverless.yml`, `config/*`, `postman/schemas/index.yaml`). Where the code and the OpenAPI spec disagree, this document says so (see [Section 13](#13-code-observations-and-gaps-know-these-before-an-interview)).

---

## Table of contents

0. [How to use this guide (memory method)](#0-how-to-use-this-guide-memory-method)
1. [The pitch: 30 seconds, 2 minutes](#1-the-pitch-30-seconds-2-minutes)
2. [Big picture and analogy](#2-big-picture-and-analogy)
3. [Architecture and components](#3-architecture-and-components)
4. [Data model (DynamoDB)](#4-data-model-dynamodb)
5. [Configuration model (SSM)](#5-configuration-model-ssm)
6. [Cross-cutting building blocks](#6-cross-cutting-building-blocks)
7. [PKI in 5 minutes (needed for the Certificate API)](#7-pki-in-5-minutes-needed-for-the-certificate-api)
8. [API 1: Register, in depth](#8-api-1-register-in-depth)
9. [API 2: Certificate, in depth](#9-api-2-certificate-in-depth)
10. [END-TO-END FLOW: start to finish](#10-end-to-end-flow-start-to-finish)
11. [Security deep dive](#11-security-deep-dive)
12. [Error code cheat sheet](#12-error-code-cheat-sheet)
13. [Code observations and gaps](#13-code-observations-and-gaps-know-these-before-an-interview)
14. [Interview Q&A](#14-interview-qa)
15. [Memory aids: cheat sheet, flash cards, self-test](#15-memory-aids-cheat-sheet-flash-cards-self-test)
16. [Glossary](#16-glossary)
17. [Where things live in the code](#17-where-things-live-in-the-code)

---

## 0. How to use this guide (memory method)

Use this order. Each step is a proven learning technique.

| Step | Technique | What to do |
|---|---|---|
| 1 | **Big picture first** | Read Sections 1 and 2 only. Stop. Explain them out loud in your own words. |
| 2 | **Chunking** | Register has **11 gates**. Certificate has **6 phases**. Never memorize 40 steps. Memorize 11 and 6. |
| 3 | **Analogy** | Register = "birth registration". Certificate = "passport issuance". Keep this picture in your head all the time. |
| 4 | **Diagram, then redraw** | Read each Mermaid diagram. Then close the doc and redraw it on paper. |
| 5 | **Why before what** | For every step, learn the *reason* it exists. If you know why, you can rebuild the order. |
| 6 | **Active recall** | Use the self-test in Section 15. Answer before you look. |
| 7 | **Teach it** | Explain to a colleague (or a rubber duck) using only the pitch in Section 1. |
| 8 | **Spaced repetition** | Re-read the one-page cheat sheet (Section 15.1) after 1 day, 3 days, 7 days. |

**The one sentence to remember everything else:**

> *Register writes the device into a global ledger. Certificate proves the device owns its key, mints a certificate for it from a private CA, installs it in the right AWS account, and hands back everything the device needs to connect to AWS IoT.*

---

## 1. The pitch: 30 seconds, 2 minutes

### 30 seconds

"At the factory, every NGA device (pool controllers and related products) gets a serial number (`deviceId`) and a secret `internalKey`. Our serverless API has two endpoints. **Register** validates those and stores the device in a global DynamoDB registry with its target environment and region. **Certificate** takes the device's CSR, checks it, asks AWS Private CA to issue an X.509 certificate, registers that certificate in the correct AWS IoT account by assuming a cross-account role, attaches the IoT policy and thing, and returns the certificate, chain, root CA and MQTT endpoints. After that the device connects to AWS IoT with mutual TLS."

### 2 minutes (add these points)

- Runs on **API Gateway + Lambda (Node.js 20, TypeScript)**, deployed with the **Serverless Framework** and GitHub Actions.
- **Config-driven**: device types, validation patterns, IoT policies, CA ARNs, IP allow-list switches live in **SSM Parameter Store**, not in code. Adding a device type is a config change.
- **Security layers**: API key + usage plan throttling, optional IP allow-list per device type, JSON schema validation, null-character sanitization, CSR signature verification (proof of possession), a cross-account role (no long-lived keys), private CA, per-device-type IoT policies, SSM extension for secrets/config.
- **Idempotent certificate API**: same CSR plus already delivered means the API returns the stored certificate and issues nothing new.
- **Dual-CA support**: `?ct=rsa|ec|all` lets a device get RSA, EC, or both certificates from the same CSR during a CA migration.

---

## 2. Big picture and analogy

### Analogy: country, birth office, passport office

| Real world | This system |
|---|---|
| A baby is born with a name and a parent-held secret ID | Device is built with `deviceId` and `internalKey` |
| **Birth registration** at the town hall: check the form, check the name is not taken, write it in the national ledger | **Register API**: validate, check uniqueness, write to DynamoDB |
| Ledger entry says which country the person will live in | Record stores `env` and `region` (which AWS account/region) |
| **Passport office**: you bring a photo and sign in front of the clerk to prove you are you | **Certificate API**: device sends a **CSR** signed by its private key (proof of possession) |
| Government authority issues the passport | **AWS Private CA (ACM PCA)** issues the certificate |
| Passport is valid in the destination country, so the office registers you with that country's border system | Certificate is **registered in the target AWS account's IoT Core** via a cross-account role |
| Visa conditions (what you may do) | **IoT policy** attached to the certificate |
| Border system knows your name | **IoT Thing** named `deviceId` with the certificate attached |
| You get passport plus address of border control | Response: certificate, chain, root CA, IoT endpoint |

### System context diagram

```mermaid
flowchart LR
    subgraph Factory["Factory / Manufacturing"]
        MA["Manufacturing App<br/>or Test Station"]
        DEV["Device firmware<br/>(has private key)"]
    end

    subgraph ManAcct["Manufacturing AWS account (API lives here)"]
        APIGW["API Gateway<br/>(API key + usage plan)"]
        L1["Lambda: registerDevice"]
        L2["Lambda: generateCertificate"]
        DDB[("DynamoDB<br/>iot2_global_device_registry")]
        SSM["SSM Parameter Store<br/>(config)"]
        PCA["ACM Private CA<br/>(RSA CA and EC CA)"]
        S3[("S3: AmazonRootCA1.pem")]
    end

    subgraph Target["Target AWS account: dev / test / stage / prod"]
        IOT["AWS IoT Core<br/>Things, Certs, Policies"]
    end

    MA -->|"POST /v1/register"| APIGW
    DEV -->|"POST /v1/certificate (CSR)"| APIGW
    APIGW --> L1
    APIGW --> L2
    L1 --> DDB
    L1 --> SSM
    L2 --> DDB
    L2 --> SSM
    L2 --> PCA
    L2 --> S3
    L2 -->|"STS AssumeRole<br/>cross-account"| IOT
    DEV -.->|"later: MQTT over mutual TLS"| IOT
```

**Read it like this:** two Lambdas share one DynamoDB table and one config store. Only the Certificate Lambda talks to the Private CA and reaches into the target AWS account.

---

## 3. Architecture and components

| Component | What it is | Why it is here |
|---|---|---|
| **API Gateway (REST, EDGE)** | Public entry. `private: true` on each route means an **API key is required** (`X-Api-Key`). Usage plan: **100 req/s rate, 200 burst**. X-Ray tracing on. Custom domain with base path `manufacturing`. | First wall: unknown callers are rejected before Lambda runs (and before you pay for compute). Throttling protects downstream AWS APIs. |
| **Lambda `registerDevice`** | `src/handlers/registrationHandler.registerDevice` | Implements API 1. |
| **Lambda `generateCertificate`** | `src/handlers/certificateHandler.generateCertificate` | Implements API 2. |
| **Lambda settings** | Node.js 20, 256 MB, 30 s timeout, logs kept 30 days | 30 s covers the Private CA issue/get retries (5 × 1.5 s). |
| **SSM Parameter Store + Lambda extension layer** | Config read through the local extension at `http://localhost:2773` using the session token header | Fast, cached, no extra AWS SDK round trip per call. |
| **DynamoDB `iot2_global_device_registry`** | Single global registry table | One source of truth for every device, across environments. |
| **ACM Private CA (us-east-1, manufacturing account)** | Issues device certificates. Two CAs: RSA (old) and EC (new). | Own PKI. Devices trust our chain, not a public CA. |
| **S3** | Holds `AmazonRootCA1.pem` | Returned to the device so it can verify the IoT server. |
| **STS** | `AssumeRole` into the role `platform-nga-certificate-delivery-lambda-cross-account-role` in the target account | Temporary credentials, no static keys, per-environment isolation. |
| **AWS IoT Core (target account)** | Where Thing, certificate and policies are created | The place the device will actually connect. |
| **CI/CD** | GitHub Actions, Serverless v3.38, assumes `devops-github-action-cicd-role` through OIDC; push to `dev` deploys dev, manual dispatch for other stages | No stored cloud keys in CI. |

**Environments** (from `config/environments.json`): `dev` (us-west-2), `dev-integration`, `test`, `stage` (us-east-1), `man` (disabled). `prod` appears in supported lists and CI.

---

## 4. Data model (DynamoDB)

One table, **partition key `id`, sort key `key`**. Three kinds of items share it. This is the single-table-design trick: the same two attributes mean different things per item.

```mermaid
erDiagram
    DEVICE_ITEM {
        string id PK "partition key: deviceId"
        string key "sort key: internalKey"
        string device_type
        string env
        string region
        object meta_data "firmware_version"
        string created_at
        string ble_access_code "optional"
        string csr "added by Certificate API"
        string certificate_id "added by Certificate API"
        string device_certificate "added by Certificate API"
        string certificate_chain "added by Certificate API"
        boolean certs_delivered "added by Certificate API"
        number certificate_issue_count "added by Certificate API"
        string aws_accountId "added by Certificate API"
        string iot_endpoint "added by Certificate API"
        string credentials_endpoint "Greengrass only"
        string iot_role_alias "Greengrass only"
        object certificates "rsa and ec when ct is used"
        string updated_at
    }
    INTERNAL_KEY_ITEM {
        string id PK "partition key: internalKey"
        string key "sort key: deviceId"
        string created_at
    }
    IP_LIST_ITEM {
        string id PK "partition key: deviceType"
        string key "sort key: literal ip_list"
        list ip_addr_list "allowed IPs"
    }
```

| Item | PK (`id`) | SK (`key`) | Written by | Purpose |
|---|---|---|---|---|
| **Device item** | `deviceId` | `internalKey` | Register (then updated by Certificate) | The device record |
| **Reverse item** | `internalKey` | `deviceId` | Register | Lets us ask "is this internalKey already used, and by whom?" with one query |
| **IP list item** | `deviceType` | `"ip_list"` | Manually (README: add your IP in the console) | IP allow-list per device type |

**Why a reverse item?** DynamoDB cannot enforce "this attribute must be unique". Writing a mirrored item `(internalKey → deviceId)` gives a cheap uniqueness lookup by key.

**Two lookups used:**
- `Query id = :deviceId` returns all items for that deviceId (used by Register to check "already registered").
- `GetItem (id, key)` exact pair (used by Certificate: the pair `(deviceId, internalKey)` **is the credential check**).

---

## 5. Configuration model (SSM)

Config is loaded at deploy time from `config/<stage>/config.json` by `config/config-loader.js` and written into SSM. The Lambda reads it at runtime (cached in module memory for warm invocations).

| SSM path | Contents | Read by |
|---|---|---|
| `/platform/iot2/nga-device-registration/config` | API-wide: default environment, supported environments, supported device types, `certificateAuthorities` (rsa and ec), feature flags (field sanitization, transfer), infrastructure (table ARN, root CA bucket/key, domain, SPKI domain), security | `EnvironmentConfigService.getApiConfig()` |
| `/platform/iot2/nga-device-registration/environments` | Per environment: `accountId`, `region`, `crossRoleArn`, `enabled` | `EnvironmentConfigService.getEnvironmentConfig()` |
| `/platform/iot2/nga-device-registration/devices/<deviceType>` | Per device type: `enabled`, `overideDefaultEnviroment`, IoT policies, thingType, Greengrass flag, CA ARN + expiry, validation regexes, IP allow-list flags | `DeviceConfigService.getDeviceConfig(type)` |
| `/platform/iot2/nga-certs-delivery/old-certificate-chain` | Old CA chain PEM | `getOldCertificateChain()` (cached) |

**Example device type config (`nga`, dev):**
- `enabled: true`, `overideDefaultEnviroment: true` (caller may choose `env`)
- `iot.isGreengrassCoreDevice: true`, `greengrassRoleAlias: GreengrassV2TokenExchangeRoleAlias`, policy `NGAGreengrassCoreDeviceIoTPolicy`
- `certificate.authority` = EC CA ARN, `expiration: 3650` days
- `validation.fields.internalKey.pattern = ^[A-Za-z0-9]{1,50}$`
- `validation.fields.deviceId.pattern = ^[a-zA-Z0-9-]+$`
- `ipWhitelist.registration.enabled = false`, `ipWhitelist.certificate.enabled = false`

> Only `nga` is a Greengrass core in the dev config. In dev config only `hpb` has the **registration** IP check turned on.

**Why config instead of code?** New device type = new SSM parameter + redeploy of config. No handler code change. This is the **open/closed** principle applied to configuration.

---

## 6. Cross-cutting building blocks

### 6.1 Error model

Every failure throws `ManufacturerAPIError(message, statusCode, errorType, reason)`. The handler's `catch` turns it into:

```json
{ "error": { "code": "BAD_REQUEST", "message": "Bad request.", "reason": "..." } }
```

- **code** = machine-readable `ErrorType` enum
- **message** = short human text
- **reason** = specific cause

If something unexpected (not a `ManufacturerAPIError`) is thrown:
- Register returns **570** (`INTERNAL_SERVER_ERROR`)
- Certificate returns **500** (`CERTIFICATE_GENERATION_FAILED`)

Services wrap AWS SDK errors into `ManufacturerAPIError` so internal AWS details do not leak as raw SDK errors.

### 6.2 Request validation (Joi)

Defined in `src/configs/request.config.ts`. Schemas use `.unknown(true)` (not strict), so extra fields are **allowed and ignored**.

| Schema | Rules |
|---|---|
| Device type check (register step A) | `deviceType` required, must be in supported list |
| Registration | `deviceId` string required, `internalKey` string required, `deviceType` required and valid, `env` optional and valid, `metadata.firmwareVersion` optional string, `bleAccessCode` optional string |
| Certificate | `deviceId` required, `internalKey` required, `csr` required and **valid base64** |
| `ct` query | required (when present), case-insensitive, one of `rsa`, `ec`, `all` |

### 6.3 Sanitization

`sanitizeObject()` trims string values at configured JSON paths and removes characters matching a regex. Config uses `[\u0000]` (NUL character). Fields: register `/deviceId`, `/internalKey`, `/bleAccessCode`; certificate `/deviceId`, `/internalKey`. Turned on by `requestFieldSanitization.enabled`.

*Why:* NUL characters in strings can break databases, logs and downstream parsers, and are a classic smuggling trick. Strip them before they reach storage.

### 6.4 Caching

Module-level variables (`apiConfigCache`, `environmentCache`, `rootCA`, `oldCertificateChainCache`) survive between **warm** Lambda invocations. First call (cold start) pays the fetch. This is why config changes need a Lambda cold start (or redeploy) to be picked up.

### 6.5 Response headers

Success and error responses carry `Content-Type: application/json` and CORS headers. Allowed origin constant is `https://swagger-open-api.herokuapp.com` (Swagger UI). Devices and factory tools do not use browsers, so CORS is not a security control here.

---

## 7. PKI in 5 minutes (needed for the Certificate API)

**Story:** Alice (the device) wants to prove who she is to a server.

1. Alice creates a **key pair**: a **private key** (never leaves her) and a **public key** (shareable).
2. She builds a **CSR (Certificate Signing Request)**: "Here is my name and my public key, signed with my private key."
3. A **Certificate Authority (CA)** checks the request, then signs a **certificate**: "The CA vouches that this public key belongs to this name."
4. When Alice connects, she presents the certificate and proves she holds the private key (TLS handshake). The server trusts her because it trusts the CA.

```mermaid
flowchart TB
    ROOT["Root CA<br/>(self-signed, trust anchor)"]
    INT["Intermediate / issuing CA<br/>(ACM Private CA)"]
    DEVC["Device certificate<br/>(public key of device)"]
    ROOT -->|signs| INT
    INT -->|signs| DEVC
```

| Term | Plain meaning | In this project |
|---|---|---|
| **Private key** | Secret that never leaves the device | Generated on the device. **The server never sees it.** |
| **CSR** | Signed request containing the public key | Sent as **base64 of the PEM text** in `csr` |
| **Proof of possession** | Signature on the CSR proves the sender holds the private key | `validateCSR` calls `csrObj.verify()` |
| **Certificate** | CA-signed identity for the public key | Issued by ACM PCA |
| **Certificate chain** | Issuing CA (and intermediates) so a verifier can walk up to the root | `certificateChain` in response |
| **Root CA (Amazon Root CA 1)** | What the device uses to verify AWS IoT's server certificate | `awsRootCA`, read from S3 |
| **Mutual TLS (mTLS)** | Both sides present certificates | Device authenticates to IoT with its certificate |
| **RSA vs EC** | Two algorithm families. EC (ECDSA, P-256) gives smaller keys and faster handshakes. | `SHA256WITHRSA` and `SHA256WITHECDSA` |

**How the certificate reaches IoT:** the code calls IoT `registerCertificate` with the device certificate, passes the chain as `caCertificatePem`, and sets `setAsActive: true`. IoT can only validate this if it already trusts the issuing CA in the target account. This API does not register the CA itself, so that is a one-time environment setup prerequisite (not visible in this repo; confirm with the platform team).

---

## 8. API 1: Register, in depth

### 8.1 Purpose in one line
Record a newly manufactured device in the global registry, decide which AWS environment and region it belongs to, and guarantee that its `deviceId` and `internalKey` are unique.

### 8.2 Contract

`POST /manufacturing/v1/register`  | Header: `X-Api-Key: <key>` | `Content-Type: application/json`

```json
{
  "deviceId": "SK5012345678998779",
  "deviceType": "nga",
  "internalKey": "3EZOKLIS61",
  "metadata": { "firmwareVersion": "1.0.0" },
  "env": "dev",
  "bleAccessCode": "optional-string"
}
```

| Field | Required | Meaning |
|---|---|---|
| `deviceId` | yes | Manufacturer serial number. Becomes the IoT **Thing name**. Regex from config (dev: `^[a-zA-Z0-9-]+$`). |
| `deviceType` | yes | One of the supported types (nga, ihd, dct, swcg2, ssp, vsb, he25, orn, N30L, djva, hpb, vrr, cycr, N31L, D51L, T51L in dev config). |
| `internalKey` | yes | Second identifier/secret for the device. Regex from config (dev: `^[A-Za-z0-9]{1,50}$`). Must be globally unique. |
| `metadata.firmwareVersion` | no | Stored as `meta_data.firmware_version`. |
| `env` | no | Target environment. Honoured **only** if the device type config has `overideDefaultEnviroment: true` and the value is supported. |
| `bleAccessCode` | no | Stored as `ble_access_code` if present. |

**Success: `201`**
```json
{ "message": "Device registered successfully." }
```

### 8.3 The 11 gates (memorize this list)

Think of the request as a person walking through 11 security gates. If any gate fails, they are turned away with a specific code. Only the person who passes all gates gets written in the ledger.

> **Mnemonic sentence:** **K**ind **P**eople **T**ake **I**nitiative, **S**hare **S**tories, **E**at **F**resh **U**nique **K**iwi **W**affles
> = **K**ey, **P**arse, **T**ype, **I**P, **S**hape, **S**crub, **E**nv, **F**ormat-of-ID, **U**nique-ID, **U**nique-**K**ey, **W**rite.
> (The two "Unique" gates are deviceId-unique then internalKey-unique.)

| # | Gate | Where | What happens | Why it exists | Fail result |
|---|---|---|---|---|---|
| 1 | **Key** | API Gateway | Requires valid `X-Api-Key`, checks usage plan quota and throttle. Lambda never runs if it fails. | Only known callers; protect backend from floods. | `403 Forbidden` from API Gateway |
| 2 | **Parse** | handler | `JSON.parse(event.body ?? "{}")` | Reject garbage early. | `400 BAD_REQUEST` |
| 3 | **Type** | handler | Joi check that `deviceType` is in the supported list from SSM. Then load that type's config; it must exist and be `enabled`. | Everything after depends on the device type's config (regexes, IP rule, env override). | `400` (not in list) or `478 INVALID_DEVICE_TYPE` (config missing or disabled) |
| 4 | **IP** | `validateSourceIp` | **Only if** `ipWhitelist.registration.enabled` for this type. Takes first IP in `X-Forwarded-For` (fallback `requestContext.identity.sourceIp`), does `GetItem {id: deviceType, key: "ip_list"}`, checks membership in `ip_addr_list`. | Restrict factory-only callers. | `403 FORBIDDEN` (not listed). `500` if the IP cannot be determined or table not configured. |
| 5 | **Shape** | handler | Full Joi schema: `deviceId`, `internalKey`, `deviceType` required; `env`, `metadata`, `bleAccessCode` optional. | Required fields present and right type. | `400 BAD_REQUEST` with the Joi message as `reason` |
| 6 | **Scrub** | `sanitizeObject` | If enabled: trim and remove NUL characters from `/deviceId`, `/internalKey`, `/bleAccessCode`. | Prevent hidden-character tricks and corrupted records. | n/a |
| 7 | **Env** | handler | Decide `env`: use request `env` if allowed (override flag + supported), else `api.defaultEnvironment`. Special case: device type `djva` with `prod` becomes `stage`. Then look up the region from the environments SSM. | Each device belongs to exactly one AWS account/region. | `500 ENV_RESOLVE_FAILED` or `500 INTERNAL_SERVER_CONFIGURATION_ERROR` |
| 8 | **Format-of-ID** | `deviceIdValidation` | If `validation.fields.deviceId.enabled`: missing means 456; regex mismatch means 458. | The `deviceId` becomes an IoT Thing name, which has strict allowed characters. | `456` or `458` |
| 9 | **Unique deviceId** | `queryDeviceRecord` | `Query id = :deviceId`. Any items returned means it is already registered. | No duplicate devices. | `470 DEVICE_ID_ALREADY_REGISTERED` |
| 10 | **Unique internalKey** | `validateInternalKey` | If enabled: empty or regex mismatch means format error; else `Query id = :internalKey`. Found means combination error. | Each secret maps to one device. | `476` format; `480` already used by another deviceId (reason includes that id); `477` combination error without id |
| 11 | **Write** | `saveDeviceRecord` | `BatchWriteItem` of **two** items (device item and reverse item), retry up to 3 times on `UnprocessedItems` with random 0.5 to 2.5 s delay. | Persist the registration. | `500 ADD_DEVICE_ENTRY_TO_DB_FAILED` |

After gate 11: log a business event and return `201`.

### 8.4 Flowchart

```mermaid
flowchart TD
    A(["POST /v1/register"]) --> G1{"1 API key valid<br/>and within quota?"}
    G1 -- no --> E1["403 from API Gateway"]
    G1 -- yes --> G2{"2 Body is valid JSON?"}
    G2 -- no --> E2["400 BAD_REQUEST"]
    G2 -- yes --> G3{"3 deviceType supported<br/>and config enabled?"}
    G3 -- "not in list" --> E3a["400 BAD_REQUEST"]
    G3 -- "config missing or disabled" --> E3b["478 INVALID_DEVICE_TYPE"]
    G3 -- yes --> G4{"4 IP check enabled<br/>for this type?"}
    G4 -- yes --> G4b{"Source IP in<br/>ip_list item?"}
    G4b -- no --> E4["403 FORBIDDEN"]
    G4b -- yes --> G5
    G4 -- no --> G5{"5 Joi schema valid?"}
    G5 -- no --> E5["400 BAD_REQUEST + reason"]
    G5 -- yes --> G6["6 Scrub NUL chars<br/>and trim"]
    G6 --> G7["7 Resolve env and region<br/>(override or default)"]
    G7 -- "cannot resolve" --> E7["500"]
    G7 --> G8{"8 deviceId matches<br/>regex?"}
    G8 -- "missing" --> E8a["456"]
    G8 -- "bad format" --> E8b["458"]
    G8 -- ok --> G9{"9 deviceId already<br/>in table?"}
    G9 -- yes --> E9["470 ALREADY_REGISTERED"]
    G9 -- no --> G10{"10 internalKey valid<br/>and unused?"}
    G10 -- "bad format" --> E10a["476"]
    G10 -- "used by other device" --> E10b["480 (reason has deviceId)"]
    G10 -- ok --> G11["11 BatchWrite 2 items<br/>(retry x3 on unprocessed)"]
    G11 -- fail --> E11["500 ADD_DEVICE_ENTRY_TO_DB_FAILED"]
    G11 -- ok --> OK(["201 Device registered successfully."])
```

### 8.5 Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as Factory tool
    participant GW as API Gateway
    participant L as Lambda registerDevice
    participant S as SSM (via extension)
    participant D as DynamoDB

    C->>GW: POST /v1/register + X-Api-Key
    GW->>GW: Validate key and usage plan
    GW->>L: Invoke (event)
    L->>S: Get api config (cached after first call)
    L->>L: Parse JSON
    L->>L: Validate deviceType in supported list
    L->>S: Get device type config
    L->>L: Check config.enabled
    opt ipWhitelist.registration.enabled
        L->>D: GetItem id=deviceType, key=ip_list
        L->>L: Is source IP in list?
    end
    L->>L: Joi full schema
    L->>L: Sanitize fields (NUL, trim)
    L->>S: Get supported envs and env config
    L->>L: Resolve env and region
    L->>L: deviceId regex check
    L->>D: Query id = deviceId
    D-->>L: items (empty means free)
    L->>D: Query id = internalKey
    D-->>L: items (empty means free)
    L->>D: BatchWriteItem (device item + reverse item)
    D-->>L: OK (retry on UnprocessedItems)
    L-->>GW: 201 message
    GW-->>C: 201
```

### 8.6 What is written to DynamoDB

For `deviceId=SK50...`, `internalKey=3EZ...`, `deviceType=nga`, resolved `env=dev`, `region=us-west-2`:

```json
// item 1: the device
{ "id": "SK5012345678998779", "key": "3EZOKLIS61", "device_type": "nga",
  "meta_data": { "firmware_version": "1.0.0" }, "env": "dev", "region": "us-west-2",
  "created_at": "2026-11-14T10:00:00.000Z" }

// item 2: reverse mapping for uniqueness lookup
{ "id": "3EZOKLIS61", "key": "SK5012345678998779", "created_at": "2026-11-14T10:00:00.000Z" }
```

Both are in the **same BatchWriteItem** call, but a batch write is **not a transaction** (see gap #3 in Section 13).

### 8.7 Environment resolution cheat card

```mermaid
flowchart LR
    A{"deviceConfig.overideDefaultEnviroment<br/>and request.env is supported?"}
    A -- yes --> B["env = request.env"]
    A -- no --> C["env = api.defaultEnvironment"]
    B --> D{"deviceType is djva<br/>and env is prod?"}
    C --> D
    D -- yes --> E["env = stage"]
    D -- no --> F["keep env"]
    E --> G["region = environments[env].region"]
    F --> G
```

### 8.8 Register error codes

| HTTP | `error.code` | Meaning |
|---|---|---|
| 201 | n/a | Success |
| 400 | `BAD_REQUEST` | Bad JSON, unsupported type in schema, schema violation |
| 403 | `FORBIDDEN` | Source IP not allowed (or API key rejected by API Gateway) |
| 456 | `MISSING_DEVICE_ID` | `deviceId` empty |
| 458 | `INVALID_DEVICE_ID` | `deviceId` fails regex |
| 470 | `DEVICE_ID_ALREADY_REGISTERED` | An item with this `id` already exists |
| 476 | `INTERNAL_KEY_INVALID_FORMAT` | `internalKey` empty or fails regex |
| 477 | `DEVICE_ID_AND_INTERNAL_KEY_COMBINATION_EXISTS` | Combination error, no deviceId known |
| 478 | `INVALID_DEVICE_TYPE` | Config missing or `enabled: false` |
| 480 | `DEVICE_ID_AND_INTERNAL_KEY_COMBINATION_EXISTS` | `internalKey` already registered to another deviceId (named in `reason`) |
| 500 | various | Config/SSM/DynamoDB failures |
| 570 | `INTERNAL_SERVER_ERROR` | Any unexpected exception (swagger: "information provided is incorrect") |

---

## 9. API 2: Certificate, in depth

### 9.1 Purpose in one line
Turn a device's CSR into an active, policy-attached certificate registered to the device's Thing in its AWS account, and return everything the device needs to connect over MQTT.

### 9.2 Contract

`POST /manufacturing/v1/certificate[?ct=rsa|ec|all]` | Header: `X-Api-Key`

```json
{
  "deviceId": "TEST00000000000001",
  "internalKey": "TEST00001",
  "csr": "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0K..."   // base64 of the PEM CSR
}
```

**Success `200` (default, no `ct`)**

```json
{
  "certificateId": "…SHA-256 hex of the cert…",
  "deviceCertificate": "-----BEGIN CERTIFICATE-----…",
  "certificateChain": "-----BEGIN CERTIFICATE-----…",
  "oldCertificateChain": "…from SSM…",
  "awsRootCA": "-----BEGIN CERTIFICATE-----… (Amazon Root CA 1)",
  "awsRegion": "us-west-2",
  "awsAccountId": "449633336138",
  "iotDataEndpoint": "xxxx-ats.iot.us-west-2.amazonaws.com",
  "thingName": "TEST00000000000001"
}
```

**Extra fields only for Greengrass core devices (nga):** `iotCredEndpoint`, `iotRoleAlias`, `greengrassDataPlaneEndpoint: "iotdata"`.

**With `ct`:** adds `certificateType`; **no** `oldCertificateChain`; `certificateChain` matches the CA that signed the certificate. For `ct=all`, instead of top-level `certificateId/deviceCertificate/certificateChain` you get `certificates: { rsa: {...}, ec: {...} }`.

### 9.3 The 6 phases (memorize this list)

> **Mnemonic:** **G**ood **I**mmigration **P**rocess **D**ecides **B**order **D**ocuments
> = **G**uard, **I**dentify, **P**rove, **D**ecide, **B**uild, **D**eliver.

| Phase | Steps inside | One-line purpose |
|---|---|---|
| **G**uard | API key, parse JSON, Joi schema, validate `ct`, scrub NUL chars | Reject bad input cheaply |
| **I**dentify | DynamoDB `GetItem(deviceId, internalKey)`, record completeness, device type supported, IP allow-list | Is this a known device and an allowed caller? |
| **P**rove | Validate CSR (decode, parse, structure, **signature verification**) | Does the caller hold the private key? |
| **D**ecide | `ct` branch? Already delivered with same CSR? | Reuse existing certificate or issue a new one |
| **B**uild | Assume cross-account role, create or clean Thing, issue cert from Private CA, register in IoT, attach policies, attach to Thing | Create all the real AWS resources |
| **D**eliver | Fetch IoT endpoints, save record to DynamoDB, add root CA and old chain, respond | Persist and hand back everything |

### 9.4 Every step explained (default path, no `ct`)

| # | Step | Code | What happens in detail | Why | On failure |
|---|---|---|---|---|---|
| C1 | API key check | API Gateway | Same as Register gate 1 | Auth + throttle | 403 |
| C2 | Parse body | `JSON.parse` | Body to object | | `400` MALFORMED_REQUEST |
| C3 | Schema | `getCertificateRequestSchema` | `deviceId`, `internalKey`, `csr` required; `csr` must be base64 | Fast fail before touching AWS | `400` BAD_REQUEST |
| C4 | `ct` query | `getCertificateTypeQuerySchema` | If `ct` present: must be rsa/ec/all (case-insensitive) | Optional feature | `400` |
| C5 | Sanitize | `sanitizeObject` | Remove NUL, trim `deviceId` and `internalKey` | Clean keys before DB lookup | n/a |
| C6 | **Lookup device** | `getDeviceEntryFromDb` | DynamoDB `GetItem {id: deviceId, key: internalKey}` | The pair is the credential. Wrong key means not found. | `404 DEVICE_NOT_FOUND_IN_DATABASE` |
| C7 | Record complete? | handler | Must have `id`, `key`, `env`, `region`, `device_type` | Registration data must be intact | `500 MISSING_ENVIRONMENT_DETAILS` |
| C8 | Device type supported | `isDeviceTypeSupported` | Type from DB must be in supported list | A type might have been removed since registration | `483 INVALID_DEVICE_TYPE` |
| C9 | IP allow-list | `validateSourceIp` | If `ipWhitelist.certificate.enabled` for the type: check source IP. **Skipped when request host equals `spkiDomainName`.** | Optional network restriction; SPKI domain is trusted via a different path | `403 FORBIDDEN` |
| C10 | **Validate CSR** | `validateCSR` | (1) not empty (2) base64 decode and parse PKCS#10 (3) has subject, public key, signature (4) **verify signature with the CSR's own public key** | Proof of possession; reject tampered or copied CSRs | `400 INVALID_CSR` |
| C11 | Decode to PEM | `getPemFormattedCSR` | base64 to utf-8 text, trimmed | ACM PCA wants PEM | `400` decode failed |
| C12 | Idempotency decision | handler | `isCertDelivered = certs_delivered == true`; `isCSRConsistent = stored csr == this csr`. If both true, return the stored certificate with **no AWS calls**. | Safe retries; no certificate spam; fast | `200` stored data |
| C13 | Assume role | `assumeRole` | `crossRoleArn` from environments SSM using `deviceRecord.env`. STS `AssumeRole` with session name `CrossAccountSession-<uuid>`. Account id read from the assumed-role ARN. | Short-lived credentials scoped to the target account | `403` AccessDenied, else `500` |
| C14 | Thing check | `checkThingExists` (`describeThing`) | Looks for Thing named `deviceId` in the target account | Create new or replace old | `500` if error other than not-found |
| C15a | Thing absent | `createThing` | `createThing({thingName: deviceId, thingTypeName: type})`. Type name lowercased except N30L, N31L, T51L, D51L. | Device identity inside IoT | `400` if thing type missing, else `500` |
| C15b | Thing present | `handleExistingCertificate` | For every principal (certificate) on the Thing: detach its policies, set INACTIVE, detach from Thing, delete the certificate | Replace old certificates (new CSR, or manual re-issue by setting `certs_delivered=false`) | `500` |
| C16 | Pick CA and expiry | `DeviceConfigService` | `certificate.authority` ARN and `expiration` days (default 36500) for the device type | Each type can use its own CA and lifetime | `500` if missing |
| C17 | **Issue certificate** | `createNewCertificate` | ACM PCA `IssueCertificate` with the CSR, validity in DAYS, signing algorithm (see 9.7). Then `GetCertificate` with up to 5 retries, 1.5 s apart, on `RequestInProgressException`. | The actual signing | `500` |
| C18 | Register in IoT | `registerCertificateWithIoT` | Compute SHA-256 fingerprint of the DER certificate (equals IoT `certificateId`). If `describeCertificate` finds it, abort ("already exists"). Else `registerCertificate(certificatePem, caCertificatePem=chain, setAsActive=true)`. | Make IoT recognize the certificate | `500` |
| C19 | Attach policies | `attachPolicyToCertificate` | Every policy name in device config, in parallel (`Promise.all`) | **Authorization**: what MQTT topics the device may use | `500` (policy missing or API error) |
| C20 | Attach to Thing | `attachCertificateToThing` | `attachThingPrincipal`. For `nga` uses `thingPrincipalType: EXCLUSIVE_THING` (certificate bound to only this Thing). | Links certificate identity to the Thing | `500` |
| C21 | Endpoints | `describeEndpoint` | `iot:Data-ATS` always. `iot:CredentialProvider` too if Greengrass core. | Device needs the MQTT host (and the credentials host for Greengrass) | `500` |
| C22 | Build record | handler | Merge `csr`, `certificate_id`, `device_certificate`, `certificate_chain`, `aws_accountId`, `certs_delivered: true`, `certificate_issue_count` +1, `iot_endpoint`, `updated_at`; Greengrass extras; `certificates.{rsa|ec}` mirror for the default CA | State for idempotency and for List/Transfer APIs | n/a |
| C23 | **Save** | `updateCertificateInfoInDb` | DynamoDB `PutItem` of the whole merged item (SDK retry: 3, base 300 ms) | Persist | `500` |
| C24 | Respond | `prepareResponse` | Adds `awsRootCA` (S3, cached) and `oldCertificateChain` (SSM, cached) | Complete package for the device | `500` if root CA cannot be read |

### 9.5 Flowchart (default path)

```mermaid
flowchart TD
    A(["POST /v1/certificate"]) --> P1["GUARD<br/>API key, parse, Joi, ct, scrub"]
    P1 -- invalid --> X1["400"]
    P1 --> P2["IDENTIFY<br/>GetItem(deviceId, internalKey)"]
    P2 -- "not found" --> X2["404"]
    P2 --> P2b{"record complete,<br/>type supported?"}
    P2b -- "incomplete" --> X3["500 MISSING_ENVIRONMENT_DETAILS"]
    P2b -- "unsupported" --> X4["483"]
    P2b -- ok --> P2c{"IP check enabled<br/>and not SPKI domain?"}
    P2c -- yes --> P2d{"IP allowed?"}
    P2d -- no --> X5["403"]
    P2d -- yes --> P3
    P2c -- no --> P3["PROVE<br/>validate CSR + verify signature"]
    P3 -- invalid --> X6["400 INVALID_CSR"]
    P3 --> D0{"ct param given?"}
    D0 -- yes --> CT["Typed flow<br/>(see 9.8)"]
    D0 -- no --> D1{"certs_delivered AND<br/>same CSR as stored?"}
    D1 -- yes --> R1(["200 return stored certificate<br/>(no AWS changes)"])
    D1 -- no --> B1["BUILD<br/>AssumeRole into target account"]
    B1 --> B2{"Thing exists?"}
    B2 -- no --> B3["createThing"]
    B2 -- yes --> B4["handleExistingCertificate<br/>detach policies, deactivate,<br/>detach, delete old certs"]
    B3 --> B5
    B4 --> B5["ACM PCA IssueCertificate<br/>then GetCertificate (retry x5)"]
    B5 --> B6["IoT registerCertificate (ACTIVE)"]
    B6 --> B7["attachPolicy for each policy"]
    B7 --> B8["attachThingPrincipal"]
    B8 --> E1["DELIVER<br/>describeEndpoint(s)"]
    E1 --> E2["PutItem updated record"]
    E2 --> E3["add Root CA + old chain"]
    E3 --> OK(["200 JSON package"])
```

### 9.6 Sequence diagram (default path, "new certificate" case)

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Device or factory tool
    participant GW as API Gateway
    participant L as Lambda generateCertificate
    participant DB as DynamoDB
    participant SSM as SSM
    participant STS as AWS STS
    participant PCA as ACM Private CA
    participant IoT as AWS IoT (target account)
    participant S3 as S3

    Dev->>GW: POST /v1/certificate {deviceId, internalKey, csr}
    GW->>GW: API key + throttle
    GW->>L: invoke
    L->>L: parse, Joi, sanitize
    L->>DB: GetItem(id=deviceId, key=internalKey)
    DB-->>L: device record (env, region, type, prior cert info)
    L->>SSM: device type config, api config
    L->>L: type supported? IP check if enabled
    L->>L: validate CSR (verify signature)
    L->>L: stored CSR == this CSR and delivered? (no, continue)
    L->>SSM: crossRoleArn for env
    L->>STS: AssumeRole(crossRoleArn)
    STS-->>L: temporary credentials + account id
    L->>IoT: describeThing(deviceId) [temp creds]
    alt thing missing
        L->>IoT: createThing
    else thing exists
        L->>IoT: list principals, detach policies,<br/>deactivate, detach, delete old certs
    end
    L->>PCA: IssueCertificate(CSR, CA ARN, algo, days)
    PCA-->>L: certificate ARN
    L->>PCA: GetCertificate (retry while in progress)
    PCA-->>L: certificate + chain
    L->>IoT: describeCertificate (fingerprint, must not exist)
    L->>IoT: registerCertificate(cert, chain, ACTIVE)
    IoT-->>L: certificateId, certificateArn
    L->>IoT: attachPolicy (each policy)
    L->>IoT: attachThingPrincipal
    L->>IoT: describeEndpoint iot:Data-ATS (+ CredentialProvider)
    L->>DB: PutItem(updated device record)
    L->>S3: GetObject AmazonRootCA1.pem (cached after first)
    L->>SSM: old certificate chain (cached after first)
    L-->>GW: 200 JSON
    GW-->>Dev: 200 JSON
```

### 9.7 Which signing algorithm is used? (default path)

`createNewCertificate` decides:

```
if (override provided by ct)            -> use it (rsa: SHA256WITHRSA, ec: SHA256WITHECDSA)
else if defaultEnvironment == "prod"
        and device type NOT in DEVICE_TYPES_WITH_ECDSA_ALGO_SUPPORTED
                                        -> SHA256WITHRSA
else                                    -> SHA256WITHECDSA
```

`DEVICE_TYPES_WITH_ECDSA_ALGO_SUPPORTED = N30L, N31L, T51L, D51L, orn, hpb, ssb, vrr, cycr`. The code comment calls this a temporary workaround until NGA and Gen2 devices support EC in the production/manufacturing account. The CA ARN (RSA CA vs EC CA) comes from device config, so **algorithm and CA must match** or ACM PCA refuses.

### 9.8 The `ct` (certificate type) feature

Purpose: during RSA to EC migration, a device can ask for the certificate type it can use, or both.

| `ct` | CA used | Algorithm | Result shape |
|---|---|---|---|
| (omitted) | Device type's configured CA | by 9.7 | legacy shape incl. `oldCertificateChain` |
| `rsa` | `api.certificateAuthorities.rsa` | SHA256WITHRSA | `certificateType`, `certificateId`, `deviceCertificate`, `certificateChain` |
| `ec` | `api.certificateAuthorities.ec` | SHA256WITHECDSA | same shape |
| `all` | both | both, **same CSR** | `certificates: { rsa: {...}, ec: {...} }` |

Rules in `deliverCertificatesByType`:
1. For each requested type, if a stored certificate of that type exists **and its CSR equals this CSR**, reuse it.
2. If everything is reusable, return immediately (no AWS calls).
3. Otherwise assume the role, create the Thing if missing, load the IoT policies.
4. For each type to issue: remove **only that type's previous certificate** (`handleExistingCertificate(deviceId, env, [oldId])`), issue from that type's CA, register, attach policies, attach to Thing.
5. Save the `certificates` map. Top-level cert fields keep mirroring the device type's **default CA** type, because List and Transfer APIs read them.
6. Backward compatibility: records from before `ct` existed only have top-level fields; `getStoredCertificate` treats them as the default CA type.

```mermaid
stateDiagram-v2
    [*] --> NoCert: Registered, no certificate
    NoCert --> Issued: certificate (CSR A)
    Issued --> Issued: same CSR, delivered, return stored (idempotent)
    Issued --> Reissued: new CSR, or certs_delivered set to false
    Reissued --> Issued: old cert deactivated and deleted, new one active
    Issued --> BothTypes: ct=all or second ct type
    BothTypes --> BothTypes: same CSR, return stored
```

### 9.9 Idempotency decision table (default path)

| `certs_delivered` | Stored CSR equals request CSR | Result |
|---|---|---|
| true | yes | Return stored certificate. **No AWS side effects.** |
| true | no | Re-issue: private key probably changed. Old certificate removed first. |
| false/missing | any | Issue. (Operators can set `certs_delivered=false` to force re-issue.) |

### 9.10 What the device does with the response

| Field | Device uses it to |
|---|---|
| `deviceCertificate` + its own private key | Present its identity in mutual TLS |
| `certificateChain` | Present intermediates to the server |
| `awsRootCA` | Verify AWS IoT server certificate |
| `iotDataEndpoint` | MQTT host to connect to (port 8883 or 443) |
| `thingName` | MQTT client id / Thing name |
| `awsRegion`, `awsAccountId` | Configuration |
| `iotCredEndpoint`, `iotRoleAlias` (Greengrass only) | Get temporary AWS credentials through the IoT credentials provider |
| `oldCertificateChain` | Support devices still trusting the previous CA chain |

### 9.11 Certificate error codes

| HTTP | `error.code` | When |
|---|---|---|
| 200 | n/a | Success or already-delivered return |
| 400 | `BAD_REQUEST`, `INVALID_CSR`, `CSR_BASE64_DECODE_FAILED` | Bad JSON/schema/`ct`/CSR |
| 403 | `FORBIDDEN`, `ASSUMING_ROLE_FAILED` | IP not allowed, or the Lambda role may not assume the target role |
| 404 | `DEVICE_NOT_FOUND_IN_DATABASE`, `DEVICE_TYPE_NOT_FOUND` | Unknown `(deviceId, internalKey)` pair |
| 483 | `INVALID_DEVICE_TYPE` | Device type not supported anymore |
| 500 | many (`CERTIFICATE_REGISTRATION_FAILED`, `ATTACH_POLICY_TO_CERTIFICATE_FAILED`, `ATTACH_CERTIFICATE_TO_THING_FAILED`, `IOT_ENDPOINT_RETRIEVAL_FAILED`, `UPDATE_CERTIFICATE_RECORD_FAILED`, ...) | Failures in AWS calls or config |

---

## 10. END-TO-END FLOW: start to finish

This is the section to use when someone says "walk me through the whole thing".

### 10.1 Story in plain words

1. **Setup (once, by platform team).** Config for every device type, CA ARNs, IoT policies, environments and the cross-account role exist. The API is deployed by GitHub Actions. API keys are issued to callers (factory systems).
2. **Manufacturing.** A device is built. It gets a serial number (`deviceId`) and a secret (`internalKey`). The device generates its own key pair; the private key stays in the device.
3. **Register.** The factory tool calls **Register**. The API runs 11 gates and writes two items to the global registry, including which environment and region the device belongs to. The device now has an identity *record*, but no cryptographic identity yet.
4. **Certificate request.** The device (or the test station for it) builds a CSR from its public key, signed by its private key, and calls **Certificate** with `deviceId`, `internalKey`, `csr`.
5. **Checks.** The API proves this is a known device (`deviceId` and `internalKey` pair), an allowed caller, and that the CSR is genuinely signed by the private key.
6. **Environment hop.** The API reads the device's `env` from the record, assumes the cross-account role for that environment, and gets temporary credentials.
7. **IoT preparation.** It creates the IoT Thing (or cleans old certificates if the Thing exists).
8. **Issue.** It asks the Private CA to sign the CSR. The certificate comes back with its chain.
9. **Install.** It registers the certificate in the target account's IoT Core as ACTIVE, attaches the IoT policy (permissions), and attaches the certificate to the Thing.
10. **Deliver.** It looks up the IoT endpoint, saves everything to the registry (`certs_delivered=true`), adds the Amazon Root CA, and returns the package.
11. **Device stores the certificate** next to its private key.
12. **Runtime.** The device connects to the returned endpoint with mutual TLS. IoT checks the certificate is registered, ACTIVE, signed by a trusted CA, and applies the attached policy to everything the device tries to publish or subscribe to.
13. **Later.** Calling Certificate again with the same CSR safely returns the same certificate. A different CSR re-issues (old removed). List and Transfer APIs read the same record.

### 10.2 The whole thing in one diagram

```mermaid
sequenceDiagram
    autonumber
    actor Ops as Platform team
    participant Fac as Factory tool
    participant Dev as Device
    participant GW as API Gateway
    participant Reg as Lambda Register
    participant Cert as Lambda Certificate
    participant DB as DynamoDB registry
    participant PCA as ACM Private CA
    participant STS as STS
    participant IoT as AWS IoT (target account)

    Note over Ops,IoT: Phase 0: one-time setup
    Ops->>GW: Deploy API, create API keys + usage plans
    Ops->>DB: Add IP allow-list item (id=deviceType, key=ip_list) if used
    Ops->>IoT: Policies and thing types exist in each environment

    Note over Fac,DB: Phase 1: REGISTER
    Fac->>GW: POST /register {deviceId, deviceType, internalKey, env?}
    GW->>Reg: key ok
    Reg->>Reg: 11 gates (validate, env, uniqueness)
    Reg->>DB: BatchWrite device item + reverse item
    Reg-->>Fac: 201 Device registered successfully

    Note over Dev,IoT: Phase 2: CERTIFICATE
    Dev->>Dev: Generate key pair, build CSR (private key stays here)
    Dev->>GW: POST /certificate {deviceId, internalKey, csr}
    GW->>Cert: key ok
    Cert->>DB: GetItem(deviceId, internalKey)
    Cert->>Cert: type check, IP check, CSR signature check
    Cert->>STS: AssumeRole (env from record)
    STS-->>Cert: temp credentials
    Cert->>IoT: create Thing (or clean old certs)
    Cert->>PCA: Issue + Get certificate
    Cert->>IoT: register cert ACTIVE, attach policy, attach to Thing
    Cert->>DB: save certificate info, certs_delivered=true
    Cert-->>Dev: 200 cert, chain, rootCA, endpoint, thingName

    Note over Dev,IoT: Phase 3: RUNTIME
    Dev->>IoT: MQTT over mutual TLS using the certificate
    IoT->>IoT: verify cert active + CA trust, enforce policy
```

### 10.3 State of the data across the lifecycle

| Moment | Device item in DynamoDB | IoT (target account) |
|---|---|---|
| Before Register | none | none |
| After Register | `id, key, device_type, env, region, meta_data, created_at` | nothing yet |
| After Certificate | adds `csr, certificate_id, device_certificate, certificate_chain, certs_delivered=true, certificate_issue_count, aws_accountId, iot_endpoint, updated_at` (+ Greengrass fields, + `certificates` map) | Thing `deviceId`, ACTIVE certificate, policies attached, certificate attached to Thing |
| Certificate called again, same CSR | unchanged | unchanged |
| Certificate called again, new CSR | updated; `certificate_issue_count` + 1 | old certificate removed, new one active |

### 10.4 Timeline for the 2-minute whiteboard drawing

Draw four boxes left to right and number the arrows:

`Factory -> [Register] -> Registry` then `Device -> [Certificate] -> (Registry, STS, Private CA, IoT) -> Device` then `Device -> IoT (MQTT mTLS)`.

Say: "Register is about **who the device is**. Certificate is about **how the device proves it and gets connected**."

---

## 11. Security deep dive

### 11.1 Defence in depth: the layers

```mermaid
flowchart TB
    L1["1 Network edge: API Gateway, TLS, EDGE (CloudFront)"]
    L2["2 Authentication: API key required on every route"]
    L3["3 Rate control: usage plan 100 rps, 200 burst"]
    L4["4 Optional IP allow-list per device type (DynamoDB ip_list)"]
    L5["5 Input validation: JSON, Joi schema, regex per field"]
    L6["6 Input sanitization: remove NUL chars"]
    L7["7 Business authentication: deviceId + internalKey pair"]
    L8["8 Proof of possession: CSR signature verified"]
    L9["9 Least-privilege cross-account role with temp credentials"]
    L10["10 Private CA, per-type IoT policy, exclusive thing principal"]
    L11["11 Config in SSM, no secrets in code"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10 --> L11
```

### 11.2 Threat to control table

| Threat | Control | Where |
|---|---|---|
| Anonymous internet caller | API key required (`private: true`) | `serverless.yml`, API Gateway |
| Flood / DoS / cost attack | Usage plan throttle (rate 100, burst 200); 30 s Lambda timeout | `serverless.yml` |
| Call from an unapproved network | Per device type IP allow-list; first `X-Forwarded-For` hop used | `validateSourceIp` |
| Malformed or malicious JSON | Parse guard, Joi schema, regexes from config | handlers, `request.config.ts` |
| Hidden NUL characters / injection into storage | Trim + regex scrub of listed fields | `sanitizeObject` |
| Registering duplicates / hijacking an id | Existence query on `deviceId` and `internalKey` (reverse item) | `queryDeviceRecord`, `validateInternalKey` |
| Guessing someone else's device to get a certificate | Need the exact `(deviceId, internalKey)` pair; wrong pair returns the same `404` | `getDeviceEntryFromDb` |
| Someone submits a CSR they cannot sign (stolen public key) | CSR self-signature verified (proof of possession) | `validateCSR` (see gap #1 about `await`) |
| Private key theft in transit | Key never leaves device; only CSR (public) travels | by design |
| Long-lived cross-account keys leaking | STS `AssumeRole`, temporary credentials, unique session name | `assumeRole` |
| Blast radius of the Lambda | Per-function IAM roles (`serverless-iam-roles-per-function`); Register has only read/write on the table + SSM read | `serverless.yml` |
| Duplicate/rogue certificate in IoT | Fingerprint check before register; old certs deleted on re-issue | `registerCertificateWithIoT`, `handleExistingCertificate` |
| Device doing more than it should | IoT policy attached per device type | `attachPolicyToCertificate` |
| Same cert reused across devices (NGA) | `EXCLUSIVE_THING` principal type | `attachCertificateToThing` |
| Secrets/config in code | SSM Parameter Store via Lambda extension | `getSSMParameter` |
| Internal details leaking in errors | Services re-throw sanitized `ManufacturerAPIError` | `src/services/*` |
| Deployment credentials leaking | GitHub OIDC to assume `devops-github-action-cicd-role` | `.github/workflows/main.yml` |
| Weak crypto | SHA-256 signature; ECDSA or RSA via CA | `createNewCertificate` |

### 11.3 Security things to say honestly in an interview

- IP allow-list in code is marked **TODO: move to WAF / API Gateway resource policy** (comment in `registrationHandler`). Doing it inside Lambda costs a DynamoDB read per request.
- **Fail-open config**: if a device type has no `ipWhitelist` block, `?.` returns undefined and the check is skipped.
- Registration errors reveal existence (`470`) and even the other device's id (`480` reason). Acceptable for an authenticated factory API, but not for a public one. The Certificate API deliberately returns one `404` for "no such pair".
- Many IAM statements use `Resource: "*"` (SSM, IoT, ACM PCA, S3 GetObject). Narrowing to specific ARNs is a worthwhile hardening.
- Debug logging prints the full event, device record, CSR and certificates. Keep log level at `info` or higher in production and avoid logging `internalKey`.
- `bleAccessCode` is stored in plain text in DynamoDB. If it is a secret, encrypt it (KMS) or hash it.

---

## 12. Error code cheat sheet

**Custom status codes (from `responseMessages.ts` comments):**

| Code | Meaning | Emitted by current code? |
|---|---|---|
| 456 | Missing deviceId | Register: yes |
| 457 | deviceId wrong length | **No** (documented only) |
| 458 | deviceId wrong format | Register: yes |
| 470 | deviceId already registered | Register: yes |
| 474 | deviceId already registered (duplicate wording) | **No** (documented only) |
| 475 | deviceId does not exist | Not in these two APIs |
| 476 | internalKey bad format | Register: yes |
| 477 | internalKey/deviceId combination exists | Register: yes |
| 478 | invalid device type | Register: yes |
| 479 | firmwareVersion bad format | **No**: `validateFirmwareVersion` exists but Register does not call it |
| 480 | internalKey already registered to a deviceId | Register: yes |
| 483 | unsupported device type | Certificate: yes |
| 570 | unexpected error in Register | Register: yes |

**Quick rule:** 4xx you can fix by changing the request; 5xx means platform/config/AWS; 570 is "unexpected exception" in Register only.

---

## 13. Code observations and gaps (know these before an interview)

These came from reading the code as written. Verify each with a test before you present it as fact to others. Raising them yourself shows senior-level thinking.

| # | Observation | Impact | Suggested fix |
|---|---|---|---|
| 1 | In `certificateHandler.ts`, `validateCSR(csr)` is `async` but called **without `await`**. | A thrown `INVALID_CSR` (400) becomes an unhandled promise rejection instead of a clean 400, and the request continues to the Private CA, which would then fail with a 500. The proof-of-possession guard is not reliably enforced. | `await validateCSR(csr);` and add a unit test with a tampered CSR. |
| 2 | Default path removes old certificates (`handleExistingCertificate`) **before** the new one is issued and registered. | If issuing/registering fails, IoT has no certificate for the Thing, while DynamoDB still says `certs_delivered=true` with the old CSR. | Issue and register first, then remove old; or mark `certs_delivered=false` on failure. |
| 3 | Register uses `BatchWriteItem` for two items. It is **not atomic**. A failure may leave one item. The code even has an error text about "partial entry". | Orphan reverse item blocks an `internalKey`. | Use `TransactWriteItems` with `attribute_not_exists` conditions. |
| 4 | Register does a **check-then-write** (query, then write) without a condition expression. | Two simultaneous requests for the same deviceId can both pass. | Conditional put or transaction. |
| 5 | Certificate saves with `PutItem` of the whole merged item. | Concurrent writes can overwrite each other (lost update). | `UpdateItem` with a version/conditional expression. |
| 6 | `validateFirmwareVersion` (479) exists but is not used by Register. `457` and `474` are in the spec but never returned. | Spec and behavior differ. | Wire it up or fix the spec. |
| 7 | Swagger `device_register_request.deviceType` enum is shorter than the live config list. | Documentation drift. | Generate enums from config. |
| 8 | Register order: IP check runs **before** full-schema validation and before deviceId/internalKey checks. | Fine, but explains why a 403 can come before a 400. | n/a |
| 9 | `deviceIdValidation` comment says IoT allows `[a-zA-Z0-9:_-]+` but dev regex is `^[a-zA-Z0-9-]+$`. | Stricter than IoT. Intentional or not, state it. | Align comment and config. |
| 10 | Certificate CSR subject is not compared to `deviceId`. | A caller who knows a valid pair can get a certificate whose CN is arbitrary (still bound to that Thing in IoT, so impact is limited). | Optionally enforce subject CN equals `deviceId`. |
| 11 | Register queries `id = deviceId`. A reverse item has `id = internalKey`. So a new `deviceId` equal to an existing `internalKey` returns 470. | Unlikely collision, but real. | Prefix keys (e.g. `DEV#`, `KEY#`). |

---

## 14. Interview Q&A

Answer pattern: **one-line answer, then the reason, then the trade-off.**

### A. Overview and design

**Q1. What problem does this service solve?**
It onboards manufactured IoT devices: records them in a global registry (Register) and gives each a unique X.509 identity, installed in the right AWS account, so it can connect securely to AWS IoT (Certificate).

**Q2. Why two APIs instead of one?**
Different moments, actors, and risk. Registration happens at the factory with just ids. Certificate issuance needs the device's key material and touches expensive/risky resources (Private CA, IoT, STS). Splitting lets us restrict, throttle and retry them separately, and issue certificates later or again without re-registering.

**Q3. Why serverless (API Gateway + Lambda)?**
Bursty, low-average traffic (factory batches). Pay per call, no servers to patch, per-function IAM roles, built-in throttling and API keys. Trade-off: cold starts, 30 s limit, and per-invocation state is not kept (we cache in module scope).

**Q4. Why DynamoDB?**
Key-based access only (by deviceId, by internalKey), global scale, no schema migrations, single-digit ms reads. We do not need joins or ad-hoc queries on this path.

**Q5. Explain the table design.**
Single table, `id` as partition key and `key` as sort key. Device item `(deviceId, internalKey)`, reverse item `(internalKey, deviceId)` for uniqueness lookups, and an IP list item `(deviceType, "ip_list")`.

**Q6. Why is config in SSM and not code?**
Per-device-type behaviour (regexes, CA ARN, policies, IP rules, enable flags) changes more often than code and differs per environment. SSM gives versioning, access control, and no redeploy of logic. Read through the Lambda extension and cached.

**Q7. What happens on a cold start?**
First request reads SSM config through the extension and fills module-level caches (`apiConfigCache`, `environmentCache`, root CA). Warm invocations reuse them. Config changes apply after a cold start/redeploy.

### B. Register

**Q8. Walk me through Register.**
Use the 11 gates: Key, Parse, Type, IP, Shape, Scrub, Env, Format-of-ID, Unique-ID, Unique-key, Write (Section 8.3).

**Q9. How do you pick the environment?**
Request `env` is used only if the device type has `overideDefaultEnviroment: true` and the env is supported. Otherwise the default from config. `djva` + `prod` is forced to `stage`. Region comes from the environments config.

**Q10. How do you guarantee uniqueness in DynamoDB?**
Query for `deviceId` and for `internalKey` (through the reverse item), then write both items. Honest caveat: it is check-then-write, so not race-proof. A transaction with condition expressions would fix that.

**Q11. What if the batch write partially fails?**
The code retries `UnprocessedItems` up to 3 times with a random delay. If still unprocessed it returns 500 with a "partial entry" reason. Because batch writes are not atomic, I would move to `TransactWriteItems`.

**Q12. Why validate the device type twice?**
Step one (small Joi schema) rejects unknown types before loading the type config, because the rest of validation (regex, IP rule, env) comes from that config. Step two validates the full request.

**Q13. Why sanitize NUL characters?**
They can corrupt storage and logs and are used in smuggling/truncation attacks. We strip them from key fields before they reach the database.

**Q14. Why return different codes (470, 476, 480...)?**
The factory tooling needs machine-readable reasons to fix its own data (duplicate serial vs duplicate key), without reading logs.

### C. Certificate and PKI

**Q15. What is a CSR and why do you require it?**
A signed request containing the device's public key. It lets the device get a certificate without ever sending its private key.

**Q16. What does CSR validation prove?**
That the sender holds the private key matching the public key in the CSR (proof of possession), by verifying the CSR's self-signature. It also ensures subject, key and signature fields exist.

**Q17. Why is `internalKey` needed in the Certificate API?**
Together with `deviceId` it is the lookup key `(id, key)`. A caller who only knows a serial number cannot fetch or trigger a certificate. Wrong pair gives a generic 404.

**Q18. Why assume a role instead of storing credentials?**
Temporary credentials, scoped to one account, auditable in CloudTrail (unique session name), nothing to rotate or leak. The role ARN comes from the device's `env`.

**Q19. Why does the certificate live in the target account's IoT, not the manufacturing account?**
The device will connect to the IoT endpoint of its own environment (dev/test/stage/prod). Certificate, Thing and policy must be registered there. The CA lives centrally, in the manufacturing account.

**Q20. What is the Private CA retry loop for?**
`IssueCertificate` is asynchronous. `GetCertificate` can throw `RequestInProgressException`. We retry up to 5 times, 1.5 s apart, then fail with 500.

**Q21. What does `registerCertificate` with `setAsActive: true` do?**
Registers the certificate with IoT and makes it usable immediately. Before that we compute the SHA-256 fingerprint (which is the IoT certificate id) and abort if it already exists.

**Q22. What are IoT policies doing here?**
They are authorization. Authentication is the certificate (who you are); the policy says which MQTT topics and actions are allowed. Names come from device config; multiple policies are supported and attached in parallel.

**Q23. What is `EXCLUSIVE_THING`?**
An IoT principal type that binds a certificate to exactly one Thing. Used for `nga` devices so a certificate cannot be reused for other Things.

**Q24. Why is the Certificate API idempotent, and how?**
Devices retry and operators call it again. If `certs_delivered` is true and the stored CSR equals the new CSR, we return the stored data without touching AWS. A new CSR means a new key, so we re-issue.

**Q25. What does the `ct` parameter do?**
Chooses certificate type: `rsa`, `ec` or `all`, each from its own CA with the matching algorithm, from the same CSR. It supports the RSA-to-EC CA migration. When omitted, behaviour is unchanged.

**Q26. Why return `oldCertificateChain`?**
Devices in the field may still trust the old CA chain. It is read from SSM and cached. With `ct`, it is omitted because `certificateChain` always matches the signing CA.

**Q27. Why is there a special rule for the SPKI domain?**
When the request arrives on `spkiDomainName`, the IP check is skipped. The SPKI domain is the manufacturing endpoint that is protected differently (confirm details with the platform team).

**Q28. What changes for Greengrass devices?**
Additional endpoint (`iot:CredentialProvider`), the role alias, and the Greengrass data-plane value are returned and stored, so the device can obtain temporary AWS credentials via the IoT credentials provider.

### D. Security and reliability

**Q29. List the security controls.**
Section 11.1: API key, throttling, IP allow-list, schema/regex validation, sanitization, `(deviceId, internalKey)` pair, CSR proof of possession, cross-account temp credentials, private CA, per-type IoT policy, SSM config, OIDC deploys.

**Q30. What would you harden first?**
(1) `await validateCSR`. (2) Move IP filtering to WAF/resource policy. (3) Narrow `Resource: "*"` in IAM. (4) Conditional/transactional writes. (5) Reduce debug logging in production. (6) Encrypt `bleAccessCode`.

**Q31. What if ACM PCA is down?**
Certificate returns 500 after retries. The device record is unchanged unless old certificates were already removed (known gap #2), so the fix is to reorder: issue and register first, then remove old.

**Q32. How do you handle partial failure across IoT, PCA and DynamoDB?**
There is no distributed transaction. The design is "retry-safe" through idempotency and the IoT existence check, but not fully compensating. A Step Functions saga with compensation would make it explicit.

**Q33. How do you scale it?**
Lambda scales out automatically; API Gateway usage plan caps at 100 rps (burst 200) by design. Bottlenecks are downstream limits: ACM PCA `IssueCertificate` rate, IoT control-plane API limits, STS. DynamoDB is on-demand style access by key.

**Q34. How would you observe and debug it?**
Structured logs (Powertools logger), X-Ray tracing on Lambda and API Gateway, 30-day log retention, error `code` in every response, and `certificate_issue_count` and `updated_at` on the record.

**Q35. How is it deployed?**
Serverless Framework with esbuild; GitHub Actions on push to `dev` and manual dispatch for other stages; OIDC role per account; config JSON per stage is written to SSM.

### E. "Explain it to me like..." questions

**Q36. Explain to a non-technical person.**
"Each device gets a birth certificate (Register) and then a digital passport (Certificate) so it can enter the cloud and only do what it is allowed to do."

**Q37. Explain to a new developer in one minute.**
Use the 30-second pitch, then: "Register is 11 validation gates plus a two-item write. Certificate is 6 phases: Guard, Identify, Prove, Decide, Build, Deliver."

**Q38. What is the hardest part of this system?**
Cross-account, multi-service orchestration without a transaction (PCA + IoT + DynamoDB), plus keeping idempotency correct across default, `rsa`, `ec` and `all` paths.

**Q39. If you rebuilt it, what would you change?**
Step Functions for issuance, DynamoDB transactions with conditions, WAF for IP control, KMS-encrypted secrets, strict key namespacing, generated OpenAPI from schemas, and automatic expiry/renewal.

**Q40. How do you test it?**
Unit tests per handler/service (Jest, mocked AWS), local invocation with `events/generate-certificate.json` and `scripts/run-local.sh`, and contract checks against the OpenAPI file. Add negative tests for tampered CSR, duplicate ids, wrong key.

---

## 15. Memory aids: cheat sheet, flash cards, self-test

### 15.1 One-page cheat sheet

```
REGISTER  = "birth registration"           CERTIFICATE = "passport issuance"
11 gates:  Key, Parse, Type, IP, Shape, Scrub, Env, Format-ID, Unique-ID, Unique-Key, Write
Writes 2 items: (deviceId,internalKey) + (internalKey,deviceId)   -> 201
Codes: 400 bad | 403 ip | 456 no id | 458 id fmt | 470 dup id | 476 key fmt
       477/480 key combo | 478 type | 570 unexpected

CERTIFICATE = 6 phases: Guard, Identify, Prove, Decide, Build, Deliver
Identify : GetItem(deviceId, internalKey)  -> 404 if no match
Prove    : CSR signature verify (proof of possession)
Decide   : delivered + same CSR => return stored (idempotent)
Build    : STS AssumeRole -> Thing -> PCA Issue/Get -> IoT register ACTIVE -> policies -> attach Thing
Deliver  : endpoints -> PutItem -> + RootCA (S3) + oldChain (SSM) -> 200
?ct=rsa|ec|all : choose CA/algorithm; same CSR; no oldCertificateChain
Greengrass (nga) : + credentials endpoint, role alias, "iotdata"

Security: API key + throttle(100/200) | IP list | Joi+regex | NUL scrub | pair auth |
          CSR PoP | STS temp creds | Private CA | IoT policy | SSM config | OIDC deploy
```

### 15.2 Flash cards (cover the right side)

| Question | Answer |
|---|---|
| What does `(id,key)` hold for a device item? | `(deviceId, internalKey)` |
| What does the reverse item do? | `(internalKey, deviceId)`, uniqueness lookup |
| What is the IP list item key? | `(deviceType, "ip_list")` |
| Which Register code means "internalKey belongs to another device"? | 480 |
| Which code means unsupported device type in Certificate? | 483 |
| Why does Certificate return 404 for a wrong key? | Pair lookup `(deviceId, internalKey)` fails; hides which half is wrong |
| What proves the sender has the private key? | CSR signature verification |
| What makes the API idempotent? | `certs_delivered` + same stored CSR |
| Where does the CA live? | Manufacturing account, ACM PCA in us-east-1 |
| Where is the certificate registered? | Target environment's IoT Core, via AssumeRole |
| What does `ct=all` return? | `certificates: {rsa, ec}`, both from the same CSR |
| Which devices get `EXCLUSIVE_THING`? | `nga` |
| What is cached across warm starts? | API config, env config, root CA, old chain |
| How long does PCA retry? | 5 tries, 1.5 s apart |
| Throttle? | 100 req/s rate, 200 burst |

### 15.3 Self-test (write answers on paper, then check)

1. List the 11 Register gates in order, with one status code each where it applies.
2. Draw the Certificate sequence diagram with 7 participants from memory.
3. Explain what happens if the same CSR is sent twice. What if a different CSR?
4. Explain why the private key never reaches the server, and what stops someone sending a fake CSR.
5. Name three controls against abuse before Lambda code even runs, and three inside it.
6. A device says "I got 404 on certificate". List two causes.
7. Describe the data in DynamoDB after Register and after Certificate.
8. Name two gaps in the current implementation and how you would fix them.

**Answers for 6:** the `deviceId` was never registered; the `internalKey` does not match the registered one (also possible: stored record missing `device_type`, which is a 404 `DEVICE_TYPE_NOT_FOUND`).

### 15.4 The "teach it" script (3 minutes)

1. (20 s) The problem: devices need identity and a safe way to join the cloud.
2. (40 s) Register: 11 gates, two writes, environment chosen.
3. (20 s) PKI: private key stays, CSR proves it.
4. (60 s) Certificate: 6 phases, cross-account role, Private CA, IoT register, policy, Thing.
5. (20 s) Response: cert, chain, root, endpoint; idempotent.
6. (20 s) Security and gaps you would fix.

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **NGA** | Next-generation automation product line this registry serves (device types include `nga`, `ihd`, `dct`, ...). |
| **deviceId** | Manufacturer serial number; becomes the IoT Thing name. |
| **internalKey** | Second identifier/secret registered with the device; part of the DynamoDB key. |
| **Thing** | AWS IoT registry entry representing a device. |
| **Principal** | In IoT, an identity (here, an X.509 certificate) attached to a Thing. |
| **IoT policy** | JSON document controlling which IoT actions/topics a certificate may use. |
| **ACM PCA** | AWS Certificate Manager Private Certificate Authority. |
| **CSR** | Certificate Signing Request (PKCS#10). |
| **PEM** | Text format of certificates/keys (`-----BEGIN ...-----`). |
| **Chain** | Issuing CA certificate(s) linking the device certificate to the root. |
| **mTLS** | Mutual TLS: both client and server present certificates. |
| **ATS endpoint** | `iot:Data-ATS`, IoT data endpoint signed by Amazon Trust Services. |
| **Greengrass core** | Edge runtime device; also needs the credentials endpoint and a role alias. |
| **SSM** | AWS Systems Manager Parameter Store. |
| **STS AssumeRole** | Get temporary credentials for a role, even in another account. |
| **SPKI domain** | Alternate manufacturing domain; IP check is skipped for requests that arrive on it. |
| **Idempotent** | Repeating the same request gives the same result without extra side effects. |
| **Proof of possession** | Showing you hold the private key by signing something. |

---

## 17. Where things live in the code

| Topic | File |
|---|---|
| Routes, IAM, throttling, API keys | `serverless.yml` |
| Register handler | `src/handlers/registrationHandler.ts` |
| Certificate handler (default + `ct`) | `src/handlers/certificateHandler.ts` |
| Joi schemas | `src/configs/request.config.ts` |
| deviceId / internalKey / IP / CSR validation | `src/utils/validateDeviceId.ts`, `validateInternalKey.ts`, `validateSourceIp.ts`, `validateCSR.ts` |
| Sanitization | `src/utils/sanitizeData.ts` |
| Config readers | `src/utils/environmentConfigService.ts`, `deviceConfigService.ts`, `getSSMParameter.ts` |
| DynamoDB services | `src/services/saveDeviceRecord.ts`, `queryDeviceRecord.ts`, `getDeviceEntryFromDb.ts`, `updateCertificateInfoInDb.ts` |
| Cross-account | `src/services/assumeRole.ts`, `getIoTClientForEnvironment.ts`, `utils/getAssumedAccountId.ts` |
| Private CA | `src/services/createNewCertificate.ts`, `getDeviceCertificate.ts` |
| IoT operations | `checkThingExists.ts`, `createThing.ts`, `handleExistingCertificate.ts`, `registerCertificateWithIoT.ts`, `attachPolicyToCertificate.ts`, `attachCertificateToThing.ts`, `getIotEndpoint.ts` |
| Root CA / old chain | `src/utils/getRootCA.ts`, `getOldCertificateChain.ts` |
| Errors and responses | `src/utils/errors.ts`, `errorResponses.ts`, `successResponse.ts`, `src/constants/responseMessages.ts` |
| Constants (algorithms, device-type lists) | `src/constants/constants.ts` |
| Config per stage | `config/<stage>/config.json`, `config/environments.json`, `config/config-loader.js` |
| API spec | `postman/schemas/index.yaml`, `swagger.yml` |
| Existing PlantUML diagrams | `resources/LLD/*.puml` |
| Sample event for local run | `events/generate-certificate.json` |
| CI/CD | `.github/workflows/main.yml` |
