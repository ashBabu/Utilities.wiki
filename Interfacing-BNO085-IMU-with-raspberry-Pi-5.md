For setting up BNO085, follow this [guide](https://learn.adafruit.com/adafruit-9-dof-orientation-imu-fusion-breakout-bno085/python-circuitpython#python-installation-of-bno08x-library-3072329). This [ROS2 driver](https://github.com/robert-stevenson-1/BNO085-ROS2-Node) is tested by Uni of Sheffield and is working. 

The following are the steps required

* `sudo raspi-config → Interface Options → I2C`
* `sudo reboot now`
* `Create a virtual env in the Pi.`
* `pip3 install adafruit-circuitpython-bno08x`
* Run this [code](https://learn.adafruit.com/adafruit-9-dof-orientation-imu-fusion-breakout-bno085/python-circuitpython#example-code-3072333)