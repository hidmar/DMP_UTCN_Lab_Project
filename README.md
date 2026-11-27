# DMP_UTCN_Lab_Project

**Project Title:** Autonomous Environment-Scanning Smart Car with IR Override

## Overview
A 2WD robotic vehicle built on an Arduino UNO platform, capable of both autonomous navigation and manual remote operation. The system utilizes an ultrasonic distance sensor mounted on a 180-degree servo motor to dynamically scan its surroundings, evaluate clear paths, and determine the optimal trajectory to avoid collisions in real time. Users can seamlessly take over control at any point via an infrared remote, while an onboard LCD provides continuous feedback on the vehicle's operating state and proximity readings.

## Hardware Architecture
- **Core Controller:** Arduino UNO (CH340) paired with an expansion Sensor Shield for streamlined cable routing and modular peripheral connections.
- **Drive System:** Two DC gear motors controlled by a dedicated motor driver module on an acrylic/cardboard chassis, enabling forward, reverse, and differential steering.
- **Perception:** HC-SR04 ultrasonic sensor mounted to an SG90 micro servo for horizontal panning and spatial depth mapping.
- **Control & Telemetry:** IR receiver module for wireless remote command input, alongside a 16x2 LCD screen mounted on the top deck to output real-time system states (e.g., current drive mode, movement direction, and measured distance to the nearest object).

## Operational Modes
- **Autonomous Mode:** The vehicle drives forward continuously while monitoring the path ahead. Upon detecting an obstacle within a predefined safety threshold, it halts, scans its surroundings, and autonomously selects the clearest direction to continue.
- **Manual IR Override:** At any time, commands from an IR remote can override autonomous behavior, allowing direct manual control over movement (forward, backward, left, right, stop) and mode switching.

## Navigation & Obstacle Avoidance Logic
1. **Continuous Monitoring:** While moving forward, the HC-SR04 sensor polls the distance directly ahead.
2. **Obstacle Detection:** When an object enters the critical distance threshold, the motors stop to prevent a collision.
3. **Environment Sweep:** The SG90 servo pans the ultrasonic sensor across a 180-degree arc to measure clearance to the left and right.
4. **Path Selection:** The controller compares the measured distances, pivots toward the side with greater clearance, and resumes forward travel (or reverses if all forward paths are blocked).
