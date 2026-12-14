# Smart Home — System Requirements

This document translates the initial business context into requirements for a prototype. Requirements should be reviewed and updated when the team confirms its hardware and implementation stack.

## 1. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall receive status updates from supported devices or simulated devices. | Must |
| FR-02 | The system shall present the latest available device status to an authorized user. | Must |
| FR-03 | The system shall allow an authorized user to send an on/off command to a supported light. | Must |
| FR-04 | The system shall receive and display temperature readings from a supported sensor. | Must |
| FR-05 | The system shall process motion events from a supported sensor or simulator. | Should |
| FR-06 | The system shall support at least one configurable automation rule. | Should |
| FR-07 | The system should notify a user when a configured event occurs, if a notification channel is implemented. | Could |
| FR-08 | The system should indicate when a device is offline or has not reported recently, where device data permits. | Should |
| FR-09 | The system shall restrict device-control actions to authorized users. | Must |

## 2. Non-functional requirements

- **Usability:** the main dashboard and controls should be understandable without specialist training.
- **Reliability:** the system should handle unavailable devices and communication failures without crashing.
- **Performance:** normal dashboard actions should provide feedback promptly under the expected prototype load.
- **Security:** authentication and authorization should protect device-control functions; credentials and secrets must not be committed to the repository.
- **Privacy:** collect only data needed for the prototype, and explain what sensor data is stored or transmitted.
- **Maintainability:** separate device communication, business logic, and user-interface concerns where practical.
- **Extensibility:** make it possible to add compatible devices or automation rules without redesigning the whole project.
- **Observability:** record useful errors and connection status without logging passwords, tokens, or other secrets.

## 3. Acceptance criteria

### Device status
- Given a supported device is connected and reports a state, when the dashboard is opened, then the latest received state is shown.
- Given a device has not reported or is disconnected, when the device list is viewed, then its state is not falsely presented as confirmed online.

### Lighting control
- Given an authorized user and an available light, when the user sends an on/off command, then the system sends the corresponding command and reports the available result.
- Given an unauthorized user, when they attempt to control a light, then the action is rejected.

### Temperature monitoring
- Given a temperature sensor reports a reading, when the temperature view is opened, then the latest available reading is displayed with its unit and timestamp where available.

### Motion event
- Given motion detection is configured, when a motion event is received, then the system processes the event and applies the configured rule.

### Automation
- Given an enabled rule and a matching trigger, when the trigger occurs, then the configured action is executed.
- Given a rule is disabled, when its trigger occurs, then the associated action is not executed.

## 4. Security and privacy considerations

- Do not store credentials, API keys, access tokens, or private network details in source files.
- Use environment variables or an ignored local configuration file for secrets.
- Authenticate users before exposing remote device controls.
- Apply authorization checks to control and configuration operations.
- Prefer encrypted transport when supported by the selected platform.
- Limit retained sensor history to what is needed for the project.
- Treat motion and occupancy data as potentially sensitive household information.

## 5. Open decisions

The project team still needs to decide:
- Which physical devices or simulators will be used.
- Which communication protocol and message format will be adopted.
- Whether a cloud service, local server, or hybrid setup will host the application.
- Which notification channel, if any, will be implemented.
- How user accounts and permissions will be represented.
- Which tests and measurable performance targets are appropriate.
