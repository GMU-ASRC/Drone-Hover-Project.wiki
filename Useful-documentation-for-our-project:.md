# Helpful Documentation for our project!
## Linux Virtual Machine **HIGHLY RECCOMENDED** for all development
Heres a [link to documentation](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#2-create-a-new-virtual-machine) on how to setup a virtual machine so you can install all software packages needed for the project.
## ROS
For a quick preview of what ROS is in one of my documentations, please visit the [[VIO Optical flow information]] documentation!
The rest of the comprehensive documentation in terms of installation, package setup, etc, [please visit this link!](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)


## ROS with Gazebo
### Here are the commands used to install Gazebo on ROS:
Updating system and sourcing ROS:
```bash
sudo apt update 
# If not done so, source your repository:
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
Installing and running Gazebo package for ROS:
```bash
sudo apt install ros-humble-ros-gz
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:=empty.sdf 
```

### Setting up VNC viewer onto Jetson/local device on Linux:
We are primarily going to use the computer in the lab to do our simulations because it has a deticated graphics card for rendering our complex movements, however, rendering on a laptop using your CPU is possible with lower speeds and refresh rates.

### Setting up on local machine with software rendering


