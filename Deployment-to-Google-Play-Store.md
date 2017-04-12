This page outlines the steps for deploying a new version of MADCAP to the Google Play Store. For more detailed reference see also [the official Android Documentation](https://developer.android.com/studio/publish/index.html).

## Preparation

### Package name
The package name of MADCAP is `org.fraunhofer.cese.madcap`. This is unique to identify our app. We will not be able to deploy updates through the Google Play Store if the package name or signing keys change.


### Get signing keys
Android OS requires a certificate for each installed application which is owned by the developer. A guide is [here](https://developer.android.com/studio/publish/app-signing.html). The production key is held by @llayman.


### EULA
Update the EULA if terms have changed.

### App Icon
We have a MADCAP icon. However devices are always getting higher resolutions, so we have to look if there is a new optimization to a new resolution available.

## Configuration for Release
### Configure for Production Backend
Go to the `EndpointApiBuilder` and change the string endpointUrl to https://madcap-142815.appspot.com/_ah/api/ . This is the URL for the Production App Engine instance.

### Deploy Endpoint to the production app Engine
In Android Studio go to go to Build > Deploy module to App Engine and select `madcap-142815` in section "deploy to". Now the App Engine module gets deployed to the production version.


### Logging and Debugging
This should not be available in a app release.
* Remove all Log methods from the app
* Remove all Debug tracing calls that you added to your code, such as `startMethodTracing()` and `stopMethodTracing()` method calls.
**An easy method for disabling all logs is by configuring our MadcapLogger. ONLY use that for development. (see related documentation)**

### Code Clean Up
Before deploying to the Google Play Store make sure to remove everything unnecessary and do all the inspections to make the Code better.

### Manifest Clean Up and Gradle
* Remove not needed uses-permission-tags
* Look for possible updates on Gradle (min-sdk, target-sdk etc.)

## Building the App for Release
Change the Build Variant to `release` for the `app` module. 
We will build MADCAP in Android Studio. A guide how to build an App can be found [here](https://developer.android.com/studio/run/index.html).

## Testing
Google provides possibilities for Beta-Releases. We should use them before we deploy the App directly to the App Store.

## Publishing
The publishing of the app happens through the [Google Play Developer Console](play.google.com/apps/publish). 
You need to set up a publisher account (if you have not done yet) and pay a fee of $25.