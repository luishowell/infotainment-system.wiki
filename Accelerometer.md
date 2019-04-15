## Overview
An accelerometer within the system allows the accelerations active on the car to be recorded. In this system, the Freescale [MMA8652FCR1](https://cache.freescale.com/files/sensors/doc/data_sheet/MMA8652FC.pdf) sensor was used. This sensor allowed recording with a maximum range of +/- 8G and was accessed through the [I2C](https://i2c.info/) interface. The [MMA8652FCR1 class](https://github.com/luishowell/infotainment-system/tree/master/Software/Sensors/src/MMA8652FCR1.cpp) uses the functions built into [WiringPi](http://wiringpi.com/) to handle the I2C communication. 

The class has been written specifically for this project but could easily be adapted for more general use. For example, the class includes guards that check if it is being run on a RaspberryPi. The class also inherits the accValues_t type from the [types.h](https://github.com/luishowell/infotainment-system/tree/master/Software/MainApp/inc/types.h) file.

Shown below is a UML collaboration diagram of the class.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/OBD2collab.png)

## Initialisation
The MMA8652FCR1 class is initialised as below with the device ID of the sensor and the pins on the RaspberryPi that are connected to the two interrupt pins. Pin numbers are taken from the [WiringPi configuration](https://pinout.xyz/pinout/wiringpi). For this sensor, the device ID should be 0x1D, however, the class could be expanded to work with other sensors in the [MMA series](https://uk.farnell.com/c/semiconductors-ics/ic-sensors/mems-accelerometers?brand=nxp&st=mma). The initialisation function configures the relevant pins, attempts to connect to the device and configures the registers to a default state for this project. The function returns a bool value indicating if the device was connected to successfully or not.

```c++
MMA8652FCR1 myAcc();
bool success = myAcc.init(0x1D, 7, 0); // devId, interrupt1Connection, interrupt2Connection
if(success == false){
    //device has failed to connect
}
```

## Retrieving Accelerometer Readings
The class includes a `getData` function to return the values currently stored in the data registers. This function reads the 12-bit values for each axis and converts them to acceleration values corresponding to the set maximum range using the `twosComp` function. The acceleration values are stored in the accValues_t struct that is given to the function. A bool is returned to depending on whether the function is being run on a RaspberryPi device or not. The `getData` function is called as below.

```c++
accValues_t myData;
bool success = myAcc.getData(&myData);
```


## Recording Static Condition
It can be useful to know the values recorded by the accelerometer when it is not in motion as a reference. The device is already calibrated but will show the effect of gravity which will vary depending on the orientation of the sensor. For this, a `recordStatic` function is included in the class which uses the `getData` function to store the current accelerometer readings in the `staticVals` class variable. This function is called in the initialisation function but can also be called at any point in the program as below.
```c++
myAcc.recordStatic();
```




## Advanced Usage

Full information for each method can be found in the [Doxygen documentation](https://luishowell.github.io/infotainment-system/classMMA8652FCR1.html).