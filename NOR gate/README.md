# 2-Input CMOS NOR Gate — Cadence Virtuoso (gpdk090)

A 2-input CMOS NOR gate designed in Cadence Virtuoso using the gpdk090 (90 nm) PDK.

**Function:** `Vout = (VA + VB)'`

## Circuit

- **Pull-up:** two PMOS transistors in series (Vdd → Vout)
- **Pull-down:** two NMOS transistors in parallel (Vout → Vss)
- **Transistor size:** W = 120 nm, L = 100 nm

| VA | VB | Vout |
|:--:|:--:|:----:|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

## Schematic

![NOR Schematic](NOR-Schematic.png)

## Symbol

![NOR Symbol](NOR-Symbol.png)

## Simulation

Transient simulation with Vdd = 1.2 V and pulse inputs on VA and VB (stop time 80 ns).

![NOR Output](NOR-Output.png)

The output is high only when both inputs are low.

## Layout

![NOR Layout](NOR-Layout.png)

## Tools

- Cadence Virtuoso (Schematic, Symbol, Layout XL)
- ADE L / Spectre
- gpdk090
