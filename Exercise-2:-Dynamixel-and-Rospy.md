**Objective**: Getting hands-on the dynamixel motors and rospy

# Part 1 – Launch file
Create a new package in your workspace using the commandline

```
cd catkin_ws/src
catkin_create_pkg single_motor rospy dynamixel_msgs std_msgs
```

Clone the dynamixel_motor repository project into your src folder. For this exercise we only need the message definition “dynamixel_msgs”, but we will use other parts of it in later exercises.
[https://github.com/MadsDyrmann/dynamixel_motor](https://github.com/MadsDyrmann/dynamixel_motor)

Create directories for the launch files and for the motor configuration file
```
cd single_motor
mkdir launch
mkdir conf
```

Put the contents of the launch file from the slides into the 
launch folder and call it single_motor.launch
NB. indentations are important in the in yaml part!

Put the contents of the joints.yaml from the slides into the 
conf folder and call it joints.yaml
NB. indentations are important in yaml files!

Run catkin_make in the workspace root. we assume that the workspace is created in a subfolder of the current users home directory (~). If not, ~ should be replaced by the correct path

```
cd ~/catkin_ws
catkin_make
```

Add the new package to the known paths by running
```
Source ~/catkin_ws/devel/setup.bash
```

Connect the usb2dynamixel til the computer and start the single motor in a terminal window by running
```
roslaunch single_motor single_motor.launch
```

# Part 2 – Commands to try
In a second terminal window list the available topics (you can use Ctrl+shift+t to create a new tab)
```
rostopic list
```

get the current state of the joint (setup.bash needs to be sourced)
```
rostopic echo /joint1/state
```

send a position command to the motor (unit is rad)
```
rostopic pub /joint1/command std_msgs/Float64 “data: 0.5”
```

record all topics the bag is put in the current working directory.
```
rosbag record -a
```

then in a third terminal window do
```
rostopic pub /joint1/command std_msgs/Float64 “data: -0.5”
```

After the motor has stopped moving then stop the bag recording in the second terminal window by pressing ctrl-c inspect the bag using `rqt_bag`:
```
rosrun rqt_bag rqt_bag path/to/the/recorded/bag.bag
```

Inspecting the diagnostics
```
rosrun rqt_runtime_monitor rqt_runtime_monitor
```

Inspecting the ros graph
```
rosrun rqt_graph rqt_graph
```

Plotting data from the dynamixel live
```
rosrun rqt_plot rqt_plot
```

Then provide the path as “Plotting data from a topic”
e.g /joint1/status/current_pos

# Part 3 – Create a rospy node

create a python node which can send commands to a joint
create a file in the single_motor package src/ directory 
call it single_motor_test.py
then in a terminal window make it executable by running
```
roscd single_motor/src
chmod +x single_motor_test.py
```

hints: create a publisher which publishes to the topic /joint1/some_command
then, in the timer callback call this publisher with the desired commands


