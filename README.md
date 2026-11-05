# Simple Breadboard Power Supply PCB

This is a DC power supply PCB designed for breadboard in **KiCad 10** as a
hands-on PCB design learning project. The design provides intended **5 V
and 3.3 V output options** through pin headers and screw terminals.

![3D render of the Simple Breadboard Power Supply
PCB](images/pcb-3d.png)

<p align="center">
  <em>3D visualization of the PCB generated using KiCad's 3D Viewer.</em>
</p>



## Project overview

This project follows the design of a power supply board intended
to interface with a solderless breadboard. It brings together two
linear-regulator stages, input power switching, filtering capacitors, a
power-indicator LED, and several output connection options.

I completed the project while following the Udemy course **PCB Design
with KiCad** by **Dr. Peter Dalmaris**. It is part of my ongoing
learning in electronics and PCB design.

## Design previews

### Schematic

The schematic is organized into three functional sections:

1.  **Input and 5 V stage** <br> DC barrel-jack input, power switch,
    LM7805 regulator, and input/output capacitors.
2.  **3.3 V stage** <br> LM317 adjustable regulator, resistor feedback
    network, output capacitor, and LED indicator branch.
3.  **Outputs and voltage selection**<br> three-pin selector headers,
    two-pin headers, and screw terminals intended to make the supply
    rails accessible to external circuits.

<br>![Complete power supply schematic](images/schematic.png)

[Open the schematic PDF](images/schematic.pdf)

<br>

### PCB layout

![PCB layout in KiCad](images/pcb-layout.png)




## Main features

-   Intended 5V output using an **LM7805** fixed linear regulator.
-   Intended 3.3V output using an **LM317** adjustable linear
    regulator.
-   DC barrel-jack input and power switch.
-   Input and output capacitors for filtering and transient support.
-   LED power-indicator branch.
-   Three-pin headers intended for voltage selection.
-   Two-pin headers and screw terminals for external power connections.

<br>

## Key components

Here is the components and their values that used in this project : 

| Component | Value |
|---|---|
| Voltage Regulator | LM7805 |
| Adjustable Voltage Regulator | LM317 |
| Input Capacitor (C1) | 10 µF |
| Output Capacitor (C2) | 100 nF |
| Output Capacitor (C3) | 1 µF |
| Resistor (R1) | 330 Ω |
| Resistor (R2) | 330 Ω |
| Resistor (R3) | 560 Ω |
| Indicator LED (D1) | Red LED |
| Power Switch (S1) | EG1218 |
| DC Input Connector (J6) | DC Barrel Jack |
| Output Connectors | Pin Headers and Screw Terminals |

<br>

**Note:** We do not normally have such power switch like EG1218 in KiCad, so i had to install.
<br>


<br>

## Design workflow

1.  Captured the circuit schematic in KiCad.
2.  Organized the schematic into functional blocks.
3.  Assigned footprints to schematic symbols.
4.  Arranged components and defined the board outline suitable for breadboards.
5.  Routed the PCB and reviewed the silkscreen and connector placement.
6.  Ran the Electrical Rules Checker (ERC)
7.  Ran the Design Rules Checker (DRC)
8.  Reviewed the board in KiCad's 3D Viewer.

<br>

In ERC and DRC the tests found 0 eror 0 warnings.

<br>


## Repository contents

``` text
project-1-simple-breadboard-power-supply/
├── README.md
├── .gitignore
├── hardware/
│   ├── Simple-Breadboard-Power-Supply.kicad_pro
│   ├── Simple-Breadboard-Power-Supply.kicad_sch
│   └── Simple-Breadboard-Power-Supply.kicad_pcb
└── images/
    ├── pcb-3d.png
    ├── pcb-layout.png
    ├── schematic.png
    └── schematic.pdf
```
<br>



## Learning resource and attribution

-   **Course:** *PCB Design with KiCad*
-   **Instructor:** Dr. Peter Dalmaris
-   **Platform:** Udemy

This project was completed as part of my learning journey in PCB design.
I followed the course as a learning exercise to gain practical experience with schematic capture, component selection, PCB layout, design rule checking, and 3D visualization using KiCad 10.
The original project concept and design are credited to the course instructor. This repository documents my learning process and implementation of the tutorial, rather than an independently developed PCB design.


## License

No license.
