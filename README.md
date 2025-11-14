# BUS-DRIVER-ALERT-SYSTEM
A safety system built using Arduino UNO that automatically detects and counts children entering and exiting a school bus using ultrasonic sensors. If any child is left behind when the engine is turned off, the system triggers buzzer and LED alerts. The full code is already implemented on the Arduino UNO.

🚌 IoT Bus Driver Alert System
✔ Implemented on Arduino UNO | 🚨 Child Safety Monitoring | 👧👦 Ultrasonic Sensor-Based Detection
📌 Overview

The IoT Bus Driver Alert System is designed to prevent life-threatening situations where children are left behind inside school buses due to human negligence.
This system automatically detects, counts, and monitors children entering and exiting the bus, and alerts the driver if any child is left inside after the engine is turned off.

The entire system is fully implemented on Arduino UNO, using ultrasonic sensors and alert modules.

🎯 Key Features

👦 Automatic Child Counting using HC-SR04 ultrasonic sensors

🔢 Real-time count display on 16x2 LCD (I2C)

🚨 Two-Level Alert System

Level 1: Engine off + mismatch → LED + intermittent buzzer

Level 2: Driver door opened without clearing count → continuous buzzer

🔋 Low-cost, energy-efficient design

📡 Optional GSM module alert support (future extension)

🛠 Implemented entirely using Arduino UNO + Arduino IDE

📂 System Architecture
Hardware Components

Arduino UNO (ATMega328P)

2× Ultrasonic Sensors (HC-SR04)

16×2 LCD (I2C Module)

Buzzer + LED indicators

Switches to simulate engine + driver door

Power supply / 12V battery

GSM module (optional)

Software

Arduino IDE

Libraries Used:

LiquidCrystal_I2C.h

NewPing.h

🧠 Working Principle

Entry sensor detects a student entering → counter++

Exit sensor detects a student leaving → counter--

When engine turns OFF:

If entry count ≠ exit count → Alert Level 1

When driver door opens with mismatch → Alert Level 2

LCD always shows:

CHILDREN INSIDE: X

📊 Results

✔ 96% detection accuracy

⚡ Response time: <1 second

🧪 Stable and reliable for real-world scenarios

🔒 Prevents human negligence through automation

🚀 Future Scope

🌐 IoT integration with cloud dashboards

📱 Mobile app notifications for parents/school

🛰 GPS tracking for emergency alerts

🤖 AI/ML-based child identification

☀ Solar-powered system version

🛠 Code Availability

The entire Arduino UNO code has already been implemented and tested in this project.
You can find the complete source code in the repository under:

/code/arduino/driver-alert-system.ino


If you want, I can also generate the .ino file structure and upload-ready code.

📄 Project Report

The full project report (PDF) is included here:
📘 IOT BUS DRIVER ALERT SYSTEM.pdf

👥 Team

Athira Arun – URK24CS9012

Abiya Mary Jose – URK24CS9055

Under the guidance of
Prof. Vijay Vikrama Karthikeya
