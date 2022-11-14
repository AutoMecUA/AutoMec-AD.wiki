# Table of Contents
1. [Hardware Requirements](#hardware-requirements)
2. [Accessing EDUROAM](#accessing-eduroam)
3. [Manual Control](#manual-control)
4. [Car Batteries](#car-batteries)

***
 
# Software Requirements

## Operating System

Our repository is known to work in the **Ubuntu 20.04** operating system. To install it, refer to [this tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) if you want a standalone installation, or to [this tutorial](https://medium.com/linuxforeveryone/how-to-install-ubuntu-20-04-and-dual-boot-alongside-windows-10-323a85271a73) if you want a dual boot installation with Windows 10.

## ROS
As our packages are ROS based, ROS installation is a crucial step. Our packages are developed using **ROS Noetic**.

To install ROS Noetic refer to [this tutorial](https://wiki.ros.org/noetic/Installation/Ubuntu).

Follow the steps 1 and 2 by installing the Desktop-Full Install.

On the 1.5 step, if you are unsure which command to take, if have not changed the default shell for the terminal, use the `Bash` option.



## ROS workspace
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
