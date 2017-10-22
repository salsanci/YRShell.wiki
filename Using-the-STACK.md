# The STACK #

The simplest way to something on the processor is to do it the processor's way.  The processor uses the stack.

The stack is like a stack of pancakes on a plate.  When the plate is empty, there is nothing on the stack.  When you put a pancake on the plate, there is one item on the stack.  Putting another item on the stack covers up the previous item.  We and the processor can only see the top item on the stack (mostly).  We remove items from the stack in the opposite order as we put them on; that is the first one on, will be the last one off; or last one on will be the first one off. We put items onto the top of the stack one at a time, and we take items off the top of the stack one at a time.  This is the only thing about forth that requires any thinking.  Aside from the other stuff.

Lets give it a whirl.  Fire up the FORTH command line, and hit enter a few times to see the `ok>` prompt:  
`ok>`  
`ok>`  
`ok>`  

Enter the 'display stack contents' command word `st?`:  

`st?`  `<enter>`

Enter several integer numbers separated by spaces:  

` 3 ` ` 5 ` ` 13 ` `23` `199` ` 4 ` `7` `<enter>`   

Enter the 'display stack contents' command word `st?`:  

`st?`  `<enter>`

see your numbers displayed for you:  

` 3 ` ` 5 ` ` 13 ` `23` `199` ` 4 ` `7` 

Enter the 'integer addition' command word `+`:   

`+`  `<enter>`

Enter the 'display stack contents' command word `st?`:  

`st?`  `<enter>`

see your number displayed for you:  

` 3 ` ` 5 ` ` 13 ` `23` `199` ` 11 `   

Notice that 4 + 7 became 11 .  Notice that the `+` command word takes the top item off the stack (and puts into some internal processor register or something) and then takes the next number off the top of the stack, and adds that number with the previous one; and then places the result back on the top of the stack.  Pretty much everything deals with the top of the stack in this manner.  FYI - the top of the stack is the fastest register on the processor, and the rest of the stack are the fastest memory locations for moving to and from the top of the stack.  All this fast moving happens behind the scenes, all we care about is what's on top of the stack.  There, now you know everything about FORTH.  Play with the stack until you stop worrying about the way the plus sign comes after the two addends.  


Pop the top value off the stack and print it on the command line using the 'period' command word:

`  .  ` `<enter>`   

` 11 `  

# The Parameter Stack #

The stack you have been using is call the Parameter stack or simply 'the stack'.  We use this most of the time.  

# The Return Stack #

The return stack is used internally, mostly to keep track of what command is next as we execute a long string of (nested) commands.  The way the return stack works covered all over the Internet, try looking at the LEO BRODIE books on forth, they are free and quite fun.

# The Compiler Stack #

YRShell is one of the few FORTHs that implements a third stack.  Sal decided he needed this for the compiler, and the compiler uses this compiler stack internally during compile time.  After that, the stack is unused internally.  So now we can use it on our programs.  The compiler stack does not have the tricky limitations of the return stack, so it is much safer to use.  (What are the return stack limitations?  Look in the Brodie books, he explains it much better than I).

The compiler stack words are:  
`c>` 'Take the top item off the compiler stack' (and put it on the top of the regular parameter stack)   
`>c` 'Put an item on the top of the compiler stack'   (usually from the top of the parameter stack)   

Aside from this, there really isn't much else to using the stacks.  Pretty simple, and fun!  





