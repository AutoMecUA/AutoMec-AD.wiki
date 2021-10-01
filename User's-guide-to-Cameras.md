A crucial instrument for every autonomous vehicle is a RGBD (Red Green Blue Depth) Camera. One of the most accessible and affordable ones is the Kinect. To use it, a wide array of drivers and packages are needed. The one mostly used here is the open source *libfreenect*. The setup will be described here. It is known to be compatible with Ubuntu 20.04 and ROS Noetic. <br>

Firstly, install all the dependecies needed: <br>
`sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev`

With that out of the way, download the libfreenect repository to the directory of your liking: <br>
`git clone git://github.com/OpenKinect/libfreenect.git`

After that, make and install the code: <br>
`cd libfreenect` <br>
`mkdir build` <br>
`cd build` <br>
`cmake -L ..` <br>
`make` <br>
`sudo make install` <br>
`sudo ldconfig /usr/local/lib64/` <br>

running the kinect:    freenect-glview