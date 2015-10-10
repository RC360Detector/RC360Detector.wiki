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


Total								
Decision Matrix								
Project		Shower Temp Regulator		Wifi Mapper		Nerf Gun Cap sensor		RC Obstacle detection
Cost		2		2		4		2
Software difficulty		2.5		1.25		2.5		3.75
Hardware design difficulty		3		2.5		3.5		4
Hardware assembly difficulty		3.5		3.5		4		4
“Coolness”		3.25		5		3.25		3.75
								
Total		14.25		14.25		17.25		17.5
								
Items for project and cost	3	digital thermal probe	13	Atmega8 micro and support	2	7 segment display	0-30	Rccar/quad copter
	10	decent motor /w stepdown	7	ESP8266 wifi module	2	seg driver components		laser rangefinder 32
	20	3d print r&d	5	pvc telescoping arm	13	Atmega8 micro and support		OR
	13	Atmega8 micro and support	20	X2 decent motor w/ stepdown	4	slide potentiometer	10	sonic distance detector
	10	gears and axles	5	x2 wheel			13	Atmega8 micro and support
								
	56		50		21		23-53	
