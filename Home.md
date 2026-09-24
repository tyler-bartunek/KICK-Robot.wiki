**Note: hyperlinked images that point to nowhere means the figure is coming soon**

## Table of Contents
- [Statement of Purpose](#statement-of-purpose)
- [Getting Started](getting-started)
- [Core System Overview](#core-system-overview)
  - [Rails](#rails)
  - [Power Distribution](#power-distribution)
  - [Core Software on Pi](#core-software-on-pi)
- [FAQ](#faq)

## Statement of Purpose
The KICK Robot framework is an open-source platform designed to make learning about and development of mobile robotic
systems accessible, modular, and affordable. 

A standardized 3D-printable rail mounting system allows for the creation of completely reconfigurable mobile robots,
with pre-designed modules intended to be buildable with nothing more than a 3D printer, screwdriver, and a soldering 
iron. Additional custom hardware files are provided to facilitate wiring, but use of that specific design is strictly
optional. You will still want to use a shift register like the 74HC595 for toggling your CS lines with the SPI
communication based on the way that the ROS stack is shaping up, otherwise you will need to rewrite the spi_driver
package.

The guiding philosophy is that if you have a box, soldering iron, basic fasteners, and a 3D printer then you should be 
able to put this system together.

## Getting Started
The full instructions needed to get moving are detailed on the [Getting Started](https://github.com/tyler-bartunek/ShoeBot/wiki/Getting-Started) page.

<!--For the wheels module, another page of interest may be the [Wheels Module Motor Characterization](https://github.com/tyler-bartunek/ShoeBot/wiki/Wheels-Module-Motor-Characterization) page, as this covers how to get the wheels module calibrated and ready to go.-->

## Core System Overview

### Rails
As alluded to in the [Statement of Purpose](#statement-of-purpose), the heart of the KICK ecosystem is the rail system
that is clipped to the bottom of the box of interest. Each rail is 60 mm wide at its widest point, and has ridges placed
at a 45 degree diagonal down the length for additional security at the connection. Each ridge is dimensioned to be 7.8 mm
wide, with 8.2 mm troughs between ridges. 

[Ridge diagram and rail shape]()

You will notice that there are two styles of rails provided in the module, one referred to in the hardware files as "BaseMount"
and another that specifies "BaseMount_Clips". The latter files have the actual clips intended for attaching the rail system
to the exterior of the box through the necessary holes to be cut, while the former simply connect these clipped pieces. For
maximum stability of design, it is recommended to alternate the rail pieces during assembly, e.g., clip - connector - clip.

[Rail assembly diagram]() 

### Power distribution
Each KICK robot is designed to be powered by a single 4S LiPo battery, though there is a place provided to place a backup 
battery should one be interested in that. This battery connects through a fuse to a voltage divider for a quick and 
dirty estimate of the state of charge for the battery via the voltage measured by the connected ADS1115 module.

From there, the power goes to one of four buck and buck-boost modules to regulate at either a steady 3.3, 5, or 12 V.
This specifically looks like:

[Power distribution diagram]()

- Battery -> S18F12V20: obtain 12V supply for actuators.
- Battery -> Mini 3.3 V regulators (will get part ID soon, Amazon wasn't helpful): ADS1115
- Battery -> LM2596: obtain 3.3V supply for module controllers (Pi Picos). 
- Battery -> S18F12V20 -> 5V micro USB buck for central raspberry pi.
 
Note that in the case of the LM2596, that one is an adjustable buck converter, so you will need a digital multimeter
to calibrate it to output 3.3V. For the second S18F12V20 and the micro USB buck, the latter buck converter requires
12V input and connecting to the pi through the micro USB ensures that we leverage the built-in polyfuse for additional
protection on one of the most critical components. 

### Core Software on Pi
This code lives in its own repository at the moment: [link to repo](https://github.com/tyler-bartunek/KICK_Pi)

Currently developing this in ROS2 (Jazzy Jalisco). Some of what follows is conjecture as of September 24, though basic communication between test versions of the kickbrain and bus\_hub nodes with and actual wheels module prototype has been successful. Additionally, the test version of the kickbrain node has also successfully sent information to the Desktop GUI such as the number of devices connected as well as the pseudo-battery state.  

<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/ROS-graph.png" alt="ROS graph" width="1000" align = "center"/>

The KICK Robot platform in its basic form as seen above consists of at most four nodes. This is kept small to limit the number of transactions taking place across nodes using the ROS ecosystem, due to resource (RAM) constraints. 

1. Planner (swappable, lives within the Desktop App): Generates movement commands, sends them to kickbrain over a command topic. 
2. kickbot: Central node, accepts input from battery_monitoring and the motion planner. Triggers a system halt and/or shutdown when power levels get too low, detects configurations based on module connections, and executes the operational-space control loop. 
3. bus\_hub: Polls each of the connection locations on the custom SPI Board, and manages transactions including error-checking via a checksum and a basic heartbeat message from the module (that the path and module ID are returned successfully on each transaction).
4. battery\_monitor: Monitors battery levels using an external 16-bit ADC and voltage divider circuit. 

The ROS software also includes another package specifically for keeping track of kinematic configurations, which the kickbrain node chooses between. This is where the feedback control is actually implemented, allowing the kickbrain to sit at a higher level of abstraction where it only has to worry about the last command and last computed center of mass velocity. 

There are also plans to implement a perception package that deals with running different sensor types and downsampling strategies for them, but first the goal is to have the manual gamepad style controller operational with the wheels module. 

## FAQ

1. Why shoeboxes?

>I had originally set out to make what essentially amounts to just the wheels module as a CAD and mechatronic portfolio piece.
Seeking to understand the design considerations, I started to immerse myself in literature surrounding mecanum wheel devices 
and discovered something that is in hindsight self-evident: different design decisions like the wheel spacing and orientation 
fundamentally alters the dynamics of the system and therefore influence control. Creating modular systems to explore the impact 
of these parameters was largely underexplored in what I found, so I set out to make my own. But I needed a good frame. Something
cheap and easy to deploy. As I looked around me, I saw an unused shoebox. And the ShoeBot system was born. 

>Realistically any cardboard box will work, but at the time a shoebox seemed like the right size for what I set out to accomplish.

2. Why didn't you use \<insert fastener here\> to fasten the modules to the box?

>In the early days, I explored a number of different means for mounting the hardware to the box. The current design for mounting
hardware to the box solves two problems simultaneously: the first is that of establishing a secure connection with minimal
assembly complexity, the second is offering a path for routing the wires from inside the box to the modules on the outside.

3. Doesn't the act of cutting into the box limit the reusability of a single box to test multiple design parameters?

>Yes, as do other adhesives that have enough strength to reliably anchor the hardware to the outside of the box. 
