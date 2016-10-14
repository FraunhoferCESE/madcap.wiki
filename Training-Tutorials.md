# Android App Development

* Udacity Android App Development (if you have some expertise in Java) : https://classroom.udacity.com/courses/ud853
* In dept knowledge directly from Google: https://developer.android.com/training/index.html
* Unit testing: https://developer.android.com/training/testing/unit-testing/index.html
* Using Dagger for dependency injection: http://google.github.io/dagger/users-guide.html
and https://code.tutsplus.com/tutorials/dependency-injection-with-dagger-2-on-android--cms-23345
* Using Acra with Cloudant: https://www.toptal.com/android/automated-android-crash-reports-with-acra-and-cloudant

# Backend Development

Node.js and AngularJS require knowledge about the basics of JavaScript.
A good JavaScript tutorial can be found here: https://www.youtube.com/watch?v=fju9ii8YsGs

* Node.js Tutorial: https://www.youtube.com/watch?v=xDCKcNBFsuI&index=1&list=PLGLfVvz_LVvSpxyVx5XcprEgvhJ1BzruD


Accessing the Google App Engine with a web-app:

The best way so far to learn this is the manual provided by Google at https://cloud.google.com/appengine/docs/java/webtoolsplatform

IMPORTANT: The Java Eclipse Web Tool Platform (WTP) plugin has to be installed in Eclipse to create dynamic web-apps 

This project uses the Objectify library to access the data on the Google Cloud storage. The documentaion for Objectify 5 can be found at https://github.com/objectify/objectify/wiki

# Analysis User Interface

* Title Link

# Emulating the AppEngine
1. Identify your computer's network IP address, e.g., using ipconfig from the command line
2. Make sure your computer's firewall is open to port 8080
3. Open the class app/src/main/java/org.fraunhofer.cese.funf_sensor.MyModule. Replace the IP in provideProbeDataSetApi() with your computer's IP
4. Open the Terminal window in Android Studio, type 'gradlew backend:appengineRun'. The appengine emulator should start.
5. Make sure that your device has a wifi connection to the same network the dev computer is on
6. Run the app in debug mode. The Android Monitor tab should show attempts to upload data to the appengine emulator, and the Terminal tab should show the processing of the upload results in the emulator

# Certificates and signing
* https://developers.google.com/android/guides/client-auth
* https://developer.android.com/tools/publishing/app-signing.html
* https://www.jetbrains.com/idea/help/generating-an-apk-in-the-debug-mode.html



# Key security
* https://www.thoughtworks.com/insights/blog/signing-open-source-android-apps-without-disclosing-passwords
* http://www.rainbowbreeze.it/environmental-variables-api-key-and-secret-buildconfig-and-android-studio/
* http://stackoverflow.com/questions/14570989/best-practice-for-storing-private-api-keys-in-android
* https://rammic.github.io/2015/07/28/hiding-secrets-in-android-apps/
* http://www.androidauthority.com/how-to-hide-your-api-key-in-android-600583/

# Adding sign-in
* https://developers.google.com/identity/sign-in/android/start-integrating