## Explained on this page
- [Overview](#overview)
- [Constraints](#constraints)
  - [Required Supplies](#required-supplies)
- [System Model](#system-model)

## Overview
Successful deployment of the wheels module requires something called system identification, which is
the process whereby one learns the physical parameters necessary to model system behavior.

Why is this the case? Two reasons: first, the inertia of the motor and wheel must be known as an
input to the controller architecture used in the core system, and second, some of the filtering 
techniques for getting usable speed measurements require predictions of what the system ought to 
be doing based on the command given. These filters have a special name: state observers.

## Constraints
The process of system identification in this case will have some limitations due to the nature of 
not only the wheels module itself, but also the open-source nature of this project. Often, in 
state of the art robotic systems, this procedure of parameter identification requires highly
specialized (and therefore highly expensive) equipment in order to obtain a high-fidelity
measurement. This goes against the guiding philosophy of this system: making things more accessible.
So instead of highly specialized equipment, the proposed protocol will first simplify the system 
model being used, as well as require the below supplies.

### Required Supplies
- 3D printer
  - Test fixture STL
- Laptop with USB ports (or adapter)
- A breadboard and jumper wires
- Motors, couplings, and wheels in wheels module bill of materials
- 6x M3x12mm machine screws
- 12x M3 0.5 mm washers
- 4x 1-ohm resistors
- 1 ADS1115 Module
- 1 Arduino Uno or equivalent
- 1 DRV8871 Motor driver module
- 1 wall wart 12V DC power supply
- 1 Digital Multimeter

## System Model 
As mentioned under [constraints](#constraints), we will be using a simplified model of the dynamics of 
a DC motor. Traditionally, a DC motor model would look like

[DC motor model picture]()

However, the identification of the inductance parameter _L_ would require specialized equipment or
protocol. However, in many cases, this inductance is actually negligible. So, our defining equations
of motion for this system are:

$$V - iR = K\omega $$
$$J_{tot}\dot{\omega} + b\omega + c\mathbf{sgn}(\omega) = Ki$$

Here, _b_ and _c_ are friction constants describing viscous damping in the motor as well as Coulomb 
friction, and _K_ is both the back emf constant of the motor as well as the torque constant. As long
as we stay in SI units (V, A, radians), these are equivalent numerically, hence why no distinction
is being made here between the back emf and torque constants. 

## Parameter Identification
For our purposes, we are interested in what is called the step response of the motor, or when the 
input suddenly "steps" (abruptly changes) to a new level and remains constant for some window of time,
which for original characterization was 15 seconds. The above model predicts that for a step input
with magnitude u, that the angular velocity of the motor can be expressed as 

$$\omega(t) = \omega_{ss}\left(1-e^{-\tau/t}\right) $$ 

where $\omega_{ss}$ is a special quantity known as the steady-state velocity and $\tau$ is our 
time constant, or how long it takes the speed to be about 63% of the steady-state velocity. See, 
this equation predicts that if you give $\omega$ enough time at a given input, the motor will reach 
a state of equilibrium and the velocity will remain constant. This is incredibly important for our 
identification protocol because it allows our relationships to become

$$\frac{V}{\omega_{ss}} = \frac{i_{ss}}{\omega_{ss}}R + K$$
$$b\omega_{ss} + c = Ki_{ss}$$

since our current _i_ also achieves steady-state at this time. If you look at these two equations,
you might notice two things, and the exact order will vary from person to person. One of them
is that these are _linear equations_, or equations of the form $y=mx+b$. This means that if we 
know the current, voltage, and speed in that steady-state condition, we can use _linear regression_
to get _R_, _K_, _b_, and _c_ basically for free. Which brings us to the other thing you may have
noticed about those equations: _J_ disappeared. This is a big problem, because we need _J_ for 
the centralized controller in the core system to compute the per-motor commands. 

To get _J_, we need to rely on one more equation that can be derived from a thorough understanding
of algebra and differential equations. We won't go into the details here, but the interested reader 
can look first into Laplace transforms and transfer functions. 

The missing relationship is

$$\tau = \frac{JR}{bR+K^2}$$

implying that

$$J = \frac{bR+K^2}{R}\tau $$

Armed with these relationships, we can now go into the exact details of how these values were
obtained for each motor. 