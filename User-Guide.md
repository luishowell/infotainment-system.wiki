## Installation

Before following this user guide, please make sure the [build guide](https://github.com/luishowell/infotainment-system/wiki/Build-Guide) has been completed to ensure all components are set-up correctly.

## Running the infotainment system

Ensure the OBD2 Bluetooth module is connected to a serial port, this can be done in the Bluez devices window by right-clicking the OBD2 device and selecting connect to serial port. Please note the Bluetooth module must be reconnected to the serial port after every reboot.

![bluetooth connect to serial](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/UserGuide/bt_2.png?raw=true)

The infotainment system can then be run from the _infotainment-system/Software/_ directory with `sh run.sh`.

### Choosing the Diagnostics Gauge/Dial Mode
On startup you will be shown the following dialog window, it will ask you if you want to enable "fancy gauges/dials". Fancy gauges and dials are used to display live diagnostics data by default, they look nice however can be particularly slow to load in on certain hardware platforms such as the RaspberryPi. To get around this, you can press no to disable them, the live data will be displayed using simple seven-segment numbers instead.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/FancyGaugesDialog.png)

### Home Screen

![home screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/home_screen.PNG?raw=true)

Once the program has completed its startup routine you will be presented with the home screen. The four buttons in the centre will take you to each of the different options:

* Diagnostics - a live view of data from the vehicle 
* Media - an mp3 player
* Parking Mode - a view of the reversing camera and ultrasonic sensors to aid with parking
* Fault Codes - a table of the diagnostic trouble codes currently stored by the vehicle

### Diagnostics

![diagnostics screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/diagnostics_screen.PNG?raw=true)

This screen allows you to view and log live information from the vehicle and accelerometer. On the right hand of the screen are buttons showing the vehicle information which can be displayed. If a button is greyed out, the parameter is not supported by your vehicle. When a button is pressed, one of the two gauges on the left will be changed to that parameter. For all screens, the home button at the bottom of the display can be used to return to the home screen.

### Journey Logger
Pressing the "Journey Logger" button launches the data logger dialog window. Supported parameters to log are shown in white while unselected, press those you wish to log for a given journey, they will turn green. Parameters unsupported by your vehicle are shown in red. 

![](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/LoggerSelect.png)

Once you are ready to begin, make sure you have inserted a USB drive and press "Start Logging" before driving. Once you have finished your journey, press "Close and Export" to export the recorded data file to your USB stick.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/LoggerLogging.png)

The format of this file is csv, an example Python script is shown below which plots the data. This script can be used for any set of selected parameters.

```python
#!/bin/python3

import pandas
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

data = pandas.read_csv('DataLog.csv')
names = list(data)
lines = len(data.index)
columns = len(data.columns)

time = []
speed = []
temp = []
gear = []
load = []
rpm = []
throttle = []
runtime = []
pressure = []

for i in range(lines):
    time.append(data['Time'][i])
    for j in range(columns):
        #print(j)
        if names[j]=='Speed':
            speed.append(data[names[j]][i])
        elif names[j]=='RPM':
            rpm.append(data[names[j]][i])
        elif names[j]=='Air-Temperature':
            temp.append(data[names[j]][i])
        elif names[j]=='Engine-Load':         
            load.append(data[names[j]][i])
        elif names[j]=='Current-Gear':
            gear.append(data[names[j]][i])
        elif names[j]=='Throttle':
            throttle.append(data[names[j]][i])
        elif names[j]=='Engine-Runtime':
            runtime.append(data[names[j]][i])
        elif names[j]=='Fuel-Pressure':
            pressure.append(data[names[j]][i])

green = mpatches.Patch(color='g', label='Speed')
blue = mpatches.Patch(color='b', label='RPM')
red = mpatches.Patch(color='r', label='Air-Temperature')
cyan = mpatches.Patch(color='c', label='Engine-Load')
magenta = mpatches.Patch(color='m', label='Current-Gear')
yellow = mpatches.Patch(color='y', label='Throttle')
black = mpatches.Patch(color='k', label='Engine-Runtime')

handles = []

for j in range(columns):
    if names[j]=='Speed':
        plt.plot(time, speed, 'g')
        handles.append(green)
    elif names[j]=='RPM':
        plt.plot(time, rpm, 'b')
        handles.append(blue)
    elif names[j]=='Air-Temperature':
        plt.plot(time, temp, 'r')
        handles.append(red)
    elif names[j]=='Engine-Load':         
        plt.plot(time, load, 'c')
        handles.append(cyan)
    elif names[j]=='Current-Gear':
        plt.plot(time, gear, 'm')
        handles.append(magenta)
    elif names[j]=='Throttle':
        plt.plot(time, throttle, 'y')
        handles.append(yellow)
    elif names[j]=='Engine-Runtime':
        plt.plot(time, runtime, 'k')
        handles.append(black)
    elif names[j]=='Fuel-Pressure':
        plt.plot(time, pressure)


plt.legend(handles=handles)
plt.xlabel('Time (s)')
plt.ylabel('OBD Outputs')
plt.title('Data Logger Example')
plt.show()

```

An example graph is shown below, we gathered this data from a short drive in a Fiat Panda.
![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/DataLoggerExample.png)

### Media

![media screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/media_screen.PNG?raw=true)

This screen allows you to play MP3 files from within the infotainment system. MP3 files can be selected using a file browser by hitting the load button at the top left of the screen. MP3 files selected will be added to a playlist shown in the centre of the screen. The remove button will remove the selected song from the playlist. The track can be played, paused or skipped using the buttons at the top. The volume bar can be found underneath these buttons. Underneath the playlist table is the track progress bar.

### Parking Mode

![parking screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/parking_screen.png?raw=true)

This screen can aid you in parking by providing a view from a reversing camera and 6 ultrasonic sensors. The distance detected by each sensor is shown by the moving bars on the left side of the screen. If the car stereo is connected using the 3.5mm jack, a series of beeps will be heard indicating the distance to the closest object. As the distance decreases, the frequency of the beeps will increase.

### Fault Codes

![error codes screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/error_codes_screen.PNG?raw=true)

This screen allows you to read diagnostic trouble codes (DTCs) which represent a fault with the vehicle. This can be very valuable as it allows you to identify and then fix issues with your car. On the right of the screen are the get and clear error code buttons. The get error codes button will read the DTCs currently stored on your vehicle and show their code and description in the table to the left. The clear error codes button will remove all stored DTCs on the vehicle. Please note for some cars, clearing the error codes requires a special state such as the ignition is on but the engine must not be running. It is important the error codes not be cleared unless the fault has been fixed.
 