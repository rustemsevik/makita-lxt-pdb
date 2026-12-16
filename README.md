# Makita LXT PDB

Power distribution board for **Makita LXT 18 V** battery packs (5S Li-ion, 15–21 V).
It protects the battery and the loads, precharges large output capacitors (e.g. motor drivers),
and will also carry the on-board DC/DC converters.

> Not affiliated with Makita. "Makita" and "LXT" are trademarks of Makita Corporation and are used here
> only to describe compatibility. Works with 18 V LXT packs only (not 12 V CXT or 40 V XGT).

## Status

| Block | Sheet | Status |
|---|---|---|
| Protection (TPS12120-Q1 high-side switch) | `hardware/sheets/protection.kicad_sch` | Schematic done |
| 100W USB-C PD output (MPQ4242B) | `hardware/sheets/usb_pd.kicad_sch` | Schematic done |
| 5V 5A buck output (AP64500Q) | `hardware/sheets/5v5a.kicad_sch` | Schematic done |
| 12V 20A buck output (LM25139-Q1) | `hardware/sheets/12v20a.kicad_sch` | Schematic draft |
| PCB layout | `hardware/makita_lxt_pdb.kicad_pcb` | Not started |

## Block diagram

```
 Makita LXT pack        Protection (TPS12120-Q1)                 Outputs
 J1 BAT+ ──VBAT──► [ UVLO ─ precharge (Q103) ─ main FET (Q101) ] ──VOUT──► J3/J4 XT30 (loads)
 J2 BAT- ──GND                      │                             ├──────► 100W USB-C PD (MPQ4242B)
                                    │                             ├──────► 5V 5A buck (AP64500Q) ─► J301 XT30
                                    │                             └──────► 12V 20A buck (LM25139-Q1) ─► J401/J402 XT30
                                    └─ EN_LOADS ──────────────────────────► converter EN pins
```

## Protection features

| Feature | Value |
|---|---|
| Undervoltage lockout (UVLO) | on at 16.1 V, off at 14.9 V (~3.0 V/cell) |
| Overcurrent (I²t) | starts at 50 A, trips after 0.23 s at 72 A |
| Short circuit | 80 A, off within 5 µs |
| Overtemperature | ~100 °C at the main FET (NTC) |
| Fault behaviour | latch-off, reset with SW101 off → on |
| Precharge | small FET Q103 charges output caps at ~45 V/s (~0.5 s to 21 V), then Q101 takes over when load > 0.2 A |
| Load enable | EN_LOADS keeps converters off until precharge is done |
| Storage switch | SW101 off = controller shutdown, µA-level battery drain |
| Indicator | green LED on = VOUT present |

Details: [`docs/protection/design_report.pdf`](docs/protection/design_report.pdf) ·
[`system_flowchart.pdf`](docs/protection/system_flowchart.pdf) ·
[`deep_discharge_research.pdf`](docs/protection/deep_discharge_research.pdf)

## Opening the project

Open `hardware/makita_lxt_pdb.kicad_pro` with **KiCad 10**. The symbol and footprint libraries are
project-local (`hardware/lib/`), no extra setup needed.
