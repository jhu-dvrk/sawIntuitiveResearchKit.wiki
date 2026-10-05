

For all projects that impact the dVRK software stack (i.e. sawIntuitiveResearchKit or dvrk-ros), proper tickets/issues should be created on github.

# Control

## Velocity control
Add special mode to PID to servo torque based on current velocity or any better approach.  In arm class, add code to convert cartesian velocities (likely in body frame) to joint velocities and use PID interface to control joint velocities.  Add ROS topics for this new feature.<br>
**[New feature, core C++]**

## Better use of MTM redundancies
Positioning the wrist in effort mode, see [#2](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/issues/2)<br>
Taking advantage of the symmetry of the master gripper and maximize the joint space overlap with PSM, see [#56](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/issues/56).<br>
After 1.7, code was introduced to optimize the 4th joint of MTM (platform) when in free moving mode.  This is still work in progress for IK.<br>
**[New feature, core C++]**

## Better PSM teleoperation
Take joint PSM limits into account and provide force feedback on MTMs.<br>
Evaluate a different control, we currently use absolute positions since the follow mode started.  Maybe using relative motions since last command (incremental positions and/or velocities) would reduce the likelihood of jumps in the cartesian space.<br> 
**[Improvement, core C++]**

## Trajectory generation
We should add support for trajectories in cartesian space, maybe interpolation position/Euler angles.<br>
**[Improvement, core C++]**

## Support for ROS MoveIt!
We could provide an interface accepting ROS Trajectory messages (http://docs.ros.org/jade/api/trajectory_msgs/html/msg/JointTrajectory.html), we already have the `joint_state` so that should be enough for joint space.  I'm not totally sure what would be needed for cartesian trajectories but I assume a better integration with TF is required.  The joint space trajectories shouldn’t be too hard to code on the C++ side, take a list of points (PT and/or PVT) and use the existing robQuintic code to implement a trajectory following mode.  There will be a need to spec a cisstParameterTypes message and add the conversion method from ROS to cisst.  An alternative solution would be to use a separate ROS node that would rely on the ros controller "FollowJointTrajectory", the communication with the dVRK can be done by re-implementing a hardware (HW) abstraction using ROS topics.<br>
**[New feature, core C++, ROS]**

## Motorized 3D camera
For dVRK users (i.e. users who don't have a full da Vinci), alternative arm with stereo head.<br>
Maybe a simple pan/tilt camera with ROS interface controllable from MTMs?  In any case, we should include a mechanism to report the position of the PSMs with respect to the camera.  In the case of a pan/tilt, the orientation is really what we are after.

# Applications

## Potentiometer and DH calibration
We have a procedure to calibrate the scales but we're missing many offsets, the only one handled for now are the last 4 on PSMs.  Can we find a way to calibrate the pots on MTMs, ECM and first 3 on PSMs?<br>
Develop a procedure to collect 3D positions both based on a tracking system (likely optical) and based on encoders and then identify the ideal DH parameters.  JHU had a high school student working on similar project during summer '16.<br>
**[New feature, ROS, ...]**

