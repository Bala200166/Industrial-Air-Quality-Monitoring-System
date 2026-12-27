## Industrial Air Quality Monitoring System for Chemical Leak Detection:
This project focuses on developing a **real-time embedded system** for monitoring industrial air quality and detecting abnormal CO₂ concentration levels using sensor integration and signal processing techniques.  
It demonstrates practical experience in **Embedded C**, **Tiva C microcontroller (TM4C123G)** programming, and **MATLAB-based analysis**.

---

## Résumé du projet — Français

Projet académique réalisé en équipe portant sur le développement d'un prototype de système embarqué de surveillance de la qualité de l'air en milieu industriel, basé sur un microcontrôleur Tiva C (TM4C123G).

**Compétences techniques mobilisées :**

- Programmation en C embarqué
- Interfaçage de capteurs de CO₂, de température et de signaux acoustiques
- Acquisition de données via ADC
- Filtrage et traitement de signaux
- Détection d'anomalies par seuils
- Communication Bluetooth (HC-05)
- Analyse et visualisation des données sous MATLAB
- Intégration matériel-logiciel
- Prototypage et tests fonctionnels

Prototype expérimental développé dans un cadre académique.

---

## Project Overview:
Chemical leaks in industrial environments can cause severe safety hazards.  
This system continuously monitors air quality parameters such as **temperature, gas concentration, and sound anomalies**, triggering early alerts in case of unsafe conditions.

## Objectives
1. Develop an embedded prototype for industrial air quality monitoring and anomaly detection.  
2. Interface multiple sensors — CO₂, temperature, and acoustic — with the microcontroller.  
3. Process and analyze real-time data to identify anomalies.  
4. Integrate **MATLAB** for signal validation and visualization.  
5. Create a **low-cost, energy-efficient prototype** designed for potential industrial monitoring applications.

## Hardware Components
- **Tiva C LaunchPad (TM4C123GXL)**  
- **CO₂ Sensor** – for gas concentration detection  
- **LM35 Sensor** – for temperature measurement  
- **Microphone Sensor** – for acoustic signal detection  
- **Bluetooth Module (HC-05)** – for wireless data transfer  
- **Breadboard / PCB prototype**  
- **5V Power Supply**  

## Tools and Platforms:
Energia IDE (for TIVA LaunchPad)
MATLAB (Signal Processing & Analysis)

![Finalexecution](Finalexecution.jpg)

## Methodology
1. Acquire signals from gas, temperature, and sound sensors.  
2. Process sensor outputs using the ADC on Tiva LaunchPad.  
3. Apply filtering and threshold-based decision logic in firmware.  
4. Transmit real-time data via Bluetooth for monitoring.  
5. Validate and visualize results in MATLAB.  

## Demo Video
[Click here to watch the demo](Outputvid.mp4)
Please download and watch it, its not playable here.

