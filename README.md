# PROTECT-R: a hands-free safety wearable that works offline

In an emergency there may be no time to unlock a phone or press an SOS button. PROTECT-R is a small wearable that watches for abnormal movement and distress words, then sends an alert with the wearer's location over LoRa or SMS. It needs no internet connection.

Built by a team of four for PECHACKS 4.0 (Women Empowerment, Open Track).

<img src="assets/prototype.jpg" width="420" alt="The hand-wired prototype, with an ESP32-S3 board connected to the radio, GPS, sensor and audio modules">

## Highlights

- **Hands-free:** motion, gesture and voice cues start the alert, with no button to press.
- **Offline:** alerts go out over 433 MHz LoRa, with GSM/SMS as the fallback.
- **Own hardware:** a KiCad schematic and board layout around an ESP32-S3.
- **Discreet:** designed to be worn as a bangle, necklace or cap.
- **Evidence:** the design encrypts recordings with AES-256 and hashes them with SHA-256.

## How it works

```mermaid
flowchart LR
  S[Motion, microphone<br/>and GPS] --> E[ESP32-S3<br/>local analysis]
  E -->|threat detected| A[LoRa or SMS alert<br/>with location]
  A --> T[Trusted contacts<br/>and responders]
  E -->|LoRa 433 MHz| G[Receiver and backend]
  G --> M[(MongoDB)]
  M --> D[Monitoring dashboard]
```

## Hardware

| Part | Role |
| :-- | :-- |
| ESP32-S3 | Reads the sensors and decides when to alert |
| MPU-6050 | Motion and gestures |
| Microphone | Distress words and sounds |
| MAX30102 | Heart rate and blood oxygen |
| DHT11 | Temperature and humidity |
| LoRa radio, 433 MHz | Offline alerts and sensor data |
| GPS module | Location |
| GSM module | SMS fallback |
| microSD card | Local evidence storage |

| Schematic | Board layout |
| :-: | :-: |
| ![KiCad schematic](assets/schematic.png) | ![KiCad board layout](assets/pcb-layout.png) |

## Status

| Part | State |
| :-- | :-- |
| Hardware prototype | Built and wired by hand |
| Schematic and board layout | Designed in KiCad |
| Motion and audio detection | Designed; the models are not in this repository |
| ESP32 access point, web server and LoRa setup | [Running on the prototype](assets/esp32-local-network-test.png) |
| Sensor data in MongoDB | [Working with generated test data](assets/mongodb-real-time-sensor-values.png) |
| Live data from the LoRa receiver | Next step |
| Packet acknowledgement and retry | Planned |

This repository holds the design documents, not the firmware source.

## Read more

- [Project report (PDF)](<ProtectR- Autonomous Edge-AI Wearable for Real-Time Women’s Safety & Emergency.pdf>)
- [Implementation notes](docs/implementation-notes.md): data path, packet format, detection and security
- Presentation slides: [2](assets/project-presentation-page-2.jpeg) · [3](assets/project-presentation-page-3.jpeg) · [4](assets/project-presentation-page-4.jpeg) · [5](assets/project-presentation-page-5.jpeg) · [6](assets/project-presentation-page-6.jpeg)

## Team: The Invincibles

| Name | Role |
| :-- | :-- |
| Balaji S | Systems architect, PCB designer |
| **Pranay V** | Embedded hardware, backend |
| Roshan M | AI and edge |
| Lohith Ashwa S | Communications, frontend design |
