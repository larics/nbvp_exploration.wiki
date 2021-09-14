## Prerequisites
* This package is tested on [Ubuntu 18.04](http://old-releases.ubuntu.com/releases/18.04.3/), it is assumed you have it installed.
* This package requires the installation of [ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu) (tested). Refer to the [ROS tutorials](http://wiki.ros.org/ROS/Tutorials) for further information. 

## Installation
This package contains detailed installation instructions to close the loop with the frontier-based exploration planner, including:
*  **Gazebo simulation of Ardupilot/PX4 UAV platform**
*  **Path planning and navigation**
*  **Shadowcasting-based NBV exploration planner**

## Installation of Gazebo simulation of Ardupilot/PX4 UAV platform

To install Gazebo simulation of Ardupilot/PX4 UAV platform, please refer to [uav_ros_simulation](https://github.com/lmark1/uav_ros_simulation). We recommend using Begginer Installation.

Under Optional Dependencies on the [uav_ros_simulation](https://github.com/lmark1/uav_ros_simulation) page, you need to install [velodyne_simulator](https://github.com/lmark1/velodyne_simulator).

After successful Startup, you can proceed with the installation of path planning and navigation module. 

## Installation of path planning and navigation module
Install all Dependencies from [larics_motion_planning/wiki](https://github.com/larics/larics_motion_planning/wiki/Installation). From the listed [Workspace packages](https://github.com/larics/larics_motion_planning/wiki/Installation) **do not clone** ```topp_ros``` - you have it by default if you followed the installation of Gazebo simulation of Ardupilot/PX4 UAV platform. Clone ```aerial_manipulators``` and ```larics_gazebo_worlds``` following the instructions. 

Finally, clone the repository [larics_motion_planning](https://github.com/larics/larics_motion_planning):
```sh
git clone https://github.com/larics/larics_motion_planning.git
cd larics_motion_planning
git checkout 4e88fe933583d3c
catkin build larics_motion_planning
```

## Installation of shadowcasting-based NBVP

Before you clone the repository, make sure you have all the necessary libraries:
```sh
sudo apt-get install python-catkin-tools ros-<distro>-octomap-*
``` 

Clone the following repositories into a workspace.

```sh
git clone https://github.com/larics/nbvp_exploration.git
```

```sh
catkin build nbvp_exploration
``` 
To run a full simulation and close the loop, you need Gazebo simulation of Ardupilot/PX4 UAV platform, the path planning and navigation module, and the shadowcasting-based NBV exploration planner. The exploration planner is launched as tmuxinator sessions as described in [launching the exploration planner](https://github.com/larics/nbvp_exploration/wiki/Launching-the-Exploration-Planner/).