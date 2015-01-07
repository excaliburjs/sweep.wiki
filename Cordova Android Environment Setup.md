This guide is  but when will guide you through setting up your environment to be able to build, run, and debug cordova/crosswalk applications to your own android device. It assumes you're running windows 8, so I apologize in advance to anyone not doing that. You can update this wiki with anywhere that you had to deviate from Win8 specific directions if necessary.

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

In your console, enter:

    >android

In the dialog, check the box for android 4.4.2 (API 19). This is is required for crosswalk/cordova to build android applications properly. You may also check the boxes for any additional platforms that you think you may want to target. Click Install.

Once that's done, plug your android device into your PC via USB.
 
Right click Win8 start button -> Device Manager -> Other Devices -> Right-click your device -> Update Driver Software.

If you got lucky and your driver installation let you choose the install location (or if it otherwise told you where it would be installed), go ahead and browse for it if you'd like. If you're like me, then your installer neither let you choose nor told you the install location. In this case, click to search automatically and select the C drive. The scan may take a bit but your driver should be found and you should be able to finish.

Next, enable developer options on your phone. On newer android devices, the developer options menu is hidden and is enabled by navigating to Settings > About Phone and then tapping "Build Number" seven times (yes, really). Once enabled, you can access developer options by going to Settings > Developer Options. Check the "USB debugging" box here.

Back at your console, execute:

    >adb devices

A prompt should appear on your device to allow USB debugging for the computer you connected to. Accept it.

Navigate to chrome://inspect in Chrome. If everything worked correctly, your device and a list of any open chrome tabs or webviews that you have should appear in this window and should be fully debuggable as they are with the F12 developer tools on desktop.

---

##3. Install Cordova and Build/Run your App

Back in the console again, execute:

    >npm install -g cordova@3.5

It is important to specify version 3.5 because this is the latest version of cordova that crosswalk supports.

The source of the app is under the root/www folder. During development, make changes to files in here as normal but *do not* change any files under the /platforms or /plugins directories. Once you'd like to build your changes to the platforms you have included in your cordova app, execute:

    >cd path/to/your/proj/root
    >cordova build

If for some reason you'd only like to build to a specific platfrom while leaving others un-updated you can accomplish this with:

    >cordova build android
    >cordova build wp8
    >cordova build windows8

With your project root as your active directory in the console and your device connected to your PC via usb, you can install (or reinstall) the app and launch it on android/windows8 (assuming you have .NET framework) by executing:

    >cordova run android
    >cordova run windows8

In android, the app will be a webview that you can debug via chrome://inspect. To make a non-debuggable release version run:

    >cordova build --release

