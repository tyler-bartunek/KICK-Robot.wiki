
## Contents
- [Overview](#overview)
- [Chip Select](#chip-select)
- [Schematic and Layout](#schematic-and-layout)
- [Fab Settings](#fab-settings)

## Overview
This system presently communicates with locomotion hardware modules over SPI to facilitate both high-speed transactions for configurations where that matters as well as ease of identifying module configurations and approximate layout. Included as an optional component are the schematic and KiCad board file for a PCB that handles fanning out the SPI communication.

KiCad files for the optional custom PCB for fanning out the SPI communication are included in the hardware directory, from which you can modify/augment the design and generate your own gerber files for production. Validation for this design is still ongoing, use at modest speeds and keep the wires to each module the same length. Note that while the design uses JST 2.5 mm pitch connectors for wire connections, due to clearance issues with the raspberry pi standoffs it is recommended to just solder the wires in directly.

Note that this is presently a 4-layer board, so you will want to go with a supplier that can produce those for you at a cost you are comfortable with. 

## Chip Select
To make this simpler, an SPI_Fanout class is under development. While we wait for that to finish, here's the breakdown of design intent for the fanout board plus a few practical tips.

In order to free up GPIO pins on the Raspberry Pi, it uses an 8-bit shift register to toggle chip select pins for each of the modules. On the optional PCB, this register is a 74HC595, and the following values correspond to the following locations:

Back Left: 0x7F
Center Left: 0xBF
Front Left: 0xDF
Front Right: 0xEF
Center Right: 0xF7
Back Right: 0xFB
If these values seem strange, it is because we are assuming active-low chip select, and these values ensure that the proper pin is low while all others are high. The easy way to sanity-check if the byte you are sending is correct is to figure out which line you want to set low, figure out the binary value (in the case of the back-left connection, that would be 0x80), then invert.

Also, this PCB assumes that the register is using SCK from the SPI bus to handle its shift-in clock. For that reason, it was necessary to deploy pigpio to set up an event listener on the SCK pin to detect the rising edge and send the each bit of that data on that rising edge.

## Schematic and Layout

[Schematic of Custom PCB]()
<img src="https://www.github.com/tyler-bartunek/ShoeBot/images/wiki/SPI_Hub.svg" alt="Fanout Schematic" width="400" align = "center"/>

[Layout of Custom PCB]()

## Fab Settings

**Coming Soon**