# ManholeGuard 🕳️

**An IoT-based Manhole Worker Safety Monitoring System**

ManholeGuard is an IoT-based safety and monitoring system designed to improve the safety of sanitation workers working inside manholes. It monitors environmental conditions, tracks worker movement, provides emergency alerts, and enables remote monitoring through a web dashboard.

## 🌐 Live Dashboard

https://manhole-safety.netlify.app/#/manhole/MH-01

## ✨ Key Features

- **Gas Monitoring:** Detects harmful gas levels using MQ-4 and MQ-136 sensors.
- **Environmental Monitoring:** Monitors temperature and humidity inside the manhole.
- **Worker Movement Monitoring:** Detects abnormal movement or inactivity. An alert is triggered if no movement is detected for 5 seconds.
- **SOS Alert:** Allows the worker to manually send an emergency alert using an SOS button.
- **Automatic Ventilation:** Activates a ventilation fan when a high gas level is detected.
- **Alert System:** Uses LEDs, a buzzer, and an LCD to display system status and provide alerts.
- **Remote Monitoring:** Sends sensor readings and worker status to a web dashboard for monitoring readings and alerts remotely.
- **Multi-Manhole Monitoring:** Supports monitoring multiple manholes using individual manhole IDs.

## 🏗️ System Architecture

The system consists of three ESP32-based units:

1. **Probe Unit:** Monitors gas levels, temperature, and humidity inside the manhole.
2. **Worker Unit:** Tracks worker movement using an MPU6050 sensor and includes an SOS button for emergencies.
3. **Surface Unit:** Receives data from the other two units through ESP-NOW, handles local alerts and ventilation, and sends data to the backend over Wi-Fi.

The backend processes and stores the incoming data, which is displayed on the web dashboard.

## 🛠️ Technologies & Components

**Hardware**
- ESP32
- MQ-4 and MQ-136 Gas Sensors
- DHT11 Temperature and Humidity Sensor
- MPU6050 Accelerometer and Gyroscope
- LCD Display
- LEDs and Buzzer
- Relay Module and Ventilation Fan
- SOS Push Button

**Software & Technologies**
- ESP-NOW
- Wi-Fi and HTTPS
- Python
- FastAPI
- PostgreSQL
- Web Dashboard
- Netlify
