The goal of this project is to implement the arrow keys to edit the command input line and the test stored in the command history buffer. 
Up Arrow: display previous input line.  Stop at end of buffer
Down Arrow: display next input line (if present). Stop at end of buffer.
Left arrow: move cursor one character space to the left. Stop at first character of input line
Right arrow: move cursor one character space to the Right. stop at last character of input line

Sal has implemented the history buffer. Use control E (CTL^E) to step back thru history one line at a time.

Arrow keys are different on every keyboard and generate multi keys.  There is no standard.
There are ANSI keys sequences that are common. For example, CTL E is universal.

We have not decided which would be the best target:  teraterm, OSx native, Linux terminal, etc.  TeraTerm might be a good candidate, it seems to run on all our platforms, so might behave consistently across platforms.

The Arduino serial monitor might not use history? Doug to check. if not, it would not be a good candiate to try.

NOTE: when performing native compile, arrows can come thru differently.

This project is a challenge in part due to a whole bunch of work is needed to  even get the most common and straight forward implementation to work. Lots testing.

TERMCAP: Team, not Sal, can implement.  Its whole bunch of input translation, typical one would wind up rewriting termcap.   Also, it add a LOT of code , we want to keep it SMALL.  As a result, this would be an EXTENSION rather than integrated into the YRShell default kernel.  So this will be a side project, if its ever done.

