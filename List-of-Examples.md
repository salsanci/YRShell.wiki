The project is planned to contain a series of examples to demonstrate the use of various functions in YRShell.  The plan is to list these as the plan develops, and move items from the 'Planned' list to the 'Existing' list as development proceeds.

# Existing Examples

 - __YRShell single task command line__.  Demonstrates the interactive command line, and default buffer sizes. 115200 Baud by default. Uses the default serial (USB virtual serial) port.
 - _**YRShell multiple command line**_.  Adds the ` >>> ` command word to cycle through the list of tasks.  Note than all tasks continue to execute in a software round-robin, even when they are not in the foreground. 
 - _YRShell multiple serial_. Adds serial tasks that run ad different baud rates, and on GPIO serial channels.  This is the method to talk to BlueTooth (including BLE) devices. 
 - _LEDshell_.  Add FORTH word definitions to interact with the default LED I/O line.  The infrastructure to handle the LED is provided by the Arduino library, this is the code used by the Arduino > Examples > 01. Basics > Blink example. This example shell adds the words ` setLedControl ` and ` setLedState `
    ` setLedControl ` sets the state to  "LED controlled" [high or '1'] and "LED not controlled" [low or '0']
    ` setLedState ` sets the state to "LED on" [high or '1'] and "LED off" [low or '0']

# Planned Examples



