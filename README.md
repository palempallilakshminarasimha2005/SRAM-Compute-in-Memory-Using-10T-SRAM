# SRAM Compute-in-Memory: Comparative Analysis of 6T, 7T, 8T and 10T SRAM Cells

## Project Overview

This project presents a comparative analysis of 6T, 7T, 8T, and 10T SRAM cells for Compute-in-Memory (CiM) applications.

The main objective is to investigate the trade-offs between read stability, power consumption, leakage power, delay, and Power-Delay Product (PDP).

Based on the comparison, a decoupled 10T SRAM cell is selected for implementing a 1-bit in-memory full adder using differential latch-based sense amplifiers and pass-transistor logic (PTL).

The designs are developed and simulated using Cadence Virtuoso and Spectre.

## Objectives

- Design and simulate 6T, 7T, 8T, and 10T SRAM cells.
- Compare Hold Static Noise Margin (HSNM) and Read Static Noise Margin (RSNM).
- Analyze total power and hold-state leakage power.
- Evaluate read delay and Power-Delay Product.
- Design a differential latch-based sense amplifier.
- Implement a 1-bit Compute-in-Memory Full Adder using 10T SRAM.

## Design Architecture

### 1. SRAM Cell Comparison

Four SRAM architectures are investigated:

| SRAM Cell | Architecture |
|---|---|
| 6T SRAM | Conventional SRAM |
| 7T SRAM | Modified SRAM |
| 8T SRAM | Decoupled read-port SRAM |
| 10T SRAM | Differential decoupled read-port SRAM |

The 10T SRAM provides an isolated read path and differential sensing, improving read stability.

### 2. Sense Amplifier

A differential latch-based sense amplifier is implemented to detect small voltage differences between bitlines.

It consists of:
- Precharge and load stage
- Cross-coupled PMOS stage
- Cross-coupled NMOS stage
- Differential input pair
- Sense-enable tail transistor

### 3. In-Memory Full Adder

A 1-bit full adder is implemented using two 10T SRAM cells to store input data A and B.

The circuit uses three processing stages to generate Sum and Carry outputs.

**Boolean Equations:**

Sum = (A XOR B) XOR Cin

Cout = A.B + (A+B).Cin

The implementation uses sense amplifiers and pass-transistor logic instead of a separate conventional ALU.

## Simulation Technology and Tools

| Parameter | Specification |
|---|---|
| Design Tool | Cadence Virtuoso |
| Simulation Tool | Cadence Spectre |
| SRAM Technology | 90 nm CMOS |
| SRAM Supply Voltage | 1.8 V |
| Sense Amplifier | 180 nm CMOS |
| Analysis | DC and Transient |
| Design Type | Transistor-Level |

## Simulation Results

### 1. SRAM Performance Comparison

The following results were obtained from the simulations.

| Parameter | 6T | 7T | 8T | 10T |
|---|---:|---:|---:|---:|
| Average Power (µW) | 147.6 | 82.3 | 146.7 | 190.1 |
| Leakage Power (nW) | 45.0 | N/A | 36.0 | 28.8 |
| Delay (ns) | 536 | 297 | 205 | 98 |
| PDP (pJ) | 79.1 | 24.4 | 30.1 | 18.6 |

### 2. Static Noise Margin Comparison

| Parameter | 6T SRAM | 10T SRAM |
|---|---:|---:|
| Hold SNM | 480 mV | ~500 mV |
| Read SNM | 150 mV | ~500 mV |

**Key Observations:**

- 10T SRAM provides significantly improved read stability.
- Read SNM improves from 150 mV to approximately 500 mV.
- Read delay decreases by approximately 81.7% compared with 6T SRAM.
- Hold-state leakage power decreases by 36%.
- 10T SRAM achieves the lowest PDP among the four architectures.
- The improvement comes at the cost of increased transistor count and total power consumption.

### 3. Sense Amplifier Results

- Sense Enable Time: 38.000 ns
- Output Settling Time: 39.0245 ns
- Sensing Time: 1.0245 ns

### 4. In-Memory Full Adder Results

- Average Power Consumption: 3.696 µW
- Outputs: Sum and Carry
- Verified input combinations include 0+0+0 and 1+1+1.

## Key Achievements

- Designed and compared four SRAM architectures.
- Evaluated stability, power, leakage, delay, and PDP.
- Demonstrated improved read stability using a decoupled 10T SRAM architecture.
- Implemented a differential latch-based sense amplifier.
- Designed a 1-bit in-memory full adder using SRAM-based computation.

## Limitations and Future Scope

- Extend the design to larger SRAM arrays.
- Investigate process, voltage, and temperature variations.
- Explore lower supply voltage operation.
- Optimize transistor count and area.
- Extend the architecture to multi-bit in-memory arithmetic operations.

## Applications

- Compute-in-Memory architectures
- Low-power VLSI systems
- Edge AI accelerators
- SRAM-based processing systems
- Memory-centric computing architectures

## Authors

**Palempalli Lakshmi Narasimha**

**Madisetty Venkata Lalithaditya**

School of Electronics Engineering  
Vellore Institute of Technology, Chennai

## Acknowledgment

We sincerely thank Dr. Latha P, School of Electronics Engineering, VIT Chennai, for her guidance and support during this research work.
