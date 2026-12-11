# Mobile App

## Responsibilities

- Authenticate users through Amazon Cognito.
- Discover devices automatically using SoftAP SSID prefix `HT_<MODEL>_`.
- Validate the per-device local TLS identity and read the serial and hardware information from the device.
- Submit activation requests to the backend using the Cognito access token.
- Transfer Wi-Fi credentials and temporary AWS provisioning material only over verified local TLS.
- Provide direct LAN control where possible and backend-mediated cloud control for remote access.
- On the home LAN, resolve `ht-<serial-lowercase>.local` through mDNS and use HTTPS with the matching device-certificate DNS SAN. Validate local-network permission and mDNS support on each supported Android/iOS version.
- Display device name, location, connectivity, firmware version and relay-reported state.

## Screen Inventory

The V1 screen list and navigation flows are documented in [Mobile App Page Inventory](Mobile-App-Page-Inventory). It covers authentication, Home, SoftAP discovery and activation, device control, inching, scheduling, device management and account screens.

## Device Identity

The serial number is the permanent manufacturer-issued product identity. It is printed on the enclosure for service traceability, but the customer does not type or scan it. The app discovers the SoftAP by model prefix and reads the authoritative serial from the authenticated device-information endpoint. MAC address is a secondary hardware attribute. Serial, MAC and SSID are not authentication secrets.

## Authorization

The backend decides whether the authenticated Cognito `sub` can view/control a requested serial. A visible SSID, serial number, MAC address or Thing name is never sufficient authorization.

The serial-derived mDNS hostname is a proposed V1 LAN-discovery contract and must pass interoperability testing on the production ESP8285 firmware and supported phones before release.

See [Mobile App Workflow](Mobile-App-Workflow), [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference), [App Onboarding Flow](App-Onboarding-Flow), [Cloud Security and Authentication](Cloud-Security-and-Authentication) and [Device Activation and Claiming](Device-Activation-and-Claiming).
