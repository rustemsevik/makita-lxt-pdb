# Makita LXT PDB

Power distribution board for **Makita LXT 18 V** battery packs (5S Li-ion, 15–21 V).
It protects the battery and the loads, precharges large output capacitors (ODrive motor drivers),
and will also carry the on-board DC/DC converters.

> Not affiliated with Makita. "Makita" and "LXT" are trademarks of Makita Corporation and are used here
> only to describe compatibility. Works with 18 V LXT packs only (not 12 V CXT or 40 V XGT).

## Status

| Block | Sheet | Status |
|---|---|---|
| Protection (TPS12120-Q1 high-side switch) | `hardware/sheets/protection.kicad_sch` | Schematic done |
| DC/DC converters | — | Not started |
| PCB layout | `hardware/makita_lxt_pdb.kicad_pcb` | Not started |

## Block diagram

```
 Makita LXT pack        Protection (TPS12120-Q1)                 Outputs
 J1 BAT+ ──VBAT──► [ UVLO ─ precharge (Q103) ─ main FET (Q101) ] ──VOUT──► J3/J4 XT30 (ODrives)
 J2 BAT- ──GND                      │                             └──────► DC/DC converters (planned)
                                    └─ EN_LOADS ──────────────────────────► converter enables (planned)
```

## Protection features

| Feature | Value |
|---|---|
| Undervoltage lockout (UVLO) | on at 16.1 V, off at 14.9 V (~3.0 V/cell) |
| Overcurrent (I²t) | starts at 50 A, trips after 0.23 s at 72 A |
| Short circuit | 80 A, off within 5 µs |
| Overtemperature | ~100 °C at the main FET (NTC) |
| Fault behaviour | latch-off, reset with SW101 off → on |
| Precharge | small FET Q103 charges output caps at ~70 V/s, then Q101 takes over when load > 0.2 A |
| Load enable | EN_LOADS keeps converters off until precharge is done |
| Storage switch | SW101 off = controller shutdown, µA-level battery drain |
| Indicator | green LED on = VOUT present |

Details: [`docs/protection/design_report.pdf`](docs/protection/design_report.pdf) ·
[`system_flowchart.pdf`](docs/protection/system_flowchart.pdf) ·
[`deep_discharge_research.pdf`](docs/protection/deep_discharge_research.pdf)

## Repository layout

```
hardware/                    KiCad 9 project (one board)
  makita_lxt_pdb.kicad_pro
  makita_lxt_pdb.kicad_sch   root sheet: battery in, outputs, block sheets
  makita_lxt_pdb.kicad_pcb
  sheets/                    one schematic per block (protection, converters, ...)
  lib/                       project symbols, footprints, 3D models
docs/                        design reports per block
outputs/                     exported schematic PDF (BOM / gerbers on releases)
datasheets.md                links to part datasheets
```

## Reference designators

Each sheet has its own number range so references never clash:

| Sheet | Range |
|---|---|
| Root (connectors) | 1–99 (J1–J4) |
| Protection | 100–199 (R101, U101, ...) |
| Converter sheets | 200–299, 300–399, ... |

## Opening the project

Open `hardware/makita_lxt_pdb.kicad_pro` with **KiCad 9**. The symbol and footprint libraries are
project-local (`hardware/lib/`), no extra setup needed.
