# STM32F103CB development board

A 33 × 32 mm, two-layer board for experimenting with USB, serial communication and I²C on the STM32F103CB. The Micro-USB connector sits opposite the BOOT0 switch, leaving the top and bottom edges free for headers.

![Green board viewed from above](docs/BOARD.png)

## Connections

Read each header from left to right with the USB connector on the right.

| Header | Position | Pins |
| --- | --- | --- |
| J4 · USART1 | Upper left | GND · RX · TX · 3V3 |
| J2 · SWD | Upper right | GND · CLK · IO · 3V3 |
| J3 · I²C2 | Bottom | 3V3 · SCL · SDA · GND |

## Schematic

USB VBUS feeds an AMS1117-3.3 regulator. A ferrite bead separates the analog supply from the digital rail. The MCU uses a 16 MHz crystal with two 10 pF load capacitors.

![Power supply and STM32 schematic](docs/SCHEMATIC.png)

## Placement and routing

The USB data pair runs directly from the MCU to J1 without vias. The crystal sits on the opposite side of the MCU. Signal traces stay on the front so the back layer can serve as a ground plane.

| Initial placement | Routed board |
| --- | --- |
| ![Placement before routing](docs/PLACEMENT.png) | ![Completed copper routing](docs/ROUTING.png) |

## Open the design

Open [PCB_1.kicad_pro](PCB_1.kicad_pro) in KiCad 10. The [schematic](PCB_1.kicad_sch) and [PCB](PCB_1.kicad_pcb) are editable. For the [full 3D view](docs/RENDER.png), supply the optional Würth 629105150521 STEP model at `models/629105150521.stp`. The model is not bundled.

## Design checks

The [KiCad DRC report](docs/DRC.txt) shows zero errors, zero unconnected pads and zero schematic mismatches. Two library warnings remain because the SW1 and J1 silkscreen marks were adjusted at the board edges. Hardware testing and USB signal integrity have not been verified.

Designed by Parthsarthi Ghosh
