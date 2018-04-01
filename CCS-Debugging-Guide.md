# Using the CCS Debugging Guide

Often times while writing and developing code for your microcontroller board, you will come across some errors, or some unusual occurrings which do not make sense. This guide will enumerate and describe ways on how to debug your code on Code Composer Studio.

**Step 0**:
Whenever you encounter an unusual error which does not make sense to you, the most preliminary step would be to google it! There are forums like [StackOverflow](www.stackoverflow.com) where the same particular or related error might have been asked by someone before, and has been resolved too. Other option would be to ask your questions to [TIE2E](e2e.ti.com) community. This community is maintained by developers of the board and is meant for resolving the user's issues. So searching through these forums first would be a good stepping stone to debugging.
***

While running our program on the microcontroller, several 1000 lines of code get executed within typically a few seconds. This is because the microcontroller, generally the computers work at an incredibly higher speed than what humans can perceive, and thus it becomes hard to figure out where the issue is. This is why we use the **Debugger** - it slows down the code and allows us to see what is going on in the code at a human-perceivable speed. 

***

Let us now have a look at the toolbar in the Code Composer Studio.
![CCS Toolbar](https://drive.google.com/file/d/1UhaOoRA8JI_2TwKVFBkQdjAhAqCstY8k/view?usp=sharing)

Most of us would be familiar with Start/Rsemu, Pause and Stop/Exit buttons. These 
3 buttons along with the next 3 buttons form the debugger of the
Code Composer Studio. 
Those buttons are Strp Into, Step Over and Step Return.

Step 1: The debugger allows us to step by step 