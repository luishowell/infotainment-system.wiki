## Installation

Before following this user guide, please make sure the [build guide](https://github.com/luishowell/infotainment-system/wiki/Build-Guide) has been completed to ensure all components are set-up correctly.

## Running the infotainment system

Ensure the OBD2 Bluetooth module is connected to a serial port, this can be done in the Bluez devices window by right-clicking the OBD2 device and selecting connect to serial port. Please note the Bluetooth module must be reconnected to the serial port after every reboot.

![bluetooth connect to serial](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/UserGuide/bt_2.png?raw=true)

The infotainment system can then be run from the _infotainment-system/Software/_ directory with `sh run.sh`.

### Home Screen

![home screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/home_screen.PNG?raw=true)

Once the program has completed its startup routine you will be presented with the home screen. The four buttons in the centre will take you to each of the different options:

* Diagnostics - a live view of data from the vehicle 
* Media - an mp3 player
* Parking Mode - a view of the reversing camera and ultrasonic sensors to aid with parking
* Fault Codes - a table of the diagnostic trouble codes currently stored by the vehicle

### Diagnostics

![diagnostics screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/diagnostics_screen.PNG?raw=true)

This screen allows you to view and log live information from the vehicle and accelerometer. On the right hand of the screen are buttons showing the vehicle information which can be displayed. If a button is greyed out, the parameter is not supported by your vehicle. When a button is pressed, one of the two gauges on the left will be changed to that parameter. To log data from the vehicle, the logging window can be opened with the journey logger button. Supported parameters which can be logged are in white while unsupported are red. Logging parameters can be selected by pressing the white box. Once all the desired parameters have been selected, logging can be started with the start logging button. When you have stopped the logging, the window may be closed and the data is saved as a .csv file in the main directory. If a USB drive is connected, the logging data will automatically be saved there. For all screens, the home button at the bottom of the display can be used to return to the home screen.

### Media

![media screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/media_screen.PNG?raw=true)

This screen allows you to play MP3 files from within the infotainment system. MP3 files can be selected using a file browser by hitting the load button at the top left of the screen. MP3 files selected will be added to a playlist shown in the centre of the screen. The remove button will remove the selected song from the playlist. The track can be played, paused or skipped using the buttons at the top. The volume bar can be found underneath these buttons. Underneath the playlist table is the track progress bar.

### Parking Mode

![parking screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/parking_screen.png?raw=true)

This screen can aid you in parking by providing a view from a reversing camera and 6 ultrasonic sensors. The distance detected by each sensor is shown by the moving bars on the left side of the screen. If the car stereo is connected using the 3.5mm jack, a series of beeps will be heard indicating the distance to the closest object. As the distance decreases, the frequency of the beeps will increase.

### Fault Codes

![error codes screen](https://github.com/luishowell/infotainment-system/blob/master/Media/Screenshots/error_codes_screen.PNG?raw=true)

This screen allows you to read diagnostic trouble codes (DTCs) which represent a fault with the vehicle. This can be very valuable as it allows you to identify and then fix issues with your car. On the right of the screen are the get and clear error code buttons. The get error codes button will read the DTCs currently stored on your vehicle and show their code and description in the table to the left. The clear error codes button will remove all stored DTCs on the vehicle. Please note for some cars, clearing the error codes requires a special state such as the ignition is on but the engine must not be running. It is important the error codes not be cleared unless the fault has been fixed.
 