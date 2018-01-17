Typically, the YRSshell development team  (Sal and I) meeting weekly on Sunday mornings.   We discuss projects highlights and go over the bug list.   Sal takes any changes from the week (sal's from dev branch and mine from doc branch), and pushes those that are ready to the MASTER branch. 

I usually clone a fresh copy of the repository each week.  This ensures that I don't contaminate my branch with "unofficial" changes.   

git clone https://github.com/salsanci/YRShell.git

Then I rename the new clone repository to have today's date 
[i.e. /home/(user)/YRShell-YYYMMDD ] and move it to my Arduino libraries directory.

[ /home/(user)/Arduino/libraries/YRShell-20180113 ] 

This way, I can use the Arduino IDE to navigate to the current examples  
Arduino IDE > File > Examples > YRShell-20180113 [way down at the bottom]

This will show you the current "working" examples, just click and load and Bob's your uncle. 

You can manage the repositories any way you wish, but if something goes wrong or you wish to reproduce exactly what I see, this is how I do it. 

