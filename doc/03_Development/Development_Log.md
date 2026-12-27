# Agros Development Log

## 2026-12-27

### Documentation Consolidation

- Consolidated the Agros/FarmOS technical draft into `all.txt`.
- Created the core documentation structure.
- Established evidence classifications for reported, planned, and verified information.
- No source-code or firmware tree was available for direct verification during this documentation pass.

## 2026-12-27

### Reported Technical Baseline

The available project record describes the following sequence:

1. Initial Agros distributed-monitoring concept.
2. Raspberry Pi 5, 8 GB selected for the EPU.
3. Raspberry Pi OS configuration recorded.
4. nRF24L01 selected for STN-to-ESP32 communication.
5. ESP32 serial receiver configured for USB communication with the EPU.
6. Mosquitto MQTT selected for local telemetry integration.
7. `Backend/serial_ingester.py` identified as the intended serial ingestion component.
8. A 5-inch local HMI and joystick navigation direction established.
9. AI, irrigation, GSM, camera, and water monitoring added to the planned scope.

These entries are reported project context unless source code, hardware, or test evidence is attached.

## Open Development Entries

- [ ] Record exact repository structure and source revisions.
- [ ] Record firmware revisions for STN and ESP32.
- [ ] Record serial ingester implementation and operational status.
- [ ] Record HMI implementation and dependencies.
- [ ] Record database implementation.
- [ ] Record irrigation implementation and safety design.
- [ ] Record AI model selection and validation.
- [ ] Record GSM integration and remote interface.
