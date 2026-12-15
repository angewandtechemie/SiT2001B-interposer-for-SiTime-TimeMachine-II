# SiT2001B Interposer for SiTime TimeMachine II

[日本語](README.md) | [English](README.en.md)

A DIP14 interposer board for programming **SiT2001B MEMS oscillators (SOT23-5, 5-pin)** with the SiTime TimeMachine II programmer. It carries an SOT-23 ZIF test socket (Akizuki 114131, Wells 499-P44-20 class) and plugs into the DIP socket of the TimeMachine II SOT23-5 socket card.

![board](docs/board_top.png)

## Design summary

- Board: 15.4 × 29.5 mm, 2 layers. Pin-1 notch (r1.0 semicircle) centered on the DIP1 edge. One socket per board (no panelization).
- DIP14 row spacing 7.62 mm, matched to the pinout of the TimeMachine II SOT23-5 socket card (DIP6-adapter compatible).
- Only implemented parts: DIP14 pin header, ZIF socket, and two decoupling capacitors.

## Pin assignment (SiT2001B TOP-VIEW reference)

| DIP14 | Function | SiT2001B pin (SOT23-5) |
|-------|----------|------------------------|
| 1  | OE/ST (this variant is -S1 = ST: frequency programming trigger) | 3 |
| 4  | Dummy pin (unconnected) | — |
| 7  | GND | 1 |
| 8  | OUT | 5 |
| 11 | Dummy pin (unconnected) | — |
| 14 | VDD | 4 |

- SiT2001B pin 2 = NC (left open)
- Decoupling: C1 (0.1 µF) + C2 (4700 pF) in parallel, close to VDD-GND. Solid GND planes on both layers.

## Bill of materials

| Ref | Part | Spec / Source |
|-----|------|---------------|
| U1 | SOT-23 ZIF IC test socket | [Akizuki 114131](https://akizukidenshi.com/catalog/g/g114131/) (Wells 499-P44-20) |
| — | DUT: SiT2001B programming blank | [Akizuki 113512](https://akizukidenshi.com/catalog/g/g113512/) (SiT2001BI-S1) |
| J1 | Thin pin header (0.5 mm square post) | Akizuki 104396 broken to 2-3-2 (the 0.64 mm square-post type does NOT fit the socket — strictly avoid) |
| C1 | Ceramic capacitor 0.1 µF | 3216 (1206) class SMD |
| C2 | Ceramic capacitor 4700 pF | 3216 (1206) class SMD |

## Usage

1. Plug the interposer into the DIP socket of the TimeMachine II SOT23-5 socket card.
2. Open the ZIF lever fully, place the SiT2001B aligned to the contacts, close the lever.
3. Set frequency/voltage in the TimeMachine II software and program.
4. To verify, measure OUT (DIP8) vs GND (DIP7) with a frequency counter.

## Files

- `mks3120_typeB_v114.kicad_pcb` — latest Type-B (ZIF) board, KiCad 10 format
- `mks3120_typeB_v114.kicad_pro` / `.kicad_prl` — project / view settings

## Fabrication notes

- 2 layers, HASL finish.
- The `pth_inside_courtyard` DRC error (J1 PTH inside the socket footprint courtyard) is expected by design due to the interposer stacking structure — exclude the rule.

## Version history

- v100–v102: pin assignment measured and finalized; one-socket-per-board layout
- v113: pin assignment unified to TOP-VIEW reference; fixed the 5-pin-DUT-on-6-contact socket pitfall (OUT routed to ZIF position 6)
- v114: final version (power feed and routing cleanup)
