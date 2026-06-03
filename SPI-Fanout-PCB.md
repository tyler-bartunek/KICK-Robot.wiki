
## Contents
- [Overview](#overview)
- [Pinout](#pinout)
- [Chip Select](#chip-select)
  - [SYNC](#sync)
- [Schematic and Layout](#schematic-and-layout)
- [Fab Settings](#fab-settings)

## Overview
This system presently communicates with locomotion hardware modules over SPI to facilitate both high-speed transactions for configurations where that matters as well as ease of identifying module configurations and approximate layout. Included is an optional design for a PCB that handles fanning out the SPI communication. While use of this specific design is not required, use of a shift register for CS toggling is encouraged and baked into the ROS code for this project.

KiCad files for the optional custom PCB for fanning out the SPI communication are included in the hardware directory, from which you can modify/augment the design and generate your own gerber files for production. This design has been validated for clock speeds up to 6 MHz, but does not currently have adequate ESD in place so touching the board/connectors can influence the values that are sent (apologies, I am new to PCB design).

Note that this is presently a 4-layer board, so you will want to go with a supplier that can produce those for you at a cost you are comfortable with. I used JLCPCB for a 5-board run during my prototyping process. 

## Pinout

| Functional Group | Function | Pin (BCM) |
|------------------|----------|-----------|
| Data Transmission| CIPO | 9 |
| Data Transmission| COPI | 10 |
| Data Transmission| SCK | 11 |
| Data Transmission| SYNC| 25 |
| Chip Select | OE | 5 |
| Chip Select | LATCH | 6 |
| Chip Select | SCHCLK | 13 |
| Chip Select | DATA | 26 |

## Chip Select
In order to free up GPIO pins on the Raspberry Pi, it uses an 8-bit shift register (74HC595) to toggle chip select pins for each of the modules. To make this simpler, this has been handled in the ROS graph for you within the bus_hub node implementation. The pinout has been hard-coded in, and will remain so until that is remedied in a way that is consistent with ROS best practices (i.e., so they can be modified from the CLI interface with ros2 params). 

OE, LATCH, SHCLK, and DATA refer to the output enable, storage clock, shift clock, and data inputs in the 74HC595 datasheet. 

All of these signals are bit-banged using the RPi.GPIO library.

The Harness class within the ROS code abstracts away the chip select toggling based on an internal dictionary of location id's numbered 0-5. 

| Location | ID | Value |
|----------|----|-------|
|Back Left | 0 | !(0x80)|
|Center Left| 1 | !(0x40)|
|Front Left | 2 | !(0x20)|
|Front Right| 3 | !(0x10)|
|Center Right| 4 | !(0x80)|
|Back Right | 5 | !(0x40) |
|All Disabled| 8 | 0xFF |

These values should be interpreted as sending an active low to shift register output associated with that CS line while keeping the other lines high, hence the binary not (!) operator in front of each of the binary values. The way that the ROS packages are built, a bit order of MSB-first is assumed. 

For the actual SPI channel settings, the current ROS packages have hard-coded in the use of channel 0 in mode 0, with the clock speed set to 3200 Hz while in discovery mode, and 5 MHz during regular operation. The Harness class also handles this for you, but note that the SPI settings assume that you pull the line back high between bytes being sent. 

### SYNC
In order to promote synchronized behavior across modules, the ROS code is configured to pulse a SYNC line active-low at the end of its polling sequence where it conducts an SPI transaction with each of the lines sequentially. You can choose to how you want your modules to react (or if you wan them to react) to this signal in your C++ code, using the Wheels code as your template for this. 

## Schematic for Provided KiCAD files.
Note that the numbering of the CS lines in this diagram is opposite that of the location id's in the harness class (cs6 is for harness point 0 in the above table, cs1 for harness point 5), due to routing considerations for the actual footprint of the shift register.
<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/SPI_Hub.png" alt="Fanout Schematic" width="1000" align = "center"/><br>
Each of the blocks labeled "Left Front Peripheral" or similar have this general setup in them, only aligned with the wiring in the overall schematic. Note that the enable line for the tri-state buffers is tied to the CS line for that harness point, so that way the receiving line is kept tri-stated when not reading that location.  
<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/SPI_Hub_detail.png" alt="Fanout Schematic" width="1000" align = "center"/>

## Fab Settings and Replacement Components

You can't go far wrong using the settings recommended by JLCPCB, the board was designed with them in mind as the fabricators.

The tri-state buffer specified in the schematic was out of stock when I was validating the design, but I found that the NC7SZ125M5X made by Onsemi is a suitable substitute. 