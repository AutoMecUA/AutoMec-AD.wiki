**Before we start, upgrade and update your system.**

1| sudo apt-get update

2| sudo apt-get upgrade

**Install all dependencies.**

1| sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev

**Get the libfreenect repository from GitHub.**

1| git clone git://github.com/OpenKinect/libfreenect.git

**Install libfreenect.**

1| cd libfreenect

2| mkdir build

3| cd build

4| cmake -L ..

5| make

6| sudo make install

7| sudo ldconfig /usr/local/lib64/

**To use kinect as non-root user run:**

1| sudo adduser $USER video

2| sudo adduser $USER plugdev

**Add some device rules.**

1| sudo nano /etc/udev/rules.d/51-kinect.rules

**Paste and Save the following:**

# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02b0", MODE="0666"
# ATTR{product}=="Xbox NUI Audio"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02ad", MODE="0666"
# ATTR{product}=="Xbox NUI Camera"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02ae", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02c2", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02be", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02bf", MODE="0666"

**To see if the libfreenect is working correctly run:**

1| freenect-glview


