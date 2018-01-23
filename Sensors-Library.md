We moved away from MIT's funf and started creating our own library.

# Issue Handling
In every probe when it comes to an issue like no permissions granted for some reason we invoke a callback method from an interface specified in the issuehandling package.

# Detailed Information to specific probes
## Activity
### ActivityProbe
data:

* `onBicycle`: `double` - the probability that the sensed activity is riding a bike.
* `inVehicle`: `double` - the probability that the sensed activity is driving in a vehicle.
* `onFoot`: `double` - the probability that the sensed activity on foot. (Includes walking and running)
* `running`: `double` - the probability that the sensed activity is running.
* `still`: `double` - the probability that the sensed activity is standing still.
* `tilting`: `double` - the probability that the sensed activity is tilting the phone around.
* `walking`: `double` - the probability that the sensed activity is walking.
* `unknown`: `double` - the probability that the sensed activity is no known activity.


_At the actual point tilting gets never sensed. That might be a bug in the Android Activity recognition library which has been reported. Also we see that the framework report `unknown` when our test users are actually tilting the phone._

Represents user movement activity states.

This probe is **pseudo event driven** what means that we are periodically checking if we a new activity is available and only create a new probe if yes.

This probe **has** an **initial probe** being created every time when the `DataCollectionService` starts.

## Applications
### ForegroundBackgroundEventsProbe
data:

* `eventType`: `int` - the type of the event see [[ForegroundBackgroundActivity Probe]] (now in Background, now in Foreground, etc)
* `packageName`: `String` - the name of the package.
* `className`: `String` - the type of the class.
* `accuracy`: `double` - the accuracy differs between API levels because the methods how to get the events are different.

Represents the change of an app coming to the foreground or background.

This probe is **event driven** that means that every time the state changes, a new probe gets created.

This probe **has no initial probe** being created every time when the `DataCollectionService` starts.

## Audio
### HeadphoneProbe
data:

* `plugState`: `String` - either PLUGGED, UNPLUGGED or UNKNOWN.

Represents an event that a headphone was plugged or unplugged into the headphone jack.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has** an **initial probe** being created every time when the `DataCollectionService` starts.

### RingerProbe
data:

* `mode`: `String` - either NORMAL, SILENT or VIBRATE.

Represents an event that the ringer mode has changed.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has** an **initial probe** being created every time when the `DataCollectionService` starts.

### VolumeProbe
data:

* `kind`: `String` - the volume property which has changed. Can be ALARM, DTMF, MUSIC, NOTIFICATION, RING, VOICEMAIL or SYSTEM.
* `volume`: `int` - the new volume of the volume property [0-100]

Represents an event that the volume of a property changed

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

## Bluetooth
### BluetoothConnectionProbe
data:

* `state`: `String` - the state of the handled connection.Possible states are DISCONNECTED, CONNECTING, CONNECTED, DISCONNECTING and UNKNOWN.
* `foreignAddress`: `String` - the address of the connected device if available.
* `foreignName`: `String` - the name of the connected device if available.

Represents an event regarding a bluetooth connection that occured. This probe represents the state of the bluetooth connection on the device, possible states are DISCONNECTED, CONNECTING, CONNECTED, DISCONNECTING and UNKNOWN.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### BluetoothDiscoveryProbe
data:

* `state`: `String` - the state of the bluetooth discovery. Possible states are STARTED, FINISHED and UNKNOWN.

Represents an event regarding a bluetooth discovery like the device is discovering other bluetooth devices or stopped. The device is either discovering devices or finished and not looking for new devices.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### BluetoothRequestProbe
data:

* `kind`: `String` - the kind of bluetooth request. Possible discoverability states: DISCOVERABLE, ENABLE and UNKNOWN.

Represents an event that a third party app requested bluetooth capabilities from the bluetooth manager. The bluethooth device states are discoverable, enable or unknown. If the state is discoverable, then the device can be discovered by third party apps. If the state is enable, then the device can't be discovered by third party apps. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### BluetoothScanModeProbe
data:

* `state`: `String` - the state of the bluetooth adapter regarding interfaces to other devices. Might be INVISIBLE, INVISIBLE BUT CONNECTABLE, VISIBLE or UNKNOWN.

Represents an event that the bluetooth adapter changed its state regarding scannability. How other devices see our device, f.x our device might be invisible to other devices. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### BluetoothStateProbe
data:

* `state`: `String` - the state of the bluetooth adapter in general. Might be STATE_OFF, STATE_TURNING_ON, STATE_ON, STATE_TURNING_OFF or INVALID.

Represents an event that the bluetooth adapter changed its general state.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### BluetoothStaticAttributesProbe
data:

* `name`: `String` - the configured bluetooth name other devices get shown to identify the bluetooth device.
* `address`: `String` - the bluetooth adapter's address.

Represents an event that static attributes of the bluetooth manager have changed. The user can configure the name, something like "Bob's phone". 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

## Location
### LocationProbe
data:

* `accuracy`: `double` - the accuracy in meters. Accuracy is 20 means that the real position is with a confidence level of 68% within a 20 m radius to the lat long of this probe.
* `altitude`: `double` - the altitude.
* `bearing`: `double` - the bearing clockwise towards the north.
* `speed`: `double` - the movement speed in km/h.
* `extras`: `bundle` - extra information. We need this occasianally to extract for example the number of satellites or the determination of which kind of network.
* `latitude`: `double` - the latitude.
* `longitude`: `double` - the longitude.
* `origin`: `String` - the origin provider of the location probe.

Represents an event that the location of the user changed significantly.

This probe is **event driven** what means that a new probe gets created every time when a significant change is detected.

This probe **has an initial probe**.

### LocationServiceProbe
data:

* `locationServiceStatus`: `String` - the status, possible status is ON, OFF and NO_PROVIDER.

Represents an event that location service status has changed.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

## Network
### CallStateProbe
data:

* `state`: `String` - the state of the call function. IDLE, RINGING, OFFHOOK or UNKNOWN.

Represents an event that the call state changed. Idle means that the phone is not doing anything and is available for calls. Phone is off-hook when the handset is lifted off the base of a stationary phone and therefore it's not available for calls. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### CellLocationProbe
data:

* `cellType`: `String` - the type of the cell tower. CDMA, GRSM, SIP, NONE and UNKNOWN.
* `areaCode`: `String` - the area code of a CDMA tower.
* `lat`: `double` - the latitude of an GRSM tower.
* `lng`: `double` - the longitude of an GRSM tower.

Represents an event for the current location of the connected cell tower. Gets created when that changes. CDMA (Code Division Multiple Access) and GSM (Global System for Mobiles) are shorthand for the two major radio systems used in cell phones. Both acronyms tend to group together a bunch of technologies run by the same entities. The Session Initiation Protocol (SIP) is a communications protocol for signaling and controlling multimedia communication sessions in applications of Internet telephony for voice and video calls.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### CellProbe
data:

* `state`: `String` - the state of the cell provider. Possible states are CONNECTED, DISCONNECTED, CONNECTING, DISCONNECTING and UNKNOWN.

Represents an event for and change the cell providers properties.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### MSMSProbe
data:

* `action`: `String` - the action type. Possible types are: SMS_RECEIVED_TEXT_BASED, SMS_RECEIVED_DATA_BASED, CELL_BROADCAST_RECEIVED, SMS_REJECTED, MMS_RECEIVED, MMS_CONTENT_CHANGED and UNKNOWN. 
* `extra`: `String` - the additional extra information.

Represents an event related to SMS or MMS capabilities of the phone. Probe for capturing SMS and MMS events. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### NetworkProbe
data:

* `state`: `String` - the state of the network connection. 
* `info`: `String` - further information to the network connection if available. 

Represents an event related to the general networking capabilities of the device. The network is either NOT_CONNECTED or CONNECTED.


This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### NFCProbe
data:

* `state`: `String` - the state of the NFC adapter. Possible states are ENABLED, DISABLED, TURNING_ON, TURNING_OFF and UNKNOWN. 

Represents an event related to state changes of the NFC provider. Near Field Communication (NFC) is a short-range wireless connectivity standard that uses magnetic field induction to enable communication between devices when they're touched together, or brought within a few centimeters of each other.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### TelecomServiceProbe
data:

* `service`: `String` - the state of the service. STATE_IN_SERVICE, STATE_OUT_OF_SERVICE, STATE_EMERGENCY_ONLY or STATE_POWER_OFF.
* `roaming`: `String` - the roaming status. ROAMING or NO_ROAMING. 

Represents an event related to changes of the telecom provider. Representing the telecom (voice/text) service state.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

## WiFiProbe
data:

* `state`: `String` - the state of the WiFi adapter. ENABLED, DISABLED, ENABLING, DISABLING or UNKNOWN.
* `ssid`: `String` - the ssid of the WiFi adpter's currently connected network.
* `networkSecurity`: `String` - the security status (WPA, WPA2, WEB, OPEN) of the WiFi adpter's currently connected network.
* `ipAddress`: `String` - the ip address of the WiFi adapter's currently connected network.
* `networkState`: `String` - the state of the WiFi adpter's currently connected network.

Represents an change related to the WiFi capabilities of the device.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

## Power
### ChargingProbe
data:

* `charging`: `String` - the way the device is charging. Might be NONE, AC, USB, WIRELESS or UNKNOWN.

Represents an event related to changes to the charging state.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### PowerProbe
data:

* `remainingPower`: `double` - the remaining power in % [0-100].
* `voltage`: `double` - the voltage in mV.
* `temperature`: `double` - the temperature in celsisus.
* `health`: `double` - the health like encoded in https://developer.android.com/reference/android/os/BatteryManager.html.

Represents an event related to changes to the charging state.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

Encoding for certain fields in the probe can be found here: https://developer.android.com/reference/android/os/BatteryManager.html

## System
### AirplaneModeProbe
data:

* `state`: `String` - the state of the airplane mode. ON or OFF.

Represents an event related to changes to the airplane mode

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### DockStateProbe
data:

* `state`: `String` - the dock states are DOCKED, NOT_DOCKED and UNKNOWN.
* `state`: `String` - the dock kinds are CAR and DESK.

Represents an event related to changes to the docking state. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### DreamingModeProbe
data:

* `state`: `String` - the state of the dreaming mode. ON or OFF.

Represents an event related to changes to the dreaming mode. _Dreaming mode is when the screens brightness decreases due to user inactivity._

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### InputMethodProbe
data:

* `method`: `String` - the main input method. Might be the keyboard layout of the virtual keyboard or the name for an additional physical keyboard.

Represents an event related to changes to the main input method. input methods f.x keyboard english, keyboard german, voice to text.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### ScreenOffTimeoutProbe
data:

* `timeout`: `int` - the time in ms after that the screens goes automatically off.

Represents an event related to changes to the Screen of time preference

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### ScreenProbe
data:

* `state`: `String` - the state of the screen. Either ON or OFF.

Represents an event related to changes Screen or locking of the screen.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### SystemInfoProbe
data:

* `manufacturer`: `String` - the manufacturer of the phone. E.g. SAMSUNG.
* `model`: `String` - the model of the phone. E.g. Galaxy S7.
* `apiLevel`: `double` - the API level of the used Android OS version.
* `madcapVersion`: `String` - the used version of the MADCAP app.

Records static system information.

This probe is **only created when the DataCollection starts**.

This probe **has an initial probe**.

### SystemUptimeProbe
data:

* `state`: `String` - Possible states are either SHUTDOWN or BOOT_COMPLETE.

Captures the time of the boot completed or a shutdown. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

### TimeChangedProbe
data:

* `change`: `String` - system time.

Records, when the user adjusts his system time or the system, adjusts it itself.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### TimeZoneProbe
data:

* `timezone`: `String` - system time zone.

Records, when the user adjusts his system time zone or the system adjusts it itself.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

### UserPresenceProbe
data:

* `presence`: `String` - the user presence.

Records, when the user starts using it's phone, when he unlocks the phone then he is present. 

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has no initial probe**.

## Util
### DataCollectionProbe
data:

* `state`: `String` - the state of MADCAP's data collection. Might be ON or OFF.

Represents in the DataCollectionService running status.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.

### LogoutProbe
data:

Getting created when the user logs out.

This probe is **event driven** what means that every time the event occurs, a new probe gets created.

This probe **has no initial probe**.

### ReverseHeartBeatProbe
data:

* `kind`: `String` - can be DEATHSTART or DEATHEND.

Represents a reverse heartbeat which lets us determine if the DataCollectionService has not been running due to any reason. The interval when it was not running is between the DEATHSTART and the DEATHEND.

This probe is **event driven** what means that every time the state changes, a new probe gets created.

This probe **has an initial probe**.
