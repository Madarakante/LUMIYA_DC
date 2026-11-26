# LUMIYA DC Light Controller

A 12 V DC light controller that switches a load based on **motion** (PIR) and **ambient light**, designed in **KiCad 10**.

## Files

| File | Description |
| --- | --- |
| `LUMIYA_DC.kicad_pro` | KiCad project |
| `LUMIYA_DC.kicad_sch` | Schematic |
| `LUMIYA_DC.kicad_pcb` | PCB layout |
| `LUMIYA_DC.kicad_prl` | Local project settings |

## Key details

- Circular board, **≈ 40.5 mm** diameter
- **2-layer** PCB
- MCU: **ATtiny202-SS**
- Power: **AP63203WU** buck converter (12 V → 3.3 V)
- Sensors: **AM312** PIR + **TEMT6000X01** ambient light sensor
- Output: **2× A03400A** MOSFET low-side switch
- Adjustments: **TIME** and **LUX** 10 kΩ trimpots
- Input: 12 V DC via 3-pin terminal block

Open the project in KiCad 10 to view or edit it.
