Users guide to real car




































































Useful commands
roscore
roscore is a collection of nodes and programs that are pre-requisites of a ROS-based system. You must have a roscore running in order for ROS nodes to communicate. It is launched using the roscore command. 

python3 AndroidConversor.py
runs the program that converts the data from the smartphone to the laptop


python3 camera2topic.py
runs the program that handles the data the camera is getting

rostopic echo android_input
displays the information of the topic “android_input”

roslaunch robot_core write.launch image_raw_topic:=/real_camera twist_cmd_topic:=android_input

rqt

rosrun rosserial_python serial_node.py /dev/ttyUSB0  

roslaunch robot_core training.launch

roslaunch robot_core driving.launch image_raw_topic:=real_camera twist_cmd_topic:=android_input modelname:=model.h5
