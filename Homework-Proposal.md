Members of team:

Timothy Nelson

Matt Whiteside

Naser Alshami

Jared Rue


Here are the Four main project ideas and their descriptions:

**Shower temp regulator**
	The project would detect the temperature of a running shower or sink faucet. When the water temperature of the water changes from a desired amount, either due to running out of hot water or drastic changes to hot water pressure, the device will manipulate the faucet controls to keep the temperature constant.

**Nerf Mag Round display**
	This device would detect the number of darts in a Nerf blaster magazine by detecting the position of the plunger and converting that to a number. The device would display the number on a 7 segment display for the user on the back of the blaster.

**Wifi Mapping System:**
Description: Using an off the shelf Wifi board, create a map of Wifi signal strength within a room or house, so that users can see strength relative to the floor plan.  
Decision: The problem with this project was that it’s not clear how the position of the device would be tracked relative to the floor plan.  Implementing such a position tracking system seemed like it would either be too difficult, or a very manual process, i.e., a person walks around the room holding the device, and records their position and signal strength in a spreadsheet.  This manual aspect cut down on the appeal of the project.

**RC Car Object Detector:**
This project would consist of creating a small PCB that would fit onto a spinning servo on the top of a remote controlled car. The servo will be controlled by an Atmel ATMEGA8 microcontroller. The PCB will have a Sharp GP2Y0A21YK IR proximity sensor. The microcontroller will control the spinning servo at a controlled rate and based on this speed will calculate the degree the sensor is pointing at any specific time.  The proximity sensor will send out pings at a controlled rate. To alert the driver an object is near the PCB will have multiple outputs. The first output will be a set of LEDs that light up when near an object. The second method will be to slow the car down, this will be done through tapping into the cars circuitry and altering the power to the car. The final output will be to speak a message alerting the driver an object is at X CMs away at Y degrees. This will be difficult and may ultimately be a stretch goal.
###**Decision Matrix**
![Matrix](https://raw.githubusercontent.com/RC360Detector/RC360Detector/master/decision-matrix-screenshot.png)

[Link to the excel file](https://github.com/RC360Detector/RC360Detector/blob/master/Project%20matrix.ods?raw=true)
### **Practicum Proposal**

Project Name: RC360Detector

Project Description:

The project we have chosen to build is the RC360Detector which is an object detector sensor for a remote control car. Our project will be powered by the Atmel ATMEGA8 microcontroller. The microcontroller will have to inputs: a Sharp GP2Y0A21YK distance measuring sensor unit and a Parallax Continuous Rotation Servo.  As outputs, we will be controlling red and green LEDs and writing the distance and location of objects relative to the car on a New Haven LCD display. As stretch goals, our processor will formulate a string with the distance and location of an object and send it to a text to speech chip, possibly the SP0256-AL2 Speech IC, which will be connected to a speaker that broadcasts the alert. The second stretch goal will be to connect the processor to the power of the RC car and slow the speed of the car. Our PCB will have connection to 9-volt batteries to power our inputs, outputs and microcontroller.

The PCB we will be designing will include the microcontroller, distance measuring sensor, and our outputs. The PCB will be attached to the spinning servo which is controlled by the microcontroller. When our microcontroller is turned on, the servo will begin to spin and our sensor will begin to send out an IR signal. The sensor sends back an analog voltage to the microcontroller that is proportional to the distance of the object it detects. We will develop an algorithm to determine if the object is within danger based on the distance and degree it is. If the object is in the danger zone our red LEDs will light up. Each time the sensor sends out an IR signal and reports back to the microcontroller, the distance and location of the object sensed by the sensor will also be sent to the LCD display.

Our stretch goals involve being able to slow the car down to a “non-fatal” speed and broadcasting over a speaker that the car is within range of an object. These are more complicated tasks that may require more expensive ICs that prove to be too expensive to be feasible for the practicum project.
Microcontroller: Atmel ATMEGA8

This project was selected over our other project options due to our gut feeling
that the combination of difficulty and “coolness” would be greater than any of the other 
choices. This actually scored below a pressure sensor that reads out the pressure to an 
LCD but that project felt too simple for an ECE practicum. The RC 360 Detector, as we 
are calling it, had better options for inputs and outputs that would more fully utilize our 
engineering talents.

Power Source: 9V Battery

Inputs:

1. Sharp GP2Y0A21YK

2. Parallax Continuous Rotation Servo

Outputs:

1.	Red LED

2.	Green LED

3.	New Haven LCD

4.	Stretch Goal: SP0256-AL2 Speech IC

5.	Stretch Goal: Limiting power to RC Car, most likely from PWM pulses from microcontroller
