Users guide to real car



Requirements ( outside the material already in Automec’s inventory)

-Laptop 
-Laptop charger
-Smartphone with ROS-Mobile installed
-Smartphone charger


Note1: before starting the work with the car it is necessary to check if the 
batteries are charged either by using the checking device or plugin in the car and turning on the ESC to check the color pattern ( if it is blinking slow and red it’s the low voltage detection)

Note2: the text editor usually used is * gedit * 

Note3: the terminal usually used is * terminator * 

Accessing EDURAM ( on ubuntu ) 





















Useful Git Commands

git init will create a new local GIT repository. The following Git command will create a repository in the current directory:


git clone is used to copy a repository. If the repository lies on a remote server, use:

git clone username@host:/path/to/repository


git add is used to add files to the staging area. For example, the basic Git following command will index the temp.txt file:

git add <temp.txt>


git commit will create a snapshot of the changes and save it to the git directory.

git commit –m “Message to go with the commit here”


git status displays the list of changed files together with the files that are yet to be staged or committed.


git push is used to send local commits to the master branch of the remote repository. Here’s the basic code structure:

git push origin <master>


git checkout creates branches and helps you to navigate between them. For example, the following basic command creates a new branch and automatically switches you to it:

command git checkout -b <branch-name>


git remote lets you view all remote repositories. The following command will list all connections along with their URLs:

git remote –v


git branch will list, create, or delete branches. For instance, if you want to list all the branches present in the repository, the command should look like this:

git branch


git pull merges all the changes present in the remote repository to the local working directory.

git pull
Setting up the manual driving

To drive the car the laptop + smartphone need to be connected to the same wifi network. In practice this means creating an hotspot on the smartphone and accessing that same network from the laptop.
















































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
