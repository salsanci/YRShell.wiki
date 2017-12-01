Sal uses OSx on his PC, Braino uses Linux Mint 18.1 MATE on his PC. OSx and Linux are very similar, and anything Sal creates usually works on Linux with no changes.

Windows 10 has a different threading model, so the YRShell C++ source code does not compile under the windows compiler tools the same way as using GNU gcc build essential.  

If you run Windows 10 and wish to run the automated testing and/or run YRShell from a PC command line, please try any of the following:

 - Run a virtualbox Linux virtual machine.  Linux under virtualbox is straight forward.
 - Run a DOCKER container instance. Docker container is included in the cloned repository. 
 - Run Windows Linux Subsystem (WLS, or "bash under windows").  Note that using WLS, one must install ALL needed tools, including git, to the WSL bash environment. Its not difficult, but beyond the scope of this documentation. 

In addition to the Arduino IDE, the tool chain can include 'optional' components:
 - Doxygen:  an application that auto generates source code documentation from the YRShell *.cpp and *.h files
 - Docker: - an application that creates and manages executable images. Sal uses these for distribution of development and test images.  The images "just run" and the recipient does not need to mess around with configuration, etc.
 - GNU GCC compiler tools. The compiler allows compilation of the YRShell.cpp source code so that it can be run on the PC.  This converts a standard text terminal command line window (xterm, etc) into a YRShell/FORTH command line shell.  This is useful in testing, as it allows the YRShell/FORTH on the PC to talk to the YRShell/FORTH on the Arduino; since they talk in the exact same way it simplifies the interfaces.  

Doxygen and Docker are available for OSx, Linux, and Windows, so these are not problem.  If you know how to download and install software for your OS, you can download and install these.

The GNU GCC compiler is a different story.  This compiler is Linux based, and runs on Linux-base OSx and Mint MATE with no issues.  Unfortunately, the GNU GCC compiler does not work well under windows.  Windows Linux Subsystem (WLS); also known as "bash on Windows", is a very new method creates a Linux bash shell command window, and allows loading the GNU GCC compiler tools.  Unfortunately, the executable created is a Linux executable, and will only run from the bash window.  At present, YRShell will not support native execution from the Windows command prompt.


