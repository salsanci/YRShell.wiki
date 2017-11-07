Sal uses OSx on his PC, Braino uses Linux Mint 18.1 MATE on his PC. OSx and Linux are very similar, and anything Sal creates usually works on Linux with no changes.

My PC is set up for dual boot, so I can also try Windows 10.  We have found that Windows 10 tends to be different than the Linux based OS's.  Even though neither of us particularly needs Windows 10, we will still try to support it, as a large number of Arduino uses have Windows systems.  

The very basic required software tool chain is the Arduino IDE.  The Arduino IDE is needed to (cross) compile the source code, and to build & load the firmware image on to the Nucleo (or Arduino) board hardware. 

In addition to the Arduino IDE, the tool chain can include 'optional' components:
 - Doxygen:  an application that auto generates source code documentation from the YRShell *.cpp and *.h files
 - Docker: - an application that creates and manages executable images. Sal uses these for distribution of development and test images.  The images "just run" and the recipient does not need to mess around with configuration, etc.
 - GNU GCC compiler tools. The compiler allows compilation of the YRShell.cpp source code so that it can be run on the PC.  This converts a standard text terminal command line window (xterm, etc) into a YRShell/FORTH command line shell.  This is useful in testing, as it allows the YRShell/FORTH on the PC to talk to the YRShell/FORTH on the Arduino; since they talk in the exact same way it simplifies the interfaces.  

Doxygen and Docker are available for OSx, Linux, and Windows, so these are not problem.  If you know how to download and install software for your OS, you can download and install these.

The GNU GCC compiler is a different story.  This compiler is Linux based, and runs on Linux-base OSx and Mint MATE with no issues.  On windows, there are several options for compiler, and all of the them are just a little bit different in how use and results achieved.  The options (so far) are:
  - Microsoft Visual Studio
  - Cygwin
  - Windows Linux Subsystem (WLS); also known as "bash on Windows".

Bash on Windows is a very new method creates a Linux bash shell command window, and allows loading the GNU GCC compiler tools.  Unfortunately, the executable created is a Linux executable, and will only run from the bash window.  I have not found a way to create anative Windows executable from the bash shell.

Cygwin is the old, established method of compiling Linux program on Windows.  This also create a Linux executable. 

Microsoft Visual Studio appears to be the only method to create an executatble that will run natively on windows OS.  Unfortuantely, the tool is very different from the linux tools, and the source code is different. 

We don't know if we can find a nice way to make the code smart enough to run on either machine with no changes.   For the time being , WLS (BASH) is the way to go, the code compiles and executes, but it must be used in the bash shell only, and cannot be run natively in the Windows environment. 


