# Device Activation and Claiming

## 1. Purpose

This page defines how the mobile app discovers a factory-prepared device, securely configures Wi-Fi, obtains a temporary AWS Fleet Provisioning claim and activates the device's permanent AWS IoT identity.

The customer does not enter the serial number, MAC address or any setup code. The app discovers the SoftAP using its SSID prefix and obtains the authoritative product identity from the authenticated local device-information endpoint.

The backend challenge nonce described below is a short-lived cryptographic protocol value exchanged automatically between the app, device and backend. It is never printed, typed, scanned or shown as a customer setup code.

## 2. Preconditions

- Customer has an authenticated Amazon Cognito session.
- Factory inventory contains a passing, available record for the serial.
- Device has a unique local HTTPS server certificate and a separate device-attestation signing key installed at factory.
- Device firmware has the local HTTPS server key, separate attestation private key and pinned backend activation-grant public key.
- AWS Fleet Provisioning template, IAM provisioning role, backend permission and pre-provisioning hook are deployed.
- Phone can reach backend HTTPS while attached to the device SoftAP, typically using cellular data. If the OS cannot keep both paths available, app pauses and resumes without starting a second activation.

## 3. SoftAP Discovery and Local Authentication

1. Customer signs in and selects **Add Device**.
2. App creates a pending activation session for the Cognito-authenticated user.
3. Customer long-presses the physical setup button after normal startup.
4. Firmware opens a temporary open SoftAP named `HT_<MODEL>_<SERIAL>`, for example `HT_RE5V1C_7K4M2Q8V9P3D6X1Z`. The SSID has no shared onboarding password; local HTTPS certificate validation and the backend challenge/grant flow provide device authentication and provisioning authorization.
5. App requests a connection using the model prefix. Android uses `WifiNetworkSpecifier` with an SSID prefix pattern and OS approval. iOS uses `NEHotspotConfiguration` with the known SSID prefix and `joinOnce`; iOS requires user approval. System Wi-Fi Settings is a fallback.
6. The app uses the SSID prefix only to discover the setup network, then calls `GET /provisioning/device-info` over HTTPS. The authenticated endpoint is the authoritative source of the serial; the app does not depend on reading the full SSID on every mobile OS. The endpoint returns `serialNumber`, `macAddress`, `hardwareModel`, `hardwareRevision`, `firmwareVersion`. The app obtains the local TLS certificate fingerprint from the validated TLS connection and reads the device-attestation key fingerprint from the authenticated endpoint.
7. The app validates the local TLS certificate against the embedded manufacturing trust root, checks the serial URI SAN against `serialNumber`, and checks the IP SAN for the SoftAP endpoint. The local TLS key is used only for HTTPS server authentication; a separate device-attestation key is used for challenge signatures. The endpoint response alone is not trusted before TLS identity validation.
8. The app sends `serialNumber`, `macAddress`, local TLS certificate fingerprint, device-attestation key fingerprint and activation ID to the backend with the Cognito access token.
9. Backend verifies the user, matches serial, MAC, local TLS certificate fingerprint and device-attestation key fingerprint to factory inventory, and confirms that the serial is available. It then returns a short-lived, one-time challenge nonce.

The serial printed on the enclosure is for service traceability only. It also forms the SoftAP SSID suffix, but the app reads the authoritative value over authenticated HTTPS. The app does not ask the user to type or scan it. If multiple matching SoftAPs are nearby, the app displays the serial obtained from the authenticated endpoint so the user can visually confirm the intended enclosure. The SSID and serial are public identifiers, not secrets. The open SoftAP can be joined by nearby clients; firmware must limit the setup window, concurrent stations and request rate, and must not disclose or accept sensitive provisioning data until local TLS identity and backend grant checks succeed.

## 4. End-to-End Activation Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant App as Mobile App
    participant Cognito as Amazon Cognito
    participant OS as Mobile OS
    participant Device as RE5V1C
    participant API as Backend API
    participant JWT as JWT Authorizer
    participant DB as Application DB
    participant KMS as AWS KMS
    participant IoT as AWS IoT Core
    participant Hook as Pre-provisioning Lambda

    Customer->>App: Sign in and select Add Device
    App->>Cognito: Authenticate
    Cognito-->>App: Return access token
    App->>API: Create pending activation
    API->>JWT: Validate Cognito access token
    JWT-->>API: Verified Cognito sub
    API->>DB: Create pending session
    DB-->>API: Return activation ID
    API-->>App: Return activation ID

    Customer->>Device: Long-press setup button
    Device->>Device: Start temporary SoftAP
    Device-->>OS: Advertise HT model serial SSID
    App->>OS: Request connection by SSID prefix
    OS-->>Customer: Request system approval
    Customer->>OS: Approve connection
    OS-->>App: Local network connected
    App->>Device: HTTPS GET device-info
    Device-->>App: Return serial MAC model revision firmware and attestation key fingerprint
    App->>App: Validate TLS chain and serial URI SAN
    App->>API: Submit serial MAC TLS fingerprint attestation key fingerprint and activation ID
    API->>DB: Match inventory and check availability
    DB-->>API: Return eligible factory record
    API-->>App: Return one-time 128-bit challenge nonce
    App->>Device: Forward challenge nonce over local TLS
    Device-->>App: Return signed device challenge proof
    App->>API: Submit signed device proof
    API->>API: Verify signature with device-attestation public key
    API->>DB: Atomically reserve serial for Cognito sub
    DB-->>API: Confirm reservation
    API->>KMS: Sign grant with serial and derived ThingName
    KMS-->>API: Return signature
    API->>IoT: CreateProvisioningClaim using backend IAM role
    IoT-->>API: Return temporary claim certificate and key
    API-->>App: Return signed grant and temporary claim
    App->>Device: HTTPS transfer Wi-Fi and temporary claim
    Device->>Device: Verify grant serial ThingName challenge and expiry
    Device->>Device: Store Wi-Fi and temporary claim in memory
    Device->>Device: Join customer Wi-Fi
    Device->>IoT: MQTT TLS connect with temporary claim
    Device->>IoT: Subscribe create-from-csr JSON accepted and rejected topics
    Device->>IoT: Publish CSR to create-from-csr JSON request topic
    IoT-->>Device: Return permanent certificate and ownership token
    Device->>IoT: Subscribe template provision JSON accepted and rejected topics
    Device->>IoT: Publish RegisterThing envelope with ownership token and parameters
    IoT->>Hook: Validate provisioning parameters
    Hook->>DB: Check factory record and active reservation
    DB-->>Hook: Return allow or deny
    Hook-->>IoT: Return provisioning decision
    IoT->>IoT: Apply template and create Thing
    IoT-->>Device: Return registered Thing name
    Device->>Device: Store permanent key and certificate
    Device->>Device: Clear temporary claim material
    Device->>IoT: Reconnect with permanent certificate
    Device->>IoT: Publish first status and Shadow report
    IoT-->>API: Deliver authenticated activation event
    API->>DB: Finalize Thing and owner association
    DB-->>API: Mark activation complete
    App->>API: Poll activation status
    API-->>App: Return activation complete
```

## 5. Activation Details

### 5.1 User authentication

The app authenticates with Cognito and sends the access token to API Gateway. The API Gateway JWT authorizer validates signature, issuer, configured audience/app client and time claims, plus configured scopes where applicable. Backend additionally checks the Cognito access-token `token_use` claim, required permissions and verified `sub`; it never trusts a user ID supplied separately by the app.

### 5.2 Device discovery and authorization

- SSID is the discovery hint: `HT_<MODEL>_<SERIAL>`.
- HTTPS device-info is authoritative for serial, MAC, model, hardware revision and firmware version.
- The local HTTPS certificate must chain to the manufacturer trust root embedded in the app, include the expected SoftAP IP SAN and contain a serial URI SAN matching the endpoint response. Challenge signatures use a separate device-attestation key.
- Backend matches serial to factory inventory and checks the reported MAC, local TLS certificate fingerprint and attestation-key fingerprint against stored values.
- Backend generates an unpredictable 128-bit challenge nonce and stores only its hash with a short expiry. The app forwards the challenge to the device over the validated local TLS session. The device signs a versioned, domain-separated canonical payload containing `serialNumber`, `activationId`, `challengeNonce` and the requested operation using its separate factory-installed device-attestation private key. Backend verifies the signature with `deviceAttestationPublicKey` from factory inventory, atomically consumes the challenge and reserves the serial only if lifecycle state is `AVAILABLE`. Use a deterministic, unambiguous encoding and validate ECDSA P-256/SHA-256 support on the target firmware before release.

### 5.3 Activation grant and temporary claim

After reservation, backend signs a short-lived grant using an asymmetric signing key in AWS KMS. Grant fields include `serialNumber`, derived `thingName`, `hardwareModel`, `macAddress`, `activationId`, `challengeNonce`, authorized operation, expiry and a unique grant ID. Device recomputes `thingName` from its factory-written model code and serial and rejects any mismatch. The device has only the public verification key. The grant is not printed, user-visible or a permanent device secret.

Backend calls AWS IoT `CreateProvisioningClaim` using a restricted IAM role for the named provisioning template. The temporary claim certificate/private key is returned to the app and transferred to the device over the verified local TLS channel. The app/backend must not log or persist the temporary private key.

AWS specifies that the temporary claim expires after five minutes. The device must obtain its permanent certificate within the temporary claim connection window. The `certificateOwnershipToken` returned with the permanent certificate has a separate one-hour expiry and `RegisterThing` must complete before it expires.

### 5.4 Wi-Fi and permanent AWS certificate

The device validates the signed grant, serial, model code, derived Thing name, challenge nonce and expiry, then accepts the Wi-Fi credentials and temporary claim. It joins the customer's Wi-Fi and connects to AWS IoT using the temporary claim. It generates a new operational private key on-device and creates a CSR. For the `CreateCertificateFromCsr` MQTT request, firmware first subscribes to the JSON `/accepted` and `/rejected` response topics, then publishes the CSR request. It stores the returned certificate and `certificateOwnershipToken` temporarily.

For `RegisterThing`, firmware first subscribes to the provisioning template's JSON `/accepted` and `/rejected` response topics, then publishes the request. The request payload must include the `certificateOwnershipToken` and the exact `ThingName`, `serialNumber`, `macAddress`, `hardwareModel` and `activationId` template parameters defined in [Cloud Device Provisioning](Cloud-Device-Provisioning). The one-hour ownership token must still be valid when `RegisterThing` completes.

The provisioning template creates the AWS IoT Thing, activates/associates the certificate and attaches the least-privilege device policy. After registration, firmware stores the operational certificate and device-generated private key, deletes temporary claim material and reconnects with the permanent identity.

### 5.5 Ownership commit

The backend commits the Cognito `sub` to serial-number association only after it verifies the AWS Thing and certificate association and receives/validates the device's authenticated activation event. The operation is idempotent; retrying an activation must not create duplicate Things or active owners.

## 6. Failure and Recovery

| Failure | Behaviour |
|---|---|
| Unknown serial | Reject and record a security event; do not issue a claim |
| Serial/MAC/TLS-certificate/attestation-key mismatch | Reject and quarantine the inventory record for investigation |
| Serial already claimed | Reject initial claim; direct the user to the ownership transfer/recovery workflow |
| Reservation conflict | Return device-busy status; do not issue another claim |
| SoftAP timeout | Require a new physical-button action; do not open SoftAP automatically |
| Temporary claim expiry | Discard it and start a new authorized activation attempt |
| Certificate or registration failure | Keep activation pending/failed; reconcile AWS resources before releasing reservation |
| App loses internet | Preserve activation ID and local session, then resume backend calls; never create a second activation silently |

## 7. Security Rules

- Serial number, MAC address and SSID are identifiers, not secrets.
- Do not use MAC-only lookup as proof of device authenticity.
- Do not send Wi-Fi credentials or temporary AWS claim keys over plain HTTP.
- Do not accept configuration without a valid backend-signed grant bound to serial, challenge nonce and expiry.
- Limit SoftAP lifetime and connected stations. Do not trigger SoftAP from a button held during boot.
- Clear temporary claim and grant material after success, failure or expiry.
- Device private keys must never be returned to the app or backend.

See [Cloud Device Provisioning](Cloud-Device-Provisioning) for AWS resources and [Cloud Security and Authentication](Cloud-Security-and-Authentication) for trust boundaries.
