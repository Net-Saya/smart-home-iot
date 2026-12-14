# Smart Home — Business Context

## 1. Project overview

The Smart Home project is an IoT-based solution designed to make everyday home management more convenient, safer, and more energy-efficient. It connects selected household devices and sensors to a central system, allowing residents to monitor conditions, control devices, and configure simple automated actions.

The proposed first version focuses on lighting, temperature monitoring, motion detection, notifications, and basic automation. The exact hardware, cloud services, and communication technologies will be confirmed by the team during implementation.

## 2. Business problem

Residents often manage household devices independently. This can make routine tasks inconvenient and can lead to unnecessary energy consumption. Residents may also lack timely information about events inside their homes when they are away.

The project addresses these problems by providing:
- Centralized visibility of supported devices and sensor readings.
- Remote or centralized control of selected devices.
- Automation for repetitive tasks.
- Notifications about selected sensor events.
- Better awareness of energy use and device activity.

## 3. Business objectives

1. **Convenience:** reduce the effort required to manage common household devices.
2. **Energy efficiency:** help residents avoid unnecessary lighting or heating/cooling.
3. **Awareness:** make relevant home conditions and device states easier to monitor.
4. **Safety support:** notify residents about configured events, such as unexpected motion.
5. **Extensibility:** provide a foundation that can support additional devices and rules.

## 4. Stakeholders

| Stakeholder | Interest / responsibility |
|---|---|
| Homeowner or resident | Uses the system to monitor and control the home. |
| Family or household members | Share access according to permissions. |
| Property manager (optional) | May oversee devices in a managed property, where authorized. |
| Project team / developers | Design, implement, test, and maintain the solution. |
| System administrator (if applicable) | Manages configuration, users, and device connectivity. |

## 5. Target users

The primary target users are people living in houses or apartments who want a straightforward way to manage compatible smart-home devices. The system should be understandable to users without specialist technical knowledge.

## 6. Main use cases

### UC-01 — View home status
**Primary actor:** Resident  
**Preconditions:** The resident has access to the application and the system is connected.  
**Main flow:**
1. The resident opens the dashboard.
2. The system displays available devices and their latest reported states.
3. The resident reviews sensor readings and device status.  
**Expected result:** The resident can understand the current reported state of the home.

### UC-02 — Control lighting
**Primary actor:** Resident  
**Preconditions:** A compatible light is connected and available.  
**Main flow:**
1. The resident selects a light.
2. The resident chooses to switch it on or off (and adjusts brightness if supported).
3. The system sends the requested command.
4. The interface displays the resulting or last-reported device state.  
**Expected result:** The resident can control a compatible light through the system.

### UC-03 — Monitor temperature
**Primary actor:** Resident  
**Preconditions:** A temperature sensor is connected and reporting data.  
**Main flow:**
1. The resident opens the temperature view.
2. The system displays the latest available reading.
3. The resident uses the reading to decide whether to adjust the environment.  
**Expected result:** The resident can view the reported temperature.

### UC-04 — Receive motion notification
**Primary actor:** Resident  
**Preconditions:** A motion sensor and notification mechanism are configured.  
**Main flow:**
1. The motion sensor detects movement.
2. The system receives the event.
3. The system applies the configured notification rule.
4. The resident receives an alert through a supported channel.  
**Expected result:** The resident is informed about a configured motion event.

### UC-05 — Automate lighting
**Primary actor:** Resident  
**Preconditions:** A compatible light and required sensor or trigger are available.  
**Main flow:**
1. The resident configures an automation rule, for example switching on a light when motion is detected.
2. The system monitors the selected trigger.
3. When the trigger condition is met, the system executes the configured action.
4. The system reports the action result where supported.  
**Expected result:** A repetitive lighting action can happen automatically.

### UC-06 — Manage automation rules
**Primary actor:** Resident  
**Preconditions:** The resident has permission to configure the system.  
**Main flow:**
1. The resident opens automation settings.
2. The resident creates, edits, enables, disables, or removes a rule.
3. The system validates and saves the configuration.  
**Expected result:** The resident can manage their automation preferences.

### UC-07 — Review device availability
**Primary actor:** Resident or administrator  
**Preconditions:** Devices have been registered in the system.  
**Main flow:**
1. The user opens the device list.
2. The system shows each device's last known status or connectivity state, when available.
3. The user identifies devices that are offline or not reporting.  
**Expected result:** Connectivity problems are easier to identify.

## 7. User stories

| ID | User story | Priority |
|---|---|---|
| US-01 | As a resident, I want to see the status of connected devices in one place so that I can understand what is happening at home. | High |
| US-02 | As a resident, I want to switch compatible lights on and off from the application so that I do not need to operate each switch manually. | High |
| US-03 | As a resident, I want to view the latest temperature reading so that I can monitor the indoor environment. | High |
| US-04 | As a resident, I want to receive an alert when configured motion is detected so that I can react to an event. | Medium |
| US-05 | As a resident, I want to create an automation that switches on a light when motion is detected so that lighting can work automatically. | Medium |
| US-06 | As a resident, I want to enable or disable automation rules so that I remain in control of automatic actions. | Medium |
| US-07 | As a resident, I want to identify devices that are not responding so that I can troubleshoot them. | Medium |
| US-08 | As a resident, I want access to be limited to authorized users so that other people cannot control my devices without permission. | High |

## 8. Business value

- **Time and convenience:** common actions can be performed from a central interface.
- **Potential energy savings:** automation and visibility can help reduce unnecessary device usage.
- **Improved awareness:** sensor readings and notifications provide timely information.
- **Expandable foundation:** the solution can be extended with additional sensors, devices, and automation scenarios.

Energy savings and safety improvements are expected benefits, not guaranteed outcomes. They should be evaluated through testing and measured results.

## 9. Project scope

### In scope for the initial concept
- Device and sensor status monitoring.
- Lighting control for supported devices.
- Temperature readings.
- Motion-event detection.
- Basic event notifications.
- Simple user-configured automation.
- Basic access control appropriate to the prototype.

### Out of scope unless the team explicitly adds them
- Professional alarm monitoring or emergency-response services.
- Guaranteed protection against burglary, fire, or other hazards.
- Full commercial building-management functionality.
- Integration with every smart-home vendor or protocol.
- Certified safety-critical control of heating, electrical, or access systems.

## 10. Assumptions and constraints

- The prototype will use a limited set of compatible devices or simulated devices.
- Devices require power and a working network connection.
- Some features depend on the availability of a notification channel.
- Remote access requires appropriate authentication and secure communication.
- The final implementation technology stack has not yet been confirmed.

## 11. Success criteria

The project can be considered successful when the prototype demonstrates that:
1. At least one supported device or simulated device can report its state.
2. A user can view the reported state in the chosen interface.
3. A supported device can receive and execute a control command.
4. At least one sensor event can be detected and processed.
5. At least one automation rule can trigger an action.
6. The team can explain the system's limitations, security considerations, and test results.
