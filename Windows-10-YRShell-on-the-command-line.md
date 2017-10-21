In windows 10 , we can turn on Linux developer terminal command line.

This allows developer command line functions, but generally NOT GUI functions.

This fine, we just want to use MAKE to compile a C source code program.

Most windows installations are 1607 or above.  The currently shipping version is 1703, so your new laptop is OK.

See [https://msdn.microsoft.com/en-us/commandline/wsl/install_guide]
for the official microsoft instructions.  Here's a summary:

 - Click the windows (start menu) logo
 - in the search box, type 

`power shell`

 - RIGHT CLICK on the displayed results, select "Open As Administrator" 

 - In the Administrator permissions power shell window enter this command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux `

 - Click YES on the user permissions box

- The `Administrator: Windows PowerShell` command line window opens.

NOTE:  the prompt should display as ` PS C:\Windows\system32> `

If the prompt is different or there is an error message, something is wrong.  Check that you found the powersheel and that it was opened with administration permissions.


# Add the ubuntu (linux) subsystem: #

From the Windows Store, add the ubuntu subsystem. Here is the direct link I used:

`https://www.microsoft.com/en-US/store/p/ubuntu/9nblggh4msv6?rtc=1`

