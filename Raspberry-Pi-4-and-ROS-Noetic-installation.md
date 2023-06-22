I tried ubuntu 20.04 on Raspberry Pi4 by following the steps below but it did not work
* In another computer with SD card read capability (microsd card inside SD adapter)
     * Go to [downloads](https://releases.ubuntu-mate.org/20.04/arm64/) and downloaded the `.img.xz` file (1.1GB)
     * `sudo apt-get install rpi-imager`
     * Started the `rpi-imager` and chose custom from the dropdown and pointed to the `img.xz` file and made a disk
     * When inserted into RPi, it said the board doesnt support this OS and needed an update

So

I am [installing ROS from source](http://wiki.ros.org/noetic/Installation/Source). I wanted ROS and not ROS2. Also, the `rosdep install` threw errors and hence several packages had to be installed manually and is shown below.

* `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
* `sudo apt-get install python3-rosdep2 python3-rosinstall-generator python3-vcstools build-essential`
* `sudo apt-get install python3-pip`
* `sudo pip install vcstool`
* `sudo rosdep init`
* `rosdep update`
* `mkdir ~/ros_catkin_ws`
* `cd ~/ros_catkin_ws`
* `rosinstall_generator desktop --rosdistro noetic --deps --tar > noetic-desktop.rosinstall`
* `mkdir ./src`
* `vcs import --input noetic-desktop.rosinstall ./src`

#### Manually Installed packages
* `sudo apt install -y python3-empy libboost-all-dev python3-nose libconsole-bridge-dev libpoco-dev libtinyxml2-dev libtinyxml-dev qtbase5-dev python3-sip python3-sip-dev pyqt5-dev pyqt5-dev-tools curl libcurl4-openssl-dev libgtest-dev liblz4-dev libeigen3-dev libcppunit-dev libassimp-dev libogre-1.9-dev liburdfdom-dev liburdfdom-headers-dev
libopencv-dev libbz2-dev python3-opencv libgpgme-dev liblog4cxx-dev libyaml-cpp-dev`

#### urdfdom_headers and Orocos KDL
* `git clone https://github.com/ros/urdfdom_headers.git`
* ` cd urdfdom_headers && mkdir build && cd build`
* `cmake ..`
* `make && sudo make install`
* `git clone https://github.com/orocos/orocos_kinematics_dynamics.git`
* ` cd orocos_kinematics_dynamics/orocos_kdl && mkdir build && cd build`
* `cmake ..`
* `make && sudo make install`



