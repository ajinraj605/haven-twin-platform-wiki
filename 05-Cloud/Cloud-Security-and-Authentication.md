# Cloud Security and Authentication

## 1. Security Objectives

The cloud architecture separates user identity, product identity, device authentication and authorization. A serial number, MAC address or SoftAP SSID identifies a product/interface or helps discovery; none is a credential.

## 2. User Login and Token Validation

### Amazon Cognito

- Cognito User Pools manage user registration, sign-in, password lifecycle, MFA options and token issuance.
- Use an OAuth 2.0 Authorization Code flow with PKCE for the native mobile app. Do not embed a Cognito app-client secret in the mobile binary.
- The app sends the Cognito **access token** as a Bearer token to backend APIs. The ID token is for identity claims/UI and is not the API authorization token in this design.
- Store tokens using platform-protected secure storage. Never store passwords, password hashes or refresh tokens in the application database.

### API authorization

- Configure an API Gateway JWT authorizer with the Cognito User Pool issuer, the app client ID/audience, and required OAuth scopes where used.
- The API Gateway JWT authorizer validates the JWT signature against Cognito JWKS and checks issuer, configured audience/client ID and time claims. Configure required OAuth scopes where applicable.
- Backend additionally requires a Cognito access token (`token_use=access`), checks required role/permission claims and derives the user key from the verified Cognito `sub`. Do not assume a generic API Gateway JWT authorizer alone enforces every Cognito-specific claim such as `token_use`.
- Never trust a user ID, owner value or role supplied independently in the request body. Invalid/expired tokens receive 401; authenticated users without permission receive 403.

## 3. Role-Based Access Control

V1 supports one active customer owner per device. Backend authorization checks the authenticated principal and active serial-to-owner association on every device-scoped request.

| Role | V1 status | Permissions |
|---|---|---|
| `OWNER` | Included | View/control owned device, update allowed settings and schedules, request release and transfer |
| `SUPPORT_ADMIN` | Restricted internal role; operational workflow must be enabled separately | Approved diagnostics and lifecycle support actions, always audited; no implicit access to every device |
| `INSTALLER` | Future/optional | Time-limited commissioning access only after a scoped grant is implemented |
| `MEMBER` / `VIEWER` | Future scope | Shared-device permissions; not enabled in V1 |

Customer ownership is stored in the application database. Internal support roles must come from a trusted identity/role source (for example a controlled Cognito group or separate workforce identity provider), never from a client-supplied field. Support actions require least privilege, audit logging and an approval path for ownership recovery or certificate revocation.

## 4. Device Identity and Authentication

### Product identity

- `serialNumber` is the permanent factory-assigned product identifier.
- `macAddress` is the Wi-Fi station interface address and a secondary hardware attribute.
- SoftAP SSID `HT_<MODEL>_<SERIAL>` is a discovery name, not a password.
- The serial is printed on the enclosure for service traceability. The customer does not type it into the app or scan the label. The serial is a Haven Twin product identifier, not an authentication factor or a claim of GS1/GTIN compliance.

### Local provisioning identities

- Each unit has two separate local identities installed during factory personalization: a TLS server key/certificate for the SoftAP HTTPS endpoint, and a device-attestation signing key used only for backend challenge proofs. They must never share a key pair.
- The per-device local HTTPS certificate contains three subject alternative names (SANs): the fixed SoftAP endpoint IP (`192.168.4.1`), a serial-derived LAN mDNS DNS name (`ht-<serial-lowercase>.local`), and `urn:haven-twin:device:<serialNumber>` as a URI SAN. The app validates the endpoint-specific IP or DNS SAN, the serial URI SAN and the manufacturer trust chain.
- During SoftAP setup, the app connects to the fixed IP endpoint. During normal LAN control, firmware advertises the serial-derived mDNS hostname and the app uses that DNS name for HTTPS. mDNS support and mobile local-network permissions must be verified on the production firmware and supported Android/iOS versions. Factory inventory stores the local TLS certificate fingerprint and the separate device-attestation public key/fingerprint.
- During activation, backend creates an unpredictable one-time challenge nonce. The separate device-attestation private key signs a versioned, domain-separated canonical payload containing the serial, activation ID, challenge nonce and requested operation. Backend verifies the signature using `deviceAttestationPublicKey` in factory inventory, checks the key fingerprint, and consumes the nonce once.
- Device accepts Wi-Fi credentials and temporary AWS claim material only through the validated TLS session and with a valid backend-signed activation grant bound to serial, activation ID, challenge nonce and expiry.
- Backend activation signing key is held by AWS KMS. Use an asymmetric ECDSA P-256/SHA-256 signing configuration if it is validated against the device crypto library. Firmware contains only the public verification key. The exact encoding and signature verification must be tested on the target build.
- The ESP8285 stores both local private keys in readable flash, so neither identity is hardware-protected. This remains a pilot risk and a production hardware gate.

### AWS IoT device identity

- Each activated physical device has its own operational AWS IoT X.509 certificate.
- Device connects to AWS IoT Core using MQTT over TLS with mutual certificate authentication.
- Operational private key is generated on the device from its own CSR flow and never sent to the app/backend. On ESP8285 it is software-stored and extractable; use a secure-capable MCU or secure element for production-level key protection.
- Temporary Fleet Provisioning claims are short-lived bootstrap credentials, not permanent device identities.

## 5. Fleet Provisioning Authorization

- Backend calls `CreateProvisioningClaim` only after Cognito authorization, local device identity verification, factory eligibility and atomic serial reservation.
- The backend IAM role is scoped to the required Fleet Provisioning template and operation.
- Mobile app does not receive AWS IAM credentials or direct permission to create Things/certificates/policies.
- The temporary claim policy permits only the required Fleet Provisioning MQTT operations and is separate from the operational device policy.
- Pre-provisioning Lambda checks serial, MAC, model, factory test status, `deviceAuthStatus=VERIFIED`, activation ID, Cognito-owner-bound reservation and expiry. It fails closed on lookup failure, timeout or mismatch.
- Provisioning template creates the Thing, associates the certificate and attaches the per-device policy.

## 6. AWS IoT Policy Model

Use two distinct policy stages. The temporary Fleet Provisioning claim policy exists only to enroll the device. The operational policy is attached to the permanent device certificate and restricts the device to its own Thing and resources.

### 6.1 Temporary claim policy

The temporary claim certificate is not attached to a Thing yet, so Thing policy variables are not available. Following the AWS trusted-user pattern, its policy allows broker connection and only the Fleet Provisioning MQTT request/response topics required by the CSR flow and selected template. The certificate is temporary and the claim expires after five minutes.

The following is a policy pattern; replace region, account and template name. It is deliberately separate from the operational policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["iot:Publish", "iot:Receive"],
      "Resource": [
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/certificates/create-from-csr/*",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/provisioning-templates/RE5V1C-Device-Provisioning/provision/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": [
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/certificates/create-from-csr/*",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/provisioning-templates/RE5V1C-Device-Provisioning/provision/*"
      ]
    }
  ]
}
```

Because the bootstrap policy cannot use Thing attachment variables, protect it with the short claim lifetime, tightly controlled template, server-side user authorization, monitoring and claim revocation procedures. Do not embed a reusable fleet claim certificate in factory firmware.

### 6.2 Permanent operational device policy

Each device connects with its AWS IoT Thing name as MQTT client ID and a unique operational X.509 certificate attached exclusively to that Thing. Apply the Thing attachment condition and Thing-name policy variable so the policy can be reused without granting cross-device access.

The following is a policy pattern, not a deployable policy file. Replace the region/account placeholders and provisioning topic namespace if the contract changes.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:REGION:ACCOUNT_ID:client/${iot:Connection.Thing.ThingName}",
      "Condition": {
        "Bool": {
          "iot:Connection.Thing.IsAttached": "true"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": [
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/haven/v1/devices/${iot:Connection.Thing.ThingName}/events",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/haven/v1/devices/${iot:Connection.Thing.ThingName}/status",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": [
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/haven/v1/devices/${iot:Connection.Thing.ThingName}/commands",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/haven/v1/devices/${iot:Connection.Thing.ThingName}/configuration",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/rejected",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/accepted",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/rejected",
        "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Receive",
      "Resource": [
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/haven/v1/devices/${iot:Connection.Thing.ThingName}/commands",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/haven/v1/devices/${iot:Connection.Thing.ThingName}/configuration",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/rejected",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/accepted",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/rejected",
        "arn:aws:iot:REGION:ACCOUNT_ID:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta"
      ]
    }
  ]
}
```

V1 uses the classic unnamed Device Shadow. The policy intentionally omits Shadow delete and `update/documents` permissions because the V1 device workflow does not require them. Add only exact topic ARNs when a confirmed feature needs them; do not grant broad `$aws/things/*` access.

The mobile app uses backend APIs for cloud operations in V1. It does not receive AWS IAM credentials or unrestricted IoT data-plane permissions. If direct mobile MQTT is introduced later, define a separate Cognito identity and resource-scoped IoT authorization model.

## 7. Encryption and Secret Handling

| Data path / data | Protection |
|---|---|
| App to backend | HTTPS with TLS 1.2 or later; validate server identity |
| Device to AWS IoT | MQTT over TLS with mutual X.509 authentication |
| App to device SoftAP | HTTPS to the fixed SoftAP IP with per-device certificate and IP SAN validation; do not send credentials over plain HTTP |
| App to device over home LAN | HTTPS to the serial-derived mDNS hostname with DNS SAN validation; mDNS and platform local-network permissions are validation gates |
| Backend activation grant | Asymmetrically signed by KMS; short expiry, one-time challenge binding and replay protection |
| Database and object storage | Encryption at rest using AWS-managed or customer-managed KMS keys as required |
| Backend secrets | Secrets Manager/secure parameter store and least-privilege IAM |
| Local HTTPS private key | Used only for local HTTPS server authentication; stored on device and extractable on ESP8285 |
| Device-attestation private key | Signs backend challenge proof; separate from TLS key; stored on device and extractable on ESP8285 |
| Device operational private key | Generated/stored on device; never transmitted; hardware protection is not available on ESP8285 |
| Temporary claim private key | Transient in memory and securely erased after certificate enrollment |
| Wi-Fi password | Transferred over verified TLS and stored only on device as operational configuration; extractable from ESP8285 flash |

Never write secrets to application logs, analytics, crash reports or support exports. Redact tokens, private keys, Wi-Fi passwords, temporary claim material and activation grants.

## 8. Audit and Monitoring

- CloudWatch logs/metrics for API authorization failures, activation failures, pre-provisioning denials, certificate issues, MQTT reconnects and rule failures.
- CloudTrail for changes to IAM roles, IoT policies, provisioning templates, certificates, Thing resources and KMS configuration.
- Alert on abnormal provisioning-claim creation, repeated hook rejection, duplicate serial attempts, certificate misuse and unusual device connection patterns.
- Maintain audit records using serial, activation ID, Cognito `sub`, actor, operation, timestamp and result. Do not include secrets.

## 9. Security Release Gates

- Validate the local TLS server certificate on the SoftAP IP and serial-derived mDNS DNS name, plus the separate device-attestation challenge signature, on the actual ESP8285 build.
- Test backend-signed grant validation, serial/challenge binding, expiry and replay rejection.
- Test Wi-Fi and AWS temporary-claim transfer without plaintext exposure.
- Verify certificate key generation, AWS IoT TLS handshake and MQTT policy on the exact firmware build.
- Complete threat review and physical extraction assessment for ESP8285. Obtain formal pilot risk acceptance or migrate to secure hardware before production.
- Test authorization for owner, support and unauthenticated callers, including cross-device IDOR attempts.
- Verify mDNS advertisement, Android/iOS local-network permissions and HTTPS hostname validation on the production hardware and supported app OS versions.
- Test certificate rotation/revocation, ownership transfer, device retirement and recovery procedures.

### References

- [AWS API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [AWS IoT authorization](https://docs.aws.amazon.com/iot/latest/developerguide/iot-authorization.html)
- [AWS IoT security best practices](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [AWS Fleet Provisioning by trusted user](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html)
- [AWS Thing policy variables](https://docs.aws.amazon.com/iot/latest/developerguide/thing-policy-variables.html)
- [AWS security best practices for AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [Apple Wi-Fi configuration and user approval](https://developer.apple.com/documentation/networkextension/wi-fi-configuration)
- [Android Wi-Fi NetworkSpecifier](https://developer.android.com/reference/android/net/wifi/WifiNetworkSpecifier.Builder)
- [Espressif ESP8285 flash-encryption limitation](https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/security.html)
