# 16-to-1 Multiplexer in Verilog HDL

## 📌 Overview

This repository contains the Verilog HDL implementation of a **16-to-1 Multiplexer (MUX)** along with its simulation testbench. The design demonstrates the operation of a combinational logic circuit that selects one of sixteen input signals based on a 4-bit select input.

## 🚀 Features

* Verilog HDL implementation of a 16-to-1 Multiplexer
* Functional simulation using a dedicated testbench
* Clean and modular code structure
* Suitable for learning digital logic design and Verilog programming
* Compatible with Xilinx Vivado and other Verilog simulators

## 📂 Project Structure

```text
├── mux16to1.v        # 16-to-1 Multiplexer design
├── mux16to1_tb.v     # Testbench for simulation
├── README.md         # Project documentation
```

## 🛠️ Technologies Used

* Verilog HDL
* Xilinx Vivado
* Digital Logic Design

## ▶️ Simulation

The testbench applies different values of the select signal (`sel`) and verifies that the output corresponds to the selected input bit.

Example:

| Select (`sel`) | Output   |
| -------------- | -------- |
| `0000`         | `in[0]`  |
| `0001`         | `in[1]`  |
| `0110`         | `in[6]`  |
| `1100`         | `in[12]` |
| `1111`         | `in[15]` |

## 🎯 Learning Outcomes

* Understanding multiplexer functionality
* Implementing combinational circuits in Verilog
* Writing and using Verilog testbenches
* Simulating and verifying digital designs

## 📸 Suggested Additions

You can improve this repository by adding:

* RTL schematic screenshots
* Simulation waveform images
* A brief project report or documentation
* Timing diagrams

## 👨‍💻 Author

**Neeraj Yadav**
*M.Tech (Research), IIT Dharwad*
