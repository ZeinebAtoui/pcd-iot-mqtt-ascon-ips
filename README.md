# MQTT IoT Security Using ASCON and an AI-Based IDS

## Description

A secure IoT system for **remote ECG monitoring**, featuring:

- **AD8232** ECG sensor connected to an **ESP32**
- Lightweight encryption using **ASCON-AEAD128** (NIST Standard 2025)
- **AI models** (Random Forest + Isolation Forest) acting as an intermediate security layer
- Full-stack web application (Python Backend + React Frontend)
- Attack simulator

## Architecture

```text
ESP32 + AD8232 (Publisher)
        ↓
ASCON-AEAD128 Encryption
        ↓
topic: iot/sensor/ecg/raw
        ↓
AI Filter (Analysis + Filtering)
        ↓
If data is considered safe:
topic: iot/sensor/ecg
        ↓
Full-Stack Application
        ├── Python Backend (Flask)
        ├── SQLite Database
        └── React Frontend
```

## Innovation: AI-Based Attack Detection Model

The AI model acts as a **filter** between the sensor and the application. It analyzes each ECG message, detects attacks (DoS, MitM, Brute Force, and anomalies), and only allows legitimate data to reach the final application.

## Project Structure

```text
proj1/
├── src/
│   ├── main.cpp
│   ├── ascon.h / ascon.cpp
│   ├── test.h
│   ├── ascon.py
│   ├── subscriber.py
│   └── ecg_monitor.py
├── model/
├── data/
├── models/
├── src/
└── logs/

pcd-ecg-security-main/
├── main.py
├── ecg.db
├── ascon.py
├── frontend-ecg/
├── requirements.txt
└── attack_simulator.py

platformio.ini
README.md
```

### Requirements

- Ubuntu 22.04+
- Python 3.12+
- Node.js 18+
- VS Code + PlatformIO extension
- ESP32 + AD8232 + electrodes

## License

This project is licensed under the MIT License. See [LICENSE](https://github.com/ZeinebAtoui/pcd-iot-mqtt-ascon-ips/blob/main/LICENSE) for more details.
