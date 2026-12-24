# Device Ownership and Deprovisioning

## 1. Purpose

This page defines how a device is released by one customer and recommissioned by another. The physical product retains its permanent `serialNumber`, AWS Thing and healthy operational certificate; only the application ownership association changes. The Wi-Fi station `macAddress` is a secondary hardware attribute and may change only through an audited radio/board service replacement workflow.

V1 supports one active owner per device. Multi-user sharing is future scope.

## 2. Lifecycle Concepts

| Concept | Meaning |
|---|---|
| Product identity | Permanent factory `serialNumber` |
| Network identity | Wi-Fi station `macAddress`, retained as a secondary hardware attribute |
| AWS identity | Thing named `HT_<MODEL>_<SERIAL>` and its device-specific X.509 certificate |
| Application ownership | Cognito `sub` associated with `serialNumber` in the application DB |
| Deprovisioning | Removal of customer network/configuration and active owner association; it does not automatically delete AWS Thing |
| Recommissioning | Configure the released device on a new network and associate a new owner |

## 3. Normal Release by Previous Owner

1. Previous owner signs in and selects **Remove Device**.
2. Backend verifies the authenticated Cognito `sub` is the current owner.
3. Backend immediately blocks the previous account from issuing further commands and marks ownership `RELEASE_PENDING`.
4. If online, backend requests release over the authenticated cloud channel. Firmware clears customer schedules and local-control pairing material, resets customer-specific Shadow configuration, publishes a `device.released` event with `serialNumber` and `releaseId`, then clears saved Wi-Fi credentials.
5. Ownership handler validates the event against the Thing/certificate and release record. It marks the previous owner record `RELEASED` and lifecycle `REGISTERED` (Thing exists, no active owner).
6. Device can be removed and installed at the new location.

If offline, backend still blocks old-owner commands and marks cleanup pending. During next physical recommissioning, firmware clears old customer data before accepting new credentials. Backend must not commit a new owner until cleanup and device identity validation succeed.

## 4. Recommissioning by New Owner

1. New owner signs in and selects **Add Device**.
2. New owner long-presses the physical setup button after normal startup.
3. Device broadcasts `HT_<MODEL>_<SERIAL>` SoftAP.
4. App discovers the network by SSID prefix, joins it and validates the local TLS certificate. It reads `serialNumber`, `macAddress` and hardware identity from the authenticated device-information endpoint. The customer does not type or scan the serial.
5. Backend verifies the serial is known and that the previous owner has been released, has requested release (cleanup still pending) or an approved recovery exists. It checks the local TLS certificate fingerprint and station MAC against factory inventory.
6. Backend creates a recommission session for the new Cognito `sub` and returns a short-lived, one-time challenge nonce. The app forwards the challenge to the device over the validated local TLS channel. The device signs a versioned, domain-separated canonical challenge payload with its factory-installed device-attestation private key. Backend verifies the proof, consumes the challenge once and issues a KMS-signed recommission grant.
7. App transfers new Wi-Fi settings and the signed recommission grant over local TLS. Firmware verifies the grant, clears remaining customer-specific data, saves the new network configuration and reconnects.
8. Device reconnects to AWS IoT using its existing operational certificate and publishes `device.recommissioned`. Backend validates the event and session, then creates the new owner association.

A normal ownership transfer retains the AWS Thing name and operational certificate because they represent the physical product, not the customer. A new Fleet Provisioning claim is not issued for a healthy, already-registered device.

## 5. Recovery When Previous Owner Cannot Release

A physical reset alone must not silently override an active owner. Serial and MAC are identifiers, not proof of ownership.

1. New customer submits a recovery request through the app or customer support.
2. Backend checks proof of purchase, installer/dealer records or another approved ownership evidence.
3. Current owner is notified where possible and the approved dispute/waiting process is applied.
4. Only an authorized recovery action releases the old association and permits recommissioning.

Recovery evidence, waiting period and support roles must be documented in the operational support policy before resale recovery is enabled.

## 6. Resource Handling During Normal Transfer

| Item | Normal transfer |
|---|---|
| `serialNumber` | Retained permanently |
| `macAddress` | Retained as hardware interface attribute |
| AWS Thing name | Retained |
| AWS operational certificate/private key | Retained unless compromised or rotated |
| AWS IoT device policy | Retained and still scoped to the same Thing |
| Previous owner association | Marked `RELEASED` |
| New owner association | Created only after recommissioning completes |
| Wi-Fi credentials | Cleared and replaced |
| Schedules/customer settings | Cleared; new owner starts clean |
| Local-control pairing key | Cleared and re-established |
| Device Shadow | Customer-specific desired configuration reset; actual relay state reported |

If the certificate is compromised, revoke it and use a controlled certificate rotation procedure. Do not revoke a healthy certificate merely because the owner changes.

## 7. Database State Transitions

| Event | Device lifecycle | Ownership |
|---|---|---|
| Factory acceptance | `AVAILABLE` | None |
| First activation | `CLAIMED` | Create owner record |
| Owner requests release | `RELEASE_PENDING` | Release pending |
| Device confirms cleanup | `REGISTERED` | Previous record released |
| New owner recommissions | `CLAIMED` | Create new owner record |
| Device compromised | `REVOKED` | Audited security action |
| Device retired | `RETIRED` | Close ownership history |

Enforce one active owner and one active activation/recommission reservation per serial.

## 8. Related Documents

- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Factory Provisioning](Factory-Provisioning)
- [Database Design](Database-Design)
- [Cloud Security and Authentication](Cloud-Security-and-Authentication)
