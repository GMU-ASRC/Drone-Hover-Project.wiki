# Overview

Within the last month, we have been tasked with implementing a new method of autonomous navigation and real time processing. The current age of drone deployment has dictated that we get rid of GPS based navigation due to its heavy reliance on external communication, which is very easily disposable to jamming and cyber attacks. 

Ego motion is the idea of self direction that only allows calculation to be done internally, without external telemetry monitoring or way point navigation. There are certain components that already track the motion of the drone such as the inertial measurement unit (IMU), containing an accelerometer and gyroscope to track linear and axial motion. For more information on IMUs, look at [this wiki](Drone-Components).

We want to add to the drone's hardware footprint to take these calculations and develop control techniques to increase trajectory and spacial awareness. The overall goal of this research line is to implement autonomous behaviors such as milling and navigation to satisfy new requirements for applications in defense and homeland security. 

![images](https://github.com/user-attachments/assets/969bd0e7-6c6d-4eb7-b887-7b97e1b6acf2)



# Mission statement

## Develop a real time visual control techniques to autonomously navigate an enclosed area on a modest drone. 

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
LiDAR is used for altitude estimation and precise, low range obstacle detection for constraints requiring higher quality data with lower processing. This can be integrated via fusion with different sets of data, and can be used to give a better output for camera data. Think of it as providing less frequent patches within an image filled with holes or points of uncertainty, LiDAR can help mitigate some of that

![images](https://github.com/user-attachments/assets/2425001d-f822-494a-b406-9b1217f0e958)


To learn more about [LiDAR](Drone-Components) visit the Wiki!

### Controllers
The system architecture is broken down into different linked controllers that work to synthesize all information exposed to the drone. In this case it is the 