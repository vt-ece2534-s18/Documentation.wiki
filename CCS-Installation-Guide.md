# Code Composer Studio Installation Guide

##  1.	CCS Installation
You will develop code for your microcontroller board using Code Composer Studio Integrated Development Environment (IDE). These tools are available at no cost, and you need to install them on your laptop. To obtain these tools, go to http://www.ti.com/tool/CCSTUDIO click on Download, and download the following:

• Code Composer Studio Version 7 ( Release 7.4.0)
This will give you a large *installer.exe file. Run it to install the IDE on your machine. It is advisable to temporarily disable any antivirus software running on your computer before proceeding with the installation. 
• After agreeing to the license agreement, you will be prompted to change the installation location of the software on your system. You can change it to c:\ti\ccv7
• You will now be prompted to choose product families to install. Select the SimpleLink MSP432 low power + performance MCUs option and click next.

![](https://imgur.com/uTvnBNE)

 

•	Do not make any changes to the Debug Probe prompt and hit finish to kick off the installation. The installation will take some time. Once it is completed, you can choose to create desktop shortcut for ease of access.
•	Upon launching CCS, you will be prompted to choose a workspace. The workspace is a folder on your computer where all your files and projects will get stored. You can change the default workspace path to whatever you like and click OK.


 
 


2.	Driverlib Installation
 
•	When starting development, the place to begin is Resource Explorer. Resource Explorer can be accessed by going to View -> Resource Explorer. This tool allows you to access the latest software, documentation, tools and other resources. It may take a few seconds to load.
•	Click on Software -> Simplelink MSP432P4 SDK v 1.60.00.12.
•	On the right hand side of the window, scroll down and click on the	        icon to download the SimpleLink MSP432P4 SDK kit.

3.	Academic Kit Installation
•	Click on SimpleLink Academy – v:1.15.02.00 under Software dropdown.
•	Again, as before, on the right hand side of the window, scroll down and click on the	        icon to download the SimpleLink Academy package.

 

4.  Prepare your first project
Your projects will be created on github. 
NOTE: Github maintains a master copy of your project. When you start working on a project, you will create a local copy. This is called 'cloning' or 'checking out' the project. Once you are done with your design, you will then send back your changes to your master copy on github. This is called 'committing your changes' in the local repository and 'pushing your changes' to the remote repository on github. Following are step by step instructions on how to do this-
•	Log in to github and navigate to the following link: https://classroom.github.com/a/KaK9ACpq
•	Accept the assignment with a green button. Clicking on this will create a repository for you on github. 
•	Once the repository has been created, copy the URL of the repository which will look something like: https://github.com/vt-ece2534-s18/msp432p4-impatient-led-your-username
•	Go back to CCS. Click on View-> Project Explorer

 
•	Right-click anywhere in the Project Explorer pane, and select Import -> Import -> Git -> Projects from Git
•	In the pop-up window, double click on Clone URI
•	Paste the URL link in the popup window. The window has also an 'authentication' part where you need to fill out your github user name and password. You can enable 'Store in Secure Store' so that you have to type in your password only once.
•	Keep pressing Next and then Finish to download your project into a local directory on your disk.
•	Your project is now ready to be compiled and executed.

4.	Compile and run the project

•	Click on the name of the project in the Project Explorer window on the left hand side. This will set the selected project as the main project. If you do not see the project explorer window, go to View -> Project Explorer.
•	Build it by clicking on the little hammer icon.            
•	Once the project has finished building, click on the bug icon        to start debugging. The debugging is successful only if the board is connected and powered.
•	Once the debugger is running, you see a red stop button and a green play button. 
•	Press the play button and a RED LED on the board starts blinking impatiently.
•	Pressing the red button will stop the program and take you back to the edit window.
•	Make a change in main.c to slow down the LED. Then, recompile and rerun the program on your board using the debugger.
5. Committing your result and returning it to github
•	One you are ready to submit your project result, proceed as follows.
•	First, make sure you have saved all source files. Next, right-click the project name and select 'clean project'. This removes intermediate files that you don't need to keep.
•	Right-click the project, scroll down to Team and select Team -> Commit
•	You will see a window appear that lists the changes you've made in the top left corner as 'unstaged changes'. Click on main and drag it to 'staged changes'. When you stage a change, it means you are marking it as to be send back to github. In principle, we will always send all changes back to github, so we would select any file found in unstages changes and drag it to staged changes.
•	In the window pane on the left, you see a 'commit message'. You have to write a message that describe the change you did. For example "Now the LED is blinking slower!".
•	Finally, you can select 'Commit and Push' (NOT 'commit'. You need to have 'push' to have the result visible in github).
•	When this is done, a final window will appear 'pushed to ...'. That will serve as a verification that the push operation is complete.
To double check the final result, you can navigate to the remote github repository for your project (https://github.com/vt-ece4530-f17/msp432p4-impatient-led-username) (where username is your github username), and check main.c. You will find that it is changed. If you can see this change, it means that the TA will be able to see the change as well. If you CANNOT see this change, it means that you have not updated github, and hence your work is not complete! Start over from 5 and try again.






