## Debugging
Below are some useful tools to debug the navigation stack and examples of what a correct set up looks like.

`rosrun rqt_tf_tree rqt_tf_tree`
[TF tree](https://github.com/icclab/icclab_turtlebot/blob/turtlebot2/images/RosTfTree_tb2.pdf)

`rosrun rqt_graph rqt_graph`
![Graph of all ROS nodes and topics.](https://github.com/icclab/icclab_turtlebot/blob/turtlebot2/images/rosgraph_tb2_amcl.jpg)

`rosnode info /move_base`

> Subscriptions:
>  * /map [nav_msgs/OccupancyGrid]
>  * /mobile_base/sensors/bumper_pointcloud [sensor_msgs/PointCloud2]
>  * /move_base/cancel [unknown type]
>  * /move_base/global_costmap/footprint [geometry_msgs/PolygonStamped]
>  * /move_base/goal [move_base_msgs/MoveBaseActionGoal]
>  * /move_base/local_costmap/footprint [geometry_msgs/PolygonStamped]
>  * /move_base_simple/goal [unknown type]
>  * /odom [nav_msgs/Odometry]
>  * /scan [sensor_msgs/LaserScan]
>  * /tf [tf2_msgs/TFMessage]
>  * /tf_static [tf2_msgs/TFMessage]

`rostopic echo /move_base/local_costmap/costmap` The following should not return all 0s.

`rosparam get /move_base` An example output can be found [here](https://github.com/icclab/icclab_turtlebot/blob/turtlebot2/param/param_move_base_output.txt)
