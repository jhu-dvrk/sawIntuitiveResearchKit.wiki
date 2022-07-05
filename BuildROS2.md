# dVRK ROS 2

## Introduction

As of December 2021, this code hasn't been tested extensively.  We welcome any feedback.

The following has been tested on Ubuntu 20.04 with ROS 2 Galactic.

## ROS 2 and extra packages

Install ROS 2 following instructions from www.ros.org.  The following two packages might not be installed by default:
```sh
sudo apt install python3-vcstool python3-colcon-common-extensions
```

For cisst/SAW and dVRK, you will also need the following Ubuntu packages:
* Ubuntu 20.04:
  ```sh
  sudo apt install libxml2-dev libraw1394-dev libncurses5-dev qtcreator swig sox espeak cmake-curses-gui cmake-qt-gui git subversion gfortran libcppunit-dev libqt5xmlpatterns5-dev
  ```
* Ubuntu 22.04:
  ```sh
  sudo apt install libxml2-dev libraw1394-dev libncurses5-dev qtcreator swig sox espeak cmake-curses-gui cmake-qt-gui git subversion gfortran libcppunit-dev libqt5xmlpatterns5-dev gfortran-9
  ```

## Compile cisst/SAW components with ROS dependencies

Create your ROS 2 workspace and clone all repositories using `vcs`.  This step assumes you have already pushed your public ssh key to github (see https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
```sh
source /opt/ros/galactic/setup.bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
vcs import --input https://raw.githubusercontent.com/jhu-dvrk/dvrk_robot_ros2/main/dvrk.vcs --workers 1 --recursive
```
:warning: The URL used as input for `vcs import` might be different based on which branches you're using.

:warning: From time to time github will refuse the connection.  You can try to relaunch the `vcs import` command over and over until all repositories are pulled.

:warning: if you forgot the `--recursive` option, go in `~/ros2_ws/src/cisst-saw/sawRobotIO1394` and run `git submodule init; git submodule update` (this is to pull the "AmpIO" code).

Compile using `colcon`:
```sh
colcon build
source ~/ros2_ws/install/setup.bash
```
**Note:** `colcon build` is not as smart as `catkin build`, you need to be in `src` to build.  Do not try to build in another sub-directory in your workspace, colcon will create a new set of `build`, `install` and `log` directories.  `catkin build` recursively look in parent directories until it finds the workspace root.
 
## Python stuff

```sh
sudo apt install python3-pykdl
```

## Useful commands

* Run the dVRK console: `ros2 run dvrk_robot dvrk_console_json`
* List topics: `ros2 topic list`
* RViz: `ros2 run rviz2 rviz2`
* tf2 to pdf: `ros2 run tf2_tools view_frames` (then `evince frames.pdf` to view)
