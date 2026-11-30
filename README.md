# Smart Obstacle-Detection Wristband

### A Wearable Assistive Technology Prototype

An Arduino-based wristband that detects nearby obstacles using ultrasonic sensing and communicates distance through tactile vibration patterns.

## 🎓 Academic Information

- **University:** K.R. Mangalam University
- **Programme:** B.Tech CSE (AI & ML)
- **Section:** B
- **Project Mentor:** Dr. Neeraj Pathak
- **Submission Date:** 27 November 2026

 ## 👥 Project Team

This project was developed collaboratively by:

1. **Arshiya**
2. **Reena Jindal**
3. **Akshat**
4. **Devansh**
5. **Adhyan**

 ## 📌 Project Overview

The **Smart Obstacle-Detection Wristband** is a wearable electronic system designed to detect nearby obstacles and communicate their approximate distance through vibration patterns.

Using an **HC-SR04 ultrasonic sensor**, the system measures the distance of nearby objects. An **Arduino Nano** processes the sensor readings and controls a vibration motor to generate tactile alerts based on the detected distance.

The project explores how embedded electronics can provide an additional layer of environmental awareness for people with visual impairments.

## 🎯 Problem Statement

People with visual impairments may face difficulties identifying obstacles in their surroundings, especially while navigating unfamiliar or changing environments.

Although traditional mobility aids such as white canes and guide dogs provide valuable assistance, obstacles beyond their immediate detection range may remain difficult to identify.

This project explores a wearable electronic solution that detects nearby obstacles and communicates their proximity through vibration, providing an additional layer of environmental awareness without relying on visual signals.

## 🎯 Project Objectives

The main objectives of this project are:

- **Obstacle Detection:** Identify nearby objects using an ultrasonic sensor.
- **Distance Measurement:** Calculate the approximate distance of detected obstacles.
- **Data Processing:** Use Arduino Nano to process sensor readings in real time.
- **Tactile Feedback:** Generate different vibration patterns based on obstacle distance.
- **Assistive Technology:** Demonstrate a low-cost wearable application using embedded electronics.

## 💡 Key Features

- **Ultrasonic Sensing:** Detects nearby obstacles using the HC-SR04 sensor.
- **Real-Time Distance Measurement:** Continuously measures the distance of objects.
- **Arduino-Based Processing:** Processes sensor readings through Arduino Nano.
- **Distance-Based Alerts:** Produces different vibration patterns according to obstacle proximity.
- **Tactile Feedback:** Communicates alerts through a vibration motor without visual signals.
- **Low-Cost Design:** Uses simple and affordable electronic components.

## 🔧 Hardware Components

The prototype consists of the following electronic components:

| Component | Specification | Purpose |
|---|---|---|
| Arduino Nano | A000005 | Main controller |
| Ultrasonic Sensor | HC-SR04 | Distance detection |
| Vibration Motor | 3V Mini Coin Motor | Tactile alerts |
| NPN Transistor | 2N2222 | Motor switching |
| Diode | 1N4007 | Spike protection |
| Resistor | 1 kΩ | Base current limiting |
| Breadboard | Standard | Circuit prototyping |
| Power Supply | 5V | Power source |
| On/Off Switch | Standard | Power control |

## ⚙️ Working Principle

The wristband operates through four continuous stages:

1. **Obstacle Detection:** The HC-SR04 ultrasonic sensor emits sound waves that reflect off nearby objects.

2. **Distance Measurement:** The Arduino Nano measures the time taken by the reflected waves to return and calculates the approximate distance.

3. **Distance Processing:** The measured distance is compared with predefined distance ranges.

4. **Vibration Alert:** The vibration motor generates a specific pulse pattern according to the detected distance.

The process repeats continuously while the device is switched on.

**System Flow:**  
Obstacle Detection → Distance Measurement → Distance Processing → Vibration Alert

## 📳 Distance-Based Vibration Mechanism

The wristband communicates obstacle proximity through different vibration pulse patterns. As an obstacle gets closer, the vibration feedback becomes more frequent.

| Distance Range | Vibration Pattern |
|---|---|
| More than 100 cm | No vibration |
| 51–100 cm | 1 short pulse |
| 21–50 cm | 2 short pulses |
| 20 cm or less | 3 quick pulses |

### Alert Interpretation

- **No Vibration:** No nearby obstacle within the defined alert range.
- **Single Pulse:** Obstacle detected at a moderate distance.
- **Double Pulse:** Obstacle is getting closer.
- **Triple Pulse:** Obstacle is very close and requires attention.

*Note: These are initial demonstration thresholds and may be adjusted during testing.*

## 🔌 Circuit Design and Connections

The following table describes the hardware connections used in the prototype.

| Component | Connection | Purpose |
|---|---|---|
| HC-SR04 | VCC, GND, TRIG, ECHO | Power and distance sensing |
| 2N2222 Transistor | Base, Collector, Emitter | Controls motor switching |
| 1 kΩ Resistor | Transistor base circuit | Limits base current |
| 1N4007 Diode | Across vibration motor | Spike protection |
| Vibration Motor | Transistor switching circuit | Generates tactile alerts |
| Arduino Nano | Connected to sensor and motor circuit | Main controller |
| Power Supply | 5V and GND | Supplies operating power |

### Circuit Diagram

[Click here to view the Tinkercad circuit diagram](circuit-diagram.png)

## 💻 Software Implementation

The software component is developed using the Arduino IDE. The Arduino Nano processes the ultrasonic sensor readings and controls the vibration motor according to predefined distance thresholds.

The implementation involves:

- **Sensor Initialization:** Configuring the HC-SR04 ultrasonic sensor.
- **Distance Calculation:** Measuring the echo duration and calculating approximate distance.
- **Threshold Comparison:** Comparing measured distance with predefined ranges.
- **Motor Control:** Generating the required vibration pulse patterns.
- **Continuous Monitoring:** Repeating the detection and alert process while the device is powered on.

### Programming Platform

- Arduino IDE
- Arduino programming language (C/C++)

## 🎬 Project Demonstration

[Click here to explore the Smart Obstacle-Detection Wristband simulation](https://arshiyashukla.github.io/Smart-Obstacle-Detection-Wristband/)

### Simulation Demo

A screen recording demonstrating the obstacle detection mechanism and distance-based vibration patterns will be added here.

### Hardware Implementation

Images and videos of the physical prototype will be included after the hardware assembly and testing are completed.

## 🚀 Future Scope

The Smart Obstacle-Detection Wristband can be further improved through the following developments:

- **Improved Detection:** Explore additional sensors to detect obstacles in a wider range of directions.
- **Enhanced Accuracy:** Improve distance measurement and reduce false alerts.
- **Compact Design:** Develop a smaller, lightweight and comfortable wearable structure.
- **Wireless Connectivity:** Explore wireless communication for additional alert and monitoring features.
- **Battery Optimization:** Improve power efficiency for longer operating time.
- **Advanced Feedback:** Introduce more flexible vibration patterns for different obstacle conditions.

## 📄 Project Report

[Click here to view the complete project report (PDF)](Smart_Obstacle_Detection_Wristband_Report.pdf)

## 🎓 Acknowledgement

We express our sincere gratitude to our mentor, **Dr. Neeraj Pathak**, and the faculty of **K.R. Mangalam University** for their valuable guidance, encouragement and support throughout this Digital Electronics capstone project.

Their insights and assistance have helped us understand and develop this project successfully.




























































