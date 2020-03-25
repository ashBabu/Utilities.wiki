### Install ros dependencies in catkin_ws
1. ``` rosdep install --from-paths src --ignore-src --rosdistro kinetic ``` inside your ``` catkin_ws ```

### Display urdf file in rviz
1. Create the ``` robot.xacro ``` file in your ``` catkin_ws/src/package_folder/urdf/ ```
2. Create the ``` robot.urdf.xacro ``` file which has the following structure
  ``` <?xml version='1.0' encoding='utf-8'?>
      <robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="free_floating_spacecraft_manipulator_3dof">
      <xacro:include filename="$(find free_floating_3_dof_arm)/urdf/free_floating_3dof.xacro" />
      <xacro:spacecraft_arm />
      </robot>
   ```
3. Run the command ``` rosrun xacro xacro --inorder -o free_floating_3dof.urdf free_floating_3dof.urdf.xacro ``` to get the urdf file
4. ``` check_urdf free_floating_3dof.urdf ``` to check if your urdf file is successfully parsed
5. ``` roslaunch urdf_tutorial display.launch model:='$(find free_floating_3_dof_arm)/urdf/free_floating_3dof.urdf' ```

Note: Necessay packages need to be installed


### To create catkin_packages
* ```catkin_create_pkg simple_navigation_goals geometry_msgs move_base_msgs actionlib roscpp rospy std_msgs```
### To convert xacro to urdf
``` rosrun xacro xacro --inorder -o model.urdf model.urdf.xacro```
### To get the transformation between parent and child frame
``` rosrun tf tf_echo /parent /child_frame ```
#### To create a catkin_ignore
``` touch /path/to/catkin_ws/your/package/CATKIN_IGNORE ```


### Some useful rqt functionalities for debugging

``` rosrun rqt_tf_tfree rqt_tf_tfree ```  # to see the tf_tree

``` rosrun rqt_graph rqt_graph ```  # to see the nodes publishing and subscribing to topics

``` rosrun rqt_logger_level rqt_logger_level``` # to debug nodes

