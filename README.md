# LTSpice Example 1: Simple Resistive Voltage Divider

This repository contains a **complete solution** for the LTSpice voltage divider task.

## Files
- `voltage_divider.asc` — LTSpice schematic (open directly in LTSpice)
- `voltage_divider.cir` — Equivalent SPICE netlist
- `circuit_diagram.png` — Reference diagram (not a substitute for the LTSpice schematic)
- `expected_plot.png` — Expected transient result (0–100 ms)
- `report.pdf` — Short report with theory, steps, and results

## Circuit
- DC source: **10 V**
- Resistors: **R1 = 1 kΩ**, **R2 = 1 kΩ**
- Output node: **between R1 and R2** (labelled `V(N002)` in the netlist)

## How to Run in LTSpice
1. Open `voltage_divider.asc` in LTSpice.
2. Press **Simulate → Run** (or click the running-man icon). If the directive is missing, add a SPICE directive: `*.tran 0 100ms` (without the asterisk).
3. Probe the midpoint node (between R1 and R2). The waveform should be a **flat 5 V** line for the whole 0–100 ms.

> Why 5 V? Because with equal resistors, the divider output is:  
> `Vout = (R2 / (R1 + R2)) * Vin = (1k / (1k + 1k)) * 10 V = 5 V`.

## What to Submit
Upload to GitHub:
- The `.asc` file
- Screenshot of **Schematic window**
- Screenshot of **Simulation plot** showing `V(out) = 5 V` from 0–100 ms
- (Optional) Include `expected_plot.png` for reference.

## Optional: Use the Netlist
You can also run the provided netlist `voltage_divider.cir` in any SPICE-compatible simulator.

---

**Author:** Mahir F. Chowdhury  
**Date:** (auto-generated)
