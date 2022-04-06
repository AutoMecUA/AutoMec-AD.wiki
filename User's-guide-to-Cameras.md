![Kinectic Image](https://github.com/AutomecUA/AutoMec-AD/blob/doc/wiki/images/Kinectic.JPG)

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


To run just the web camera at home without the car to test the signal recognition run 2 launch files:

Note: the int_camera_id needs to be the correct one, test and try from 0 to 2 usually works.

roslaunch signal_recognition signal_panel_recognition.launch 

roslaunch robot_driving physical_camera.launch 


