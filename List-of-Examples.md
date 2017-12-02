The project is planned to contain a series of examples to demonstrate the use of various functions in YRShell.  The plan is to list these as the plan develops, and move items from the 'Planned' list to the 'Existing' list as development proceeds.

# Existing Examples

 - **YRShell single task command line**.  Demonstrates the interactive command line, and default buffer sizes. 115200 Baud by default. Uses the default serial (USB virtual serial) port.
 - **YRShell multiple command line**.  Adds the ` >>> ` command word to cycle through the list of tasks.  Note than all tasks continue to execute in a software round-robin, even when they are not in the foreground. 
 - **YRShell multiple serial**. Adds serial tasks that run ad different baud rates, and on GPIO serial channels.  This is the method to talk to BlueTooth (including BLE) devices. 
 - **LEDshell**.  Add FORTH word definitions to interact with the default LED I/O line.  The infrastructure to handle the LED is provided by the Arduino library, this is the code used by the Arduino > Examples > 01. Basics > Blink example. This example shell adds the words ` setLedControl ` and ` setLedState ` 
   - ` setLedControl ` sets the state to  "LED controlled" [high or '1'] and "LED not controlled" [low or '0']  
    -  ` setLedState ` sets the state to "LED on" [high or '1'] and "LED off" [low or '0']  
 - **TestShell**.  Demonstrates automated regression testing capabilities. Once functions are thoroughly debugged, add them to the regression suite.  The test suite is to be executed after any subsequent change, to inform us if some existing function "got broken" by any new code changes to the C source code firmware.  

# Planned Examples

**I2C** - general communication protocol. words added to access I2C devices via FORTH script  
**1602 LCD shield** - generic 16 by 2 line of text LCD display with 6 buttons. Words added to edit the LCD display.  
**HM10** - generic HM10 blue tooth low energy module. Words added to talk over BLE.  
**servo** - standard hobby servo.  Words added to control the position of a hobby servo.  

**[AIY Vision Module](https://aiyprojects.withgoogle.com/vision)** This is a project that combines several functions. The AIY module is a daughter to the Raspberry PI.  The AIY/PI section recognizes objects, faces etc; and identifies if the object is not centered.  The YRShell nucleo controls servos and/or stepper motors to try to center the object in the AIY field of view. The PI does the "crunching" and the Nucleo does the real time positioning.


