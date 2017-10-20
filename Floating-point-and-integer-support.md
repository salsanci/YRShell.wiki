YRShell supports the standard IEEE floating point as provided by the processor and the compiler. 

Typically, FORTH only supports integer math.  In the old days, micro-processors did not include floating point hardware, and special purpose external hardware to support float was expensive and ending up being slower than software float support.  (So we skipped float and did everything with nifty tricks using integer math). 

The current processor supports hardware float, and so does the compiler.  So Sal put it into YRShell.  There are only a couple of considerations for using float, its actually pretty easy once you get the hang of it.

This section assumes you already know about using the stack and integer math operations. Go read that first if you have not done so already.  

To enter a float value, simply type in digits with a decimal point and hit enter.  The input line accepts about 6 digits.

`7.777` <enter>

use the stack display command `st?` to display the stack contents.

`st?`

You will see a big integer with many digits.  This is the 32 bit integer representation of the value you entered.

To print the value on the stack as a float use the 'print float' command `f.`  
`f.` <enter>  
Your value is displayed:  
`7.777`   