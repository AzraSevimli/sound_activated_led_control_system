# 👏 Sound-Activated LED Control System (Clap Detection Project)

## 📌 Project Overview

This project is a **sound-controlled LED system** built using a **microphone sound sensor module** and an Arduino.

The system detects clap sounds and changes LED states based on the number of detected sound signals. Each clap increments a counter, and different LEDs are activated accordingly.

The main purpose of this project is to demonstrate:

* Sound signal detection
* Event counting logic
* Digital output control
* Real-time signal processing with a microphone module

---

## ⚙️ How It Works

1. The sound sensor continuously monitors environmental noise levels.
2. When a clap is detected, the system registers it as an input signal.
3. Each clap increases an internal counter.
4. The LEDs respond according to the clap count.

### LED Behavior Logic:

| Clap Count | LED Response                                |
| ---------- | ------------------------------------------- |
| 1st Clap   | LED 1 ON      							   |
| 2nd Clap   | LED 1 OFF and LED 2 ON  					   |
| 3rd Clap   | LED 2 OFF and LED 3 ON   				   |
| 4th Clap   | LED 3 ON  and All LEDs ON and All LEDs OFF  |

After the fourth clap, the system either reset the counter automatically.

---

## 🧰 Components Used

* Arduino Uno 
* Sound Sensor Module (Microphone module)
* 3x LEDs
* 3x 330Ω resistors
* Breadboard
* Jumper wires

---

## 🎯 Learning Outcomes

Through this project, I gained experience in:

* Sound sensor calibration
* Signal threshold tuning
* Counter logic implementation
* Embedded system input processing
* Hardware reaction to environmental interaction

