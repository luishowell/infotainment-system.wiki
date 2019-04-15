#### Overall latency permitted between physical event and output (control output or display of data).
The overall latency of the camera feed should be less than 100ms to be unnoticeable due to human reaction time. The overall latency of the parking sensor visualisation should be less than 100ms to be unnoticeable due to human reaction time. The OBD2 thread should ideally transmit potentially fast-changing data (speed, rpm) at least 24 samples per second to ensure a smooth display response. Overall latency is dependant on the response time for a given vehicle's OBD2 bus, more modern cars may be much faster. This is why only the currently displayed data is obtained at any time. 

#### What deadlines need to be met?
To ensure a smooth real-time response, each data acquisition operation should ideally finish before the next publish. This time is the publishing period of the associated thread's timer, this will depend on the type of data. For example, the accelerometer is published at a rate of 50Hz, the deadline is therefore 20ms. 

#### What is the sampling rate?
The accelerometer is set to sample at 100 Hz with an interrupt used to notify the RaspberryPi when the data is ready. The ultrasonic sensors are sampled continuously with the rate limited by the distance of an object from the sensor. Cheaper versions of the HC-SR04 sensor do not time out the echo pulse if there is no object in the maximum range and so a wait of 70 ms was required between reading each sensor. The sampling period of data from the OBD2 bus depends on the particular vehicle, we discovered that the time taken to return a value from a 2010 Fiat Panda varied between 80-220ms. This is not ideal however the display of this data remains functional. 

#### Buffering of data: how many samples?
The refresh rate is 60Hz and only the current sample at refresh time is required so buffering is not necessary for sending data between the threads and the GUI display. Data is transmitted using Qt's signals and slots on a timer of 60Hz.

#### How does the buffering impact on real-time performance and how much latency is introduced?
There is no buffering since data is published on a timer at 60Hz, introducing even a very small buffer would incur very large latencies. As discovered, there is no need. Circular buffering on the inputs may be introduced at a later date if new features are added that require DSP. 

#### How many channels?
One I2C channel for the accelerometer and one channel using a specific two-wire protocol for the multiplexed parking sensors. A serial port for Bluetooth connection of an ELM OBD2 adapter. A USB port for a rear-facing camera or DSI channel if using the raspberry-pi camera. A DSI channel is used for the touch screen display.    

#### What bus protocol should be used (I2C, SPI, ...) and why?
I2C is used for the accelerometer as the I2C standard mode's speed of 100kbps is fast enough for this application and can be easily implemented with WiringPi. The ultrasonic sensors a simple two-wire protocol, with one connection to trigger a reading and another to provide an echo response. This gave the necessary accuracy for these sensors.

#### Low-level implementation: kernel or userspace and why?
The implementation was done in userspace. This is a soft/firm real-time system due to the lack of mechanical actuator control, a missed deadline is not catastrophic.   

#### Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.
Each thread transmits to the GUI, custom structs containing the acquired data using Qt's signals and slots. They are passed by reference to prevent unnecessary copying of structures and thus avoiding potential latencies incurred from this. 

#### How many threads are needed and/or how can the load be distributed to allow a responsive application?
There are three threads dedicated to acquiring data as well as the main Qt executive event loop: the accelerometer thread, parking sensor thread and OBD2 thread. Each data acquisition operation is performed in a continuous loop (an exception is the slow OBD2 channel which is performed on a timer), the data is transmitted to the relevant GUI widget on a timer at realistic rates for the given thread (60Hz for the accelerometer for example), the screen refresh rate, to ensure unnecessary transmissions resulting in unwanted processing time don't occur. Qt events are processed at the end of each loop.

#### How to implement the GUI? Permitted refresh rate and latency resulted from it.
The refresh rate of the touchscreen is 60Hz however the perceived rate at which certain GUI widgets are refreshed/repainted depends on the type of data that it receives. The g-force meter's refresh rate is clearly 60Hz as this is the rate its data is published. The perceived refresh rate of diagnostics dials/numbers will depend on the speed of a given vehicle's OBD2 bus. 

#### Structure of the software in classes, associated unit tests to turn it into reliable software
All software is split into classes which are described in the [doxygen documentation](https://luishowell.github.io/infotainment-system/annotated.html). Unit tests are provided for the OBD2 class and for each of the sensor classes. Unit tests were run on a continuous integration server when pushed and are described in more detail on their [wiki page](https://github.com/luishowell/infotainment-system/wiki/Continuous-Integration-and-Testing).

#### Team structure: which roles in a team of 3 and how equal contributions are guaranteed?
We held weekly sprints with biweekly standup meetings to distribute the task load. As this is a relatively short project (3 months), we used the Kanban style of Agile development to distribute the task loads. Our backlog and completed tasks can be seen on our [Kanban board](https://github.com/luishowell/infotainment-system/projects/1). 

Jamie Brown: GUI programming, system integration, media player. 
Luis Howell: OBD2 interfacing, parking sensor and accelerometer visualisation, camera integration.
Joe Walker: Hardware design and drivers (accelerometer, parking sensors), mechanical design (sensor cases, cables, screen case).

#### Which version control software is used? How are releases/milestones done and numbered?
We used git with GitHub as the central repository. Commits were pushed to the dev branch (or other non-master branch) during the development of new features while either untested or containing known issues. After resolving these issues and performing integration tests in the vehicle, we merged to the master branch and additionally tagged as a new release. 

#### What is the release strategy/publication/publicity? How is that measured and deemed to be successful?
We created social media accounts for Instagram, YouTube and Twitter. We posted regular story updates and short videos to keep our followers updated. 

#### Would users of social media or general users like it and share it?
A manufacturer independent drop-in infotainment solution should appeal to owners of vehicles that lack this kind of system in their vehicle, particularly older or inexpensive cars. The project received over 200 likes across all social media posts showing good engagement.

#### Measurement of success of the application in the context of the problem given and an evaluation of it.
Live diagnostics of OBD2 data is functional however not noticeably smooth/fast for certain vehicles. This cannot be negated due to limitations imposed by the OBD2 protocol. The accelerometer visualisation is very smooth at 60Hz. The parking sensor visualisation/warning-alarm is responsive and its performance is comparable to those found in integrated parking sensor systems.  

#### The originality of the project, impact, usefulness and able to demonstrate real-time performance
Inexpensive plug-in infotainment solutions are not common. The ability to add features previously unavailable for a given vehicle is very useful. 
