Authors: _Jamie Brown, Luis Howell_

## Overview
The touchscreen GUI allows for easy access to the driver or passenger and has been designed to be minimal so as not to distract the driver for safety reasons. When powering up, the default main menu is displayed with four large buttons to access the different modes. The diagnostics mode allows for real-time display of vehicle information or data logging, the media mode features a music player, the error codes mode allows for the vehicle to be queried for its current faults, the parking mode features a rear-facing camera feed and parking sensor visualisation. 

The UML diagram of the classes is shown below. 

![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/GUICollab.png)

## State Manager
Showing and closing of different screens (Diagnostics, Media, ErrorCodes, Parking) is handled by the `StateManager` class and can be thought of as a state machine. The currently displayed screen is represented as a state with certain button press events causing transitions. Pressing buttons on the main menu or pressing the home button for example. This is achieved using Qt's signals and slots mechanism. 

A UML state-diagram showing the behaviour of the StateManager is shown below. In practice, the event driven nature of Qt means that many aspects of the GUI form complex nested state machines. To illustrate this without cluterring the diagram, a container has been added to show a child state machine for the diagnosics screen.
![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/MainMenuStateMachine.png)

## Diagnostics Mode
The diagnostics mode is represented by the `Diagnostics` class. It features a real-time display of vehicle information such as speed, rpm, and engine load. It also features a data logging feature. 

### Live Diagnostics
Two parameters can be shown at once, a slow parameter and fast parameter, they are shown by a dial or gauge and/or an "LCD" number. Fast channel data includes parameters that change quickly such as rpm, slow data includes parameters that do not such as intake air temperature. To maintain a reasonable real-time response of the dials/gauges/numbers, slow data is queried less frequently than the fast data hence reducing overall latency incurred from the OBD2 bus. Unsupported parameters for a given vehicle are identified using a referenced `obd2` object and their buttons are disabled. 

### Data Logger 
Select parameters can be logged over a journey using the journey logger. When the journey logger button is clicked, a signal is emitted to the obd2's dedicated thread worker (`CANWorker`) to prepare for logging, live diagnostics is disabled in the GUI by disabling all parameter buttons and a new window, `LoggerWindow`, is superimposed.   

The `LoggerWindow` features eight buttons, one for each obd2 parameter. Unsupported parameters are disabled and shown in red, unselected parameters in orange, and selected parameters in green to make it clear. When the start button is pressed, a signal is emitted to the obd2's thread to start logging. The data is then obtained by the thread and written to a .csv file. This can then be used for post-processing using a tool such as Python, a sample python script is included in utils/ and demonstrates a method of visualising the logged data. 

Shown below is a graph of logged data from a Fiat Panda.
EXAMPLE GRAPH

Note that the latency of the obd2 bus, and thus the effective sampling period, is increased linearly as more parameters are selected, this is because each parameter has to be queried sequentially. Therefore, fast data such as RPM will not log very reliably when logging many parameters.

## Parking Mode

The parking screen consists of two widgets: a `QCameraViewfinder` for displaying the reversing camera and a `QLabel` containing a `QPixmap` to show the ultrasonic sensor visualisation. Every time a new set of ultrasonic sensor readings are received, the sensor distance visualisation is redrawn using `QPainter`. In addition to the sensor visualisation, there is also a series of beeps to indicate your distance from the closest object. This is achieved by scaling the shortest distance to a time period between beeps. A short distance results in a short time period, hence an increase in beep frequency. A `QTimer` is used to play a wav file containing a beep after this time period has elapsed.

## Fault Codes Mode

The fault code screen contains a `QTableWidget` table to store the error codes and two buttons to read and clear them. When the read/clear button is pressed, the corresponding command is sent to the car using the `obd2` class. The table is then updated based on the response from the OBD2 module.

## Media Mode
The media screen features a music player and was implemented using the TagLib library and Qt multimedia's `QMediaPlayer` and `QMediaPlaylist` classes. Users can add and remove music from a playlist which displays each song and its respective metadata. Standard media controls are provided such as adjusting the volume, pausing and seeking the audio. 

### Controls
The main controls are provided by the `MediaControls` class, they include the play, pause, skip back, and skip forward buttons and the volume slider. Public slots are provided to change the volume slider value and enable/disable the play, pause, stop, and mute buttons when external events occur that are not button presses or slider changes such as changes in the state of the `QMediaPlayer` (eg. a new song is started in the playlist).

### Playlist
Files are added to the playlist by launching a file explorer using `QFileDialog`, the selected mp3 files are then appended to the `QMediaPlaylist` and added to the displayed table. The file's metadata (information such as track name, artist etc as well as the album art) is obtained using the TagLib library, it is displayed in the playlist table and the album art of the current song is displayed on the right-hand side. The user can change the current song manually by pressing the skip button or pushing a selected track in the playlist and pressing play. 
