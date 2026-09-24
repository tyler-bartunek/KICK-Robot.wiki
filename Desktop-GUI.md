## Contents

**Still under development, more content coming down the pipeline, graphics first. Empty links are used as placeholders on this page**

- [Overview](#overview)
- [Connection Manager](#connection-manager)
- [Status Bar](#status-bar)
- [Modules Menu](#modules-menu)
- [Main Window](#main-window)
  - [Hardware Configuration Page](#hardware-configuration-page)
  - [Sensor Configuration Page](#sensor-configuration-page)
  - [SLAM Page](#slam-page)
- [Fault Log](#fault-log)
- [Control Bar](#control-bar)

## Overview
The KICK Robot ecosystem includes a desktop application developed in PyQt in order to accomplish a few goals:

- Facilitate initial hardware configuration
- Let the user alter specific rail locations for detected modules to increase accuracy
- Allow use of higher-level planning algorithms on limited robot hardware.

**The below image is a temporary visual of the disconnected GUI. It will be replaced when the backend is complete.**
<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/KICK-GUI-screen.png" alt="GUI Example" width="1000" align = "center"/>

[GUI Window]()

## Connection Manager

[Connection Manager]()

This portion of the GUI controls both robot connections as well as the focus of the status cards and hardware configuration pages. The GUI immediately starts scanning for `_kickbot.\_tcp.local` services.

Meanwhile, on robot boot, it initiates an mDNS `_kickbot.\_tcp.local` service that advertises its hostname and IP, and also launches its docker container for its ROS nodes.

Once the robot finds the robot's mDNS service, it: 
- Updates this dropdown menu with the hostname and a "Remove" button
- Stores the relevant connection information in its list of robot profiles
- launches an availability monitor

After the docker container is finished building (this can take a few minutes as-is) and the nodes are launched, the GUI's availability monitor is able to prove the robot is available for a connection and the "Connect" button appears to the left of the "Remove" button.

Pressing the "Connect" button:
- Triggers the startup of the ros bridge for that robot, which:
  - Gets added to the Robot profile manager
  - Gets added to the session manager (responsible for handling motion planner connections)
- Shifts the focus to that robot, which dictates which robot:
  - Is broadcasting information to stat cards and the "connected devices" list 
  - Can receive parameter updates from the GUI
- Changes its own display state to "Disconnect", which tears down all of the connections to stat cards and such.

## Status Bar
<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/KICK-GUI-status-bar.png" alt="Status Bar" width="800" align = "center"/>

The status bar simply gives you an at-a-glance on overall status updates for the robot:
- Connected devices: Tells you how many of the module slots are filled out of the 6 available
- cmd\_vel: Tells you if the GUI is currently capable of broadcasting commands to the robot (Active/Inactive)
- loop: Approximate update rate of the `bot_state` topic, should hover around 20 Hz by default if functional.
- battery: Current voltage measured by the ADS module as well as overall battery percentage.

## Modules Menu
[Modules Menu Screenshot]()

## Main Window
[Main window Screenshot]()
**This is where most of the backend work is, currently working on getting parameter-changing implemented**

### Hardware Configuration Page
This is the default landing page for the GUI. 

### Sensor Configuration Page
[Sensor Config Screenshot]()

### SLAM Page
**Placeholder: Not yet implemented**

## Fault Log
<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/KICK-GUI-logging.png" alt="Logger" width="500" align = "center"/>

Streams both internal log messages, as well as handles the stream from rosout. Disconnecting the robot does not disconnect it from the logger, as it is presently assumed that there will come a day where you might want to run multiple robots from the same GUI once the autonomous functionality is in place.

## Control Bar
<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/KICK-GUI-control.png" alt="GUI Example" width="500" align = "center"/><br>
This section goes over the selection of planner in use by the robot. For now, this dropdown is largely superficial, as there is only the manual control mode available, but once other planners are implemented this dropdown allows you an actual choice of planner for your robot. 

All planners need to output a Twist message format for the controller, since only velocity control is implemented in the ROS code for the robot.

```
Twist message:
linear:
  x:
  y: 
  z:
angular:
  x:
  y:
  z:
```
On the GUI side, this looks like a dict in practice.