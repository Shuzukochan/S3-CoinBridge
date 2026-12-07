<h1 align="center">S3-CoinBridge</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> · <b>English</b>
</p>

<p align="center">
  Carrier board for the <b>ESP32-S3 DevKitC-1</b> that reads pulses from a <b>JY-133A</b> coin acceptor through an optocoupler and supplies 12 V to the acceptor — built for a photobooth cabinet.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/MCU-ESP32--S3%20DevKitC--1-E7352C?logo=espressif&logoColor=white" alt="ESP32-S3">
  <img src="https://img.shields.io/badge/PCB-2%20layers%20%C2%B7%2070%20%C3%97%2062%20mm-2E7D32" alt="2 layers, 70 x 62 mm">
  <img src="https://img.shields.io/badge/ERC%20%2F%20DRC-0%20errors-brightgreen" alt="ERC/DRC 0">
  <img src="https://img.shields.io/badge/Revision-v2.1-orange" alt="v2.1">
</p>

<p align="center">
  <img src="docs/S3-CoinBridge-front.png" width="85%" alt="S3-CoinBridge – 3D render">
</p>

---

## Table of contents

- [Overview](#overview)
- [Specifications](#specifications)
- [How it works](#how-it-works)
- [Wiring](#wiring)
- [Reading pulses on the ESP32-S3](#reading-pulses-on-the-esp32-s3)
- [Images](#images)
- [Bill of materials](#bill-of-materials)
- [Ordering the PCB](#ordering-the-pcb)
- [Opening the project](#opening-the-project)
- [Project structure](#project-structure)

## Overview

The **JY-133A** coin acceptor runs on 12 V and signals every valid coin with an **open-collector pulse to GND**. The ESP32-S3 only tolerates 3.3 V, so **S3-CoinBridge** sits in between:

- supplies **12 V** from the cabinet power supply to the JY-133A (with reverse-polarity protection and filtering),
- converts the 12 V pulse to 3.3 V with a **PC817 optocoupler**, fully isolating the ESP32 side from the 12 V side,
- has a **power LED** and a **LED that blinks on every coin pulse** for quick checks during installation.

The ESP32-S3 kit plugs straight into two female header rows and is powered from the **USB** connection to the computer (Mac mini); the board does not power the kit.

## Specifications

| Parameter | Value |
|---|---|
| Size | 70 × 62 mm, 4 × M3 holes |
| PCB | 2 layers, 1.6 mm, 1 oz copper, solid GND pour on the bottom |
| Supply | 12 V DC (5.08 mm screw terminal) |
| Reverse protection | SS34 Schottky diode (3 A) |
| 12 V filtering | 220 µF + 100 nF |
| Signal isolation | PC817 (DIP-4) |
| Output to ESP32 | **GPIO5**, active low, 10 kΩ pull-up to 3V3 |
| Design checks | ERC 0 · DRC 0 · 0 unconnected pads |

## How it works

```mermaid
flowchart LR
    PSU[12 V supply] -->|J1| D1[SS34] --> V12((+12V))
    V12 --> C[C1 220 µF + C2 100 nF]
    V12 -->|J2 pin 1| JY[JY-133A]
    V12 --> R2[R2 1 kΩ] --> L2[LED2 COIN] --> OPT[PC817<br/>LED]
    OPT -->|J2 pin 2: COIN| JY
    OPT -. optical isolation .-> TR[PC817<br/>transistor]
    TR -->|pulls low| G5[GPIO5]
    V33((Kit 3V3)) --> R3[R3 10 kΩ] --> G5
    G5 --> C3[C3 100 nF → GND]
```

1. **No coin:** the JY-133A COIN output is open → no current through the PC817 LED → transistor off → **GPIO5 = HIGH** (pulled up by R3).
2. **Valid coin:** the JY-133A pulls COIN to GND → current flows from +12 V through R2, LED2 and the PC817 LED → transistor on → **GPIO5 = LOW** and LED2 (green) blinks.
3. **C3 100 nF** with R3 forms an RC filter (~1 ms) that rejects noise on long wires.

Optocoupler LED current during a pulse ≈ (12 V − 2.0 V − 1.2 V) / 1 kΩ ≈ **9 mA**, well within the PC817 rating. LED1 (red) shows power through R1 2.2 kΩ (~4.5 mA).

## Wiring

### J1 — 12 V supply (5.08 mm terminal, left edge)

| Pin | Signal | Connect to |
|:---:|---|---|
| 1 `(+)` | +12 V | `+V` of the power supply |
| 2 `(−)` | GND | `COM` / `−V` of the power supply |

### J2 — JY-133A coin acceptor (XH 4-pin)

| Pin | Signal | Notes |
|:---:|---|---|
| 1 | +12 V | Acceptor supply |
| 2 | COIN | Open-collector pulse output of the JY-133A |
| 3 | GND | Ground |
| 4 | NC | Not used |

> [!WARNING]
> JY-133A cable colours vary between batches. Check the pin labels on the acceptor before plugging in — don't rely on wire colours.

### ESP32-S3 kit (J3 / J4)

| Header pin | Signal |
|---|---|
| J3 pin 1 | 3V3 (feeds the pull-up) |
| **J3 pin 5** | **GPIO5 — coin pulse** |
| J4 pins 1, 21, 22 | GND |

The kit's **USB** port faces the top edge; connect it to the Mac mini.

## Reading pulses on the ESP32-S3

Arduino example counting coins with a falling-edge interrupt:

```cpp
constexpr int COIN_GPIO = 5;
volatile uint32_t coinCount = 0;
volatile uint32_t lastPulseMs = 0;

void IRAM_ATTR onCoin() {
  uint32_t now = millis();
  if (now - lastPulseMs > 20) {   // ignore glitches shorter than 20 ms
    coinCount++;
    lastPulseMs = now;
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(COIN_GPIO, INPUT);      // the board already has a 10 kΩ pull-up
  attachInterrupt(digitalPinToInterrupt(COIN_GPIO), onCoin, FALLING);
}

void loop() {
  static uint32_t shown = 0;
  if (coinCount != shown) {
    shown = coinCount;
    Serial.printf("COIN %u\n", shown);
  }
}
```

> One coin may produce several pulses depending on how the JY-133A is programmed (pulses per denomination). Adjust the value calculation in your firmware accordingly.

## Images

| Top | Bottom |
|:---:|:---:|
| <img src="docs/S3-CoinBridge-top.png" width="400" alt="Top"> | <img src="docs/S3-CoinBridge-bottom.png" width="400" alt="Bottom"> |

Schematic: [`S3-CoinBridge-Schematic.pdf`](S3-CoinBridge-Schematic.pdf)

## Bill of materials

| Ref | Value | Footprint | Function |
|---|---|---|---|
| U1 | PC817 | DIP-4 | Coin signal isolation |
| D1 | SS34 (3 A / 40 V) | SMA | Reverse-polarity protection |
| C1 | 220 µF / 25 V | Radial Ø8 mm | 12 V bulk filtering |
| C2, C3 | 100 nF | 0805 | Supply decoupling / GPIO5 filter |
| R1 | 2.2 kΩ | 0805 | Power LED current limit |
| R2 | 1 kΩ | 0805 | COIN LED + optocoupler current limit |
| R3 | 10 kΩ | 0805 | GPIO5 pull-up to 3V3 |
| LED1 | Red | 0805 | 12 V power indicator |
| LED2 | Green | 0805 | Coin pulse indicator |
| J1 | KF301-2P 5.08 mm | Screw terminal | 12 V input |
| J2 | XH 4-pin | XH vertical | JY-133A cable |
| J3, J4 | 1×22 female header, 2.54 mm | THT | ESP32-S3 kit |
| H1–H4 | M3 hole | — | Mounting standoffs |

Detailed BOM with suppliers and reference prices (Vietnamese): [`BOM.md`](BOM.md) · [`BOM.csv`](BOM.csv)

## Ordering the PCB

Manufacturing files: [`S3-CoinBridge-Gerbers.zip`](S3-CoinBridge-Gerbers.zip) (RS-274X Gerbers + drill file, with `.gko` board outline).

| Option | Value |
|---|---|
| Layers / size | 2 layers, 70 × 62 mm |
| Thickness / copper | 1.6 mm, 1 oz |
| Surface finish | HASL (leaded or lead-free) / ENIG |
| Solder mask colour | Any |

## Opening the project

Requires **KiCad 10**. The symbol library (`S3-CoinBridge.kicad_sym`) and footprint library (`S3-CoinBridge.pretty/`) are included, so just:

```bash
git clone https://github.com/Shuzukochan/S3-CoinBridge.git
```

and open `S3-CoinBridge.kicad_pro`.

## Project structure

```text
S3-CoinBridge/
├── S3-CoinBridge.kicad_pro / _sch / _pcb   # KiCad project
├── S3-CoinBridge.kicad_sym                 # Symbol library
├── S3-CoinBridge.pretty/                   # Footprint library (incl. logo)
├── S3-CoinBridge-Schematic.pdf             # Schematic
├── Gerbers/, S3-CoinBridge-Gerbers.zip     # Manufacturing files
├── BOM.md, BOM.csv                         # Bill of materials with suppliers
├── docs/                                   # 3D renders
├── drc_report.txt, erc_report.txt          # Design check reports
└── LICENSE
```

## License

Released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) · © 2026 Shuzukochan
