# C4 Architecture — Smart Home IoT

This document contains the two requested C4 views:

1. [Level 1 — System Context](#1-level-1--system-context)
2. [Level 2 — Container](#2-level-2--container)

The diagrams follow the C4 abstraction levels: the context view shows the system, its users, and directly connected external systems; the container view opens the system boundary and shows its applications, data store, responsibilities, and communication.

> **Architecture status:** These are proposed architecture diagrams for the project concept, not a claim that the containers have already been implemented. Technologies marked **TBD** must be selected by the team. MQTT and Mosquitto are proposed choices, not confirmed implementation decisions.

## 1. Level 1 — System Context

**Scope:** the Smart Home IoT software system as a whole.

The resident uses the system to monitor home conditions, control compatible devices, and configure automation. A home administrator manages device registration and access. Connected IoT devices exchange sensor telemetry, events, and commands with the system.

```mermaid
C4Context
    title System Context - Smart Home IoT

    Person(resident, "Resident", "Monitors home conditions, controls devices, and configures automation.")
    Person(admin, "Home administrator", "Registers devices and manages system access and configuration.")

    System(smartHome, "Smart Home IoT", "A home automation system for monitoring sensors, controlling compatible devices, and running user-defined rules.")

    System_Ext(devices, "Connected IoT devices", "Temperature and motion sensors publish readings/events; compatible lights and actuators receive commands.")

    Rel(resident, smartHome, "Views status, controls devices, and manages automation")
    Rel(admin, smartHome, "Configures users, devices, and automation")
    Rel(smartHome, devices, "Exchanges sensor telemetry, events, and device commands", "MQTT or device protocol (proposed)")
```

### Elements

| Element | C4 type | Responsibility |
|---|---|---|
| Resident | Person | Monitors the home and controls devices. |
| Home administrator | Person | Manages configuration, devices, and access. |
| Smart Home IoT | Software System | The system being designed. |
| Connected IoT devices | External Software/System boundary | Represents the external device ecosystem interacting with the software system. |

## 2. Level 2 — Container

**Scope:** the Smart Home IoT software system, decomposed into its major applications and data stores.

```mermaid
C4Container
    title Container Diagram - Smart Home IoT

    Person(resident, "Resident", "Uses the dashboard to monitor the home and control devices.")
    Person(admin, "Home administrator", "Manages device registration and system configuration.")

    System_Ext(devices, "Connected IoT devices", "Temperature/motion sensors and controllable lights or actuators.")

    System_Boundary(system, "Smart Home IoT") {
        Container(web, "Web Dashboard", "Browser-based web application (technology TBD)", "Displays device status and sensor readings; provides controls and automation settings.")
        Container(api, "Smart Home Backend", "Backend application/service (runtime TBD)", "Authenticates and authorizes users, exposes the API, processes telemetry, maintains device state, and evaluates automation rules.")
        Container(broker, "MQTT Broker", "MQTT broker (e.g. Mosquitto; proposed)", "Routes telemetry, events, and commands between the backend and connected devices.")
        ContainerDb(db, "Smart Home Database", "Relational database (engine TBD)", "Stores users, device metadata, latest known state, and automation rules.")
    }

    Rel(resident, web, "Uses")
    Rel(admin, web, "Uses to administer the system")
    Rel(web, api, "Requests status; sends control actions and rule changes", "HTTPS / JSON (proposed)")
    Rel(api, db, "Reads and writes users, devices, state, and rules", "SQL (proposed)")
    Rel(api, broker, "Publishes commands; subscribes to telemetry and events", "MQTT")
    Rel(devices, broker, "Publishes readings/events; receives device commands", "MQTT")
```

### Containers

| Container | Type / proposed technology | Responsibility |
|---|---|---|
| Web Dashboard | Browser-based web application; technology TBD | User interface for device status, sensor readings, controls, and automation settings. |
| Smart Home Backend | Backend application/service; runtime TBD | API, authentication/authorization, telemetry processing, device state, and automation rules. |
| MQTT Broker | MQTT broker; Mosquitto is one candidate | Routes telemetry, events, and commands between the backend and devices. |
| Smart Home Database | Relational database; engine TBD | Persists users, device metadata, latest known state, and automation rules. |

### Main communication paths

1. **Resident → Web Dashboard:** opens the dashboard and uses its controls.
2. **Web Dashboard → Backend:** sends requests and receives data over the proposed HTTPS/JSON API.
3. **Backend → Database:** reads and writes application data using SQL.
4. **Backend → MQTT Broker:** subscribes to sensor telemetry/events and publishes device commands.
5. **IoT devices ↔ MQTT Broker:** publish sensor readings/events and receive commands.

## Architecture decisions still to confirm

- Frontend framework and how the dashboard is hosted.
- Backend language/framework and API implementation.
- MQTT broker choice and authentication configuration.
- Database engine and data-retention policy.
- Device hardware, firmware, and MQTT topic/message schema.
- User authentication and authorization approach.
- Whether notifications will be implemented and which delivery channel will be used.

## C4 references

- [C4 — System Context diagram](https://c4model.com/diagrams/system-context)
- [C4 — Container diagram](https://c4model.com/diagrams/container)
- [Mermaid — C4 diagram syntax](https://mermaid.js.org/syntax/c4.html)

The editable Mermaid source files are stored alongside this document in `docs/c4/`.
