# Introduction

The dVRK software stack is meant to be as open as possible so it can be integrated in an end-user application.  Once you've configured your subset of dVRK arms to use in your console.json, by default the dVRK console class will automatically setup some Qt widgets for visual debugging as well as some ROS topics, services and tf2 transforms.  This is described in the [Software Architecture](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Software-Architecture) page.

# Using ROS (1 or 2, sockets, OpenIGTLink)

## ROS 1

The simplest way to write an application on top of the dVRK console is to use ROS.  The default ROS node `dvrk_robot dvrk_console_json` exposes most of the dVRK features as topics.  The API is described in the [dVRK API 2.x](/jhu-dvrk/sawIntuitiveResearchKit/wiki/API-2.x).

![Overview](/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-standard.png)

## Notes

* period to publish
* python and matlab clients - use CRTK directly


## ROS 2, sockets (JSON), IGTL

# Using cisst/SAW components

## Derived components

## Generic components

### Alternate hardware

### ROS component