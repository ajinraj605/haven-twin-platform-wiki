# Smart Device Management Platform

## Overview

This wiki is the engineering reference for the Smart Device Management Platform. It separates product scope, firmware, AWS IoT contracts, application data, cloud workflows and security so each technical subject has one authoritative document.

V1 targets the **Sonoff RE5V1C (ESP8285)** with custom firmware replacing the stock firmware. The platform is general-purpose; gate automation is one supported use case.

## V1 Architecture Decisions

- **Canonical product identity:** manufacturer-assigned `serialNumber`, unique and permanent for the physical product.
- **Network interface identity:** Wi-Fi station `macAddress`, recorded as a hardware attribute and secondary lookup value. It is not the product serial or a credential.
- **SoftAP SSID:** `HT_<MODEL>_<SERIAL>`, for example `HT_RE5V1C_7K4M2Q8V9P3D6X1Z`. The customer does not type the serial. The app discovers the network by SSID prefix, validates the per-device local TLS certificate and reads the authoritative serial and hardware identity from the local HTTPS endpoint. The serial is an identifier, not an authentication secret.
- **Enclosure label:** print the serial number for service and asset traceability. No QR code, setup code or Wi-Fi password is required for onboarding.
- **Provisioning transport:** physical-button-triggered Wi-Fi SoftAP for V1. BLE remains future scope for compatible future hardware.
- **Local provisioning security:** the SoftAP information endpoint uses device-authenticated TLS. The backend issues a short-lived, device-bound activation authorization after user and inventory checks. An open SSID is not treated as a trusted channel by itself.
- **Factory provisioning:** flash custom firmware, assign/write serial, read station MAC, install a per-device local HTTPS server certificate and a separate device-attestation key, record factory inventory and run acceptance tests. It does not create the customer AWS IoT Thing or permanent AWS IoT certificate.
- **AWS Thing name:** `HT_<MODEL>_<SERIAL>`, created on first successful Fleet Provisioning `RegisterThing`.
- **Device-cloud authentication:** one unique AWS IoT X.509 certificate per physical unit after activation.
- **User identity:** Amazon Cognito. The backend validates access tokens and authorizes the serial-number-based device association.
- **Control:** local LAN control is independent of cloud availability. Remote commands use backend authorization and AWS IoT Core. Device Shadow stores durable configuration and reported state; one-shot relay actions use command messages.

## Documentation Map

| Section | Start here | Purpose |
|---|---|---|
| Foundation | [Foundation](Foundation) | Product scope and requirements |
| Firmware | [Firmware](Firmware) | Factory programming, activation, runtime and ownership |
| IoT Core | [IoT Core](IoT-Core) | Thing identity, Shadow and MQTT contracts |
| Database | [Database](Database) | Factory inventory, activation and ownership data |
| Cloud | [Cloud](Cloud) | Architecture, end-to-end service flow and security |
| Mobile App | [Mobile App](Mobile-App), [Workflow](Mobile-App-Workflow), [API Reference](Mobile-App-to-Cloud-API-Reference) | User journey and mobile-to-cloud interfaces |
| Appendix | [Appendix](Appendix) | Security constraints, decisions and references |

## Development Rules

1. Use [Factory Provisioning](Factory-Provisioning) as the authority for manufacturing data and device-resident material.
2. Use [Device Activation and Claiming](Device-Activation-and-Claiming) for the customer activation sequence.
3. Use [Thing Registry and Device Identity](IoT-Thing-Registry-and-Identity) for serial number, MAC address and AWS Thing naming.
4. Use [Database Data Model](Database-Data-Model) for application-side records.
5. Use [Cloud End-to-End Flow](Cloud-End-to-End-Flow) and [Cloud Security and Authentication](Cloud-Security-and-Authentication) for backend and security behaviour.
6. Use [Mobile App Workflow](Mobile-App-Workflow) for the app journey and [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference) for proposed mobile-facing routes.
7. Do not store user passwords, AWS IAM credentials or device private keys in the application database.
8. Do not treat the serial number, MAC address or SoftAP SSID as a secret or proof of ownership.
9. Do not treat relay output state as physical gate/equipment state.
10. Update one authoritative page and link to it; avoid duplicating full schemas across sections.

## Hardware Security Constraint

The RE5V1C/ESP8285 is a constrained pilot target. It does not provide flash encryption, and software-held keys can be extracted from flash. Local TLS and device identity therefore require a hardware proof of concept and an explicit production risk decision. See [Security and Production Readiness](Security-and-Production-Readiness).
