<div align="center">

![Smart Ration Dispenser Banner](images/smart-ration-dispenser-banner.jpg)

# 🌾 Smart Ration Dispenser

### An RFID-authenticated, load-cell-verified, automated ration distribution system inspired by the Tamil Nadu Public Distribution System (TNPDS)

![ESP32](https://img.shields.io/badge/ESP32-Main%20Controller-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-Level%20Monitor-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Status](https://img.shields.io/badge/Status-Working%20Prototype-success?style=for-the-badge)

[🎥 **Watch Demo Video**](https://drive.google.com/file/d/1vTLjpfvgGreTI5FUf5JLCURnEx4s46gP/view?usp=drivesdk) · [👤 **GitHub**](https://github.com/aditya-ranjan-Tech) · [💼 **LinkedIn**](https://in.linkedin.com/in/aditya-ranjan-6770a9440)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Hackathon and Problem Statement](#-hackathon-and-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware Components](#-hardware-components)
- [Circuit Diagrams](#-circuit-diagrams)
- [How It Works](#-how-it-works)
- [Project Images](#-project-images)
- [Demo Video](#-demo-video)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Results and Testing](#-results-and-testing)
- [Known Limitations](#-known-limitations)
- [Future Scope](#-future-scope)
- [Impact](#-impact)
- [Author](#-author)

---

## 🔍 Overview

The **Smart Ration Dispenser** is an embedded-systems working model that automates the distribution of ration items such as rice, wheat, dal and sugar. A beneficiary identifies themselves with an **RFID card**, selects the item and quantity on a **keypad**, and the machine opens the correct **servo-controlled gate** and dispenses grain until a **load cell** confirms the weight.

A separate **Arduino-based level monitor** tracks how much stock is left in each container using ultrasonic sensors and shows it on a **16×2 I2C LCD**, so the shop owner knows when to refill before the stock runs out.

The project was built for the **Smart Ration Dispenser Hackathon**, held on **Engineer's Day, 15 September 2026**.

---

## 🏆 Hackathon and Problem Statement

**Event:** Smart Ration Dispenser Hackathon, Engineer's Day 2026 (15 September 2026)
**Organized by:** Department of Mechanical Engineering, SRM Institute of Science and Technology (SRMIST), Kattankulathur, in association with NSS SRMIST and The Institution of Engineers (India), Kattankulathur Local Centre.

![Hackathon Poster](images/hackathon-poster.jpg)

### Problem Statement

> Design, develop, and fabricate a portable IoT-enabled Solar/Hybrid-Powered Smart Ration Dispenser capable of authenticating beneficiaries using a simulated TNPDS Smart Ration Card, displaying monthly entitlement details, and accurately dispensing selected commodities through a common or multiple dispensing outlet(s), with an automated refilling mechanism.

### Functional Requirements

| Requirement | Specification |
|---|---|
| Items to be dispensed | Rice, Wheat, Dal and Sugar in food-grade containers |
| Quantity per dispense | Minimum **250 g** to maximum **500 g** |
| Dispensing accuracy | **±50 g** |
| Beneficiary authentication | Smart card reader / biometric |
| Mandatory design feature | Automated refilling mechanism for all commodities |

### Suggested Smart Features in the Problem Statement

- Collector bin presence detection before dispensing
- Low-level and full-bin alerts
- LCD/TFT display with consumer details in Tamil and English
- IoT-enabled remote monitoring of inventory and dispensing transactions

---

## 💡 Our Solution

| Challenge | Our Answer |
|---|---|
| Authenticating the beneficiary | **RFID card** (RC522) acts as the simulated smart ration card |
| Accurate quantity (250–500 g, ±50 g) | **Load cell with HX711** measures the weight in real time |
| Four commodities | **Four servo-controlled hopper gates**, one per item |
| User guidance | **TFT display** and **keypad** for step-by-step selection |
| Stock visibility | **Ultrasonic level sensing** with a live **16×2 I2C LCD** |
| Portable, clean power | **Solar charging chain** with boost converters |
| Remote control | **Bluetooth** commands from a phone through the ESP32 |

---

## ✨ Key Features

- 🪪 **RFID authentication** of every beneficiary (RC522)
- 🔢 **Keypad input** for selecting the item and quantity
- 🖥️ **TFT display** (ILI9341) for guidance and status messages
- ⚖️ **Load-cell based dispensing** for **250 g to 500 g** with **±50 g accuracy**
- 🚪 **Four servo-controlled hopper gates**, one per ration item
- 📊 **Container level monitoring** using 4 ultrasonic sensors on a dedicated Arduino
- 🔤 **16×2 I2C LCD** for stock level display
- 📱 **Bluetooth control** from a phone through the ESP32
- ☀️ **Solar-powered charging chain** with MT3608 boost converters
- 🧩 **Split architecture**: dispensing and monitoring run independently for reliability

---

## 🏗️ System Architecture

The system is split into two independent units.

```
┌──────────────────────────────────┐      ┌──────────────────────────────────┐
│        ESP32 (User Side)         │      │      ARDUINO (Level Monitor)     │
│                                  │      │                                  │
│  RFID (RC522)  ──►               │      │  4 × HC-SR04 Ultrasonic Sensors  │
│  Keypad        ──►  ESP32  ──►   │      │             │                    │
│  Load Cell     ──►   │      TFT  │      │             ▼                    │
│  (HX711)             │   Display │      │        Arduino  ──►  16×2 I2C LCD│
│                      ▼           │      │                                  │
│            4 × Servo Gates       │      │   Powered by USB / power bank    │
└──────────────────────────────────┘      └──────────────────────────────────┘
```

> 📌 *Add your architecture or block diagram image here:* `images/architecture.png`

---

## 🔧 Hardware Components

### ESP32 Unit (Dispensing and User Interface)

| Component | Purpose |
|---|---|
| ESP32 Dev Board | Main controller (also provides Bluetooth) |
| 4 × Servo Motors | Open and close the hopper flap gates |
| RC522 RFID Module | Beneficiary authentication |
| ILI9341 TFT Display (2.8") | User interface and status messages |
| Keypad | Item and quantity selection |
| Load Cell + HX711 Module | Weight measurement |

### Arduino Unit (Stock Level Monitor)

| Component | Purpose |
|---|---|
| Arduino | Reads sensors and drives the display |
| 4 × HC-SR04 Ultrasonic Sensors | Measure grain level in each container |
| 16×2 I2C LCD | Shows the level of each container |

### Power System

| Component | Purpose |
|---|---|
| Solar panel and charging chain | Clean energy source |
| MT3608 Boost Converters | Step voltage up to the required level |
| Micro-USB / Power bank | Powers the Arduino level monitor |

---

## 📐 Circuit Diagrams

| ESP32 Unit | Arduino Level Monitor |
|---|---|
| ![ESP32 Circuit](circuit-diagram/esp32-circuit.png) | ![Arduino Circuit](circuit-diagram/arduino-circuit.png) |

> 📌 *Update the image file names to match the files in your `circuit-diagram/` folder.*

### Pin Mapping

> 📌 *Fill in your pin tables below.*

**ESP32**

| Module | Pin(s) |
|---|---|
| Servo 1–4 | `GPIO __` |
| RC522 RFID | `GPIO __` |
| TFT ILI9341 | `GPIO __` |
| Keypad | `GPIO __` |
| HX711 Load Cell | `GPIO __` |

**Arduino**

| Module | Pin(s) |
|---|---|
| Ultrasonic 1–4 (TRIG / ECHO) | `D__ / D__` |
| 16×2 I2C LCD | `SDA / SCL` |

---

## ⚙️ How It Works

1. **Tap the card.** The beneficiary scans their RFID card on the RC522 reader.
2. **Verify.** The ESP32 checks the card and greets the user on the TFT display.
3. **Select.** The user chooses the ration item and quantity (250 g to 500 g) on the keypad.
4. **Dispense.** The matching servo gate opens and grain flows out.
5. **Measure.** The load cell tracks the weight in real time.
6. **Stop.** When the target weight is reached, the gate closes automatically.
7. **Confirm.** The TFT shows the final dispensed weight.
8. **Monitor.** Meanwhile, the Arduino keeps updating container levels on the LCD.

> 📌 *Add a flowchart image here:* `images/flowchart.png`

---

## 🖼️ Project Images

| Front View | Internal Wiring |
|---|---|
| ![Front](images/front-view.jpg) | ![Wiring](images/wiring.jpg) |

| Dispensing in Action | TFT Display |
|---|---|
| ![Dispensing](images/dispensing.jpg) | ![TFT](images/tft-display.jpg) |

> 📌 *Update the file names to match the photos in your `images/` folder.*

---

## 🎥 Demo Video

[![Watch the Demo](images/smart-ration-dispenser-banner.jpg)](https://drive.google.com/file/d/1vTLjpfvgGreTI5FUf5JLCURnEx4s46gP/view?usp=drivesdk)

👉 **[Click here to watch the full working demo](https://drive.google.com/file/d/1vTLjpfvgGreTI5FUf5JLCURnEx4s46gP/view?usp=drivesdk)**

---

## 📁 Repository Structure

```
Smart-Ration-Dispenser/
│
├── circuit-diagram/        # Circuit diagrams for ESP32 and Arduino units
├── documentation/          # Project report, specifications, components list
├── images/                 # Banner, poster, photos and diagrams
├── source-code/            # Arduino and ESP32 code
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Arduino IDE (with ESP32 board support installed)
- Libraries (install from the Library Manager):
  - `MFRC522` (RFID)
  - `TFT_eSPI` or `Adafruit_ILI9341` (display)
  - `Keypad`
  - `HX711`
  - `ESP32Servo`
  - `LiquidCrystal_I2C` (16×2 I2C LCD)

### Installation

```bash
git clone https://github.com/aditya-ranjan-Tech/Smart-Ration-Dispenser.git
cd Smart-Ration-Dispenser/source-code
```

1. Wire both units as per the circuit diagrams.
2. Upload the **ESP32** code to the ESP32 board.
3. Upload the **Arduino** code to the Arduino board.
4. **Calibrate the load cell** with a known weight.
5. Power both units and tap an RFID card to begin.

---

## 📊 Results and Testing

- ✅ Successfully demonstrated live at the **Smart Ration Dispenser Hackathon, SRMIST (15 September 2026)**
- ✅ RFID authentication, keypad input, TFT display and servo control worked together as designed
- ✅ Dispensing range of **250 g to 500 g** with a target accuracy of **±50 g**
- ✅ Container level monitoring worked in the demo

---

## ⚠️ Known Limitations

- Grain can slide or jam briefly after the servo gate releases, which can affect accuracy
- Prototype uses a small-scale hopper and a single load cell
- Currently works with a fixed set of RFID cards and items

---

## 🔮 Future Scope

- 🔄 **Automated refilling mechanism** for all commodities
- 🈯 Display in **Tamil and English**
- 🌐 **IoT remote monitoring** of inventory and transactions through a cloud dashboard
- 🔗 Integration with the real **TNPDS database** and ration card records
- 🧬 Biometric or Aadhaar verification
- 🪣 Collector bin presence detection before dispensing
- 🔔 SMS or app alerts to beneficiaries and shop owners
- 🛠️ Improved hopper and gate design to remove grain jamming

---

## 🌍 Impact

- **Transparency:** every transaction is accurate and verifiable
- **Fairness:** each beneficiary receives their exact entitlement
- **Efficiency:** faster service and shorter queues
- **Stock control:** shop owners always know what is left
- **Sustainability:** solar-powered operation

---

## 👨‍💻 Author

<div align="center">

### **Aditya Ranjan**

B.Tech, Computer Science and Engineering (Core)
SRM Institute of Science and Technology, Kattankulathur

*Builder at **AR-Tech** · Embedded Systems · IoT · Hardware-Software Integration*

[![GitHub](https://img.shields.io/badge/GitHub-aditya--ranjan--Tech-181717?style=for-the-badge&logo=github)](https://github.com/aditya-ranjan-Tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aditya%20Ranjan-0A66C2?style=for-the-badge&logo=linkedin)](https://in.linkedin.com/in/aditya-ranjan-6770a9440)

⭐ *If you like this project, please give it a star!* ⭐

</div>
