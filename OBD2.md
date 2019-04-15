## Overview
OBD2 (On-Board Diagnostics 2) is a high-level protocol which allows access to your cars self-diagnostic system. OBD2 support is mandatory for every car made from 1996 in the US and 2003 in the EU. The interface provides a variety of useful information such as live vehicle data and stored trouble codes. The most common hardware interface for OBD2 is the [ELM327](https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf) and its clones. The ELM327 [OBD2 class](https://github.com/luishowell/infotainment-system/tree/master/Software/OBD2) written for this project can be used standalone without any modification.

A UML collaboration diagram of the class can be seen below.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/OBD2collab.png) 

## Initialisation

The OBD2 class is initialised as below with the file name of the serial port the ELM327 is connected to, this is likely to be under `/dev/` in Linux. This can be used with USB or Bluetooth ELM327 modules. The constructor will set up the connection to the ELM327, setting the `connected` data member to _true_ if successful.

```
obd2 myOBD("/dev/rfcomm0");
```

## Sending OBD2 Commands

There are two functions which can be used to send commands to the OBD2 module and receive a reply: `obd2::send_cmd` and `obd2::decoded_cmd`. `send_cmd` is the more basic function which will return a string of the hex reply from the OBD2 module. `decoded_cmd` is used for live vehicle data requests where the response will be decoded and the actual physical value returned. A list of OBD2 commands can be found [here](https://en.wikipedia.org/wiki/OBD-II_PIDs). An OBD2 command is formed from a service number (e.g 01) and a PID (e.g 0C).

```c++
std::string RPM_request = "010C";

std::string RPM_reply_hex = myOBD.send_cmd(RPM_request);
std::cout<<RPM_reply_hex<<std::endl; //will print for example 410C1AF8

float RPM_value = myOBD.decoded_cmd(RPM_request);
std::cout<<RPM_value<<" RPM"<<std::endl; //will print for example 1726 RPM
```

It is very likely that your vehicle will not support every possible PID. Upon the first successful connection to your vehicle, the supported PIDs will be saved to your computer. These can then be accessed using the std::vector `supported_pids`. A re-scan can be forced by calling `obd2::scan_pids`.

## Reading Diagnostic Trouble Codes (DTCs)

The ability to read DTCs is a valuable tool when trying to find out what is wrong with your vehicle. If the check engine or other warning light is lit, reading the stored trouble codes provides useful information about the fault. The function `obd2::read_dtc` will return a std::vector of strings containing the currently stored diagnostic trouble codes. The description of a DTC can be found with `obd2::dtc_desc`.

```c++
// this example reads all DTCs and prints their descriptions
std::vector<std::string> dtc_codes;
dtc_codes = myOBD.read_dtc();

for (int i=0;i<dtc_codes.size();i++)
{
    std::string desc = myOBD.dtc_desc(dtc_codes[i]);
    std::cout<<dtc_codes[i]<<": "<<desc<<std::endl;
}    
```

## Advanced Usage

Full information for each method can be found in the [Doxygen documentation](https://luishowell.github.io/infotainment-system/classobd2.html).


