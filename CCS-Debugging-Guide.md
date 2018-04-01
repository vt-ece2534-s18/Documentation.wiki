# Using the CCS Debugging Guide

Often times while writing and developing code for your microcontroller board, you will come across some errors, or some unusual occurrings which do not make sense. This guide will enumerate and describe ways on how to debug your code on Code Composer Studio.

**Step 0**:
Whenever you encounter an unusual error which does not make sense to you, the most preliminary step would be to google it! There are forums like [StackOverflow](https://stackoverflow.com/) where the same particular or related error might have been asked by someone before, and has been resolved too. Other option would be to ask your questions to [TIE2E](https://e2e.ti.com/) community. This community is maintained by developers of the board and is meant for resolving the user's issues. So searching through these forums first would be a good stepping stone to debugging.
***

While running our program on the microcontroller, several 1000 lines of code get executed within typically a few seconds. This is because the microcontroller, generally the computers work at an incredibly higher speed than what humans can perceive, and thus it becomes hard to figure out where the issue is. This is why we use the **Debugger** - it slows down the code and allows us to see what is going on in the code at a human-perceivable speed. 

***

Let us now have a look at the toolbar in the Code Composer Studio.
![debug](https://user-images.githubusercontent.com/31828834/38169252-466d0dba-3533-11e8-8768-a67d92a5922b.PNG)


Most of us would be familiar with **Start/Resume**, **Pause** and **Stop/Exit** buttons. These  3 buttons along with the next 3 buttons form the debugger of the Code Composer Studio. 
These buttons are **Step Into**, **Step Over** and **Step Return**.

**Step 1**: 
**Inserting Breakpoints**
* Breakpoints are included in your program when you double-click the line you wish to investigate.
* You can see a blue-colored diamond appear on the line where you inserted the breakpoint.
![one](https://user-images.githubusercontent.com/31828834/38169271-c39c41ca-3533-11e8-94da-e8b9ec1d2038.PNG)
* Introducing breakpoints enables the program to run until the particular line where it was inserted. After that, you could use the following 3 buttons (as need be) to further debug your program.


**Step 2**:
![buttons](https://user-images.githubusercontent.com/31828834/38169275-f74b3030-3533-11e8-9c37-1e1688b97fa5.PNG)
1. **Using the Step Into button:** ![stepinto](https://user-images.githubusercontent.com/31828834/38169288-4af18982-3534-11e8-9b5d-60df0875c8dc.PNG)
* Use this button when you wish to investigate where does your function flow into.
* For example, in your main function, you have a function called as InitGraphics(). 
* Suppose this was a part of the starter code and you do not know what does this function do, and where is the flow of the program after this.
* Introduce a Breakpoint in this line.
![one](https://user-images.githubusercontent.com/31828834/38169271-c39c41ca-3533-11e8-94da-e8b9ec1d2038.PNG)
* The program runs till the point where breakpoint was inserted.
* Next using the Step Into button, you can step into the code line-by-line and see how the program flow is.
![two](https://user-images.githubusercontent.com/31828834/38169281-044ba436-3534-11e8-90e7-87d949898f06.PNG)

2. **Using the Step Over button:** ![stepover](https://user-images.githubusercontent.com/31828834/38169289-4afbb52e-3534-11e8-9233-c46cdcd2fcb3.PNG)
* Now that you have used Step Into button on InitGraphics, it will take you to it's function body.
![two](https://user-images.githubusercontent.com/31828834/38169281-044ba436-3534-11e8-90e7-87d949898f06.PNG)
* As you can see from the function body of InitGraphics(), it contains, functions like GraphicsinitContext(). 
* Stepping into each of these individual functions would lead to going deeper into each of these functions.
* These functions are included in the Graphics Library by the developers and you do not wish to investigate flow through these functions.
![three](https://user-images.githubusercontent.com/31828834/38169280-043408bc-3534-11e8-8d05-200df84eabd5.PNG)
* Using Step Into here would thus be time-consuming and so you use the Step Over button here.
* The Step Over button enables you to move ahead with the next line of code without investigating further into that function.

3. **Using the Step Return button:** ![stepreturm](https://user-images.githubusercontent.com/31828834/38169290-4b0a5b1a-3534-11e8-8b3e-f333c3a28838.PNG)
* As you go into the further into the body of InitGraphics(), you realize you do not need to debug step-by-step into the inbuilt functions.
* You wish to jump back to main where you had inserted your breakpoint and investigate further after that.
* You can use the Step Return button here, which would lead the debugger to the main without breaking the program flow.

**Step 3**:
* Next we go into visualizing the values of our variables. You must remember printing values in your C program, in order to see if the program is running correctly. In the same way, CCS provides Views for visualising the variables during the course of the program.
 * To view the variables, go to **Views -> Variable.**

As you can see, before running the program, the values are not shown since the initialization is not yet done. 
![vari2](https://user-images.githubusercontent.com/31828834/38169282-045865c2-3534-11e8-968f-6305f258f02b.PNG)
Run the program and you can see the changes in the variables in real time, and analyze what the error is.
![five](https://user-images.githubusercontent.com/31828834/38169279-0424ba42-3534-11e8-9a8e-42bb1d292305.PNG)

* Another way is to make use of Expressions. You can insert expressions of variables of your choice, and if the expression is true, the value will be 1. Or else the value will be 0.
For eg. The following expression checks for joystick's value vx. Since the expression is false, the Value column corresponds to 0.
![vx](https://user-images.githubusercontent.com/31828834/38169284-0470f5c4-3534-11e8-9053-05e2afce7038.PNG)

Hope this helps in making your program run error-free. Happy Debugging!