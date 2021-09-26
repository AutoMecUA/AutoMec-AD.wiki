# Installing ROS
To install ROS-Noetic on ubuntu:

https://wiki.ros.org/noetic/Installation/Ubuntu

Follow the steps 1.1 1.2 1.3 and 1.4 -> installing the Desktop-Full Install: (Recommended)

Note on the 1.5 step:
In other words you need to change your bash file. <!--There are many ways to do that-->
To that you can use the gedit text editor running:
<br>
`gedit ~/.bashrc `
<br>
and pasting on the last line the command on the step 1.5 of the ros tutorial.


1.6 and 1.6.1 steps.

After that comes the ROS tutorials.

In this [video](https://www.youtube.com/watch?v=ZA7u2XPmnlo), the described installation is shown as an example.

# Setting Up ROS
To set up ROS, just follow the instructions on the ROS [tutorials](https://wiki.ros.org/ROS/Tutorials), in the recommended order.
1. [Installing and Configuring Your ROS Environment](https://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment). The steps on this tutorial are necessary because ros only works with the proper setup in terms of directory structure. The programs can't be at random locations on your PC.
<br>

![ROS Folders](https://github.com/AutomecUA/AutoMec-AD/blob/new_ipm/images/ros-folders.png)
<br>
These are the folders in catkin_ws. Usually you'll only work on src.

![catkin_ws](https://github.com/AutomecUA/AutoMec-AD/blob/new_ipm/images/catkin-ws.png)<br>
Note: Your ROS workspace needs to be called catkin_ws. Inside that folder should be the packages that you plan on working on and in the backup folder (ROS_backup, but you can choose the name) should be packages that you don't want to delete but are not currently working on.
<br>






