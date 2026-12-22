This is the checklist of the things I have to learn in a shorter term, this checklist was build with AI's help.
# Sequential Logic & Bus Foundations (Week 1 Checklist)

Study and build plan for moving from combinational arithmetic (adders/subtractors) to state, buses, and control for a 4-bit breadboard CPU on the way to RV32I.

## 7-Day Plan

- **Day 1 — SR & Gated D Latches (Level-Sensitive Memory)**
  - Draw NAND/NOR SR latches by hand and verify forbidden states (`0,0` for NAND; `1,1` for NOR).
  - Map how level-sensitive enable lets input glitches pass straight through to `Q`.
- **Day 2 — Flip-Flops & Timing Basics (Edge-Triggered Memory)**
  - Contrast rising-edge D flip-flops and JK toggle behavior.
  - Note setup time, hold time, propagation delay, and async preset/clear vs. synchronous `74HC74` clocking.
- **Day 3 — Switch Debounce & Clock Fundamentals**
  - Observe mechanical contact bounce causing double-clocks on CMOS inputs.
  - Wire a clean single-step debounced pulse and check slow astable clock behavior.
- **Day 4 — Registers (Parallel Load, Hold, Clear)**
  - Build a 1-bit load/hold/clear stage (prefer data/enable gating over raw clock gating).
  - Scale to a 4-bit register (`74HC173` / `74HC174` style) and record its truth table.
- **Day 5 — Tri-State Buffers & Shared Buses**
  - Study High-Z outputs and bus contention from overlapping drivers.
  - Test a transceiver (`74HC245` style: `DIR` and active-low `/OE`) feeding a 4-bit LED bus.
- **Day 6 — Counters (Ripple vs. Synchronous)**
  - Compare ripple propagation delay against synchronous edge updates.
  - Trace parallel load, clear, and count enable for a Program Counter (`74HC161` style).
- **Day 7 — Shift Registers & Repo Logs**
  - Review SIPO/PISO shift registers for serial loading or display drivers.
  - Commit notes with pinouts, truth tables, and CMOS handling reminders (decoupling caps, no floating inputs).

## Pass Check

- Load a 4-bit value into a register.
- Drive a shared bus via tri-state enable without contention.
- Single-step a 4-bit counter with no stray double-counts.

## Things Learnt

- 

