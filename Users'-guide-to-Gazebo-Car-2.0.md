## Pre-requisites
**Dependencies**<br>
First, make sure you have [ros](http://wiki.ros.org/Installation) installed on your machine.

To run the code on the virtual environment, you need to install these dependencies:<br>
`sudo apt-get install ros-noetic-ros-controllers ros-noetic-ackermann-msgs`

## World and light sources
![Gazebo image](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/Gazebo_Screenshot.png)<br>
This world represents at scale the official track.


To launch just the world itself, run:<br>
`roslaunch simulation_environment arena.launch`

In addition, after running the previous command, to launch the signal panel, run:<br>
`roslaunch simulation_bringup signal_panel.launch`<br>
![Signal_Panel](https://github.com/AutoMecUA/AutoMec-AD/blob/doc/wiki/images/Signal_panel.png)

Without terminating this window, by pressing the different numbers, the signal panel changes.

## robot05

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/Robot05.png" alt="Robot05" width="500" height="400"/> <br>
<!--TODO resize this image to smaller proportion-->

This robot has four cameras:
 * lane kinect camara center
   * The main navigation camera (on top, centered and looking down)
 * signal kinect camara
   * The only signal camera (down, centered and looking up)
 * lane camara left
   * Secondary navigation camera (on top, left side, looking down)
 * lane camara right
   * Secondary navigation camera (on top, right side, looking down)

### Nomenclature / Versions
Robot05 has different versions regarding the position and angle of the **lane kinect camara center**

Example:
Breaking down the robot05_03_060 name: <!--TODO explain better the following topics-->
 * 03 refers to the angle (roll unit)
 * 060 refers to the height

Note: This nomenclature should be followed as a standard.

### How to change the **lane kinect camara center** parameters
Go to the file .urdf.xacro you want to change, e.g.: _AutoMec-AD/traxxas_description/robot05_03.urdf.xacro_, and
change it's contents like the following example:

```
<jointname="camera_rgb_joint"type="fixed">
<originxyz="0.003 0.0 0.45"rpy="0 0 0"/>
</jointname>
```
The tag originxyz value refers to the pose (position + orientation) of the camera.

<br>
To change the height : z value of origin. In this case, _0.45_ <br>
To change the inclination (**ROLL** , the roll parameter as is defined is the regular pitch in general terms): change the r value in origin of camera_joint (in this case, the first number, _0_).<br>
Example configuration:<br>
<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/camera_config_1.png" alt="Camera config" width="275" height="300"/>


Recommendation: When making permanent changes in the robot parameters, it is advisable to make a backup copy of the old robot in order to preserve the it's parameters.

## Launch a free drive

<img src="https://github.com/AutoMecUA/AutoMec-AD/blob/doc/wiki/images/rqt_gazebo.png"
alt="Rqt Gazebo" width="500" height="400"/>

To launch a free drive, which includes the world + the robot05, run:<br>
`roslaunch simulation_bringup traxxas_free_drive.launch`

To test if everything works fine without driving the car, run:<br>
`rostopic pub -r 10 /cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.1, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'`.
This pushes the car forward.

In order to manually drive the car, run `rqt`.

The two necessary services are:
 * Image View (from plugins-> visualization), which shows the camera output
 * Robot Steering (from robot tools), which enables the driving process

In the rqt image view window, to select the **lane kinect camara center**'s output, choose _/3d_image/image_raw_.

In the robot steering window, the topic is _/cmd_vel_ (note: verify there are no spaces in the topic name).

## _rqt_graph_

<img src="https://github.com/AutoMecUA/AutoMec-AD/blob/doc/wiki/images/gazebo_rqt_graph.png"
alt="Gazebo rqt graph" width="1000" height="150"/>

This is the gazebo rqt graph when the _/cmd_vel_ is the selected topic.

## Data acquisition

Session for data gathering and saving for subsequent training: <br>
`roslaunch simulation_bringup traxxas_drive_write.launch folder:=setX`

## Training the model

Train with a saved session's data: <br>
`roslaunch simulation_bringup traxxas_training1.launch folder:=setX model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_training2a.launch folder:=setX model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_training2av.launch folder:=setX model:=modelX.h5`<br>

## Autonomous Driving

After the model is trained, the robot is ready for driving autonomously.
Run:<br>
`roslaunch simulation_bringup traxxas_drive1.launch model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_drive2a.launch model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_drive2av.launch model:=modelX.h5`<br>

Autonomous driving using a previously trained model w/ traffic signs recognition.
Run:<br>
`roslaunch simulation_bringup traxxas_drive_signal1.launch model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_drive_signal2a.launch model:=modelX.h5`<br>
`roslaunch simulation_bringup traxxas_drive_signal2av.launch model:=modelX.h5`<br>

Remember, to control the signs, use: <br>
`roslaunch simulation_bringup signal_panel.launch`<br>