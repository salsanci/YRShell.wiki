YRShell can be compiled on the PC and run from the PC command line.

# Setup

Install build-essential tool

`sudo apt-get install build-essential`

clone the YRShell git repository

`https://github.com/salsanci/YRShell.git`


# locate the build directory
 
` ~/YRShell/build $ `

NOTE: YRShell can also me compile in the copy you moved to the Arduino libraries directory, just cd to THAT copy's build directory. This example uses the intitial clone location for clarity.

# make

Execute the `make` utility. (installed as part of build-essential)

     ~/YRShell/build $ make
    gcc -o genGitHash genGitHash.c
    git rev-parse --verify HEAD > ./tmpgithash
    git rev-parse --short HEAD >> ./tmpgithash
    ./genGitHash <./tmpgithash > ../utility/CurrentGit.h
    rm -f ./tmpgithash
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
    g++ -pthread   -o testall testall.o testSupport.o ../YRShell.o ../utility/IntervalTimer.o ../utility/Dictionary.o ../utility/YRShellInterpreter.o ../utility/Sliceable.o ../utility/HiResTimer.o ../utility/BufferedSerial.o ../utility    /HardwareSpecific.o -I . -I /usr/include -std=c++11 -O3
    g++ -pthread  -c -o main.o main.cpp -I . -I /usr/include -std=c++11 -O3
    g++ -pthread   -o yrshell main.o ../YRShell.o ../utility/IntervalTimer.o ../utility/Dictionary.o ../utility    /YRShellInterpreter.o ../utility/Sliceable.o ../utility/HiResTimer.o ../utility/BufferedSerial.o ../utility    /HardwareSpecific.o -I . -I /usr/include -std=c++11 -O3
    doxygen > doxygen.log
    warning: ignoring unsupported tag `TOC_INCLUDE_HEADINGS   =' at line 313, file Doxyfile
    warning: ignoring unsupported tag `HTML_DYNAMIC_MENUS     =' at line 1236, file Doxyfile
    warning: ignoring unsupported tag `PLANTUML_CFG_FILE      =' at line 2416, file Doxyfile
    /home/braino/YRShell/readme.md:109: warning: Invalid list item found
    /home/braino/YRShell/readme.md:237: warning: explicit link request to 'END' could not be resolved
    /home/braino/YRShell/build/doxygen.h:30: warning: unable to resolve reference to `https:' for \ref command
    ./testall -d yes > testresult
     ~/YRShell/build $ 

The directory should now contain the yrshell executable"

     ~/YRShell/build $ ls yrshell 
    yrshell
     ~/YRShell/build $ 

# execute yrshell

Execute the `yrshell` executable by taping its name. Notice that you must include the `./` unless you have modded your bash (to look in the current directory by default). YRShell takes no parameters at this writing.  

Exit using CTL-C

`./yshell`

     ~/YRShell/build $ ./yrshell


    YRShell Version 0.2  commit: 78504e33cf10b1fa1071dc3e787f7ddc654dda0d [78504e3]
    bShell>

    bShell>>>>
    >>>


    YRShell Version 0.2  commit: 78504e33cf10b1fa1071dc3e787f7ddc654dda0d [78504e3]
    HELO>

    HELO>>>>
    >>>


    YRShell Version 0.2  commit: 78504e33cf10b1fa1071dc3e787f7dOK>

    OK>

    OK>>>>
    >>>
    bShell>exit
    exit

    UNDEFINED [exit]
    bShell>quit
    quit

    UNDEFINED [quit]
    bShell>reset
    reset


    YRShell Version 0.2  commit: 78504e33cf10b1fa1071dc3e787f7ddc654dda0d [78504e3] ../utility/YRShellInterpreter.cpp     1308 COMMAND RESET


    bShell>^C
    ~/YRShell/build $ 

Notice that the `>>>` command switches between three (by default) shell tasks.  Each shell command line is a separate FORTH command line with its own stacks and variable space. All the shell tasks in one command shell window can share a common dictionary.


