**NOTE**: This guide is undergoing completion and adjustments. Any sort of errors are expected.

# Table of Contents
1. [Image of the car](#image-of-the-car)
2. [Hardware Requirements](#hardware-requirements)
3. [Accessing EDUROAM](#accessing-eduroam)
4. [ROS cheatsheet](#ros-cheatsheet)
5. [Setting up the manual driving](#setting-up-the-manual-driving)
6. [Changing the car batteries](#changing-the-car-batteries)
7. [Manually Driving the car](#manually-driving-the-car)
8. [rqt_graph](#rqt_graph)
9. [Debugging](#debugging)
10. [Data Acquisition](#data-acquisition)
11. [Training the model](#training-the-model)
12. [Autonomous Driving](#autonomous-driving)
13. [Signal Recognition](#signal-recognition)

***
## Image of the car
<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/car.jpeg" alt="Car image" width="500"/>

 
## Hardware Requirements

This list does not account for the material already in Automec’s inventory.
 
1. Laptop (Linux)
 
2. Laptop charger
 
3. Smartphone with ROS-Mobile installed
 
4. Smartphone charger
 
5. Powerbank (compatible with kinectic)

6. Powerbank charger

Note1: before starting the work with the car it is necessary to check if the car
batteries are charged, with one of 3 ways.
1. Using the charger with the built in mode to battery check
 
2. Using the external battery checker
 
3. Plugging in to the car, turning the ESC ON and checking the lights( if it is blinking slow red then it needs to charge)
 
Note2: the text editor usually used is *gedit* 
 
Note3: the terminal usually used is *terminator* 
 
## Accessing EDUROAM

Using ubuntu GUI:
 
<img src="https://github.com/DanielCoelho112/AutoMec-AD/blob/doc/wiki/images/EDURAM1.png" alt="net" width="400"/>

## ROS cheatsheet
![ROS_cheatsheet1](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/ROScheatsheet_catkin-1.png)
![ROS_cheatsheet2](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/ROScheatsheet_catkin-2.png)
![ROS_cheatsheet3](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/ROScheatsheet_catkin-3.png)

## Setting up the manual driving

### Laptop-smartphone communication (Using ROS-Mobile)
 
#### Step 1
To drive the car the laptop + smartphone need to be connected to the same wifi network. In practice this means creating an hotspot on the smartphone and accessing that same network from the laptop.
Now that the PC and Smartphone are one the same network they can communicate using ROS-MOBILE

#### Step 2
To set up ROS-Mobile:

  1. Copy the parts not crossed out of the ip configurations from the following screenshot:

<img src="https://github.com/DanielCoelho112/AutoMec-AD/blob/doc/wiki/images/master_config.jpg" alt="ROS Mobile ip configurations" width="250"/>

  2. In your laptop's terminal, type `hostname -I`. Write the output (it's your laptop's local ip) in the master url's textbox.

  3. Input your phone's local ip (the one where the ROS-Mobile app is running on). If you don't know how to get it, go to [Get_Local_Ip_Link](https://www.makeuseof.com/tag/find-ip-address-mobile-smartphone/) or search the web for other similar articles.

  4. Set up widgets: 

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/Button1.png" alt="Widget configuration for velocity input" width="250"/>

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/widget_config_dir.jpeg" alt="Widget configuration for steering input" width="250"/>

In the end, the viz should look something like this:

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/VIzButton.png" alt="Viz Layout Example" width="250"/>

#### Step 3
Check if the connection is working and the PC is getting the steering values.
After running roscore [To iniciate to ROS "service"], run:
  `rostopic echo android_input_dir`
This shows the twist messages, direction, the master (laptop) is receiving.

**Notes:**
* If the goal is to test the car with constant linear velocity then it's necessary to check if the ROS-Mobile is sending values that make sense, both using the joystick ( for the direction values ) and the button ( for the velocity values ).
* You should **NOT** change phones in the same work session.


## Changing the car batteries

Currently, Automec has the Absima GreenHorn 5000mAh 2S LiPo batteries and a Charger APC-1. This means that the batteries can hold a maximum of 8,4V and a recomended minimum of 7,4V. It should be charged on the Balance-Charge mode, and, as it is usual in LiPo batteries, it can charge at 1C, that is, in our case, 5A. The charger stops automatically as it reaches 8,4V. As it charges, it should be placed inside the fire-resistant container used for its storage. If you desire to read more into LiPo batteries, Roger's Hobby Center has a very interesting guide in [here](https://rogershobbycenter.com/lipoguide/).

A few simple steps in order to correctly charge the battery:
1. Connect the charger to your domestic electricity using plug 8;
2. Connect balance adapter cable to the charger on plug 7;
3. Connect the battery to the first plug in the balance adapter;
4. Connect the battery to the charger, using plug 6. Be careful and connect according to the colours. That is, the red cable to the red plug and the black cable to the black plug;
5. Select the battery tipo (LIPO Battery), select the mode (BAL-CHR), number of cells (2S), battery capacity (5000mAh) and the charging current (5A). You can select these parameters using the START button to confirm, the plus (+) button to increase, the minus (-) button to decrease and the STOP button to return to the last parameter;
6. Press the START button during 2 seconds to start the charging process.

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/battery_exterior.png" alt="Exterior description of battery layout" />

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/battery_cables1.jpg" alt="Photo of battery cables mapping - 1" width="250"/>

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/battery_cables2.jpg" alt="Photo of battery cables mapping - 2" width="250"/>

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/battery_current_values.png" alt="Example of battery values of the electric current" width="450"/>

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/battery_2s.jpg" alt="Battery 2s" width="250"/>


## Manually Driving the car

**Note:** before testing the car on the ground it is good practice to set it up on top of 2 chairs above the
ground to check if everything is ok.

In this guide it is assumed that the driving is “ real “ ( with the camera connected and with the intent
do train the model to do autonomous driving, therefor all the necessary steps all listed).

### Turning the car ON

#### Step 1: **Turn on the ESC** before connecting the arduino to its power supply (laptop).

#### Step 2: **Connecting the arduino to the laptop (blue USB cable).

#### Step 3: **Connecting the camera** to the laptop

Note: If the camera doesn't work it's necessary to change the code from camera2topic.py
 to the correct value of the camera port 
line 7* :  cap = cv2.VideoCapture(**2**)
Trial and error from value of **0** to **5** until it works

*The referred content might not be in line 7. For finding where it is using bash, enter:
 `grep -n "VideoCapture" camera2topic.py`, which works as a wordfind for file camera2topic.py for term VideoCapture.

#### Step 4: **Setting up ROS**
  * `roscore`
  * `rosrun rosserial_python serial_node.py /dev/ttyUSB0`
  

  * Extras
    * `rqt` running 'rqt' enables the driver to see what the camera sees and is very usefull to aid in the driving
    

#### Step 5: Driving the circuit
Free driving:
* `roslaunch physical_bringup traxxas_free_drive.launch`

Free driving with kinectic:
* `roslaunch physical_bringup  traxxas_free_drive_kinectic.launch`


Some notes about the driving:
* It takes some practice so the driver must get used to the car before going for a “real drive” ( with 
the intent to acquire data).
* Minimizing visual noise is key: the objective is to have a controlled and constant enviroment (for now).
* Driving in a strait line or circle, in other words with the same constant cornering radius, is pointless
because the model sees different images always associated with the same steering input. No matter 
if the car goes off the track it stays with the same steering angle.


## rqt_graph

rqt_graph is a very useful ROS tool that helps visualise what nodes and topics are active in the 
current ROS computational graph.
This is the graph after setting up ROS with the aforementioned commands.
<br>
**Warning!** Where, in the graph, is shown /android_Input{2,3}, it should be /android_input_{vel,dir}.
![rqt_graph example](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/new_rqt_graph.png)

## Debugging
### Debugging on 1 machine

To better understand what is going on it is necessary to check all 4 topics related to the car control.
Open 4 windows on terminator and run, on each one, each of the following commands (one command for each window):
* `rostopic echo android_input_vel`  -boolean messages from ROS-Mobile
* `rostopic echo android_input_dir`  -twist messages from ROS-Mobile
* `rostopic echo pub_vel`            -integer values being sent to the arduino
* `rostopic echo pub_dir`            -integer values being sent to the arduino

runnning * `rostopic list`   prints the information about active topics
![Debug layout](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/debug_menu.png)

### Debugging on multiple machines
#### Steps
1. Get both PCs local IP: Run `hostname -I` for a computer's local IP on the current network
2. Add the following lines to the file ~/.bashrc (replacing the content within brackets with the IP addresses provided by the ones provided previously, deleting the brackets thereafter): <br>
```
export ROS_MASTER_URI=http://<IP address of the computer running the ROS master (server)>:11311
export ROS_IP= <IP address of the current computer>
```

3. Save and exit the editor (if used), then reload the bash using the `bash` command.



## Data Acquisition
After the driver is comfortable handling the car, the next step is to acquire the data to train the model. <br>

Driving with intent to write:
`roslaunch physical_bringup traxxas_drive_write.launch folder:=setX`

Driving with kinectic with intent to write:
`roslaunch physical_bringup traxxas_drive_write_kinect.launch folder:=setX`

### Notes
Please do not change batteries during a data aquisition session, it can break the code. <br>
When running a **write.py** only when commands are sent from ROS-Mobile is the data being written. <br>
_Direction values = 0 in the CSV file **must be avoided** otherwise it could have a significant effect on the model._ <br>
After editing the file in order for it to be saved the file must be closed. This is important to remember when joining diferent
sessions of training in the same csv file.
Before starting the recording it is necessary to check the stability of the camera: if the wood 
structure is fixed well in place. If it isn’t then a wrench ( “chave inglesa”) is used to tight the bolts 
and nuts.<br>
When uploading the dataset to Automec’s Teams the folder must be zipped, otherwise the upload is
too slow. 
It is good practice to indicate the conditions of the room/car when the data was acquired.

The 3 columns in the csv file :
-A Name of image 
-B Steering angle ( from the twist messages, joystick ) 
-C Velocity ( from the boolean messages, button )


<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/driving_log_csv_example.png" alt="Driving log csv example" width="400"/>
<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/road_images_folder.png" alt="Road Images folder" width="400"/>

One way to select a big number of lines, to delete for example, is to manually insert the number of the lines in the upper left corner in green.

<img src="https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/sheets_selection.png" alt="Sheets selection" width="450"/>


## Training the model

Before training the model it's necessary to check if the csv file is clean: lines with only 0s should be deleted.

To train the model:

with cnn1:
`roslaunch physical_bringup traxxas_training1.launch folder:=setX model:=modelX.h5`


with cnn2:

regular cnn2 (constant speed):

`roslaunch physical_bringup traxxas_training2a.launch.launch folder:=setX model:=modelX.h5`

cnn2 with transfer learning (constant speed):

`roslaunch physical_bringup traxxas_training2a_tf.launch.launch folder:=setX model:=modelX.h5`

cnn2 with variable speed:

`roslaunch physical_bringup traxxas_training2av.launch.launch folder:=setX model:=modelX.h5`

![Steering angle distribution](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/steering_angle_distribution.png)

Expected results of the angle distribution on the permanent track in DEM look something like this image above.

2. Closing the 2 graph tabs will start the training.

Training results:

![Autonomous driving](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/training_results.png)


## Autonomous Driving

![Autonomous driving](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/auto_driving.png)

After the model is trained, the next step is to validate the results with real autonomous driving.


If it's driven with cnn1 models: <br>
`roslaunch physical_bringup traxxas_drive1.launch model:=modelX.h5` - using an USB camera. <br>

`roslaunch physical_bringup traxxas_drive1_kinect.launch model:=modelX.h5` - using a Kinect V1. <br>


If it's driven with cnn2 models with constant speed: <br>
`roslaunch physical_bringup traxxas_drive2a.launch model:=modelX.h5` - using an USB camera. <br>

`roslaunch physical_bringup traxxas_drive2a_kinect.launch model:=modelX.h5` - using a Kinect V1. <br>



If it's driven with cnn2 models with variable speed: <br>

`roslaunch physical_bringup traxxas_drive2av.launch model:=modelX.h5` - using an USB camera. <br>

`roslaunch physical_bringup traxxas_drive2av_kinect.launch model:=modelX.h5` - using a Kinect V1. <br>


**Note:** To stop the car, not only is necessary to **stop the process previously started, but also clicking the 
reset button on the arduino.** This usually involves 2 people: One holds the car  above the ground 
and the other closes the process and resets the arduino.

## Signal Recognition

Signal recognition is an import part for the robot. For that purpose, a couple of cameras are needed, one for lane detection, other for signal detection. The code is built for a Kinect V1 used on lane recognition and an USB camera used on signal recognition. <br>

To try the signal recognition detached from the rest of the autonomous driving, use: <br>

`roslaunch physical_bringup signal_usbcam.launch` <br>

To use the signal recognition in conjunction with the ML driving, use: <br>

`roslaunch physical_bringup traxxas_drive_signal1.launch model:=modelX.h5` - using CNN1. <br>

`roslaunch physical_bringup traxxas_drive_signal2a.launch model:=modelX.h5` - using CNN2 with constant velocity. <br>
