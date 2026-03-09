# Movable IoT HealthcareBot with AI Chatbot

## Overview
The Movable IoT HealthcareBot with AI Chatbot is an intelligent robotic healthcare assistant designed to support remote patient monitoring and hospital assistance. The system integrates IoT sensors, artificial intelligence, and robotics to collect vital health parameters and provide real-time interaction with patients through a chatbot interface.

This project aims to improve healthcare accessibility, reduce workload for medical staff, and enable continuous monitoring of patients in hospitals and home-care environments.

## Features

• Real-time monitoring of patient vital signs  
• Heart Rate Monitoring  
• Oxygen Saturation (SpO₂) Monitoring  
• Body Temperature Monitoring  
• Blood Pressure Monitoring  
• BMI Calculation  
• AI Chatbot interaction (voice and text)  
• Remote doctor consultation via video communication  
• Autonomous hospital navigation  
• Medicine delivery support  
• Multilingual voice assistance (Tamil and English)  
• Emergency alert system for abnormal health readings  

## System Architecture

The system consists of four main layers:

1. **Sensing Layer**
   - Pulse oximeter sensor
   - Temperature sensor
   - Blood pressure sensor

2. **Processing Layer**
   - ESP32 microcontroller processes sensor data and controls robot movement.

3. **Communication Layer**
   - WiFi module sends data to cloud server and chatbot interface.

4. **Application Layer**
   - AI Chatbot
   - Hospital dashboard
   - Doctor-patient video communication

## Hardware Components

* ESP32 Microcontroller
* Pulse Oximeter Sensor (MAX30102)
* Temperature Sensor
* Blood Pressure Sensor
* IR Obstacle Sensor
* Motor Driver Module
* 4WD Robot Chassis
* Lithium Battery
* Camera Module
* Display Screen
* Speaker for voice assistance

## Software Technologies

* Python
* IoT Communication (WiFi)
* AI Chatbot Integration
* Web Dashboard
* Video Communication (Jitsi / WebRTC)
* Embedded Programming for ESP32

## Workflow

1. Sensors collect patient health data.
2. ESP32 processes the sensor readings.
3. Data is transmitted to a cloud server.
4. AI chatbot interacts with the patient.
5. If abnormal readings are detected, alerts are sent to medical staff.
6. Doctors can communicate with patients through video consultation.

## Applications

* Hospitals
* Remote patient monitoring
* Elderly care
* Smart healthcare systems
* Telemedicine support

## Advantages

* Continuous health monitoring
* Reduced workload for healthcare staff
* Remote doctor consultation
* Patient-friendly AI interaction
* Smart hospital automation

## Future Improvements

* Integration with hospital electronic health records (EHR)
* Improved voice recognition
* Longer battery life
* Machine learning based disease prediction
* Autonomous navigation using SLAM

## Author

Prasannadurga  
BCA Student  
Bishop Heber College  
Tiruchirappalli, Tamil Nadu, India

## Acknowledgement

The authors thank Bishop Heber College, affiliated with Bharathidasan University, for providing facilities and support for this project.

## License

This project is developed for academic and research purposes.
