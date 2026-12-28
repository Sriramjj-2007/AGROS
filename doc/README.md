# Agros / FarmOS Engineering Documentation

This directory contains the engineering documentation for Agros, a modular edge-AI smart agriculture platform.

The consolidated technical draft is [consolidated](consolidated.md). It should be treated as source material pending repository, hardware, and test verification.

## Evidence convention

- **VERIFIED**: Confirmed by an implementation, hardware inspection, source artifact, or test record.
- **REPORTED**: Provided in project records but not independently verified.
- **PLANNED**: Intended work or a design direction.
- **TBD**: Required information is not currently available.

A design decision is not an implementation. A successful bench observation is not a field-validated result.

## Documentation set

| Document | Purpose | Evidence status |
|---|---|---|
| [Project Master Document](00_Project_Management/Project_Master_Document.md) | Project summary, objectives, scope, requirements, and status | Consolidated draft |
| [Requirements](00_Project_Management/Requirements.md) | Functional and non-functional requirement register | Draft |
| [System Architecture](02_System_Design/System_Architecture.md) | Intended system and data-flow architecture | Planned and reported |
| [Hardware Configuration](02_System_Design/Hardware_Configuration.md) | Recorded central, node, receiver, and interface hardware | Reported |
| [Development Log](03_Development/Development_Log.md) | Chronological development record | Reported; repository evidence pending |
| [nRF24 Experiment](04_Experiments/nRF24_Communication_Experiment.md) | Wireless communication test record | Reported result |
| [Verification Matrix](05_Testing_Validation/Verification_Matrix.md) | Requirements, test methods, evidence, and status | Planned |
| [Engineering Decision Register](07_Decisions_Changes/Engineering_Decision_Register.md) | Architecture and implementation decisions | Mixed; verification pending |
| [Document Register](09_Documentation/Document_Register.csv) | Index of project documentation | Established |
| [Consolidated Technical Record](consolidated.md) | Complete source draft and development history | Draft |

## Highest-priority verification

1. Confirm source-code and firmware locations.
2. Verify the Raspberry Pi OS, serial device, MQTT configuration, and ingester implementation.
3. Confirm the exact STN controller, sensor, radio, display, and joystick revisions.
4. Reproduce nRF24 testing with packet counts, duration, range, antennas, and interference conditions.
5. Calibrate soil sensing and record measurement accuracy.
6. Design and test irrigation fail-safe behavior before actuator control is considered operational.
7. Establish AI datasets, model accuracy, and inferencing requirements before farmer-facing predictions.

## Safety notice

Irrigation control must include a maximum runtime, manual emergency stop, communication-loss timeout, actuator feedback where appropriate, and an independent safe state. None of these capabilities may be described as implemented without verified hardware and test evidence.
