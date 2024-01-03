# 🎨 Smart Color Mixer

<p align="center">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Course-Computer%20Organization%20%26%20Assembly%20Language-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Arduino-UNO-00979D?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/ESP32-IoT-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/IoT-ThingSpeak-brightgreen?style=for-the-badge" />
</p>

## 📖 Overview

**Smart Color Mixer** is an IoT-enabled embedded systems project developed as part of the **Computer Organization & Assembly Language (COAL)** course. The project combines **Arduino UNO**, **ESP32**, and an **RGB LED module** to create an interactive lighting system that can be controlled remotely using a smartphone.

The system supports multiple lighting modes, cloud-based monitoring through **ThingSpeak**, and wireless communication using the **MQTT protocol**, demonstrating the integration of embedded systems with Internet of Things (IoT) technologies.

---

## ✨ Features

* 🎨 Multiple RGB color modes
* 📱 Smartphone control using MQTT Dash
* 🌐 IoT integration with ESP32
* ☁️ Cloud data logging via ThingSpeak
* 🔔 Startup sequence with buzzer notification
* 🌈 Sequential RGB lighting animation
* ⚙️ Modular hardware design for future expansion

---

## 🎛️ Color Modes

The system supports several operating modes:

* 🟡 Yellow
* 🟣 Magenta
* ⚪ White
* 🌈 Sequential RGB Animation
* ⚫ LEDs Off

---

## 🛠️ Hardware Components

* Arduino UNO
* ESP32 Development Board
* RGB LED Module
* Buzzer Module
* Breadboard
* Jumper Wires
* 100Ω Resistor

---

## 💻 Software & Technologies

* Arduino IDE
* C/C++ (Arduino Programming)
* ESP32
* MQTT Protocol
* MQTT Dash Mobile Application
* ThingSpeak Cloud Platform

---

## 🔄 System Workflow

1. The user selects a lighting mode from the MQTT Dash mobile application.
2. The ESP32 receives the command over Wi-Fi using the MQTT protocol.
3. The Arduino UNO processes the received command.
4. The RGB LED changes to the selected color or animation.
5. The current LED status is uploaded to ThingSpeak for cloud monitoring.

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/saboor-dev17/COAL-Project.git
```

### Hardware Setup

* Assemble the circuit according to the provided circuit diagram.
* Connect the Arduino UNO, ESP32, RGB LED, and buzzer.
* Verify all wiring before powering the circuit.

### Upload the Code

* Upload the Arduino firmware using Arduino IDE.
* Upload the ESP32 IoT code.
* Configure Wi-Fi credentials and MQTT settings.

### Run the Project

Power on the circuit and control the RGB LED using the MQTT Dash mobile application.

---

## 📂 Project Structure

```text
COAL-Project/
├── Arduino Code/
├── ESP32 Code/
├── Circuit Diagram/
├── Documentation/
├── Images/
└── README.md
```

---

## 📊 Project Architecture

The project consists of two main modules:

* **Arduino UNO** – Controls RGB LED behavior and hardware peripherals.
* **ESP32** – Handles Wi-Fi connectivity, MQTT communication, and ThingSpeak integration.

Together they create a complete IoT-enabled embedded system capable of remote monitoring and control.

---

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

* Embedded Systems Programming
* Arduino Development
* ESP32 Programming
* Internet of Things (IoT)
* MQTT Communication
* Cloud Data Logging
* Sensor & Peripheral Integration
* Hardware-Software Interfacing

---

## 📚 Academic Project

This project was developed as part of the **Computer Organization & Assembly Language (COAL)** course during the **3rd Semester** of the **BS Computer Science** program. It showcases the integration of embedded systems, wireless communication, and cloud technologies to build a smart IoT application.

---

## 📄 License

This project is intended for educational purposes.

## 📄 Author
Abdul Saboor