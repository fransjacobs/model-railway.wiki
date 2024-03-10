# Installing JCS

JCS is releases in 4 formats:
* a Mac OS App
* a Windows App
* a Linux App
* a Runnable jar file which contains all dependencies

# Prerequisites
An installed Java Run Time executable.
JCS is developed using the Temurin Open Jdk
Some [screenshots](https://github.com/fransjacobs/model-railway/wiki/Installing-a-JRE) of the installation are shown [here:]( https://github.com/fransjacobs/model-railway/wiki/Installing-a-JRE).

***
# Preparing JCS for the first Run

Before you can use JCS a few settings have to be configured. One of the first thing JCS does is creating a database for all its internal settings. This database is created on the first run when JCS does not see any database file.
The default file location is **always** $HOME\jcs (or C:\Users\<username> in windows) The Java system variable _**user.home**_ is used to locate this directory.

Download the released binary file for your OS (Available for Windows, Mac and Linux and as universal runnable jar file).
Unzip this file in a directory of your choice (I would use the home directory).
The structure should look like this:

![unzipped-windows-folder](https://github.com/fransjacobs/model-railway/assets/41232225/5269f5e5-fc76-4d60-97db-13805b6453df)

## First run
Start the executable jcs (or jcs.exe in Windows).
On startup s splash screen is shown.
In the bottom of the splash screen some progress information is displayed

![jcs-first-start](https://github.com/fransjacobs/model-railway/assets/41232225/b5c9ad3f-6cda-4b74-aa3c-15fa777b42e9)

JCS will ,by default, try to connect to a Marklin Central Station. Don't worry if you do not have one, once JCS has started you can change this. In Windows you will get a security warning, like so:

![jcs-install-Windows-beveiligingsmelding](https://github.com/fransjacobs/model-railway/assets/41232225/b02c2c8f-59d9-4098-b171-0161f8ec856a)
Allow the use of the network.

## Prepare for use with [DCC-EX](https://dcc-ex.com/)
When JCS is Started for the first time some file for the internal database are created in the $HOME\jcs directory like so:

JCS should now be showing the Main screen
 
![jcs-first-start-main](https://github.com/fransjacobs/model-railway/assets/41232225/6225e628-6b43-4621-8f93-37c0983b9ba1)

To configure [DCC-EX](https://dcc-ex.com/) click on the cog wheel in the tool bar

In the top a Combo box with Command Stations is shown.
Currently supported are:
* Marklin CS 2/3
* DCC-EX
* HSI S88

Choose the DCC-EX thick the Enable and Default check boxes

![switch-to-dcc-ex-1](https://github.com/fransjacobs/model-railway/assets/41232225/15c624fc-9930-459d-a63b-0ec149c7727a)

Select the connection type, Serial or Network. When you choose Network fill in the IP Address.
When you choose Serial, connect the DCC-EX with the USB port and click on the refresh button.

![jcs-dcc-ex-serial](https://github.com/fransjacobs/model-railway/assets/41232225/d7c7d223-3dc5-4939-b916-2e59ad98e142)

The List of serial ports is refreshed, choose the port which is connected with your DCC-EX Command Station.

## Feedback Interface
JCS currently does not yet support native DCC-EX feedback. Hence you need an extra feedback interface. For this the HSI-S88 is supported.
In the Command Station Combo box select the HSI-S88. Thick the Enable Checkbox. Notice: **NOT the Default**!

![jcs-hsi-serial](https://github.com/fransjacobs/model-railway/assets/41232225/35a33624-ae08-421c-96de-4381963ae63d)

Connect you HSI interface and refresh the serial ports. Choose the serial port the HSI is connected to.




