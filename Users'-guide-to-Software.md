# Table of Contents
1. [Software Requirements](#software-requirements)
2. [AutoMec's Code](#automecs-code)

***
 
# Software Requirements

## Operating System

Our repository is known to work in the **Ubuntu 20.04** operating system. To install it, refer to [this tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) if you want a standalone installation, or to [this tutorial](https://medium.com/linuxforeveryone/how-to-install-ubuntu-20-04-and-dual-boot-alongside-windows-10-323a85271a73) if you want a dual boot installation with Windows 10.

## ROS
As our packages are ROS based, ROS installation is a crucial step. Our packages are developed using **ROS Noetic**.

To install ROS Noetic refer to [this tutorial](https://wiki.ros.org/noetic/Installation/Ubuntu).

Follow the steps 1 and 2 by installing the Desktop-Full Install.

On the 1.5 step, if you are unsure which command to take, if have not changed the default shell for the terminal, use the `Bash` option.



### ROS workspace
Nextly, in order to operate ROS correctly, you would need to create a ROS workspace.
Please follow the step 3 of [this tutorial](https://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).
In addition to the steps named in the tutorial, you need to change your terminal configuration file. 
If you use bash (default in ubuntu), you would need to change the file `.bashrc`, and if you use zsh, change `.zshrc`.
Please add:
```
source ~/catkin_ws/devel/setup.bash
```
for bash, and for zshell:

```
source ~/catkin_ws/devel/setup.zsh
```

Another useful command to place in this file is an alias for the ROS compilation tool `catkin_make`.

Please place:
```
alias cm="catkin_make --directory ~/catkin_ws -j *insert number of your CPU threads*"
```
on .bashrc/.zshrc. When you want to compile, simply place the `cm` command in the command line.

## Other ROS packages
Our code is dependent of other ROS packages. 

### Odometry Packages
These packages are responsible for the odometry. Please install using this command:
```
sudo apt-get install ros-noetic-ros-controllers ros-noetic-ackermann-msgs ros-noetic-navigation
```
And please clone [this repository](https://github.com/CIR-KIT/steer_drive_ros) to your ROS workspace (default is `~/catkin_ws/src`). Change the git branch to the `melodic-devel` branch. This process can be done with the following commands:


```
cd ~/catkin_ws/src
git clone https://github.com/manuelgitgomes/steer_drive_ros.git
cd steer_drive_ros
git switch melodic-devel
```


### Sensor Packages
### RGB camera
To use the RGB cameras, please install the following packages:
```
sudo apt-get install ros-noetic-usb-cam
```

#### RGBD camera
![Kinect Image](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/kinect.JPG)

A crucial instrument for every autonomous vehicle is a RGBD (Red Green Blue Depth) Camera. One of the most accessible and affordable ones is the Kinect. To use it, a wide array of drivers and packages are needed. The one mostly used here is the open source *libfreenect*. The setup will be described here. It is known to be compatible with Ubuntu 20.04 and ROS Noetic. <br>

Firstly, install all the dependecies needed: <br>
```
sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev ros-noetic-rgbd-launch
```

With that out of the way, download the libfreenect repository to the directory of your liking: <br>
```
git clone https://github.com/OpenKinect/libfreenect.git
```
After that, make and install the code: <br>

```
cd libfreenect
mkdir build
cd build
cmake -L ..
make
sudo make install
sudo ldconfig /usr/local/lib64/

```

To run the kinect use:    
```
freenect-glview
```

Now, if you already have your catkin workspace directory created, you just need to download the required ROS package to work with freenect. So, for that you must run:

```
cd ~/catkin_ws/src
git clone https://github.com/ros-drivers/freenect_stack.git
```
In order to ROS recognize the examples from freenect you must use a make command:

```
cd ..
catkin_make
```
Now ROS need to find where the files are going to, so for that:

```
source devel/setup.sh
```


Finally, you just need to launch the freenect example to have the topics sent from Kinect.

```
roslaunch freenect_launch freenect.launch depth_registration:=true
```

## Simulation environment

In order to correctly run the simulation environment inside Gazebo, it is needed to write inside your .bashrc/.zshrc the following lines:

```
export GAZEBO_MODEL_PATH="`rospack find prometheus_gazebo`/models:${GAZEBO_MODEL_PATH}"
export GAZEBO_MODEL_PATH="`rospack find prometheus_gazebo`/models/VerticalSignals/circular_signals:${GAZEBO_MODEL_PATH}"
export GAZEBO_MODEL_PATH="`rospack find prometheus_gazebo`/models/VerticalSignals/quadrangular_signals:${GAZEBO_MODEL_PATH}"
export GAZEBO_MODEL_PATH="`rospack find prometheus_gazebo`/models/VerticalSignals/triangular_signals:${GAZEBO_MODEL_PATH}"
```

## Pytorch

Our code is dependent of Pytorch to drive the car and to perform semantic segmentation. Please install it using [this tutorial](https://pytorch.org/get-started/locally/). Please install the CUDA version if you have a GPU.

# AutoMec's Code
Nextly, instructions to run our code will be presented.

## Bringup
This section will focus on how to bringup an environment for both simulation and real situations.
### Simulation
To start Gazebo, a physics simulator, use:
```
roslaunch prometheus_gazebo arena.launch
```
And use the following command to start the signal panel at the crosswalk:

```
roslaunch prometheus_gazebo signal_panel.launch
```

To spawn the car in simulation, please use:
```
roslaunch prometheus_bringup bringup.launch sim:=true
```


### Real


To launch the car in a real environment, please use:
```
roslaunch prometheus_bringup bringup.launch
```


### Common commands
Optionally, you can also add some visualization, and control with a game console controller:

```
roslaunch prometheus_bringup bringup.launch sim:=*add environment used* visualize:=true controller:=true
```

You can also change the linear velocity in m/s:

```
roslaunch prometheus_bringup bringup.launch sim:=*add environment used* linear_velocity:=0.5
```

All these parameters are interchangeable and can be used simultaneously.

## Driving Deep Learning

Our approaches uses a Convolutional Neural Network (CNN) to control the car. The CNN needs two steps before running a model:
* Dataset Writing
* Model Training

### Dataset Writing

To write the dataset, please run:

```
roslaunch prometheus_driving dataset_writing.launch
```

A window shall appear with the view of the top camera. When the car is moving, the dataset is recording. 

To save the dataset, press "s" on the window. After pressing "s", a comment prompt is presented in the command line. Add a comment if you wish to.

To quit without saving, press "q".

[comment]: <> (TODO: add image of window)

### Model Training

The networks are trained using the dataset written in the previous step. To train the model, please run:

```
rosrun prometheus_driving model_train.py -d *dataset name* -fn *model name* -m '*Network architecture*' -n_epochs 30 -batch_size 150 -loss_f 'MSELoss()' -nw 4 -lr 0.001 -lr_step_size 10 -c 0 
```

To start the training it's necessary to specify the dataset name, the model name, the network architecture. The hyperparameters can be tweaked to your liking. In case you want to change the GPU used, please change the flag -c being 0 the default. If the -c flag is not used, the training will be done in the CPU.

Currently, the following network architectures are available:
* Nvidia_model()
* Rota_model()
* LSTM() (LSTM with the Nvidia model)
* MyViT() (Vision Transformer)

Other architectures are available, but the results are not as good as the ones presented above.

If you want to visualize the training loss and the accuracy, please add the flag -v.


### Running the model
To run the model, please use:

```
roslaunch prometheus_driving ml_driving.launch model_name:=*insert model name*
```

## Signal recognition
To launch the signal detection, please use:

```
roslaunch prometheus_signal_recognition signal_recognition.launch 
```
If you already define the color mask, run this command instead:

```
roslaunch prometheus_signal_recognition signal_recognition.launch mask_mode:=false
```

If you want to run the model without using the signal detection, please launch the following command to start the driving:

```
rostopic pub /signal_detected std_msgs/String "pForward"
```

## Complete Driving

If you want to run the complete driving experience, please use:

```
roslaunch prometheus_bringup main_driving.launch model_name:=*insert model name* 
```

## Semantic Segmentation

To run the semantic segmentation two steps are needed:
* Dataset Writing/Labeling
* Model Training

### Dataset Writing/Labeling
In order to obtain the dataset please follow the instructions above in the Dataset Writing section. Afterwards it's necessary to label the dataset. To do so RoboFlow can be used. The dataset can be uploaded to RoboFlow and the labels can be done there. After the labeling is done, the dataset can be downloaded and used to train the model.

Currently the following classes are available:
* driveable (right lane)
* driveable_alt (left lane)
* parking 
* crosswalk 

### Model Training
In order to train the model, please run:

```
rosrun prometheus_semantic_segmentation model_train_semantic.py -d *dataset name* -fn *model name* -n_epochs 100 -batch_size 50 -m '*Network architecture*' -loss_f 'CrossEntropyLoss()' -nw 4 -lr 0.001 -lr_step_size 50 -c 0 
```

To start the training it's necessary to specify the dataset name, the model name, the network architecture. The hyperparameters can be tweaked to your liking. In case you want to change the GPU used, please change the flag -c being 0 the default. If the -c flag is not used, the training will be done in the CPU.

Currently, the following network architectures are available:
* SegNetV2()
* UNet()
* DeepLabV3()

### Running the model
To run the model, please use:

```
roslaunch prometheus_semantic_segmentation semantic_segmentation.launch model_name:=*insert model name*
```  



