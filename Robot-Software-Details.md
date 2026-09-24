As this project continues to grow in complexity, so too does the software. While the Home page does a serviceable job of explaining things at a high level, it has become apparent that this wiki needs a more in-depth writeup on the software in use on the Pi and Pico respectively.

## Contents
- [Transmission Protocol Overview](#transmission-protocol-overview)
- [Pi (KICK ROS)](#pi-kick-ros)
  - [Configurations](#configurations)
- [Pico Code](#pico-code-modules)


## Transmission Protocol Overview
The KICK Platform makes use of an asymmetric 8-byte communication protocol that has a heartbeat message and checksums to verify message validity.

On the host (Pi) side:
| Start of Frame | Header | Module ID | Data (4 bytes) | Checksum |
|----------------|--------|-----------|----------------|----------|
| 0xBF | 0xF0 \| (path & 0x7) | 0x00 (no connection) | uint8_t[4] | uint8_t sum(header, ID, data) | 

On the module (Pico) side:
| Header | Module ID | Data (4 bytes) | Checksum | End of Frame |
|--------|-----------|----------------|----------|--------------|
| 0xF0 \| (path & 0x7) | uint8_t | uint8_t[4] | uint8_t sum(header, ID, data) | 0xBF|

On device discovery, the module and pi "handshake" by trading details about which SPI harness connection point (path) is being scanned and what module ID has been connected. Both devices acknowledge a connection when the Pi receives back the correct path from the module, and the module receives the correct module ID from the Pi. The Pi defaults to a 0x00 module ID, which is the reserved signal for "no connection". 

## Pi (KICK ROS)
At a basic level, we have a set of points in a network that are connected by lines of communication. In ROS nomenclature, we have nodes connected via topics and a service. The basic network is shown below. 

<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/ROS-graph.png" alt="ROS graph" width="1000" align = "center"/>

The KICK Robot platform in its basic form as seen above consists of at most four nodes. This is kept small to limit the number of transactions taking place across nodes using the ROS ecosystem, due to resource (RAM) constraints. 

1. Planner (swappable, current work as part of Desktop GUI): Generates movement commands, sends them to kickbot over a command topic.
2. kickbrain: Central node, accepts input from battery_monitoring and the motion planner. Triggers a system halt and/or shutdown when power levels get too low, detects configurations based on module connections, and implements the control loop. 
3. bus\_hub: Polls each of the connection locations on the custom SPI Board, and manages transactions including error-checking via a checksum and a basic heartbeat message from the module (that the path and module ID are returned successfully on each transaction).
4. battery\_monitor: Monitors battery levels using an external 16-bit ADC and voltage divider circuit. 

#### Configurations
The software is written in a way to facilitate users writing their own custom kinematic configuration files for the kickbot node to use. This is done by abstracting these configuration files into their own package, aptly named kick\_configs. 

You write your custom kinematic configuration within this folder as a py file, and define it as a class that inherits from the Configuration base class. Each custom kinematic configuration needs to be defined as a class within their own .py file and must contain the following methods with these signatures.

```
def fetch_commands(self, vel_cmd: Twist, feedback) -> list:
```

This method takes the center of mass velocity command from the motion planning node, which uses the built-in geometry\_msgs.Twist topic message type and any feedback to compute new actuator commands. 

``` 
def compute_received(self, device_data) -> Twist:
```
This method takes the data received from the bus\_hub node and computes the forward kinematics for your configuration to build feedback. 

**These methods are both called from within kickbrain for actually executing the control loop, hence why it is imperative that you include these exact signatures.**

Once you have your configuration kinematics defined, you go to the \_\_init\_\_.py file within this package and add the frozenset of module ids that can be used to recognize your configuration. Note that it does use a frozenset, so if you need X number of modules for a successful deployment, be sure to add that check to your custom configuration's class definition.

__**Note that 0x00 is reserved as the "no connection" module ID, so your frozenset will need to include it if any connection points on the harness are disconnected**__

## Pico Code (Modules)
Similarly, the module code is written in a way to facilitate users writing their own custom module definitions. In fact, it's a conceptually identical process. 

The core code to deploy on the pico for each module is organized as follows:

1. modules
2. utils
3. main.cpp

You define your custom module by adding a header and cpp file within the modules subdirectory, and be sure to add the relevant files to the CMakeLists.txt file within that subdirectory. The custom module class that you define **must** inherit from the Module base class, and must include a run method override that defines your module's behavior in response to received data from the Pi. That run method **must** call `this -> transfer(data)`, where `data` is a short (16-bit integer) being sent back to the pi. 

Minimally viable example of a custom subclass header file:
```
#pragma once

#include "Module.h"

class MinimalExample : public Module {
    
    public:
        
        MinimalExample();

        void run() override;

        ~MinimalExample() = default;
};
```

If your module requires additional custom header files to function, these go under the utils subdirectory and you will in turn need to modify that CMakeLists.txt file.

For example, if you need to add something for the module to read an encoder that you've either written or cloned a library for named MyReallyCoolEncLib, you would modify the very first line of CMakeLists.txt file in utils to read:

```
add_library(utils STATIC SPITools.cpp MyReallyCoolEncLib.cpp)
```

assuming that your library has a cpp file defined for it. If your library or one that you cloned has additional dependencies, your CMakeLists.txt file modifications will become more involved, and I will refer you to either the current Wheels module implementation in how it handles the DRV8871 library and dependencies or the CMake documentation for how to go about making those modifications.

Lastly, you modify line 18 of main.cpp to have the name of your new module type

```
#define MODULE_TYPE MinimalExample
```

**You must also define a custom module ID for your custom module instance, which you insert in your cpp file as you initialize the Module base class**

Currently used ID's within KICK framework:

| ID | Module Type |
|----|-------------|
|0x00 | Reserved, No Connection |
|0x01 | Echo test functionality |
|0x02 | Mecanum Wheel Version L |
|0x03 | Mecanum Wheel Version R |
|0x04 | Quadruped Leg Version A |
|0x05 | Quadruped Leg Version B |
