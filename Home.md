# Welcome to the icclab_turtlebot wiki!

The repository has the base scripts for the different robots (Turtlebot 2 and 3) at ICCLab.

This repository consists of a number of branches, depending on what you want to do:

* [`indigo`](https://github.com/icclab/icclab_turtlebot/tree/indigo): this contains packages that are targeted for the ROS [`indigo` release](https://wiki.ros.org/indigo)
  * this is **NO** longer active
* [`kinetic`](https://github.com/icclab/icclab_turtlebot/tree/kinetic): this contains packages that are targeted for the ROS [`kinetic` release](https://wiki.ros.org/kinetic)
  * clone on your local machine (not on a TurtleBot)
  * launch rviz with proper config to view robot navigation or launch simulation
* [`turtlebot2`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot2): this contains packages that are used to control the [Turtlebot 2 robotic hardware](https://www.turtlebot.com/turtlebot2/)
  * clone on a TurtleBot2
* [`turtlebot3`](https://github.com/icclab/icclab_turtlebot/tree/turtlebot3): this contains packages that are used to control the [Turtlebot 3 robotic hardware](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)
  * clone on a TurtleBot3
* [`summit_xls`](https://github.com/icclab/icclab_turtlebot/tree/summit_xls): this contains packages that are used to control the [Robonik Summit XL Steel robotic hardware](https://www.robotnik.es/robots-moviles/summit-xl-steel/) 
   * this is **NO** longer active
   * migrated to separate [repo](https://github.com/icclab/icclab_summit_xl)


# Branch: turtlebot2
If you need to understand how to setup your Turtlebot 2 as we have then [see the build](Turtlebot2-Build) instructions.

Otherwise, this branch (turtlebot2) contains all the files required for the bring up of the TurtleBot 2 and the navigation stack. Original files come from https://github.com/turtlebot/turtlebot and https://github.com/turtlebot/turtlebot_apps/tree/indigo/turtlebot_navigation

See here for the [complete documentation on the Turtlebot 2 package](tb2_package).

# Branch: turtlebot3
TODO

# Networking
Useful links:
* https://wiki.archlinux.org/index.php/NetworkManager
* https://askubuntu.com/questions/262491/connect-to-a-wpa2-enterprise-connection-via-cli-no-desktop