<div align="center">

# 🔥 LPG Sentinel — IoT-Based LPG Detection & Prevention System

### AICTE IDEA Lab Summer Internship Project (June 24 – July 19, 2024)

![Arduino](https://img.shields.io/badge/Arduino-Uno%20R3-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![IoT](https://img.shields.io/badge/Domain-IoT%20%2F%20Home%20Safety-2ea44f?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Working%20Prototype-brightgreen?style=flat-square)
![Org](https://img.shields.io/badge/Org-AICTE%20IDEA%20Lab%20--%20GGSIPU-blue?style=flat-square)
![License](https://img.shields.io/badge/License-Academic-lightgrey?style=flat-square)

[Overview](#-project-overview) · [Architecture](#️-architectural-overview) · [Build](#-project-description) · [Future Goals](#-future-goals) · [Report](#-full-report) · [Team](#-team--acknowledgements)

</div>

---

An **IoT hardware prototype** built during a summer internship at the **AICTE IDEA Lab, Guru Gobind Singh Indraprastha University**, designed to detect LPG gas leaks in real time and automatically trigger safety measures — shutting off the cylinder regulator and switching on an exhaust fan — before a leak can turn into a fire hazard.

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Motivation](#-motivation)
- [Architectural Overview](#️-architectural-overview)
- [Project Description](#-project-description)
- [Future Goals](#-future-goals)
- [Full Report](#-full-report)
- [Repository Structure](#-repository-structure)
- [Team & Acknowledgements](#-team--acknowledgements)

---

## 📌 Project Overview

LPG cylinder leaks are a persistent and serious safety hazard in households and small businesses — leading to fires, explosions, and health risks from inhalation. This project, **LPG Sentinel**, is an IoT prototype that:

1. **Detects** LPG concentration in real time using a gas sensor
2. **Classifies** the reading into three zones — safe, warning, and critical
3. **Responds automatically** in the critical zone — shutting off the regulator and turning on an exhaust fan
4. **Alerts remotely** via the Blynk app over Wi-Fi, so the user knows about a leak even when away from home

The system was built and tested as a working breadboard prototype, then packaged into a compact laser-cut enclosure, with an accompanying app UI and website front-end designed for future remote monitoring and control.

**Keywords:** LPG Detection, IoT, Home Safety, Internet of Things, Embedded Systems

---

## 🎯 Motivation

The project was driven by real, documented safety incidents:

- A cylinder blast in **Ghaziabad (June 2024)** caused by an LPG leak killed a woman and her two daughters.
- An LPG-related explosion in a **Sydney suburb (May 2023)** destroyed a home and injured three family members.
- India's Ministry of Petroleum and Natural Gas recorded **over 1,000 fatalities** from LPG cylinder explosions in 2022 alone.
- The Australian Bureau of Statistics logs **150–200 LPG-related incidents annually**, resulting in 5–10 deaths and 50–70 injuries.

These numbers made clear the need for an affordable, easily replicable detection-and-prevention system for everyday households — which became the goal of this internship project.

---

## 🏗️ Architectural Overview

### Arduino Uno R3
The core microcontroller (ATmega328P-based) handling sensor reading, threshold logic, and triggering local hardware responses (buzzer, LCD, servo/relay).

![Arduino Architecture](images/fig2_1_arduino_architecture.png)
*Figure 2.1 — Arduino UNO Architecture*

![Arduino Pin Diagram](images/fig2_2_arduino_pin_diagram.png)
*Figure 2.2 — Arduino UNO Pin Diagram*

### ESP8266
Handles Wi-Fi connectivity — sending real-time alerts to the Blynk app and enabling remote monitoring.

![ESP8266 Architecture](images/fig2_3_esp8266_architecture.png)
*Figure 2.3 — ESP8266 Architecture*

![ESP8266 Pin Diagram](images/fig2_4_esp8266_pin_diagram.png)
*Figure 2.4 — ESP8266 (NodeMCU) Pin Diagram*

### MQ-2 Gas Sensor
The heart of the detection system — a heated metal-oxide sensing element (SnO₂) whose resistance changes on exposure to LPG, methane, smoke, and other combustible gases, producing a proportional analog output.

![MQ-2 Gas Sensor](images/fig2_5_mq2_sensor.png)
*Figure 2.5 — MQ-2 Gas Sensor*

### Servo Motor
Used to physically actuate the regulator shut-off mechanism when gas levels reach the critical zone.

![Servo Motor](images/fig2_6_servo_motor.png)
*Figure 2.6 — Servo Motor*

### Peripheral Components
A 16×2 LCD displays live gas level readings, an LED gives a quick visual status indicator, and a buzzer provides an audible alarm.

![LCD Display](images/fig2_7_lcd_display.png)
*Figure 2.7 — 16×2 LCD Display*

![LED](images/fig2_8_led.png)
*Figure 2.8 — LED Indicator*

![Buzzer](images/fig2_9_buzzer.png)
*Figure 2.9 — Buzzer*

---

## 🔧 Project Description

### Stage 1 — LPG Detection using Arduino Uno
The build started with an Arduino Uno, MQ-2 sensor, LCD, and buzzer — enough to detect elevated LPG levels and raise a local alert.

![Arduino Setup](images/fig4_1_arduino_setup.png)
*Figure 4.1 — Initial Arduino Setup, live gas level readout on LCD*

### Stage 2 — ESP Integration & Preventive Systems
To add remote alerts, the ESP8266 was integrated for Wi-Fi connectivity, sending notifications via the **Blynk app**. Three zones — safe, warning, and critical — were programmed, with the critical zone triggering the regulator shut-off and exhaust fan.

![LPG Detection Set Up](images/fig4_2_lpg_detection_setup.png)
*Figure 4.2 — Integrated LPG Detection Set Up*

### Stage 3 — Final Enclosure & Prevention Model
The final prototype was packaged into a compact, laser-cut acrylic enclosure — designed in CAD, tested for clearances, and re-cut where needed — resulting in a functional, safe, and well-tested LPG gas detector.

![CAD Model](images/fig4_3_cad_model.png)
*Figure 4.3 — CAD Model of the Enclosure*

![Final Setup](images/fig4_4_final_setup.png)
*Figure 4.4 — Final Assembled Prototype*

### App & Web Interface (In Progress)
Alongside the hardware, front-end UI work began on both a web dashboard and a mobile app — for live gas-level tracking, alert history, automated prevention controls, and an emergency call option.

![Web Design 1](images/fig4_5_web_design_1.png)
*Figure 4.5 — Web Dashboard Design (Live Gas Level)*

![Web Design 2](images/fig4_6_web_design_2.png)
*Figure 4.6 — Web Dashboard Design (Code View)*

![Web Design 3](images/fig4_7_web_design_3.png)
*Figure 4.7 — Web Dashboard Design (Alerts & Emergency Call)*

![App UI](images/fig4_8_app_ui.png)
*Figure 4.8 — Mobile App UI Concept*

---

## 💻 Firmware

Two Arduino sketches power the two build stages described above:

| File | Board | Purpose |
|---|---|---|
| [`firmware/arduino_local_detection.ino`](firmware/arduino_local_detection.ino) | Arduino Uno R3 | Reads the MQ-2 sensor, drives the LCD/buzzer, and actuates the exhaust motor + servo shut-off when gas exceeds the safety threshold |
| [`firmware/esp8266_blynk_monitoring.ino`](firmware/esp8266_blynk_monitoring.ino) | ESP8266 (NodeMCU) | Reads the sensor, drives status LEDs/buzzer, and pushes live readings + alert events to the Blynk app over Wi-Fi |

> ⚠️ **Before flashing:** `esp8266_blynk_monitoring.ino` requires your own Blynk auth token and Wi-Fi credentials. Placeholders (`YOUR_BLYNK_AUTH_TOKEN`, `YOUR_WIFI_SSID`, `YOUR_WIFI_PASSWORD`) are used in this repo — the original credentials were removed before publishing, since committing real tokens/passwords to a public repo would let anyone access the Blynk device or network. Fill in your own values locally; never commit them.

---

## 🚀 Future Goals

1. **Enhanced Sensitivity & Accuracy** — better sensors for detecting even trace amounts of LPG, with faster response times
2. **Machine Learning Integration** — predictive maintenance using historical gas-level patterns to warn of leaks before they happen
3. **Full App & Web Development** — replacing the current third-party Blynk-based alerts with a dedicated app + website for full remote control and live tracking
4. **Affordability** — keeping the bill of materials low enough for real household adoption
5. **Improved Energy Efficiency** — lower-power sensor and MCU operation for an eco-friendlier device

---

## 📄 Full Report

The complete internship report — including certificate, declaration, acknowledgements, full architectural breakdown, motivation/case studies, and bibliography — is available here:

📄 **[LPG_Detection_System_Internship_Report.pdf](LPG_Detection_System_Internship_Report.pdf)**

🎥 A demo and explanation video of the project was also recorded (link included in the report's conclusion section).

---

## 📁 Repository Structure

```
LPG-Detection-System/
├── README.md
├── LPG_Detection_System_Internship_Report.pdf
├── firmware/
│   ├── arduino_local_detection.ino
│   └── esp8266_blynk_monitoring.ino
└── images/
    ├── fig2_1_arduino_architecture.png
    ├── fig2_2_arduino_pin_diagram.png
    ├── fig2_3_esp8266_architecture.png
    ├── fig2_4_esp8266_pin_diagram.png
    ├── fig2_5_mq2_sensor.png
    ├── fig2_6_servo_motor.png
    ├── fig2_7_lcd_display.png
    ├── fig2_8_led.png
    ├── fig2_9_buzzer.png
    ├── fig4_1_arduino_setup.png
    ├── fig4_2_lpg_detection_setup.png
    ├── fig4_3_cad_model.png
    ├── fig4_4_final_setup.png
    ├── fig4_5_web_design_1.png
    ├── fig4_6_web_design_2.png
    ├── fig4_7_web_design_3.png
    └── fig4_8_app_ui.png
```

---

## 👥 Team & Acknowledgements

This project was completed as a **Summer Internship (June 24 – July 19, 2024)** at the **AICTE IDEA Lab, Guru Gobind Singh Indraprastha University**, New Delhi, under the supervision of **Ms. Ankita Sarkar (USICT, GGSIPU)** and **Mr. Saravjot Singh (GoGlobalWays)**, with **Prof. Amit Prakash Singh** as Chief Mentor.

**Team members:**
- Sarthak Jayswal — USICT, GGSIPU
- Ram Anurag — Faculty of Technology, University of Delhi
- Siddharth Pushkar — USICT, GGSIPU
- Divyanshu Kumar — Faculty of Technology, University of Delhi
- Nimesh Hoon — USICT, GGSIPU
- Raj Saini — USICT, GGSIPU

Special thanks to **Mr. Saurabh Anand** and **Ms. Heena Kalim** for their assistance throughout the internship, and to AICTE IDEA Lab-GGSIPU for hosting and supporting the program.

---

<div align="center">

**Divyanshu Kumar**

B.Tech (Electronics & Communication Engineering) · University of Delhi

[![Portfolio](https://img.shields.io/badge/Portfolio-gignova.netlify.app-000000?style=for-the-badge)](https://gignova.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/divyanshu-kumar-7625a8315)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Divyanshukumar2005)

</div>

---

<div align="center">

*A team internship project completed at AICTE IDEA Lab-GGSIPU — please credit all team members and mentors if referencing or reusing this work.*

⭐ **If you found this project useful or interesting, consider giving it a star!**

</div>
