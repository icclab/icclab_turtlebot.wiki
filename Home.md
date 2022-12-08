# Welcome to the icclab_turtlebot wiki!

This repository is a ROS package for TurtleBots. Most of the launch files, scripts, and parameters are modified files from other ROS packages such as [turtlebot](http://wiki.ros.org/turtlebot) and [turtlebot3](http://wiki.ros.org/turtlebot3).

Below is the list of branches:

* [`noetic`](https://github.com/icclab/icclab_turtlebot/tree/noetic): this branch is for your local machine (not the robot) to view turtlebot operation, and to test launch files/scripts in simulation with Gazebo.
* [`turtlebot2`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot2): this branch is what we run on the TB2
* [`turtlebot3`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot3): this is what we run on the TB3
* [`kinetic`](https://github.com/icclab/icclab_turtlebot/tree/kinetic): *deprecated* this branch is for your local machine (not the robot) to view turtlebot operation, and to test launch files/scripts in simulation with Gazebo.

# Branch: turtlebot2
The following wiki pages are related to TurtleBot2:
* [TurtleBot2 Build](https://github.com/icclab/icclab_turtlebot/wiki/Turtlebot2-Build)
* [TurtleBot2 Package](https://github.com/icclab/icclab_turtlebot/wiki/Turtlebot2-Package)
* [Kobuki Power](https://github.com/icclab/icclab_turtlebot/wiki/Kobuki-Power)

This branch contains all the files required for the bring up of the TurtleBot 2 and the navigation stack. Original files come from https://github.com/turtlebot/turtlebot and https://github.com/turtlebot/turtlebot_apps/tree/indigo/turtlebot_navigation

# Branch: turtlebot3
TODO

# Bringup
## Robot
Launch one of the launch files below on the robot.
* amcl + map_server on robot
  ````
  roslaunch icclab_turtlebot minimal_amcl.launch launch_map_server:=true
  ````
* amcl + map_server not on robot (default setting)
  ````
  roslaunch icclab_turtlebot minimal_amcl.launch launch_map_server:=false
  ````
* slam with gmapping
  ````
  roslaunch icclab_turtlebot minimal_exploration.launch launch_gmapping:=true
  ````
## Local machine
Launch rviz with correct rviz config (should be inside kinetic branch) on your local machine
````
rosrun rviz rviz -d ~/catkin_ws/src/icclab_turtlebot/rviz/navigation.rviz
````
# Networking
Useful links:
* https://wiki.archlinux.org/index.php/NetworkManager
* https://askubuntu.com/questions/262491/connect-to-a-wpa2-enterprise-connection-via-cli-no-desktop