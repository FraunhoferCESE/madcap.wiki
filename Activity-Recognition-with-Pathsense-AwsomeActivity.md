For MADCAP it is very important to know what its user is doing currently. There is the Google Activity Recognition (part of the Play Services), which is used widely. Nevertheless its performance is bad and it has some unresolved issues with downward compatibility for API level <22. Therefor we decided to use a solution from [pathsense.com](pathsense.com) which is advertised to be more reliable. And their project works with all our target API levels. For an pure pathsense example project see [their GitHub-Project](https://github.com/pathsense/pathsense-samples-android).

We implemented the framework in our ActivityProbe.
The Probe has a local Broadcast-Manager (all instanciated in the onEnable-Method), where three Receivers (PathsenseActivityChangeBroadcastReceiver, PathsenseActivityUpdateBroadcastReceiver and PathsenseDeviceHoldingBroadcastReceiver) are registered to.
* The PathsenseActivityChangeBroadcastReceiver receives updates, when the current Activity evaluated by the framework changes (e.g. on foot -> still)
* PathsenseActivityUpdateBroadcastReceiver receives updates periodically
* PathsenseDeviceHoldingBroadcastReceiver is independent from the others above and only receives information if the user is holding his phone vertically (e.g. in front of the head) or vertically (e.g. laying on the desk).

![UML - Activity Probe](https://raw.githubusercontent.com/FraunhoferCESE/madcap/PathSenseActivityProbe/uml/ActivityProbe.bmp)

They are started with
`mApi.requestActivityChanges(PathsenseActivityChangeBroadcastReceiver.class);
        mApi.requestActivityUpdates(PathsenseActivityUpdateBroadcastReceiver.class);
        mApi.requestDeviceHolding(PathsenseDeviceHoldingBroadcastReceiver.class);`
in the `onEnable`-Method

**In the actual version the activity recognition is done with the Google Awareness API and not with Pathesense anymore**
