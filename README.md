# ARINC 429 Transmitter and Receiver using Verilog HDL

## 1. Project Overview

This project focuses on the design and simulation of an ARINC 429 Transmitter and Receiver using Verilog HDL in Xilinx Vivado 2023.1.

ARINC 429 is a digital communication protocol widely used in aircraft avionics systems to exchange information between electronic equipment.

This project demonstrates data transmission and reception through an internal loopback connection.

## 2. Project Objectives

- Design an ARINC 429 transmitter and receiver using Verilog HDL.
- Implement odd parity generation and checking.
- Perform parallel-to-serial and serial-to-parallel data conversion.
- Develop BPRZ encoding and decoding logic models.
- Verify data transmission and reception through simulation.
- Analyze the synthesized RTL design and resource utilization.

## 3. ARINC 429 Protocol

ARINC 429 is a one-way serial communication protocol used in avionics systems.

**Key Features:**
- Data word length: 32 bits.
- Communication: One transmitter to one or more receivers.
- Encoding: Bipolar Return-to-Zero (BPRZ).
- Parity: Odd parity.
- Data rates: 12.5 kbps and 100 kbps.
- A 4-bit-time gap between consecutive words.

### ARINC 429 Word Format

| Bits | Description |
|---|---|
| 1–8 | Label |
| 9–10 | Source/Destination Identifier (SDI) |
| 11–29 | Data |
| 30–31 | Sign/Status Matrix (SSM) |
| 32 | Parity |

## 4. Project Architecture

The design consists of the following functional blocks:

1. 31-bit input data
2. Odd parity generator
3. Transmitter shift register
4. BPRZ encoder
5. Internal loopback connection
6. BPRZ decoder
7. Receiver shift register
8. Parity checker
9. Received 32-bit data

The transmitter controller and timing unit manage transmission, while the receiver controller manages data reception.

## 5. Verilog Modules

| Module | Description |
|---|---|
| arinc429_top.v | Top-level transmitter and receiver |
| arinc_parity.v | Generates odd parity |
| arinc_parity_checker.v | Checks received parity |
| arinc_tx_shift.v | Parallel-to-serial conversion |
| arinc_rx_shift.v | Serial-to-parallel conversion |
| arinc_bprz_encoder.v | BPRZ encoding logic |
| arinc_bprz_decoder.v | BPRZ decoding logic |
| arinc_tx_controller.v | Transmitter control |
| arinc_rx_controller.v | Receiver control |
| arnic_tx_timing.v | Transmitter timing generation |

## 6. Simulation Results

The complete transmitter and receiver design was verified using an internal loopback connection in Xilinx Vivado 2023.1.

**Test Case: Loopback Verification**

- Expected Word: `81234567`
- Received Word: `81234567`
- Result: PASS – ARINC 429 Loopback Success.

The received data matched the expected data successfully.

### Simulation Waveform

![ARINC 429 Simulation Result](01_Simulation_Pass.png)

## 7. RTL Schematic

The RTL schematic shows the interconnection of the transmitter, receiver, parity, encoding, decoding, shift-register and timing modules.

![ARINC 429 RTL Schematic](02_RTL_Schematic.png)

## 8. Synthesis Results

The design was synthesized using Xilinx Vivado 2023.1.

**Selected FPGA Device:** `xc7a35tcpg236-1`

### Resource Utilization

| Resource | Used |
|---|---:|
| Slice LUTs | 59 |
| Slice Registers (FF) | 108 |
| Bonded I/O | 71 |
| BUFGCTRL | 1 |

### Synthesis Device View

![Synthesis Device View](03_Synthesis_Device.png)

### Utilization Report

![Resource Utilization Report](04_Utilization_Report.png)

## 9. Tools and Technologies

- Verilog HDL
- Xilinx Vivado 2023.1
- RTL Design
- Behavioral Simulation
- RTL Synthesis

## 10. Applications

ARINC 429 communication is used in avionics applications such as:

- Aircraft navigation systems
- Flight Management Systems (FMS)
- Air Data Computers
- Autopilot systems
- Avionics displays

## 11. Project Limitations

- The project was developed and verified using simulation and synthesis only.
- No physical FPGA board testing was performed.
- The BPRZ encoder and decoder are logical simulation models.
- A real ARINC 429 interface requires suitable physical line-driver and receiver hardware.

## 12. Learning Outcomes

Through this project, I gained practical knowledge of:

- Verilog HDL design.
- Digital communication concepts.
- Shift registers and FSM-based control.
- Parity generation and checking.
- Serial data transmission and reception.
- Functional simulation and RTL synthesis using Vivado.
- ---

## 13. Project Results

### 1. Simulation Result
The simulation successfully verified ARINC 429 data transmission and reception using an internal loopback connection.

![Simulation Result](01_Simulation_Pass.png)

### 2. RTL Schematic
The RTL schematic shows the internal architecture and interconnection of the transmitter and receiver modules.

![RTL Schematic](02_RTL_Schematic.png)

### 3. FPGA Synthesis Device View
The synthesized design was mapped to the selected FPGA device using Xilinx Vivado 2023.1.

![Synthesis Device](03_Synthesis_Device.png)

### 4. Resource Utilization
The synthesis report shows the FPGA resource utilization.

![Utilization Report](04_Utilization_Report.png)

---

**Project Title:** Design and Simulation of ARINC 429 Transmitter and Receiver using Verilog HDL

**Hardware Description Language:** Verilog HDL

**Development Tool:** Xilinx Vivado 2023.1
