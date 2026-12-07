# AIO SUMO — 12 V ESP32 Autonomous Sumo Robot Control PCB

![AIO SUMO Cover Banner](assets/banner.png)

An all-in-one **12 V competition sumo robot controller PCB** designed in **EasyEDA Pro** for 1.5 kg autonomous sumo platforms. It integrates an **ESP32 (NodeMCU-32S)** carrier, **two high-current bidirectional motor channels** (4× paralleled `RZ7886` ICs), **five Time-of-Flight (ToF) distance sensor ports** with individual `XSHUT` address-sequencing lines, dual edge/line sensor headers, servo ports, an IR match-start receiver, and an I²C OLED status display.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Dimensions** | 104 mm × 60 mm (with 4 integrated chassis mounting tabs) |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), 41 vias, 4 slots, 1,298 mm routed track length |
| **Routing & Parts** | 39 components (33 Top / 6 Bottom), 28 nets, **0 unrouted** |
| **Controller** | NodeMCU-32S (ESP32 dual-core MCU) |
| **Motor Drive** | 4× RZ7886 DIP-8 drivers (2 paralleled ICs per channel) + 2× P6KE15CA TVS diodes |
| **Power & Protection** | 12 V KF2EDGR-5.08 input, 2× AOD403 TO-252 P-MOSFETs, 2200 µF + 470 µF bulk caps, MP1584EN 5 V buck + AMS1117-3.3 LDO, 30 kΩ/10 kΩ VBAT divider |
| **Sensor & UI Ports** | 5× XH2.54-5P ToF ports (shared I²C + dedicated XSHUT), 2× XH2.54-3P line sensors, 2× XH2.54-3P servos, 0.91" I²C OLED, XL-IRM1838B IR start receiver |
| **Validation Status** | **Built, tested, and competition-proven** |

---

## System Architecture

![AIO SUMO Hardware Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Paralleled High-Current Motor Stages:** Each motor channel parallels two `RZ7886` H-bridge ICs over wide, solder-mask-opened copper pours to boost continuous current handling during high-torque sumo pushing bouts, protected by per-channel `P6KE15CA` bidirectional TVS diodes and a `2200 µF` Rubycon bulk capacitor.
- **Deterministic Multi-ToF Bus Bring-Up:** Five `XH2.54-5P` ports share a single I²C bus while routing individual `XSHUT` lines to ESP32 GPIOs, enabling firmware to bring up and assign unique I²C addresses to five VL53L0X/VL53L1X sensors sequentially at boot.
- **Dual-MOSFET Input Protection & Telemetry:** Dual `AOD403` P-channel MOSFETs provide low-loss reverse-polarity and power-path switching, while an onboard `30 kΩ / 10 kΩ` resistor divider monitors 3S LiPo battery voltage directly on an ESP32 ADC pin.
- **Compact Chassis Integration:** Four perimeter mounting ears and edge-aligned JST/screw terminals simplify mechanical installation and rapid pit maintenance.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of AIO SUMO](aio-sumo-pcb1.png)

### 2D Copper Layout (EasyEDA Pro)
![AIO SUMO 2D PCB Layout](assets/pcb-2d.png)

### Motor Driving Units Schematic (Sheet 3 of 3)
![AIO SUMO Schematic](assets/schematic.png)
