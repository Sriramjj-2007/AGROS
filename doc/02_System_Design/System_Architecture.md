# Agros System Architecture

## Architecture Intent

Agros separates field sensing, wireless reception, edge processing, local interaction, data storage, decision support, control, and remote communication into modular subsystems.

Core operation is intended to remain available without internet connectivity.

## Logical Architecture

```mermaid
flowchart LR
    STN[Soil Telemetry Nodes] --> RF[nRF24L01]
    RF --> ESP[ESP32 Receiver]
    ESP -->|USB Serial 115200 baud| EPU[Raspberry Pi 5 EPU]
    EPU --> MQTT[Local Mosquitto MQTT]
    MQTT --> STORE[Local Data Storage - TBD]
    MQTT --> DECIDE[Decision Engine - Planned]
    MQTT --> AI[Local AI - Planned]
    MQTT --> HMI[Local HMI - Planned]
    HMI --> CTRL[Actuator Controller - Planned]
    CTRL --> IRR[Irrigation System - TBD]
    ESP -.planned.-> GSM[GSM Module]
    GSM -.planned.-> MOBILE[Farmer Device]
```

## Subsystems

### 1. Soil Telemetry Nodes

- Collect soil and later environmental measurements.
- Process measurements locally.
- Transmit node identity and readings by nRF24L01.
- Maintain node health and communication state where implemented.

The first bench prototype is soil-moisture only. Temperature, humidity, light, and water-level sensors are not confirmed as integrated.

### 2. ESP32 Receiver

- Receives nRF24L01 packets.
- Parses and validates incoming data.
- Forwards telemetry through USB serial.
- May later coordinate joystick and GSM functions.

### 3. Raspberry Pi 5 EPU

Responsibilities include:

- Serial ingestion.
- Telemetry validation.
- MQTT publication and subscription.
- Local storage.
- Decision processing.
- HMI operation.
- AI inference.
- Irrigation command coordination.
- Logs and alert preparation.

### 4. MQTT Integration

Reported configuration:

- Broker: Mosquitto.
- Address: localhost.
- Port: 1883.
- Topic: `farmos/telemetry`.
- QoS: 1.
- Farm ID: `KARNA123`.
- Device ID: `ESP32_SENSOR_NODE`.

The topic and identifiers retain legacy `FarmOS` naming. They require formal migration/versioning for Agros.

### 5. Data Schema

The final telemetry format is TBD. A future schema should include:

- Schema version.
- Farm ID.
- Node ID.
- Message ID.
- UTC timestamp.
- Measurement name and unit.
- Calibrated and raw value where useful.
- Sensor status.
- Battery and communication health.
- Sequence or packet information.

Missing values, stale readings, calibration state, and invalid readings must remain distinguishable.

### 6. HMI and Commands

The local interface is planned to show field readings, node health, warnings, and irrigation status.

Irrigation commands require:

- Target identity.
- Command ID and timestamp.
- Authorization source.
- Maximum runtime.
- Expiry state.
- Operator acknowledgment.
- Actuation result and audit record.

## Open Architecture Decisions

- Final microcontroller and radio versions.
- Exact RF configuration and range.
- MQTT topic hierarchy and schema versioning.
- Database engine and retention policy.
- HMI framework and touchscreen integration.
- AI model deployment and resource limits.
- GSM hardware and message protocol.
- Irrigation actuator architecture and electrical isolation.
- Backup power and graceful shutdown behavior.
