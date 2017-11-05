# No terminating semicolon?

YRShell is based on the FORTH programming language.  Like ALL versions of FORTH, it deviates from the guideline 'standards' due to hardware and design considerations. 

In all or most of the FORTH reference materials, we are shown that we can extend the standard FORTH kernel by adding more definitions, to perform the task we wish to complete. We write a bunch of FORTH programs until these ultimately get or task done for us.  YRShell is the same so far.

To extend the FORTH dictionary, we create new custom definitions.  Typically, a defintion starts with a colon ` : `, which tells the compiler to start compiling a new word function definition.  Next we put in a name for the word function  definition.  After the name, we put in the code we wish the function to perform. Lastly, we terminate the FORTH definition with a semi colon ` ; `.  YRShell is the same up until the last step. 

YRShell does not terminate colon definitions with a semicolon. In YRShell, the definition ends when the input line ends (with a return key press; or when the input puffer reaches the end).    Why was this design made in this way?  It turns out, the input buffer has limited size, so only a certain number of characters can be entered on one line.  Turns out this is a GOOD thing.   In FORTH, we want our functions SMALL, otherwise the become increasingly difficult to debug and manage.  The rule of thumb for FORTH functions is 'Do one or two things in a function, but never more than seven'.  Of course there are always exceptions to this.  Sometimes we actually WANT to do zero things (seems kind of pointless out of context, but sometimes we need a 'noop' instruction, don't we?  Sometimes we want to fifty things in a single routine (but don't ask me to debug it).   But in GENERAL, we only want to do a few tings, and this allows us to consume less memory with our buffers.  

So now we have learned that we only want to do a few things, and we can have a smaller input buffer.  Now we learn that the use of a semicolon to terminate the definition is redundant.  So Sal decided to take the semicolon out completely.  It turns out that it only takes about 5 minutes to get used to this. A point was brought up that now we cannot reuse our existing FORTH code, every definition has to be touched to remove the semicolon.  But every line has to be touched anyway.  Due to hardware differences, ALL FORTH code has to be examined when porting from one set of hardware to the next.  (Same as assembler code). 

So, the bottom line is , there's no terminating semicolon in YRShell definitions, the definition terminates when the  return key is pressed, or when the buffer fill up.


