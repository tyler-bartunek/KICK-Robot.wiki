## Explained on this page
- [Overview](#overview)
- [Constraints](#constraints)
  - [Required Supplies](#required-supplies)
- [System Model](#system-model)
- [Parameter Identification Equations](#parameter-identification-equations)
  - [Parsing Steady-State and Time Constants](#parsing-steady-state-and-time-constants)
- [Data Collection Setup](#data-collection-setup)
- [Post Processing](#post-processing)
- [Uncertainty Propagation](#uncertainty-propagation)

## Overview
Successful deployment of the wheels module requires something called system identification, which is
the process whereby one learns the physical parameters necessary to model system behavior.

Why is this the case? The inertia of the motor and wheel must be known as an
input to the controller architecture used in the core system.

Additionally, speed estimates from encoder readings are noisy and require filtering. Some of the filtering 
techniques for getting usable speed measurements require predictions of what the system ought to 
be doing based on the command given. These filters have a special name: state observers. Future work
will allow and facilitate exploration of both a typical full-state observer as well as a reduced-order
state observer. Before implementing either though, you need the parameters of the system model you plan
to use.

All of the contents of this page merely serve to provide context for the provided characterization
code, as well as ensure that you are properly configured to collect data.

## Constraints
The process of system identification in this case will have some limitations due to the nature of 
not only the wheels module itself, but also the open-source nature of this project. Often, in 
state of the art robotic systems, this procedure of parameter identification requires highly
specialized (and therefore highly expensive) equipment in order to obtain a high-fidelity
measurement. This goes against the guiding philosophy of this system: making things more accessible.
So instead of highly specialized equipment, the proposed protocol will first simplify the system 
model being used, as well as require the below supplies. For more details on the model, check 
out [this page](https://github.com/tyler-bartunek/ShoeBot/wiki/Traditional-DC-Motor-Model) summarizing which model exactly we are using, as well as the simplifying assumptions we are making.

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

## Parameter Identification Equations
For our purposes, we are interested in what is called the step response of the motor, or when the 
input suddenly "steps" (abruptly changes) to a new level and remains constant for some window of time,
which for original characterization was 15 seconds. The model we are using predicts that for a step in
voltage input $u$, that the angular velocity of the motor can be expressed as 

$$\omega(t) = \omega_{ss}\left(1-e^{-\tau/t}\right) $$ 

where $\omega_{ss}$ is a special quantity known as the steady-state velocity and $\tau$ is our 
time constant, or how long it takes the speed to be about 63% of the steady-state velocity. See, 
this equation predicts that if you give $\omega$ enough time at a given input, the motor will reach 
a state of equilibrium and the velocity will remain constant. This is incredibly important for our 
identification protocol because it allows our [model relationships](https://github.com/tyler-bartunek/ShoeBot/wiki/Traditional-DC-Motor-Model) to become

$$\frac{V}{\omega_{ss}} = \frac{i_{ss}}{\omega_{ss}}R + K$$
$$b\omega_{ss} + c = Ki_{ss}$$

since our current $i$ also achieves steady-state at this time. If you look at these two equations,
you might notice two things, and the exact order will vary from person to person. One of them
is that these are _linear equations_, or equations of the form $y=mx+b$. This means that if we 
know the current, voltage, and speed in that steady-state condition, we can use _linear regression_
to get $R, K, b$, and $c$ basically for free. Which brings us to the other thing you may have
noticed about those equations: $J$ disappeared. This is a big problem, because we need $J$ for 
the centralized controller in the core system to compute the per-motor commands. 

To get $J$, we need to rely on one more equation that can be derived from a thorough understanding
of algebra and differential equations. We won't go into the details here, but the interested reader 
can look first into Laplace transforms and transfer functions. 

The missing relationship is

$$\tau = \frac{JR}{bR+K^2}$$

implying that

$$J = \frac{bR+K^2}{R}\tau $$

Armed with these relationships, we can now go into the exact details of how these values were
obtained for each motor. 

### Parsing Steady-State and Time Constants
Something that can be a little tricky is extracting the steady-state speed and current, as well
as the time constant of the motor. The reason for this is noise, which is a particular problem
for speed measurements based on encoder readings because that calculation amplifies noise. 

For steady-state current, the solution is pretty simple: take the last 5 seconds or so of the 
command interval and take the average current during that time. Works really well. 

For speed, what you need to do is fit a line to the position data over that same last 5 seconds.
This will yield the best possible steady-state speed estimate for that command. 

Most tricky is the time constant, since this will likely be faster than the sampling rate of the 
ADS1115 can capture. For this, we turn to mathematics and our simplified system model. Specifically,
we know that 

$$\theta_k = \omega_{k}\Delta t + \omega_{k-1}$$

where the subscript k denotes the current time stamp, and k-1 the previous moment in time. Applying
some calculus, we get that

$$\theta(t) = \omega_{ss}\left[t-\tau\left(1-e^{-\tau/t}\right)\right] $$

and with algebra and acknowledging that $\tau$ is the final value of $\tau\left(1-e^{-\tau/t}\right)$, we get that

$$\tau = \lim_{t\to\infty} -\frac{\theta - \omega_{ss}t}{\omega_{ss}}$$

So take your encoder position measurements and your $\omega_{ss}$ estimate, multiply and divide accordingly,
and take the average of the last 5 seconds of the recording to yield an estimate for $\tau$.

## Data Collection Setup
Below is provided a fritzing diagram of the electrical setup for the motor characterization data collection,
with the encoder lines and wall wart connections omitted to clarify things. <br>

<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/motor_characterization_fritzing_diagram.png" alt="Motor Fritzing" width="1000" align = "center"/>

Here you can see the ADS1115 connected to get a voltage measurement across the shunt resistors, each with a value of 1 Ohm. These resistors are 
set in parallel to achieve a target equivalent resistance of 0.25 Ohms, though for exactness I measured the resistance of each 5 times using a
digital multimeter and computed the equivalent resistance using the averages of the measurements for each resistor. 

**Crucial detail: shunt resistance is placed in series with the low end of the motor, the ADS1115 will be fried if you connect it to the high end. For "forward" motion, the screw terminal motor output immediately adjacent to power input should be the high-side.**
 
### Arduino Code
In the provided Arduino code for motor characterization, please observe the following pinouts:

| Pin | Connection |
|-----|------------|
| 2 | Encoder Channel |
| 3 | Encoder Channel |
| 6 | IN1 |
| 9 | IN2 |
| A4 | SDA |
| A5 | SCL |

This Arduino code executes the following finite state machine to automatically run through a cell of the characterization protocol design.

<img src="https://github.com/tyler-bartunek/KICK-Robot/blob/main/images/wiki/MotorStateMachine.png" alt="Motor Fritzing" width="1000" align = "center"/>

**Detailed breakdown of this state machine coming soon**

## Post-Processing 
**Description coming soon**

## Uncertainty Propagation
All of our measurements are going to come with some degree of uncertainty, which in turn creates
uncertainty in our results from linear regression. This means that, while our regression gave us
the least biased possible estimates of _R_, _K_, _b_, and _c_, there is still some uncertainty 
surrounding those estimates. In fact, the uncertainty around K actually should factor in to our
calculation of b and c as well. This, paired with the uncertainty observed in $\tau$, suggests that
we need an identification protocol that can properly balance the uncertainty in all of our parameters.

Additionally, we need something that can account for the variability from one motor to another that can
be observed in the plot for $Ki_{ss}$ vs $\omega_{ss}$ below, with angular velocity measured in rad/s.

<img src="https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/bc_fit.SVG" alt="BC_fit" width="1000" align = "center"/>

Enter Bayesian hierarchical linear regression and PyMC. 

**Extended description coming soon**