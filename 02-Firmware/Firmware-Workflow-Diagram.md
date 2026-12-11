# Firmware Workflow Diagram

The diagram shows the V1 runtime and provisioning paths. The button handler is armed after startup and initial button release. A new long-press event can enter SoftAP provisioning while the normal firmware remains responsive.

```mermaid
flowchart TD
    A([Power on or reset]) --> B[Initialize hardware and firmware]
    B --> C[Load factory serial and saved network configuration]
    C --> D[Initialize relay and common command handler]
    D --> E[Arm runtime button event handler after release]
    E --> F{Saved Wi-Fi configuration valid}
    F -->|Yes| G[Connect to customer Wi-Fi]
    F -->|No| H[Remain unprovisioned and wait]
    G --> I[Start LAN control service]
    I --> J[Start cloud MQTT client independently]
    J --> K{AWS IoT connected}
    K -->|Yes| L[Publish status and synchronize Shadow]
    K -->|No| M[Retry cloud connection only]
    M --> K
    I --> N[Receive LAN command]
    J --> O[Receive cloud command]
    P[Local schedule trigger] --> Q[Common command handler]
    N --> Q
    O --> Q
    Q --> R{Operation}
    R -->|ON or OFF| S[Set relay output]
    R -->|Inching| T[Activate relay and start timer]
    T --> U[Deactivate relay when timer expires]
    S --> V[Update reported relay state]
    U --> V
    V --> W[Make latest state available to LAN]
    V --> X{Cloud available}
    X -->|Yes| Y[Publish status and reported Shadow]
    X -->|No| Z[Retain latest state for cloud reconnect]
    Z --> M
    Y --> I
    E -->|New physical long-press event| AA[Start serial-derived SoftAP]
    AA --> AB[Serve authenticated device information over local HTTPS]
    AB --> AC[Complete one-time backend challenge response]
    AC --> AD[Verify signed activation or recommission grant]
    AD --> AE[Receive Wi-Fi and activation package]
    AE --> AF[Close SoftAP and join customer Wi-Fi]
    AF --> I
```

## Runtime Notes

- `serialNumber` is factory-programmed and permanent. `macAddress` is the station interface attribute.
- The SoftAP SSID is `HT_<MODEL>_<SERIAL>` and is not an authentication credential.
- The local HTTPS certificate authenticates the device to the app. A backend-issued one-time challenge and signed grant authorize provisioning.
- SoftAP can be started only by a new physical-button long-press after normal startup. Do not inspect the button state at boot to enter provisioning mode.
- If no valid Wi-Fi credentials exist, the device remains unprovisioned but keeps the runtime button handler active.
- BLE is future scope for compatible hardware; it is not the V1 transport.
