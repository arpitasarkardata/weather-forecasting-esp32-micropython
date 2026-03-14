# Weather Forecasting and Automatic Watering System
### ESP32 + MicroPython | B.Tech Final Year Project

**Institution:** Kalyani Government Engineering College  
**Department:** Electronics & Communication Engineering  
**University:** Maulana Abul Kalam Azad University of Technology  
**Year:** 2025

## 👥 Team Members
| Name | Roll No | Reg No |
|------|---------|--------|
| Sandip Roy | 10200322057 | 221020120311 |
| Anamika Konra | 10200322061 | 221020120292 |
| Sumona Sultana Ahmed | 10200321025 | 211020100310001 |
| Arpita Sarkar | 10200321032 | 211020100310030 |

**Supervisor:** Prof. Anup Kumar Mallick, Dept. of ECE, KGEC

---

## 📌 Project Overview
A smart IoT system that predicts rainfall using an embedded logistic 
regression model on ESP32 and automatically controls a water pump 
for irrigation — without needing a PC or cloud ML engine.

## 🔧 Hardware Components
- ESP32 Microcontroller
- DHT11/DHT22 (Temperature & Humidity)
- BMP180 (Barometric Pressure)
- LDR Sensor (Light trigger)
- Rain Sensor & Soil Moisture Sensor
- Mini Water Pump + L293D Motor Driver
- 16x2 LCD with I2C Module
- LEDs & Resistors

## 💻 Software
- MicroPython (ESP32 programming)
- Python + Google Colab (ML model training)
- Logistic Regression (Scikit-learn)
- OpenWeather API (external weather data)

## 🧠 How It Works
1. LDR detects light change → triggers prediction cycle
2. ESP32 reads sensors (temp, humidity, pressure)
3. ESP32 fetches wind/cloud data from weather API via Wi-Fi
4. Embedded logistic regression predicts rain or no rain
5. If no rain predicted → water pump activates
6. Result shown on LCD display

## 📁 Repository Structure
- `ml_model/` — Colab notebook for training the logistic regression model
- `esp32_code/` — MicroPython code to run on ESP32
- `report/` — Full project report (PDF)
- `presentation/` — Project presentation (PPT)
```
