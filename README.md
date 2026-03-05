# AI-Powered Intrusion Detection System with Arduino Alerting

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Machine Learning](https://img.shields.io/badge/AI-Machine%20Learning-green)
![Python](https://img.shields.io/badge/Language-Python-yellow)
![Arduino](https://img.shields.io/badge/Hardware-Arduino-red)
![Status](https://img.shields.io/badge/Project-Research%20Prototype-purple)

---

# Overview

This project presents a **real-time AI-powered Intrusion Detection System (IDS)** that monitors network traffic, detects cyber attacks using machine learning, and generates **instant hardware alerts using an Arduino device**.

The system combines **cybersecurity analytics, machine learning, and IoT hardware integration** to detect suspicious activity and provide immediate threat notifications.

The goal is to demonstrate how intelligent systems can enhance network security through **automated detection and real-time physical alerting mechanisms**.


---

## Source Code Availability

The full source code of this project is not publicly available due to licensing and ownership considerations related to other team members.

However, this repository provides an overview of the project architecture, methodology, and system workflow for demonstration and educational purposes.

If you are interested in the project or would like more details, feel free to contact me.
Project developed as part of a team collaboration.


# System Architecture

The experimental environment consisted of a small simulated network:

• Three Windows machines connected via a switch
• One Ubuntu monitoring system
• One Kali Linux attacker machine
• Arduino board connected to the monitoring system

The monitoring machine captures traffic, analyzes it using AI, and triggers hardware alerts when attacks are detected.

---

<p align="center">
  <img src="BankSystem.jpg" width="700">
</p>

<p align="center">
  <img src="work.jpeg" width="700">
</p>

# Architecture Diagram

```
                +------------------+
                |  Kali Linux      |
                |  Attacker        |
                +--------+---------+
                         |
                         |
                         v
+---------+      +--------------+      +--------------+
|Windows 1|----->|              |<-----| Windows 2    |
+---------+      |   Network    |      +--------------+
                 |   Switch     |
+---------+      |              |
|Windows 3|----->|              |
+---------+      +-------+------+
                         |
                         |
                         v
                +-------------------+
                | Ubuntu Monitoring |
                | Wireshark + Zeek  |
                +---------+---------+
                          |
                          v
                +-------------------+
                | Python ML Model   |
                | Attack Detection  |
                +---------+---------+
                          |
                          v
                +-------------------+
                | Arduino Alerting  |
                | LED + Buzzer      |
                +-------------------+
```

---

# System Workflow

```
Network Traffic
      |
      v
Wireshark Packet Capture
      |
      v
Zeek Log Generation
      |
      v
Python Log Parser
      |
      v
Machine Learning Model
      |
      v
Attack Detection
      |
      v
Arduino Signal Trigger
      |
      v
LED + Buzzer Alert
```

---

# Attack Simulation

To evaluate the system, multiple attack scenarios were launched using Kali Linux including:

• Denial of Service (DoS) attacks
• Port Scanning
• Remote Access attacks
• ICMP attacks
• DNS attacks
• Network anomalies

The trained AI model successfully identified malicious patterns and triggered real-time alerts.

---

# Hardware Alert System

When an attack is detected:

1. Python sends a signal via **PyFirmata**
2. The signal reaches the **Arduino board**
3. Arduino activates:

   * LED indicator
   * Buzzer alarm

This provides an **instant physical security alert** in addition to software detection.

---

# Technologies Used

Python
Scikit-learn
Zeek
Wireshark
Arduino
PyFirmata
VMware
Ubuntu
Windows
Kali Linux

---

# Project Structure

```
AI-Intrusion-Detection-System
│
├── dataset
│
├── zeek_logs
│
├── model
│   └── intrusion_detection_model.pkl
│
├── scripts
│   ├── traffic_parser.py
│   ├── ml_detection.py
│   └── arduino_alert.py
│
├── arduino
│   └── alert_system.ino
│
├── screenshots
│
├── README.md
│
└── requirements.txt
```

---

# Future Improvements

• Deep Learning based detection models
• Real-time monitoring dashboard
• SIEM integration
• Automatic attack mitigation
• Cloud-based deployment

---

# Author

Cyber Security Engineer & Penetration Tester

Specialized in:

• AI-driven Cybersecurity
• Penetration Testing
• Network Security
• Intelligent Threat Detection
