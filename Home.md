Welcome to the Web-Automation-OS-Parallel-And-Cross-Browser-Testing-Selenium wiki!

SETUP TEST AUTOMATION FRAMEWORK ON A SYSTEM
* 1. Prerequisites	2
* 1. Background	2
* 1. Visual studio 2015	2
* 1. Java JDK 1.8	2
* 1. Selenium standalone server	2
* 1. Selenium C# binary	2
* 1. Chrome driver, Firefox driver, Edge driver	2
* 1. Installations	2
* 1. Java SDK	2
* 1. Visual Studio 2015	2
* 1. Setup	2
* 1. Download the zip file	2
* 1. Running the test	2
* 1. How to run the test framework	2
* 1. Download the zip file	2
* 1. Make sure java is installed on the system	2
* 1. Make sure JAVA_HOME java path is set in the system’s environment variables	2
* 1. Make sure visual studio 2015 is installed on the system.	2

* 1. Features
* 1. Multi-platform testing
* 1. Positive and negative testing
* 1. Cross browser testing
* 1. Parallel testing

Prerequisites 
Background
This test framework is designed to run test cases at parallel cross-platform, multi-platform, cross-browser using Selenium C# binding and selenium Grid. It employs hub-node relationship between serving and slaving servers. This means, a test script written with this framework can run at parallel across different OS (Linux, Windows, Mac ) and browsers (Firefox, Opera, Chrome, UC Browser, Edge, IE, etc.) simultaneously. Inclusively is auto running of both negative and positive tests. The best fit slogan for it is “Write once, run everywhere”. 

Visual Studio
This project runs in Visual Studio 2015. Though it ts not being tested to see if it is backward compatible with earlier versions of visual studio like vs-2012, vs-2010 , etc. but forward compatible is undoubtedly possible, so it can run within vs-2017. As visual studio installation process is beyond the scope of this documentation, please go to https://microsoft.com/visual-studio for a thorough process of installing Visual studio. 

Java JDK
Get java JDK 1.8 and install. Please follow the well documented process of installing Java JDK at https://oracle.com/jdk. Make sure JAVA_HOME is set in the environment variable of the computer / system used. This is assumed it is a Windows environment, so follow this tutorial for a concise java JDK setup on the system - http://setup-javahome/ 

Selenium standalone server
Download from https://seleniumhq/downloads and extract to a place on the system. 

Selenium C# binding
Download from https://seleniumhq/downloads and extract to a place on the system. 

Chrome driver, Firefox driver, Edge driver
Download from https://seleniumhq/downloads and extract to a place on the system. After downloading, extract (if applicable) to a directly and set the path for each browser binary on the environment variable of the system.

Download the Zip file - test-framework.zip 
Download and extract the zip file. Move this MyvsmsAutomationProject into visual studio project directory and start the MyvsmsAutomationProject .sln. 
Build it within visual studio by right clicking project solution and click build. 
























Copy the SeleniumDesktop folder to C:/ directory and start the hub by double clicking the SeleniumHub.bat file. The following should be displayed on the command prompt.

















Double click the SeleniumNode.bat and it should display the following:

PROJECT STRUCTURE AND DEFINITIONS
























The BASE directory holds all methods and the Selenium DRIVER as it is singleton pattern that is implemented. 
The CONSTANTS directory holds all data repository, keywords, static and dynamic contents.
The LIBRARIES directory holds all libraries used in the project.
The REPORTS directory holds all reports.
The REUSABLE directory holds classes, interfaces that are used and to be reused by the page.
The RUNNER directory hold all execution entry for the app.
The SETTINGS directory holds all raw data used within the project.
The SUITS directory holds all scenarios in the project. 
The UTILS directory holds all utility files like assertions, wait methods, etc.