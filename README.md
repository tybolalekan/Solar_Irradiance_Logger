# Solar_Irradiance_Logger
A low-power embedded IoT solar irradiance data logger designed to measure, log, and transmit solar energy data using a pyranometer sensor.   The system emphasizes energy efficiency, reliable data acquisition, and wireless connectivity for remote and off-grid deployments.

---

## Project Overview

The Solar Irradiance Logger is built to continuously measure incoming solar radiation and make the data available locally and remotely.  
It is optimized for **battery-powered and energy-harvesting systems**, using aggressive power management techniques such as **deep sleep** and **BLE-based low-energy communication**.

The device supports both **local access via USB** and **remote telemetry via cellular networks**, making it suitable for solar farms, research installations, weather stations, and renewable energy monitoring systems.

---

## System Architecture

### High-Level Architecture

```
+------------------+
|  Pyranometer     |
| (Solar Sensor)   |
+--------+---------+
         |
         v
+-----------------------------+
|        nRF52840 MCU         |
| - Sensor Sampling           |
| - Data Processing           |
| - Power Management          |
| - BLE Communication         |
+-----------------------------+
     |              |
     |              |
     v              v
+-----------+   +----------------+
| USB-C     |   | SIM800L 2G     |
| Interface |   | Cellular Modem |
+-----------+   +----------------+

     |
     v
+-----------------------------------+
| Connectivity & Data Access Layer  |
|                                   |
| - BLE 5.0 (Low Power)              |
| - 2G Cellular (Remote Upload)     |
+-----------------------------------+
```

### Architectural Highlights
- Ultra-low-power **MCU-centric design**
- **Energy-aware data logging** using deep sleep cycles
- Dual communication paths for **local and remote access**
- Optimized for **off-grid solar monitoring**

---

## Hardware Components

### Controllers & Communication Modems
- **nRF52840** – Ultra-low-power MCU with integrated BLE 5.0  
- **SIM800L** – 2G cellular modem for remote data transmission  

### Sensor
- **Pyranometer** – Measures solar irradiance (W/m²)

---

## Communication Interfaces

- **1 × TTL interface** – Sensor or modem communication  
- **USB-C port** – Device configuration, debugging, and data access  

---

## Connectivity

- **2G cellular connectivity** via SIM800L for remote telemetry  
- **Bluetooth Low Energy (BLE 5.0)** for configuration and short-range data access  

---

## Energy Conservation Features

- **Deep sleep modes** to minimize power consumption  
- **BLE-based communication** for ultra-low-energy operation  
- Optimized duty cycling for battery-powered deployments  

---

## Key Features

- Accurate solar irradiance measurement
- Low-power embedded system design
- Cellular and BLE connectivity
- Local USB access for configuration
- Optimized for off-grid and remote environments

---

## Use Cases

- Solar farm performance monitoring  
- Renewable energy research and data collection  
- Weather and climate monitoring stations  
- Off-grid and remote solar installations  

---

## Author

**Toyyib Olalekan Akinkunmi**  
Embedded Systems & IoT Engineer  

---

## License

This project is proprietary / for portfolio demonstration purposes.
