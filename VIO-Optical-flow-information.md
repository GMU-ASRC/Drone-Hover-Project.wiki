# Overview

Within the last month, we have been tasked with implementing a new method of autonomous navigation and real time processing. The current age of drone deployment has dictated that we get rid of GPS based navigation due to its heavy reliance on external communication, which is very easily disposable to jamming and cyber attacks. 

Ego motion is the idea of self direction that only allows calculation to be done internally, without external telemetry monitoring or way point navigation. There are certain components that already track the motion of the drone such as the inertial measurement unit (IMU), containing an accelerometer and gyroscope to track linear and axial motion. For more information on IMUs, look at [this wiki](Drone-Components).

We want to add to the drone's hardware footprint to take these calculations and develop control techniques to increase trajectory and spacial awareness. The overall goal of this research line is to implement autonomous behaviors such as milling and navigation to satisfy new requirements for applications in defense and homeland security. 

<img width="600" height="300" alt="algorithms-18-00019-g001" src="https://github.com/user-attachments/assets/57ad8109-6d2c-4097-becf-c82e16f46695" />


# Mission statement

## Develop a real time visual control techniques to autonomously navigate an enclosed area on a modest drone. 

# Visual Inertial Odometery

Visual Inertial Odometry (VIO) is a control technique that takes the data from a drone's IMU and advanced camera and calculates heading information in discrete time intervals.  

## Components


