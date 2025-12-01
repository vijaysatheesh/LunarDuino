# LunarDuino — DIY Single-Layer Arduino-Compatible Board

A workshop-friendly, minimalistic **ATmega328P** development board designed for **single-layer PCB fabrication**.

<img width="232" height="253" alt="PCB_PCB1_2025-12-01" src="https://github.com/user-attachments/assets/0e0dbcd4-9f74-4da7-8c6d-676acb77c7a9" />
<img width="2160" height="2192" alt="3D_PCB1_2025-12-01" src="https://github.com/user-attachments/assets/4481d60d-8845-4807-a3b2-a00d2a3d762b" />

---

## Introduction

**LunarDuino** is a compact, open-source, Arduino-compatible board built for:

- College workshops  
- Hobbyists & makers  
- Embedded systems learning  
- Low-cost DIY prototyping

It uses the **ATmega328P-PN** microcontroller with a **16 MHz external crystal**, replicating the core architecture of an Arduino Uno while staying simpler, cheaper, and easier to fabricate.

### Key Highlights

- Full digital & analog headers  
- Polarity-protected power input  
- Reset circuitry  
- Onboard indicators  
- Entire board on **single-layer copper**  
- Beginner-friendly silkscreen

---

## Board Preview & Dimensions

Based on the PCB layout:

| Parameter       | Value         |
|-----------------|---------------|
| Width           | **6.3 cm**    |
| Height          | **7.5 cm**    |
| Mounting Holes  | 4 (rounded)   |
| Layers          | **1 copper layer** |

Silkscreen includes:

- POWER, RESET  
- Analog & Digital labels  
- LED_BUILTIN  
- LunarDuino logo  
- Full pin numbering  

---

## Features

### 3.1 Hardware Features
- ATmega328P-PN microcontroller  
- 16 MHz crystal oscillator  
- Reset switch with 10 kΩ pull-up  
- 1N5819 Schottky polarity protection  
- Power LED + built-in LED  
- Full analog (A0–A5) and digital (D0–D13) headers  
- RTS auto-reset pad  
- Beginner-friendly silkscreen  

### 3.2 PCB Features
- Single-layer routing  
- Wide track spacing  
- Large copper areas  
- Simple trace flow  
- Decoupling pads  
- Fully through-hole components  

---

## System Architecture

+5V Input
├── 1N5819 Schottky (polarity protection)
└── Power Distribution → MCU, LEDs, Headers
├── Reset Circuit (Switch + 10K Pull-up)
├── 16 MHz Crystal Oscillator
├── Digital Header (D0–D13)
└── Analog Header (A0–A5)

---

## Hardware Subsystems

### 5.1 Power Section
- Reverse polarity protection (1N5819)  
- Requires **regulated 5 V input**  
- POWER (+/–) clearly marked  
- Power indicator LED + 1 kΩ resistor  

⚠️ **No onboard voltage regulator.**

---

### 5.2 Clock Circuit
- 16 MHz crystal (X1)  
- 22 pF capacitors (C1, C2)  
- Short traces for stability  

---

### 5.3 Reset Circuit
- Tactile switch (SW1)  
- 10 kΩ pull-up resistor  
- RTS pad for auto-reset  
- RESET label on silkscreen  

---

### 5.4 Indicator LEDs
- Power LED  
- LED_BUILTIN (PB5 / D13)  

---

### 5.5 Breakout Headers

#### Digital Header (U5)

0 (RX) 1 (TX) 2 3 4 5 6 7 8 9 10 11 12 13

#### Analog Header (U6)

0 1 2 3 4 5

---

## Pin Mapping (Arduino-Compatible)

| Arduino Pin | MCU Pin | Notes |
|-------------|---------|--------|
| D0 | PD0 | RX |
| D1 | PD1 | TX |
| D2 | PD2 | INT0 |
| D3 | PD3 | PWM |
| D4 | PD4 | GPIO |
| D5 | PD5 | PWM |
| D6 | PD6 | PWM |
| D7 | PD7 | GPIO |
| D8 | PB0 | GPIO |
| D9 | PB1 | PWM |
| D10 | PB2 | SS |
| D11 | PB3 | MOSI |
| D12 | PB4 | MISO |
| D13 | PB5 | SCK / LED_BUILTIN |
| A0–A5 | PC0–PC5 | Analog Inputs |

---

## Programming the LunarDuino

### Method 1: Arduino as ISP

1. Connect Arduino → LunarDuino ISP pins  
2. In the Arduino IDE:  

Tools → Board: Arduino Uno
Tools → Programmer: Arduino as ISP
Tools → Burn Bootloader

---

### Method 2: USB-to-TTL (CP2102 / CH340)

| USB-TTL Pin | LunarDuino Pin |
|-------------|----------------|
| 5V | VCC |
| GND | GND |
| TX | RX (D0) |
| RX | TX (D1) |
| DTR/RTS | RESET (optional) |

If auto-reset is absent → press RESET while uploading.

---

## PCB Manufacturing Notes

### 8.1 Recommended Specs
- 1-layer PCB  
- Trace width: **≥ 20 mil**  
- Clearance: **≥ 16 mil**  
- Copper weight: 1 oz  
- Drill size: 0.8–1 mm  

---

### 8.2 Etching Guidelines
- Tracks suitable for toner-transfer  
- Straight routing improves reliability  
- Ground fill adds stability  

---

### 8.3 Component Placement
Silkscreen labels include:

- ATMEGA328P  
- LED_BUILTIN  
- 16 MHz crystal  
- Reset switch  
- Power terminals  
- Headers  

---

## Bill of Materials (BOM)

| Qty | Component | Value / Part |
|-----|-----------|--------------|
| 1 | ATmega328P-PN | U1 |
| 1 | 16 MHz crystal | X1 |
| 2 | 22 pF capacitors | C1, C2 |
| 1 | Tactile switch (6×6) | SW1 |
| 1 | 10 kΩ resistor | Reset pull-up |
| 2 | 1 kΩ resistors | LED resistors |
| 2 | LEDs (Red/Blue) | U4, U8 |
| 1 | 1N5819 Schottky diode | D1 |
| 1 | CP2102 / CH340 module | External |
| — | Male pin headers | U5, U6 |

---

## Applications
- Basic microcontroller learning  
- College labs & workshops  
- Robotics  
- DIY automation  
- Sensor interfacing  
- Compact embedded prototypes  

---

## Credits & License

This project is part of the **LunarCad / LunarDuino** educational hardware initiative.

You are free to:

- Modify  
- Fabricate  
- Use in workshops  
- Distribute  

---

## Downloads

- **Schematic:** `SCH_Schematic1_2025-12-01.pdf`  
- **PCB Layout:** `PCB_PCB1_2025-12-01.pdf`
