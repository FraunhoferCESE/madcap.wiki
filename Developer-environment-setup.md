## Dev environment setup

### Git and GitHub 
1. Download and install [Git for Windows](https://git-scm.com/download/win). Select the option “Use Git from Git Bash only” on the second screen. Leave other settings to default.
1. Create a GitHub account if you do not already have one. Send your username to Lucas.
1. [Create an SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) for Fraunhofer work. Execute all steps on the GitHub site.
1. Run the Git Bash program. It uses Linux bash syntax. It will open in your home folder (C:\users\<YOUR_ID). 
    1. Make a directory to hold your Git repositories – ‘mkdir git’
    1. ‘exit’ Git Bash
1. Create a file named '.bashrc' (the . is important!) in your home directory with the following lines:

```bash
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
cd Git
```

### Android Studio
1. Download [Java JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
1. Download [Android Studio](https://developer.android.com/studio/index.html)
1. Open Android Studio -> Configure -> SDK Manager. Click the link at the bottom that says "Launch Standalone SDK Manager." 
1. Leave the SDK manager running, but close Android Studio.
1. In SDK Manager, make sure the following are installed:
  * Tools/Android SDK Tools (latest version)
  * Tools/Android SDK Platform-tools (latest version)
  * Tools/Android SDK Build-tools 25.0.2, 24.0.2, 23.0.1, 22.0.1, 21.1.2
  * Android 7.1.1 (API 25)/SDK Platform
  * Android 7.0 (API 24)/SDK Platform
  * Android 6.0 (API 23)/Documentation for Android SDK
  * Android 6.0 (API 23)/SDK Platform
  * Android 6.0 (API 23)/Google APIs Intel x86 Atom System Image
  * Android 6.0 (API 23)/Google APIs
  * Android 6.0 (API 23)/Sources for Android SDK
  * Android 5.1.1 (API 22)/SDK Platform
  * Android 5.0.1 (API 21)/SDK Platform
  * Android 4.4.2 (API 19)/SDK Platform
  * Extras/Android Support Repository
  * Extras/Android Support Library
  * Extras/Google Play Services
  * Extras/Google Repository
  * Extras/Google USB Driver
  * Extras/Intel x86 Emulator Accelerator (HAXM installer)
1. Set up environment variables in Windows 10:
  1. Windows key -> "Edit environment variables for your account"
  1. New -> Variable name: ANDROID_HOME -> Variable value: <path to ANDROID SDK>
     * You can find the ANDROID SDK path by opening Android Studio -> Configure -> SDK Manager – there will be a text box at the top labeled Android SDK location.
  1. If PATH variable exists: 
     * Select PATH and Edit...  Add `;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools` to the end.
     * Else, create new PATH variable with `%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools`
  1. Close Android Studio if open  

### Checking out the MADCAP project
1. Start Android Studio -> "Check out project from Version Control" -> "GitHub" -> Select the MADCAP project
1. Follow the prompts to open the project. Android Studio may take some time to compile and build the project the first time.
1. When you get an error saying, that debug.properties does not exist, go in the Windows browser to the MADCAP repository and create two copies `debug.properties.sample` and rename them to `debug.properties` and `release.properties`.
1. Android Studio may issue a warning about MADCAP not being under VCS. Click the "Add Root" button.
1. "Open an existing Android Studio project". Navigate to the cloned git repo on your computer and select.

### Configuring project properties and building for the first time
1. Switch to the Project View by clicking the dropdown above the file tree in Android Studio
1. Follow the instructions [here](https://git.fc-md.umd.edu/mobile-device-security/madcap-collateral/wikis/android-confidential) the correctly configure the private (i.e., not on GitHub) files that MADCAP needs to build. If the link does not work, contact a supervisor and ask him for the following files, then add them to the specified location. Remember that these files are private for a reason and should not be added to github. Before adding those files to the project, check if they are already there.
    1. debug.properties - placed in the madcap root directory
    1. release.properties - placed in the madcap root directory (release and debug.properties have the same exactly the same keys in them)
    1. madcap-debug.jks - placed in the madcap root directory, and then debug and release.properties must have relative path to the madcap-debug.jks (they are both in the root, so just add the name of the file as path) in the Keystore variable.
    1. Constants.java - placed in madcap\backend\src\main\java\org\fraunhofer\cese\madcap\backend
    1. google-services.json - placed in madcap\app
    1. privatevalues.xml - placed in madcap\app\src\main\res\values
1. Click the Run button in Android Studio (green arrow). In the popup, you may either:
    1. Select a connected phone, like one of our NExus 5x test phones
    1. select Create New Emulator. Select a phone (e.g., Nexus 5x). On the next page, select an API Level (e.g., Lollipop, 22). It may take some time to download and start the emulator.
1. If the error "Error:(338, 5) error: method does not override or implement a method from a supertype" comes up, go to the file "madcap\app\build.gradle" and look for the line "compile 'com.google.api-client:google-api-client-android:**1.23.0**'" and make sure that the version number is **1.23.0** if it is 1.22.0 make sure to fix it and try to run the program again.
1. Android Studio build MADCAP and install it on the device or emulator. MADCAP should open automatically and start collecting data.