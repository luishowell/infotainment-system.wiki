#### 1. Assessment of the responsiveness of the application in the context of the task/environment.

#### 2. Overall latency permitted between physical event and output (control output or display of data).
The overall latency of the camera feed should be less than 100ms to be unnoticeable due to human reaction time. The overall latency of the parking sensor visualisation should be less than 100ms to be unnoticeable due to human reaction time. The OBD2 thread should ideally transmit potentially fast changing data (speed, rpm) at at least 24 samples per second to ensure a smooth display response. Overall latency is dependant on the reponse time for a given vehicle's OBD2 bus, more modern cars may be much faster. This is why only the currently displayed data is obtained at any time. 

#### 3. What deadlines need to be met?


#### 4. What is the sampling rate?
The sampling rate of acquired data depends on the time it takes for the peripheral to deliver a value, for the accelerometer and parking sensors this is acheived by sleeping until an interrupt is triggered with data ready. The sampling period of data from the OBD2 bus depends on the particular vehicle, we discovered that the time taken to return a value from a Fiat Panda was approximately ???. This is not ideal however the display of this data remains functional. 

#### 5. Buffering of data: how many samples?
The refresh rate is 60Hz and only the current sample at refresh time is required so buffering is not necessary for sending data between the threads and the GUI display. Data is transmitted using Qt's signals and slots on a timer of 60Hz.

#### 6. How does the buffering impact on real-time performance and how much latency is introduced?
There is no buffering, since data is published on a timer at 60Hz, introducing even a very small buffer would incur very large latencies. As discovered, there is no need. 

#### 7. Postprocessing of data and how that introduces latencies/processor load?

#### 8. How many channels?

#### 9. What bus protocol should be used (I2C, SPI, ...) and why?
I2C is used for the parking sensors as they are placed several meters from the raspberry pi so SPI would be unreliable. I2C is also used for the accerometer as the I2C standard mode's speed of 100kbps is fast enough for this application. 

#### 10. Low-level implementation: kernel or userspace and why?
The implementation was done in userspace. This is a soft/firm real-time system due to the lack of mechanical actuator control, a missed deadline is not catastrophic.   

#### 11. Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.

#### 12. How many threads are needed and/or how can the load be distributed to allow a responsive application?
There are three threads dedicated to acquiring data as well as the main Qt executive event loop: the accelerometer thread, parking sensor thread and OBD2 thread. Each data acquisition operation is performed in a continous loop (an exception is the slow OBD2 channel which is performed on a timer), the data is transmitted to the relevant GUI widget on a timer at realistic rates for the given thread (60Hz for the accelerometer for example), the screen refresh rate, to ensure unnecessary transmissions resulting in unwanted processing time don't occur. Qt events are processed at the end of each loop.

#### 13. How to implement the GUI? Permitted refresh rate and latency resulted from it.
The refresh rate of the touchscreen is 60Hz however the perceived rate at which certain GUI widgets are refreshed/repainted depends on the type of data that it receives. The g-force meter's refresh rate is clearly 60Hz as this is the rate it's data is published. The perceived refresh rate of diagnostics dials/numbers will depend on the speed of a given vehicle's OBD2 bus. 
#### 14. Structure of the software in classes, associated unit tests to turn it into reliable software

#### 15. Team structure: which roles in a team of 3 and how equal contributions are guaranteed?
We held weekly sprints with biweekly standup meetings to distribute the task load. As this is a relatively short project (3 months), we used the Kanban style of Agile development to distribute the task loads. Our backlog and previous tasks can be seen on the Kanban board in the projects tab. 

Jamie Brown: GUI programming, system integration. 
Luis Howell: OBD2 interfacing, parking sensor and accelerometer visualisation.
Joe Walker: Hardware design and drivers (accelerometer, parking sensors).

#### 16. How much time is allocated to hardware, software and debugging and how is this interleaved?

#### 17. Which version control software is used? How are releases/milestones done and numbered?
We used git with GitHub as the central repository. Commits were pushed to the dev branch (or other non-master branch) during development of new features while either untested or containing known issues. After resolving these issues and performing integration tests in the vehicle, we merged to the master branch and additionally tagged as a new release. 

#### 18. What is the release strategy/publication/publicity? How is that measured and deemed to be successful?

#### 19. Would users of social media or general users like it and share it?
A manufacurer independant drop-in infotainment solution should appeal to owners of vehicles that lack this kind of system in their vehicle, particuarly older or inexpensive cars. 

#### 20. Measurement of success of the application in the context of the problem given and an evaluation of it.
Live diagnostics of OBD2 data is functional however not noticeably smooth/fast for certain vehicles however this cannot be negated due to limitation imposed by the OBD2 protocol. The accelerometer visualisation is very smooth at 60Hz. The parking sensor visualisation/warning-alarm is responsive and its performance is comparable to those found in integrated parking sensor system.  

#### 21. The originality of the project, impact, usefulness and able to demonstrate real-time performance
Inexpensive plug-in infotainment solutions are not common. The ability to add features previously unavailable for a given vehicle is very useful. 
