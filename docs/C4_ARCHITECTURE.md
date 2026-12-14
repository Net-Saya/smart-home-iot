# C4 Architecture — Smart Home IoT

This document contains the two requested C4 views:

1. [Level 1 — System Context](#1-level-1--system-context)
2. [Level 2 — Container](#2-level-2--container)

The System Context view shows the system, its users, and external connected devices. The Container view opens the system boundary and shows the main applications, broker, data store, and their communication.

> **Architecture status:** These are proposed architecture diagrams, not a claim that the containers have already been implemented. Technologies marked TBD must be selected by the team. MQTT and Mosquitto are proposed choices, not confirmed implementation decisions.

## 1. Level 1 — System Context

**Scope:** the Smart Home IoT software system as a whole.

The resident uses the system to monitor home conditions and control devices. A home administrator manages devices and configuration. Connected IoT devices exchange telemetry and commands with the system.

```mermaid
C4Context
    title System Context - Smart Home IoT

    Person(resident, "Resident", "Monitors the home and controls connected devices.")
    Person(admin, "Home administrator", "Manages devices, users, and configuration.")

    System(smartHome, "Smart Home IoT", "Monitors sensors, controls compatible devices, and runs automation rules.")

    System_Ext(devices, "Connected IoT devices", "Temperature and motion sensors; controllable lights and actuators.")

    Rel_R(resident, smartHome, "Uses")
    Rel_R(admin, smartHome, "Administers")
    Rel_R(smartHome, devices, "Telemetry and commands", "MQTT / device protocol (proposed)")

    UpdateRelStyle(resident, smartHome, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="-25")
    UpdateRelStyle(admin, smartHome, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="25")
    UpdateRelStyle(smartHome, devices, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="-25")
    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### Elements

| Element | C4 type | Responsibility |
|---|---|---|
| Resident | Person | Monitors the home and controls devices. |
| Home administrator | Person | Manages configuration, devices, and access. |
| Smart Home IoT | Software System | The system being designed. |
| Connected IoT devices | External system | Represents the external device ecosystem interacting with the software system. |

## 2. Level 2 — Container

**Scope:** the Smart Home IoT software system, decomposed into its major applications and data stores.

```mermaid
C4Container
    title Container Diagram - Smart Home IoT

    Person(resident, "Resident", "Monitors the home and controls devices.")
    Person(admin, "Home administrator", "Manages devices and system configuration.")

    System_Ext(devices, "Connected IoT devices", "Temperature/motion sensors and controllable lights.")

    System_Boundary(system, "Smart Home IoT") {
        Container(web, "Web Dashboard", "Web application (technology TBD)", "Shows device status and readings; provides controls and automation settings.")
        Container(api, "Smart Home Backend", "Backend service (runtime TBD)", "Provides the API, access control, telemetry processing, device state, and automation rules.")
        Container(broker, "MQTT Broker", "MQTT broker (Mosquitto is a candidate)", "Routes sensor events and device commands.")
        ContainerDb(db, "Smart Home Database", "Relational database (engine TBD)", "Stores users, devices, latest state, and automation rules.")
    }

    Rel_D(resident, web, "Uses")
    Rel_D(admin, web, "Administers")
    Rel_R(web, api, "API requests", "HTTPS / JSON")
    Rel_R(api, broker, "Publishes / subscribes", "MQTT")
    Rel_R(api, db, "Reads / writes", "SQL")
    Rel_D(devices, broker, "Telemetry / commands", "MQTT")

    UpdateRelStyle(resident, web, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetX="-25", $offsetY="-10")
    UpdateRelStyle(admin, web, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetX="25", $offsetY="-10")
    UpdateRelStyle(web, api, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="-25")
    UpdateRelStyle(api, broker, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="-25")
    UpdateRelStyle(api, db, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetY="25")
    UpdateRelStyle(devices, broker, $textColor="#FFFFFF", $lineColor="#E2E8F0", $offsetX="30", $offsetY="0")
    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

### Containers

| Container | Type / proposed technology | Responsibility |
|---|---|---|
| Web Dashboard | Browser-based web application; technology TBD | User interface for device status, sensor readings, controls, and automation settings. |
| Smart Home Backend | Backend application/service; runtime TBD | API, authentication/authorization, telemetry processing, device state, and automation rules. |
| MQTT Broker | MQTT broker; Mosquitto is one candidate | Routes telemetry, events, and commands between the backend and devices. |
| Smart Home Database | Relational database; engine TBD | Persists users, device metadata, latest known state, and automation rules. |

### Main communication paths

1. **Resident / administrator → Web Dashboard:** uses the dashboard.
2. **Web Dashboard → Backend:** sends API requests over the proposed HTTPS/JSON interface.
3. **Backend → MQTT Broker:** publishes device commands and subscribes to telemetry/events.
4. **Backend → Database:** reads and writes application data using SQL.
5. **IoT devices ↔ MQTT Broker:** publish sensor readings/events and receive commands.

## Architecture decisions still to confirm

- Frontend framework and hosting approach.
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

Editable Mermaid source files are also stored in `docs/c4/`.
