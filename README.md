<img width="942" height="596" alt="image" src="https://github.com/user-attachments/assets/cd115462-894c-4071-b497-7f54e4d7b623" /># 🏢 3-Floor Elevator Controller — Digital Logic Design

> A fully digital 3-floor elevator controller designed using combinational & sequential logic with 74HC-series TTL ICs. No microcontroller. No software. Pure hardware logic.



![Proteus Simulation](./assets/circuit_diagram.png)

---

## 📌 Overview

This project implements a complete elevator control system for a 3-floor building using only digital logic gates, flip-flops, and a counter IC. The system handles floor detection, direction control, arrival detection, and timed door management — all in hardware.

Designed and simulated in **Proteus 8 Professional**, then built and tested on a **physical breadboard**.

---

## ⚙️ Features

- ✅ 2-bit floor position encoding using **74HC193** Up/Down Counter
- ✅ Automatic direction selection — GO_UP / GO_DOWN
- ✅ Arrival detection with motion stop
- ✅ Timed door open/close using **NE555** monostable timer
- ✅ Manual door close override button
- ✅ Full Proteus simulation with labeled signal buses
- ✅ Hardware verified on breadboard

---

## 🔢 Boolean Logic

### Floor Detection
```
AT_GF = CF1' · CF0'
AT_F1 = CF1' · CF0
AT_F2 = CF1  · CF0'
```

### Arrival Detection
```
ARRIVED = (AT_GF · Q0) + (AT_F1 · Q1) + (AT_F2 · Q2)
```

### Direction Control
```
GO_UP   = REQ_ABOVE · ARRIVED'
GO_DOWN = REQ_BELOW · ARRIVED'
MOVING  = GO_UP + GO_DOWN
```

### Door Control
```
DOOR_OPEN  = TIMER_OUT · CLOSE_BTN'
DOOR_CLOSE = TIMER_OUT' + CLOSE_BTN
```

---

## 🧰 Components Used

| Component | Part Number | Qty |
|---|---|---|
| Up/Down Counter | 74HC193 | 1 |
| NAND Gates | 74HC00 | 2 |
| AND Gates | 74HC08 | 2 |
| OR Gates | 74HC32 | 2 |
| Hex Inverter | 74HC04 | 1 |
| D Flip-Flop | 74HC74 | 3 |
| Timer IC | NE555 | 1 |
| Push Buttons | Normally Open | 5 |
| LEDs (Red/Green) | 5mm | 4 |
| Resistors | 220Ω, 1kΩ, 10kΩ | Assorted |
| Capacitors | 10µF, 100nF | Assorted |
| Power Supply | 5V DC Regulated | 1 |

---

## 📁 Repository Structure

```
3-floor-elevator-controller/
│
├── assets/
│   ├── circuit_diagram.png       # Proteus schematic screenshot
│   └── hardware_photos/          # Breadboard implementation photos
│
├── simulation/
│   └── elevator_controller.pdsprj  # Proteus 8 project file
│
├── report/
│   └── DLD_Elevator_Controller_Report.docx
│
└── README.md
```

---

**Test cases verified in simulation:**

| Scenario | Result |
|---|---|
| GF → Floor 2 | GO_UP asserts, counter 00→10, ARRIVED |
| Floor 2 → GF | GO_DOWN asserts, counter 10→00, ARRIVED |
| Call at current floor | No motion, door opens directly |
| Door close override | DOOR_CLOSE asserts instantly |
| Idle (no request) | MOVING = 0, stationary |

---

## 👥 Team

| Name | Roll No | Role |
|  --- |    ---  |  --- |
| Member Name 1 | BSEE-22-XXX | Circuit design & simulation |
| Member Name 2 | BSEE-22-XXX | Hardware implementation & testing |
| Member Name 3 | BSEE-22-XXX | Documentation & report writing |

---

## 🏫 Course Info

- **Course:** Digital Logic Design (DLD)
- **University:** FAST National University of Computer and Emerging Sciences — Islamabad
- **Semester:** Spring 2026
- **Instructor:** [Dr. Amer Hafeez]

---

## 📚 References

- M. Morris Mano — *Digital Design*, 5th Ed.
- [74HC193 Datasheet — NXP Semiconductors](https://www.nxp.com)
- [NE555 Timer Datasheet — Texas Instruments](https://www.ti.com)
- Proteus 8 Professional — Labcenter Electronics
