# Agros Verification Matrix

| Requirement | Test ID | Test Method | Evidence Required | Status |
|---|---|---|---|---|
| REQ-001 Receive STN telemetry | TST-001 | End-to-end STN, nRF24, ESP32, serial, and MQTT test; record packet delivery ratio, missing sequences, and latency over repeated trials at defined range and environment | Raw packets, broker logs, test conditions, and reproducible pass thresholds | Planned |
| REQ-002 Display field status | TST-002 | HMI test with valid, stale, missing, and invalid readings | Screenshots and test log | Planned |
| REQ-003 Core operation without internet | TST-003 | Disconnect internet and exercise sensing, HMI, and local state recovery | Event log and recovery observation | Planned |
| REQ-004 Versioned telemetry schema; NFR-001 | TST-004 | Schema review plus valid, missing, invalid, duplicate, stale, and out-of-order payload tests | Schema, sequence checks, timestamp checks, and integration log | TBD |
| REQ-005 Bounded safe irrigation; NFR-003 | TST-005 | Controlled actuator test for maximum runtime, manual stop, communication loss, timeout, feedback failure, reset, and recovery | Dry-run evidence, safety interlock evidence, timing logs, and written pass thresholds | Planned |
| REQ-006 AI confidence and limitations; NFR-004 | TST-006 | Independent dataset split and image/model evaluation; report precision, recall, F1, confusion data, calibration, and confidence threshold | Reproducible dataset record, model artifact, metrics, and HMI review | Planned |
| REQ-007 GSM processed alerts | TST-007 | Cellular alert delivery and failure-recovery test | Carrier log and alert evidence | Planned |
| REQ-008 Sensor freshness; NFR-002 | TST-008 | Sensor fault, stale-data, missing-data, and recovery injection | HMI output and data-state log | TBD |
| NFR-005 Power and environment budget | TST-009 | Record operating current, power-source limits, thermal behavior, ingress assumptions, and environmental limits | Hardware review, measurements, enclosure evidence, and declared limits | TBD |

## Provisional Acceptance Fields

These thresholds remain TBD until a requirements review is recorded. No test should be marked passed by an implementation preference alone.

- **TST-001:** Define minimum packet-delivery ratio, maximum acceptable missing-sequence burst, maximum p95 latency, distance, and environmental conditions.
- **TST-004:** Reject unknown schema versions and invalid units; preserve node, timestamp, and sequence integrity.
- **TST-005:** Define maximum runtime before hardware testing, maximum loss-detection timeout, manual-stop response time, feedback-failure behavior, and independent safe state.
- **TST-006:** Define held-out dataset policy, minimum approved precision/recall/F1, confidence calibration rule, and human-review fallback. No farmer-facing diagnosis is approved solely from the model's reported accuracy.
- **TST-009:** Record voltage, peak/idle current, battery or supply endurance assumptions, temperature range, ingress protection target, and enclosure/environmental limitations.

## Status Rules

- **Planned**: Test is identified but not executed.
- **Executed**: Test was run and evidence was recorded.
- **Passed**: Actual result met the predefined criterion.
- **Failed**: Actual result did not meet the criterion.
- **Validated**: Passed test and associated requirements are formally reviewed.

No test may be marked passed or validated without recorded evidence.
