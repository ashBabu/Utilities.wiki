###  Pre-requisites
```sudo apt-get install ros-kinetic-octomap ros-kinetic-octomap-msgs ros-kinetic-octomap-ros ros-kinetic-octomap-rviz-plugins ```

### Optional (cloning is recommended than binary)
```  ros-kinetic-octomap-server ros-kinetic-octomap-mapping ```

### Instructions for cloning and building
Octomap_server is used to generate and save octomaps as .bt (binary) or .ot (oct-tree) files. 
Clone [octo_mapping](https://github.com/OctoMap/octomap_mapping) and build using catkin_make in the catkin workspace

The procedures for building an octmap for visualization in Rviz are follows:

1. ``` roslaunch camera_setup start_cameras.launch ```  # to launch the kinect 3D sensor [here](https://github.com/shyamashi/automato/tree/master/kinect_calibration/launch). Read the readme to create the camera_setup package
2. ```roslaunch octomap_server octomap_mapping.launch ``` # 2 things need to be changed 1) frame_id   2) remap cloud_in. check the forked octomap_mapping.launch [here](https://github.com/shyamashi/octomap_mapping/blob/kinetic-devel/octomap_server/launch/octomap_mapping.launch)
3. ``` rosrun rviz rviz```
4. Add MarkerArray in Rviz and select the topic as '/occupied_cells_vis_array'. Set the same frame_id above (in 2) in the Global option --> Fixed frame in Rviz
5. ```rosrun octomap_server octomap_saver -f map_name.bt (or .ot)``` # to save the octomap

### Visualize octomap in Rviz
1. Close all the above
2. ``` roscore```  
3. ``` rosrun rviz rviz ```
4. ``` roslaunch octomap_server octomap_server_node map_name.bt ```
5. Add MarkerArray in Rviz and select the topic as '/occupied_cells_vis_array'. Set the same frame_id as it was recorded in the Global option --> Fixed frame in Rviz. There might be a chance that the octomap wont show up. Then write frame id as map which should solve the problem
