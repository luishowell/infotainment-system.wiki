## Overview
Data acquisition from inputs, accelerometer, parking sensors and OBD2, is performed in dedicated threads for each input. This helps to distribute the overall processing load, each thread obtains data using our defined library APIs for each input in continuous loops. The data is then transmitted to the relevant display on a timer. 

## OBD2 Thread
When live diagnostics is enabled, the thread (`CANThread` and `CANWorker`) obtains two parameters at any time, a fast parameter such as RPM and a slow parameter such as Intake Air Temperature. The fast parameter is obtained as fast as possible in an infinite loop, the slow parameter is obtained on a timer of 1Hz. This is due to the relatively slow speed of the OBD2 bus, we found that obtaining typically gradually changing data on a timer was sufficient. 

When the data logger is in use, live diagnostics is disabled and a new logging routine is started which is triggered when a logging request signal is received from the diagnostics screen. This signal passes a vector of strings containing the OBD2 PID codes of selected parameters to be logged. The routine starts by creating a csv file and populating the first row with the required titles. It then starts looping for each timestep and takes a time stamp before the set of selected parameters are determined using the `OBD2::decoded_cmd()` method. These values are then written to the csv file. Once logging is requested to stop, the thread returns to the live diagnostics routine. 

The following sequence diagram illustrates the activity of the thread and the interactions of its participating entities. 
![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/OBD2ThreadSequence.png)

## Accelerometer Thread
The thread (`AccThread` and `AccWorker`) begins by starting the publishing timer at a rate of 50Hz, it then begins the main acquisition routine. WiringPi's `digitalRead()` function is used to poll the edge-triggered interrupt pin connected to the accelerometer. When data is ready, it is acquired by using the `MMA8652FCR1::getData()` method which returns the acceleration values in x, y and z coordinates. When the timer expires, the current x, y, z values are published to the parking screen.   

The following sequence diagram illustrates the activity of the thread and the interactions of its participating entities. 
![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/AccThreadSequence.png)

## Parking Sensor Thread
This thread (`SensorThread` and `SensorWorker`) sets up the relevant pins and creates a `multiplexor` object in its constructor.  Much like the accelerometer and OBD2 threads, a publishing timer is started when it begins running. Each sensors' distance value (front-right, front-centre, front-left, rear-left, rear-centre, rear-right) is acquired using the `multiplexor::GetDistance()` method. Then the timer expires, the aggregated sensor values are transmitted to the parking mode screen. 

The following sequence diagram illustrates the activity of the thread interactions of its participating entities. 
![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/SensorThreadSequence.png)