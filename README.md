# 🚧 Barrier Gate ESP (ESP8266/ESP32)

Proyek ini adalah sistem **Barrier Gate Otomatis** menggunakan ESP8266/ESP32.  
Didesain untuk membuka dan menutup palang otomatis dengan deteksi kendaraan/manusia, serta bisa dikontrol manual melalui web interface.

## ✨ Fitur
- Kontrol **servo MG996R** untuk palang (0° = tutup, 180° = buka).
- **2x HC-SR04 Ultrasonic Sensor** untuk mendeteksi kendaraan/manusia.
- Mode **otomatis** dan **manual**.
- **WebServer + WebSocket** untuk monitoring real-time.
- Penyimpanan parameter konfigurasi di **SPIFFS/LittleFS**.

## 🛠️ Hardware
- Wemos D1 Mini (ESP8266) atau ESP32
- Servo MG996R
- 2x HC-SR04 Ultrasonic Sensor
- Power Supply 5V/2A
- (Opsional) LED indikator & buzzer

## 📂 Struktur Project
