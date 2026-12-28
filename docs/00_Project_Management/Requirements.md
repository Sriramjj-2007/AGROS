# Agros Requirements

## Functional Requirements

| ID | Requirement | Priority | Verification | Status |
|---|---|---|---|---|
| REQ-001 | EPU shall receive STN telemetry | High | TST-001 | REPORTED |
| REQ-002 | EPU shall display field status | High | TST-002 | PLANNED |
| REQ-003 | EPU shall operate core functions offline | High | TST-003 | PLANNED |
| REQ-004 | MQTT telemetry shall use a versioned schema | High | TST-004 | TBD |
| REQ-005 | Irrigation activation shall be bounded and reversible | High | TST-005 | PLANNED |
| REQ-006 | AI recommendations shall display confidence and limitations | High | TST-006 | PLANNED |
| REQ-007 | GSM shall send processed alerts | Medium | TST-007 | PLANNED |
| REQ-008 | Sensor freshness shall be visible | High | TST-008 | TBD |

## Non-functional Requirements

| ID | Requirement | Priority | Verification | Status |
|---|---|---|---|---|
| NFR-001 | Telemetry shall preserve node identity and timestamps | High | TST-004: schema and timestamp-integrity test | TBD |
| NFR-002 | Unavailable sensors shall not appear current | High | TST-008: stale and missing sensor fault-injection test | TBD |
| NFR-003 | Irrigation shall enter a safe state on timeout or communication loss | High | TST-005: runtime, stop, timeout, and loss fail-safe test | TBD |
| NFR-004 | AI predictions shall be distinguishable from confirmed diagnoses | High | TST-006: model and HMI review | TBD |
| NFR-005 | Field hardware shall have a documented power and environmental budget | Medium | TST-009: power and environmental limits review | TBD |

## Traceability

Requirements should trace through system design, implementation, experiment, test report, and validation status. Current statuses are provisional and require evidence.
