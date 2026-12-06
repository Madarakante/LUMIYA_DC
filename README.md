# LUMIYA DC Light Controller

> A 12 V DC light controller that switches a load on when it detects motion, using an AM312 PIR and a TEMT6000 ambient-light sensor so it only runs when it is dark. Built around an ATtiny202 with a 3.3 V buck converter.

`PROJ-13 · PCB · Embedded · 2026`

**Tags:** `PCB` · `Embedded`

![LUMIYA DC Light Controller](images/lumi-ya-dc-3d.png)

- **Type:** PCB design
- **Board:** Circular, ≈40.5 mm
- **MCU:** ATtiny202-SS
- **Tool:** KiCad 10
- **Status:** Designed

## What it is

A small circular board that controls a 12 V DC load. The PIR detects motion, the TEMT6000 measures ambient light, and the ATtiny202 decides when to switch the output MOSFETs. Two trimpots set the hold time and the light threshold.

> // this is the DC version; the AC version is a separate board.

## The circuit

Power comes in on a 3-pin terminal block and is stepped down from 12 V to 3.3 V by the AP63203WU buck converter. The ATtiny202 reads the PIR and light sensor, then drives a pair of A03400A MOSFETs as a low-side switch for the load. A UPDI header is there for programming.

![KiCad schematic of the LUMIYA DC light controller](images/lumi-ya-dc-schematic.png)

*FIG 1: KiCad schematic. ATtiny202, AP63203WU buck, PIR, light sensor, and MOSFET output.*

## The board

The PCB is a 40.5 mm circle with the PIR and light sensor grouped together, the terminal block on one edge, and the buck converter and MOSFETs around the centre.

![KiCad PCB layout of the LUMIYA DC light controller](images/lumi-ya-dc-pcb.png)

*FIG 2: PCB layout. Circular 2-layer board.*

![3D render of the LUMIYA DC light controller](images/lumi-ya-dc-3d.png)

*FIG 3: 3D render.*

## The files

The KiCad project is on GitHub. Open it in KiCad 10 to view the schematic, board, or 3D model.

## Specifications

**Board**
- **Shape:** Circular
- **Diameter:** ≈ 40.5 mm
- **Layers:** 2
- **CAD:** KiCad 10

**Circuit**
- **MCU:** ATtiny202-SS
- **Power:** AP63203WU
- **PIR:** AM312
- **Light:** TEMT6000X01
- **Output:** 2× A03400A

**Power & control**
- **Input:** 12 V DC
- **Rail:** 3.3 V
- **Adjust:** TIME / LUX

**Related**
- [DC enclosure](https://github.com/Madarakante/lumiya-dc-case)
- [LUMIYA AC version](https://github.com/Madarakante/LUMIYA_AC)

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `LUMIYA_DC.kicad_pcb` | PCB layout |
| `LUMIYA_DC.kicad_prl` | Local editor settings |
| `LUMIYA_DC.kicad_pro` | KiCad project |
| `LUMIYA_DC.kicad_sch` | Schematic |
| `README.md` | This file |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
