# ROS Bot Custom Control Board 

This repository contains the EasyEDA design files for a custom, double-layer Printed Circuit Board (PCB). This board functions as the main hardware control unit for an autonomous ROS-based mobile robot. It integrates power distribution, motor control, and sensor interfaces into a single board to improve hardware reliability.

## Architecture

The board consists of three main subsystems:

### Processing and Communication
* **Microcontroller:** An ESP32 (DevKit V1 Doit) manages hardware polling and communicates with the main ROS computer.
* **Logic Level:** The system operates at a standard 3.3V logic level.

### Power and Motor Control
* **Power Distribution:** XL4015 buck converter step down the battery voltage to provide 5V power. An LM1117 LDO provides 3.3V power.
* **Under-Voltage Protection:** A circuit using an IRF4905 PMOS and TL431 reference prevents the battery from discharging too low.
* **Motor Control:** A TB6612FMG motor driver controls the motors and includes encoder inputs for closed-loop odometry.

### Navigation Sensors
* **Spatial Awareness:** The board includes I2C pull-ups and headers for a BNO055 9-DOF IMU.
* **Global Positioning:** The board includes UART headers for a NEO-M8N GPS module.

## Board Visuals

* **Schematic:** <img width="1445" height="915" alt="Schematic_IGVC_ROS_BOT_2026-04-19" src="https://github.com/user-attachments/assets/b080528e-105d-4dfb-b23b-e1f1df3bc75a" />

* **Routed Board:** <img width="568" height="433" alt="PCB_PCB_IGVC_ROS_BOT_2026-04-19 (1)" src="https://github.com/user-attachments/assets/331e68ec-c3bb-4adc-aa1c-7c503cf49590" />


## Technical Specifications
* **Software:** EasyEDA
* **Layers:** 2-Layer FR4
