# ARINC 429 Transmitter and Receiver using Verilog HDL

## 1. Project Overview

This project focuses on the design and simulation of an ARINC 429 Transmitter and Receiver using Verilog HDL in Xilinx Vivado 2023.1.

ARINC 429 is a digital communication protocol widely used in aircraft avionics systems to exchange information between electronic equipment.

The project demonstrates data transmission and reception through an internal loopback connection.

## 2. Project Objectives

- Design an ARINC 429 transmitter and receiver using Verilog HDL.
- Implement odd parity generation and checking.
- Implement parallel-to-serial and serial-to-parallel data conversion.
- Develop BPRZ encoding and decoding logic models.
- Verify data transmission and reception through simulation.
- Analyze the synthesized RTL design.

## 3. ARINC 429 Protocol

ARINC 429 is a one-way serial communication protocol used in avionics systems.

**Important features:**

- Data word length: 32 bits.
- Communication: One transmitter to one or more receivers.
- Encoding: Bipolar Return-to-Zero (BPRZ).
- Parity: Odd parity.
- Data rates: 12.5 kbps and 100 kbps.
- A 4-bit-time gap is used between consecutive words.

### ARINC 429 Word Format

| Bits | Description |
|---|---|
| 1–8 | Label |
| 9–10 | Source/Destination Identifier (SDI) |
| 11–29 | Data |
| 30–31 | Sign/Status Matrix (SSM) |
| 32 | Parity |

## 4. Project Architecture

The project uses the following functional architecture:

```text
       31-bit Input Data
               |
               v
      Odd Parity Generator
               |
               v
       TX Shift Register
               |
               v
        BPRZ Encoder
               |
               v
       Internal Loopback
               |
               v
        BPRZ Decoder
               |
               v
       RX Shift Register
               |
               v
         Parity Checker
               |
               v
       Received 32-bit Data

 TX Controller and Timing control the transmitter.
 RX Controller manages the receiver operation.
```

## 5. Project Modules

| Module | Description |
|---|---|
| arinc429_top.v | Top-level module connecting transmitter and receiver |
| arinc_parity.v | Generates odd parity |
| arinc_parity_checker.v | Checks received word parity |
| arinc_tx_shift.v | Converts parallel data into serial data |
| arinc_rx_shift.v | Converts serial data into parallel data |
| arinc_bprz_encoder.v | Implements BPRZ encoding logic model |
| arinc_bprz_decoder.v | Implements BPRZ decoding logic model |
| arinc_tx_controller.v | Controls transmitter operation |
| arinc_rx_controller.v | Controls receiver operation |
| arinc_tx_timing.v | Generates bit timing signals |

## 6. Simulation and Verification

The transmitter and receiver were integrated using an internal loopback connection.

The simulation was performed using Xilinx Vivado 2023.1.

**Simulation result:**

- Expected Word: `81234567`
- Received Word: `81234567`
- Result: **PASS – Loopback data matched successfully.**

Individual modules were also tested through simulation.

## 7. Synthesis Results

The design was synthesized using Xilinx Vivado 2023.1.

**Selected FPGA part:** `xc7a35tcpg236-1`

| Resource | Utilization |
|---|---:|
| Slice LUTs | 59 |
| Slice Registers | 108 |
| Bonded IOB | 71 |
| BUFGCTRL | 1 |

These values are from the Vivado synthesis report for this project.

## 8. Tools and Technologies

- Verilog HDL
- Xilinx Vivado 2023.1
- RTL Design
- Functional Simulation
- RTL Synthesis

## 9. Applications of ARINC 429

- Aircraft navigation systems
- Flight management systems
- Air data computers
- Autopilot systems
- Avionics displays

## 10. Project Limitations

- The project was developed and verified using simulation and synthesis only.
- No physical FPGA board testing was performed.
- The BPRZ encoder and decoder are logical simulation models.
- A real ARINC 429 interface requires suitable physical line-driver and receiver hardware.

## 11. Learning Outcomes

Through this project, I gained practical knowledge of:

- Verilog HDL design.
- Digital communication concepts.
- Finite State Machine (FSM) control.
- Shift registers.
- Parity generation and checking.
- Simulation and RTL synthesis using Vivado.

---

**Project Title:** Design and Simulation of ARINC 429 Transmitter and Receiver using Verilog HDL

**Tool:** Xilinx Vivado 2023.1

**Hardware Description Language:** Verilog HDL
