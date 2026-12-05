
# ESP32 IoT Temperature Monitoring Station

## 1. Project Overview

This project consists of an IoT-based temperature monitoring station
developed using an ESP32 microcontroller and simulated with Wokwi.

The system collects temperature and humidity data using a DHT22
sensor, detects abnormal temperature conditions, controls two LEDs,
and publishes measurements through the MQTT protocol.

## 2. Objectives

- Read temperature and humidity using DHT22.
- Display measurements every 2 seconds.
- Activate the green LED when temperature is between 20°C and 30°C.
- Activate the red LED when temperature exceeds 30°C.
- Display alerts through the Serial Monitor.
- Switch between normal and alert test modes using a push button.
- Publish measurements using MQTT.
- Receive messages through HiveMQ WebSocket Client.

## 3. Hardware Components

- ESP32 DevKit V1
- DHT22 temperature and humidity sensor
- Green LED
- Red LED
- 2 resistors (220 Ohms)
- Push button

## 4. GPIO Configuration

| Component | ESP32 GPIO |
|-----------|------------|
| DHT22 DATA | GPIO 4 |
| Green LED | GPIO 2 |
| Red LED | GPIO 5 |
| Push Button | GPIO 15 |

## 5. Technologies Used

- Arduino C++
- ESP32
- Wokwi Simulator
- Wi-Fi
- MQTT
- HiveMQ Public Broker

## 6. System Operation

The DHT22 measures the ambient temperature and humidity.
The ESP32 processes the measurements and controls the LEDs
according to the configured temperature thresholds.

A push button switches between normal mode and test mode.
In test mode, the system simulates a temperature of 35°C
to verify the alert mechanism.

Measurements are published every two seconds to an MQTT topic.

## 7. MQTT Configuration

- Broker: broker.hivemq.com
- Port: 1883
- Topic: iotmonitor/hasnaa-nourddine/temperature

Example MQTT message:

{
  "deviceId": "esp32-labo-01",
  "temperature": 35.0,
  "unit": "C",
  "alert": true
}

## 8. Simulation

Wokwi Project: https://wokwi.com/projects/482385810227381249

## 9. Screenshots

Project screenshots are available in the screenshots folder.

## 10. Author

Hasnaa Nourddine
Engineering Student - Systems, Networks and Telecommunications
