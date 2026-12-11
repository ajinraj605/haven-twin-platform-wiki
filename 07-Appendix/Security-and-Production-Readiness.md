# Security and Production Readiness

## 1. Security Baseline

| Area | V1 design |
|---|---|
| User identity | Amazon Cognito; API Gateway validates signed access tokens |
| Product identity | Permanent factory `serialNumber` |
| Network identity | Wi-Fi station `macAddress`, secondary attribute |
| Local provisioning | Per-device TLS server certificate plus separate device-attestation signing key; signed activation grant |
| AWS device identity | Unique AWS IoT X.509 certificate per unit |
| Device/cloud transport | MQTT over TLS with mutual certificate authentication |
| Authorization | Backend owner checks and per-device AWS IoT policy |
| Key management | AWS KMS protects backend grant-signing key; device keys remain device-side |
| Secret handling | No private keys, Wi-Fi passwords, JWTs or temporary claim secrets in logs |

## 2. Serial and SSID Security

- Serial number is public product metadata, not a secret or password.
- SSID `HT_<MODEL>_<SERIAL>` is discovery metadata and is broadcast during setup.
- The enclosure serial label is for service traceability; it is not used as an onboarding credential.
- App does not ask the customer to type the serial, scan a QR or enter a setup code.
- MAC is public and can be spoofed; it is a secondary device attribute only.

## 3. Local SoftAP Trust

The temporary SoftAP is a transport, not a trust boundary by itself. The device-information and provisioning endpoints use HTTPS with a per-device local TLS certificate. The app validates the certificate chain and serial binding. A separate device-attestation key signs backend challenge payloads; the backend verifies that signature with the public key stored in factory inventory. Backend creates a short-lived activation grant signed by KMS and bound to serial, one-time challenge nonce, activation ID and expiry. The device validates this grant before accepting Wi-Fi credentials or AWS claim material.

An open SSID can still be joined by nearby clients. Firmware must limit setup duration and concurrent connections, rate-limit requests and reject provisioning operations without the signed grant. Plain HTTP must not carry Wi-Fi credentials or AWS claim keys.

## 4. Device Key Lifecycle

There are two separate certificate roles:

1. **Local HTTPS server certificate:** installed at factory and used only to authenticate the local HTTPS endpoint. Its public certificate/fingerprint is registered against the serial in factory inventory.
2. **Device-attestation key pair:** separate from the TLS key. Its public key is registered in factory inventory and its private key signs one-time backend challenges.
3. **AWS IoT operational certificate:** created during first activation from a device-generated CSR and used for MQTT mutual TLS.

The two identities are not interchangeable. The temporary AWS Fleet Provisioning claim is short-lived and is not a permanent certificate.

## 5. ESP8285 Hardware Limitation

ESP8285 does not support flash encryption. Software-held local TLS, device-attestation and AWS private keys stored in normal flash can be extracted with physical access. The local TLS approach and AWS CSR/TLS support must be proven on the exact firmware/board revision. Do not claim non-exportable keys, secure boot or encrypted flash on this hardware without implementation evidence.

For production fleets exposed to meaningful physical attacks, move to a secure-capable MCU with supported secure boot/flash encryption or add an appropriate secure element. A serial number—even a random one—does not compensate for missing cryptographic hardware identity protection.

## 6. Cloud and API Controls

- API Gateway validates Cognito access tokens using issuer, signature, client ID/audience, expiry and scopes/token-use.
- Backend derives `cognitoSub` from validated claims and checks active ownership on every device-scoped operation.
- V1 uses one active owner. Support/admin permissions are separate and audited. Shared member roles are future scope.
- Backend activation role can call `CreateProvisioningClaim` only for the intended template.
- Fleet Provisioning pre-provision hook verifies serial, MAC, model, factory status and reservation. It fails closed.
- Device operational IoT policy scopes connect to Thing name and MQTT publish/subscribe/receive to that Thing's topic and Shadow resources.
- Mobile app holds no AWS IAM keys and cannot create Things or policies directly.
- Use KMS for backend signing, secure secret storage for backend configuration and encryption at rest for database/object storage.

## 7. Release Gates

- Verify serial generator uniqueness, label accuracy, and SoftAP SSID byte length.
- Test local TLS certificate validation, including serial mismatch and invalid chain rejection. Test device-attestation signatures against the factory-registered device-attestation public key and reject wrong-key, expired and replayed challenge proofs.
- Test signed grant expiry, serial/session binding and replay rejection.
- Test Android/iOS connection approval and local routing.
- Verify TLS server and AWS MQTT TLS/CSR fit within ESP8285 RAM and flash constraints.
- Evaluate physical extraction of local and AWS private keys on the exact board.
- Obtain security-owner risk acceptance for RE5V1C pilot or approve secure hardware for production.
- Test Cognito authorization, role boundaries, IDOR prevention and cross-device access denial.
- Test provisioning role, template and pre-provision hook with incorrect/missing serial, MAC and activation ID.
- Test key rotation, certificate revocation, factory reset and ownership transfer.

### References

- [Espressif security FAQ](https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/security.html)
- [AWS IoT security best practices](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)
- [AWS API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
