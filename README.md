# 🧹 Autonomous Floor Cleaning Robot

## 📖 Overview

The **Autonomous Floor Cleaning Robot** is a low-cost robotic cleaning system capable of **sweeping, vacuuming, mopping, and drying floors** in a single operation. Designed using affordable and readily available components, the robot autonomously avoids obstacles using an ultrasonic sensor mounted on a servo motor while also providing a Bluetooth-based manual control mode for user operation.

Developed as a prototype for an engineering design project, the system demonstrates practical robotics, embedded systems, motor control, and automation concepts.

---

## ✨ Features

* 🤖 Autonomous obstacle avoidance
* 📡 Bluetooth manual control
* 🧹 Sweeping and vacuum cleaning
* 💧 Automatic water supply for mopping
* 🌀 Motor-driven mop using a pulley mechanism
* 🌬️ Passive rear roller for floor drying
* 🔋 Battery-powered portable operation
* 💰 Low-cost implementation using readily available components

---

## 🎯 Objectives

* Develop an autonomous floor cleaning robot.
* Integrate multiple cleaning functions into a single device.
* Minimize system cost while maintaining functionality.
* Provide both autonomous and manual operating modes.
* Improve user convenience through wireless control.

---

## 🛠️ Hardware Components

* Arduino Uno
* HC-SR04 Ultrasonic Sensor
* Servo Motor (Sensor Scanning)
* Bluetooth Module (HC-05/HC-06)
* Relay Module
* DC Gear Motors
* Vacuum Motor
* Water Pump
* Mop Motor
* Pulley System
* Rear Drying Roller
* 12V 7Ah Sealed Lead Acid Battery
* Chassis and Wheels

---

## ⚙️ Working Principle

### Autonomous Mode

1. The ultrasonic sensor continuously scans the surroundings.
2. A servo motor rotates the sensor to detect obstacles from multiple directions.
3. Arduino processes the measured distances.
4. When an obstacle is detected, the robot automatically changes direction.
5. During movement:

   * Front brushes sweep dust.
   * Vacuum collects small debris.
   * Water is supplied to the rotating mop.
   * The rear roller dries the cleaned surface.

### Manual Mode

Users can switch to manual operation using a Bluetooth-connected smartphone, allowing direct control of the robot for cleaning confined or difficult-to-reach areas.

---

## 🔧 Software

* Arduino IDE
* Embedded C/C++
* Bluetooth Serial Communication
* Obstacle Avoidance Algorithm

---

## 📂 Repository Structure

```text
├── Arduino_Code/
├── Circuit_Diagram/
├── CAD_Design/
├── Images/
├── Videos/
├── Documentation/
└── README.md
```

---

## 🔋 Power System

* Supply Voltage: **12 V**
* Battery Capacity: **7 Ah**
* Portable rechargeable power source
* Suitable for cordless operation

---

## 🚀 Key Innovations

* Combines sweeping, vacuuming, mopping, and drying into one compact robot.
* Servo-mounted ultrasonic sensor provides a wider obstacle detection range.
* Dual operating modes (autonomous and Bluetooth manual).
* Passive drying roller eliminates the need for an additional drying motor, reducing power consumption and system cost.
* Low-cost design using commonly available electronic components.

---

## 📈 Future Improvements

* Automatic docking and battery charging
* Wi-Fi and IoT monitoring
* Mobile application with real-time status
* Floor mapping using LiDAR or camera vision
* Automatic water level monitoring
* Larger debris collection system
* AI-based navigation and path planning

---

## 📸 Project Demonstration

Include the following in this repository:

* Prototype photographs
* Circuit diagrams
* Arduino source code
* Cleaning demonstration videos
* System architecture
* Hardware assembly images

---

## 👨‍💻 Author

**Navod Lowe**
Department of Electrical & Electronic Engineering
University of Jaffna

---

## 📄 License

This project was developed for educational and research purposes. Feel free to use it for learning and further development.
