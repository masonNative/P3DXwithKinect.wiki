Welcome to the P3DXwithKinect wiki!

After building model. Always run 

`cd ~/catkin_ws/`

`source .devel/setup.bash`

To modify the model go to  PioneerModel/p3dx_description/urdf and modify pioneer3dx.xacro to add physical components to the model.  modify pioneer3dx.gazebo to add plugins and functionalities to the model.

launch gazebo with:

`cd ~/catkin_ws/src/PioneerModel/p3dx_gazebo/launch`

`roslaunch gazebo.launch` 

launch rviz with:

`cd ~/catkin_ws/src/PioneerModel/p3dx_description/launch`

`roslaunch rviz.launch`

gazebo.launch exist in the following directory /PioneerModel/p3dx_gazebo/launch/gazebo.launch
rviz.launch exist in the following directory /PioneerModel/p3dx_description/launch/rviz.launch
