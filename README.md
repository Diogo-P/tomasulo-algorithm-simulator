# Tomasulo Algorithm Simulator

A Java desktop simulator of the **Tomasulo Algorithm** for dynamic instruction scheduling and out-of-order execution, featuring a graphical interface and cycle-by-cycle performance metrics.

## Overview

This project models a superscalar-style pipeline with register renaming and speculative/out-of-order execution, eliminating Write-After-Read (WAR) and Write-After-Write (WAW) data hazards while tracking pipeline efficiency through IPC and stall/bubble cycles.

## Architecture Specifications

* **Registers:** 16 architectural registers and 32 physical registers
* **Reorder Buffer (ROB):** 8 slots
* **Reservation Stations (7 total):**
  * 3 for `ADD` / `SUB`
  * 2 for `MUL` / `DIV`
  * 2 for `LOAD` / `STORE`

## Supported Instructions & Latencies

| Instruction(s) | Execution Latency |
| :--- | :---: |
| `ADD`, `ADDI`, `SUB`, `SUBI` | 1 cycle |
| `BEQ` | 2 cycles |
| `MUL`, `MULI`, `DIV`, `DIVI` | 3 cycles |
| `LOAD`, `STORE` | 5 cycles |

## Performance Metrics

* **IPC (Instructions Per Cycle):** Total executed instructions divided by total elapsed cycles.
* **Bubble Cycles:** Idle cycles caused by structural or data hazards in the pipeline.

## Prerequisites

* **Java Development Kit (JDK) 11+** (uses standard Java libraries only).

## How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Diogo-P/tomasulo-algorithm-simulator.git](https://github.com/Diogo-P/tomasulo-algorithm-simulator.git)
   cd tomasulo-algorithm-simulator
   ```

2. **Compile the source code:**
   ```bash
   javac -d bin src/simulador/*.java src/gui/*.java
   ```

3. **Run the simulator:**
   ```bash
   java -cp bin gui.SimuladorMain
   ```
