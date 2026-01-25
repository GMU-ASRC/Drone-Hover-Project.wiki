# Helpful Documentation for our project!
## Linux Virtual Machine **HIGHLY RECCOMENDED** for all development
Heres a [link to documentation](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#2-create-a-new-virtual-machine) on how to setup a virtual machine so you can install all software packages needed for the project.
## ROS

For a quick preview of what ROS is in one of my documentations, please visit the [[VIO Optical flow information]] documentation!
The rest of the comprehensive documentation in terms of installation, package setup, etc, [please visit this link!](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

>If wanting to contribute to this project, please at least complete the Beginner CLI libraries tutorials of the ROS2 documentation (for python only), it would be very helpful :) 


## Gazebo Installation
The documentation to run and install Gazebo is [here](https://gazebosim.org/docs/latest/getstarted/)

The documentation to navigate the UI can be found [here](https://gazebosim.org/docs/latest/gui/)

The documentation to build a model can be found [here](https://gazebosim.org/docs/latest/building_robot/)

The rest of the basic tutorials such as building sensors and other GUI inquiries can be found [here](https://gazebosim.org/docs/citadel/tutorials/)

## ROS with Gazebo
A basic tutorial for linking ROS nodes and Gazebo sims can be found [here](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Gazebo/Gazebo.html)

### SSHing into the Lab computer for access to Gazebo sim as it has a dedicated GPU (TBD)
```bash
ssh -X username@labcomputer-IP
gz sim world_file.sdf
```
This allows us to view the sim at all times except for when the power is out or someone else is using the computer, however I still need permission to allow this I will provide more info.

## OpenCV documentation
1. [Overview](https://docs.opencv.org/4.x/d9/df8/tutorial_root.html)
2. [Installation](https://docs.opencv.org/4.x/df/d65/tutorial_table_of_content_introduction.html)
3. [Tutorials](https://docs.opencv.org/4.13.0/)
 

## ORBslam documentation (Later slam implementation)
