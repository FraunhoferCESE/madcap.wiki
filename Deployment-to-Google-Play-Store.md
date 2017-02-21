Once a new version of Madcap is ready for deployment we need to perform a few steps to bring it to the Google Play Store. Since he steps in this process are non trivial we document it here. For more detailed reference see also [the official Android Documentation](https://developer.android.com/studio/publish/index.html).

## Preparation

### Get Sign in Keys
Android OS requires a certificate for each installed application which is owned by the developer.
A guide is [here](https://developer.android.com/studio/publish/app-signing.html).


### EULA
We need an End-user License Agreement a lawyer will help us with. With every new release, we need to make sure that we have nothing left uncovered since new legal issues might come up during the development process.

### App Icon
We have a fancy Madcap icon. However devices are getting always higher resolution these days so we have to look if there is a new optimization to a new resolution available.

## Configuration for Release
### Configure for Production Backend
Go to the `EndpointApiBuilder` and change the string endpointUrl to https://madcap-142815.appspot.com/_ah/api/ . This is the URL for the Production App Engine instance.

### Deploy Endpoint to the production app Engine
Since we are working on a dev version of MADCAP we need to deploy the version to the production instance of the App Engine. Therefore in Android Studio go to go to Buil > Deploy module to App Engine and select `madcap-142815` in section "deploy to". Now the App Engine module gets deployed to the production version.

### Package name
The package name of Madcap is org.fraunhofer.cese.madcap. This is unique to identify our app. Note that every change to this will cause trouble making Android OS recognizing the app as a different app. Be aware of this.

### Logging and Debugging
This should not be available in a app release.
* Remove all Log methods from the app
* set `android:debuggable` to false in the manifest file
* Remove all Debug tracing calls that you added to your code, such as `startMethodTracing()` and `stopMethodTracing()` method calls.
**An easy method for disabling all logs is by configuring our MadcapLogger. ONLY use that for development. (see related documentation)**

### Code Clean Up
Before deploying to the Google Play Store make sure to remove everything unnecessary and do all the inspections to make the Code better.

### Manifest Clean Up and Gradle
* Remove not needed uses-permission-tags
* Look for possible updates on Gradle (min-sdk, target-sdk etc.)

## Building the App for Release
We will build Madcap in Android Studio. A guide how to build an App can be found [here](https://developer.android.com/studio/run/index.html).

## Testing
Google provides possibilities for Beta-Releases. We should use them before we deploy the App directly to the App Store.

##Publishing
The publishing of the app happens through the [Google Play Developer Console](play.google.com/apps/publish). 
You need to set up a publisher account (if you have not done yet) and pay a fee of $25.