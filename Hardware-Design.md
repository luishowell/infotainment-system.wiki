## Overview

The hardware design for Let Me Infotain You can be split into two main sections. First, the [electronics design](https://github.com/luishowell/infotainment-system/wiki/Electronics); from a system-level to selecting components and PCB design. The second main area of design was the [mechanical design](https://github.com/luishowell/infotainment-system/wiki/Mechanical) to determine how each of the elements is mounted to the car effectively.

## System Diagram

The first stage of the electronics design process was to create a system diagram containing each of the elements to be included in the system. A RaspberryPi 3B was provided at the start of the project and acted as the main hub of the system. 

![](https://github.com/luishowell/infotainment-system/blob/master/Media/SystemDiagram/systemDiagram.png)

On top of the RaspberryPi, the following elements were included in the system:
- A touch screen display to allow user inputs
- A Bluetooth OBD2 connector to return information from the car
- An accelerometer to measure the G-forces active on the car
- Six ultrasonic distance sensors to measure how far objects are from the car for parking assistance
- A rear-view camera for parking assistance



