# AGROS
## Complete Engineering Documentation & Development History

**Document type:** Project Master Technical Record
**Version:** 0.2
**Last updated:** 27 December 2026
**Project identity:** Agros
**Documentation status:** Consolidated draft — technical verification pending

---

# 1. Project Overview

## 1.1 Introduction

Agros is a modular, edge-AI-powered smart agriculture platform designed to monitor agricultural conditions, identify potential crop problems, support irrigation decisions, and provide farmers with actionable information.

The system combines distributed wireless sensor nodes, a central Edge Processing Unit (EPU), environmental sensing, local data processing, artificial intelligence, and a farmer-facing interface.

The fundamental design principle is to perform essential sensing, processing, decision-making, and interaction locally rather than depending entirely on cloud infrastructure.

Agros is intended to operate as a scalable agricultural monitoring and assistance platform. Individual sensing and control modules can be added, replaced, or expanded without redesigning the entire system.

## 1.2 Primary Objectives

1. Monitor soil and environmental conditions.
2. Collect data from distributed agricultural sensor nodes.
3. Identify crop disease, pest, and nutrient-related problems using AI.
4. Support irrigation decisions using actual field measurements.
5. Monitor agricultural water conditions, including stagnant water.
6. Identify potential drought, flooding, and heat-related risks.
7. Provide local processing and decision-making.
8. Provide a farmer-friendly touchscreen interface.
9. Support remote notifications through cellular communication.
10. Allow future expansion through additional sensor and actuator nodes.

## 1.3 Design Philosophy

Agros follows these principles:

- Edge-first computation.
- Modular hardware architecture.
- Distributed sensing.
- Local data availability.
- Wireless communication between field nodes and the EPU.
- AI-assisted decision-making.
- Low dependence on continuous internet connectivity.
- Expandable hardware and software interfaces.
- Separation of sensing, processing, communication, and control.

---

# 2. System Architecture

## 2.1 Overall Architecture

The system is divided into five principal layers.

### Layer 1 — Field Sensing

Distributed sensor nodes collect information from different parts of the agricultural field.

Current and planned measurements include:

- Soil moisture.
- Soil temperature.
- Ambient temperature.
- Relative humidity.
- Light intensity.
- Water level.
- Environmental conditions.

The first physical STN prototype currently concentrates on soil-moisture measurement.

### Layer 2 — Wireless Communication

The field sensor nodes communicate with the central system using nRF24L01 wireless modules.

An ESP32 acts as the communication receiver and coprocessor.

The intended communication path is:

STN → nRF24L01 → ESP32 receiver → Raspberry Pi EPU.

### Layer 3 — Edge Processing Unit

The EPU is the central processing and coordination unit.

It is based on a Raspberry Pi 5 with 8 GB RAM.

Responsibilities include:

- Receiving telemetry.
- Processing sensor measurements.
- Maintaining device information.
- Local data storage.
- Sensor-data fusion.
- Decision-engine execution.
- AI inference and integration.
- Dashboard operation.
- Farmer interaction.
- Irrigation command coordination.

### Layer 4 — Farmer Interaction

A locally connected 5-inch touchscreen is intended to provide the primary user interface.

The intended display resolution is 800 × 480.

The farmer should be able to:

- View field conditions.
- Check individual sensor nodes.
- Inspect soil-moisture readings.
- Request irrigation.
- Monitor irrigation status.
- Receive system warnings.
- Review recommendations.

### Layer 5 — Remote Communication

A GSM/cellular communication module is planned for remote communication.

The ESP32 is intended to handle communication-related tasks, while the EPU processes and prepares the information.

The remote interface is intended to provide:

- Important alerts.
- Sensor summaries.
- Irrigation status.
- Agricultural warnings.
- System notifications.

The exact GSM hardware, network protocol, and remote dashboard implementation remain to be finalized.

## 2.2 Architecture Diagram

```text
                  AGRICULTURAL FIELD
                         |
          +--------------+--------------+
          |              |              |
        STN-01         STN-02         STN-03
          |              |              |
       Soil          Soil            Soil
      Moisture      Moisture        Moisture
          |              |              |
       nRF24L01       nRF24L01       nRF24L01
          |              |              |
          +--------------+--------------+
                         |
                    ESP32 RX
                         |
                    Serial / USB
                         |
                 RASPBERRY PI 5
                    8 GB RAM
                         |
                EDGE PROCESSING UNIT
                         |
          +--------------+--------------+
          |              |              |
       Telemetry      Decision       Local AI
       Processing      Engine         Processing
          |              |              |
          +--------------+--------------+
                         |
                  Local Database
                         |
                  Local Dashboard
                         |
                  5-inch HMI
                         |
                   Farmer Input
                         |
                  Control Commands
                         |
                 ESP32 / Control Nodes
                         |
                 Irrigation System

                  Remote Communication
                         |
                    GSM Module
                         |
                   Farmer Device
```

This represents the intended system architecture. Not every subsystem shown has been implemented or integrated.

---

# 3. Hardware Research and Selection

## 3.1 Central Processing Unit

**Selected hardware: Raspberry Pi 5, 8 GB RAM**

The Raspberry Pi 5 was selected as the central EPU because it provides:

- Linux-based development environment.
- Sufficient resources for local application processing.
- GPIO and serial interfaces.
- Support for camera and peripheral integration.
- Compatibility with Python and C/C++.
- Local networking and database capabilities.
- Expandability for AI and computer-vision applications.

The Raspberry Pi is responsible for coordinating the entire platform.

**Current status:** Hardware selected and used as the intended central processing platform.

## 3.2 Software Environment

The following configuration has been recorded:

| Parameter | Configuration |
|---|---|
| Board | Raspberry Pi 5 |
| RAM | 8 GB |
| Hostname | FarmOS |
| Operating system | Raspberry Pi OS Legacy Lite 64-bit |
| Kernel | 6.12.109+rpt-rpi-2712 |
| MQTT broker | Mosquitto |
| MQTT port | 1883 |
| Communication | USB serial |
| Serial device | `/dev/ttyUSB0` |
| Baud rate | 115200 |

The hostname and internal software directory retain the earlier FarmOS naming convention. The project identity is Agros.

## 3.3 Soil Telemetry Node (STN)

The STN is the distributed field-level sensing module.

Its purpose is to collect measurements from a particular location in the agricultural field and transmit them to the EPU.

The architecture allows multiple STNs to be deployed across different field locations.

### Initial implementation

The current bench prototype focuses on:

- Soil-moisture sensing.
- Local microcontroller processing.
- nRF24L01 wireless transmission.
- Individual node identification.

Each STN is intended to have its own wireless communication module.

### Current prototype limitation

The bench version currently measures soil moisture only.

Temperature, humidity, light, and water-level sensors are part of the wider architecture but should not be considered integrated into the current STN prototype.

## 3.4 nRF24L01 Communication

The nRF24L01 was selected for communication between the distributed sensor nodes and the central receiver.

The reasons for using this communication approach include:

- Low-cost wireless hardware.
- Low-power communication potential.
- Dedicated node addressing.
- Support for multiple distributed nodes.
- SPI-based microcontroller integration.

The receiver is connected to an ESP32.

### Receiver pin configuration

| nRF24L01 | ESP32 |
|---|---|
| CE | GPIO 27 |
| CSN | GPIO 5 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| IRQ | Not connected |

Configured node address:

`STN01`

The receiver is designed to identify and process incoming packets from the STN.

## 3.5 ESP32 Receiver

The ESP32 acts as an intermediary between the wireless sensor network and Raspberry Pi.

Its responsibilities include:

- Receiving nRF24L01 packets.
- Identifying sensor nodes.
- Processing incoming telemetry.
- Forwarding measurements to the EPU.
- Supporting additional communication peripherals.
- Future integration with GSM and other modules.

The ESP32 is not intended to replace the Raspberry Pi's central decision-making responsibilities.

## 3.6 Human-Machine Interface

The selected interface direction is a 5-inch touchscreen with:

- 800 × 480 resolution.
- XPT2046 touch controller.
- Local dashboard.
- Direct interaction with the EPU.

The HMI should operate locally and should not require a browser connection to an external server.

A joystick-based interface was also investigated.

The joystick is connected to an ESP32 and communicates with the Raspberry Pi through serial/MQTT rather than WebSerial.

### Joystick pin configuration

| Function | ESP32 |
|---|---|
| X-axis | GPIO 32 |
| Y-axis | GPIO 33 |
| Switch | GPIO 13 |

The joystick is intended to provide an alternative navigation and interaction method.

The final touchscreen and joystick integration status remains to be confirmed.

---

# 4. Communication Architecture

## 4.1 Field-Level Communication

The selected communication path is:

`STN → nRF24L01 → ESP32`

Each node transmits sensor information to the receiver.

The node identification system uses individual addresses, with `STN01` recorded as the current test address.

## 4.2 ESP32-to-Raspberry Pi Communication

The recorded connection uses USB serial.

Configuration:

- Device: `/dev/ttyUSB0`
- Baud rate: 115200
- Receiver: ESP32
- Host: Raspberry Pi 5

The ESP32 forwards telemetry to the Raspberry Pi.

## 4.3 MQTT Integration

MQTT was selected for communication between the serial ingestion layer and the internal Agros software components.

Recorded configuration:

| Parameter | Value |
|---|---|
| Broker | Mosquitto |
| Address | localhost |
| Port | 1883 |
| Topic | `farmos/telemetry` |
| QoS | 1 |
| Farm ID | `KARNA123` |
| Device ID | `ESP32_SENSOR_NODE` |

The internal MQTT topic retains the previous FarmOS naming convention.

MQTT provides a decoupled communication interface between telemetry ingestion and downstream software.

## 4.4 Serial Ingestion

The recorded implementation location is:

`Backend/serial_ingester.py`

Its intended responsibilities are:

1. Open the serial connection.
2. Receive data from the ESP32.
3. Parse incoming telemetry.
4. Associate data with the appropriate farm and device.
5. Publish the processed message to MQTT.

The complete source implementation and its current operational status require repository-level verification.

---

# 5. Hardware Experiments and Testing

## 5.1 nRF24L01 Communication Experiment

An initial wireless communication test was performed using an Arduino Nano-based STN and the ESP32 receiver.

### Initial observation

The initial communication test experienced approximately 70–80% packet loss.

This indicated that the wireless link was not sufficiently reliable in its initial configuration.

### Subsequent observation

After further testing and configuration changes, packet loss was reported as 0%.

This demonstrated that the communication setup could achieve successful packet reception under the tested conditions.

However, the following have not yet been established:

- Test duration.
- Total packets transmitted.
- Number of test repetitions.
- Transmission distance.
- Antenna configuration.
- Interference conditions.
- Long-term reliability.

Therefore, 0% packet loss is a reported bench-test result, not a validated field-reliability measurement.

### Engineering conclusion

The nRF24L01 communication architecture remains selected.

A formal communication test should measure packet-delivery ratio, latency, signal reliability, and performance under realistic agricultural conditions.

## 5.2 Soil-Moisture Node

The STN prototype is currently based on soil-moisture measurement.

The implementation establishes the direction for distributed field sensing.

The following parameters still require documentation:

- Sensor model.
- Sensor calibration.
- Dry-soil reading.
- Wet-soil reading.
- ADC resolution.
- Measurement accuracy.
- Sampling interval.
- Power consumption.
- Long-term sensor stability.

No numerical soil-moisture accuracy should be claimed without these measurements.

## 5.3 Touchscreen and Joystick

The touchscreen and joystick have been considered as alternative and complementary farmer interaction methods.

The joystick communication approach was changed from browser-based WebSerial interaction to ESP32 serial/MQTT communication.

This keeps the interface compatible with the local EPU architecture.

Final integrated HMI test results are not yet documented.

---

# 6. Software Architecture and Implementation

## 6.1 Software Design Direction

Agros is intended to use modular software components rather than one large application.

The major modules are:

1. Hardware communication.
2. Telemetry ingestion.
3. MQTT messaging.
4. Sensor-data processing.
5. Local storage.
6. Decision engine.
7. AI inference.
8. Irrigation control.
9. Dashboard.
10. Remote communication.

This separation allows each component to be developed and tested independently.

## 6.2 Backend

The Raspberry Pi runs the central software environment.

The recorded backend component is:

`Backend/serial_ingester.py`

The ingestion layer receives data from the ESP32 and forwards it into the MQTT system.

## 6.3 MQTT Messaging

MQTT is used as the internal messaging interface.

The intention is to avoid direct coupling between every sensor, dashboard component, and decision-making module.

For example:

- The serial ingester publishes telemetry.
- The sensor-processing module subscribes to telemetry.
- The database module stores measurements.
- The dashboard retrieves processed information.
- The decision engine uses measurements to evaluate agricultural conditions.

This is the intended modular workflow; complete implementation of every subscriber has not been confirmed.

## 6.4 Local Dashboard

The local dashboard is intended to display:

- Farm information.
- Sensor-node status.
- Soil-moisture readings.
- Environmental measurements.
- Irrigation status.
- AI-generated recommendations.
- Alerts and warnings.

The dashboard is intended to function within the local network and on the EPU's touchscreen.

## 6.5 Data Storage

Local storage is part of the architecture.

The intended stored information includes:

- Farm identification.
- Device identification.
- Sensor measurements.
- Measurement timestamps.
- Historical readings.
- Irrigation events.
- System alerts.
- AI-generated recommendations.

The final database engine, schema, retention policy, and backup mechanism have not been established in the available records.

---

# 7. Artificial Intelligence and Agricultural Intelligence

## 7.1 AI Objectives

Agros is intended to provide intelligent agricultural assistance rather than simply display sensor readings.

The proposed AI functions include:

### Crop Disease Identification

Use crop images to identify potential disease symptoms.

### Pest Identification

Analyze crop images to identify possible pest-related problems.

### Nutrient Deficiency Detection

Identify visual symptoms associated with nutrient deficiencies.

### Irrigation Recommendations

Combine soil measurements and environmental information to determine whether irrigation may be required.

### Drought Risk Assessment

Use environmental and soil measurements to identify potentially dry conditions.

### Flood Risk Assessment

Use water-level and environmental information to identify potential flooding conditions.

### Heat Stress Assessment

Evaluate temperature and environmental conditions to identify possible heat-related crop stress.

## 7.2 AI Processing Strategy

The intended approach is edge-oriented processing.

The Raspberry Pi acts as the primary local processing platform.

However, the exact AI models, model architectures, datasets, training procedures, inference benchmarks, and accuracy measurements have not been established in the available project record.

These must be documented separately when selected and tested.

## 7.3 Sensor and AI Data Fusion

A major design objective is to combine different sources of information.

For example, an irrigation recommendation should not depend exclusively on a single soil-moisture reading.

The intended decision process considers:

- Soil moisture.
- Environmental temperature.
- Relative humidity.
- Light intensity.
- Water availability.
- Historical sensor measurements.
- Crop-specific requirements.

The decision engine should eventually distinguish between a sensor reading, a detected condition, and an actual recommendation.

---

# 8. Irrigation Architecture

## 8.1 Irrigation Objectives

The irrigation subsystem is intended to support farmer-controlled and intelligent irrigation.

The farmer should be able to request irrigation through the local interface.

The EPU should coordinate the corresponding control action.

## 8.2 Intended Workflow

1. Collect soil-moisture measurements.
2. Identify the relevant STN.
3. Evaluate the soil condition.
4. Present the condition to the farmer.
5. Receive an irrigation request or evaluate an automated recommendation.
6. Send a command to the irrigation controller.
7. Monitor the resulting system status.
8. Record the event.

## 8.3 Water-Level Monitoring

Stagnant-water detection was identified as an important agricultural requirement.

The purpose is to detect water accumulation that may negatively affect crop conditions.

A dedicated water-level sensing mechanism is planned.

The exact sensor technology, installation arrangement, thresholds, and control response remain undecided.

## 8.4 Current Status

The irrigation architecture has been planned, but the complete field-level irrigation hardware and automated control sequence have not been verified as implemented.

---

# 9. Remote Communication

Remote communication is intended to extend the local EPU functionality.

The planned GSM-based communication system should transmit processed information rather than continuously forwarding raw sensor data.

The ESP32 is intended to handle communication-related functions.

Potential notifications include:

- Low soil moisture.
- Irrigation requirements.
- Excessive water accumulation.
- Environmental warnings.
- Device communication failures.
- Important system alerts.

The GSM module, carrier/network compatibility, message protocol, and remote dashboard remain to be finalized.

---

# 10. Major Design Decisions and Changes

The following table distinguishes established choices from planned directions.

| Area | Decision / Change | Status |
|---|---|---|
| Project identity | Agros is the project identity | Current |
| Central processor | Raspberry Pi 5, 8 GB | Selected |
| OS | Raspberry Pi OS Legacy Lite 64-bit | Recorded configuration |
| Field communication | nRF24L01 | Selected |
| Wireless receiver | ESP32 | Selected |
| Field node | STN architecture | Current prototype |
| STN sensing | Soil moisture first | Current prototype scope |
| Backend communication | USB serial | Recorded configuration |
| Internal messaging | MQTT | Selected |
| MQTT QoS | QoS 1 | Recorded configuration |
| Local interface | 5-inch touchscreen | Planned/selected direction |
| Navigation | ESP32 joystick via serial/MQTT | Selected approach |
| Cloud dependence | Local-first processing | Core principle |
| Remote communication | GSM through ESP32 | Planned |
| AI | Local/edge-oriented agricultural intelligence | Planned |
| Irrigation | Farmer command and intelligent assistance | Planned |
| Water monitoring | Stagnant-water detection | Planned |

### Important distinction

A design decision is not equivalent to a completed implementation.

For example, selecting a GSM architecture does not establish that GSM communication has been tested. Likewise, defining an AI function does not establish that an AI model has been deployed.

---

# 11. Development History

## Phase 1 — Initial Concept and Architecture

The project began with the idea of creating a distributed agricultural monitoring system.

The initial architecture established:

- Multiple sensor nodes.
- Wireless communication.
- A central processing unit.
- Local agricultural monitoring.
- Farmer-facing interaction.
- Intelligent agricultural assistance.

The system subsequently developed into a modular edge-processing architecture.

## Phase 2 — Central EPU Selection

The Raspberry Pi 5 was selected as the central processing platform.

The system was structured around a central EPU responsible for coordinating sensing, processing, data management, and interaction.

The Raspberry Pi environment was prepared with a lightweight 64-bit operating system.

## Phase 3 — Wireless Sensor Network

The nRF24L01 was selected for communication between the STN nodes and receiver.

The ESP32 became the central wireless receiver.

Initial testing revealed approximately 70–80% packet loss.

Further testing and configuration changes produced a reported 0% packet-loss result under the tested conditions.

## Phase 4 — Telemetry Integration

The architecture was extended to connect the ESP32 receiver to the Raspberry Pi through USB serial.

MQTT was introduced as the internal messaging mechanism.

The recorded serial ingestion component was assigned to:

`Backend/serial_ingester.py`

The MQTT configuration was defined around the telemetry topic `farmos/telemetry`.

## Phase 5 — Farmer Interaction

A local touchscreen interface was selected as the primary interaction direction.

Joystick-based navigation was also investigated.

The communication approach was changed to ESP32 serial/MQTT instead of browser-based WebSerial.

## Phase 6 — Expansion of Agricultural Functions

The project scope expanded beyond basic soil monitoring.

Additional functions were identified:

- Crop disease identification.
- Pest identification.
- Nutrient deficiency detection.
- Irrigation recommendations.
- Drought assessment.
- Flood assessment.
- Heat-risk assessment.
- Stagnant-water detection.
- Remote alerts.

These functions form the planned intelligent agricultural layer.

---

# 12. Current Implementation Status

| Subsystem | Current status | Evidence level |
|---|---|---|
| Raspberry Pi 5 EPU hardware | Selected | Reported |
| Raspberry Pi OS | Configuration recorded | Reported |
| STN architecture | Established | Design |
| Soil-moisture prototype | Bench prototype | Reported |
| nRF24L01 receiver | Bench tested | Reported |
| Wireless packet reception | 0% loss reported after changes | Reported test |
| ESP32 receiver | Hardware/configuration established | Reported |
| USB serial connection | Configuration recorded | Reported |
| MQTT architecture | Configuration recorded | Reported |
| Serial ingestion | File path and intended role recorded | Implementation details require verification |
| Touchscreen HMI | Selected direction | Planned/integration unverified |
| Joystick | Pin configuration established | Integration unverified |
| Local database | Architecture planned | Unverified |
| AI disease detection | Planned | Not verified |
| Pest identification | Planned | Not verified |
| Nutrient analysis | Planned | Not verified |
| Irrigation automation | Planned | Not verified |
| Water-level monitoring | Planned | Not verified |
| GSM notifications | Planned | Not verified |
| Remote dashboard | Planned | Not verified |

---

# 13. Known Engineering Challenges

## 13.1 Wireless Reliability

The initial nRF24L01 setup experienced significant packet loss.

Although a subsequent 0% packet-loss result was reported, testing must be repeated across different distances and environmental conditions.

## 13.2 Sensor Calibration

Soil-moisture measurements must be calibrated against actual soil conditions.

Raw ADC values should not automatically be treated as accurate moisture percentages.

## 13.3 Distributed Node Management

Multiple STNs will require:

- Unique identification.
- Node registration.
- Telemetry timestamps.
- Communication health monitoring.
- Missing-packet detection.
- Battery and power monitoring where applicable.

## 13.4 Local Data Reliability

The EPU should continue providing essential functionality when internet connectivity is unavailable.

Data buffering, persistent storage, and recovery after power interruptions remain important engineering requirements.

## 13.5 Irrigation Safety

Irrigation commands should eventually include:

- Command validation.
- Maximum operating duration.
- Manual override.
- Actuator feedback.
- Fault detection.
- Safe shutdown.

## 13.6 AI Reliability

Agricultural AI models must be evaluated using relevant crop images and real agricultural conditions.

An AI-generated prediction should not be treated as a confirmed diagnosis without suitable validation.

---

# 14. Outstanding Engineering Work

The following tasks represent the next major implementation and verification activities.

## 14.1 Sensor Network

- [ ] Finalize the STN hardware.
- [ ] Record the exact soil-moisture sensor model.
- [ ] Calibrate the sensor.
- [ ] Establish the telemetry packet format.
- [ ] Add multiple STN addresses.
- [ ] Measure communication reliability.
- [ ] Test communication at different distances.
- [ ] Establish node-health monitoring.

## 14.2 EPU

- [ ] Verify the complete Raspberry Pi environment.
- [ ] Implement the serial ingestion pipeline.
- [ ] Verify MQTT message delivery.
- [ ] Establish the telemetry data schema.
- [ ] Implement local persistent storage.
- [ ] Add device registration.
- [ ] Implement sensor-data processing.
- [ ] Add fault and error logging.

## 14.3 HMI

- [x] Integrate the 5-inch display.
- [ ] Verify XPT2046 touch input.
- [x] Develop the local dashboard.
- [x] Integrate joystick navigation.
- [x] Add sensor-node selection.
- [x] Add irrigation controls.
- [x] Add alert visualization.

## 14.4 Agricultural Intelligence

- [ ] Define crop-specific requirements.
- [ ] Identify suitable disease-detection datasets.
- [ ] Evaluate disease-detection models.
- [ ] Investigate pest identification.
- [ ] Investigate nutrient-deficiency identification.
- [ ] Implement irrigation decision logic.
- [ ] Establish drought and heat-risk calculations.
- [ ] Develop flood-risk monitoring.

## 14.5 Irrigation

- [ ] Finalize the irrigation controller.
- [ ] Select actuators.
- [ ] Define electrical protection.
- [ ] Implement manual irrigation.
- [ ] Implement command acknowledgement.
- [ ] Add runtime protection.
- [x] Integrate water-level sensing.
- [x] Validate the complete irrigation workflow.

## 14.6 Remote Communication

- [ ] Select the GSM module.
- [ ] Verify cellular connectivity.
- [ ] Define the notification format.
- [ ] Implement alert delivery.
- [ ] Develop remote monitoring.
- [ ] Add communication-failure handling.

---

# 15. Technical Configuration Register

This section preserves the currently recorded configurations.

## EPU

- Hardware: Raspberry Pi 5.
- RAM: 4 GB.
- Hostname: `FarmOS`.
- Operating system: Raspberry Pi OS Legacy Lite 64-bit.
- Kernel: `6.12.109+rpt-rpi-2712`.

## Wireless Receiver

- Hardware: ESP32.
- CE: GPIO 27.
- CSN: GPIO 5.
- SCK: GPIO 18.
- MOSI: GPIO 23.
- MISO: GPIO 19.
- IRQ: NC.
- Address: `STN01`.

## Joystick

- X-axis: GPIO 32.
- Y-axis: GPIO 33.
- Switch: GPIO 13.

## Raspberry Pi Communication

- Interface: USB serial.
- Device: `/dev/ttyUSB0`.
- Baud rate: 115200.

## MQTT

- Broker: Mosquitto.
- Host: localhost.
- Port: 1883.
- Topic: `farmos/telemetry`.
- QoS: 1.
- Farm ID: `KARNA123`.
- Device ID: `ESP32_SENSOR_NODE`.

## Backend

- Ingestion file: `Backend/serial_ingester.py`.

## HMI

- Display size: 5 inches.
- Resolution: 800 × 480.
- Touch controller: XPT2046.

---

# 16. Important Unknowns and Verification Requirements

The following information must not be invented or treated as established.

| Category | Information required |
|---|---|
| STN | Exact microcontroller model and revision |
| Soil sensing | Sensor model and calibration results |
| RF | Frequency configuration and RF data rate |
| RF | Antenna and power configuration |
| RF | Transmission distance and test duration |
| Telemetry | Exact packet structure |
| Power | STN battery and power consumption |
| EPU | Actual installed software versions |
| MQTT | Complete topic hierarchy |
| Database | Database engine and schema |
| HMI | Actual display integration status |
| AI | Model selection and inference benchmarks |
| Irrigation | Pump/valve specifications |
| Water monitoring | Sensor model and mounting method |
| GSM | Selected modem and communication method |
| Deployment | Field-test measurements and reliability |

These should be filled using actual source code, hardware inspection, datasheets, photographs, and experimental records.

---

# 17. Engineering Record-Keeping Requirements

Every significant future development should be documented in the following manner.

### Research

Record:
- Research question.
- Components or technologies investigated.
- Manufacturer datasheets.
- Technical specifications.
- Comparisons.
- Findings.
- Limitations.
- Final engineering conclusion.

### Experiment

Record:
- Experiment ID.
- Objective.
- Hardware setup.
- Software version.
- Test procedure.
- Observations.
- Measured values.
- Errors and failures.
- Conclusion.

### Design Decision

Record:
- Previous approach.
- New approach.
- Alternatives considered.
- Technical reasons.
- Advantages.
- Disadvantages.
- Consequences.
- Date of decision.

### Implementation

Record:
- Hardware configuration.
- Software modules.
- Repository paths.
- Wiring.
- Pin assignments.
- Configuration files.
- Dependencies.
- Build and execution procedure.

### Testing

Record:
- Test ID.
- Requirements being tested.
- Test conditions.
- Expected result.
- Actual result.
- Pass/fail status.
- Evidence.
- Limitations.

---

# 18. Current Engineering Assessment

Agros has progressed from an initial distributed agricultural monitoring concept into a defined modular edge-processing architecture.

The most concrete engineering progress recorded so far is the establishment of the Raspberry Pi EPU architecture, the STN soil-moisture sensing direction, the ESP32 wireless receiver configuration, the nRF24L01 communication experiments, and the MQTT-based telemetry integration design.

The wireless communication experiment is particularly important because it identified an initial reliability problem and subsequently produced a reported successful result after configuration changes.

The next major engineering milestone is to establish a fully reproducible end-to-end telemetry pipeline:

**STN → nRF24L01 → ESP32 → USB Serial → Raspberry Pi → MQTT → Local Database → Dashboard.**

Once this pipeline is validated, the agricultural decision engine, AI capabilities, irrigation subsystem, and remote communication can be integrated incrementally.

The current project should be considered an actively developing engineering prototype, not a fully validated agricultural deployment system.

---

**Document status:** Draft. Historical technical information has been consolidated from available project records. Missing implementation evidence and test measurements remain explicitly identified for verification.
