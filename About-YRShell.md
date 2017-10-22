# YRShell #

YRShell is a command shell that runs on ARM based Arduino processors.   

Initially the YRShell is written for the STMicro Nucleo-L476RG, but it has been demonstrate to work on the Arduino MEGA2560 and Arduino DUE.  There is no technical reason (so far) why it should not work on any Arduino processor with sufficient horse power. 

The YRShell fills a similar role to the BASH (etc) shell on Linux, or the command line (CMD) on Windows.  The shell allows scripting, simple file (text script) access, data file access (on e.g. micro SD card), and interactive manipulation of memory (variables).  We can launch programs from the command line, and launch background tasks in other shells.  By default, the testshell.ino code has a single task, and multipleshells.ino has 4 shells/tasks.  We can modify the code to change the sie of the input and output buffers, the stack size, and other items; all this is (to be) described in the doxygen source code documentation.  

The YRShell interactive command line is very similar to the FORTH program language command line.  In fact, YRShell is a flavor of FORTH written in C. If you have used FORTH, in particular PropFORTH on the Parallax Propeller chip, YRShell should be very familiar. If not, it may be worth while to spend a quick afternoon to learn a bit about FORTH, it is quite fun and very useful (if you think an interactive command shell on a micro-controller is useful).

Being written in C for the Arduino, YRShell is more or less compatible with any standard library written for the Arduino.  This means we can load a servo driver library, for example, and exercise the servo from the command line.  For example,  
`0 servo`  
can move the servo to the left position,  
`127 servo`  
can command the servo to the middle position, and  
`255 servo`  
can move the servo to the right position.  This is just an example, it might end up being a percentage 0-100%, or a sixteen bit number 0-65535 or anything else, depending on your needs at the time. 

Because it is written in C, the same YRShell source code can execute on any processor with a suitable C compiler, including the PC processor.  This means we can execute and test our applications directly on the PC, and so can you!  We might not be able to directly execute the Arduino sheild libraries until suitable drivers and simulations are written, but we certainly will be able to execute the YRShell code and the automated tests. This means we can do automated testing without occupying a physical Nucleo-64 board.  Nifty!  And you can take the automated test harness and modify it for your project! Another bonus!

One of the biggest pitfalls of micro controller programming (and programming in general) is stepping on the wrong memory.  If we save a value to the wrong place, it could overwrite our program code and crash the system.  FORTH is very powerful in that by design, the FORTH programmer can overwrite ANY memory.  (FORTH programmers quickly learn what's what with regards to directly manipulating memory).  In a mixed C and FORTH environment, this could be too dangerous.  So YRShell is designed to protect against overwriting memory outside its own boundaries.  If we wish to exceed those boundaries (and we often do), we must define WHICH area we want to allow.  Typically, these might be something like the I/O variables accessing our Arduino C driver library for the servo.  To do so, we define a word (FORTH routine) `servo` which specifically states we want to get at the servo i/o bytes in the Arduino library. Then we just need to pass our value to the library, and the library code does the rest.  How cool is that?

This section will include more information as questions come in and examples become available.