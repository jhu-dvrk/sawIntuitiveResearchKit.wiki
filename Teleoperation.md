# Introduction

The dVRK teleoperation components (`mtsTeleOperationPSM` and `mtsTeleOperationECM`) are provided as examples of dVRK applications.  As much as we would like to have an implementation as good as the teleoperation provided by Intuitive Surgical on their clinical systems, this is not (yet) the case.

If you need to write a new teleoperation logic or build upon the existing one, take a look at the [Application Development page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Application-Development).  Using the current implementations as base classes will allow you to focus on the teleoperation itself while all the state transitions can be inherited from the base class but you can also write one from scratch.

## PSM teleoperation

### Behavior

The current implementation primarily attempts to mimic the teleoperation implemented on the Intuitive Surgical Inc (ISI) clinical systems. The MTM motion (input) is divided in 3 components:
* Position: the 3D position of the MTM is used to compute a *relative* translation applied to the PSM position.  Since it is relative, it can be scaled and clutched to compute the PSM position.
* Orientation: the 3D orientation of the PSM with respect to camera should always match the orientation of MTM with respect to the surgeon's display.  Therefore the orientation is *absolute* and there is no rotation to be applied to the MTM orientation to compute the PSM orientation (note that there is a rotation offset that we will describe later).  Maintaining the orientation absolute is possible because the MTM wrist is motorized.  When the user is not driving the PSM (either they're not present or pressing the clutch pedal), the MTM orientation should move to match the PSM one.  When the user is actually teleoperating ("following" or "follow mode"), it's the opposite: the PSM orientation should move to match the MTM one.
* Gripper and jaw angle: we expect a one-to-one relationship between the MTM gripper and the PSM jaws (if any on the instrument).  Ideally, a zero angle represents closed gripper and jaws.  We maintain a scale to match the maximum opening of the gripper with the jaws.  The scale is hardware dependent and we can't clutch the gripper so this an *absolute* relation between the MTM gripper and the PSM jaws.

### States

The dVRK teleoperation component maintains an internal state corresponding to the different stages of teleoperation:
* `DISABLED`: nothing to do, the teleoperation doesn't need to run
* `SETTING_ARMS_STATE`: in this state the teleoperation tried to "enable" and "home" the two arms, MTM and PSM (`state_command`) and monitors their operating states (`operating_state`).  If both arms are ready, the teleoperation component moves to the next state, `ALIGNING_MTM`.
* `ALIGNING_MTM`: at the point both arms are ready and the first thing the teleoperation has to do is make sure the MTM orientation matches the PSM one.  The PSM orientation (from `PSM/setpoint_cp`) is used along with the current MTM position (`MTM/setpoint_cp`) to compute the desired pose for the MTM.  We use a `move` command
* `ENABLED`:
* Clutch: 


* If the operator applies too much force on the MTM and mis-aligns the MTM, the teleoperation will not start (the error threshold can be found in `mtsIntuitiveResearchKit.h`).  A message is displayed in the Qt console indicating that the user should release their grip.
* When the operator uses the clutch to reposition their hands, the orientation on the MTM is locked so it will stay aligned to the PSM.
* If there is a camera and the camera can move, since the PSM position is defined with respect to the camera, the MTM orientation will change.

### Main limitations

* PSM's mechanical limits are not taken into account.  The teleoperation logic just sends a cartesian goal and doesn't check nor track if this position is reachable.  This leads to unexpected motion and PID tracking errors on the PSM when operating past the joint limits.
* There is no force feedback on the MTM to reflect errors in position on the PSM side (e.g. joint limits, obstacles...).
* The MTM doesn't fully take advantage of the extra degree of freedom to position the MTM arm away from the operator's hand (see issues [#25](/jhu-dvrk/sawIntuitiveResearchKit/issues/25) and [#56](/jhu-dvrk/sawIntuitiveResearchKit/issues/56)).


### Code

* [dVRK constants](/jhu-dvrk/sawIntuitiveResearchKit/blob/master/components/include/sawIntuitiveResearchKit/mtsIntuitiveResearchKit.h) (some related to PSM teleoperation)
* [Header file](/jhu-dvrk/sawIntuitiveResearchKit/blob/master/components/include/sawIntuitiveResearchKit/mtsTeleOperationPSM.h)
* [Code file](/jhu-dvrk/sawIntuitiveResearchKit/blob/master/components/code/mtsTeleOperationPSM.cpp)

### API

In general, see [configuration parameters (2.1)](https://dvrk.lcsr.jhu.edu/documentation/schemas/v2.1/dvrk-console.html#psm-teleops_items_configure-parameter).

* State:
  * The different states for the teleoperation components are defined in: [`mtsTeleOperationPSM.cpp`](/jhu-dvrk/sawIntuitiveResearchKit/blob/master/components/code/mtsTeleOperationPSM.cpp).
  * ROS topics: `MTMx_PSMy/operating_state`, `MTMx_PSMy/state_command`
* Scale:
  * The scale can be set per teleoperation pair or for all teleoperation components simultaneously via the console.   For most applications it probably makes sense to control the scale via the console.
  * ROS topics: `MTMx_PSMy/scale`, `MTMx_PSMy/set_scale`
* Ignoring jaws:
  * In some cases, it might be useful to not control the jaws (e.g. custom tools, tools with attached sensor over the jaws...).   When the user chooses to ignore the jaws, the teleoperation component will not try to match the jaws and gripper angles before engaging the follow mode.
  * Configuration parameter: `ignore-jaws`
* Lock translation:
  * This setting allows to lock the translation.  In this mode, the translation part of the MTM motion is ignored, the orientation is sent to the PSM.
  * ROS topics: `MTMx_PSMy/lock_translation` (`std_msgs::Bool`)
* Lock rotation:
  * This setting allows to lock the rotation.  In this mode, the orientation part of the MTM motion is ignored, the translation is sent to the PSM.  Furthermore the MTM rotation is locked (wrist).
  * ROS topics: `MTMx_PSMy/lock_orientation` (`std_msgs::Bool`)
* Align MTM:
  * This setting allows to disable/enable the absolute orientation.  When set to true, the teleoperation tries to align the MTM orientation to the PSM orientation (default on dVRK and and da Vinci clinical system).  When set to false, it allows *relative* orientation between the MTM and PSM.  This allows to clutch the orientation and can be used if the input devices doesn't have a large rotational space (e.g. when using a Phantom Omni as an alternate MTM). 
  * ROS topics: `MTMx_PSMy/align_mtm` (`std_msgs::Bool`)

### Selecting teleoperation pairs

On a clinical da Vinci system, there are usually 3 PSMs and only 2 MTMs.  So the user has to select which PSMs should be teleoperated at a given time (selected) and which one should be left alone (unselected).  The clinical system uses a menu (or buttons) on the console to set the configuration (e.g. MTMR will drive PSM1 and PSM3 while MTML will drive PSM2).  Then the operator can use a foot pedal to toggle the PSMs on the MTM configured to drive 2 PSMs.  For the da Vinci Classic and S, the operator had to do a "quick tap" on the clutch pedal.

In practice, for the dVRK, you can swap using the “Clutch” foot pedal if there are two PSMs controlled by a single MTM.  This is done using a “quick tap”, i.e. about 1/10 of a second tap on the clutch. This is similar to the Intuitive implementation on the clinical first two generations of daVincis.

To do a full swap, say from MTMR/PSM1 & MTML/PSM2 to MTMR/PSM2 & MTML/PSM1 you will need to use ROS topics.
The ROS topics are defined in https://github.com/jhu-dvrk/dvrk-ros/blob/master/dvrk_robot/src/dvrk_add_topics_functions.cpp#L41

We use the `diagnostic_msgs::KeyValue` which is a pair of strings to represent the MTM/PSM pair.

For example, if a user with two MTMs (MTML and MTMR) and two PSMs (PSM1 and PSM2) wants to swap the two PSMs while the application is running, they first have to declare all 4 possible combinations in the console JSON configuration file.  Then:
* In your case, you would start with:<br>
  Status: MTMR/PSM1 - MTML/PSM2
* Then use the topic `/dvrk/console/teleop/select_teleop_psm` with `MTMR/“”` (use empty string to free the MTMR)<br>
  Status:  MTMR/“" - MTML/PSM2
* Then assign PSM2 to MTMR: `/dvrk/console/teleop/select_teleop_psm MTMR/PSM2`<br>
  Status: MTMR/PSM2 - MTML/“”
* Finally assign PSM1 to MTML: `/dvrk/console/teleop/select_teleop_psm MTML/PSM1`<br>
  Status: MTMR/PSM2 - MTML/PSM1

While you’re changing the selected pairs, you should make sure your requests are valid and listen to the ROS topics:
* `/dvrk/console/teleop/teleop_psm_selected`
* `/dvrk/console/teleop/teleop_psm_unselected`

## ECM teleoperation

...