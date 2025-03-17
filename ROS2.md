### ROS2 bags to ROS1
First record ros2 bag in sqlite format. The current default format for recording ros2 bag is mcap
* `ros2 bag record --storage sqlite3 -o ros2-rs-okdo1 -a`
* `rosbags-convert --src ros2-rs-okdo1 --dst ros2-rs-okdo1/ros1bag.bag`

### Play ros1 bag in ros2
* [link1](https://gitlab.com/ternaris/rosbags), [link2](https://ternaris.gitlab.io/rosbags/topics/convert.html#usage)
* `pip install rosbags`
* `rosbags-convert --src /path/to/ros1bag.bag --dst /path/to/destination/name-of-folder`

### Some common commands
* ```ros2 node list``` ```ros2 topic list``` ```ros2 service list``` ```ros2 action list```
* ``` sudo apt install ~nros-foxy-rqt* ```
* [Useful resource](https://docs.ros.org/en/foxy/Tutorials/Turtlesim/Introducing-Turtlesim.html)
* `ros2 run tf2_tools view_frames`  # this will be saved in the directory that it's running
* `ros2 run tf2_ros tf2_echo base_link sr_link1`
* `ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"`
* `ros2 topic pub /ap/cmd_vel geometry_msgs/msg/TwistStamped '{header: {frame_id: "map"}, twist: {linear: {x: 0.0, y: 0.0, z: 0.1}}}'`
* `ros2 topic echo /ap/cmd_vel geometry_msgs/msg/TwistStamped`
* `ros2 topic pub /ap/joy sensor_msgs/Joy '{ header: { frame_id: "3"}, axes: [1.0, 0.0, 0.0, 0.0, 0.0, 0.0], buttons: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]}'`
* [ROS/ROS2 Navigation](https://github.com/ashBabu/Utilities/wiki/ROS-and-ROS2-Navigation)
* [Octomap in ROS/ROS2](https://github.com/ashBabu/Utilities/wiki/Octomap-in-ROS-and-ROS2)


