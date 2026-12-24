# Cloud End-to-End Flow

## 1. Purpose

This page describes how manufacturing, user authentication, device activation, normal control, state synchronization and ownership transfer interact across the platform. The service topology is in [Cloud Architecture Diagram](Cloud-Architecture-Diagram). Detailed identity schemas remain in [Thing Registry](IoT-Thing-Registry-and-Identity) and [Database Schema](Database-Schema). The mobile-facing steps and proposed REST routes are summarized in [Mobile App Workflow](Mobile-App-Workflow) and [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference).

## 2. Manufacturing and Registration

1. Manufacturing service assigns a unique permanent `serialNumber` and reads the device Wi-Fi station `macAddress`.
2. Fixture flashes firmware, writes serial/model configuration, installs a per-device local HTTPS server certificate and provisions a separate device-attestation signing key.
3. Manufacturing service stores serial, MAC, model/revision, local TLS certificate fingerprint, device-attestation public key/fingerprint, firmware build and test result in factory inventory.
4. The serial is printed on the enclosure for service and asset traceability. The customer never needs to enter or scan it; the app later discovers it automatically over SoftAP and reads it from the authenticated local endpoint.
5. No customer AWS IoT Thing or permanent AWS IoT certificate is created at this stage.

## 3. Customer Activation

1. Customer signs in through Amazon Cognito. The app obtains an access token.
2. Customer selects Add Device and long-presses the physical setup button.
3. Firmware opens SoftAP with SSID `HT_<MODEL>_<SERIAL>`.
4. App discovers the network by model prefix, asks the mobile OS to join and validates the local TLS certificate against the embedded manufacturer trust root, including the SoftAP IP SAN and serial URI SAN.
5. App reads serial, MAC, model, hardware revision, firmware version and the device-attestation key fingerprint from the authenticated HTTPS device-information endpoint. The app reads the local TLS certificate fingerprint from the validated TLS session; it does not depend on reading the full SSID on every mobile OS.
6. App sends the discovered device data and Cognito access token to API Gateway. The customer does not type the serial or MAC.
7. API Gateway validates the Cognito JWT. Backend uses the verified `sub`, matches serial, MAC, local TLS certificate fingerprint and device-attestation key fingerprint to factory inventory, and checks that the device is eligible and unclaimed.
8. Backend returns a fresh, unpredictable 128-bit challenge nonce with a short expiry. It stores only the challenge hash and binds it to the activation session.
9. App forwards the challenge to the device over local TLS. The device signs a versioned, domain-separated canonical payload containing `serialNumber`, `activationId`, `challengeNonce` and the requested operation using its separate factory-installed device-attestation private key.
10. App submits the signed proof. Backend verifies the signature using `deviceAttestationPublicKey` from factory inventory, atomically consumes the challenge and reserves the serial for the authenticated Cognito `sub`.
11. Backend derives `ThingName = HT_<MODEL>_<SERIAL>`, signs it into a short-lived activation grant with AWS KMS and obtains a temporary AWS Fleet Provisioning claim using a narrowly scoped IAM role.
12. Backend returns the signed grant and temporary claim to the app over HTTPS. The app transfers these, together with home Wi-Fi credentials, to the device over the validated local TLS connection.
13. Device verifies the grant and its ThingName, joins home Wi-Fi, opens an MQTT/TLS connection to AWS IoT using the temporary claim and submits a device-generated CSR.
14. Before each Fleet Provisioning MQTT request, firmware subscribes to that operation's `/accepted` and `/rejected` response topics. Device sends its CSR to `CreateCertificateFromCsr` and receives the AWS-issued certificate plus a `certificateOwnershipToken`. It then calls `RegisterThing` with that ownership token in the request envelope and the exact template parameters documented in [Cloud Device Provisioning](Cloud-Device-Provisioning), including the derived `ThingName`, serial, MAC, model and activation ID. The pre-provisioning hook independently verifies the exact values.
15. AWS invokes the pre-provisioning hook. The hook validates the factory record, exact serial-to-MAC mapping, model, `deviceAuthStatus=VERIFIED`, Cognito-owner-bound reservation and activation expiry. It rejects by default on missing or mismatched data.
16. If approved, the provisioning template creates the Thing named `HT_<MODEL>_<SERIAL>`, associates the certificate and attaches the device policy.
17. Device stores its operational identity, clears temporary claim data, reconnects using the permanent certificate and publishes an authenticated activation/status event.
18. Backend verifies the Thing/certificate association and completes the serial-to-Cognito ownership record. App receives activation completion by polling the backend or an equivalent status API.

## 4. Timing and Expiry

- `CreateProvisioningClaim` returns a temporary claim that expires after five minutes. The device must complete the temporary-claim certificate enrollment sequence within the AWS-defined window.
- `CreateCertificateFromCsr` returns a `certificateOwnershipToken` with a separate one-hour expiry. `RegisterThing` must complete before that token expires.
- The backend activation grant has its own shorter application-configured expiry and is bound to `serialNumber`, `activationId`, `challengeNonce` and allowed operation.
- The challenge nonce is one-time, short-lived and consumed atomically. Expired or replayed challenges are rejected.
- Reservation expiry must not blindly free a serial if AWS may already have created a Thing or certificate. Backend recovery first reconciles AWS resource state.

## 5. Normal Device Communication

### Local control

When app and device share a reachable LAN, the app resolves the device through its serial-derived mDNS hostname `ht-<serial-lowercase>.local` and sends commands directly to the device's local HTTPS API. This path is independent of internet, Cognito token refresh and AWS IoT availability. Firmware must advertise the name and the local TLS certificate must contain the matching DNS SAN; validate this on supported mobile OS versions. Local API authorization uses the per-device local authorization/session mechanism; serial and MAC alone never grant control.

### Remote control

1. App sends a command request to the backend with its Cognito access token.
2. API Gateway validates the token.
3. Backend checks the authenticated `sub` has an active owner association for the requested `serialNumber`.
4. Backend resolves the stored `thingName` and publishes a command to the device's command topic through AWS IoT Core.
5. Device receives the command over MQTT/TLS, validates command ID and operation, and passes it to the common relay handler.
6. Device publishes an acknowledgement/event and updates Shadow reported relay state.

The app does not hold AWS IAM credentials and does not receive unrestricted IoT topic permissions in this architecture.

## 6. Configuration and Shadow Synchronization

- Application DB is the source of truth for schedules, device names and locations. Device settings and reported state live in the Device Shadow and are not mirrored into the database.
- Backend publishes a versioned configuration snapshot and updates Shadow desired configuration where appropriate.
- Device validates and persists the new revision, then reports the applied version.
- Device Shadow `reported` state reflects what the device last reported, not a guarantee about physical equipment beyond available sensors.
- One-shot relay ON/OFF/inching actions use command messages with unique `commandId` values, not retained desired-state fields.
- A local LAN action updates device-reported state. If cloud is unavailable, device retains the latest state/revision and publishes it after reconnect.
- Reconciliation uses Shadow versions and configuration revisions. A stale desired value must not silently override a newer local operation.

## 7. Event Processing

AWS IoT Rules route selected device events (activation, command completion, release, recommission) to backend handlers. Handlers validate topic/Thing association, event ID and expected lifecycle transition before updating the database. Duplicate event delivery must be idempotent. SQS is optional for downstream asynchronous work but is not required in synchronous relay command delivery.

## 8. Ownership Transfer

1. Current owner requests release through authenticated backend API.
2. Backend immediately denies further app commands from the old owner and creates a release session.
3. Device acknowledges the release session, clears customer Wi-Fi and customer-specific settings, but retains factory serial, local HTTPS and device-attestation identities, AWS Thing and healthy operational certificate.
4. Backend marks the previous ownership record released and the device unowned.
5. New owner repeats SoftAP recommissioning. Backend verifies a one-time challenge proof and authorizes the new Wi-Fi configuration. Normal transfer does not create another Thing or permanent certificate.
6. If certificate is compromised or device is replaced, use an audited certificate rotation/replacement workflow instead of ordinary transfer.

## 9. Recovery and Observability

- Use CloudWatch logs/metrics for activation failures, hook denials, certificate registration errors, MQTT connection churn and event-handler failures.
- Use CloudTrail for AWS control-plane administration and provisioning-role changes.
- Never log Wi-Fi passwords, private keys, temporary claim private keys, user tokens or signed activation grant contents.
- Maintain an activation audit trail by activation ID and serial without retaining secrets.
