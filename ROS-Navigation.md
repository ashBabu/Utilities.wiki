A very good tutorial can be found at [MooreRobots](http://www.moorerobots.com/blog)
### prerequisites

``` sudo apt-get install ros-kinetic-openslam-gmapping ```

``` sudo apt-get install ros-kinetic-navigation ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions ros-kinetic-turtlebot-simulator  ros-kinetic-turtlebot-msgs ros-kinetic-kobuki-ftdi ros-kinetic-ar-track-alvar-msgs ```

``` git clone https://github.com/ros-perception/slam_gmapping.git ```  # in your catkin_ws/src folder

``` cd .. ``` ```catkin_make```

### Creating the Map

Run the following commands below. Use the teleop to move the robot around to create an accurate and thorough map.

In Terminal 1, launch the Gazebo world

``` roslaunch mybot_gazebo mybot_world.launch ```

In Terminal 2, start map building

``` roslaunch mybot_navigation gmapping_demo.launch ```

In Terminal 3, launch rviz and set the following parameters:

``` roslaunch mybot_description mybot_rviz_gmapping.launch ```

In Terminal 4, start teleop

```roslaunch mybot_navigation mybot_teleop.launch ```

### Saving the Map

``` In Terminal 5, save the map to some file path ```

``` rosrun map_server map_saver -f ~/mybot_ws/src/mybot_navigation/maps/test_map ```

### Loading the Map

Close all previous terminals and run the following commands below. Once loaded, use rviz to set navigation waypoints (2D Nav Goal on top panel) and the robot should move autonomously.

In Terminal 1, launch the Gazebo world

``` roslaunch mybot_gazebo mybot_world.launch ```

In Terminal 2, start map building

``` roslaunch mybot_navigation amcl_demo.launch ```

In Terminal 3, launch rviz

``` roslaunch mybot_description mybot_rviz_amcl.launch ```

### 3D Map creation
1. [rtabmap_ros](http://wiki.ros.org/rtabmap_ros)
2. [orb_slam2_ros](http://wiki.ros.org/orb_slam2_ros)


### [RTAB-MAP](http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping)
* ``` sudo apt-get install ros-melodic-imu-filter-madgwick ```
* ```roslaunch realsense2_camera rs_camera.launch align_depth:=true unite_imu_method:="linear_interpolation" enable_gyro:=true enable_accel:=true ```
* ```rosrun imu_filter_madgwick imu_filter_node _use_mag:=false _publish_tf:=false _world_frame:="enu" /imu/data_raw:=/camera/imu /imu/data:=/rtabmap/imu ```
* ``` roslaunch rtabmap_ros rtabmap.launch rtabmap_args:="--delete_db_on_start" depth_topic:=/camera/aligned_depth_to_color/image_raw rgb_topic:=/camera/color/image_raw camera_info_topic:=/camera/color/camera_info approx_sync:=false rviz:=true ```


