## Hardware 

### Parts List
To create the Let Me Infotain You system the following components are required. A method of 3D printing and PCB fabrication will also be required.

- 1x RaspberryPi 3B
- 1x 7-inch RaspberryPi Touch Screen
- 1x RaspberryPi Touch Screen Case
- 1x MMA8652FCR1 Accelerometer
- 1x Torque Pro Elm 327 OBD 2 Bluetooth Adapter
- 1x USB Camera (with USB extension cable)
- 6x HC-SR04 Ultrasonic Distance Sensors
- 6x 4-pin 3m LED Strip Cables (with headers)
- 1x 3.5mm Aux Cable
- 1x MicroUSB Cable
- 2x CD4051 Analogue Multiplexors (SOIC-16 package)
- 1x Right-Angle 2-pin MOLEX Header
- 1x 0805 2k Resistor
- 3x 0805 1k Resistor
- 8x 0805 10k Resistor
- 3x 0805 0.1uF Capacitor
- 1x 0605 1uF Capacitor
- 2x 20-pin Female Header
- 4x M2.5 Standoffs
- 4x M2.5 Screws


### Instructions

The hardware can be constructed as follows:

1. Manufacture and solder the [shield PCB](https://github.com/luishowell/infotainment-system/tree/master/Hardware/PCBs/ShieldPCB)

.|  .
:-------------------------:|:-------------------------:
![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SolderingInProgress.jpg)  |  ![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SolderedPCB.jpg)


2. Mount the RaspberryPi to the screen

3. Mount the PCB to the RaspberryPi

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedPCB.jpg)

4. Attach the case

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedCase.jpg)

5. Cut holes in the case for the sensor cables

6. Manufacture the [ultrasonic sensor cases]()

7. Mount the ultrasonic sensors in the cases

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SensorInCase.jpg)

8. Connect the cable to the sensors

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SensorWithCable.jpg)

9. Mount the screen in the car

10. Connect the cables to the PCB and mount the sensors

11. Connect and mount the rear-view camera

12. Connect the OBD2 connector to the car

13. Connect the 3.5mm port of the RaspberryPi to the car hi-fi system

14. Power the RaspberryPi

## Software

The program can be built as follows:

1. Clone the repo
```
git clone https://github.com/luishowell/infotainment-system.git
``` 

2. Install all required packages using the install script
```
cd infotainment-system/
sh infotainment-install.sh
```

3. Build the program using the build script
```
cd Software/
sh BuildAll.sh 
```

The Bluetooth OBD2 module then needs to be paired and trusted. This is performed most easily using the Bluez tool (installed with the previous script) by right-clicking the icon and selecting _devices_ as in the IMAGE BELOW. Right-click the OBD2 device and pair, then trust. The module needs to be paired and trusted only once. The OBD2 device must then be connected to a serial port, in the Bluez devices window this can be done by right-clicking the device and selecting add to serial port. The Bluetooth OBD2 module must be reconnected to the serial port in this way after every reboot.


The program can be run from the _infotainment-system/Software/_ directory with `sh run.sh`. For full usage instructions, please see the [user guide](https://github.com/luishowell/infotainment-system/wiki/User-Guide).