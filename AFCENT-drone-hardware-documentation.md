# AFCENT drone hardware documentation

## Flight controller
The flight controller used on the AFCENT drone is known as the CubePilot Orange. It is designed by [CubePilot](https://www.cubepilot.com/#/home), an Australian aerospace embedded systems company that provides solutions autonomous pilot ecosystems. The FC is manufactured in Taiwan and is made to be [NDAA compliant](https://ae.usembassy.gov/wp-content/uploads/sites/18/2025/05/NDAA-889-Compliance-Requirement.pdf).

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/71059329-81da-4951-878c-21d2733b21af" />


### Documentation
- The Ardupilot documentation for this device can be found [here](https://ardupilot.org/copter/docs/common-thecubeorange-overview.html).
- The pinout for a similar board called the [Cube Red](https://www.cubepilot.com/#/cube-red/features) can be found [here](https://docs.cubepilot.org/user-guides/carrier-boards/cube-red-standard-carrier-board-pinout). 
> Cube Red is a similar board and explains all connectors, hardware interfaces and power constraints associated with the internal signals and I/Os on the Cube Orange

### Ground crontrol station software

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/932a7c23-df50-401f-9f76-a1ef101c513e" />


This FC utilizes [Mavlink protocol](https://mavlink.io/en/) to communicate to external devices and can be interfaced with supporting GCS (Ground control station(s)) such as [Mission planner](https://ardupilot.org/planner/) or [QGround Control](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/index.html). 

> Because of the selected firmware/protocol for this flight controller, other UIs made for drone configuration/diagnostics like [INAV](https://github.com/iNavFlight/inav) and [Betaflight](https://www.betaflight.com/) aren't compatible. 

### Useful quick knowledge not covered in the linked Ardupilot documentation
1. The Connectors used to plug in different devices are JST-GH
2. The SPI interface isn't associated with a JST connector on the FC, it is somewhere else further to be investigated (mostly not needed for most usecases)
3. The UART interface isn't isolated, it is tied to the TELEM ports on the FC due to Mavlink's use of UART for telemetry communcication[Drone Components]

