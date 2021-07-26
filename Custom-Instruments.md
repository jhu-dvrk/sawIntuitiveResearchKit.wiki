# Introduction

There are a couple of reasons why someone would want to define their own instrument parameters:
* New mechanical design
* Using an existing instrument but change it's behavior (e.g. change control point, depth limit)

:warning:: Make sure you know what you're doing when modifying instrument definition files.  This can lead to unexpected motions on the manipulators and physical damage.
 
# Main files

Some examples are provided under `share/jhu-dVRK/custom-tool`.  The main files are:
* Console file: 

# Examples

## Change the control point

## Change jaw's angles and torque

## Change the 

## New mechanical design

* Define virtual links at end of kinematic chain with less than 6 dofs so the numerical solver can find a solution for inverse kinematics 
* Coupling matrix must be invertible
* Define DH with dummy virtual joints