This guide is still being writting, but when completed will guide you through setting up your environment to be able to build, run, and debug cordova applications to your own android device.

## Required Installations

Download and run the installers for all of the below. For everything except the usb drivers, it's important to take note of the install directories -- you'll need to refer to them later. You might consider renaming the install directories to something shorter if they include a long version number or something.

+ [Node.js](http://nodejs.org/)
+ [Python 2.7.X](https://www.python.org/downloads/)
+ [Apache Ant (no installer, just download and extract the .zip)](http://ant.apache.org/bindownload.cgi)
+ [Oracle JDK (most likely you want Windows x86)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
+ [Android SDK](https://developer.android.com/sdk/installing/index.html)
+ [Windows USB Drivers for your Android device](http://www.teamandroid.com/download-android-usb-drivers/)

---

### 1. Set up environment variables

Right-click Win8 start button -> System -> Advanced System Settings -> Environment Variables

Add the following to "user variables":
+ ANDROID_HOME : path to android SDK (NOT studio if you chose to install that) root folder
+ ANT_HOME : path to root folder of ant
+ JAVA_HOME : path to root folder of jdk

Add the following to the end of the PATH variable (do NOT include any spaces and do NOT remove any text your machine may already have in the value for this variable):

    ;[path to python root]/python.exe];[path to ant root]/bin;[path to JDK root];[path to android SDK root]/tools;[path to android SDK root]/platform-tools

Check to ensure that the folder C:\Users\[username]\AppData\Roaming\npm exists and is part of your PATH (the folder may be hidden so enter it directly into the windows explorer bar to check). If it doesn't exist npm (node) was not installed correctly. Add it to your PATH if it is missing.

"Okay" through the dialogs, then open command prompt and test your environment by entering:

    >npm version
    >java -version
    >ant -version
    >python --version
    >adb version 

If the system displays version info for each of these commands without any errors, your environment is configured correctly.

---

### 2. Install Android Drivers and SDK Targets 

