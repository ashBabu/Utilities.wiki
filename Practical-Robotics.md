# Pre-requisites
Instructions for installations of various packages. (These are for **linux** based systems)

Why Linux!
*  <img style="" title="Free Floating Spacecraft with Robot Arm" src="images/WhyLinux.png" alt="spacecraftRobot" width="500" height="300"/>
<br><br>
* **Install pip**

  ``` sudo apt-get update ``` ```sudo apt install python3-pip```

*  **Install PyCharm IDE for Python**

  ``` sudo snap install pycharm-community```

  It is recommended that you configure a ```virtual environment``` for all your coding. This will help in preventing the system environment from breaking when using different packages. There are several ways to make a virtual environment. My preferred way is by using ```PyCharm``` itself which is shown below

  1. Open ```interpreter settings``` (also available in ```File-->Settings```)
<br><br>
<img style="" title="Free Floating Spacecraft with Robot Arm" src="images/venv4.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>

  2. Go to ``` Show All ```
<br><br>
<img style="" title="Free Floating Spacecraft with Robot Arm" src="images/venv3_.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>

  3. Click on '+' button
<br><br>
<img style="" title="Free Floating Spacecraft with Robot Arm" src="images/venv2.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>

  4. Complete the virtual env setup by showing the path and entering the name. You can also configure base interpreter as the latest Python (Here python 3.6)
<br><br>
<img style="" title="Free Floating Spacecraft with Robot Arm" src="images/venv1.png" alt="spacecraftRobot" width="600" height="300"/>

  A useful [link](https://djangocentral.com/how-to-a-create-virtual-environment-for-python/) explaining virtual environment

* **Install required libraries using PyCharm itself**

  1. For example Tensorflow can be installed by going to the Project interpreter and click the '+' button
<br><br>
<img style="" title="" src="images/Installation_TF_1.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>

  2. Search for Tensorflow and click install package
<br><br>
<img style="" title=" Arm" src="images/Installation_TF_2.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>
  (Alternatively this can be done by

    *. Open Terminal ``` Ctrl+Alt+T```

    *. ``` source path_to_venv/bin/activate ```

    *. ``` pip install tensorflow ```)

  **Note:** If there are multiple library requirements (as often is the case), use ``` pip install -r /path/to/requirements.txt ``` to install all the libraries in one go. The ```requirements.txt``` can be configured as follows as shown [here](https://note.nkmk.me/en/python-pip-install-requirements/)

  ```
    ###### Requirements without Version Specifiers ######
  numpy
  yaml
  beautifulsoup4
  tensorflow

  ###### Requirements with Version Specifiers ######
  tensorflow ==1.15             # Version Matching. Must be version 0.6.1
  keyring >= 4.1.1            # Minimum version 4.1.1
  coverage != 3.5             # Version Exclusion. Anything except version 3.5
  Mopidy-Dirble ~= 1.1        # Compatible release. Same as >= 1.1, == 1.*
  ```

* **Install** [Sublime](https://github.com/ashBabu/Utilities/wiki/Useful#install-sublime-text) **or [Atom](https://atom.io/)**

*  **Install OpenAI gym**

  ``` pip install gym ```

* **Install [ROS](https://wiki.ros.org/ROS/Installation)**.

  Until recently, ROS used Python 2.x. Since Python 2.x is deprecated now, ROS is moving to Python 3.x. If this is available, install Python 3 compatible ROS. Check [here](https://wiki.ros.org/UsingPython3)
  (Installation instructions of ROS with Python3 is available [here](https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html))

  1. Open terminal (```Ctrl+Alt+T```) and type ```roscore```. If installation is successfull, you get the following
<img style="" title=" Arm" src="images/roscore.png" alt="spacecraftRobot" width="600" height="300"/>


* **Install [MoveIt](https://moveit.ros.org/install/) and Franka Emikas Panda robot packages**

  1. ``` sudo apt install ros-<distro>-moveit ```
  where ```<distro>``` is your ros distribution (```<kinetc>``` or ```<melodic>``` or something new)

  2. [MoveIt tutorials](https://docs.ros.org/melodic/api/moveit_tutorials/html/index.html)

  3. Install [Franka-ROS](https://frankaemika.github.io/docs/installation_linux.html)

    ```sudo apt install ros-<distro>-libfranka ros-<distro>-franka-ros```
    (Read about Binary & Source installation)

  4. If everything is ready, you should run the following command in a terminal window
    ``` roslaunch panda_moveit_config demo.launch```.
    This will launch the following
    <img style="" title=" Arm" src="images/ros_panda_moveit.png" alt="spacecraftRobot" width="600" height="300"/>
    <br><br>
