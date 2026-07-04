# HydroSync-AI

# HydroSync-AI

An open-source, enterprise-grade distributed IoT farming ecosystem. HydroSync-AI combines ESP32 edge computing, MQTT data pipelines, a centralized full-stack dashboard, and lightweight predictive analytics to automate, monitor, and optimize multi-zone soil-less agriculture.

## 🌌 System Architecture

HydroSync-AI shifts from a single-device architecture to a scalable, hub-and-spoke distributed network:

1. **Edge Nodes (ESP32):** Deployed across multiple physical grow zones. They handle real-time sensor polling (pH, TDS, DHT11) and drive physical actuators via relays locally.
2. **Central IoT Gateway (MQTT Broker):** A local or cloud broker handles high-throughput, low-latency telemetry data streaming from all nodes.
3. **Control Server & Dashboard:** A web application displaying historical data graphs, cross-node analytics, interactive controls, and configuration inputs.
4. **Analytics Engine:** Embedded algorithms that track resource consumption trends and predict reservoir refills or filter maintenance before failures occur.

---

## ✨ Advanced Features

* **Multi-Zone Orchestration:** Monitor and manage multiple separate hydroponic setups (e.g., Zone 1: Leafy Greens, Zone 2: Tomatoes) from a single centralized interface.
* **Intelligent Nutrient Forecasting:** Analyzes historical TDS and pH degradation curves to forecast exactly how many days of nutrient supply remain in the reservoir.
* **Fail-Safe Edge Logic:** If Wi-Fi drops, the ESP32 edge nodes fall back to local threshold rules, maintaining crop safety indefinitely until connectivity is restored.
* **OTA (Over-The-Air) Configuration:** Update environmental thresholds, light schedules, and dosing calibration profiles directly from the web panel without re-flashing individual microcontrollers.
* **Interactive Dynamic Visualizations:** Custom charts mapping the correlation between ambient temperature variations and fluid nutrient consumption rates.

---

## 🛠️ Tech Stack & Components

### Hardware Infrastructure (Per Node)
* **MCU:** ESP32 (Dual-core utilizing FreeRTOS for concurrent sensor sampling and MQTT communication)
* **Sensors:** Galvanically isolated pH Circuit, Analog TDS Sensor, DHT11 Temperature/Humidity, HC-SR04 Ultrasonic depth sensor.
* **Actuators:** 12V Peristaltic Dosing Pumps, 5V Submersible Relay-Driven Pumps, PWM-controlled Exhaust Fans, Full-Spectrum LED Grow Lights.

### Software & Cloud Layer
* **Firmware:** C++ (Arduino Core / ESP-IDF framework)
* **Communication Protocol:** MQTT (Message Queuing Telemetry Transport) over WebSockets
* **Data Layer:** Time-series logging optimized for tracking rapid physical environmental changes.
* **Frontend/Interface:** Interactive user dashboard built with modern responsive web frameworks.

---

## 🚀 System Topology & Setup

### 1. Firmware Deployment
Configure your local Wi-Fi credentials and your central broker address in the edge node configuration file:
```c
// config.h
#define WIFI_SSID "Your_Network_SSID"
#define WIFI_PASS "Your_Network_Password"
#define MQTT_BROKER "YOUR_GATEWAY_IP"
#define ZONE_ID "ZONE_ALPHA"
