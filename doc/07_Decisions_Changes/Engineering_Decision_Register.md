# Agros Engineering Decision Register

## DDR-001 Raspberry Pi 5 EPU

- **Status:** REPORTED / selected
- **Decision:** Use a Raspberry Pi 5 with 8 GB RAM as the central EPU.
- **Rationale:** Local Linux environment, peripheral support, sufficient processing, and computer-vision expansion potential.
- **Verification required:** Inspect the actual deployed board and operating configuration.

## DDR-002 nRF24L01 Field Communication

- **Status:** REPORTED / selected
- **Decision:** Use nRF24L01 modules for STN-to-EPU receiver communication.
- **Rationale:** Low-cost, low-power, SPI integration, and node addressing.
- **Verification required:** Formal range, retry, latency, packet-loss, power, and interference tests.

## DDR-003 ESP32 Receiver

- **Status:** REPORTED / selected
- **Decision:** Use an ESP32 as the nRF24 receiver and serial coprocessor.
- **Rationale:** nRF24 support and interface with serial peripherals.
- **Verification required:** Source pin map, firmware revision, serial behavior, and power configuration.

## DDR-004 MQTT Internal Messaging

- **Status:** REPORTED / selected
- **Decision:** Use Mosquitto MQTT on localhost port 1883.
- **Rationale:** Decouples ingestion, storage, dashboard, and decision components.
- **Verification required:** Broker configuration, topic hierarchy, reconnect behavior, schema, and security review.

## DDR-005 Edge-First Operation

- **Status:** Current design principle
- **Decision:** Keep essential monitoring and local interaction independent of continuous internet connectivity.
- **Rationale:** Field environments may have intermittent or unavailable network coverage.
- **Verification required:** Disconnect and recovery tests.

## DDR-006 Farmer-facing AI

- **Status:** PLANNED
- **Decision:** Provide AI-assisted disease, pest, nutrient, irrigation, drought, flood, and heat analysis when models are validated.
- **Constraints:** Predictions require suitable datasets, confidence reporting, limitations, and human review.
- **Verification required:** Dataset and model validation before deployment.

## DDR-007 Irrigation Automation

- **Status:** PLANNED; not validated
- **Decision:** Support farmer-triggered and later intelligent irrigation only with bounded and fail-safe control.
- **Constraints:** Manual stop, maximum runtime, communication-loss timeout, actuator feedback, and independent safe state.
- **Verification required:** Controlled hardware and software safety testing.
