YRShell is designed to enable interactive control of the (Arduino) Nucleo-L476RG hardware using the existing Arduino C/CPP ( C/C++) libraries.

The common example is to start with blinking an LED.

Notice that there are SEVERAL Blinky LED programs, pay attention that you are loading the correct one for each step of the tutorial.

1. The FIRST Blinky LED program is the example provided in the Arduino IDE by default, the is program we use to verify the Arduino  hardware and Arduino IDE are set up correctly.  It is located at:  
`Arduino IDE > File > Examples > 01. Basics > Blink`  
When loaded, this routine will blink the built-in LED on the Arduino board (if the LED is present.  If the LED is not present for some reason, the control line will still go high and low).  

2. The following YRShell examples blink the Arduino built-in LED:
 - LEDShell
 - multipleShells
 - testShell
We want to look at `LEDShell` for this example, as it contains specific commands for controlling the LED from the command line.  

3. The YRShell example to blink the built-in LED for this tutorial is LEDShell.  In the git archive, it is located at: 
`/YRShell-20171105/examples/LedShell/LedShell.ino`  
If you have moved the git archive to your Arduino directory, i the path to this file should be:  
__Linux__ `/home/<user>/Arduino/libraries/YRShell/examples/LedShell/LedShell.ino`  
__Windows 10__   `\Documents\Arduino\libraries\YRShell\examples\LedShell\LedShell.ino`  
In the Arduino IDE, navigate to the example:  
`Arduino IDE > File > Examples > YRShell > LEDShell`  

# View LEDShell program

Open the LEDShell Arduino sketch (program) into the Arduino IDE.  
Notice lines ~76 to ~85.  These control the LED automatic flash rate, 100 ms (milliseconds) on and 100 ms (milliseconds) off.  

# Load LEDShell program

Load the LEDShell example to the Nucleo board. using the check button and the arrow button in the Arduino IDE.  The LED should begin flashing.  

# Start the Serial Monitor

From the Arduino IDE, open the serial Monitor:   

    Arduino IDE > Tools > Serial Monitor  

Ensure the settings at the bottom of the window display `NewLine` and `115200 Baud`  

# LED Control definitions

Place your cursor at the top of the screen in the text input line.  Hit the `ENTER` key a few times to see the YRShell prompt change.  type in the word-list command ` wl `:  

    YR00> wl   

This will display the current word list the exists in the YRShell dictionary. The list displays the newest entry first, and the oldest definition `space` comes out at the bottom of the list.   
Notice at the very top the list, the newest definitions are:   

    0x03 0x0001 0x6002 setLedState                             0x03 0x0000 0x6001 setLedControl    

These words were added to the default dictionary for the blinky LED example (and might not be in other YRShell examples where they are not needed). 

# Stop the LED blinking

Make the LED STOP blinking by setting the automatic LED control word `setLedControl` to 0 ('off' or 'FALSE'):  

    0 setLedControl    

Verify the LED stopped blinking.

# Start the LED Blinking

Make the LED START blinking again by setting the automatic LED control word `setLedControl`  to 1 ('on' or 'TRUE'):  

    1 setLedControl    

Verify the LED started blinking.

# Turn LED On

Turn the LED ON by by setting the automatic LED control word `setLedControl` to 0 ('off' or 'FALSE') and setting the LED state word `setLedState` to HIGH 'on':  

    1 setLedControl 1 setLedState   

Verify the LED is on.

# Turn LED Off

Turn the LED OFF by by setting the automatic LED control word `setLedControl` to 0 ('off' or 'FALSE') and setting the LED state word `setLedState` to LOW 'off':  

    1 setLedControl 0 setLedState   

Verify the LED is off.

# On command

Define a new dictionary entry (FORTH program word definition) using the name `on`.  Notice that YRShell is DIFFERENT than standard FORTH in that new word colon definitions START with a colon but DO NOT end with a semi colon.  The enter key (or reaching the end of the input buffer) automatically terminates the definition.  

    :  on 1 setLedControl 1 setLedState  

Enter the `on` command in the serial monitor input field.  Verify the LED lights and remains lit.

# Off command

Define a new dictionary entry (FORTH program word definition) using the name `off`.  Notice that YRShell is DIFFERENT than standard FORTH in that new word colon definitions START with a colon but DO NOT end with a semi colon.  The enter key (or reaching the end of the input buffer) automatically terminates the definition.  

    : off 1 setLedControl 0 setLedState    

Enter the `off` command in the serial monitor input field.  Verify the LED remains unlit.

# Blink command

Define a new dictionary entry (FORTH program word definition) using the name `blink`.  Notice that YRShell is DIFFERENT than standard FORTH in that new word colon definitions START with a colon but DO NOT end with a semi colon.  The enter key (or reaching the end of the input buffer) automatically terminates the definition.  

    : blink 0 setLedControl  

Enter the `blink` command in the serial monitor input field.  Verify the LED begins blinking.

# Test

Enter the `on`, `off`, and `blink` commands in various order.  Verify each word has the expected effect and there are no error messages.

# Finished

Congratulations!  You are controlling Arduino Hardware using the interactive shell to manipulate the Arduino library code.   


