## Overview
OBD2 (On-Board Diagnostics 2) is a high-level protocol which allows access to your cars self-diagnostic system. OBD2 support is mandatory for every car made from 1996 in the US and 2003 in the EU. The interface provides a variety of useful information such as live vehicle data and stored trouble codes. The most common hardware interface for OBD2 is the [ELM327](https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf) and its clones. The ELM327 [OBD2 class](https://github.com/luishowell/infotainment-system/tree/master/Software/OBD2) written for this project can be used standalone without any modification.

## Initialisation

The OBD2 class is initialised as below with the file name of the serial port the ELM327 is connected to, this is likely to be under `/dev/` in Linux. This can be used with USB or Bluetooth ELM327 modules. The constructor will set up the connection to the ELM327, setting the _connected_ data member to _true_ if successful.

```
obd2 myOBD("/dev/rfcomm0");
```


