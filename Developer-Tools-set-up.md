# Setup-PC-Software  - Additional Ddeveloper Toolchain

There are two parts to the PC software.  These are the arduino IDE and the general PC build tools.  

The Ardunio IDE is used to (cross) compile the YRshell firmware, and load it on to the Nucleo (arduino) board. This works on any pc (MacOS, Linux, or Windows) that supports the currnt version of theArduino IDE. So anyone can use the Arduino IDE to load the YRShell firmware, regardless of PC OS.

During development of the YRShell C++ source code, the development team uses the 
You, the casual user, are not expected or required to run tests on the PC. 

The project team uses the general GNU compiler tools (build essential) to compile and execute the YRShell code directly on the PC command line.  This allows us to test on the PC without needing the target hardware.  The build essential tools run only on Linux based OS.  That is, Linux and MacOS.  Windows has a different threading model, so the YRShell source code does not support native compilation on windows at this time.   If you have a windows machine and REALLY want to run YRshell from the PC command line, please install virtualbox and run a virtual linux machine.  Alternatively, you can run a DOCKER container instance.  DOCKER containers are supported to allow duplication of test environments. 

The project team uses DOXYGEN to autogenerate YRShell source code documentation. The casual user is not expected to dive into the YRShell firmware C++ code.  

## Setup PC tools  

The build tools are the (gnu) build-essential (compiler) build tools and the doxygen documentation tools.  Notice that we do NOT need to install STLink.  STLink has hardware JTAG, but this is not part of the YRShell implementation at this time.

### PC Tools: build essential  

We need the build tools for compilation and and testing.  If you wish to perform automatic testing on the PC side, you will likely need the build tools.  

#### build essential: For Linux and OSX:  

`sudo apt-get update`  
`sudo apt-get install build-essential`  

#### build essential: For Windows: 

RShell does not compile and execute natively under windows as a windows command line, due to the differences between the threading models of windows versus Linux.  Therefore, native compilation under Windows is not supported at this time. 

The recommended method for Windows users to execute YRShell from the PC command line is to use a virtualbox linux instance, or to use a DOCKER container instance.  Linux under virtualbox is straight forward, and DOCKER containers are provided with the master branch on github. 

There also exists the option of Windows 10 users running the Windows Linux Subsystem (WLS or bash for Windows).  this is also fairly straight forward, but the setup details are beyond the scope of this documentation.  

### PC Tools: doxygen

Sal is using doxygen (document generator tool) to generate the documentation for the YrShell source code.  If you want to use the same pro-tools as Sal, and/or wish to contribute to this project (optional) you can download and install from the author at the following link.  

http://www.stack.nl/~dimitri/doxygen/download.html  

NOTE: Casual users are not required to install or use doxygen, to use YRShell.  If you plan to look at or modify the YRShell cpp source code, doxygen may be handy. The install instructions the development team uses are included here for completeness.  
