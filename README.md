# DMP_UTCN_Lab_Project

**Project Title:** Autonomous Environment-Scanning Smart Car with IR Override

## Overview
A 2WD robotic vehicle built on an Arduino UNO platform, capable of autonomous navigation and manual remote operation. The system utilizes an ultrasonic distance sensor mounted on a 180-degree servo motor to dynamically scan its surroundings, map clear paths, and determine the optimal trajectory to avoid collisions in real time.

## Hardware Architecture
* **Core Controller:** Arduino UNO (CH340) paired with an expansion Sensor Shield for streamlined cable routing.
* **Drive System:** Two DC gear motors controlled by a dedicated motor driver module on an acrylic/cardboard chassis.
* **Perception:** HC-SR04 ultrasonic sensor mounted to an SG90 micro servo for panning and spatial depth mapping.
* **Control & Telemetry:** IR receiver module for remote command input, alongside a 16x2 LCD screen mounted on the top deck to output real-time system states (e.g., current drive mode, distance to object).
