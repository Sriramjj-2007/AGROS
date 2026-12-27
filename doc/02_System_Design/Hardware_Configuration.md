# Agros Hardware Configuration

This register distinguishes reported project context from verified hardware facts.

## Recorded Configuration

| Subsystem | Recorded Configuration | Status |
|---|---|---|
| EPU | Raspberry Pi 5, 8 GB RAM | REPORTED |
| EPU OS | Raspberry Pi OS Legacy Lite 64-bit | REPORTED |
| Hostname | `FarmOS` | REPORTED |
| STN controller | Arduino Nano mentioned | REPORTED; exact revision TBD |
| STN measurement | Soil moisture | REPORTED; model TBD |
| STN radio | nRF24L01 | REPORTED |
| Wireless receiver | ESP32 | REPORTED |
| Serial interface | `/dev/ttyUSB0`, 115200 baud | REPORTED |
| MQTT broker | Mosquitto, localhost, 1883 | REPORTED |
| HMI | 5-inch 800 × 480 | PLANNED; exact model TBD |
| Touch controller | XPT2046 | PLANNED; integration TBD |
| Joystick | ESP32-controlled navigation | REPORTED; integration TBD |
| GSM | No module selected | PLANNED |
| Camera | No model selected | PLANNED |
| Irrigation | Pump or valve not selected | PLANNED |
| Water sensing | Technology and mounting TBD | PLANNED |

## Reported ESP32 nRF24 Pin Map

| nRF24 Signal | ESP32 GPIO |
|---|---:|
| CE | 27 |
| CSN | 5 |
| SCK | 18 |
| MOSI | 23 |
| MISO | 19 |
| IRQ | Not connected |

The RF address `STN01` was reported for a prototype receiver.

## Reported Joystick Pin Map

| Function | ESP32 GPIO |
|---|---:|
| X-axis | 32 |
| Y-axis | 33 |
| Switch | 13 |

## Required Hardware Verification

- Exact board, controller, radio, sensor, display, and touch-controller revisions.
- Actual wiring and photographs.
- ESP32 and Raspberry Pi serial wiring.
- nRF24 channel, address width, data rate, CRC, retry settings, antenna type, and power supply.
- Soil sensor model, ADC resolution, dry/wet calibration, accuracy, and sampling interval.
- STN power source, battery capacity, consumption, sleep behavior, and endurance.
- EPU operating and storage configuration.
- Irrigation voltage, current, switching protection, manual isolation, feedback, and emergency stop.
- Enclosure ingress protection and environmental temperature limits.
