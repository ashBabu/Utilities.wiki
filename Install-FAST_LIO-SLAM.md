## Steps for installing the ROS2 version of fast-lio

#### Install livox sdk

* `git clone https://github.com/Livox-SDK/Livox-SDK2.git`
* `cd Livox-SDK2/`
* `mkdir build && cd build`
* `cmake .. && make -j8`
* `sudo make install`

#### ROS 2 versions of livox_ros_driver and FAST_LIO
* `cd ~/ros2_ws/src`
* `git clone -b ROS2 git@github.com:hku-mars/FAST_LIO.git`
* `git clone -b feature/use-standard-unit git@github.com:Ericsii/livox_ros_driver2.git`
* `cd ~/ros2_ws
* `colcon build --symlink-install`