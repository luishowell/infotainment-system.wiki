## System Diagram

The first stage of the electronics design process was to create a system diagram containing each of the elements to be included in the system. A RaspberryPi 3B was provided at the start of the project and acted as the main hub of the system. 

![](https://github.com/luishowell/infotainment-system/blob/master/Media/SystemDiagram/systemDiagram.png)

On top of the RaspberryPi, the following elements were included in the system:
- A touch screen display to allow user inputs
- A Bluetooth OBD2 connector to return information from the car
- An accelerometer to measure the G-forces active on the car
- Six ultrasonic distance sensors to measure how far objects are from the car for parking assistance
- A rear-view camera for parking assistance


## Component Selection

#### Touch Screen Display
The RaspberryPi platform contains an [official 7-inch touch screen display](https://thepihut.com/collections/raspberry-pi-screens/products/official-raspberry-pi-7-touchscreen-display) designed specifically for the RaspberryPi. This display was the ideal size to be used within a car infotainment system and connected to the Pi easily and so was selected for this design. The screen communicates with the RaspberryPi through a DSI ribbon cable and a breakout PCB.

#### OBD2 Bluetooth Connector

The standard hardware interface for almost all OBD2 modules is the [ELM327](https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf) chip or its derivative clones. For this project, a Bluetooth OBD2 module with a genuine ELM327 from [elm-327.eu](elm-327.eu) was used. The advantage of using a genuine chip is increased reliability and guaranteed support for all ELM327 commands and features.

#### Accelerometer
The Freescale [MMA8652FCR1](https://cache.freescale.com/files/sensors/doc/data_sheet/MMA8652FC.pdf) sensor was selected for this project to monitor the g-forces active on the car. This sensor was selected as it provided a good range (+/- 8G), a high-level of accuracy (12-bits) and high-sample rate (up to 800 Hz) for a low cost. The device communicated to the RaspberryPi through the [I2C](https://i2c.info/) communication interface. Finally, the device is extremely small at 2mm x 2mm so would not require excessive PCB space.

#### Rear-View Camera
Initially, the [official RaspberryPi camera](https://thepihut.com/products/raspberry-pi-camera-module) was selected due to it being part of the RaspberryPi ecosystem. However, this camera module showed poor reliability during testing and so was not carried forward into the final design. Instead, a USB web-camera was used in the final design through one of the four USB ports on the Pi. This camera could be replaced with any USB camera. 

#### Ultrasonic Distance Sensors
The [HC-SR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) ultrasonic sensors were selected to be used as the distance sensing sensors within the system. These sensors came at low expense and were able to measure up to 4m, far in excess of the 2m requirement set on the design. The sensor was able to measure distances to an accuracy of 3mm. A simple 2-wire protocol allowed the RaspberryPi to communicate with the sensor.




## PCB Design
#### Overview
A PCB was needed in the system to connect the ultrasonic sensors to the RaspberryPi. This PCB also contained the accelerometer and connected this to the Pi. The PCB was designed as a shield to slot onto the RaspberryPi pin header to be as neat as possible.

#### Accelerometer Circuit
The accelerometer was connected as recommended on the datasheet with decoupling on the supply and pull-up resistors on the I2C connections. The interrupt pins from the device are connected to GPIO pins on the RaspberryPi.

#### Sensor Connections
To reduce the number of connections to the RaspberryPi from the ultrasonic sensors, two [CD4051](http://www.ti.com/lit/ds/symlink/cd4051b.pdf) 8-to-1 analogue multiplexors were used to connect the trigger and echo pin from each sensor to the Pi. 

As the echo response returned from the sensor is 5V logic, a voltage divider is included on the echo multiplexor to reduce this to the 3V3 logic accepted by the RaspberryPi. Pull down resistors were also used on the output of the trigger multiplexor to prevent any accidental triggers occurring on the sensors.

#### Layout
The layout of the PCB was designed to create a shield board that slot on top of the RaspberryPi. Mounting holes were also included on the board for this reason. The PCB was designed to include a slot to allow for the camera to be connected while the PCB was in place, however this is now unneccesary with since the USB camera is to be used. The headers to connect the sensors were equally placed with sufficient distance between them for the cables.


#### Complete PCB
The full schmetic and layout for the PCB can be found in the [PCB folder](https://github.com/luishowell/infotainment-system/tree/master/Hardware/PCBs/ShieldPCB) in the repository.

