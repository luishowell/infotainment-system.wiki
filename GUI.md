## Overview
The touchscreen GUI allows for easy access to the driver or passenger and has been designed to be minimal so as not to distract the driver for safety reasons. When powering up, the default main menu is displayed with four large buttons to access the different modes. The diagnostics mode allows for real-time display of vehicle information or data logging, the media mode features a music player, the error codes mode allows for the vehicle to be queried for its current faults, the parking mode features a rear-facing camera feed and parking sensor visualisation. 

The UML diagram of the classes is shown below.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/UML/GUICollab.png)

## StateManager class

### Overview
Showing and closing of different screens (Diagnostics, Media, ErrorCodes, Parking) is handled by the `StateManager` class and can be thought of as a state machine. The currently displayed screen is represented as a state with certain button press events causing transitions. Pressing buttons on the main-menu or pressing the home button for example. This is achieved using Qt's signals and slots mechanism. 

A UML state-diagram of the StateManager is shown below.
TODO


```c++
printf("hello world\n");
```