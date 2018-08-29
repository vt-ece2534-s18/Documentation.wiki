# Code Composer Studio Installation Guide

##  1. Before you start:

Please consider the following practical points before you start:
* After you download the setup file and you start the installation, it is better to exit full view for the CCS installation guide and fit it on the side of your installer. That makes it easier to follow instructions. 
* Make sure you perform the steps accurately. Even a small change may result in unintended behavior for your environment.
* The installer suggests that you turn off your virus protection before the installation begins. If you do so, do not forget to turn it back on after installation is finished.
* While the setup is downloading the files, you may get a prompt from your firewall to give access to a certain file. You need to choose "allow access" in order for the installation to progress.
* This installation should not take more than half an hour or so unless you have a slow internet connection. 
 

##  2.	CCS Installation
You will develop code for your microcontroller board using Code Composer Studio Integrated Development Environment (IDE). These tools are available at no cost, and you need to install them on your laptop. To obtain these tools, go to http://www.ti.com/tool/CCSTUDIO click on Download, and download the following:

• Code Composer Studio Version 8 ( currently Release  8.1.0.00011)
This will give you a large *installer.exe file. Run it to install the IDE on your machine. It is advisable to temporarily disable any antivirus software running on your computer before proceeding with the installation. 

• After agreeing to the license agreement, you will be prompted to change the installation location of the software on your system. You can change it to c:\ti\ccv8

• You will now be prompted to choose product families to install. Select the SimpleLink MSP432 low power + performance MCUs option and click next.

<p align="center"><img width="601" alt="msp_pic1" src="https://user-images.githubusercontent.com/22480469/35187923-7bb5888c-fde1-11e7-99de-d9609833b6df.PNG"></p>


 

• Do not make any changes to the Debug Probe prompt and hit finish to kick off the installation. The installation will take some time. Once it is completed, you can choose to create a desktop shortcut for ease of access.

• Upon launching CCS, you will be prompted to choose a workspace. The workspace is a folder on your computer where all your files and projects will get stored. You can change the default workspace path to whatever you like and click OK.


<p align="center"><img width="327" alt="msp_pic2" src="https://user-images.githubusercontent.com/22480469/35188017-ed2d5458-fde2-11e7-956b-77ccc12c8fa7.PNG"></p>
 


## 3. Driverlib Installation

You will be greeted by the below screen, whose title is "Getting started". On this screen, choose "Resource Explorer" with the compass icon. 

<p align="center"><img width="868" alt="msp_pic3" src="https://user-images.githubusercontent.com/22777391/44811176-f303d880-aba1-11e8-8b3b-a64f979ff348.png"></p>
 
Resource explorer allows you to access the latest software, documentation, tools and other resources. It may take a few seconds to load. In the middle column, click on Software -> Simplelink MSP432P4 SDK v2.20.00.12.

![](https://user-images.githubusercontent.com/22777391/44811111-c18b0d00-aba1-11e8-941e-3510f4a0840c.png)

• On the right hand side of the window, scroll down and click on the	<img width="24" alt="msp432_img10" src="https://user-images.githubusercontent.com/22480469/35188067-eee4fdd6-fde3-11e7-946c-e7f4cc890024.PNG">        icon to download and install the SimpleLink MSP432P4 SDK kit.

## 4.	Academic Kit Installation

•	Click on SimpleLink Academy – v2.20.01.04  under Software drop-down.


<p align="center"><img width="280" alt="msp_pic11" src="https://user-images.githubusercontent.com/22480469/35188080-4864adc0-fde4-11e7-9cd9-c2c8c2e97c6d.PNG"></p>

•	Again, as before, on the right hand side of the window, scroll down and click on the	<img width="24" alt="msp432_img10" src="https://user-images.githubusercontent.com/22480469/35188067-eee4fdd6-fde3-11e7-946c-e7f4cc890024.PNG">        icon to download the SimpleLink Academy package.

 

## 5.  Prepare your first project

* You will test the installation by downloading and compiling an application. We
will use the application we have discussed in Lecture 2. This application is stored on
GitHub. You will need a GitHub account before you are able to complete the download.

* Select 'View - Project Explorer' from the top-level menu. You will see a new pane
called 'Project Explorer'. Right-click in this pane and select 'Import' - 'Import' to get
access to an import wizard.

* In the import wizard, Select 'Git' and double-click 'Projects from Git'.

* The tool then asks you to select a source code location. Double-click on the entry
'Clone URI' to get access to a Git Repository Window.

* Fill it out as follows. In 'URI', type 'https://github.com/vt-ece2534-s18/msp432-impatient-led'. 
You will notice that this automatically fills out several other elds.

* To download from GitHub, you also need to enter your GitHub account information.
Add your GitHub username and your GitHub password. Select the option 'Store in
Secure Store' so that you will have to enter your password only once. Click Next.

* The wizard then asks you to select the 'branch' you would like to download. Select
the single available 'master' branch.

* The wizard nally picks a location on your hard disk to download into. By default, it
will use a 'git' subdirectory on your Windows Home Directory. That choice is OK.

* The wizard then asks you how to import the project. You can follow the default option,
'Import existing Eclipse projects'.

* In the last window, select 'finish' while ensuring that a project 'msp4320-impatient-led'
is selected for installation.

* When the download process completes, you will notice that your Project Explorer has
now its rst project, msp432p4-impatient-led'. Great. You just created your rst CCS
project.

* You will now test the CCS installation by compiling this project. Click on the project
name (msp432p4-impatient-led), and next click on the hammer.

* When the compilation finishes, the 'console' will show several compilation commands.
The last few lines should read 'Finished building target: msp432p4-impatient-led.out'
and 'Build finished'. That indicates everything was installed correctly. You are now
ready to program the MSP432P4!

## 6. Program the chip
* Click on the "bug" icon on top of the CCS menu to start debugging the program. You might get a prompt that you need to update the firmware. Press OK and let it update. You will see that CCS switches from "programming mode" to "debugging mode" and the icons and menu options change. 
* Click on the green triangle icon, "play", to start debugging the program. You should see some activity on your board. This guide is not spoiling what you will see here!
* Click on the red square icon, "stop", to stop debugging the program and go back to the programming mode. The processor continues to run the code even after you stop debugging.

