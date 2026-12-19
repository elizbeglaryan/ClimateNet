# ClimateNet 

Modular ESP32 firmware for the ClimateNet environmental monitoring station (Device 7), developed as part of the **TUMO Labs × UFAR** project.

## Team
- Eliz Beglaryan
- Elen Torosyan
- Karmen Asatryan

## Supervisors
- Sona Arzumanyan
- Gev Grigoryan
- Erik Saryan

## Hardware & Sensors
- **Microcontroller:** ESP32
- **Sensors:**
  - **SPS30** – Particulate matter (PM)
  - **SCD41** – CO₂, temperature, and humidity
  - **BME280** – Temperature, humidity, and barometric pressure
  - **LTR390** – UV and ambient light
- **Timekeeping:** RTC-DS3231 real-time clock

## Project Structure
- `ClimateNet_Device7.ino` – Main sketch coordinating sensor reads, timing, and networking
- `cn7_config.h` – Pin definitions and firmware configuration
- `cn7_secrets.h` – Wi-Fi and API credentials *(keep private / do not commit real keys to public repos)*
- `cn7_root_ca.h` – Root CA certificate for HTTPS requests
- `api_network.h / .cpp` – Network connectivity and API upload logic
- `cn7_bme280.h / .cpp` – BME280 sensor module
- `cn7_ltr390.h / .cpp` – LTR390 sensor module
- `cn7_rtc.h / .cpp` – RTC-DS3231 module
- `cn7_scd41.h / .cpp` – SCD41 sensor module
- `cn7_sps30.h / .cpp` – SPS30 sensor module
