## Hardware 

### Parts List
To create the Let Me Infotain You system, the following components are required. A method of 3D printing and PCB fabrication will also be required.

| Part                                           | Quantity |
|------------------------------------------------|----------|
| RaspberryPi 3B                                 | 1        |
| 7-inch RaspberryPi Touch Screen                | 1        |
| RaspberryPi Touch Screen Case                  | 1        |
| MMA8652FCR1 Accelerometer                      | 1        |
| Torque Pro Elm 327 OBD 2 Bluetooth Adapter     | 1        |
| USB Camera (with USB extension cable)          | 1        |
| HC-SR04 Ultrasonic Distance Sensors            | 6        |
| 4-pin 3m LED Strip Cables (with headers)       | 6        |
| 3.5mm Aux Cable                                | 1        |
| MicroUSB Cable                                 | 1        |
| CD4051 Multiplexors (SOIC-16 package)          | 2        |
| Right-Angle 2-pin MOLEX Header                 | 1        |
| 0805 2k Resistor                               | 1        |
| 0805 1k Resistor                               | 3        |
| 0805 10k Resistor                              | 8        |
| 0805 0.1uF Capacitor                           | 3        |
| 0605 1uF Capacitor                             | 1        |
| 20-pin Female Header                           | 2        |
| M2.5 Standoffs                                 | 4        |
| M2.5 Screws                                    | 4        |


### Instructions

The hardware can be constructed as follows:

**1. Manufacture and solder the** [shield PCB.](https://github.com/luishowell/infotainment-system/tree/master/Hardware/PCBs/ShieldPCB)

.|  .
:-------------------------:|:-------------------------:
![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SolderingInProgress.jpg)  |  ![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SolderedPCB.jpg)

**2. Mount the RaspberryPi to the screen.**

**3. Mount the PCB to the RaspberryPi.**

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedPCB.jpg)

**4. Attach the case.**

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedCase.jpg)

**5. Cut holes in the case for the sensor cables.** We used a small drill to make initial holes and sanded down the edges.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/CaseHoles.jpg)

**6. Manufacture the** [ultrasonic sensor cases.](https://github.com/luishowell/infotainment-system/tree/master/Hardware/3DPrintedParts/UltrasonicSensorCase) We'd recommend getting them 3D printed as this worked for us.

**7. Mount the ultrasonic sensors in the cases.** You can use gorilla glue to seal the sensors if you wish, this will also help keep them as water resistant as possible and prevent the cable slipping in harsher environments.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SensorInCase.jpg)

**8. Connect the cable to the sensors.**

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/SensorWithCable.jpg)

**9. Mount the screen in the car.** Mounting will vary depending on the car, we used a large suction cup phone holder.

**10. Connect the cables to the PCB and mount the sensors.**
Mounting will vary depending on the car, we used cable ties and adhesive velcro to attach the sensors.

**11. Connect and mount the rear-view camera.**
Mounting will vary depending on the car, we used adhesive velcro to attach the camera.

**12. Connect the OBD2 module to the car.** The OBD2 port can usually be found under the dashboard, beneath the steering wheel. It may be behind a screw-off panel.

![obd2 port location](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/obd2_port.jpg?raw=true)

**13. Connect the 3.5mm port of the RaspberryPi to the car sound system.** This can be done by connecting a standard auxiliary cable from the RaspberryPi to a 3.5mm audio input on your car stereo. 

**14. Disable onboard RapsberryPi Bluetooth module and connect USB Bluetooth adapter**. Due to the PCB and screen case, the signal of the onboard Bluetooth chip is not strong enough to work reliably with the Bluetooth OBD2 module. Onboard Bluetooth can be disabled by adding `dtoverlay=pi3-disable-bt` to `/boot/config.txt` and rebooting. Any reliable USB Bluetooth adapter may be used.

**15. Power the RaspberryPi.** Connect a micro-USB cable to a USB port in your car, or use a USB adapter. 

## Software

The program can be built as follows:

**1. Clone the repository.**
```
git clone https://github.com/luishowell/infotainment-system.git
``` 

**2. Install all required packages using the install script.**
```
cd infotainment-system/
sh infotainment-install.sh
```

**3. Build the program using the build script.**
```
cd Software/
sh BuildAll.sh 
```

The Bluetooth OBD2 module then needs to be paired and trusted. This is performed most easily using the Bluez tool (installed with the previous script) by right-clicking the icon and selecting _devices_ as in the image below. Right-click the OBD2 device and pair, then trust. The module needs to be paired and trusted only once. The OBD2 device must then be connected to a serial port, in the Bluez devices window this can be done by right-clicking the device and selecting connect to serial port. The Bluetooth OBD2 module must be reconnected to the serial port in this way after every reboot.

![Bluez devices](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/UserGuide/bt_1.png?raw=true)

![Bluez connect to serial](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/UserGuide/bt_2.png?raw=true)


The program can be run from the _infotainment-system/Software/_ directory with `sh run.sh`. For full usage instructions, please see the [user guide](https://github.com/luishowell/infotainment-system/wiki/User-Guide).