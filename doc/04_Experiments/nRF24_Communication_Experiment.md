# nRF24L01 Communication Experiment

## Experiment Identification

- Experiment ID: EXP-001
- Title: Initial STN nRF24L01 communication reliability test
- Subsystem: Wireless sensor communication
- Status: REPORTED; formal record incomplete

## Objective

Evaluate communication reliability between an Arduino Nano-based STN and an ESP32 nRF24L01 receiver.

## Equipment

- Arduino Nano-based STN: exact revision TBD.
- Soil-moisture sensor: model TBD.
- nRF24L01 modules: exact revision and antenna configuration TBD.
- ESP32 receiver: exact revision TBD.
- Raspberry Pi 5 receiver host: EPU configuration TBD.

## Recorded Observations

- Initial test: approximately 70–80% packet loss.
- Subsequent test: 0% packet loss reported after configuration changes.

The result is not sufficient to establish field reliability.

## Missing Evidence

- Test date and duration.
- Number of packets transmitted and received.
- Number of repetitions.
- Firmware revisions.
- nRF24 channel and data rate.
- Address width and retry configuration.
- Antenna and power configuration.
- Line-of-sight and separation distance.
- Obstacles and interference.
- Environmental conditions.
- Latency measurements.
- Receiver logs and raw packet capture.

## Required Formal Procedure

1. Fix firmware, hardware, power, antenna, and environment.
2. Preconfigure and record packet count, interval, payload, channel, address, CRC, and retry settings.
3. Transmit packets at defined distances and under defined obstacles.
4. Record sequence number, timestamp, received count, and missing-sequence gaps.
5. Repeat multiple trials from a cold start.
6. Calculate packet-delivery ratio and latency statistics.
7. Record failures and environmental conditions.

## Conclusion

nRF24L01 remains a selected direction. The reported 0% packet-loss result is a bench observation requiring controlled reproduction before it is used as a field-reliability claim.
