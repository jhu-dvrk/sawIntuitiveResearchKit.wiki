<!--ts-->
   * [Introduction](#introduction)
   * [Credit / Citation](#credit--citation)
   * [Links](#links)
      * [Community](#community)
      * [Core Software](#core-software)
      * [Software Ecosystem](#software-ecosystem)
      * [Hardware Ecosystem](#hardware-ecosystem)
   * [Updates](#updates)
      * [Firmware](#firmware)
      * [Software](#software)
   * [Acknowledgments](#acknowledgments)

<!-- Added by: anton, at: 2021-02-25T10:06-05:00 -->

<!--te-->

# Introduction

Documentation is now on [dvrk.readthedocs.io](https://dvrk.readthedocs.io).

![Full da Vinci system with dVRK controllers at the Johns Hopkins University (LCSR)](/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/general/full-daVinci-B08-03-2021.png)

The sawIntuitiveResearchKit folder provides several example applications for controlling the Research Kit for the da Vinci System using the [IEEE-1394 (FireWire) controller](http://jhu-cisst.github.io/mechatronics/). The picture above shows a full da Vinci system at JHU that uses the dVRK controllers.

October 31, 2023: The picture below shows some Halloween fun!

![Happy Halloween!!](/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/general/HalloweenJHU-2023.jpg)

# Credit / Citation

Moved to https://dvrk.readthedocs.io

# Links

## Community

* [News](/jhu-dvrk/sawIntuitiveResearchKit/wiki/News) from the dVRK community
* [Groups](https://dvrk.readthedocs.io/main/pages/introduction/groups.html) and deployment timeline
* [Videos](https://dvrk.readthedocs.io/main/pages/references/videos.html) of the dVRK in action
* [Publications](https://dvrk.lcsr.jhu.edu/publications/index.html)
* Resources:
  * Intuitive Foundation: http://www.intuitive-foundation.org/dvrk/ (includes online applications to get retired da Vinci components from Intuitive Surgical)
  * github discussions: https://github.com/jhu-dvrk/sawIntuitiveResearchKit/discussions
  * Private Google group: https://groups.google.com/d/forum/research-kit-for-davinci and research-kit-for-davinci@googlegroups.com (**for dVRK owners only**; use the Google group web page to request membership, don't forget to mention your group/university so the group admin can identify you)
  * Private Intuitive Surgical hardware wiki: http://research.intusurg.com/dvrk (**for dVRK owners only**)
  * Private Slack channel JHU dVRK: https://jhudvrk.slack.com/ (deprecated)
  * *cisst* libraries: http://github.com/jhu-cisst/cisst/wiki
  * Johns Hopkins University Mechatronics: http://jhu-cisst.github.io/mechatronics
  * List of all JHU LCSR Software: http://jhu-lcsr.github.io/software/

## Core Software

The software applications use some or all of the following [cisst](https://github.com/jhu-cisst/cisst/wiki)/SAW components (and Qt widgets):
* [mtsRobotIO1394](https://github.com/jhu-saw/sawRobotIO1394) - interface to IEEE-1394 (FireWire) controller boards
* [mtsPID](https://github.com/jhu-saw/sawControllers) - PID controller used for MTM and PSM robots
* [mtsTeleoperation](https://github.com/jhu-saw/sawIntuitiveResearchKit) - Teleoperation components
* [mtsTextToSpeech](https://github.com/jhu-saw/sawTextToSpeech) - Text to speech component (for warning and error messages)

Github build status:
* ROS 2 main: [![Ubuntu 22.04 ROS Humble main](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-22-04-ros-humble-main.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-22-04-ros-humble-main.yaml) [![Ubuntu 24.04 ROS Jazzy main](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-24-04-ros-jazzy-main.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-24-04-ros-jazzy-main.yaml) [![Ubuntu 26.04 ROS Lyrical main](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-26-04-ros-lyrical-main.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-26-04-ros-lyrical-main.yaml)
* ROS 2 devel: [![Ubuntu 22.04 ROS Humble devel](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-22-04-ros-humble-devel.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-22-04-ros-humble-devel.yaml) [![Ubuntu 24.04 ROS Jazzy devel](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-24-04-ros-jazzy-devel.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-24-04-ros-jazzy-devel.yaml) [![Ubuntu 26.04 ROS Lyrical devel](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-26-04-ros-lyrical-devel.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/ubuntu-26-04-ros-lyrical-devel.yaml)
* Without ROS — main: [![Windows latest main](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/windows-latest-main.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/windows-latest-main.yaml) [![macOS latest main](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/macos-latest-main.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/macos-latest-main.yaml)
* Without ROS — devel: [![Windows latest devel](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/windows-latest-devel.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/windows-latest-devel.yaml) [![macOS latest devel](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/macos-latest-devel.yaml/badge.svg)](https://github.com/jhu-dvrk/dvrk-github-workflow/actions/workflows/macos-latest-devel.yaml)

The core components are written in C++ and can be compiled on most OSs (Linux, Windows, MacOS).  Before the release of the dVRK software 2.0 and firmware 7, FireWire (more specifically `libraw1394`) was required to communicate with the dVRK controllers so it made little or no sense to compile on dVRK on anything but Linux.  We now support UDP over Ethernet Link Local so it is now possible to control the dVRK using Windows or MacOS. This being said, we rely heavily on ROS for most applications so it makes a lot more sense to keep using Linux and more specifically Ubuntu.

A [ROS 1](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/CatkinBuild) interface is available via [mtsROSBridge](https://github.com/jhu-cisst/cisst-ros) base class and [dVRK ROS programs and files](https://github.com/jhu-dvrk/dvrk-ros).  [ROS 2](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/BuildROS2) is supported but not as extensively tested.

## Software Ecosystem

Several groups have developed software modules that integrate with the dVRK and may be useful to others in the community. Many of these software modules use ROS to interface to the dVRK.

### Simulators
* [Asynchronous Multi-Body Framework (AMBF)](https://github.com/WPI-AIM/ambf) - dynamic simulator developed at Worcester Polytechnic Institute (WPI); includes models of the dVRK manipulators and interfaces to the dVRK hardware (e.g., to use MTMs as input devices).
* [V-Rep Simulator for the dVRK](https://github.com/unina-icaros/dvrk-vrep) - V-Rep simulator developed at University of Naples.
* [ATAR](https://github.com/neemoh/ATAR) - Bullet based dynamic simulator developed at Politecnico di Milano.

### Machine Learning
* [dVRL](https://github.com/ucsdarclab/dVRL) - reinforcement learning environment, based on V-Rep, developed at University of California, San Diego.
* [AMBF-RL](https://github.com/WPI-AIM/ambf_rl) - reinforcement learning environment, based on AMBF, developed at Worcester Polytechnic Institute (WPI).
* [UnityFlexML](https://gitlab.com/altairLab/unityflexml) - machine learning environment, based on Unity 3D, developed at University of Verona.
* [SurRoL](https://github.com/med-air/SurRoL) - reinforcement learning environment, based on PyBullet, developed at The Chinese University of Hong Kong.

### Mixed Reality
* [dVRK-XR](https://github.com/jhu-dvrk/dvrk-xr) - mixed reality visualization, based on Unity 3D, developed at Johns Hopkins University; interfaces to dVRK via UDP or ROS.

### High Level Control
* [Mesh based virtual fixtures](https://github.com/mli0603/PolygonMeshVirtualFixture) - haptic feedback with Slicer visualization, via [OpenIGTLink](https://github.com/jhu-saw/sawOpenIGTLink), developed at Johns Hopkins University.

### Data Recording/Playback
* [DVRK_RecordAndPlayback](https://github.com/careslab/DVRK_RecordAndPlayback) - data recording and playback developed at Wayne State University.

### Autonomous Camera Control
* [autocamera](https://github.com/careslab/autocamera) - autonomous camera control developed at Wayne State University.

### Computer Vision - TBD
* Instrument tracking
* Stereo reconstruction

## Hardware Ecosystem

Several groups have developed hardware components that integrate with the dVRK and may be useful to others in the community.

### Force Sensors

* [Instrument force sensor](https://github.com/enhanced-telerobotics/RMIS_force_sensor/) - Force sensor for instrument, described [here](https://www.mdpi.com/1424-8220/23/11/5230), developed at Stanford University.

* [MTM force sensor](https://bitbucket.org/RoboticsControlLab/davincimtmforcesensor/src/master/) - Force sensor for MTM, described [here](https://doi.org/10.1109/LRA.2020.2970944), developed at University of British Columbia.


# Updates

## Firmware

Firmware version 6, 7 or 8 is now required (dVRK 2.0+), please upgrade your firmware to 7 or 8 unless you want to use the software versions 1.7.x and 2.x simultaneously.  Version 7 adds support for Ethernet/UDP for [FPGA 2+](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Board-Versions) and many [other changes](https://github.com/jhu-cisst/mechatronics-firmware/compare/Rev6...Rev7). Version 8 adds support for [FPGA 3+](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Board-Versions) and for other controllers (DQLA and DRAC in addition to QLA).
See https://github.com/jhu-cisst/mechatronics-firmware/wiki/FPGA-Program for step-by-step instructions to upgrade your firmware.

## Software

* *January 2026:* Version 2.4.0 released
  * ROS2 Jazzy on Ubuntu 24.04 is now the recommended platform!
  * [sawIntuitiveResearchKit](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/blob/main/CHANGELOG.md) (main dVRK code and ROS nodes)
* *January 2025:* Version 2.3.1 released
* *August 2024:* Version 2.3.0 released
* *December 2023:* Version 2.2.1 released
* *November 2023:* Version 2.2.0 released
* *August 2021:* Version 2.1.0 released
* *April 2021:* Version 2.0.0 released
* *July 2019*: Version 1.7.1 released
* *April 2019*: Version 1.7.0 released
* *May 2018*: Version 1.6.0 released
* *November 2017*: Version 1.5.0 released
* *August 2016*: Version 1.4.0 released
* *January 2016*: Version 1.3.0 released
* *October 2015*: Version 1.2.0 released
* *April 2015*: Version 1.1.0 released
* *April 2014*: Moved to GitHub
* *May 2013*: Initial Public Release

# Acknowledgments

Moved to https://dvrk.readthedocs.io
