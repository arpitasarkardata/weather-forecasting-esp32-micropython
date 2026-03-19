# Weather Forecasting and Automatic Watering System
### ESP32 + MicroPython | B.Tech Final Year Project
# 🌦️ Weather Forecasting & Automatic Watering System

![ESP32](https://img.shields.io/badge/ESP32-MicroPython-blue?logo=espressif&logoColor=white)
![ML](https://img.shields.io/badge/ML-Logistic%20Regression-orange?logo=scikitlearn&logoColor=white)
![Python](https://img.shields.io/badge/Python-Google%20Colab-yellow?logo=python&logoColor=white)
![IoT](https://img.shields.io/badge/IoT-Edge%20ML-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📋 Project Overview

A smart IoT system that **predicts rainfall using an on-device logistic regression model** embedded directly onto an ESP32 microcontroller — and automatically controls a water pump for irrigation, without needing a PC, cloud, or external ML engine.

The system collects real-time sensor data (temperature, humidity, pressure, light), fuses it with live weather API data, and makes local rainfall predictions using a model trained in Google Colab and deployed on the ESP32 via MicroPython.

> 🎓 B.Tech ECE Final Year Project (EC881) | Kalyani Government Engineering College, MAKAUT | 2025

---

## 🛠️ Tools & Technologies

| Category | Tools Used |
|----------|-----------|
| **Microcontroller** | ESP32 |
| **Programming Language** | MicroPython |
| **ML Training** | Python, Scikit-learn, Google Colab |
| **ML Model** | Logistic Regression (embedded on-device) |
| **External Data** | OpenWeather API |
| **Sensors** | DHT22, BMP180, LDR, Rain Sensor, Soil Moisture |
| **Actuators** | Mini Water Pump, L293D Motor Driver, LCD Display |

---

## 👩‍💻 Team Members

| Name | Roll No. | Reg. No. |
|------|----------|----------|
| Arpita Sarkar | 10200321032 | 211020100310030 |
| Sumona Sultana Ahmed | 10200321025 | 211020100310001 |
| Anamika Konra | 10200322061 | 221020120292 |
| Sandip Roy | 10200322057 | 221020120311 |

**Supervised by:** Prof. Anup Kumar Mallick
**Department:** Electronics & Communication Engineering, KGEC

---

## ⚙️ System Architecture

### How It Works

```
LDR detects light change
        │
        ▼
ESP32 reads sensors
(DHT22 → Temp & Humidity | BMP180 → Pressure)
        │
        ▼
ESP32 fetches API data via Wi-Fi
(Wind speed, dew point, cloud cover — OpenWeather API)
        │
        ▼
Hybrid dataset formed (local sensor + API data)
        │
        ▼
On-device Logistic Regression predicts:
    Rain? ──► Pump OFF
  No Rain? ──► Pump ON (auto irrigation)
        │
        ▼
Result displayed on 16x2 LCD
```

### ML Model Pipeline

```
15+ years of regional weather data
        │
 Google Colab (Python + Scikit-learn)
        │
 Logistic Regression trained
        │
 Extract: mean, scale, coefficients, intercept
        │
 Embed lightweight model into ESP32 (MicroPython)
        │
 On-device inference — zero cloud dependency
```

---

## 🔧 Hardware Components

| Component | Purpose |
|-----------|---------|
| ESP32 Microcontroller | Brain of the system — runs MicroPython, Wi-Fi, ML inference |
| DHT22 | Temperature & humidity sensing |
| BMP180 | Barometric pressure sensing |
| LDR Sensor | Light intensity — acts as prediction trigger |
| Rain Sensor | Detects actual rainfall |
| Soil Moisture Sensor | Monitors soil water level |
| Mini Water Pump + L293D | Automatic irrigation control via GPIO |
| 16x2 LCD + I2C Module | Displays prediction output and sensor readings |
| LEDs & Resistors | Status indicators |

---

## 📁 Repository Structure

```
weather-forecasting-esp32-micropython/
│
├── ml_model/
│   └── training_notebook.ipynb     # Logistic regression training (Google Colab)
│
├── esp32_code/
│   └── main.py                     # MicroPython code deployed on ESP32
│
├── report/
│   └── Weather_Forecasting_Report.pdf
│
├── presentation/
│   └── Weather_Forecasting_project_ppt.pptx
│
└── README.md
```

---

## ✨ Key Features

- **Zero cloud dependency** — model runs fully on-device after deployment
- **Hybrid data fusion** — combines local sensor readings with live API data
- **Autonomous operation** — no PC required post-deployment
- **Edge ML** — logistic regression embedded as lightweight coefficients on ESP32
- **Low cost & modular** — suited for smart farming, automated greenhouses, rural areas

---

## 🌱 Applications

| Domain | Use Case |
|--------|---------|
| 🌾 **Smart Farming** | Auto-irrigate based on real-time rainfall prediction |
| 🏡 **Home Garden** | Low-cost automated watering system |
| 🌿 **Greenhouses** | Controlled environment irrigation |
| 📡 **Mini Weather Stations** | Hyperlocal weather monitoring in off-grid areas |

---

## ⚠️ Limitations

- Logistic regression is a simple model — may not handle complex weather patterns
- BMP180 and DHT22 accuracy may degrade in extreme conditions
- Wi-Fi dependency for API data — offline fallback uses sensor-only prediction
- ESP32 RAM constraints limit model complexity; deep learning models not feasible

---

## ✅ Conclusion

This project demonstrates that **on-device machine learning is viable on resource-constrained microcontrollers** like the ESP32. By training a logistic regression model offline and embedding only the essential parameters (mean, scale, coefficients, intercept), the system achieves accurate rainfall prediction with zero cloud dependency — making it practical for rural and off-grid agricultural use.

---

## 📚 References

- MicroPython Documentation — [micropython.org](https://micropython.org)
- OpenWeather API — [openweathermap.org](https://openweathermap.org)
- Scikit-learn Logistic Regression — [scikit-learn.org](https://scikit-learn.org)
- ESP32 Technical Reference Manual — Espressif Systems

