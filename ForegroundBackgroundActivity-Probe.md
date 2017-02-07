We measure the events which are stating that a special app is now in the foreground or in the background. In the data store ForgroundBackgroundActivityEntries look like this:

Name/ID	accuracy	className	eventType	packageName	timestamp	userID

the event type is here an integer we interpret as the following:
* 1 - The app (packageName) moved at time (timestamp) to the foreground
* 2 - The app (packageName) moved at time (timestamp) to the background
* 5 - The app (packageName) has changed the device configuration
* 7 - The user (userID) interacted with app (packageName)

For API level 21+ we are generating these Probes any Information the UsageStatsManager provides us with the according time intervals.
For API level 19-20 we are only creating type 1 und 2 probes which change checks to cached app names.
