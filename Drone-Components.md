# Drone Components
The drone (flight basket) we use to fly and do testing utilizes a number of components during operation and this wiki purpose is to list each one and their corresponding function. 

## Flight controller
### Main operations
This component **controls the flight of the drone**. This is done through means **calculation** and sending the correct commands to the ESC. These calculations are based off **IMU** data . Examples of this could be stabilization during a windy day: A flight controller will act as a control system so it stays upright during flight. 

(insert flight controller photo)

### Other operations:
Flight controllers can also act as processors, managing local data such as network information from radios other than telemetry and communication protocols working within the drone to source information to the PCBs. 

![Untitled](https://github.com/user-attachments/assets/60999a1a-f58a-46c0-b29b-869a4dbfcf75)


- Associated as the "Brain" of the drone
- Does lots of heavy calculation
- Complex infrastructure

## ESC
### functionality
The ESC or **Electronic Speed Controller** controls the **motors** of the Drone. The Flight controller sends the ESC information in binary format(PWM), and it's the ESC's job to make sure that information gets translated properly to the motor's physical function. An example of this is controlling a three phase network so the motor can spin.

![Untitled](https://github.com/user-attachments/assets/dffb3350-ad93-4c05-86a2-743a216fa3bb)

>Power levels to control how fast the motor spins relies on the **duty cycle** of a control signal which gets translated to a three phase signal.

### Physical makeup
The ESC looks like a drone cut out with four arms. Like the rest of the components, it has four sets of 3x3 prongs, one being keyed. It also has screw holes in it such that when applied, it, as well as the rest of the components can stay in place during flight.

(insert ESC picture here)

## GPS and IMU
### GPS
GPS (Global Positioning System) is a way to keep track of where your drone is at all times through **SATCOM** (satellite communication). 

![Untitled](https://github.com/user-attachments/assets/3b886d4c-534d-45ed-a195-8c49758eab12)

>Triangulation is the act of using three or more nodes to track the change in distance of an object to get a good idea of where it is relative to a space.

To achieve this, your drone connects to a satellite(s) and actively communicates where it's going via its motion (how long signals take to get to different satellites and back). 

Because there is a database of all known coordinates in the world, waypoints and geofences can be sent to the drone for it to go certain places, or not go certain places. This is usually done on the Mission Planner software. 

<img width="417" height="220" alt="image" src="https://github.com/user-attachments/assets/bbe440ba-0ccf-47f2-8e09-597fa9b3321a" />

>Geofences are set in place to prevent movement deviation and are **extremely important** for **FAA compliance**.

### IMU

The IMU (Inertia Measurement Unit) is a component comprised of a gyroscope and accelerometer that keeps track of the drone's orientation and linear acceleration.
- Pitch 
- Roll 
- Yaw
- acceleration in the X, Y, Z direction

![Untitled](https://github.com/user-attachments/assets/290f5764-5962-4008-90e1-f1f61e27e0d2)

>This component works in conjunction with your flight controller to keep it stable within the air (how fast it moves and how much it moves)

### GPS and IMU component
It's common practice to combine both the IMU and GPS component because both track the movement of the drone. 

(insert picture of PCB)

It is intuitive to place it on the top of a drone so the GPS can have seamless communication to the surrounding satellites.

(insert picture of component on drone)

## DigiMesh Radios
The radios we use to send commands to the drones are known as the Xbee 2.4Ghz DigiMesh radios. They transmit and receive **packet information** at an RF frequency 2.4Ghz using the DigiMesh protocol. The packet information can be interfaced using a PuTTY terminal, XCTU, or the TUI provided on the tough pad designed for the drones.


### What do they look like?
The 2.4Ghz radios are **blue** with four sets of **3x3 pins**, and an antenna sticking out one of the sides

![image](https://github.com/user-attachments/assets/6a7446fe-8483-431a-847d-d89a9389f356)

### What is a Mesh Network?
A mesh network is a local network comprised of nodes that communicate information to each other generally without a server. The network (in this case) is comprised of radios identified by a MAC address, a hardware identifier that, with the node id, distinguishes each radio from one another. 

### Pros of a Mesh Network:
This system makes it easy to communicate information between nodes 
1. Nothing can generally get into a mesh network without trying to emulate the MAC addresses/general protocol (besides general interference of course)
2. Are very simple to form unlike WiFi and LTE protocols due to the infrastructure required to implement/access them
3. Multiple nodes allow for redundant streams of data so if one is lost, it can be recovered somewhere else, like a web of streams all being sent together. 

### Cons of a Mesh network:
Scalability might be an issue with a mesh network because nodes are unable to access server information due to their localized nature.
Nodes can't access larger databases/communicate to other users within a WiFi or LTE network.

### How are nodes *identified* within a network (for our system)?
If looking at the IR arrays via the TUI, they have a predetermined number associated with them, but within the PuTTY terminal they are identified using their call sign (name) or local identifier within the network(0....5..)

![image](https://github.com/user-attachments/assets/f33b861c-f525-456c-b2c4-f2c3df3a41d7)

> Identifier of **radio "23"** is seen by the reception of the B transmitter of local identifier 23.

![image](https://github.com/user-attachments/assets/8782dbc4-878d-45b9-a956-71a542e3a15c)

> Call sign is seen after the local identifier (EX: "1 KA_26")

### What do we use them for?
### Processing
We use the radios to process data coming from the IR sensors. 

Take the IR array for example, the IR radiation emitted by a Tx component is **encoded** so that it conveys its orientation within the array. The local radio attached to the receiving device records the transmitted information and communicates it within the network so that all of the elements in a receiving array are tracked. 

This is not only good for processing and maintenance, but it is the basis of our research. The mesh network created by these radios allow a localized domain where the drones can "know" where they are relative to one another via which drones are receiving from which transmitters.  

### Sending Commands
We also use the radios to **send commands** to a network
- Altitude hold
- Arm
- Take off, etc

>These commands will affect **all drones connected to the network** unless otherwise specified.

## Telemetry radio
### Functionality
The telemetry or **SiK** radio operates at 915MHz, a common frequency for commercial and military drones, and carries out Mavlink protocol commands.

### Mavlink protocol
The Mavlink protocol manages the routing of information such as orientation, speed and range information. MavLink also manages GPS waypoint sending and geofence setting

An example of this would be to tell a drone to maneuver to a waypoint. The protocol would convey the information properly by setting paths for drones to take, actively managing the orientation and speed information in real time to set the best possible routes. 

![Untitled](https://github.com/user-attachments/assets/482010db-49bd-4196-9d57-78922e5b282c)

>IMU, rangefinder and other sensor data are transmitted from a drone to a ground station for active tracking and computation

### Mission planner 
Mission Planner is a great interface to monitor the components data within a drone. Users can also set waypoints and geofences through a seamless UI that doesn't require coding. The requirement for this would be a telemetry radio connection between a drone and a ground station to actively monitor information.

![Untitled-1](https://github.com/user-attachments/assets/d20b8eb5-8841-4fab-b424-df1d800e8177)

### Connecting the telemetry radio to Mission Planner

The SiK radio contains several perameters for suitable operation
- Ned ID
- Baud rate
- Power level

### Telemetry Radio(s)
There are two types of telemetry radios, one that connects to the ground station for monitoring, and one that goes on the drone

The one that plugs into your computer uses a **micro USB** connector and can be identified by a COM port via the device manager

(insert radio 1 picture)

The one that goes into the drone is red and contains a keyed connector that goes into the drone. The forward orientation of the drone is classified by the radio direction. 

(insert radio 2 picture)

## Range Finder
### LiDAR sensor
The Range finder on the drone goes on the bottom and determines how far off the ground the drone is. This is needed for altitude information when the drone is flying in **GPS denied** spaces. 
(insert LiDAR sensor photo)

### What is LiDAR?
LiDAR is the same concept with radar but it uses **lasers** instead (high frequency light waves) that aren't visible to humans. Just like radar, LiDAR uses time shifting and doppler spectrums to get range and velocity information from a target. 

![Untitled](https://github.com/user-attachments/assets/bdb05dd8-84ad-4f1e-baa8-340280af0f52)

### Advantages and Disadvantages of LiDAR 
The advantages of LiDAR vs radar is the precision. The lower beam width of lasers allow for more accurate depictions of the environment under the drone (if needed at all) and in some cases obstacle detection. 
Where radar shines, however, is its range. Because of the high frequency of LiDAR, it is more subject to atmospheric interference and other small disturbances that can exponentially reduce the range and accuracy of the waves. 

![Untitled](https://github.com/user-attachments/assets/756f558d-b44c-48f8-a83a-7335dc0c29da)

## IR array
### Binary sensor
The sensor used on the drone to collect **GPS denied** direction information around it is the **IR sensor array**. The array consists of 20 IR sensors, 16 **receiving**, 4 **transmitting**. 

For more information, read the *documentation on the IR array*.

### What is an IR sensor. 
An IR sensor is another form of EM energy used to get detection or range information of a target. It operates on the **infrared frequency** just outside the visible light spectrum.

 

### How we use them?
For our purposes, we use IR LEDs that encode information into the beams to communicate transmitter index for the radio mesh to keep track of. This keeps track of drone directions relative to one another within the system. 
>For more information about the **radio mesh**, go to the *radio mesh network* section of this document. 

![Untitled](https://github.com/user-attachments/assets/5d97021f-9ae5-485b-9e7b-831c01da40e5)

