**Objective**: Visualize the Crustcrawler in RVIZ and control it from Python

### Introduction to URDF
The robot is described using URDF. The URDF file enables other ROS components to retrieve information about the robots configuration. E.g. the arms and joints (name of joint and their associated frame in the transform tree (tf)). The URDF file also provides a visual description of the robot which can be used for visualization purposes in RVIZ.

The URDF description of the robot is linked to the actual joint controllers via the name of the joint. The robot hardware (joint motors and its controller) are specified in the joints.yaml file, which contains the configuration of each joint on the robot. For each joint in the .urdf file there is a corresponding entry in the joints.yaml file. 

Instead of having a topic per joint e.g. (/arm_controller/joint1 /arm_controller/joint2 ...) one can create a master controller which provides a single action for commanding all joints. This makes it easier to synchronize commands and makes the code which commands the joints simpler. The main_control.yaml does exactly this.

## Get the  au-crustcrawler-base package and dynamixel_motor package from Github
For this exercise you will need the following packages into your Catkin workspace. au_crustcrawler_base contains the robot definition, dynamixel_motor contains the motor controller and quickui includes a simple ui for controlling the Crustcrawler.
```
cd ~/catkin_ws/src
git clone https://github.com/au-crustcrawler/au_crustcrawler_base.git
git clone https://github.com/MadsDyrmann/dynamixel_motor
git clone https://github.com/MadsDyrmann/quickui.git
```
Or if the folders exist just:
```
cd ~/catkin_ws/src/au_crustcrawler_base/
git pull
...
```

Build the package
```
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

# Part 1 - Visualizing the robot
Launch the visualization of the Crustcrawler using the following command. It will start Rviz and load the urdf-file that specifies the robot configuration.

```
roslaunch au_crustcrawler_base view_urdf.launch
```

Try using the gui-sliders to move the robot.
[[images/rviz_robot.png]]


# Part 2 – Launching the real robot
Launch the robot by calling base.launch in the au_crustcrawler_base package:
```
roslaunch au_crustcrawler_base base.launch
```

In another terminal after the base has been successfully brought up, launch the metapackage. A metapackage simply references one or more related packages which are loosely grouped together. In this case it refer to the dynamixel controllers.
```
roslaunch au_crustcrawler_base meta.launch
```

After the meta has launched and exited again start the gui by running  joint_gui.py:
```
rosrun au_crustcrawler_base joint_gui.py
```
You can now control the individual joints of the robot by using the sliders.
In order to see the robot in rviz live cast the following command:
```
roslaunch au_crustcrawler_base view_urdf.launch simulate:=false
```

# Part 3 - Commanding the real robot from python
Launch the Crustcrawler, unless you left it running from Part 2
```
roslaunch au_crustcrawler_base base.launch
```
In another terminal after the base has been successfully brought up
```
roslaunch au_crustcrawler_base meta.launch
```
With the base robot interface up and running we can now use the action interface provided by the Dynamixel controller. 

First, make the python script executable
```
chmod +x /path/to/au_dynamixel_test_node.py
```
Then run the script
```
rosrun au_crustcrawler_base au_dynamixel_test_node.py
```

# Part 4 - Controlling the robot
Use the au_dynamixel_test_node.py script as a base for testing the Dynamixel ActionServer. Joint values as simulated with Matlab might be entered and verified.   