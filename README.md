# Kritagya Tripathi — portfolio

**Electronics · Embedded · VLSI**

Pre-final-year electrical and electronics student at Manipal Institute of Technology, designing the *converter*, the *silicon*, and the firmware that ties them together.

**Live site:** https://tamper2005.github.io/Porflio-website/
&nbsp;·&nbsp; Open to 2027 new-grad roles and internships
&nbsp;·&nbsp; Gurugram, India

---

## Pick your path

Every heading below opens when you click it. Start wherever you like.

<details>
<summary><b>🔋 "I care about power and batteries"</b></summary>
<br>

Go to **[HV EV battery management system](#what-i-build)** and **[Formula Manipal](#where-ive-done-it)**. That's where the 18-series pack, the LTC6813 front end and the power distribution boards live.

</details>

<details>
<summary><b>🧠 "Show me the silicon"</b></summary>
<br>

Go to **[RISC-V core tapeout](#what-i-build)** and the **[silicon flow](#how-i-build-it)**: a 5-stage RV32I pipeline taken from SystemVerilog to GDSII.

</details>

<details>
<summary><b>⚙️ "I'm here for the firmware"</b></summary>
<br>

Go to **[Quadcopter flight controller](#what-i-build)** for bare-metal and RTOS work on STM32, and **[Formula Manipal](#where-ive-done-it)** for real-time VCU firmware on a Teensy 4.1.

</details>

<details>
<summary><b>⏱️ "I have 30 seconds"</b></summary>
<br>

I take hardware from idea to working board: simulate, lay out the PCB, bring it up on the bench, then write the firmware that runs it. I also take digital logic from RTL to a chip layout. Try the [quiz](#quick-quiz), then open the [live site](https://tamper2005.github.io/Porflio-website/).

</details>

---

## What I build

<details>
<summary><b>01 · HV EV battery management system</b> — EV · PCB · Firmware · 2025</summary>
<br>

A ground-up BMS for an **18S lithium-ion pack** of Molicel P50B 21700 high-drain cells (or any Li-ion cell), built for **e-bikes and light EVs**. Hardware, firmware, enclosure and simulation all live in one repo.

| | |
|---|---|
| **What** | Cell monitoring and protection for a high-capacity, high-discharge pack |
| **How** | An **Analog Devices LTC6813** reads all 18 cells. Teensy 4.1 firmware also reads nine NTC thermistors and latches a shutdown on any over-temperature or communication fault. A Python serial-to-WebSocket bridge feeds a browser GUI with live readings. |
| **Why it holds up** | Trace widths, via sizing, balancing resistors, connectors and enclosure dimensions are derived from first principles and checked against datasheets and IPC standards |
| **Stack** | Altium Designer · LTC6813 · Teensy 4.1 · C++ / PlatformIO · Python |
| **Repo** | [tamper2005/Battery-Management-System](https://github.com/tamper2005/Battery-Management-System) |

</details>

<details>
<summary><b>02 · Sub-1 µA wearable ECG front end</b> — Analog · PCB · BLE · 2025</summary>
<br>

A 4-layer analog front-end PCB that captures **single-lead ECG at under one microamp** and streams it over BLE to a companion app.

| | |
|---|---|
| **What** | An ultra-low-power wearable heart monitor front end |
| **How** | Analog front-end design aimed at a **30-day coin-cell battery life**, with BLE streaming |
| **Stack** | Analog design · 4-layer PCB · BLE |

</details>

<details>
<summary><b>03 · RISC-V core tapeout on Sky130</b> — VLSI · SystemVerilog · OpenLANE · 2025</summary>
<br>

A **5-stage in-order RV32I pipeline** written in SystemVerilog and pushed through the OpenLANE flow to **GDSII** on the SkyWater 130 nm open PDK.

| | |
|---|---|
| **What** | A RISC-V CPU core, taken all the way to a chip layout |
| **How** | RTL in SystemVerilog, then OpenLANE from synthesis through place-and-route to GDSII |
| **Stack** | SystemVerilog · OpenLANE · SkyWater 130 nm PDK |

</details>

<details>
<summary><b>04 · Quadcopter flight controller</b> — Embedded · STM32 · FreeRTOS · 2024</summary>
<br>

Bare-metal-to-RTOS firmware on an **STM32F4**, running a complementary-filter sensor-fusion loop at **1 kHz**, with failsafe handling and telemetry over a custom link.

| | |
|---|---|
| **What** | The flight controller that keeps a quadcopter level |
| **How** | Sensor fusion with a complementary filter, a 1 kHz control loop, failsafes, custom telemetry link |
| **Stack** | C · STM32F4 · FreeRTOS |

</details>

---

## How I build it

### Boards and firmware

```mermaid
flowchart LR
    A["Idea and spec"] --> B["Simulate<br/>LTspice · MATLAB"]
    B --> C["Schematic and PCB<br/>Altium · KiCad"]
    C --> D["Bring-up<br/>soldering · scope · logic analyzer"]
    D --> E["Firmware<br/>C/C++ · FreeRTOS · Zephyr"]
    E --> F{"Does it work?"}
    F -- "not yet" --> B
    F -- "yes" --> G["Document and iterate"]
```

### Silicon

```mermaid
flowchart LR
    R["RTL<br/>Verilog · SystemVerilog"] --> S["Simulate and verify"]
    S --> O["Synthesis and place-and-route<br/>OpenLANE"]
    O --> T["Static timing"]
    T --> G["GDSII<br/>Sky130"]
```

### Toolkit

| Hardware | Embedded | VLSI / digital | Tools |
|---|---|---|---|
| Altium Designer | C / C++ | Verilog / SystemVerilog | Python |
| KiCad | FreeRTOS · Zephyr | OpenLANE | Git |
| LTspice | ARM Cortex-M | Cadence Virtuoso | MATLAB |
| Soldering and rework | I²C / SPI / UART | Vivado | Linux |
| DFM and bring-up | Bare-metal drivers | Static timing | Scope / logic analyzer |
| DC-DC converters | | | |

---

## Where I've done it

<details open>
<summary><b>Formula Manipal</b> — Electronics and controls engineer · 2024–2026</summary>
<br>

As **Electrical System Officer** and **Autonomous System Responsible** for Team Formula Manipal:

- Engineered the high-voltage electrical architecture
- Designed custom 4-layer power distribution boards in Altium Designer
- Built an 18-series, LTC6813-based battery management system with integrated thermal telemetry
- Wrote C/C++ VCU firmware on a Teensy 4.1 for real-time sensor plausibility checks and fault handling
- Led technical compliance and electrical safety documentation for competition

</details>

**Education:** B.Tech, Manipal Institute of Technology. Coursework: analog IC design, digital VLSI, embedded systems, signals and systems, power electronics, computer architecture, control systems.

---

## Quick quiz

Guess, then click to check.

<details>
<summary><b>Which project keeps an eye on 18 cells at once?</b></summary>
<br>

**The HV EV BMS.** It monitors an 18S pack through the LTC6813 front end.

</details>

<details>
<summary><b>Which one could run for a month on a coin cell?</b></summary>
<br>

**The wearable ECG front end.** It draws under 1 µA and is designed for 30 days on a coin cell.

</details>

<details>
<summary><b>Which one ends as a GDSII file instead of a circuit board?</b></summary>
<br>

**The RISC-V core.** OpenLANE takes it from SystemVerilog to a Sky130 layout.

</details>

<details>
<summary><b>Which one has to make a decision 1,000 times a second?</b></summary>
<br>

**The quadcopter flight controller.** Its sensor-fusion loop runs at 1 kHz.

</details>

---

## About this repo

The whole site is one file, [`index.html`](index.html), with plain HTML, CSS and JavaScript and no build step. It has light and dark themes and an animated circuit-board background drawn on a canvas.

**To update the site:** edit `index.html`, then commit and push to `main`. GitHub Pages redeploys it within a minute or two.

```bash
git add index.html
git commit -m "Update portfolio"
git push
```

## Get in touch

- **LinkedIn:** https://www.linkedin.com/in/kritagya-tripathi-b530a5212/
- **GitHub:** https://github.com/tamper2005
- **Email and résumé:** on the [live site](https://tamper2005.github.io/Porflio-website/#contact)
