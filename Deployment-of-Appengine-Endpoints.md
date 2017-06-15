In the Android Studio project there is a module called `backend` which we use to implement a Google Appengine endpoint (located in `api.ProbeDataSetEndpoint`). We have different projects for development and alpha/beta/live versions in the Google Cloud console. For development, we deploy in Android Studio to the `Madcap-dev1` project. Then when we are ready to take it to the live version we deploy the same `backend` module to the `Madcap-14xxxx` project.

1. Select the appropriate Build Variant -- `debug` for development and test, `release` when deploying to users
1. Comment/uncomment the appropriate lines in the `Constants.java` file in the `backend` module.
1. Select `Build -> Deploy Module to App Engine`
   1. Note that you probably will always use "Version 1" on the app engine. Changing the version number should only be done if there are significant changes to API itself. See https://cloud.google.com/appengine/docs/admin-api/deploying-apps for more information.

More information may be found here: https://cloud.google.com/tools/android-studio/app_engine/run_test_deploy


