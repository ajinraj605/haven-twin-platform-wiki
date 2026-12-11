# Schedules and Automation Rules

## 1. Purpose

This page defines the mobile app experience and platform behaviour for device schedules and automation rules.

Schedules execute a configured action at a specified time. Automation rules evaluate a trigger and optional conditions, then execute an action. They are related features, but they are not interchangeable.

## 2. Feature Availability

| Feature | V1 availability | Description |
|---|---|---|
| Schedules | Included | Time-based relay actions for supported devices |
| Automation rules | Future scope | Trigger- and condition-based workflows; requires separately defined event sources and rule execution service |

### V1 device-mode restrictions

The device operating mode is selected in **Device Settings**.

- **ON_OFF:** Supports persistent relay ON/OFF control and optional schedules.
- **INCHING:** Supports momentary relay activation for the configured pulse duration. Schedules are unavailable in this mode.

The same main control button is used on the device page. Its action changes according to the selected operating mode. Scheduling does not create a third operating mode.

If a device is changed from ON_OFF to INCHING, existing schedules should be disabled and retained rather than silently deleted. The exact confirmation and re-enable experience is a product decision.

## 3. Schedules

### 3.1 Purpose

A schedule allows the user to run a supported relay action automatically at a specified time. In V1, schedules are available only when the device is configured in ON_OFF mode.

Examples:
- Turn a relay ON every day at 6:00 PM.
- Turn a relay OFF every day at 10:00 PM.
- Turn a relay ON on selected weekdays.

Schedules are device-specific and are managed by the authenticated device owner.

### 3.2 Mobile app screens

| Screen / component | Purpose |
|---|---|
| Schedule List | Show schedules for the selected device, including enabled/disabled status and next execution when available |
| Create / Edit Schedule | Configure the action, time, recurrence and schedule status |
| Schedule Details | View the saved schedule and provide edit, enable/disable and delete actions |

These can be implemented as pages, sheets or dialogs within the existing device navigation.

### 3.3 Schedule configuration

A V1 schedule should contain:

| Field | Description |
|---|---|
| Schedule ID | Unique backend-generated identifier |
| Device ID | Device to which the schedule belongs |
| Name | User-friendly schedule name |
| Action | `ON` or `OFF` |
| Local time | Time of day at which the action should execute |
| Time zone | IANA time-zone identifier used to interpret the schedule |
| Recurrence | Once, daily, weekly or selected weekdays |
| Start date | Date from which the schedule becomes active |
| End date | Optional date after which the schedule expires |
| Enabled | Whether the schedule is active |
| Updated at | Last configuration update timestamp |

The backend should store timestamps in UTC where applicable while preserving the selected IANA time zone and local recurrence definition. The device must receive enough information to execute the schedule consistently.

### 3.4 Schedule lifecycle

1. The user opens the selected device and enters **Schedules**.
2. The app loads the current schedule list from the backend.
3. The user creates or edits a schedule and selects an ON/OFF action, time and recurrence.
4. The app performs basic input validation and submits the change to the backend.
5. The backend verifies device ownership, mode eligibility and schedule validity.
6. The backend saves the schedule configuration and updates the device's desired configuration.
7. The latest schedule configuration is synchronized to the device.
8. The device acknowledges the configuration and executes the schedule locally.
9. The app displays the saved schedule and its synchronization status.

The device executes its latest valid synchronized schedule locally. This allows schedules to continue during an internet outage, provided the device remains powered, its clock is valid and the schedule configuration has not expired.

### 3.5 Validation and execution rules

- Only ON/OFF actions are supported by V1 schedules.
- Schedules must be rejected when the device is in INCHING mode.
- The backend must validate recurrence, date ranges, time zone and duplicate/conflicting definitions.
- The device must validate received configuration before replacing its active schedule set.
- Configuration updates should be versioned so the device can identify the latest accepted schedule set.
- The app must distinguish **saved in cloud** from **synchronized to device**.
- If synchronization fails, retain the saved configuration and show that the device has not yet received the update.
- If the device is offline, retry synchronization when connectivity returns.
- The device should not execute schedules when its clock is invalid or its time synchronization status is unknown.

### 3.6 Time-zone and daylight-saving behaviour

Schedules are defined using the user's selected device time zone, not the phone's current time zone at every execution.

The product must define how schedules behave when:
- The device is moved to another time zone.
- Daylight-saving time starts or ends.
- A local time occurs twice or does not occur.
- The device loses power and restarts.
- The device clock is not synchronized.

Use an IANA time-zone identifier rather than a fixed UTC offset. Exact daylight-saving handling and user-facing explanations remain implementation decisions.

### 3.7 Schedule conflicts

When multiple schedules target the same device, the platform must define how conflicting actions are handled.

For example, two schedules may request ON and OFF at the same execution time. The V1 implementation should detect exact-time conflicts where possible and provide a clear validation message. A deterministic execution priority must be defined before supporting unresolved overlapping cases; the app must not imply a priority that the firmware does not implement.

## 4. Automation Rules

### 4.1 Purpose

An automation rule defines a relationship between an event or trigger, optional conditions and one or more actions.

**When** a trigger occurs, **if** the conditions are satisfied, **then** execute the configured action.

Example for a future sensor-capable device:
- When a supported sensor reports a defined event, and the configured conditions are met, perform an allowed device action.

Automation rules are broader than schedules. A schedule is time-based; an automation rule can be event-driven or condition-based.

### 4.2 Proposed rule structure

The following is a conceptual model for future implementation, not a committed V1 API or firmware contract.

| Element | Description |
|---|---|
| Rule ID | Unique rule identifier |
| Name | User-friendly rule name |
| Trigger | Event that starts rule evaluation, such as a supported device event or time event |
| Conditions | Optional checks that must pass before the action runs |
| Actions | Supported device commands to execute |
| Scope | Device or supported group of devices |
| Enabled | Whether the rule is active |
| Validity | Optional start/end dates |
| Execution history | Result, timestamp and failure reason where available |

### 4.3 Rule lifecycle

A future automation workflow may follow this sequence:

1. User opens **Automations** in the app.
2. User creates a rule and selects an available trigger.
3. User configures optional conditions.
4. User selects one or more supported actions.
5. App submits the rule to the backend.
6. Backend validates ownership, trigger/action compatibility and rule limits.
7. Rule is stored and delivered to the appropriate rule execution service or device.
8. When a trigger occurs, the rule engine evaluates its conditions.
9. The engine executes the permitted action and records the result.
10. The app displays rule status and execution history, when supported.

### 4.4 V1 limitations

Automation rules are not included in the current V1 scope.

The RE5V1C V1 device provides relay control and inching functionality. It does not establish a general sensor/event framework for automation rules. Do not present sensor-triggered automation, multi-device workflows, complex conditions or rule execution history as available V1 features.

Schedules remain the V1 time-based automation mechanism.

## 5. Mobile App Behaviour

- Show the Schedules entry only when the selected device is in ON_OFF mode.
- In INCHING mode, explain that schedules are unavailable for the selected operating mode.
- Provide clear enabled, disabled, pending-sync and synchronization-failed states.
- Confirm before deleting a schedule.
- Prevent unauthorized users from viewing or changing another user's schedules.
- Show the device's reported schedule synchronization state; do not assume a cloud save means the device has received the update.
- Keep the device's main control button consistent across operating modes.

Automation navigation and rule-builder UI should be added only when the automation feature and supported trigger/action catalogue are approved.

## 6. Backend and Device Responsibilities

| Component | Responsibility |
|---|---|
| Mobile App | Create and edit schedules, show status, validate basic input |
| Application Backend | Authenticate the user, authorize device ownership, validate and store schedules, manage configuration versions |
| Device | Validate and store synchronized schedules, execute supported actions locally, report schedule version/status |
| Automation Rule Engine (future) | Evaluate triggers and conditions, execute authorized actions and record outcomes |

All schedule and rule operations must be authorized by the backend using the authenticated Cognito user identity. A device ID supplied by the app is a resource identifier, not proof of ownership.

## 7. Open Decisions

The following decisions must be finalized before implementation:

- Maximum number of schedules per device.
- Whether one-time schedules are required in V1.
- Supported recurrence options and schedule start/end behaviour.
- Exact time-zone selection and daylight-saving behaviour.
- Conflict policy for schedules with overlapping or identical execution times.
- Behaviour when the device clock is invalid or time synchronization is unavailable.
- Schedule execution acknowledgement and history retention.
- Whether changing to INCHING mode requires confirmation before disabling existing schedules.
- Automation trigger catalogue, condition operators, action catalogue and supported device types.
- Whether future automation rules execute in the cloud, locally on the device, or through a hybrid model.

## 8. Related Documents

- [Mobile App](Mobile-App)
- [Mobile App Workflow](Mobile-App-Workflow)
- [Mobile App to Cloud API Reference](Mobile-App-to-Cloud-API-Reference)
- [Mobile App Page Inventory](Mobile-App-Page-Inventory)
- [Device Activation and Claiming](Device-Activation-and-Claiming)
- [Device Ownership and Deprovisioning](Device-Ownership-and-Deprovisioning)
- [IoT Device Shadow](IoT-Device-Shadow)
- [Cloud End-to-End Flow](Cloud-End-to-End-Flow)
