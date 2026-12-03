# MC1496 Balanced Modulator PCB

Single-layer PCB for an MC1496 balanced modulator/demodulator circuit, designed in Altium Designer.

## Circuit & Layout Notes

The circuit uses the standard MC1496 (DIP-14) configuration for DSB-SC and AM modulation. All components are through-hole so the board is easy to etch and solder in the lab.

* **IC:** MC1496 (DIP-14)
* **Layers:** Single-layer (bottom routing with a GND polygon pour)
* **Dimensions:** Under 50 x 50 mm
* **Trace width:** 0.3 mm
* **Connectors:** 5.0 mm pitch screw terminals (KF301)
* **Main components:** 50k trimmer (`POT1`) for carrier null adjustment, 1k gain resistor (`R1`), 6.8k bias resistor (`R2`), 3.9k load resistors (`R10`, `R11`), 51 ohm input resistors (`R5`, `R6`, `R7`), and 1uF electrolytic capacitors (`C1`, `C2`).

## Pinout

| Terminal | Pin | Label | Signal |
| :--- | :---: | :---: | :--- |
| **T1** | 1 | `Vc` | Carrier input |
| **T1** | 2 | `Vs` | Modulating signal input |
| **T2** | 1 | `Vo+` | Non-inverting output |
| **T2** | 2 | `Vo-` | Inverting output |
| **T3** | 1 | `GND` | Ground |
| **T3** | 2 | `VEE` | Negative supply (-8V) |
| **T3** | 3 | `+12V` | Positive supply (+12V) |

## PCB & Schematic

![Isometric 3D View](pic/pcb-3d-iso.png)

| Top View | Bottom View |
| :---: | :---: |
| ![Top 3D View](pic/pcb-3d-top.png) | ![Bottom 3D View](pic/pcb-3d-bottom.png) |

### Schematic

![Schematic](pic/schematic.png)

## Files

* `MC1496 Modulator_Mahdi-Khankishizadeh.PrjPcb`: Altium Designer project file.
* `Sheet1.SchDoc`: Circuit schematic.
* `PCB1.PcbDoc`: Single-layer PCB layout.
* `pic/`: 3D renders and schematic capture.

## Testing

The layout passed electrical DRC checks and is ready for fabrication. After etching and soldering the board in the lab, I will add photos of the assembled PCB and oscilloscope captures of the modulated output waveforms here.

**Amirmahdi Khankishizadeh**  
[LinkedIn](https://www.linkedin.com/in/amir-mahdi-khan-b03610272)