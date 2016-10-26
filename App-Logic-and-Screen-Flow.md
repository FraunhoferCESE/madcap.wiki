![Flow](https://github.com/FraunhoferCESE/madcap/blob/master/uml/MainFlow.png)

The application logic makes a difference between the Control App (UI) and a chain of services (non UI)
If the app is already installed and our InBootCompleteBoradcastReceiver receives the ON_BOOT_COMPLETE broadcast it starts the OnBootService which then starts the LoginService.
When the user opens the App by tapping on the little icon the first thing he sees is the WelcomeActivity. This activity does nothing except starting the LoginServices with an extra intent "show main" which signalizes that after the login is done it should show the MainActivity anyway, nevermind if silentLogin is successful or failed. If the user is already logged in it proceeds to MainActivity directly.
The LoginService tries to perform MadcapAuthmanagers silent login to login with cached credentials to the Users Google Account. If this not succeeds the LoginActivity gets shown, where the user has to sign in and gets redirected to the MainActivity afterwards. 
If the silent login was successfull the App checks for the "show main" flag. If it is there the DataCollectionService will be started (if the user didn't turn of data collection before) and the MainActivity gets shown. Otherwise only the DataCollectionService gets started if the before mentioned preference requirements are fulfilled. 
