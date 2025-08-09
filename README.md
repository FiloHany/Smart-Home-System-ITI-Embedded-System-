# 🏠 **Smart Home System – ITI Embedded Systems Track**  
### **Graduation Project – Information Technology Institute (ITI), Egypt**  
**Cohort:** 2024 – Embedded Systems Intensive Program  
**Team:** Filopater Hany, Mohamed Kamal, Marwan Gamal and Mohamed Hossam 
**Supervisor:** Eng. Ahmed Saber, Mahmoud Niazy 

---

## 📌 **Project Overview**
A **fully-functional, secure, and scalable smart-home automation system** built on **AVR ATmega32** micro-controllers.  
The system allows **role-based access** (Admin / Guest) to control **4 rooms**, **HVAC**, **TV**, and **lighting** via **SPI multi-node communication** and **encrypted EEPROM passwords**.  
All data is **persisted** in EEPROM and **visualized** on a 16×2 LCD with keypad navigation.

---

## 🎯 **Key Features**
| Feature | Description |
|---------|-------------|
| **🔐 Secure Login** | Admin & Guest passwords (4-digit) stored in **encrypted EEPROM** |
| **🌐 Multi-Room Control** | 4 rooms (lights, fans, sockets) |
| **🌡️ HVAC Control** | Set temperature & ON/OFF via SPI |
| **📺 TV Control** | Power & channel control |
| **⏱️ Session Timeout** | Auto-logout after 30 s of inactivity |
| **🛡️ Block Mode** | 3 wrong attempts → 20 s lockout |
| **🔄 SPI Bus** | Master ↔ Slave (ATmega32 ↔ ATmega32) |
| **💾 EEPROM Persistence** | Passwords & settings survive power loss |

---

## 🧠 **System Architecture**
```
┌────────────┐     ┌────────────┐     ┌────────────┐
│   Keypad   │────▶│   Master   │◀───▶│   Slave    │
│  (Input)   │     │ (ATmega32) │ SPI │ (ATmega32) │
└────────────┘     └────┬───────┘     └────┬───────┘
                        │ LCD 16×2         │
                        │ LEDs             │
                        │ EEPROM           │
                        └──────────────────┘
```

---

## 🛠️ **Hardware Components**
| Component | Qty | Purpose |
|-----------|-----|---------|
| **ATmega32** | 2 | Master & Slave MCU |
| **16×2 LCD** | 1 | User interface |
| **4×4 Keypad** | 1 | Input |
| **LEDs** | 3 | Admin / Guest / Block indicators |
| **LM35** | 1 | Temperature sensor |
| **Relay Module** | 4 | Room appliances |
| **SPI Wires** | 3 | MISO, MOSI, SCK |
| **Power Supply** | 2 | 5 V DC |

---

## 🧪 **Software Stack**
- **Language:** Embedded C (AVR-GCC)  
- **IDE:** Atmel Studio 7  
- **Debugger:** Atmel-ICE  
- **Simulator:** Proteus 8.15 (schematic + simulation)  
- **Version Control:** Git & GitHub  

---

## 📁 **Code Structure**
```
code/
├── Master code/
│   ├── main.c              // Core logic & menu
│   ├── menu.c/.h           // UI navigation
│   ├── SPI.c/.h            // Master SPI driver
│   ├── EEPROM.c/.h         // Password & settings
│   ├── keypad_driver.c/.h  // 4×4 keypad
│   ├── LCD.c/.h            // HD44780 driver
│   └── ...
├── Slave code/
│   ├── main.c              // Sensor & actuator control
│   ├── ADC_driver.c/.h     // LM35 temperature
│   ├── SPI.c/.h            // Slave SPI driver
│   └── ...
└── design on proteus/
    └── smat home.pdsprj    // Full Proteus simulation
```

---

## 🚀 **Getting Started**
### 1. **Clone the Repository**
```bash
git clone https://github.com/your-username/iti-smart-home.git
cd iti-smart-home
```

### 2. **Hardware Setup**
- Connect **Master MCU** → LCD, Keypad, LEDs, SPI  
- Connect **Slave MCU** → LM35, Relays, SPI  
- Power both MCUs with **5 V**

### 3. **Flash the Firmware**
```bash
# Master
cd "code/Master code/Master code/Debug"
avrdude -c usbasp -p m32 -U flash:w:"Master code.hex"

# Slave
cd "code/Slave code/Slave code/Debug"
avrdude -c usbasp -p m32 -U flash:w:"Slave code.hex"
```

### 4. **Run in Proteus**
- Open `design on proteus/smat home.pdsprj`  
- Load `.hex` files into MCUs  
- Press **Play ▶️** to simulate

---

## 📊 **Usage Guide**
| **Step** | **Action** |
|----------|------------|
| **1** | Power ON → LCD shows *“Welcome to smart home system”* |
| **2** | **First Run:** Set Admin & Guest passwords |
| **3** | **Login:** Press `0` (Admin) or `1` (Guest) |
| **4** | **Navigate:** Use keypad to control rooms & devices |
| **5** | **Auto-Logout:** After 30 s idle |

---

## 🧪 **Testing**
| Test Case | Expected Result |
|-----------|-----------------|
| **Wrong Password 3×** | Block mode for 20 s |
| **Set Temperature 25 °C** | Slave receives & displays 25 °C |
| **SPI Disconnect** | Master shows *“Slave not responding”* |
| **Power Cycle** | Passwords & settings **persist** |

---

## 📈 **Future Enhancements**
- **Wi-Fi Module (ESP8266)** → Mobile App Control  
- **Voice Commands** → Amazon Alexa Integration  
- **RFID Access** → Key-card Login  
- **Cloud Logging** → Firebase Analytics  

---

## 📄 **License**
MIT © 2024 ITI Embedded Systems Team  
**For Educational Use Only – ITI Graduation Project**

---

> **🏆 Proudly built at ITI – Shaping Egypt’s Tech Future!**
