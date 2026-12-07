# rhyophyre

rhyophyre is a Z180-based single-board computer with an NEC µPD7220 / Zilog Z7220A Graphics Display Controller. The prototype provides a 640 × 480, 16-color VGA display, PS/2 keyboard and mouse interfaces, IDE storage support, and RomWBW compatibility.

<p align="center">
  <img src="(https://github.com/lynchaj/rhyophyre/blob/main/Prototype/Z180GDC%20V1%20photos/Z180%20GDC%20V1%20fully%20populated%20thumbnail.jpg)" alt="Fully populated rhyophyre prototype board">
</p>

## Repository layout

- `Prototype/Hardware/` — KiCad project, gerbers, and PCB fabrication files
- `Prototype/Software/` — RomWBW-related software and µPD7220 graphics tools
- `Prototype/Z180GDC V1 photos/` — construction, test, and operating photos
- `Prototype/ReadMe.md` — concise prototype notes and known corrections
- `Prototype/Reference/` — µPD7220, Z7220, BT478, VT82C42, and related reference documents
- `Prototype/Z180GDC-PCB.pdf` — PCB artwork
- `Prototype/Z180GDC-schematic.pdf` — schematic

## Construction

### Fabricate the board

The KiCad project is in `Prototype/Hardware/Z180GDC-04-11MAR2022/`. Gerbers and drill files are supplied in `Prototype/Hardware/Z180GDC-Gerbers/`. Use the KiCad project or Gerbers as source material to make the board. KiCad can generate a bill of materials because one is not supplied as a standalone file.

The PCB uses a BT478 PLCC-44 RAMDAC, Zilog Z180 CPU, NEC µPD7220-compatible GDC, IS61C256 SRAMs, VT82C42 PS/2 controller, and standard through-hole and surface-mount support components.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/Z180GDC%20V1%20delivered%20thumbnail.jpg" alt="Z180GDC prototype PCB after delivery">
</p>

### Known prototype corrections

Review these corrections before soldering or applying power:

- C46 is missing a 0.1 µF value on the silkscreen. It is located above U6 and should be fitted as a bypass capacitor.
- Remove D4, D5, D7, and D8 from the PS/2 keyboard/mouse protection locations and replace them with direct shunt wires if the keyboard or mouse does not operate correctly.
- D1, D9, and D10–D15 have reversed PCB footprints because of an earlier KiCad import. Install these diodes with their cathode/anode orientation reversed from the printed footprint.
- Use U6 as a 74F32, not a 74LS32; the latter can affect the color palette.
- If the display flickers with D7220 or T7220, replace the 74F04 at U47 with a 74LS04.
- Replace R20 with a 220 Ω resistor. The 2200 Ω value makes HSYNC edges too dull.
- The BT478 PLCC-44 socket is rotated 90 degrees compared with some expectations. Pin 1 must face left, consistent with the Z180/board markings.
- Add 4.7 kΩ pull-ups for the CPU WAIT#, BUSRQ#, INT2#, DREQ0#, and DREQ1# pins. Jumper these into the supplied patch area as required.
- Lift pins 10 and 12 of U20 (74LS06 next to the VT82C42) to prevent spurious interrupts.
- Install the RUN/HALT bicolor LED in the direction that gives green for RUN and red for HALT. This can depend on whether the LED is red-green or green-red, so test its loose fit before soldering.
- Add a 0.1 µF bypass capacitor near X4 on the copper side if the pixel clock shows noise or jitter.
- If VGA colors are washed out, add 75 Ω termination resistors to ground on RED, GREEN, and BLUE (BT478 pins 25, 26, and 27).
- If the D7220 `-c` checkerboard is noisy, add a 220 pF capacitor to ground at R17 pin 2 or JP12 pin 2.

### Power

Only one power section needs to be populated:

- 9 VDC center-positive barrel jack, 5.5 × 2.1 mm
- PC-style drive power connector
- 2-wire screw terminal for a bench supply

The 78T05 at 5 V is a 3 A regulator. A conventional 7805 is generally not a suitable substitute because it may not sustain the board's current demand. Verify all supply and ground connections before applying power.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/partial%20build%20with%20EzSBC%20VR%20thumbnail.jpg" alt="Partial prototype build with voltage regulator">
</p>

### Component and assembly notes

- BT478 PLCC-44 parts are available from several electronics resellers. Verify the package and pinout before fitting.
- IS61C256 is a standard 32K × 8 SRAM commonly recovered from 486-era systems.
- Use sockets for sensitive or removable ICs where practical, and compare pin 1 positions with the schematic.
- Inspect solder joints and reverse-mounted diodes under magnification before the first power-up.

Additional prototype observations are recorded in [`Prototype/ReadMe.md`](Prototype/ReadMe.md).

## Configuration

### Z180 platform settings

The RomWBW-style platform configuration is in `RPH_std.asm`. The important defaults include:

- CPU oscillator: 18.432 MHz
- Z180 clock divide: divide-by-1 setting
- Z180 memory wait states: 0
- Z180 I/O wait states: 1
- interrupt mode: 2
- RAM: 1024 KB
- PPIDE: enabled
- default boot command: `H`

Treat these values as hardware/build settings. Make customizations in a platform configuration copy and rebuild rather than editing inferred defaults directly. The full RomWBW platform configuration is described in the comments in `RPH_std.asm`.

### µPD7220 video settings

The graphics library initializes the GDC for 640 × 480 graphics mode. The synchronization parameters, including active lines, horizontal and vertical porches, and pitch, are implemented in `Prototype/Software/GDCLIB/gdc7220.c`.

The BT478 RAMDAC supplies the 16-color palette. The graphics programs in `GDCLIB` use palette indices and GDC drawing commands to produce text and graphics.

## Software build

### Z88DK / GDCLIB

The CP/M graphics tools in `Prototype/Software/GDCLIB/` are built with CMake and z88dk:

```sh
cd Prototype/Software/GDCLIB
# Edit setup.sh to match the z88dk installation location.
source setup.sh
mkdir -p build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/z88dk.cmake ..
make
```

`setup.sh` exports `Z88DK_HOME`, `ZCCCFG`, and adds the z88dk `bin` directory to `PATH`. By default it assumes:

```sh
export Z88DK_HOME=$HOME/z88dk
```

The build produces CP/M applications such as `D7220.COM`, `KOCH.COM`, `SHOWPCX.COM`, and `TEXT.COM`, plus matching source and build metadata.

### Standalone D7220 test

A separate D7220 source set is available in `Prototype/Software/D7220/`. Check its Makefile before building:

```sh
cd Prototype/Software/D7220
make
```

The assembly-only T7220 test is in `Prototype/Software/TESTGDC/`:

```sh
cd Prototype/Software/TESTGDC
./build.sh
```

## Operation

### First boot

1. Connect the VGA display before applying power.
2. Connect an appropriate PS/2 keyboard and, if used, mouse.
3. Apply power through only the selected power input.
4. Check that the RUN/HALT indicator shows the expected state.
5. Boot RomWBW or load the existing D7220 test image.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/Z180GDC%20V1%20RomWBW%20boot%20thumbnail.png" alt="Rhyophyre RomWBW boot screen">
</p>

If no boot output appears, first verify the CPU support components, Z180 oscillator, RAM, pull-ups, regulator, and the GDC clock and reset paths. Test the board with the 0.1 µF bypass and diode corrections applied.

### Graphics test programs

#### D7220

Run `D7220` to draw the border, test graphics, and exercise display scrolling.

- `D7220` draws graphics and waits for a key before scroll tests.
- `D7220 -C` draws a checkerboard test pattern.
- Press Enter at prompts to continue and Escape to exit.

It initializes the GDC as a 640 × 480, 16-color display.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/Z180GDC%20V1%20D7220%20results%20good%20quality%20thumbnail.jpg" alt="Good-quality D7220 graphics test result">
</p>

#### T7220

The T7220 assembly test can be used for a basic character/graphics output check. If the output flickers or is unstable, use the 74LS04 substitution at U47 and verify X4 bypassing and R20.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/Z180GDC%20V1%20T7220%20results%20thumbnail.jpg" alt="T7220 graphics test result">
</p>

#### GDCLIB utilities

| Command | Purpose |
|---|---|
| `KOCH` | Draw a Koch/star-style graphics pattern |
| `TEXT -T` | Display a character test pattern |
| `TEXT -I` | Echo interactive keyboard input to the GDC |
| `TEXT -F <file>` | Display a text file |
| `TEXT -D` | Add delay between character writes |
| `TEXT -H` | Display text utility help |
| `SHOWPCX file.PCX` | Display a PCX image |
| `SHOWPCX -D file.PCX` | Display a PCX image using Z180 DMA |

`TEXT` accepts Ctrl-A for reverse line feed and Ctrl-B to select the next palette color. It sends Ctrl-Z-terminated input or file output to the graphics display.

<p align="center">
  <img src="Prototype/Z180GDC%20V1%20photos/Z180GDC%20V1%20proof%20of%20life%20thumbnail.png" alt="Rhyophyre proof-of-life display">
</p>

### Troubleshooting display output

- **No image:** verify VGA connections, GDC reset/clock, BT478 socket orientation, and voltage rails.
- **Flicker or unstable image:** try the 74LS04 substitute at U47, add X4 bypass capacitance, and verify R20 = 220 Ω.
- **Dull or distorted HSYNC:** replace R20 with 220 Ω.
- **Washed-out colors:** add RGB termination resistors.
- **Bad or missing palette planes:** verify U6 is 74F32 and that the BT478/palette components are correct.
- **PS/2 keyboard or mouse problem:** replace D4, D5, D7, and D8 with direct shunts.
- **Spurious interrupts:** lift U20 pins 10 and 12 as described above.

## Project status

Implemented goals include RomWBW support, 640 × 480 16-color VGA output, Zilog Z7220A/uPD7220 support, and Z180 DMA integration. Work in progress or future objectives include uPD72020 support, PS/2 mouse support, 800 × 600 output, GSX-80, and lower-power logic choices.

## Safety

This is an experimental prototype. Disconnect power before changing jumpers or components, inspect all diode orientations and PLCC/BGA socket directions, and never connect two incompatible power sources simultaneously.
