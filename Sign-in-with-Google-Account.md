To ensure identification (but anonymous) of the current user we decided to apply Google Sign In to MADCAP. 
The basic structure: MadcapAuthManager manages the set up of Google Sign In. It binds one class which is an implementation of the MadcapAuthEventHandler Interface at one time serving as a callback class. The callback class is typically an Activity or (later in the project maybe) a service.

![UML](https://github.com/FraunhoferCESE/madcap/blob/GoogleLogin/uml/SignIn.jpg)

