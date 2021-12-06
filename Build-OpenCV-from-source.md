### Follow the below procedures.

* ``` git clone git@github.com:opencv/opencv.git ``` 
* ``` git checkout 3.4 ```
* [optional] ``` git clone git@github.com:opencv/opencv_contrib.git ```
* ``` git checkout 3.4 ```
* ``` cd ~/opencv &&  mkdir build &&  cd build```
* ``` cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local OPENCV_EXTRA_MODULES_PATH=~/.../opencv_contrib/modules/> BUILD_EXAMPLES=true .. ```
* ```make -j8```
* ``` sudo make install ```

**Note:** There is a high chance that if there's any existing OpenCV installations (maybe ros specific), make sure to uninstall with ``` sudo apt-get remove opencv* libopencv* ``` ```sudo apt remove libopencv-dev python3-opencv```. Check again if there are existing installations using ``` dpkg -l | grep libopencv ``` and ``` pkg-config --libs opencv ``` and ```pkg-config --modversion opencv ```. All the above should return none. After the installation ```pkg-config --modversion opencv ``` will show ```opencv 3.4```. Then compile ```librealsense```. Since by now, ROS would have stopped working, so go to ```catkin_ws``` and use ``` rosdep install --from-paths src --ignore-src -r -y``` from ```catkin_ws``` to re-install all ros dependencies