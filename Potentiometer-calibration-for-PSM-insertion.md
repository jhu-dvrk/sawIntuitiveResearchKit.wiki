# Introduction

Please read the "Potentiometers" section from the [Calibration page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Calibration) for the overall motivation.

Potentiometer offset calibration is crucial to get the best possible accuracy for all dVRK manipulators.  Amongst the different dVRK manipulators (MTMs, PSMs and ECM), we should pay special attention to the PSM accuracy since the reported position is often used for research projects going from machine learning to autonomous motion.

The PSM has 7 actuators, corresponding to 6 joints used for the kinematic chain and one extra to control the jaws:
* Actuators 1 and 2 correspond to the first two joint of the kinematic chain.  Errors in zero position for these actuators will lead to a "rocking" of the reference frame around the RCM point and shouldn't affect the relative accuracy of the PSM.  Since most applications would require some kind of registration of the PSM with respect to the task's coordinate system, the registration method should compensate for these errors.  Therefore we're going to ignore these for now.
* Actuator 3 corresponds to the instrument insertion stage (roughly up/down translation).  There is no obvious mechanical way to identify where the joint should be when set to zero.  Errors on the third potentiometer offset will lead to a radial deformation of the cartesian space.  For example, a straight line would be reported as an arc.  This is the issue we're going to address here.
* Actuators 4 to 7 correspond to the last 3 joints of the kinematic chain and the jaws.  There is an easy solution these described in the main [calibration page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Calibration).

# Using the RCM point


