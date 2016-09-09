## Dev environment setup

### Git and GitHub 
1. Download and install [Git for Windows](https://git-scm.com/download/win). Select the option “Use Git from Git Bash only” on the second screen. Leave other settings to default.
1. Create a GitHub account if you do not already have one. Send your username to Lucas.
1. [Create an SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) for Fraunhofer work. 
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
  * Tools/Android SDK Build-tools 23.0.3
  * Android 6.0 (API 23)/Documentation for Android SDK
  * Android 6.0 (API 23)/SDK Platform
  * Android 6.0 (API 23)/Google APIs Intel x86 Atom System Image
  * Android 6.0 (API 23)/Google APIs
  * Android 6.0 (API 23)/Sources for Android SDK
  * Extras/Android Support Repository
  * Extras/Android Support Library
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

### Eclipse including the Google App Engine Plugin
1. install Eclipse on your computer
1. Open Eclipse
1. Go to Help>Install New Software...
1. Copy https://dl.google.com/eclipse/plugin/4.6 into the field right of the label "Work with:"
1. Check the checkboxes besides of "Google App Engine Tools for Android", "Google Plugin for Eclipse 4.4/4.5/4.6", "Google App Engine Java SDK" and "Google Web Toolkit SDK". Click next, accept the terms of usage and continue to install the plugins.
1. Include the Objectify 5 library into Eclipse. A download mirror and dependencies for Gradle, maven and other bulid-tools can be found at https://www.versioneye.com/java/com.googlecode.objectify:objectify/5.0.1

### Checking out the MADCAP project
1. Start Android Studio -> "Check out project from Version Control" -> "GitHub" -> Select the MADCAP project
1. Follow the prompts to open the project. Android Studio may take some time to compile and build the project the first time.
1. Android Studio may issue a warning about MADCAP not being under VCS. Click the "Add Root" button.
1. "Open an existing Android Studio project". Navigate to the cloned git repo on your computer and select.