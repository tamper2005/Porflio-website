# Kritagya Tripathi — portfolio

**Hardware design · Verification · Embedded**

Third-year Electrical & Electronics Engineering undergraduate at Manipal Institute of Technology, targeting digital design and verification, with hands-on time on Verilog RTL, FPGAs and a 529 V Formula Student race car.

**Live site:** https://tamper2005.github.io/Porflio-website/
&nbsp;·&nbsp; Open to internships
&nbsp;·&nbsp; Gurugram, India

> The site has demos you can play with: balance a battery pack, drive a 16-bit ALU, watch Newton–Raphson cancel inverter harmonics, and run a testbench of race-team results.

---

## Pick your path

Every heading below opens when you click it.

<details>
<summary><b>🔋 "I care about batteries and power"</b></summary>
<br>

Start with the **[529 V accumulator management system](#what-i-build)**, then the **[SHE-PWM inverter](#what-i-build)**.

</details>

<details>
<summary><b>🧠 "Show me digital design"</b></summary>
<br>

Go to the **[16-bit ALU and Sky130 adder study](#what-i-build)** and the **[FPGA parking system](#what-i-build)**, then the **[digital flow](#how-i-build-it)**. FIFO analysis and UART projects are in progress.

</details>

<details>
<summary><b>✅ "I'm hiring for verification"</b></summary>
<br>

The ALU is verified with a self-checking SystemVerilog testbench against a reference model. On the race car, the AMS was validated with a cell-voltage and thermistor simulator, a Python test suite and CAN logging. See **[What I build](#what-i-build)** and **[Formula Manipal](#where-ive-done-it)**.

</details>

<details>
<summary><b>⏱️ "I have 30 seconds"</b></summary>
<br>

- **529 V** Formula Student accumulator, 378 cells monitored
- **200 → 17 mV** max cell deviation after active balancing
- **0** scrutineering non-conformances at FS Switzerland and FS Portugal
- **ISWDP Fellow** (IISc Bangalore, Synopsys & Samsung)

Then try the [quiz](#quick-quiz) or open the [live site](https://tamper2005.github.io/Porflio-website/).

</details>

---

## What I build

<details>
<summary><b>01 · 529 V accumulator management system</b> — Formula Manipal</summary>
<br>

A custom AMS for a **126s3p, 378-cell** accumulator, using daisy-chained **LTC6813-1** monitors over isoSPI to measure every cell's voltage and temperature. Integrating the sensing cut packaging space by **70%**.

| | |
|---|---|
| **Error budget** | Per-cell budget covering ADC modes, filter leakage and 147 µs sampling skew. Skew was the dominant error, so the acquisition firmware was revised for coherent sampling. |
| **Balancing and SoC** | Active balancing took max cell deviation from **200 mV to 17 mV**; an Extended Kalman Filter estimates state of charge. |
| **Protection** | Each board's LTC6813 reads 18 cells and nine NTC thermistors, and the Teensy 4.1 firmware latches a shutdown on any over-temperature or communication fault. A Python serial-to-WebSocket bridge feeds a browser GUI with live readings. |
| **Validation** | A cell-voltage and thermistor simulator, a Python-automated test suite and CAN logging to check AMS–VCU messaging, timeouts and fault handling. |
| **Hardware** | 4-layer HV PCBs designed to Formula Student creepage rules, with trace widths, via sizing and balancing resistors derived from first principles and checked against datasheets and IPC standards |
| **Stack** | Embedded C · Python · LTC6813-1 · isoSPI · CAN · Teensy 4.1 · Altium Designer |
| **Repo** | [tamper2005/Battery-Management-System](https://github.com/tamper2005/Battery-Management-System) |

![3D render of the AMS circuit board](images/bms-pcb.png)

</details>

<details>
<summary><b>02 · 16-bit ALU and Sky130 adder study</b> — Verilog · SystemVerilog · Vivado · Sky130 · in progress</summary>
<br>

A modular 16-bit ALU with arithmetic, logical and shift operations and **zero, carry and overflow** flags, built from a multiplexed datapath and control logic. It's being verified with a **self-checking SystemVerilog testbench**, using directed and randomized stimulus, against a reference model.

Next, it grows into a **comparative study**: different adder architectures taken to layout on the SkyWater **Sky130** PDK, compared for layout and power efficiency.

</details>

<details>
<summary><b>03 · FPGA-based parking management system</b> — Verilog · Vivado · Nexys FPGA</summary>
<br>

FSM-based password access control and real-time occupancy tracking from IR sensors on a **Nexys FPGA**, shown on a multiplexed seven-segment display. Verified in simulation before on-board testing.

</details>

<details>
<summary><b>04 · SHE-PWM three-phase inverter</b> — Python · MATLAB · Newton–Raphson · FFT</summary>
<br>

Solved **five switching angles** by Newton–Raphson to null the 5th to 13th harmonics, then verified **20 dB suppression** by FFT, with about **10× fewer switching events** than SPWM.

</details>

<details>
<summary><b>05 · FIFO analysis</b> — in progress</summary>
<br>

Write-up coming soon.

</details>

<details>
<summary><b>06 · UART</b> — in progress</summary>
<br>

Write-up coming soon.

</details>

---

## How I build it

### Boards and firmware

```mermaid
flowchart LR
    A["Spec and FMEA"] --> B["Simulate<br/>LTspice · MATLAB / Simulink"]
    B --> C["Schematic and PCB<br/>Altium Designer"]
    C --> D["Bring-up<br/>oscilloscope · logic analyser"]
    D --> E["Firmware<br/>C · Embedded C"]
    E --> F["Automated tests<br/>Python · CAN logging"]
    F --> G{"All passing?"}
    G -- "not yet" --> B
    G -- "yes" --> H["Ship to the car"]
```

### Digital design

```mermaid
flowchart LR
    R["RTL<br/>Verilog"] --> T["Self-checking testbench<br/>SystemVerilog"]
    T --> S["Simulate<br/>directed + randomized stimulus"]
    S --> C{"Matches the reference model?"}
    C -- "no" --> R
    C -- "yes" --> F["FPGA<br/>Vivado · Nexys"]
```

### Toolkit

| Digital design & verification | Programming & automation | Embedded & interfaces | Hardware & tools |
|---|---|---|---|
| Verilog | C, Embedded C | STM32 | Altium Designer |
| SystemVerilog testbenches | Python | ESP32 | LTspice |
| RTL design, FSMs | MATLAB | Teensy 4.1 | MATLAB / Simulink |
| Digital logic | Git | SPI / isoSPI | Synopsys TCAD |
| Simulation | | I²C, UART | Oscilloscope |
| FPGA (Vivado) | | CAN | Logic analyser |

---

## Where I've done it

<details open>
<summary><b>Formula Manipal</b> — Electronics & Controls Engineer · Cost & Manufacturing Lead · 2024–2026</summary>
<br>

- Integrated the HV and LV electrical architecture across five subsystems
- Wrote the system specification (Electrical System Form) and FMEA for the tractive system, AMS, IMD and shutdown circuit, and ran system tests and internal audits to debug hardware faults before competition
- As Cost & Manufacturing Lead, prepared a 25-page BOM and Costed Carbonized BOM for the tractive system

Team results I contributed to:

```text
$ run formula_manipal_tb
[PASS] Electrical and accumulator scrutineering, FS Switzerland and FS Portugal: zero non-conformances
[PASS] First successful international technical inspection by an Indian FS team in seven years
[PASS] Acceleration and Skid Pad wins at FS Portugal, the first event wins by an Indian FS team
[PASS] Cost & Manufacturing: 4th at FS Portugal, 11th at FS Switzerland
4 passed, 0 failed
```

</details>

### Education

**B.Tech, Electrical & Electronics Engineering**, Manipal Institute of Technology, Aug 2024 – May 2028.
Coursework: Digital & Analog IC Design, Verilog HDL, Digital Electronics, Embedded Hardware, Analog Electronics.

**ISWDP Fellow**, India Semiconductor Workforce Development Program (IISc Bangalore, Synopsys & Samsung): merit-selected training in device physics, TCAD simulation and IC manufacturing.

---

## Quick quiz

Guess, then click to check.

<details>
<summary><b>Which project took cell deviation from 200 mV down to 17 mV?</b></summary>
<br>

**The 529 V accumulator management system**, with active balancing.

</details>

<details>
<summary><b>What turned out to be the biggest measurement error in that AMS?</b></summary>
<br>

**A 147 µs sampling skew** between cells. The fix was revising the acquisition firmware for coherent sampling.

</details>

<details>
<summary><b>How many switching angles does the inverter solve for, and why?</b></summary>
<br>

**Five.** One sets the fundamental and four cancel the 5th, 7th, 11th and 13th harmonics, all found by Newton–Raphson.

</details>

<details>
<summary><b>Which project counts cars with IR sensors?</b></summary>
<br>

**The FPGA parking management system** on a Nexys board, with a seven-segment display showing occupancy.

</details>

---

## About this repo

The whole site is one file, [`index.html`](index.html), with plain HTML, CSS and JavaScript and no build step. The demos (cell balancing, the ALU, the SPWM vs SHE spectrum and the testbench) are small scripts at the bottom of that file. Images live in [`images/`](images).

**To update the site:** edit `index.html`, then commit and push to `main`. GitHub Pages redeploys within a minute or two.

```bash
git add index.html
git commit -m "Update portfolio"
git push
```

## Get in touch

- **LinkedIn:** https://www.linkedin.com/in/kritagya-tripathi-b530a5212/
- **GitHub:** https://github.com/tamper2005
- **Email and résumé:** on the [live site](https://tamper2005.github.io/Porflio-website/#contact)
