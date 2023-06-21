### Compiling [librealsense](https://github.com/IntelRealSense/librealsense) from source to work with [OpenCV](https://docs.opencv.org/3.4/d7/d9f/tutorial_linux_install.html) 
#### [Detailed Installation Instructions](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)
* librealsense SDK needs **OpenCV 3.4** ([here](https://github.com/IntelRealSense/librealsense/blob/master/wrappers/opencv/readme.md#linux)) (as on 06/12/2021)
* [Build OpenCV from Source](https://github.com/ashBabu/Utilities/wiki/Build-OpenCV-from-source-and-run-examples)
* ``` sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade ```
* ``` git clone https://github.com/IntelRealSense/librealsense.git ```
* ``` sudo apt-get install git libssl-dev libusb-1.0-0-dev libudev-dev pkg-config libgtk-3-dev ```
* For Ubuntu 18.04 ``` sudo apt-get install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev ```
* ``` cd librealsense && ./scripts/setup_udev_rules.sh ```
* ``` ./scripts/patch-realsense-ubuntu-lts.sh ```
* ``` export OpenCV_DIR=~/opencv/build (~/opencv/build is the folder containing OpenCVConfig.cmake ```
* ``` mkdir build && cd build ```
* ``` cmake ../  -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=true -DBUILD_CV_EXAMPLES=true ```
* ``` sudo make uninstall && make clean && make -j$(nproc) && sudo make install ```


### Installation (ROS specific)([Github](https://github.com/IntelRealSense/realsense-ros))
* ``` sudo apt-get install ros-$ROS_DISTRO-realsense2-camera ```  # This will install both realsense2_camera and its dependencies, including librealsense2 library and matching udev-rules

* ``` sudo apt-get install ros-$ROS_DISTRO-realsense2-description ```

### Start the camera
* ``` roslaunch realsense2_camera rs_camera.launch filters:=pointcloud ```

OR

* ``` roslaunch realsense2_camera rs_camera.launch align_depth:=true ```

* ``` rosrun rviz rviz```

* Add ```PointCloud2-->/camera/depth/color/points```

Check out Github for more helpful tips. What I have is *D435i*
