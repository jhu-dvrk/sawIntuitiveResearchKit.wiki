Tested on Ubuntu 20.04 with ROS 2 Foxy

## Questions

Is this needed? `sudo apt install python3-rosdep2`
## ROS install

```sh
sudo apt install python3-vcstool
```

## Install cisst/SAW libraries and components without ROS dependenciessudo apt install python3-vcstool

Building and installing Debian packages.  This step requires `sudo` privileges.
```sh
git clone https://github.com/jhu-cisst/cisst-saw --recursive
cd cisst-saw
git checkout devel
git submodule foreach git checkout devel
git submodule foreach git pull origin devel
git submodule foreach git submodule init
git submodule foreach git submodule update
```

Then to build the Debian packages:
```sh
cd packaging
./generate-packages.sh
```
At end of script, do not remove Debian packages

## Compile cisst/SAW components with ROS dependencies

Create your ROS 2 workspace:
```sh
source /opt/ros/foxy/setup.bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

Get main repositories, ideally using `vcs` in future (from Python package vcstool).
```
repositories:
  cisst_msgs:
    type: git
    url: git@github.com:jhu-cisst/ros2_cisst_msgs.git
    version: main
  cisst_ros2_bridge:
    type: git
    url: git@github.com:jhu-cisst/cisst_ros2_bridge.git
    version: main
  cisst_ros2_crtk:
    type: git
    url: git@github.com:jhu-cisst/cisst_ros2_crtk.git
    version: main
  crtk_msgs:
    type: git
    url: git@github.com:collaborative-robotics/ros2_crtk_msgs.git
    version: main
  dvrk_robot:
    type: git
    url: git@github.com:jhu-dvrk/dvrk_robot_ros2.git
    version: main
```

If you have all the repositories you need in `src`, you can initialize/update your vcs configuration using `vcs export | vcs import`.

Compile:
```sh
colcon build
source ~/ros2_ws/install/setup.bash
```
**Note:** `colcon build` is not as smart as `catkin build`, you need to be in `src` to build.  Do not try to build in another sub-directory in your workspace, colcon will create a new set of `build`, `install` and `log` directories.  `catkin build` recursively look in parent directories until it finds the workspace root.
 
## Python stuff

```sh
sudo apt install python3-pykdl
```
