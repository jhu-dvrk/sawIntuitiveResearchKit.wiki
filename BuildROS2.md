# dVRK ROS 2

## Introduction

As of December 2021, this code hasn't been tested extensively.  We welcome any feedback.

The following has been tested on Ubuntu 20.04 with ROS 2 Galactic and Ubuntu 22.04 with ROS 2 Humble.

## ROS 2 and extra packages

Install ROS 2 following instructions from www.ros.org.  The following two packages might not be installed by default:
```sh
sudo apt install python3-vcstool python3-colcon-common-extensions
```

For cisst/SAW and dVRK, you will also need the following Ubuntu packages:
* Ubuntu 20.04:
  ```sh
  sudo apt install libxml2-dev libraw1394-dev libncurses5-dev qtcreator swig sox espeak cmake-curses-gui cmake-qt-gui git subversion gfortran libcppunit-dev libqt5xmlpatterns5-dev libbluetooth-dev
  ```
* Ubuntu 22.04:
  ```sh
  sudo apt install libxml2-dev libraw1394-dev libncurses5-dev qtcreator swig sox espeak cmake-curses-gui cmake-qt-gui git subversion gfortran libcppunit-dev libqt5xmlpatterns5-dev libbluetooth-dev gfortran-9
  ```

## Compile cisst/SAW components with ROS dependencies

Create your ROS 2 workspace and clone all repositories using `vcs`:
```sh
source /opt/ros/galactic/setup.bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
vcs import --input https://raw.githubusercontent.com/jhu-dvrk/dvrk_robot_ros2/main/dvrk.vcs --recursive
```
:warning: The URL used as input for `vcs import` might be different based on which branches you're using.

:warning: if you forgot the `--recursive` option, go in `~/ros2_ws/src/cisst-saw/sawRobotIO1394` and run `git submodule init; git submodule update` (this is to pull the "AmpIO" code).

Compile using `colcon`:
```sh
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source ~/ros2_ws/install/setup.bash
```
**Note:** `colcon build` is not as smart as `catkin build`: you need to be in the top directory of your workspace to build (for example `~/ros2_ws`).  Do not try to build in a sub-directory in your workspace, colcon will create a new set of `build`, `install` and `log` directories.  `catkin build` recursively look in parent directories until it finds the workspace root, `colcon` doesn't.

## :warning: ROS 2 Domain ID

By default, ROS2 broadcasts messages based on your network mask settings.  If you have multiple computers on the same subnet/mask, they will all share the same "space" by default.  So if you start 2 instances of the dVRK console they will use the same topics, services, tf names...  This is a bit dangerous as you might be controlling someone else's robot by accident.
To prevent this, you should set a unique ROS Domain ID , either in your own `~/.profile` or for all users with `/etc/profile.d/ros2.sh`.

If your organization uses a centralized authentication server (SSO), one can use the Unix user ID to define the ROS Domain ID.  Unfortunately the domain ID should be between 0 and 101 (see [ROS_DOMAIN_ID](https://docs.ros.org/en/humble/Concepts/About-Domain-ID.html)) so we can't use the full Unix user Id To automatically set the ROS Domain ID.  The following configuration file will generate the domain ID based on the last 2 digits of the user ID.  Create or edit the file `/etc/profile.d/ros2.sh` to contain:
```sh
# set domain id based on last 2 digits of user id
export ROS_DOMAIN_ID=$(id -u | rev | cut -c 1-2 | rev)
```

:warning: Since this relies on the last two digits of the user ID, there is still a strong possibility 2 users will have the same ROS Domain ID.  Make sure you run `ros2 node list` to check nobody is using your domain.

## Python stuff

```sh
sudo apt install python3-pykdl
```

## Useful commands

* Run the dVRK console: `ros2 run dvrk_robot dvrk_console_json`
* List topics: `ros2 topic list`
* RViz: `ros2 run rviz2 rviz2`
* tf2 to pdf: `ros2 run tf2_tools view_frames` (then `evince frames.pdf` to view)
