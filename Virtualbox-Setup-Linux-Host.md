I like to test using Virtualbox until I am sure the PC is set up correctly.  Once the virtual client is setup correctly, I can perform those step on the physical PC and be confident they will work.

Physical PC is running Linux Mint (MATE) 18.1 

Download
- virtualbox-5.1_5.1.28-117968~Ubuntu~xenial_amd64.deb
- Oracle_VM_VirtualBox_Extension_Pack-5.1.28-117968.vbox-extpack

On HOST Install virtualbox-5.1_5.1.28-117968~Ubuntu~xenial_amd64.deb

add groups HOST (Physical PC)

    groups

    sudo adduser $USER dialout

# Missing serial port

If you are using virtual box and the serial port goes missing:  
- the serial port can only be used by one machine at a time, either the physical machine or a virtual machine.
- if the virtual machine can't see the serial port, check the Devices pull down at the top off the window, and look under USB.  Ensure there is a rule for `STMicroelectronics STM32 Link [0100]` and there is a check by it
- if the physical machine cannot see the serial port, turn off the virtual machines (or just uncheck their USB filter for STM32

    sudo adduser $USER vboxsf  

    sudo adduser $USER vboxusers

    groups   (notice groups were not yet added)

[logout and log in again]

    groups   (notice groups have now been added)

Create a virtualbox Client using linuxmint-18.1-mate-64bit.iso

Start the client

install virtualbox guest extensions (at the bottom of the Devices > Optical drives window)
 
add groups GUEST (virtual PC)

    groups

    sudo adduser $USER dialout

    sudo adduser $USER vboxsf

    sudo adduser $USER vboxusers  (notice there is no such group on GUEST)

    groups  (notice groups were not yet added)

[logout and log in again]

    groups   (notice groups have now been added)





