# Welcome to the icclab_turtlebot wiki!

The repository has the base scripts for the different robots (Turtlebot 2 and 3) at ICCLab.

This repository consists of a number of branches, depending on what you want to do:

* [`indigo`](https://github.com/icclab/icclab_turtlebot/tree/indigo): this contains packages that are targeted for the ROS [`indigo` release](https://wiki.ros.org/indigo)
  * this is **NO** longer active
* [`kinetic`](https://github.com/icclab/icclab_turtlebot/tree/kinetic): this contains packages that are targeted for the ROS [`kinetic` release](https://wiki.ros.org/kinetic)
* [`turtlebot2`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot2): this contains packages that are used to control the [Turtlebot 2 robotic hardware](https://www.turtlebot.com/turtlebot2/) 
* [`turtlebot3`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot3): this contains packages that are used to control the [Turtlebot 3 robotic hardware](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)
* [`summit_xls`](https://github.com/icclab/icclab_turtlebot/tree/summit_xls): this contains packages that are used to control the [Robonik Summit XL Steel robotic hardware](https://www.robotnik.es/robots-moviles/summit-xl-steel/)


# Branch: turtlebot2
If you need to understand how to setup your Turtlebot 2 as we have then [see the build](Turtlebot2-Build) instructions.

Otherwise, this branch (turtlebot2) contains all the files required for the bring up of the TurtleBot 2 and the navigation stack. Original files come from https://github.com/turtlebot/turtlebot and https://github.com/turtlebot/turtlebot_apps/tree/indigo/turtlebot_navigation

See here for the [complete documentation on the Turtlebot 2 package](tb2_package).

# Branch: turtlebot3
TODO

# Branch: summit_xls
This branch allows for simulated and in-the-real work with the Robotnik Summit XL Steel robot.

## Model
  * The lidar scanners are [Scanse.io](http://scanse.io) ones but uses a Hokuyo UTM 30LX model but using a Scanse mesh.
  * Attached to the robotic base is a UR5 arm.

## Simulation
* The robot is configured with 2 lidar sensors that publish to one topic `laser/scan`.
* To launch the simulation: `roslaunch icclab_turtlebot irlab_sim_summit_xls_complete.launch`.

## In-The-Real (ITR)

* To launch the base in the real: `roslaunch icclab_turtlebot irlab_summit_xl_complete.launch`
  * To control the attached arm you will need to run this: `ROS_NAMESPACE=summit_xl roslaunch robotnik_ur5_moveit_config demo.launch`


* This launch file assumes two [Scanse LIDARs](http://scanse.io) attached. These LIDARs have static udev rules to correspond to `/dev/front_lidar` and `/dev/rear_lidar`.
  * To set the static names the following rules are set in the file `/etc/udev/rules.d/99-persistent-lidar-usb.rules`(note `ATTRS{serial}` is physical device-specific):
    * `SUBSYSTEM=="tty", ATTRS{serial}=="DM00LKUX", SYMLINK="front_lidar", GROUP="dialout", MODE="0666", OWNER="summit"`
    * `SUBSYSTEM=="tty", ATTRS{serial}=="DO004TUJ", SYMLINK="rear_lidar", GROUP="dialout", MODE="0666", OWNER="summit"`
* Each LIDAR's scan is a point cloud that is converted to a laser scan. Each LIDAR scan is published on to a separate topic (`/summit_xl/scan_front` and `/summit_xl/scan_rear` respectively). Note: If there are no subscribers to these topics, no messages will be seen upon them.