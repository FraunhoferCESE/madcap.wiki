In the Android Studio project there is a module called `backend` which we use to implement a Google Appengine endpoint (located in `api.ProbeDataSetEndpoint`). We have different projects for development and alpha/beta/live versions in the Google Cloud console. For development, we deploy in Android Studio to the `Madcap-dev1` project. Then when we are ready to take it to the live version we deploy the same `backend` module to the `Madcap-14xxxx` project.

1. Select the appropriate Build Variant -- `debug` for development and test, `release` when deploying to users
1. Select `Build -> Deploy Module to App Engine`


