# Sensor and Actuator

## PIR-Based Motion Detection and Alert System

### Project Overview
This project demonstrates a motion detection and alert system using a PIR (Passive Infrared) sensor and Arduino UNO.

The PIR sensor detects motion and sends a signal to the Arduino. Based on the sensor reading, the Arduino controls an LED indicator.

### Components Used
- Arduino UNO
- PIR Motion Sensor
- Red LED
- 220Ω Resistor
- Wokwi Online Simulator

### Circuit Connections

| Component | Arduino Pin |
|---|---|
| PIR VCC | 5V |
| PIR OUT | D2 |
| PIR GND | GND |
| LED Anode (+) | D13 through 220Ω resistor |
| LED Cathode (-) | GND |

### Working Principle
1. The PIR sensor monitors for motion.
2. When motion is detected, its output becomes HIGH.
3. Arduino reads the HIGH signal.
4. The LED turns ON.
5. When motion is no longer detected, the LED turns OFF.

### Arduino Code
The Arduino source code is available in `sketch.ino`.

### Simulation
This project was implemented and tested using the Wokwi online simulator.

**Wokwi Simulation Link:**  
(https://wokwi.com/projects/484111343034897409)

### Testing Results

| Condition | Expected Output |
|---|---|
| No motion | LED OFF |
| Motion detected | LED ON |

### Conclusion
The project successfully demonstrates sensor input and actuator output using an Arduino simulation. It provides a basic understanding of sensor interfacing and automated response systems.

### Internship
UpStartInterns – Embedded Systems & IoT  
Sensor and Actuator
