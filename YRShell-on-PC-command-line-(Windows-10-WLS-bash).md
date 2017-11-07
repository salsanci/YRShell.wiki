In windows 10 , we can turn on Linux developer terminal command line.

NOTE: If you are running a virtual machine (e.g. Linux 18.1 host and a windows 10 client [virtualbox virtual machine] as I am), adding the Ubuntu subsystem to windows 10 client appears to undo the mapping to the host shared directories.  Dragging and dropping between host and client will work again once Virtualbox Extensions are added again. 

This allows developer command line functions, but generally NOT GUI functions.  This fine, we just want to use MAKE to compile a C source code program. Most windows installations are 1607 or above.  The currently shipping version is 1703, so your new laptop is OK.

See <https://msdn.microsoft.com/en-us/commandline/wsl/install_guide> for the official microsoft instructions.  Here's a summary:
 - Click the windows (start menu) logo
 - in the search box, type 
`power shell`
 - RIGHT CLICK on the displayed results, select "Open As Administrator" 
 - Click YES on the user permissions box

The `Administrator: Windows PowerShell` command line window opens.

_NOTE:  the prompt should display as ` PS C:\Windows\system32> `  
If the prompt is different or there is an error message, something is wrong.  Check that you found the powershell and that it was opened with administration permissions._

 - In the Administrator permissions power shell window enter this command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux `

The module will do its work, and ask if you wish to restart the PC.  Accept the YES default.

# Add the ubuntu (linux) subsystem: #

From the Windows Store, add the ubuntu subsystem. Here is the direct link I used:

<https://www.microsoft.com/en-US/store/p/ubuntu/9nblggh4msv6?rtc=1>

Note: If do not have access to the "Get It" button on the windows store, you probably need to apply the "Fall UpGrade" to windows 10, which of course requires a lengthy full re-install of windows 10.  If you already had FallUpGrade and the GET button is grayed out, repeat the PowerShell as Administrator step above.  Either it didn't 'take' the first time or the 'Run as Administrator' option was not selected. In any case I had to repeat the step to get a successful install at least one time.   

## Upgrade Window 10 ##

From the windows 10 Download page,  
<https://www.microsoft.com/en-us/software-download/windows10>  
Select Download tool Now.

Use the tool to create an windows.iso (I named it Windows10FallUpdaye2017.iso to be organized)

Allow the tool to run

Save as an external bootable USB (i.e. for a physical PC) or as an ISO (i.e. for a virtuabox virtual PC).  I'm doinf development on avirtual PC (so I don't trash my gaming rig) so I selected ISO.

Boot the PC (virtual or physical) with the Windows10 image.  This take a while, and reboots several times.  You will have to log in at least once to complete the process. 

# Install Ubuntu subsystem (second try) #

From the Windows Store, add the Ubuntu subsystem. Here is the direct link I used:

<https://www.microsoft.com/en-US/store/p/ubuntu/9nblggh4msv6?rtc=1>

With the fall upgrade complete, the GET button now works.  Click the GET button and install.

Select **Launch**.  The "installing" message is displayed. Pin Ubuntu to start and to the Task Bar if you intend to use it often (that is, if you plan to run YRShell from the Windows command line). 

Note: If you see the "component not installed" error message, you need to re-install the developer functions (at the top of this page) and/or reboot.  With Windows 10-1607 I needed to re-install and reboot.  With Windows 10-1703 it worked the first time.

Notice that using the PowerShell we can't see our directories using ls, etc, from this window. 

Close the POWERSHELL command prompt window

## start BASH ##

Open a regular windows command prompt window ( CMD )

type the command `bash`

`bash`

This starts the Ubuntu Linux subsystem in a usable manner.  

## Install Linux Software ##

Install the Linux GNU tool chain to compile C and c++ source code.  Note that this is a Linux environment and makes Linux executables, the executable does not run under the ordinary windows command prompt.
VirtualBox users only: Note that if you are using virtualbox, the bi-directional drag and drop might not work after installing the Linux subsystem. If so, reload the Guest Extensions. 

`sudo apt-get update`  
`sudo apt-get upgrade`  
`sudo apt-get install build-essential`  

The last two take several minutes.

__OPTIONAL?__ install Doxygen

    > doxygen-1.8.13-setup.exe   < -- NO this is the WIndows binary, we want Linux!!!!

# Use the Linux install instructions for bin.tar.gz #


## Compile YRShell.cpp ##

Navigate to the YRShell directory using `ls` and `cd`.  Mine was already moved int the Arduino libaries directory.

`cd /mnt/c/Users/YRShell/Documents/Arduino/libraries/YRShell-master-20171022`

NOTE: the Slashes in the directory paths are backwards fro each other in windows and Linux, so when navigating with `cd` we must change
 - Windows 10 `C:\Users\yrshell1703\Documents\Arduino\libraries\YRShell`  
to  
 - Linux `cd C:/Users/yrshell1703/Documents/Arduino/libraries/YRShell`  


### run MAKE ###

Navigate tot he /build directory:  

    WLS@DESKTOP-FO70F94:/mnt/c/Users/W10bash/Documents/YRShell-master-20171030/build$  

Run the `make` command:  

    WLS@DESKTOP-FO70F94:/mnt/c/Users/W10bash/Documents/YRShell-master-20171030/build$  make  

You should a long list of messages from the compile process:  

    WLS@DESKTOP-FO70F94:/mnt/c/Users/W10bash/Documents/YRShell-master-20171030/build$ make
    g++ -pthread  -c -o testall.o testall.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o testSupport.o testSupport.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../YRShell.o ../YRShell.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/IntervalTimer.o ../utility/IntervalTimer.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/Dictionary.o ../utility/Dictionary.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/YRShellInterpreter.o ../utility/YRShellInterpreter.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/Sliceable.o ../utility/Sliceable.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/HiResTimer.o ../utility/HiResTimer.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/BufferedSerial.o ../utility/BufferedSerial.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o ../utility/HardwareSpecific.o ../utility/HardwareSpecific.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread   -o testall testall.o testSupport.o ../YRShell.o ../utility/IntervalTimer.o ../utility/Dictionary.o ../utility/YRShellInterpreter.o ../utility/Sliceable.o ../utility/HiResTimer.o ../utility/BufferedSerial.o ../utility/HardwareSpecific.o -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o main.o main.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread   -o yrshell main.o ../YRShell.o ../utility/IntervalTimer.o ../utility/Dictionary.o ../utility    /YRShellInterpreter.o ../utility/Sliceable.o ../utility/HiResTimer.o ../utility/BufferedSerial.o ../utility/HardwareSpecific.o -I . -I /usr/include -std=c++11 -O3
    doxygen > doxygen.log
    /bin/sh: 1: doxygen: not found
    Makefile:43: recipe for target 'doxygen.log' failed
    make: *** [doxygen.log] Error 127
    WLS@DESKTOP-FO70F94:/mnt/c/Users/W10bash/Documents/YRShell-master-20171030/build$ 

Run the yrshell executable you just compiled:

    WLS@DESKTOP-FO70F94:/mnt/c/Users/W10bash/Documents/YRShell-master-20171030/build$ ./yrshell

Use the command `>>>` to switch between the multiple shell tasks:

    YRShell Version 0.2  commit: 402509b000f660e1a7f622daf63f6b998fe6a9dd [402509b]
    bShell>>>>
    >>>
    YRShell Version 0.2  commit: 402509b000f660e1a7f622daf63f6b998fe6a9dd [402509b]
    HELO>>>>
    >>>
    YRShell Version 0.2  commit: 402509b000f660e1a7f622daf63f6b998fe6a9dd [402509b]
    OK>>>>
    >>>
    bShell>>>>
    >>>  
    HELO>   


Use CTL^C (control C) to exit from YRShell back to the regular Linux command line.