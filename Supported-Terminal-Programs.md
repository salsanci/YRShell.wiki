Linux - [minicom](https://en.wikipedia.org/wiki/Minicom)  
Windows - [Teraterm](https://ttssh2.osdn.jp/index.html.en)  

Baud - 115200 (default)  
line termination - CR or NL, or both  
stop bits (default)  
port:  
 - windows: com1 (default: first available)  
 - linux: /dev/ttyACM0 (default: first available)  

YRShell is a command shell, and needs to run in a terminal window.  The Arduino IDE include the Serial Monitor tool which allows us to type character to send to the Nucleo board (or Arduino) and to display character responses, but is lacking in several features and can be inconvenient to use. These instructions indicate use of the serial monitor during set up, but after set up is complete, we generally want a nice environment.

We would prefer to have a single program that runs on (all three)  macOS, Linux, and windows, for support reasons.  If we can't find a single program that runs identically on all three platform, we will try compatible features across platforms.  Previously we used TeraTerm on Windows and minicon on Linux.  While similar, these different enough to make documentation problematic. 

Now we are considering:  
Terminator https://en.wikipedia.org/wiki/Terminator_(terminal_emulator)  
PuTTy https://en.wikipedia.org/wiki/PuTTY  
Qodem http://qodem.sourceforge.net/ https://github.com/klamonte/qodem  

PuTTy: Windows.msi installer; Linux must compile from source code  
Terminator: on git hub, must compile from source  
Qodem: window.exe installer; linux tarfile  

Results:
Qodem: Could not get it to talk over the serial  port /dev/ttyACM0


