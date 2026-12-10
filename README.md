# IoT based coal mine safety 
2nd project
# ⛏️ IoT-Based Coal Mine Safety Monitoring and Alerting System

## 📌 Project Overview
This project aims to improve coal mine safety through an IoT-based real-time environmental monitoring and alerting system using ESP32. It monitors hazardous gas levels, temperature, humidity, and water levels using multiple sensors. The collected data is transmitted to the ThingSpeak cloud platform for remote monitoring and graphical visualization. The system activates a buzzer and LED whenever unsafe environmental conditions are detected.

## ⚙️ Hardware Components Used
- ESP32 – Main Microcontroller with Wi-Fi and Bluetooth
- MQ-2 – Gas Sensor (Methane, LPG and Smoke)
- DHT22 – Temperature and Humidity Sensor
- HC-SR04 – Ultrasonic Sensor for Water Level Monitoring
- Buzzer – Audio Alert System
- LED – Visual Alert Indicator
- Resistors, Breadboard, Veroboard and Jumper Wires

## 💻 Technologies Used
- Embedded C++ (Arduino Framework)
- ESP32 Microcontroller
- Internet of Things (IoT)
- ThingSpeak Cloud Platform
- Wi-Fi Communication

## 🔄 Working Principle
1. **Gas Detection:** MQ-2 sensor monitors combustible gases and smoke.
2. **Temperature & Humidity Monitoring:** DHT22 measures environmental temperature and humidity.
3. **Water Level Monitoring:** HC-SR04 ultrasonic sensor measures distance to detect rising water levels.
4. **Data Processing:** ESP32 collects and processes sensor readings.
5. **Cloud Communication:** Sensor data is transmitted to ThingSpeak using Wi-Fi.
6. **Alert Generation:** LED and buzzer are activated when sensor readings cross predefined safety thresholds.

## ✨ Key Features
- Real-time environmental monitoring.
- Detection of hazardous gas levels.
- Temperature and humidity monitoring.
- Water level detection.
- Wireless data transmission using ESP32.
- Cloud-based monitoring and graphical visualization.
- Automatic buzzer and LED alerts.

## 📊 ThingSpeak Data Visualization
The system sends sensor readings to ThingSpeak for graphical monitoring.

| ThingSpeak Field | Parameter |
|---|---|
| Field 1 | Gas Level |
| Field 2 | Temperature |
| Field 3 | Humidity |
| Field 4 | Distance |

## 🧪 Results
The prototype successfully monitors gas concentration, temperature, humidity, and water level. Sensor readings are transmitted to ThingSpeak and displayed through real-time graphs. The buzzer and LED provide alerts when predefined unsafe conditions are detected.

## 🚀 Future Scope
- Integration with mobile applications.
- Addition of a flame detection sensor.
- GSM-based alert notification system.
- AI-based prediction of potential hazards.

## 🎯 Applications
- Coal mine environmental monitoring.
- Industrial safety monitoring.
- Hazardous gas detection.
- Water-level monitoring systems.
- Remote industrial monitoring.

## 👨‍💻 Project Contributors
**Jaswant Kumar and Team**

Department of Electronics and Instrumentation Engineering  
National Institute of Technology Agartala

## 📌 Project Information
- Project Type: Sensor and Transducer Laboratory
- Controller: ESP32
- Programming Language: Embedded C++
- Cloud Platform: ThingSpeak

---

