In windows 10 , we can turn on Linux developer terminal command line.

This allows developer command line functions, but generally NOT GUI functions.  This fine, we just want to use MAKE to compile a C source code program. Most windows installations are 1607 or above.  The currently shipping version is 1703, so your new laptop is OK.

See <https://msdn.microsoft.com/en-us/commandline/wsl/install_guide> for the official microsoft instructions.  Here's a summary:
 - Click the windows (start menu) logo
 - in the search box, type 
`power shell`
 - RIGHT CLICK on the displayed results, select "Open As Administrator" 
 - Click YES on the user permissions box

The `Administrator: Windows PowerShell` command line window opens.

_NOTE:  the prompt should display as ` PS C:\Windows\system32> `
If the prompt is different or there is an error message, something is wrong.  Check that you found the powersheel and that it was opened with administration permissions._

 - In the Administrator permissions power shell window enter this command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux `

The module will do its work, and aask if you wish to restart the pc.  Accept the YES default.

# Add the ubuntu (linux) subsystem: #

From the Windows Store, add the ubuntu subsystem. Here is the direct link I used:

<https://www.microsoft.com/en-US/store/p/ubuntu/9nblggh4msv6?rtc=1>

Note: If you are using a virtual installation of Win 10 and/or Win10 is not properly registered, you might not have access to the download from the winodws store.

If you cannot access the "Get It" button on the windows store, you probably need to apply the "Fall UpGrade" to winodws 10, which of course requires a full re-install of windows 10.  

# Upgrade Window 10 #

From the windows 10 Download page,
<https://www.microsoft.com/en-us/software-download/windows10>
Select Download tool Now.

Use the tool to create an windows.iso (I named it Windows10FallUpdaye2017.iso to be organized)

Allow the tool to run

(Continue after I figure this part out)....


