# Playboyzinho

Playboyzinho is a handheld retro gaming console powered by ESP32 and Retro-Go.

## Components

- ESP32-S3 development board
- 2.8-inch TFT touchscreen with microSD slot
- MAX98357 audio amplifier module and 8 Ω, 1 W speaker
- Battery, TP4056 charging module, MT3608 boost converter, and battery level indicator
- Eight push buttons and two SPDT switches
- microSD card for game storage

## Hardware

### Schematic

![Schematic of the Playboyzinho console](assets/schematic.png)

The [schematic source](kicad/playboyzinho.kicad_sch) is available in `kicad/`.

[Schematic in ECAD Forge](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2Fnayetdet%2Fplayboyzinho%2Fblob%2Fmain%2Fkicad%2Fplayboyzinho.kicad_sch&view=schematic)

### PCB

![PCB layout of the Playboyzinho console](assets/pcb.png)

The [PCB source](kicad/playboyzinho.kicad_pcb) is available in `kicad/`.

[PCB layout in ECAD Forge](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2Fnayetdet%2Fplayboyzinho%2Fblob%2Fmain%2Fkicad%2Fplayboyzinho.kicad_pcb&view=pcb)

## Getting started

1. [Build and install](#build-and-install) the firmware on the console.
2. Copy your supported game files to the corresponding system folders under `roms/` on a microSD card. See the [Retro-Go documentation](https://github.com/ducalex/retro-go) for supported systems and folder names.
3. Insert the microSD card and turn on the console.
4. Use the directional buttons to browse your games, **A** to select, and **B** to go back. During a game, press **Start + Select** to open the menu.

## Build and install

Install and activate ESP-IDF 5.3.2, connect the console, then run:

```sh
make build
make install PORT=/dev/ttyACM0
```

Replace `/dev/ttyACM0` with the console's serial port if needed. The first build downloads the required files.
