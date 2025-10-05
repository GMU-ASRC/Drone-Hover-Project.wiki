# Overview

Within the last month, we have been tasked with implementing a new method of autonomous navigation and real time processing. The current age of drone deployment has dictated that we get rid of GPS based navigation due to its heavy reliance on external communication, which is very easily disposable to jamming and cyber attacks. 

Ego motion is the idea of self direction that only allows calculation to be done internally, without external telemetry monitoring or way point navigation. There are certain components that already track the motion of the drone such as the inertial measurement unit (IMU), containing an accelerometer and gyroscope to track linear and axial motion. For more information on IMUs, look at [this wiki](Drone-Components).

We want to add to the drone's hardware footprint to take these calculations and develop control techniques to increase trajectory and spacial awareness. The overall goal of this research line is to implement autonomous behaviors such as milling and navigation to satisfy new requirements for applications in defense and homeland security. 




# Mission statement

## Develop a real time visual control techniques to autonomously navigate an enclosed area on a modest drone. 

# Visual Inertial Odometery

Visual Inertial Odometry (VIO) is a control technique that takes the data from a drone's IMU and advanced camera and calculates heading information in discrete time intervals.  

## Mathematical overview
VIO uses certain control techniques to generate spacial awareness by taking frame by frame pictures and samples of its environmnent and movement. This is done through means of linear algebra, Laplace analysis, physics and signal processing (not independent of one another). 

Here is a typical block diagram of VIO

## Components
### Camera
Cameras typically used in VIO are a combination of depth cameras and high quality digital cameras. VIO needs to know where it is in 3D space relative to other objects. 
