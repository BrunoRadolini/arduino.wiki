## ESP32 Board

This sketch is written to work on an ESP32 dev kit board, for which I have designed a circuit board
Use board: "ESP 32 Wrover Module"

(Note: 0,2,4,15,32,33 are touch pins, 34,35,36,39 are input only)

## Modes
The sketch is designed to allow users to shoot a camera and fire a flash, to capture images in a controlled manner. It can be run in one of three modes:

	1. Water dropper mode: a solenoid is opened to create one or two water drops, which are then photographed when they hit a liquid below.
		The sequence is as follows:
			Open camera shutter (should be in Bulb mode)
			Open solenoid, wait, close solenoid, to get a drop of water.
			(If configured, wait, then open and close the solenoid again for a second drop of water)
			Wait
			Fire the flash
			Wait
			Close the camera shutter

		Use of a second drop is set in the configuration. All wait times are set in the configuration.

	2. Laser mode (flash): a laser emitter and sensor are aligned, and when something then breaks the beam, a photograph is taken
		The sequence is as follows:
			Open camera shutter (should be in Bulb mode)
			Wait until the beam is broken
			Wait
			Fire the flash
			Wait
			Close the camera shutter

		Configuration screens allow the user to align the laser with the sensor. All wait times are set in the configuration.
		
	3. Laser mode (camera): a laser emitter and sensor are aligned, and when something then breaks the beam, a photograph is taken
		The sequence is as follows:
			Wait until the beam is broken
			Wait
			Shoot the camera
			Wait

		Configuration screens allow the user to align the laser with the sensor. All wait times are set in the configuration.
	
	4. Sound mode (flash): a photograph is taken when the sound level goes high enough
		The sequence is as follows:
			Open camera shutter (should be in Bulb mode)
			Wait until the sound level goes up
			Wait
			Fire the flash
			Wait
			Close the camera shutter

		Configuration screens allow the sound level to be calibrated to the background level. All wait times are set in the configuration.
		
	5. Sound mode (camera): a photograph is taken when the sound level goes high enough
		The sequence is as follows:
			Wait until the sound level goes up
			Wait
			Shoot the camera
			Wait

		Configuration screens allow the sound level to be calibrated to the background level. All wait times are set in the configuration.
	
	The sequences can be triggered by pressing the button on the joystick, a separate button, or touching a capacitive touch plate (depending on config)

## Configuration

All configuration and mode settings can be done either by using a joystick to set the configuration on an attached OLED screen, or by connecting to the controller via a wifi hotspot and sending the configuration values from a web page.

Configuration options are as follows:

		Trigger Mode: 			toggle between the 5 trigger modes

	Mode 1:
	
		Use Two Drops:			true or false - sets the controller to release one or two drops
		Delay Before Shooting:	delay (in ms) between triggering the sequence to opening the camera shutter
		Delay Before Drops:		delay (in ms) between opening the camera shutter and starting the first drop
		Drop One Size:			time (in ms) to open the solenoid for the first drop
		Delay Between Drops:	delay (in ms) between closing the solenoid after the first drop to opening it for the second
		Drop Two Size:			time (in ms) to open the solenoid for the second drop (if configured)
		Delay Before Flash:		delay (in ms) between closing the solenoid after the final drop, to firing the flash

	Modes 2 & 3:
		Delay After Laser:		delay (in ms) between detecting the laser beam is broken and firing the flash (depending on configuration)

	Modes 4 & 5:	
		Delay After Sound:		delay (in ms) between detecting the sound level increase and firing the flash (depending on configuration)

	All modes:
		Delay After Shooting:	delay (in ms) between firing the flash and closing the shutter
		Enable Touch:			enable the capacitive touch sensor to initiate the sequence
		Enable Button:			enable the standalone button to initiate the sequence
		Enable Joy Button:		enable the joystick button to initiate the sequence

	The configuration screens also have the following options:

		Test Camera:			opens/closes the camera shutter, to test the physical cable connection is working
		Test Flash:				fires the flash, to test the physical cable connection is working
		Test Solenoid:			opens/closes the solenoid, to test the physical cable connection is working

		Align Laser:			helps the user align the laser with the sensor
		Calibrate Mic:			reads the background sound level to calibrate the sensor

		Save Settings:			saves all settings to the ESP32 EEPROM
