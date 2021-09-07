### Installation
```sudo apt install libpcl-dev```

### Resources
* [Official Page](https://pointclouds.org/)
* [ROS.org](https://wiki.ros.org/pcl)

### An example
*Downsampling a pointcloud data*
* The camera used is [Intel realsense D435i](https://github.com/ashBabu/Utilities/wiki/Intel-Realsense-camera)
* Follow this [tutorial](https://wiki.ros.org/pcl/Tutorials)
* ``` roslaunch realsense2_camera rs_camera.launch filters:=pointcloud ```
* ```rosrun my_pcl_tutorial voxel_grid input:=/camera/depth/color/points```
* In Rviz, add 2 ```PointCloud2``` having topics ```/output``` and ```/camera/depth/color/points```
* video can be seen [here](https://github.com/ashBabu/Utilities/blob/master/downsampling.mp4)