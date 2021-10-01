<!--ts-->
   * [Introduction](#introduction)
   * [Using the RCM point](#using-the-rcm-point)
      * [Introduction](#introduction-1)
      * [Requirements.](#requirements)
      * [Procedure](#procedure)
      * [Extra points for the community <g-emoji class="g-emoji" alias="trophy" fallback-src="https://github.githubassets.com/images/icons/emoji/unicode/1f3c6.png">🏆</g-emoji>](#extra-points-for-the-community-trophy)

<!-- Added by: anton, at: 2021-07-23T15:27-04:00 -->

<!--te-->

# Introduction

Please read the "Potentiometers" section from the [Calibration page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Calibration) for the overall motivation.

Potentiometer offset calibration is crucial to get the best possible accuracy for all dVRK manipulators.  Amongst the different dVRK manipulators (MTMs, PSMs and ECM), we should pay special attention to the PSM accuracy since the reported position is often used for research projects going from machine learning to autonomous motion.

The PSM has 7 actuators, corresponding to 6 joints used for the kinematic chain and one extra to control the jaws:
* Actuators 1 and 2 correspond to the first two joint of the kinematic chain.  Errors in zero position for these actuators will lead to a "rocking" of the reference frame around the RCM point and shouldn't affect the relative accuracy of the PSM.  Since most applications would require some kind of registration of the PSM with respect to the task's coordinate system, the registration method should compensate for these errors.  Therefore we're going to ignore these for now.
* Actuator 3 corresponds to the instrument insertion stage (roughly up/down translation).  There is no obvious mechanical way to identify where the joint should be when set to zero.  Errors on the third potentiometer offset will lead to a spherical deformation of the cartesian space.  For example, a straight line would be measured as an arc.  This is the issue we're going to address here.
* Actuators 4 to 7 correspond to the last 3 joints of the kinematic chain and the jaws.  There is an easy solution for these described in the main [calibration page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Calibration).

# Using the RCM point

## Introduction

The main idea is to use the fact that the insertion stage controls the distance to the RCM point (Remote Center of Motion, aka fulcrum point) of the PSM.  So if we can attach an instrument to the PSM and position the joint 3 so that a given feature of said instrument is positioned on the RCM, motions on the first 2 joints should not affect the absolute position of said feature.  In other words, if the depth is *incorrect* (based on potentiometer #3 offset), moving the PSM along joint 1 or 2 will make the feature on the instrument move along a curved surface.

For this procedure, the idea is to insert an instrument and let the PSM rock back and forth around the first joint (side to side) while monitoring the absolute position of a given feature on the instrument.
  * For the feature, we picked the first axis of the endo-wrist (joint 5).  It is a pretty easy axis to locate and it is rigidly attached to the shaft so its distance to the RCM point is only affected by the 3rd actuator.  The fourth joint (rotation along the shaft) can be used to align the 5 joint's axis with the first joint's axis (90 degree rotation from 0)
  * To track the absolute 3D position of the feature, we recommend to use a camera on a tripod connected to your computer.  This way you can place some "marker" on your screen and make sure the feature is not moving
  * To determine the range of the rocking motion, the script provided will first let the user rock the PSM by hand and record the minimum and maximum values one can used for the first joint.  This is so each group can adjust the range of motion to the amount of free space around their PSM.
  * Finally, while the arm is rocking back and forth, the user can adjust the depth offset using the keys `+`/`-`

Since a picture is worth a thousand words, we provide a short [video describing the procedure](https://youtu.be/jejdnB8irSA).
 
## Requirements.

* dVRK 2.0 + ROS
* A working console file for the PSM you need to calibrate
* A camera on a tripod or fixed mount is recommended.  A basic USB web camera will do fine.  For linux, most USB cameras can be used with `tvtime`
* An 8mm da Vinci Classic instrument (e.g. Large Needle Driver, DeBakey, Micro Forceps...).  The procedure won't work with S instruments since they are too long (see [instrument](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Tool-Generations) page)
* An alternative to the cannula to keep the instrument aligned with the RCM point.  Unfortunately the cannula covers the RCM point so one can't visually track the feature with it.  You can use a rubber band as demonstrated in the video or even better, 3D print a support: https://github.com/jhu-dvrk/dvrk-cannulas

## Procedure

* Make sure `roscore` is running
* Start console with -C option!  For example:
   ```sh
   roscd dvrk_config
   qlacommand -c close-relays
   rosrun dvrk_robot dvrk_console_json -j <my-config-dir>/console-PSM1.json -C
   ```
   Replace `<my-config-dir>` and `PSM` name for your configuration.
* Home the PSM and make sure a dVRK supported Classic 8mm instrument is inserted
* Start your camera and position it so you have a close view of the RCM point.  Then run `tvtime` in a second terminal to get the video feed on your dVRK computer (or another computer if you prefer)
* In a third terminal, launch the calibration script with the `sawRobotIO1394-PSMx-xxxxx.xml` corresponding to your PSM, something like:
   ```sh
   roscd dvrk_config/<my-config-dir>
   rosrun dvrk_robot dvrk_calibrate_potentiometer_psm.py -a PSM1 -c sawRobotIO1394-PSMx-xxxxx.xml
   ```
* Follow the script instructions to find the maximum range of motion for your PSM.  This step is required to accommodate PSMs installed in tight spaces and avoid collisions
* As soon as you press `d` (for *done*), the PSM will move briskly to the starting position for the rocking motion and then rock back and forth around the first joint
* Place a dummy window/marker on top of feature on video and place it as close as possible to the current position of the axis 5 of the instrument (see [YouTube video](https://youtu.be/jejdnB8irSA)).  You can use a post-it tacked on your monitor too...
* If the axis 5 is moving along an arc with a downward opening, the offset is too small so press `+` in the script's terminal to adjust it.  If the motion is along an arc with upward opening, the offset is too big, press `-` to adjust it.
* Once you found the offset that minimizes the amount of motion for the joint 5's axis, press `d`
* Save, optionally compare the two files using something like `meld sawRobotIO1394-PSM1-28007.xml-new sawRobotIO1394-PSM1-28007.xml` and finally copy the `-new` file over old config file
* The script suggest to reboot your dVRK controller.  This is not necessary if your remembered to use the `-C` option for the `dvrk_console_json` (introduced with dVRK 2.0.1)
* Restart your dVRK console application using -C option and repeat the steps above.  Ideally you shouldn't have to adjust the offset

## Extra points for the community :trophy:

* Automate the process using blob tracking to locate the joint 5's axis