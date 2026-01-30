# Overview

When humans drive cars, they usually use GPS to get directions, but if the GPS suddenly stops working, it's usually not the end of the world - it's not like losing GPS should cause someone to crash. Drones are a different story: Because they're in the air, drones are subject to drift. Whether it's the wind, or just not being precise enough with the control stick, one can't just assume a drone will just stay still on its own, without any control inputs. Autonomous drones use GPS to get their global position, and correct for drift. If it detects that its going off course, it can figure out what direction it needs to go to get back on course. And it can autonomously hover in one place, even in strong winds, all thanks to GPS.

But what if you don't have GPS, or any other way to get your position in a global reference frame?

You might be thinking, "Where on Earth is there no GPS/Glonass coverage? I thought GPS worked everywhere". There are several places where there's spotty or no GPS coverage: Indoors, underground (yes, [people fly drones in caves and sewers](https://www.flyability.com/sewer-drones)), and in hostile environments where GPS signals may be jammed or spoofed. 

We have been tasked with flying drones **autonomously**, but ***without GPS***.

At a bare minimum, we'd like to know the quadcopter's *speed* and *heading*. This is what we need to be able to perform basic autonomous flights (i.e. have the drone fly roughly where we want it to).

There are two major goalposts that we'd like to reach:

1. Have a drone hover in-place without GPS
2. Execute a *milling* behavior using a swarm of drones (without GPS, of course.)
  * The bare minimum capabilities needed for milling are that a robot must be able to sense if it can "see" another friendly robot within its field-of-view (FOV), and also move forwards and turn at a specific speed and turning rate.

This document will outline some of the technologies and techniques that we may need to use to achieve this.

![images](https://github.com/user-attachments/assets/969bd0e7-6c6d-4eb7-b887-7b97e1b6acf2)

## Mission statement

> Develop hardware, software, and control algorithms to perform autonomous flight on a drone.

# Visual Inertial Odometery

Visual Inertial Odometry (VIO) is a control technique that takes the data from a drone's IMU and advanced camera and calculates heading information in discrete time intervals.  

## Mathematical overview
VIO uses certain control techniques to generate spacial awareness by taking frame by frame pictures and samples of its environmnent and movement. This is done through means of linear algebra, Laplace analysis, physics and signal processing (not independent of one another). 

Here is a typical block diagram of VIO

<img width="600" height="300" alt="algorithms-18-00019-g001" src="https://github.com/user-attachments/assets/57ad8109-6d2c-4097-becf-c82e16f46695" />


### Camera Inputs
The camera uses distinct pixles frame by frame to calculate change in motion and trajectory. These pixels are known as **feature data**, or pixels that contain sharp contrasts relative to the rest. Feature data is taken in as an (x, y) coordinate and translated to a position in 3D space, specifically Cartesian, polar and velocity vectors.

<img width="300" height="150" alt="videostabilize_pm_05" src="https://github.com/user-attachments/assets/d44eec48-930a-48c5-9e6a-dacbf8325e17" />


### Preliminary Image Processing 
Typically when an image is taken, there is distortion due to the curvature or fish eye of the camera, and needs to be rectified first. This is just one of the many factors that need to be taken into consideration when using a frame to calculate heading

<img width="300" height="150" alt="Vm66j" src="https://github.com/user-attachments/assets/c702dab1-acee-44ba-a3f0-6f4f436c0cc4" />

### Disturbances within an image 
Disturbances within an image can seriously affect the output of the VIO processor. Having as high of visual quality as possible is integral to the way the drone moves efficiently to reduce power consumption and time navigating. 

Disturbances can contain the following:
- Visual noise
- Distortions (previously mentioned)
- cleanliness of the lens
- quality of the camera (or lack there of)
- processing power/speed


There are numerous processing techniques that try to eliminate these disturbances, however some of them aren't cost affective or suitable for our applications. These constraints will be further researched. 

![Untitled](https://github.com/user-attachments/assets/fb5b1009-1d00-416d-add8-1258fac8024f)


### Computer Vision
Computer Vision or "CV" for short is a method to optimally identify objects/live organisms based off their feature points. Generally CV's purpose is to classify objects the same way humans do, usually through pattern recognition and perception, even though this isn't usually the case. CV is a direct application to machine learning as the technique is linked to finding mathematical similarities between large datasets of specifically images. 

### Math behind CV
All though the method uses machine learning, the underlying math is typically found in undergrad-masters level computer science classes. 
- Convolutional Neural Networks (Convolution)
- Advanced Linear Algebra techniques such as weighted sums and moving averages
- Statistical modeling

Deep learning aspects is where ML comes into play here. Utilizing large data sets and applying correlations is where large infrastructure is needed to gather accurate results. 

>In the context of our project, we will be using it for identification and optimizing the results/cut the processing power needed for each image. If we can train our device on the environment preliminarily, we can cut down the active processing needed to gather all information for effective navigation. 

### Optical Flow
Optical flow is the most powerful technique used when extracting essential data from the camera/IMU and using it in an effective manner. Without any deep learning CV techniques, we can use optical flow to process changes in motion using previously mentioned mathematics.

Optical flow captures apparent motion by evaluating feature points in an image and making what's known as a "motion field." This is done through a means of tracking brightness patterns. Optical flow is the metric used to measure these brightness patterns pixel by pixel, and is determined by the relative change in brightness amongst a range of pixels. The quality of the pixels changes over time, so we will discuss methods to quantify this quality later in the wiki.

![Untitled](https://github.com/user-attachments/assets/6b3f091a-ad12-4136-af8c-8677796b79b5)


### Control Algorithms
Within the drone itself, it uses control algorithms for stabilization. We will be using the same ideas bridging the already processed image to the output of current direction and velocity. 

We don't necessarily have to design a controller for our application (in fact we shouldn't), however having an understanding of the math behind it is essential for determining the right product for our design.

### Block diagrams
We will be simplifying most calculations and functions of VIO to blocks and connecting them with arrows to show the sequence of the calculation process. This helps engineers understand the system whilst leaving in the most crucial information without further confusing the idea.

<img width="300" height="150" alt="Block-Reduction-Technique" src="https://github.com/user-attachments/assets/d0e70c17-24fc-478e-a19f-7dd719f7ebd4" />

The system above represents a feed back loop that has an input variable, in our case it's the camera, and the output is some actuation, in our case, its movement. The system above essential takes the output, compares it to the input, and applies transformations to get closer to that output. We will be implementing this idea (as well as other advanced techniques) to synthesize/add precision to our desired output. 

>This is just a high level overview of controls to apply intuition in examining different systems, not needed for the actual product. 

### Fusion
Fusion is the idea of combining data at different speeds and smoothing it over time. For instance, your IMU data and your camera data will be coming in at different rates and qualities. Effectively managing the flow of this data is integral to your output motion. The overall notion is that your IMU data will be nosier and streamed faster since it is a direct result of internal mechanical actuation. The system will use a control system (as discussed above) containing filters and other active controllers to smooth this data and use it as reference for the next calculations. 

As stated before, in determining optical flow metrics, the quality of the camera data is going to heavily vary. Deploying fusion control techniques will allow for the mitigation or prediction of the noise itself. 

![Untitled](https://github.com/user-attachments/assets/9278d333-4af4-4e87-99ef-75ca8a0bcb2b)

>This is a sort of training technique of the drone that builds its own "intuition" over time. However, this is not intuition via deep learning, it is a control/filter technique known as "state estimation."

Examples of these control techniques include the following:
- Kalman filters
- vSLAM
- Optical flow

## Hardware associated with VIO
### Camera
There are three types of cameras used for VIO applications: 
- Monocular
- Stereo
- RGB-D

### Monocular Camera
Monocular cameras collect data with a single lens. This data is two dimensional and needs to be converted to three dimensional spacial awareness. This is one of the downsides to a monocular camera, however, it is low power and optimal for our drones. Models from external processors can be used to do these calculations, and one branch of this research will be determining the ratio of how sophisticated the camera vs it's processor has to be for optimal results. 

![Untitled](https://github.com/user-attachments/assets/520272b1-d5dc-47ad-a182-02783ab2d66f)


### Stereo Camera
Stereo cameras provide depth information (3D) and try to cut out the middle man as much as possible. This is done via the relative change between two sensors. This would be optimal if we had the infrastructure to deploy such a camera, however, even if we did, the speed of a stereo camera is limited and though it can provide more depth information without as much processing, it is simply can't capture at the rate or range we need. Perhaps we can combine this with another high quality camera if possible as a hybrid system, but it is subject to research.

![Untitled](https://github.com/user-attachments/assets/c3402fdf-3f35-49df-90dc-fcd25b5b6a75)

### LiDAR
LiDAR is used for altitude estimation and precise, low to mid range obstacle detection for constraints requiring higher quality data with lower processing. Lasers are used to create a map of intensity via how long it takes for them to travel back to the transducer. This can be integrated via fusion with different sets of data, and can be used to give a better output for camera data. Think of it as providing less frequent patches within an image filled with holes or points of uncertainty, LiDAR can help mitigate some of that

![images](https://github.com/user-attachments/assets/2425001d-f822-494a-b406-9b1217f0e958)

>To learn more about [LiDAR](Drone-Components) visit the Wiki!


### Controllers
The system architecture is broken down into different linked controllers that work to synthesize all information exposed to the drone. There are layers to the processing that directly correlate to the level of the hardware itself

### Low level control
Typically handled by the ESC of the drone, PWM commands are sent to the drone via the flight controller's calculations for stabilization and movement. To learn more about the [ESC](Drone-Components), visit the wiki. 

For other sensors, there is usually an internal micro-controller that handles low level data processing as well as analog to digital conversion. These can include the following:
- STM microcontrollers
- 8 bit Arduino Nano controllers
- ESP32 WiFi boards with built in bluetooth and RF communications

![Untitled](https://github.com/user-attachments/assets/acf96512-3193-481e-a7fa-c58a262adb57)

### Higher level component control
While there are micro controllers that can handle multiple sensors at once, when dealing with multiple hardware interfaces, it is better to have a powerful chip that can fulfill computation and volume constraints. This is where your flight controller and Raspberry Pi come into play. Though used for slightly different applications (flight controller for hardware interfacing and control calculation, Pi for communication and external data monitoring), they essentially serve similar roles in handling networks of sensors and the data that comes from them. 

An example of this is when the flight controller handles data from components such as the IMU, RC controller, external telemetry calculations etc, and processes it all to movement via it's propellers. The FC takes all the data surrounding it and translates it to forms of communication other components can understand, such as PWM for the ESC. This is integral to translating the VIO output to physical movement. 

>We will be using the Raspberry pi to capture wireless telemetry data of the drone for system diagnostics during testing. This can include motor performance, battery level, stability, camera quality and potentially quality of VIO pipeline outputs. 

Examples of high level controllers:
- STM32 (industrial applications)
- [Flight controller](Drone-Components)
- Raspberry Pi 3-5
- Raspberry Pi compute module
- Jetson Nano

![Untitled](https://github.com/user-attachments/assets/fd46b040-641c-4d47-8c88-976a6074c931)


### Middle calculation for higher volume processing (VIO)
We will be specifically researching this implementation for our VIO navigation. This middle man is used to take camera and other component data and process it into commands the flight controller can understand for movement. Essentially, we will be researching different controllers that incorporate all of the mathematical methods discussed in this wiki such that it checks off all of the constraints we have set for our drone such as power, computation and timely/effective execution. 
>Though there isn't a single component that fufills all roles, there is a robust pipeline that can be referenced. 


<img width="248" height="203" alt="Untitled" src="https://github.com/user-attachments/assets/b3696f3b-8adb-4ab0-bb46-d50e9dc2a7f8" />


### Fast low level processing
While this implementation is optional, we can deploy hardware like FPGAs to process inserted signals via a look up table (LUT). This would the the fastest processing technique outside of a GPU. Although it requires less power than a GPU, it is hard to describe hardware at such a level in an FPGA for this high volume of data. This part can be very useful for providing better transitions within the fusion processes in terms of being the first line of defense for noisy samples. 

![Untitled](https://github.com/user-attachments/assets/2865dcbb-0cdf-48ba-8981-01c7403cbc80)

>This can be a powerful tool, however with our current time constraint and experience, this will be hard to implement. 

## Software Simulation Implementations

### Simulation
Simulation is a must have for this project. We need to gather as much data as possible to come up with design constraints, possible discrepancies, and most important, system characteristics to different inputs. We need to understand the subject as much as possible before building stage so the amount of times we iterate can be mitigated (time is not on our side).

### Simulations
The different systems we will be simulating can consist of the following:
- Controls
- Communications
- Image processing
- Drone movement in different conditions
- Internal drone communications (
- VIO pipeline

### Simulation software
There are many different software packages we can use for mathematical, system modeling and organization, this includes the following:
- Python
- ROS
- MATLAB
- Docker
- Netlogo

### Python 
Python is a great tool to use for developers with a limited skill set. It the first technical class engineers at George Mason take and has many packages such as SymPy, Matplotlib, Pandas, and NumPy. Most libraries used for mathematical modeling and plotting use C libraries for multi-threaded calculations, which fast track data synthesis for near real time processing, however it isn't the most suited for such a role. 

<img width="300" height="168" alt="Untitled" src="https://github.com/user-attachments/assets/1d16e99b-9375-4a66-81b4-ab87f134152b" />

### ROS Simulation
Robot Operating System, or ROS is a tool used to make a common high level infrastructure for the scripts associated with its parts. For instance, a typical robot has an ESC, camera, IMU and communications device. ROS takes the scripts associated with each part's function and makes a high level network that allows for advanced system analysis and simulation. Lets say you want to simulate where your robot will go based off certain sensor calibrations or RC inputs, ROS can take one bit of information and make a whole new device without deploying in real life. 

![Untitled](https://github.com/user-attachments/assets/556b0a5f-daef-45a8-8c33-8e403648c787)

>In our case, we will use ROS to simulate the relationship between our camera's input and IMU data to gather system constraints. 

## Software for real life implementation
In our case, we need various software to control and monitor the drone during flight. We usually take most of the software used to simulate and implement it for real life data tracking with the use of slightly different libraries.

For instance, we will continue to use the following for controls and monitoring:
- ROS
- Python
- Mission Planner or QGC

### ROS
Like the simulation, ROS monitors the diagnostics/telemetry of the various components connected to the robot such as motor speed, linear speed, rotation, GPS position, battery level, etc.

The Robot Operating System (ROS) is a software framework used to connect and coordinate the many parts of a robot. Instead of writing one large program that tries to handle everything, ROS lets you split the robot’s functions into smaller, specialized programs called nodes.

Each node handles a specific task — for example, one node might read data from a LiDAR sensor, another might control the motors through PWM signals, and another might handle camera input. These nodes communicate with each other through a network of messages, allowing the robot’s sensors, controllers, and decision-making systems to work together smoothly.

For instance, if a LiDAR sensor detects an obstacle, its node can send that information to the control node (publish a topic). The control node can then react by stopping or adjusting the motor output through the ESC by reading the data from the LiDAR node (subscribe to the topic). This structure makes it easier to design, test, and modify complex robotic systems without rewriting everything from scratch.

<img width="284" height="178" alt="Untitled" src="https://github.com/user-attachments/assets/3a4dbfa8-21f4-43bf-b434-d282c77e9d72" />

### Mission planner and Queue Ground Control
Mission Planer and QGC are known as "ground control station user interfaces" or GCS for short. Like ROS, they are ways to monitor telemetry and diagnostics on a single user interface of a drone, however the only method connecting all components on the drone is the flight controller firmware itself. This is better for a drone than having to connect nodes and topics in ROS since the control techniques to stabilize a drone are more complicated in three space and there are more variables to manage. 

Components like the IMU and LiDAR are instead written in a configuration file with tuned parameters within the software, and scripts are more likely given to an external Raspberry Pi on the drone for more advanced behaviors. The primary uses of GCS is mainly sending waypoints and monitoring position data, and all scripts used to execute those are again issued on a Pi that then sends control signals to the flight controller that manages all internal communications unlike ROS that handles all communications within a robot. 

![Untitled](https://github.com/user-attachments/assets/66a1a09d-945c-4e6e-8092-f4de91fafc78)


# The project

## Introduction
Our plan for the AFCENT line of research is to use VIO and CV to stabilize the drone mid air, then have it move around the room.

## Roles
There will be Roles assigned to each member(s) of the group given they want to help in a particular manner. I want to make something clear, the members of this team are **NOT EXPERIENCED DEVELOPERS**. It is ok to not know something, we are not professionals, we are undergrad researchers. There is guidance associated with each role and it is in the best interest for each member to learn the most they can such that they can work to the best of their abilities with other team members in support of this project. 

Knowledge required for the roles:
This is a research group and I will not treat it like we're contracted to design a complicated system, *we are undergrads after all*, however I would like for the researcher taking up these roles to have some knowledge (whether its background or obtained by reading the documentation) so that we can design the system with as least ambiguity as possible. This git repository contains all the documentation required for each role and anyone with little technical experience could learn with lots of guidance (I reccomend GPT and Claude :))

These roles are supposed to encourage students new to this lab to discover their technical interests for their future careers, this could be hardware, software or both, and later if you stay long enough we will get more advanced with some of the stuff we implement. It is ok that you switch between roles if it doesn't fit you, it is encouraged because you can share your knowledge and make team mates more coherent on what other systems are at play and get a better idea of the "big picture."

### Ros Integrator
The ROS integrator/developer is defined as the role that looks at documentation of different ROS nodes and topics and understands the message, service and action types of the information being published or subscribed (transmitted and recieved) of a specific function pertaining to the drone. 

### Required knowledge:
There is required knowledge for this role and it consists of understanding topics (pun intended) of ROS nodes, topics and messages, as well as services, goals and actions. This information can be found in [this documentation](https://github.com/GMU-ASRC/Drone-Hover-Project/wiki/Useful-documentation-for-our-project:)

Please read everything in the "Installation" and "Concepts" pages, and up to intermediate in the "Tutorials" section in the ROS documentation. In terms of the language used, use whatever you are most proficient in whether it's python or C++, you won't really need to know C++ yet in this project because we aren't dealing with anything low level, however, python knowledge is **strongly encouraged**. 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/cf943e63-bcef-4503-8092-f79639b48d2c" />


### Examples of work associated with this role
- Understanding the velocity outputs of optical flow calculations and ensuring that they contain MAVROS message types so the flight controller of the SITL is able to react accordingly
- Getting high level outputs of ROS topics and viewing their messages in real time within the simulation
- Building packages (networks of nodes) such that the premade nodes and packages we use work within the simulation and are readable for the simulation team. This could be connecting optical flow nodes to flight controller nodes as well as setting up diagnostic systems to monitor the drone flight against the MAVProxy information provided by the SITL

This role won't explicitly contain any node development itself, as in scripts that carry out operations to the drone hardware, it is more of a role that understands the output of said nodes and ensuring correct communication between them such that everything works coherently.

### SITL/Gazebo Integrator

### Required knowledge for this role:
- Drone hardware basics. This is the hardware makeup of a typical drone such as the flight controller, ESC, supporting sensors, inertial measurement unit, motors, etc and all of their functionalities. There is a somewhat comprehensive documentation I wrote on this topic which can be seen [here](https://github.com/GMU-ASRC/Drone-Hover-Project/wiki/Drone-Components). I will add more about the camera and optical flow sensors in that documentation shortly.  
- MAVLink protocol. This is the communication protocol the flight controller uses to decode all information given to it, knowing the bit streams and formats of the information going to the flight controller will give a more comprehensive understanding of the internal transactions. There are also commands associated with this protocol that are required to operate the drone in the Gazebo simulation that is also covered in the documentation. Documentation for this can be found in the documentation section of the wiki. 
- Gazebo UI comprehension is also needed as it is the main interface where we will be viewing the behaviors. Understanding where certain information about the model/world is and how to change it is needed to interface with the actual model itself, not necessarily the drone. 
- Interfacing hardware models in ardupilot. Similar to the ROS role, hardware can be simulated as different models within software. In ROS's case, it is done through a means of nodes and messages, in Ardupilot's case, it is through a means of simulating different physical BUS interfaces and parameter setting. The documentation for this can also be found in the documentation folder.

The SITL integrator role handles all of the operations given to the drone itself within the firmware and communication protocol "MAVLink" being fed to the flight controller. 

This role will examine drone behaviors based off the following:
- Camera inputs
- movement inputs
- other sensor inputs
These behaviors usually consist of linear and rotational movement of the drone that combine into trajectories. As an integrator for the simulation, your job is to understand the communication language of the drone's flight controller and it's supporting commands to interface simulated sensors and components to get a good idea of how the drone will react to certain inputs such as sensors, human input and disturbances.

An example of this is if the optical flow sensor outputs a message to MAVProxy that it's correcting in a certain direction with a velocity, but the drone is still drifting, it is the SITL integrator's job to tune the parameters of the flight controller in the simulator such that the drone is corrected the right amount and it's moving properly.  

### Hardware integrator
This role might be the most complicated of all of them, requiring an understanding of the sensors and hardware components of a drone and where they can all go wrong. The hardware integrator has to understand the tradeoffs of using sensors with different communication types, how they interface physically with the flight controller, their performance metrics: to what extent they affect the drone's behaviors, not just what's on the datasheet or what's presented in simulation, and the worst of all, working around the pitfalls of a sensor/component by tuning the drone manually and going through numerous, numerous trials to no avail. 

### Requirements for Hardware integrator
Hardware integrator needs to read all datasheets presented to them for all components they use on the drone. This is their functionality, the physical connections they use, the protocol that they use and how it interacts/is supposed to interact with the supporting components. The hardware integrator needs to have a robust diagnostic system that can be used when a component doesn't work like it's supposed to or they are unsure of how it does work. **DO NOT GUESS HOW A COMPONENT INTERACTS WITH OTHERS**. This wastes so much time (from experience) and knowing how to fix something earlier will cause you to regret what you are currently doing. One final thing to understand is the internal behavior of a drone's flight controller, ie, how it corrects itself given a set of information from it's various sensors via something like MAVLink or I2C.

If needed, I can make documentation or refer documentation to the basic communication protocols used in a system like a drone. 

Pertaining to this project, the hardware integrator will need to integrate test the optical flow sensor, the MIPI CSI-2 Pi camera, telemetry/SiK radios as well as knowing how to interface them with software, specifically QGC or ROS. Like the Ardupilot integrator, the hardware integrator will also need to know the basics of Mavlink protocol and Ardupilot firmware so they know if they are getting correct outputs from sensor/radio inputs. They will also have to know how to work QGroundControl and MAVproxy, specifically reading and tuning flight parameters for the actual drone (not the simulator) so it can fly stable. Some final jobs the hardware integrator might encounter is assembling and dissembling the drone and making sure things like propellers are on correct and wires from the ESC are connected correctly, etc. 

Some examples of hardware interfacing:
- Connecting serial devices to PuTTY to ensure correct values from predefined environments
- Ensuring camera is outputting the correct formats and frame rates
- testing the range of the optical flow sensor and read values from an isolated, idealized environment to understand the input and output relations
- Flying and tuning the drone's flight controller/EKF(Extended Kalman Filter)

## Phase 1:
This will be the first phase of the research, consisting of mostly setup and heavy research in the sensors for the behaviors and the models to simulate them. 

### ROS team
The ROS team will be researching the message types of the optical flow outputs and inputs of the MAVlink commands to the flight controller. This includes conventional data rates, time stamping and the literal outputs themselves. This could consist of topics camera nodes publish to, their message type and types of nodes can subscribe to said topics. (camera node -> optical flow/VIO node) as well as making a simulated environment that Gazebo sim team can use for references in what typical optical flow can look like given basic movement.

Summary:
1. Learn ROS message types pertaining to our project (speed, position, camera frames) and how to publish and subscribe to topics via the documentation and other tutorials
2. Learn interactions/timings between standard message types and their conversions to Mavlink commands as well as their effect on SITL components virtually
3. Make a simulation for the sim team starting from the camera to a velocity map output of how optical flow is supposed to look based off movement, this is in conjunction with the sim team. Make a model that can move around the space with a camera that reacts to it's environment and outputs velocity information based off physical movement in the simulator. 
 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/362984ca-ceec-48ee-b8f3-c5321784ff02" />
  
### SITL/sim team
The SITL team will be simulating drone behaviors and monitoring the MAVLink messages in the flight controller. The first goal will be to set up the simulation and get basic MAVLink commands working, with drone movement as a response. This will be all in Gazebo, a robotics simulation environment that allows engineers to test sensors on robots through ROS and Ardupilot SITLs, we will be using both. For now, your goal is to examine the messages that come from simple MAVLink commands, sensors and filters all interacting in the flight controller. Understanding MAVLink commands and proxy messages is integral to getting diagnostics and understanding the intermediary processes between the sensor inputs and movements in the drone, ie, the EKF.w

Phase 1 will consist of the following:
1. Setting up both SITL and Gazebo environments on a linux machine with a graphics card (most likely the one in the lab)
2. Understanding how to read MAVproxy commands from the terminal and writing MAVLink commands to the SITL such as "ARM", "GUIDED" and "LOITER"
3. Adding simulated components such as optical flow sensors, cameras, filters, etc and reading the MAVproxy messages from each one.


