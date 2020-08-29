### Pre-requisites
Instructions for installations of various packages. (These are for linux based systems)

* **Install pip**

``` sudo apt-get update ``` ```sudo apt install python3-pip```

*  **Install PyCharm IDE for Python**

``` sudo snap install pycharm-community```

It is recommended that you configure a ```virtual environment``` for all your coding. This will help in preventing the system environment to break when using different packages. There are several ways to make a virtual env. My preferred way is using PyCharm itself which is shown below

<!-- ![](images/venv4.png) -->

1. Open ```interpreter settings```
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

4. Complete the virtual env setup by showing the path and entering the name
<br><br>
<img style="" title="Free Floating Spacecraft with Robot Arm" src="images/venv1.png" alt="spacecraftRobot" width="600" height="300"/>

* **Install required libraries using PyCharm itself**

1. For example Tensorflow can be installed by going to the Project interpreter and click the '+' button
<br><br>
<img style="" title="" src="images/Installation_TF_1.png" alt="spacecraftRobot" width="600" height="300"/>
<br><br>

2. Search for Tensorflow
<br><br>
<img style="" title=" Arm" src="images/Installation_TF_2.png" alt="spacecraftRobot" width="600" height="300"/>

(Alternatively this can be done by

  *. Open Terminal ``` Ctrl+Alt+T```

  *. ``` source path_to_venv/bin/activate ```

  *. ``` pip install tensorflow ```)

  **Note:** If there are multiple library requirements (as is often the case), use ``` pip install -r /path/to/requirements.txt ``` to install all the libraries in one go. The ```requirements.txt``` can be configured as follows as shown [here](https://note.nkmk.me/en/python-pip-install-requirements/)

  ```
  ###### Requirements without Version Specifiers ######`
nose
nose-cov
beautifulsoup4

###### Requirements with Version Specifiers ######`
docopt == 0.6.1             # Version Matching. Must be version 0.6.1
keyring >= 4.1.1            # Minimum version 4.1.1
coverage != 3.5             # Version Exclusion. Anything except version 3.5
Mopidy-Dirble ~= 1.1        # Compatible release. Same as >= 1.1, == 1.*
```

* **Install** [Sublime](https://github.com/ashBabu/Utilities/wiki/Useful#install-sublime-text) **or [Atom](https://atom.io/)**

*  **Install OpenAI gym**
<br><br>
``` pip install gym ```

*
