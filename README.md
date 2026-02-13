# 🎵 Arduino Music Box (Arduino + DFPlayer Mini)

This project uses an **Arduino Uno**, a **DFPlayer Mini**, and a **light sensor** to create a battery-powered audio device that:

- ☀️ Plays music when light is detected  
- 🌑 Stops music when it is dark  
- 🔋 Enters low-power sleep after **5 minutes of darkness**  (Version 2)
- ⏰ Wakes periodically to check if light has returned  (Version 2)

---

## ⚙️ Features

- Light-triggered audio playback  
- Automatic playback stop in darkness  
- 5-minute inactivity timer  
- DFPlayer sleep mode support  
- Arduino deep sleep using Watchdog Timer  
- Battery-optimized behavior  

---

## 🧰 Hardware Required

### Core Components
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

Audio file structure: WAV
