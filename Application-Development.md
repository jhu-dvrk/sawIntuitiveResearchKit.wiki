# Introduction

The dVRK software stack is meant to be as open as possible so it can be integrated in an end-user application.  Once you've configured your subset of dVRK arms to use in your console.json, by default the dVRK console class will automatically setup some Qt widgets for visual debugging as well as some ROS topics, services and tf2 transforms.  This is described in the [Software Architecture](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Software-Architecture) page.

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-standard.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-standard.png" width="450"></a>

# Using ROS (1 or 2, sockets, OpenIGTLink)

## ROS 1

The simplest way to write an application on top of the dVRK console is to use ROS.  The default ROS node `dvrk_robot dvrk_console_json` exposes most of the dVRK features as topics.  The API is described in the [dVRK API 2.x](/jhu-dvrk/sawIntuitiveResearchKit/wiki/API-2.x).

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-ROS-teleop.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-ROS-teleop.png" width="650"></a>

Pros:
* There is no need to understand the internal dVRK components nor learn anything about [cisst](https://github.com/jhu-cisst/cisst/wiki)
* You can use any programming language ROS supports, C++, Python, Java...
* If you're using either Python or Matlab, we also provide some libraries to simplify your code:
  * [CRTK Python client](https://github.com/collaborative-robotics/crtk_python_client)
  * [CRTK Matlab client](https://github.com/collaborative-robotics/crtk_matlab_client)
* Your application will be a different process.  It can even run on a different computer so the computing load will not impact the dVRK console.  This might actually be a required if your application is very CPU or IO intensive.
* Since you're using ROS, you can `rosbag` everything for further data analysis or debugging.

Cons:
* Since ROS is a middleware, there is a performance drop due to the serialization, sending and de-serialization of your messages.  This is somewhat relative:
  * You can close the loop at 500Hz or more if your client is written in C++ or Python.  Matlab might not be able to sustain frequencies that high.
  * The will be some added latency.  We paid special attention to use ROS messages with a header so you can at least rely on the `timestamp` to figure out when the data was generated.

## Notes

* By default the dVRK console publishes both synchronous (events) and asynchronous data (state).  Events are published as fast as possible.  State data (such as `measured_js`...) is published periodically.  By default the dVRK console publishes data at 100Hz (10ms).  This can be increased using the `-p` command line argument.  Publishing at a higher rate will reduce the average latency.  By default the dVRK arm components are running at 1.5KHz so it doesn't make any sense to publish at a higher rate.

* We provide a full fledge dVRK client API for both Python (`import dvrk`) and Matlab (`dvrk.`).  These are very convenient for quick testing and sending commands from an interpreter but they come at a cost.  To provide all the possible features, these dVRK clients have to subscribe to all the dVRK topics and this will definitely slow down your interpreter.  This is specially true for the Matlab client 


## ROS 2, sockets (JSON), IGTL

# Using cisst/SAW components

## Derived components

## Generic components

### Alternate hardware

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-ForceDimension.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-ForceDimension.png" width="450"></a>

### ROS component

Showing PSM over ROS coming from dVRK but could be any other device as long as the ROS topics are the same.  A bit harder to debug since mismatch in topic names are not reported as opposed to dynamically loaded components.

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-PSM-from-ROS.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/component-options/dVRK-component-PSM-from-ROS.png" width="450"></a>
