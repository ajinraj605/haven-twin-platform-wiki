# Cloud Device Provisioning

## 1. Purpose

This page defines the AWS-side Fleet Provisioning resources used for first customer activation. See [Device Activation and Claiming](Device-Activation-and-Claiming) for the complete user/device sequence and [Cloud Security and Authentication](Cloud-Security-and-Authentication) for security controls.

## 2. Environment Resources

1. AWS IoT Fleet Provisioning template for the RE5V1C hardware family.
2. Fleet Provisioning provisioning role trusted by AWS IoT and scoped to required Thing, certificate and policy actions.
3. Backend IAM role permitted to call `iot:CreateProvisioningClaim` for the named provisioning template only.
4. Pre-provisioning Lambda hook to validate serial, MAC, model, factory status and active reservation.
5. Backend APIs for activation sessions, factory inventory lookup, atomic serial reservation, claim issuance and activation status.
6. AWS KMS asymmetric signing key for short-lived device-bound activation grants.
7. Operational AWS IoT policy for per-device custom topics and the classic Device Shadow topics.

## 3. Activation Sequence

| Stage | Operation | Result |
|---|---|---|
| User authentication | API Gateway validates the Cognito access token before creating an activation session | Verified Cognito `sub` |
| SoftAP discovery | App joins the model-prefix SoftAP, validates the local HTTPS certificate and reads the device-information endpoint | Authenticated serial, MAC, model and attestation-key fingerprint |
| Factory eligibility | Backend matches serial, MAC, local TLS certificate fingerprint and device-attestation key fingerprint to factory inventory | Eligible factory unit |
| Device proof | Backend challenge is signed by the device-attestation key and verified against the factory public key | Proof that the connecting unit holds the registered device key |
| Reserve | Backend atomically reserves `serialNumber` for the authenticated user and activation session | One active activation attempt |
| Grant | KMS signs a short-lived activation grant bound to serial, activation ID and challenge | Device-bound grant |
| Temporary claim | Backend calls `CreateProvisioningClaim` using its restricted IAM role | Temporary AWS claim certificate and private key |
| Transfer | App forwards Wi-Fi, signed grant and temporary claim to device over validated local TLS | Device has temporary activation material |
| Certificate | Device creates an operational-key CSR and calls `CreateCertificateFromCsr` using the temporary claim | Permanent certificate and certificate ownership token |
| Register | Device calls `RegisterThing` with the template parameters below | Pre-provisioning hook validates activation |
| Create Thing | AWS provisioning template creates the Thing, associates the certificate and attaches the operational policy | Registered AWS IoT identity |
| Finalize | Backend verifies Thing/certificate association and commits ownership | Activation complete |

## 4. RegisterThing Template Parameters

The platform uses these Fleet Provisioning template parameters. The parameter names are part of the template contract and must match the device's `RegisterThing` request exactly. The MQTT `RegisterThing` request payload contains both the `certificateOwnershipToken` returned by `CreateCertificateFromCsr` and the `parameters` map shown below; the ownership token is not a template parameter.

| Parameter | Value | Validation |
|---|---|---|
| `ThingName` | `HT_<MODEL>_<SERIAL>` | Must equal the deterministic value recomputed from factory inventory |
| `serialNumber` | Factory serial | Must exist and be eligible in inventory |
| `macAddress` | Reported Wi-Fi station MAC | Must match the serial's active factory MAC mapping |
| `hardwareModel` | Approved model code | Must match inventory and selected template |
| `activationId` | Backend activation session ID | Must be unexpired, reserved for the same serial and Cognito `sub` |

Example:

```text
ThingName = HT_RE5V1C_7K4M2Q8V9P3D6X1Z
serialNumber = 7K4M2Q8V9P3D6X1Z
macAddress = A4:C1:38:12:34:56
hardwareModel = RE5V1C
activationId = <activation-session-id>
```

The backend computes the expected Thing name and includes it in the signed activation grant. The device independently recomputes it from its factory-written model and serial and rejects a mismatch before calling `RegisterThing`. The pre-provisioning hook independently recomputes the value from the factory record. AWS Thing names are immutable after creation, so this rule must be fixed before rollout.

The MQTT request envelope for the V1 JSON format is:

```json
{
  "certificateOwnershipToken": "<token-returned-by-CreateCertificateFromCsr>",
  "parameters": {
    "ThingName": "HT_RE5V1C_7K4M2Q8V9P3D6X1Z",
    "serialNumber": "7K4M2Q8V9P3D6X1Z",
    "macAddress": "A4:C1:38:12:34:56",
    "hardwareModel": "RE5V1C",
    "activationId": "<activation-session-id>"
  }
}
```

The request is published to `$aws/provisioning-templates/RE5V1C-Device-Provisioning/provision/json` only after subscribing to its `/accepted` and `/rejected` topics. The `certificateOwnershipToken` belongs in the request envelope, not inside the `parameters` map.

## 5. AWS Expiry Rules

- Temporary provisioning claim returned by `CreateProvisioningClaim` expires after five minutes. Device certificate enrollment must begin and complete within the claim's validity window.
- The `certificateOwnershipToken` returned from `CreateCertificateFromCsr` expires after one hour. `RegisterThing` must complete before this token expires.
- The platform activation grant and challenge have their own application-configured shorter expiry and replay protection.

Do not describe these expiries as one shared timer.

## 6. Pre-Provisioning Hook

The hook is invoked by AWS IoT during `RegisterThing`. Its Lambda resource policy must allow the AWS IoT service principal to invoke only this hook, constrained with the relevant `source-arn` and/or `source-account` to prevent a confused-deputy path. The hook must fail closed unless all required checks succeed:

- `serialNumber` exists in factory inventory and is eligible for activation.
- Supplied `ThingName` equals `HT_<hardwareModel>_<serialNumber>` from the trusted factory record.
- `macAddress` matches the current serial-to-MAC mapping.
- `hardwareModel` matches the factory record and selected template.
- Factory test status is `PASSED` and lifecycle state is eligible.
- `activationId` has a matching backend session with `deviceAuthStatus=VERIFIED`.
- The reservation is active, unexpired and bound to the same serial and Cognito `sub`.
- No conflicting Thing, certificate or active owner exists for first activation.

The backend must have verified the local TLS identity and device-attestation challenge before issuing the claim. The hook checks the durable verification result and activation reservation; it must not trust a caller-supplied boolean or the MAC/serial alone. For `CreateCertificateFromCsr` using JSON, firmware subscribes to `$aws/certificates/create-from-csr/json/accepted` and `$aws/certificates/create-from-csr/json/rejected` before publishing to `$aws/certificates/create-from-csr/json`. For `RegisterThing` using JSON, it subscribes to `$aws/provisioning-templates/RE5V1C-Device-Provisioning/provision/json/accepted` and the corresponding `/rejected` topic before publishing to the `/provision/json` request topic. If CBOR is selected instead, use `cbor` consistently in the request and response topic names. AWS requires response subscriptions before publishing, or the device may miss the response.

AWS documents a five-second pre-provisioning hook response timeout. Keep inventory/session lookups bounded. If the database or verification service is unavailable, deny provisioning and retry later; never bypass validation.

## 7. IAM Boundaries

- Backend activation role: only `CreateProvisioningClaim` for the named template plus required application data access.
- Fleet Provisioning role: only AWS IoT resources required by the provisioning template.
- Pre-provisioning Lambda role: read factory inventory and activation reservation; no broad administrative permissions.
- Mobile app: no AWS IAM credentials and no direct ability to create Things, certificates or policies.
- Device: temporary claim policy is bootstrap-only; operational certificate receives the per-Thing operational policy.

## 8. Ownership Transfer

Normal owner transfer does not create a new Thing or operational certificate. It retains the Thing name derived from the permanent serial and updates the application owner association after authenticated release and recommissioning. Reissue or revoke certificates only for compromise, hardware replacement or formal credential rotation.

### References

- [Fleet Provisioning by trusted user](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html)
- [AWS provisioning templates](https://docs.aws.amazon.com/iot/latest/developerguide/provision-template.html)
- [AWS pre-provisioning hooks](https://docs.aws.amazon.com/iot/latest/developerguide/pre-provisioning-hook.html)
- [AWS Device provisioning MQTT API](https://docs.aws.amazon.com/iot/latest/developerguide/fleet-provision-api.html)
- [AWS CreateProvisioningClaim API](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateProvisioningClaim.html)
- [AWS CreateThing API](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateThing.html)
- [AWS Thing policy variables](https://docs.aws.amazon.com/iot/latest/developerguide/thing-policy-variables.html)
