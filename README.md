# Embedded & Industrial Automation Portfolio
Mechatronics Engineering Student | Luanshya, Zambia

Practical embedded systems, IoT monitoring, and industrial control prototypes designed and simulated for agricultural, commercial, and mining applications.

---

## Live Simulated Prototypes (Wokwi)

### 01. ESP32 Digital Output & Status Control Baseline
* **Objective:** Configured GPIO digital output switching with current-limiting protection as the foundation for relay and industrial contactor actuation.
* **Tech Stack:** ESP32, Arduino C++, Digital I/O
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/482760001106152449)

---

### 02. Smart Poultry & Piggery Climate Controller 
* **Objective:** Automated brooder temperature regulation (30°C–34°C target window) controlling heating elements and ventilation fans to eliminate livestock mortality.
* **Tech Stack:** ESP32, DHT22 Temp/Humidity Sensor, Dual Relay Logic
* **Live interactive simulation:** [Run circuit in wokwi](https://wokwi.com/projects/482761283946913793)


### 03. Brooder Controller with Live I2C LCD Display & Critical Alarm
* **Objective:** Upgraded climate controller featuring real-time operator feedback on a 16x2 I2C LCD screen and an audible piezo alarm for critical thermal thresholds (<26°C or >38°C).
* **Tech Stack:** ESP32, DHT22 Sensor, 16x2 I2C LCD , Piezo Buzzer, Multi-Zone Control Logic
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/482947617623189505)

---

### 04. Automated Water Tank & Borehole Pump Controller
* **Objective:** Non-contact ultrasonic level sensing with hysteresis deadband logic (pump ON at ≤25%, OFF at ≥90%) to eliminate motor short-cycling, prevent dry-run damage, and display live fill percentage on a 16x2 I2C LCD.
* **Tech Stack:** ESP32, HC-SR04 Ultrasonic Sensor, 16x2 I2C LCD , Hysteresis Pump Control Logic
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/482963158448158721)
 ---

### 05. Mining Conveyor Belt Interlock & E-Stop Safety System
* **Objective:** Industrial material-handling control system featuring a 3-second audible pre-start warning siren, reverse-sequence startup (Discharge Conveyor starts before Feed Conveyor to prevent chute pile-ups), controlled clear-down shutdown, and a hard-latched Emergency Stop (E-Stop) lockout requiring manual reset.
* **Tech Stack:** ESP32, Industrial Pushbuttons , Sequential Interlock Logic, 16x2 I2C LCD , Audible Warning Siren
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/483003493880041473)
---

### 06. Underground Mine Sump Dewatering & Gas/Ventilation Interlock
* **Objective:** Multi-stage underground shaft safety controller featuring ultrasonic sump level staging (Duty Pump 1 at ≥35%, Boost Pump 2 at ≥65%, Critical Flood Alarm at ≥85%) interlocked with analog gas-concentration monitoring (≥25 ppm triggers auxiliary booster ventilation; ≥50 ppm triggers evacuation alarm).
* **Tech Stack:** ESP32, HC-SR04 Ultrasonic Sensor, Analog Gas Telemetry , Multi-Pump Staging Logic, 16x2 I2C LCD , Audible Safety Alarm
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/483004129376000001)
---

### 07. Automated Manufacturing Batching & Diverter Line
* **Objective:** High-speed packaging and sorting controller using falling-edge sensor detection with software debounce to count items per batch (`5 units/crate`), actuate a PWM diverter gate between Chute A (`30°`) and Chute B (`150°`), and track total batch throughput on a 16x2 I2C LCD.
* **Tech Stack:** ESP32, Edge-Detection Sensor Logic (`INPUT_PULLUP`), PWM Servo Actuator (`ESP32Servo`), 16x2 I2C LCD (`Wire.h`), Audible Batch Feedback
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/483007663877291009)
---

### 08. Automated Solar-to-Grid Transfer Switch (ATS) & Load-Shedding Controller
* **Objective:** Dual-busbar power management controller monitoring AC mains voltage (`205V–245V` healthy window) and 48V DC battery bank levels, enforcing a mandatory `1.5s` break-before-make contactor dead-time to prevent back-feeding, and executing automated load shedding (`<49.0V`) and low-voltage battery disconnect (`<46.5V`).
* **Tech Stack:** ESP32, Dual Analog Voltage Sensing (`analogRead`), Break-Before-Make Interlock State Machine, Priority Load Shedding, 16x2 I2C LCD (`Wire.h`)
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/483009159331693569)
  
---

### 09. ESP32 Wi-Fi Cloud & Smartphone Push-Alert Telemetry
* **Objective:** Real-time IoT remote monitoring node utilizing ESP32 Wi-Fi (`HTTPClient`) and `ntfy` REST API webhooks to deliver instant priority push notifications to mobile devices upon thermal threshold breaches (`>35.0°C`) or main power outages, incorporating alert latching to prevent notification spam and automatic recovery confirmation.
* **Tech Stack:** ESP32, Wi-Fi (`WiFi.h`), HTTP POST Webhooks (`HTTPClient.h`), DHT22 Sensor, Power-Loss Detection Switch, Edge-Latched Alert Logic
* **Live Interactive Simulation:** [Run Circuit in Wokwi](https://wokwi.com/projects/483012796717414401)



