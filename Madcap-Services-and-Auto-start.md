MADCAP wants to be kept always on, so we need to make sure that the app starts on system boot.

Therefore we introduce the following structure.

![ServicesStructure](https://github.com/FraunhoferCESE/madcap/blob/master/uml/ServiceStrucutre2.png)

See from left to right.

The second version as shown here simplifies the initial version.
We have basically two entry points as the figure shows: the app is started after the phone is booted or the app is started after its installation by opening up the control app.

When the app is initially started the welcome activity gets shown and tries to invoke the AuthenticationProvider to silently sign in. If this fails (usually this should only happen when the user starts MADCAP for the first time) MADCAP redirect to the Sign In Activity. If the silent sign-in is successful the DataCollectionService gets started and the Main Activity gets shown. 

Starting from the on boot event the OnBootService this to sign in silently as well. If this fails the user gets a notification which tells him to sign in manually because the silent sign-in failed. When the taps on this notification, also the SignInActivity gets shown.

In the SignInActivity itself, the user gets prompted to pick an account to sign in or add a new account. After the sign-in via the interactiveSignIn method is successful the DataCollectionService gets started and the MainActivity gets shown.

Like in the first version in the normal case the user has to sign-in once and all other times the silent sign-in works and the user gets never shown anything else. Ideally, he does not even recognize that MADCAP does something in the background. All sign-in related method are encapsulated in the AuthentificationProvider which is now the refactored MadcapAuthManager.