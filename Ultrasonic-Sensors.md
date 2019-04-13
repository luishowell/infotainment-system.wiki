## Overview
The [HC-SR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) ultrasonic sensors in the system allow the distance from objects surrounding the car to be monitored. In this implementation, 6 ultrasonic sensors are connected around the car through 8-to-1 multiplexors. The control of the sensors in software is handled by the [sensor_board class](https://luishowell.github.io/infotainment-system/html/classsensor__board.html) which creates a multiplexor and ultrasonic sensor object. The classes use [WiringPi](http://wiringpi.com/) to control the RaspberryPi pins.

The UML diagram of the classes is shown below.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/SensorCollab.png)

## sensor_board class

### Overview
The `sensor_board` class creates the multiplexor and ultrasonic_sensor objects and allows the reading of a given sensor to be reduced to a single function call. The class also inherits the `sensorPins_t` type from the [types.h](https://github.com/luishowell/infotainment-system/tree/master/Software/MainApp/inc/types.h) file.

### Initialisation
The sensor board is initialised with a `sensorPins_t` struct that contains each of the pins that are connected on the RaspberryPi. Pin numbers are taken from the [WiringPi configuration](https://pinout.xyz/pinout/wiringpi). The class then initialises the `multiplexor` and `ultrasonic_sensor` classes and enables the multiplexor. An example initialisation is shown below.

```c++
sensorPins_t myPins;
myPins.triggerPin = 0;
myPins.echoPin = 1;
myPins.sel[0] = 2;
myPins.sel[1] = 3;
myPins.sel[2] = 4;
myPins.en = 5;

sensor_board myBoard();
myBoard.init(myPins);
```

### GetDistance
The `getDistance` function is used to return the distance recorded by a given sensor. The function sets the multiplexor, waits for 10 ms to ensure the multiplexor is set and then calls the `getDistance` function within the `ultrasonic_sensor` class. It will return any errors reported by the classes. The distance is a `double` type and given in metres. The function is called as below.

```c++
double myDistance;
bool success = myBoard.getDistance(6, &myDistance); //sensor number, pointer to distance value
```

### Advanced Usage
Full information for each method can be found in the [Doxygen documentation](https://luishowell.github.io/infotainment-system/html/classsensor_board.html).


## Multiplexor class

### Overview
The `multiplexor class` is a very simple class used to control an 8-to-1 multiplexor. The [CD4051 multiplexor](http://www.ti.com/lit/ds/symlink/cd4051b.pdf) was used in this case. 

### Initialisation
The multiplexor class is initialised by passing the pins on the RaspberryPi that are connected to the select lines on the multiplexor. Pin numbers are taken from the [WiringPi configuration](https://pinout.xyz/pinout/wiringpi). The initialisation sets these pins as outputs and sets them low by default. An example initialisation is shown below.

```c++
multiplexor myMux();
myMux.init(0, 1, 2); //select 0, select 1, select 2
```

### Setting the Multiplexor
The multiplexor is set using the `set_mux` function. It takes the requested multiplexor output and sets the appropriate pins. The function returns an error if an output that is not between 0 and 7 is requested. An example is shown below.

```c++
bool success = myMux.set_mux(6);
```

### Advanced Usage
Full information for each method can be found in the [Doxygen documentation](https://luishowell.github.io/infotainment-system/html/classmultiplexor.html).

## Ultrasonic sensor class

### Overview
The `ultrasonic_sensor` class has methods to control a single ultrasonic sensor. The sequence of the ultrasonic sensor is given in the [datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf). In this sequence, a trigger pulse is sent to the ultrasonic sensor to initiate a distance measurement with the measured distance corresponding to the length of an echo pulse. 

### Initialisation
The class is initialised by passing the pins on the RaspberryPi connected to trigger and echo pins of the sensor. Pin numbers are taken from the [WiringPi configuration](https://pinout.xyz/pinout/wiringpi). The initialisation sets these pins to outputs and pulls them low by default. An example initialisation is shown below.

```c++
ultrasonic_sensor mySens();
mySens.init(0, 1); // trigger pin, echo pin
```

### Setting the Maximum Distance
The class allows the maximum distance that is to be measured to be set. The sensor itself does have a maximum range of around 4m but this method allows a shorter distance to be set. This is set by default to 2m. The method calculates the length of the echo pulse that corresponds to this distance and saves it as an internal variable. If an echo pulse is longer than this time the maximum distance will be returned. An example use of this method is shown below. 

```c++
mySens.setTimeout(3); //set max distance to 3m
```

### Measuring the Distance
The `getDistance` function is used to measure how far an object is to the ultrasonic sensor. This method creates the trigger pulse and measures the length of the echo pulse and calculates the corresponding distance in metres. The method has times out if the distance is greater than the maximum distance or no echo pulse is detected. An example use of this method is shown below.

```c++
double myDist;
bool success = mySens.getDistance(&myDist);
```

### Advanced Usage
Full information for each method can be found in the [Doxygen documentation](https://luishowell.github.io/infotainment-system/html/classultrasonic__sensor.html).


