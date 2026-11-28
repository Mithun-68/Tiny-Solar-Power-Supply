# Tiny Solar Power Supply (KiCad 10)

A two-layer PCB for a solar-powered supply with a nominal 3.3 V output.
In daylight, a small solar panel charges a single 1.2 V NiMH cell.
When the panel voltage falls, a boost converter uses the battery to power
a low-current load.

**Project status:** Schematic and PCB layout complete. Hardware untested.

![Top 3D Render of the PCB in KiCad](assets/3D_render_top.png)
<sub><i>Top-side 3D render of the Tiny Solar Power Supply showing component placement and the battery, solar panel, output, and on/off headers.</i></sub>

## Circuit & Hardware Overview

- **Daylight operation.** The solar panel at J4 charges the 1.2 V NiMH cell
  at J2 through Schottky diode D2 (SS14). D2 also blocks reverse current
  from the battery into the panel. When the panel voltage is high enough,
  MOSFET Q1 (2N7002) pulls the regulator’s shutdown pin low, disabling
  boost operation.

- **Low-light operation.** As the panel voltage falls, R4 (1 MΩ) pulls
  Q1’s gate low and Q1 turns off. With J3 closed, R3 (10 kΩ) pulls the
  shutdown pin high, enabling U1 (AP3015AKTR-G1). The converter uses
  L1 (10 µH) and Schottky diode D1 (SS14) to boost the battery voltage
  and supply the load at J1.

- **Output voltage and filtering.** R1 (1 MΩ) and R2 (604 kΩ) set the
  output voltage. With the regulator’s typical 1.23 V feedback reference,
  the calculated output is 3.27 V, giving a nominal 3.3 V design target.
  C1 (4.7 µF) filters the input, C2 (22 µF) filters the output, and
  C3 (10 pF) is connected across R1.

- **Manual control.** Opening the ON/OFF switch at J3 disconnects the
  battery from the boost converter. The panel can still charge the
  battery through D2 while the switch is open.
  
## Schematic and layout

![Schematic showing the solar input, battery, and boost converter](assets/schematic.png)
<sub><i>The solar panel charges a 1.2 V NiMH cell in daylight. When the panel voltage falls, the boost converter turns on and supplies a regulated 3.3 V output.</i></sub>
![Two-layer PCB layout](assets/PCB_layout.png)<br>
<sub><i>PCB layout showing the copper traces connecting the boost converter, inductor, diode, and output capacitor.</i></sub>
![Bottom 3D Render of the PCB](assets/3D_render_bottom.png)
<sub><i>Bottom-side 3D render of the Tiny Solar Power Supply</i></sub>

## Acknowledgements & Course Credit

Clemens Valens designed the original *Tiny Solar Supply* circuit for Elektor’s *Circuit Special 2023*. I captured the schematic and routed the two-layer PCB in KiCad 10 as part of Peter Dalmaris’s *PCB Design with KiCad* course.

## Key Skills Practiced

* Captured the reference schematic and assigned component footprints in KiCad 10.
* Placed the components, configured power net classes, and routed the two-layer PCB.
* Managed project libraries and tracked design revisions with Git and GitHub Desktop.

## Repository Contents

| Path | Contents |
| --- | --- |
| `Libraries/` | Project-specific symbols and footprints |
| `Tiny Solar Power Supply/` | KiCad project, schematic, and board layout |
| `assets/` | Schematic, layout images, and 3D renders |
| `220321-01.pdf` | Elektor reference article, *Tiny Solar Supply* |

## References

- [Original project — Tiny Solar Supply, Elektor Labs](https://www.elektormagazine.com/labs/tiny-solar-supply)
- [AP3015/A boost converter datasheet — Diodes Incorporated](https://www.diodes.com/datasheet/download/AP3015.pdf)
