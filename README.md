# UART Transmitter RTL Design using Verilog HDL

## Project Overview
Designed and simulated a UART (Universal Asynchronous Receiver Transmitter) transmitter using Verilog-2001.

The design transmits 8-bit parallel data serially using the UART communication protocol.

## Specifications
- Input Clock: 100 MHz
- Baud Rate: 9600
- Data Bits: 8
- Start Bit: 1
- Stop Bit: 1
- Transmission Format: 8N1
- RTL Language: Verilog-2001

## Architecture
The design consists of:
- Finite State Machine (FSM)
- Baud Rate Counter
- 8-bit Shift Register
- TX Output Logic

## Design and Verification
- Developed synthesizable RTL code.
- Created a Verilog testbench.
- Performed behavioral simulation.
- Observed serial transmission through waveform analysis.
- Performed RTL synthesis using Xilinx Vivado.

## Synthesis Results
- LUT Utilization: 0.28%
- Register Utilization: 0.18%
- I/O Ports: 14
- Nets: 121
- Leaf Cells: 52
- Cells: 50

*Utilization values are from the reported Vivado synthesis results and depend on the selected target device.*

## Tools Used
- Verilog HDL
- Xilinx Vivado
- EDA Playground
- Icarus Verilog / EPWave

## Project Files
- RTL source code
- Testbench
- Architecture diagram
- Simulation waveform
- Synthesis schematic
- Utilization report

## Learning Outcomes
Gained practical experience in FSM-based RTL design, serial communication, testbench development, waveform analysis, and RTL synthesis.
