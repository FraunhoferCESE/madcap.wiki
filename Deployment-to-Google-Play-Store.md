This page outlines the steps for deploying a new version of MADCAP to the Google Play Store. For more detailed reference see also [the official Android Documentation](https://developer.android.com/studio/publish/index.html).

# Preparation

### Package name
The package name of MADCAP is `org.fraunhofer.cese.madcap`. This is unique to identify our app. We will not be able to deploy updates through the Google Play Store if the package name or signing keys change.


### Get signing keys
Android OS requires a certificate for each installed application which is owned by the developer. A guide is [here](https://developer.android.com/studio/publish/app-signing.html). The production key is held by @llayman.

### EULA
Update the EULA if terms have changed.

### App Icon
We have a MADCAP icon. However devices are always getting higher resolutions, so we have to look if there is a new optimization to a new resolution available.

# Configuration for Release

### Change backend configuration
- Comment/uncomment the appropriate values in the `Constants.java` file in the `backend` module.
- If you have changed the backend code (other than the Constants.java file), redploy the backend module to the Google App Engine by following the instructions [here](https://github.com/FraunhoferCESE/madcap/wiki/Deployment-of-Appengine-Endpoints). 

### Logging and Debugging
Always use the `Timber` library to perform logging in MADCAP -- never `System.out`, `System.err`, or the built-in Android logger. Examples of using Timber may be found in the code base.

By default, a release build will ignore Timber log statements at the `VERBOSE`, `DEBUG`, and `INFO` levels. Timber log statements at the `WARN` and `ERROR` levels are reported via Firebase crash reporting.

### Code Clean Up
Before deploying to the Google Play Store make sure to remove everything unnecessary and do all the inspections to make the Code better.

### Manifest Clean Up and Gradle
* Remove not needed uses-permission-tags
* Look for possible updates on Gradle (min-sdk, target-sdk etc.)

## Building the App for Release
Change the Build Variant to `release` for the `app` module. 
We will build MADCAP in Android Studio. A guide how to build an App can be found [here](https://developer.android.com/studio/run/index.html).

## Change version name and build number
* Manually increment the build number in `app\version.properties`
* Manually change the `versionName` in `app\build.gradle`

## Publishing
The publishing of the app happens through the [Google Play Developer Console](https://play.google.com/apps/publish). 

## Create a new release tag within GitHub
MADCAP releases are created off the `master` [branch and archived](https://github.com/FraunhoferCESE/madcap/releases). For instructions, see GitHub's [Creating Releases](https://help.github.com/articles/creating-releases/) documentation.