# Drone Components
The drone (flight basket) we use to fly and do testing utilizes a number of components during operation and this wiki is to list each one and their corresponding function. 

## Flight controller
This component **controls the flight of the drone**. This is done through means **calculation** and sending the correct commands to the ESC. These calculations are based off IMU and GPS data. Examples of this could be stabilization or going to a waypoint
- Associated as the "Brain" of the drone
- Does lots of heavy calculation
- Complex infrastructure

## ESC
### functionality
The ESC or **Electronic Speed Controller** controls the **motors** of the Drone. The Flight controller sends the ESC information in binary format(PWM), and it's the ESC's job to make sure that information gets translated properly to the motor's physical function. An example of this is controlling a three phase network so the motor can spin.

### Physical makeup
The ESC looks like a drone cut out with four arms. Like the rest of the components, it has four sets of 3x3 prongs, one being keyed. It also has screw holes in it such that when applied, it, as well as the rest of the components can stay in place during flight.

## GPS and IMU
### GPS
## DigiMesh Radios
The radios we use to send commands to the drones are known as the Xbee 2.4Ghz DigiMesh radios. They transmit and receive **packet information** at an RF frequency 2.4Ghz using the DigiMesh protocol, and can be interfaced using a PuTTY terminal, XCTU, or the TUI provided on the tough pad designed for the drones.

### What do they look like?
The 2.4Ghz radios are **blue** with four sets of **3x3 pins**, and an antenna sticking out one of the sides

![image](https://github.com/user-attachments/assets/6a7446fe-8483-431a-847d-d89a9389f356)


### What do we use them for?

We use the **radios** to transmit the IR data processed by the flight controller to other drones or base station for execution of drone operations or further processing and testing. 
- IR information can be seen using the TUI or PuTTY terminal
- Operations to be sent to a drone can either be toggled in the TUI such as **altitude hold** or **arm**, or written in explicitly in a PuTTY window

### How are they *identified*?
Within the arrays, they have a predetermined number associated with them, but within the PuTTY, they are identified using their call sign (name) or local identifier within the network(0....5..)

![image](https://github.com/user-attachments/assets/f33b861c-f525-456c-b2c4-f2c3df3a41d7)

> Identifier of **radio "23"** is seen by the reception of the B transmitter of 23.

![image](https://github.com/user-attachments/assets/8782dbc4-878d-45b9-a956-71a542e3a15c)

> Call sign is seen after the local identifier (EX: "1 KA_26")


