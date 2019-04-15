## CI Server

[![Build Status](https://travis-ci.com/luishowell/infotainment-system.svg?branch=master)](https://travis-ci.com/luishowell/infotainment-system)

To ensure merges with the master branch do not break the build, a [Travis CI](https://travis-ci.org/) server is used. When any change is pushed to the master branch, the Travis server will attempt to build it and then run the unit tests. If either of these actions fails, an email notification will be sent out, allowing the issue to be rectified quickly. In addition to testing code updates, the Travis server will also update the [Doxygen documentation](https://luishowell.github.io/infotainment-system/annotated.html) on Github pages whenever a change is made.

## Unit Tests

The unit testing framework chosen was QTest as this integrated easily with our Qt based infrastructure. An executable is generated for each set of unit tests for a given class.

There are units tests for the following classes:
* [obd2](https://luishowell.github.io/infotainment-system/classobd2.html): OBD2 vehicle communication over Bluetooth.
* [sensor_board](https://luishowell.github.io/infotainment-system/classsensor__board.html): Control of the ultrasonic sensors through the mux
* [MMA8652FCR1](https://luishowell.github.io/infotainment-system/classMMA8652FCR1.html): MMA8652 accelerometer control and communication through I2C 
* [multiplexor](https://luishowell.github.io/infotainment-system/classmultiplexor.html): Control of an 8-to-1 multiplexor
* [ultrasonic_sensor](https://luishowell.github.io/infotainment-system/classultrasonic__sensor.html): Control of a HC-SR04 ultrasonic sensor

As these classes are hardware related, there are two sets of tests: online for when the hardware is connected and offline for when it isn't. The offline tests should pass on any machine without the need for the hardware being connected and are therefore used with the Travis CI server. From the _infotainment-system/Software/_ directory, all offline tests can be run with `sh offline_tests.sh` and the online tests with `sh online_tests.sh`.
