YRShell supports the standard IEEE floating point as provided by the processor and the compiler. 

Typically, FORTH only supports integer math.  In the old days, micro-processors did not include floating point hardware, and special purpose external hardware to support float was expensive and could end up being slower than software float support.  (So we would skip float and did everything with nifty tricks using integer math). 

The current processor supports hardware floating point mathematical operations, and so does the compiler.  So Sal put float into YRShell.  There are only a couple of considerations for using float, its actually pretty easy once you get the hang of it.

# Review: INTEGERS #

First a refresher on integer math.  Type in several numbers separated by spaces:  

`2` `4` `5` `<enter>`  

Using the stack display command word `st?` to nondestructively display the current stack contents:

`st?` `<enter>`  

`  2   4    5 `  `<enter>`     

Now execute the add command word `+`:  

`+`  `<enter>`  

Once again use the stack display command word to show the contents of the stack:  

`st?` `<enter>`  

` 2  9 `

Use the 'period' command word to pop the top value off the stack and print it on the command line:  

`  . `  `<enter>`  

`   9  `

You now know pretty much everything you need to know about forth, except for the interesting stuff. 

# FLOAT #  

This section assumes you already know about using the stack and integer math operations. Go read that first if you have not done so already.  

To enter a float value, simply type in digits with a decimal point and hit enter.  The input line accepts about 6 digits.

`7.777` `<enter>`

use the stack display command `st?` to display the stack contents.

`st?`

You will see a big integer with many digits.  This is the 32 bit integer representation of the value you entered.

To print the value on the stack as a float use the 'print float' command `f.`  
`f.` <enter>  
Your value is displayed:  
`7.777`   

To add two float values:

Enter two float values as digits with a decimal point, and separate the values by either a space or on separate lines:  

`1.111` `7.777` `<enter>`  

Optional: Display the stack to show the 32 bit values  
`st?` `<enter>`  

Add the two values together using the 'float add' command word `f+`  

`f+`   `<enter>`  

Print the value on the stack using the 'print float' command word `.f`  

`.f` `<enter>`  

`8.888`  

__IS this not the coolest thing since blinking LEDs?__

The command words for float subtraction, multiplication, and division are `f-` `f*` and `f/`.  Give them a try and play with these a while. 

NOTE:  If you enter float values, but use the integer math operations on them; or enter integer values and use the float mathematical operations on them, you will get weird results.  Don't mix integer and float, this will require special routines.

# Special Routines for Mixing Integer and Float  
To convert an integer on the top of the stack to float, use `i>f`  
To convert a float value on the top of the stack to integer, use `f>i`

Notice that converting float to integer simply lops off the digits to the right of the decimal (mathematical truncate, without any rounding).
 





