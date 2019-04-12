## Hardware 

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