MADCAP wants to be kept always on, so we need to make sure that the app starts on system boot.

Therefore we introduce the following structure.

![ServicesStructure](https://github.com/FraunhoferCESE/madcap/blob/newAutostartService/uml/ServicesStrucutre2.png)

See from left to right.

1. The OnBootService is being called, every time, when the Device starts. The OnBootService-Class is for handling ON_BOOT_COMPLETED Boadcast from the OnBootCompleteBroadcastManager.
2. After this the OnBootServices starts the LoginService which is interacting with the MadcapAuthManager. The MadcapAuthmanager tries to perform silent login and starts the DataCollectionService if the silent Login succeeds. If it doesn't succeed the LoginService's other callback is triggered showing a new notification for the user stating he has now to log in manually.
3. After everything succeeds the DatacollectionService will start and run continously getting data and delivering it to the App Engine.