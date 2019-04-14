## Overview
A key part of the design for this project was the mechanical design to allow the system to be added to any car. This involved challenges such as mounting the ultrasonic sensors and the screen within the car.

## Sensor Cases
3D printed cases were produced for each of the ultrasonic sensors in the system. These cases had two main purposes. First, the cases protected the electronics and, when glued, provided some weather resistance. Secondly, the cases allowed the sensors to be easily mounted to the car with 4 mounting holes.

This case is slightly adapted from the one produced by [JBalsells](https://www.thingiverse.com/thing:712760) and the 3D printed case is shown below.

![](https://github.com/luishowell/infotainment-system/blob/master/Hardware/3DPrintedParts/UltrasonicSensorCase/Images/printedPart.jpg)

## PCB and Screen Mounting
The PCB was designed in such a way to contain the electronics within the central hub of the system. As such, it was designed to be a shield and slotted conveniently on top of the RaspberryPi. The RaspberryPi itself is mounted on top of the screen giving a three-level PCB configuration. Brass standoffs were used to provide stability to the board. A slot was designed into the PCB to allow for easy access to the camera connector, however, due to reliability issues with the official RaspberryPi camera this was not used.

The PCB assembly is shown below.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedPCB.jpg)

## Screen Case

The [official RaspberryPi screen case](https://thepihut.com/products/raspberry-pi-official-7-touchscreen-case?variant=15155531396) was used to encase this central hub to ensure the electronics were contained and protected from being damaged. However, it was important to also allow for the sensors to be connected to the PCB. Holes were, therefore, cut in the back of the case to allow access to these connectors. The case is shown below.

![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/MountedCase.jpg)
![](https://github.com/luishowell/infotainment-system/blob/master/Media/WikiImages/BuildGuide/CaseHoles.jpg)

## Cables
Since the ultrasonic sensors were to be placed on the outside of the car it was important that sturdy cables were used. Therefore, it was decided that [LED strip extension cables](https://www.amazon.co.uk/Extension-Cable-Wire-Strip-Ribbon/dp/B00JPZK934) were the most appropriate for the task. These 4-pin cables were sturdy enough and prevented noise affecting the signals. For the car used for testing four 3m cables and two 2m cables were used. These cables were connected to the sensors using hot glue as shown below.

![](https://github.com/luishowell/infotainment-system/tree/master/Media/WikiImages/BuildGuide)

## Mounting to the Car
The final important part of the mechanical design was how the system was to be mounted within the car. First, the central hub was mounted to the windscreen using a phone-holder suction cup. The ultrasonic sensors were then mounted to the outside of the car. The front sensors were mounted using zip ties that were looped through the holes in the cases and the front grill of the car. As there was no gril on the rear of the car, adhesive velcro was used to attach the sensors. Finally, the rear view camera was also mounted using adhesive velcro on the parcel shelf of the car.