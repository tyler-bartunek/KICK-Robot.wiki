## Contents
- [Overview and Derivation](#overview-and-derivation)
- [A Simplifying Assumption](#a-simplifying-assumption)

## Overview and Derivation
Traditionally, a DC motor model would look like

<img src = "https://github.com/tyler-bartunek/ShoeBot/blob/main/images/wiki/Motor_Model_Diagram.svg" alt="Motor Model" width="750" align = "center">

On one side of this model, it looks at the electrical characteristics such as the electrical resistance of the armature windings on the rotor,
as well as the resulting inductance that comes from the act of coiling the wire. It also models the emf that is generated as the 
rotor turns as proportional to the speed of the rotor. 

On the other side of this model, it looks at the mechanical properties. This would include the inertia _J_ of the rotor as well as 
friction terms _b_ and _c_, which are constants describing viscous damping $b\omega$ in the motor as well as Coulomb friction $c\mathbf{sgn}(\omega)$. 

To obtain the dynamic equations for this model, on the electrical side we apply Kirchoff's voltage law to the loop to obtain
$$V - iR - \frac{di}{dt}L = K\omega $$

and Newton's second law of motion to the mechanical portion to obtain
$$J_{tot}\frac{d\omega}{dt} + b\omega + c\mathbf{sgn}(\omega) = Ki$$

Here, _K_ is both the back emf constant of the motor as well as the torque constant, which are terms that connect the electrical and mechanical
behavior of a motor. As long as we stay in SI units (V, A, radians), these are equivalent numerically, hence why no distinction
is being made here between the back emf and torque constants.

## A Simplifying Assumption
Using this full model would require identifying $R,K,b,c,J$, and $L$. There are techniques that will get you each of these parameters, and
some require specialized equipment or high-fidelity current monitoring to get insights into $L$. However, in many cases, the juice isn't 
worth the squeeze because we are often more interested in relatively long-term behavior of the motor, not just the transients that are often
over on the order of milliseconds. 

So, in practice, and in particular for the setup of the wheels module where there typical operation would not even give us insight into the 
current draw at the necessary fidelity to identify or even use $L$, we neglect it. Under these conditions, the equations become 

$$V - iR = K\omega $$
$$J_{tot}\frac{d\omega}{dt} + b\omega + c\mathbf{sgn}(\omega) = Ki$$