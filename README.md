# ESP32-S3-Zero

A professionally recreated KiCad implementation of the Waveshare ESP32-S3-Zero development board. The design features the ESP32-S3FH4R2 SoC, USB Type-C interface, WS2812B RGB LED, ME6217C33M5G LDO regulator, and castellated edge connections. Developed as a hardware design reference for PCB layout, embedded systems development, and educational purposes.

---

## Features

- ESP32-S3FH4R2 SoC with integrated Flash and PSRAM
- USB Type-C interface
- WS2812B-0807 RGB LED
- ME6217C33M5G 3.3 V Low Dropout (LDO) regulator
- 40 MHz Crystal Oscillator
- CA-003 Ceramic Chip Antenna
- Castellated edge PCB design
- Two-layer PCB layout
- 0201 passive components
- Ground plane on both PCB layers

---

## Hardware Specifications

| Component | Description |
|-----------|-------------|
| MCU | ESP32-S3FH4R2 |
| USB | USB Type-C |
| Voltage Regulator | ME6217C33M5G |
| Crystal | 40 MHz |
| RGB LED | WS2812B-0807 |
| RF Antenna | CA-003 Ceramic Chip Antenna |
| PCB Layers | 2 |
| Passive Package | 0201 |
| Board Size | 18 mm × 23.5 mm |

---

## PCB Preview

### Schematic

<p align="center">
<img src="schematic.png" width="900">
</p>

---

### PCB Layout

<p align="center">
<img src="footprint.png" width="700">
</p>

---

### 3D Front View

<p align="center">
<img src="3d_front.png" width="350">
</p>

---

### 3D Back View

<p align="center">
<img src="3d_back.png" width="350">
</p>

---

## Repository Contents

```
ESP32-S3-Zero
│
├── ESP32_S3-Zero.zip
├── schematic.png
├── footprint.png
├── 3d_front.png
├── 3d_back.png
├── README.md
└── LICENSE
```

---

## Software Used

- KiCad 10.0.3
- Two-layer PCB design
- Custom castellated PCB footprint

---

## Summer Project

This project was developed as part of a **Summer Project** at the **International Institute of Information Technology Bangalore (IIIT Bangalore)** under the guidance of **Dr. Kurian Polachan**.

---

## License

This project is released under the **MIT License**.

See the [LICENSE](LICENSE) file for more details.
