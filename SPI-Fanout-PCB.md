
## Contents
- [Overview](#overview)
- [Chip Select](#chip-select)
- [Schematic and Layout](#schematic-and-layout)
- [Fab Settings](#fab-settings)

## Overview
This system presently communicates with locomotion hardware modules over SPI to facilitate both high-speed transactions for configurations where that matters as well as ease of identifying module configurations and approximate layout. Included is an optional design for a PCB that handles fanning out the SPI communication. While use of this specific design is not required, use of a shift register for CS toggling is encouraged and baked into the ROS code for this project.

KiCad files for the optional custom PCB for fanning out the SPI communication are included in the hardware directory, from which you can modify/augment the design and generate your own gerber files for production. This design has been validated for clock speeds up to 6 MHz, but does not currently have adequate ESD in place so touching the board/connectors can influence the values that are sent (apologies, I am new to PCB design).

Note that this is presently a 4-layer board, so you will want to go with a supplier that can produce those for you at a cost you are comfortable with. I used JLCPCB for a 5-board run during my prototyping process. 

## Chip Select
In order to free up GPIO pins on the Raspberry Pi, it uses an 8-bit shift register (74HC595) to toggle chip select pins for each of the modules. To make this simpler, this has been handled in the ROS graph for you within the bus_hub node implementation. The pinout has been hard-coded in, and until that is remedied in a way that is consistent with ROS best practices (i.e., so they can be modified from the CLI interface with ros2 params). 

Pinout on the Raspberry Pi 3B+ for the shift register, using BCM numbering:
- OE: 5
- LATCH: 6
- SHCLK: 13
- DATA: 26

These refer to the output enable, storage clock, shift clock, and data inputs in the 74HC595 datasheet. 

All of these signals are bit-banged using the RPi.GPIO library.

The following values correspond to the following locations:

- Back Left: !(0x01)
- Center Left: !(0x02)
- Front Left: !(0x04)
- Front Right: !(0x08)
- Center Right: !(0x10)
- Back Right: !(0x20)

These values should be interpreted as sending an active low to shift register output associated with that CS line while keeping the other lines high, hence the binary not (!) operator in front of each of the binary values. The way that the ROS packages are built, a bit order of MSB-first is assumed. 

For the actual SPI channel settings, the current ROS packages have hard-coded in the use of channel 0 in mode 0, with the clock speed set to 3200 Hz while in discovery mode, and 5 MHz during regular operation. 

## Schematic for Provided KiCAD files.

<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/SPI_Hub.png" alt="Fanout Schematic" width="1000" align = "center"/>
Each of the blocks labeled "Left Front Peripheral" or similar have this general setup in them, only aligned with the wiring in the overall schematic. Note that the enable line for the tri-state buffers is tied to the CS line for that harness point, so that way the receiving line is kept tri-stated when not reading that location.
<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/SPI_Hub_detail.png" alt="Fanout Schematic" width="1000" align = "center"/>

## Fab Settings and Replacement Components

You can't go far wrong using the settings recommended by JLCPCB, the board was designed with them in mind as the fabricators.

The tri-state buffer specified in the schematic was out of stock when I was validating the design, but I found that the NC7SZ125M5X made by Onsemi is a suitable substitute. 