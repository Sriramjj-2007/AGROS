# Agros Project Master Document

| Field | Value |
|---|---|
| Project name | Agros |
| Legacy/FarmOS name | FarmOS |
| Project identifier | TBD |
| Document type | Project Master Technical Record |
| Version | 0.2 |
| Last updated | 2026-12-27 |
| Documentation status | Consolidated draft; technical verification pending |

## Executive Summary

Agros is intended to be a modular, edge-AI smart agriculture platform for distributed field monitoring, local decision support, farmer interaction, irrigation assistance, environmental risk awareness, and remote alerts.

The architecture is edge-first. Distributed Soil Telemetry Nodes (STNs) collect field measurements, an ESP32 receiver forwards telemetry through USB serial, and a Raspberry Pi 5 Edge Processing Unit (EPU) ingests, processes, stores, displays, and acts on the data. Internet connectivity is not intended to be required for core local functions.

## Objectives

1. Monitor soil and environmental conditions.
2. Collect data from distributed agricultural sensor nodes.
3. Identify possible crop disease, pest, and nutrient problems using validated AI.
4. Support irrigation decisions using field measurements.
5. Monitor water accumulation and environmental risk conditions.
6. Identify potential drought, flood, and heat risks.
7. Provide local processing and a farmer-facing HMI.
8. Support future cellular alerts and module expansion.

## Scope

### In Scope for the Planned Baseline

- Raspberry Pi 5 EPU.
- STN soil-moisture sensing.
- nRF24L01 wireless telemetry.
- ESP32 receiver and USB serial integration.
- MQTT telemetry ingestion.
- Local dashboard and future touchscreen/joystick interaction.
- Local storage and decision support.
- Environmental sensing, AI, irrigation, GSM, and camera integration as future modules.

### Not Yet Verified or Implemented

- Complete source-code repository baseline.
- Production telemetry schema and database schema.
- HMI implementation and touch integration.
- AI datasets, models, and accuracy.
- Irrigation actuators and safety interlocks.
- Water-level sensing.
- GSM module and remote dashboard.
- Field reliability, sensor accuracy, and regulatory compliance.

## Requirements

| ID | Requirement | Priority | Evidence / verification | Status |
|---|---|---|---|---|
| REQ-001 | EPU shall receive STN telemetry | High | End-to-end packet test | REPORTED; unverified |
| REQ-002 | EPU shall display local field status | High | HMI integration test | PLANNED |
| REQ-003 | EPU shall run core functions without internet | High | Internet-disconnection test | PLANNED |
| REQ-004 | MQTT telemetry shall use a versioned schema | High | Schema review and integration test | TBD |
| REQ-005 | Irrigation shall require bounded, authorized activation | High | Fail-safe and actuator test | PLANNED |
| REQ-006 | AI recommendations shall include confidence and limitations | High | Model evaluation and HMI review | PLANNED |
| REQ-007 | GSM shall send processed alerts | Medium | Cellular end-to-end test | PLANNED |
| REQ-008 | Sensor freshness shall be visible to the operator | High | Fault-injection test | TBD |

## Recorded Hardware Baseline

| Subsystem | Recorded Configuration | Evidence |
|---|---|---|
| EPU | Raspberry Pi 5, 8 GB RAM | REPORTED |
| STN | Arduino Nano-based bench prototype mentioned | REPORTED; exact revision TBD |
| STN sensor | Soil-moisture sensor | REPORTED; model/calibration TBD |
| Field radio | nRF24L01 | REPORTED |
| Receiver | ESP32 | REPORTED |
| EPU interface | USB serial at `/dev/ttyUSB0`, 115200 baud | REPORTED |
| Messaging | Mosquitto, localhost:1883 | REPORTED |
| MQTT topic | `farmos/telemetry`, QoS 1 | REPORTED |
| HMI | 5-inch 800 × 480 with XPT2046 | PLANNED; integration unverified |
| Joystick | ESP32 GPIO 32/33/13 | REPORTED; integration unverified |

## Known Risks

| Risk | Impact | Required Mitigation |
|---|---|---|
| nRF24 packet loss | Missing or stale readings | Repeated range, interference, retry, and link-health testing |
| Soil sensor drift | Incorrect irrigation advice | Soil-specific calibration and ongoing validation |
| Unsafe actuation | Crop damage or equipment injury | Independent safe state, manual stop, maximum runtime, and feedback |
| Internet loss | Remote monitoring failure | Local operation, buffering, and recovery testing |
| Unvalidated AI | Incorrect diagnosis or recommendation | Dataset validation, confidence display, human review, and conservative fallback |
| Power and corrosion | Field failure | Power-budget, enclosure, ingress, and environmental testing |

## Current Engineering Assessment

Agros has a documented intended architecture and several reported hardware/configuration baselines. The next milestone is a reproducible end-to-end telemetry pipeline:

`STN → nRF24L01 → ESP32 → USB Serial → Raspberry Pi → MQTT → Local Storage → Dashboard`

Until source, hardware, and test evidence are recorded, the project remains an actively developing prototype rather than a validated agricultural deployment system.

## Revision History

| Version | Date | Changes |
|---|---|---|
| 0.2 | 2026-12-27 | Consolidated technical baseline and evidence classifications |
