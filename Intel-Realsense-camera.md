### Installation ([Github](https://github.com/IntelRealSense/realsense-ros))
* ``` sudo apt-get install ros-$ROS_DISTRO-realsense2-camera ```  # This will install both realsense2_camera and its dependencies, including librealsense2 library and matching udev-rules

* ``` sudo apt-get install ros-$ROS_DISTRO-realsense2-description ```

### Start the camera
* ``` roslaunch realsense2_camera rs_camera.launch filters:=pointcloud ```

OR

* ``` roslaunch realsense2_camera rs_camera.launch align_depth:=true ```

* ``` rosrun rviz rviz```

* Add ```PointCloud2-->/camera/depth/color/points```

Check out Github for more helpful tips. What I have is *D435i*
