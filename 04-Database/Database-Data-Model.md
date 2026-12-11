# Database Data Model

## 1. Identity and Key Convention

`serialNumber` is the canonical product key. It is a unique, permanent 16-character Crockford Base32 value assigned during manufacturing. The enclosure label carries this serial for service traceability; the customer does not enter it during onboarding.

`macAddress` is the Wi-Fi station MAC and is stored as a secondary hardware attribute. A uniqueness constraint may be applied to catch duplicate factory assignments, but MAC is not the product primary key and is not an authentication secret. If the radio/PCB is replaced, retain `serialNumber` and update the MAC mapping only through an audited service transaction with history.

The AWS Thing name is deterministic:

```text
thingName = HT_<MODEL>_<SERIAL>
Example: HT_RE5V1C_7K4M2Q8V9P3D6X1Z
```

## 2. Factory Inventory / Device Record

One record represents one physical product from manufacturing through retirement.

| Field | Meaning | Required |
|---|---|---|
| `serialNumber` | Permanent product identifier and primary key | Yes |
| `macAddress` | Wi-Fi station MAC and unique secondary lookup | Yes |
| `thingName` | Deterministic AWS Thing name; populate after registration or compute | After activation |
| `hardwareModel` | Stable uppercase model code, e.g. `RE5V1C` | Yes |
| `hardwareRevision` | PCB revision | Yes when available |
| `manufacturingBatch` | Factory lot/batch | Yes |
| `firmwareVersion` | Version flashed/last reported | Yes |
| `firmwareBuildHash` | Exact firmware image hash | Recommended |
| `localTlsCertFingerprint` | Fingerprint of per-device local HTTPS server certificate | Yes |
| `deviceAttestationPublicKey` | Public key used by backend to verify challenge signatures | Yes |
| `deviceAttestationKeyFingerprint` | Fingerprint of the per-device attestation public key | Yes |
| `factoryTestStatus` | `PASSED` / `FAILED` | Yes |
| `lifecycleStatus` | `AVAILABLE`, `ACTIVATING`, `REGISTERED`, `CLAIMED`, `RELEASE_PENDING`, `REVOKED`, `RETIRED` | Yes |
| `manufacturedAt` | Factory acceptance time | Yes |
| `createdAt` / `updatedAt` | Record audit timestamps | Yes |

Never store the local TLS private key, device-attestation private key, AWS operational private key, temporary claim private key, customer Wi-Fi password or Cognito password in this record. Store only the public attestation key and public certificate fingerprint required for verification.

## 3. Activation Session Record

Keep short-lived activation state separate from permanent factory inventory.

| Field | Meaning | Rule |
|---|---|---|
| `activationId` | Random identifier for one activation/recommission attempt | Backend generated |
| `sessionType` | `INITIAL_ACTIVATION` or `RECOMMISSION` | Determines cloud registration action |
| `serialNumber` | Product being activated | Set only after SoftAP discovery and identity validation |
| `macAddress` | Observed Wi-Fi station MAC | Must match factory inventory |
| `cognitoSub` | Authenticated user's Cognito `sub` | Derived from validated token |
| `status` | Pending, reserved, claim issued, registering, completed, failed or expired | Transactional state |
| `challengeNonceHash` | Hash of one-time backend challenge nonce | Do not persist plaintext after session |
| `localTlsCertFingerprint` | Local HTTPS server certificate fingerprint validated during discovery | Must match inventory |
| `deviceAttestationKeyFingerprint` | Fingerprint of separate device-attestation public key | Must match inventory |
| `deviceAuthStatus` | `PENDING`, `VERIFIED`, `FAILED` | Claim issuance requires verified device proof |
| `deviceProofVerifiedAt` | UTC timestamp of successful challenge signature verification | Required when verified |
| `verifiedAttestationKeyFingerprint` | Factory key fingerprint used to verify the device proof | Must match inventory |
| `expiresAt` | Reservation/session expiry | Cleanup must reconcile AWS resources before release |
| `createdAt` / `updatedAt` | Audit timestamps | Required |

Temporary AWS claim data and Wi-Fi credentials are transient. Do not store them in the activation table.

## 4. User-Device Ownership

V1 allows one active owner per device. Sharing/multiple owners is future scope.

| Field | Meaning |
|---|---|
| `serialNumber` | Reference to the product |
| `cognitoSub` | Cognito stable user identifier |
| `claimedAt` | UTC time of successful claim |
| `claimStatus` | `CLAIMED`, `RELEASE_PENDING`, `RELEASED` |
| `releaseId` | Backend release workflow identifier |
| `releasedAt` | UTC release completion |
| `releaseReason` | Resale, relocation, owner removal or support recovery |

Backend derives `cognitoSub` from a validated access token. Do not accept user IDs supplied independently by the app. Keep ownership history append-only and enforce one active owner per serial.

## 5. Application Settings

| Field | Meaning | System of record |
|---|---|---|
| `deviceName` | User-facing device name | Application DB |
| `locationName` | Customer-defined room/site label | Application DB |
| `inchingDefaultMs` | Default inching duration | Application DB, synchronized to device |
| `timeZone` | Schedule interpretation zone | Application DB, synchronized to device |
| `scheduleDefinitions` | Schedule rules | Application DB |
| `scheduleVersion` | Monotonically increasing revision | Application DB and device-reported applied version |

## 6. Operational Cache

`lastSeenAt`, cached `firmwareVersion`, connectivity and last-known relay state may be cached for list views. The AWS IoT Shadow and authenticated event stream remain the source for latest device-reported state.

## 7. Data That Must Not Be Stored Here

- Cognito passwords, password hashes or refresh tokens.
- AWS IAM credentials.
- Local provisioning private keys or AWS IoT private keys.
- Temporary Fleet Provisioning claim private keys after the activation operation.
- Customer Wi-Fi passwords in application tables.
- Expired activation grants or plaintext challenge nonces.

## 8. Lifecycle Transactions

| Event | Database action |
|---|---|
| Factory test passes | Create inventory by serial and unique MAC; set `AVAILABLE` |
| User starts Add Device | Validate Cognito token; create pending session without serial |
| App discovers device | Validate serial, MAC, local TLS certificate fingerprint, attestation-key fingerprint and factory status |
| Reservation succeeds | Atomically reserve serial for the verified Cognito `sub` |
| AWS `RegisterThing` succeeds | Record deterministic `thingName` and certificate association; set `REGISTERED` |
| Ownership commit succeeds | Create active owner association; set `CLAIMED`; complete activation session |
| Owner releases device | Verify current `sub`, revoke application command authorization and start physical cleanup |
| Release completes | Retain serial/Thing/certificate, release owner association and set `REGISTERED` |
| New owner recommissions | Create new activation session and owner association; normally retain Thing/certificate |
| Activation fails/expires | Reconcile AWS resources before releasing serial reservation |
| Device revoked/retired | Audit lifecycle change and disable/revoke certificate when appropriate |

## 9. Physical Database Choice

The logical model is independent of database engine. A relational database offers straightforward unique constraints and transactions for serial reservation and ownership. DynamoDB is also viable with carefully designed partition keys, secondary indexes and transactions. Database engine selection remains a deployment decision.
