Table of contents
1. [Dependencies](#gazebo-image)
2. [Commands](#commands)
3. [Robot car](#robot-car)


***


## Dependencies
To run the code on the virtual environment, you'll need to install these dependencies:  <br>

``sudo apt-get install ros-noetic-ros-controllers ros-noetic-ackermann-msgs`` <br>

![Gazebo image](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/Gazebo_Screenshot.png)


## Commands

Set up ros-mobile: <br>
Follow step 2 on this [link](https://github.com/AutomecUA/AutoMec-AD/wiki/Users'-guide-to-Real-Car#setting-up-the-manual-driving), however the topic names should be different, as follows:
* android_input_vel -> **Not applicable**
* android_input_dir -> cmd_vel

Free driving for testing purposes: <br>
lauching robot 04:
```roslaunch simulation_bringup traxxas_free_drive.launch```<br/> 
launching robot 05:
```roslaunch simulation_bringup traxxas_free_drive5.launch```<br/> (launches robot 05) 


Session for data gathering and saving for subsequent training: <br>
```roslaunch simulation_bringup traxxas_drive_write.launch folder:=setX```<br/>

Train with a saved session's data: <br>
```roslaunch simulation_bringup traxxas_training1.launch folder:=setX model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_training2a.launch folder:=setX model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_training2av.launch folder:=setX model:=modelX.h5```<br/>

Autonomous driving using a previously trained model: <br>
```roslaunch simulation_bringup traxxas_drive1.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive2a.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive2av.launch model:=modelX.h5```<br/>

Autonomous driving using a previously trained model w/ traffic signs recognition: **TODO?**<br>
```roslaunch simulation_bringup traxxas_drive_signal1.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive_signal2a.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive_signal2av.launch model:=modelX.h5```<br/>

**Notes regarding the launch/modules files located in the bringup packages:** <br/>
Some launch files include the launch files of the nodes located in the respective packages. Those launch files are included by the final launch files.<br/>
The purpose is to ease the refactoring when a node or a packet changes its name. It's just needed to change the names of the launch files' packets.<br/>
Furthermore they also contain the basic pre-defined parameters for the context, avoiding that all the final launch files have those configurations.<br/>
[Source](https://rospibot.azw.pt/automec-ad-user-commands-v02/)


**Further notes**
* cmd_vel is the "raw" velocity
* and cmd_velin is the velocity with a threshold that if the velocity input >0.1 then velocity to the robot = 0.5 


## Robot car
The current robot04 has 4 cameras. One is the signal camera and the other 3 are the road cameras.
<br>
```
<jointname="camera_rgb_joint"type="fixed">
<originxyz="0.003 0.0 0.45"rpy="0 0 0"/>
</jointname>
```
<br>
To change the height : z value of origin.<br>
To change the inclination (**ROLL** , the roll parameter as is defined is the regular pitch in general terms): change the r value in origin of camera_joint.<br>
Example configuration:<br>
<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/camera_config_1.png" alt="Camera config" width="275" height="300"/>
