# Smart Home — Proposed Architecture

## 1. Overview

The following is a conceptual architecture for the project. It is a starting point for discussion, not a description of verified implementation.

```text
+----------------------+       +-------------------------+
| Sensors and devices  | <---> | Device communication    |
| - temperature        |       | (protocol to be chosen) |
| - motion             |       +------------+------------+
| - lights             |                    |
+----------------------+                    v
                                  +----------------------+
                                  | Smart Home backend   |
                                  | - device state       |
                                  | - event processing   |
                                  | - automation rules   |
                                  | - access checks      |
                                  +----------+-----------+
                                             |
                           +-----------------+-----------------+
                           |                                   |
                           v                                   v
                 +-------------------+               +------------------+
                 | User interface    |               | Notifications    |
                 | dashboard/control|               | (optional)       |
                 +-------------------+               +------------------+
```

## 2. Main components

### Devices and sensors
Physical or simulated devices provide measurements and accept commands. Initial examples include temperature sensors, motion sensors, and controllable lights.

### Communication layer
Transfers telemetry, events, and commands between devices and the backend. MQTT may be a suitable option for an IoT prototype, but the team should confirm the protocol based on the selected hardware and platform.

### Backend
Processes incoming data, maintains the latest known device state, validates user actions, and evaluates automation rules.

### User interface
Provides a dashboard for device status, sensor readings, lighting controls, and automation settings.

### Notification service
An optional component that delivers alerts for configured events, such as motion detection.

## 3. Example data flows

### Sensor telemetry
1. A sensor measures temperature or detects motion.
2. The device sends a reading or event through the chosen communication layer.
3. The backend validates and processes the message.
4. The latest state or event is made available to the dashboard.
5. If a matching notification or automation rule exists, the backend processes it.

### Device control
1. An authorized resident selects a device action in the interface.
2. The backend checks the user's permission and validates the command.
3. The command is sent to the device through the communication layer.
4. The device executes the command and may report its updated state.
5. The interface displays the latest known result.

### Automation
1. A resident configures and enables a rule.
2. The backend receives sensor data or an event.
3. The rule engine checks whether the trigger conditions are satisfied.
4. The configured action is sent to the target device.
5. The system records the outcome where supported.

## 4. Design considerations

- Keep device-specific details separate from business rules.
- Validate incoming messages before processing them.
- Handle duplicate, delayed, or missing messages.
- Distinguish the last known device state from a confirmed current state.
- Ensure automation rules cannot bypass authorization or safety constraints.
- Avoid exposing device-control interfaces directly to the public internet.
- Store secrets outside version control.

## 5. Decisions to confirm

Before implementation, document the selected:
- Devices, sensors, and simulators.
- Communication protocol and topic/message conventions, if applicable.
- Backend language and framework.
- Hosting environment (local, cloud, or hybrid).
- Frontend or dashboard technology.
- Data storage approach and retention period.
- Authentication and authorization approach.
- Test environment and deployment procedure.
