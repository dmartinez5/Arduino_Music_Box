# 🎵 Arduino Music Box (Arduino + DFPlayer Mini)


## 🎥 Project Demo

👉 **[Watch the Full Demo Video](https://www.youtube.com/shorts/cRfri73wGZA?feature=share)**  

This project uses an **Arduino Uno**, a **DFPlayer Mini**, and a **light sensor** to create a battery-powered audio device that:

- ☀️ Plays music when light is detected  
- 🌑 Stops music when it is dark
---

## 🧰 Hardware Required
- Arduino Uno
- Bread Board  
- DFPlayer Mini MP3 Module
- Battery Pack
- Micro SD Card (2GB – 32GB, FAT32 formatted)  
- Light Sensor (LDR or analog light module)  
- Speaker (≤ 3W recommended)
---
## 🔌 Wiring

### DFPlayer Mini → Arduino

| DFPlayer | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| TX | Pin 10 |
| RX | Pin 11 |

---

### Light Sensor → Arduino

| Sensor | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | A0 |

---

## 📂 SD Card Setup

Format SD card:
- FAT or FAT32  
- 2GB – 32GB recommended  

Audio file structure: WAV or MP3
