# App Onboarding Flow

## 1. Initial Setup

1. User signs in through Amazon Cognito.
2. User selects **Add Device**.
3. App instructs the user to long-press the device's physical setup button.
4. Device starts a temporary SoftAP named `HT_<MODEL>_<SERIAL>`.
5. App discovers the SSID by model prefix and requests a connection through the mobile OS.
6. User approves the operating-system connection request when required.
7. App opens the local HTTPS device-information endpoint and validates the per-device certificate chain, serial URI SAN and SoftAP IP SAN.
8. App reads `serialNumber`, `macAddress`, model, hardware revision, firmware version and device-attestation key fingerprint. The serial returned over the authenticated endpoint is authoritative; the SSID is only a discovery hint.
9. App submits the discovered identity, local TLS certificate fingerprint, device-attestation key fingerprint and Cognito access token to the backend. The customer does not type or scan any identifier.
10. Backend validates the user and factory inventory, then returns a short-lived one-time challenge nonce. The app forwards it to the device over validated local TLS.
11. Device signs the challenge-bound payload. The app submits the proof; backend verifies it and atomically reserves the serial for the authenticated user.
12. Backend returns a short-lived signed activation grant and temporary AWS Fleet Provisioning claim. The app transfers these and the home Wi-Fi credentials over verified local TLS.
13. Device joins customer Wi-Fi and completes AWS Fleet Provisioning. The app displays completion after backend confirmation.

## 2. Mobile OS Connection Behaviour

- **Android:** use `WifiNetworkSpecifier` with an SSID prefix pattern such as `HT_RE5V1C_`. Android displays the system approval UI for the requested peer network. Keep the local network bound for device HTTP(S) calls.
- **iOS/iPadOS:** use `NEHotspotConfiguration` with `ssidPrefix` and `joinOnce` when supported. The user must authorize the Wi-Fi configuration. Use Settings as a fallback if app-managed joining fails.
- V1 SoftAP is an open, temporary network to avoid a printed or manually entered Wi-Fi password. A successful Wi-Fi association does not authenticate the device; the app validates its per-device TLS certificate and the backend verifies the signed challenge proof. The firmware accepts provisioning data only during the physical-button setup window and after a valid signed activation grant.
- The phone may need cellular/another internet path for backend calls while attached to the SoftAP. If routing is unavailable, save session state and resume safely.

## 3. Identity Display

The app displays the authenticated serial and model after discovery. When more than one matching SoftAP is nearby, the user can visually compare the displayed serial with the enclosure label to confirm the intended unit. This is optional visual confirmation only; the app must not request manual serial entry or label scanning. The MAC can appear in diagnostic details but is not the product's primary identifier.

## 4. Security and State Handling

- Store Cognito tokens in platform-protected secure storage.
- Do not store temporary AWS claim private keys persistently. Keep them in memory only for transfer.
- Do not log Wi-Fi passwords, JWTs, activation grants or private keys.
- Verify the local TLS chain, SoftAP IP SAN, serial URI SAN and device-attestation challenge proof before sending credentials. For LAN control, resolve `ht-<serial-lowercase>.local` using mDNS and validate the certificate DNS SAN.
- If setup window expires, ask the user to long-press again. Do not force provisioning mode remotely or at boot.
- If AWS registration succeeded but app timed out, poll backend activation status using the same activation ID and serial.

## 5. Future Scope

BLE may be considered as an alternative provisioning transport for future hardware that supports it. The canonical serial identity and backend activation workflow remain transport-independent.

### References

- [Android Wi-Fi network request API](https://developer.android.com/develop/connectivity/wifi/wifi-suggest)
- [Apple Wi-Fi configuration](https://developer.apple.com/documentation/networkextension/wi-fi-configuration)

## Related Documents

- [Mobile App Workflow](Mobile-App-Workflow)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
