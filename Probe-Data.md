# WARNING: The information on this page is likely out of date

# Notification and Intent broadcast info
* http://developer.android.com/reference/android/service/notification/NotificationListenerService.html
* http://www.techotopia.com/index.php/Android_Broadcast_Intents_and_Broadcast_Receivers
* http://www.vogella.com/tutorials/AndroidIntent/article.html
* App for intercepting intents: https://play.google.com/store/apps/details?id=uk.co.ashtonbrsc.android.intentintercept&hl=en


# db data structure
Probe                | Values
| --------------------- |:-------------:|
AccelerometerFeaturesProbe | Provides mean, std dev, and a Fast Fourier Transform of accelerometer data (intensity of accelereation in multiple dimensions). Essentially, summaries of accelerometer data over a period of time (default = 1s).
  |  diffFrameSecs, numFrameSamples, timestamp, x{absoluteCentralMoment, maxDeviation, mean, psdAcrossFrequencyBands, standardDeviation} y{absoluteCentralMoment, maxDeviation, mean, psdAcrossFrequencyBands, standardDeviation}, z{absoluteCentralMoment, maxDeviation, mean, psdAcrossFrequencyBands, standardDeviation}
AccelerometerSensorProbe | Provides acceleration applied to the device, including both gravity and linear acceleration. Hardware sensor.
 | accuracy, timestamp, x, y, z
AccountsProbe | Simply returns a list of user accounts on the device. Does not listen for any account-related events.
ActivityProbe | A meta-probe for determine if the user is "high" "low" or "none" activity based on Accelerometer. thresholds seem arbitrary.  
 | activityLevel, timestamp AndroidInfoProbe | buildNumber, firmwareVersion, sdk, timestamp
AlarmProbe | Sends a simple "alarm!" message on a timer. Does not seem to actually deal with sensor data or user activity at all. More of a utility for Funf.
AndroidProbe | Provides information on the Android version/build running on the device.
ApplicationsProbe | Listens for application added, replaced, or uninstalled events.
AudioCaptureProbe | Probe records microphone to file for a specified period of time, then saves filename to Funf database.
AudioFeaturesProbe | Captures MFCCs. MFCCs are vocal language extractions that are commonly used in mobile devices to recognize voice commands.
  | diffSecs, l1Norm, l2Norm, linfNorm, mfccs, psdAcrossFrequencyBands, timestamp
AudioMediaProbe | Gives a summary of the audio media files on the device, but not whether they are being played.
 | display_name, id, size, album, album_id, artist_id, composer, date_added, date_modified, duration, is_alarm, is_notification, is_ringtone, mime_type, timestamp, title, track, year
BatteryProbe | Listens for when the battery is changed -- that's all.
BluetoothProbe | Seems only to record when a bluetooth device is connected.
 | appearance, class, device{mAdress, mRemoteBrsf, mValueNREC, mValueWBS}, name, RSSI (reaction time), timestamp
BrowserBookmarksProbe | Provides information on the user's browser bookmarks. Does not listen for events.
BrowserSearchesProbe | Similar to browser bookmarks -- only provides a summary of recent search items in the browser history.
 | id, date, search, timestamp
CallLogProbe | A snapshot of call history. Does not respond to events. 
 | id, date, duration, name, number, numberlabel, numbertype, timestamp
CellTowerProbe | When the probe is started, in provides information on the cell tower location. That seems to be it.
ContactProbe | Provides a snapshot of contact information. Does not respond to events.
 | contactData{id,data1,data12,data2,data3, data_version, is_primary, is_super_primary, mimetype, raw_contact_id}{...repeating...}, contact_id, custom_ringtone, last_time_contacted, lookup, photo_id, times_contacted, timestamp
ForegroundProbe | {baseActivity{mClass,mPackage},id,isHomeType,lastActiveTime,multiWindowStyle{mAppRequestOrientation,mIsNull,mIsolatedCenterPoint{x,y},
 | mMinBoundForLandscapeMode{bottom,left,right,top},mMinBoundForPortraitMode{bottom,left,right,top},mOptionFlags,mScale,mSpecificTaskId,mType,mZone},
 | numActivities,numRunning,taskAffinity,timestamp,topActivity{mClass,mPackage},userId,windowMode}
GravitySensorProbe | Derived from the accelerometer by Android. Can be used to determine the orientation of the phone.
GyroscopeSensorProbe | Hardware sensor. Measures the rate of rotation about the x, y, z axes.
HardwareInfoProbe | Provides snapshot of hardware info of mobile device, including MAC addresses. Does not respond to events.
 | androidId, bluetoothMac, brand, model, timestamp, wifiMac
ImageCaptureProbe | Apparently captures a picture from the front or back cameraand saves to file. Filename is saved as data. Does not appear to be completely implemented. No video.
ImageMediaProbe | Provides snapshot of metadata for images on the device. Does not respond to events.
 | display_name, id, size, bucket_display_name, bucket_id, date_added, date_modified, datetaken, description, isprivate, latitude, longitude, mime_type, mini_thumb_magic, orientation, timestamp, title
LightSensorProbe | Hardware sensor. Provides ambient lighting in lux (lumens / m^2)
 | accuracy, lux, timestamp
LinearAccelerationSensorProbe | Derived from accelerometer. Acceleration on x,y,z axes minus gravity.
LocationProbe | Base class for SimpleLocationProbe. Provides continuous updates.
MagneticFieldProbe | Provides raw data on the geomagnetic field vectors. Not terrible useful.
 | accuracy, timestamp, x, y, z
OrientationProbe | Orientation relative to magnetic north. Heavy processing and not so useful.
 | accuracy, azimuth, pitch, roll, timestamp
ProcessStatisticProbe | CPU_LOAD"": {BootTime,ContextSwitch,CpuTotalTime,Processes,cpu:{freq,nice,system,total,user}},ERRORED_PROCESS_INFO,MEM_INFO:{Active(anon),Active(file),Active,Buffers,Cached,HighFree,HighTotal,Inactive(anon),Inactive(file),Inactive,LowFree,LowTotal,MemFree,MemTotal,Mlocked,SwapCached,SwapFree,SwapTotal,Unevictable},
||NET_DEV{lo{RxBytes,RxPackets,TxBytes,TxPackets},rev_rmnet1{RxBytes,RxPackets,TxBytes,TxPackets},rev_rmnet5{RxBytes,RxPackets,TxBytes,TxPackets},rmnet1{RxBytes,RxPackets,TxBytes,TxPackets},rmnet6{RxBytes,RxPackets,TxBytes,TxPackets}},RUNNING_PROCESS_INFO[{flags,importance,importanceReasonCode,importanceReasonImportance,importanceReasonPid,lastTrimLevel,lru,pid,pkgList[com.example.mlang.funf_sensor],processName:com.example.mlang.funf_sensor,uid}... (other processes)
RunningApplicationsProbe | duration, taskInfo{baseIntent{mAction{mCategories,mComponent, mPackage}, mFlags, mWindowMode}, id, persistentId, stackId}, timestamp
ScreenProbe | screenOn, timestamp
ServiceProbe | activeSince, clientCount, clientLabel, crashCount, flags, foreground, lastActivityTime, pid, process, restarting, service{mClass, mPackage}, started, timestamp, uid
SimpleLocationProbe | mAccuracy, mAltitude, mBearing, mElapsedRealtimeNanos, mExtras{networkLocationType, nlpVersion, noGPSLocation{mAccuracy, mBearing, mElapsedRealtimeNanos,
  |   mExtras{coarseLocation{mAccuracy, mAltitude, mBearing, mElapsedRealtimeNanos, mHasAccuracy, mHasAltitude, mHasBearing, mHasSpeed, mlsFromMockProvider, mLatitude,
   | mLongitude, mProvider, mSpeed, mTime}, networkLocationType, nlpVersion, travelState}, mHasAccuracy, mHasAltitude, mHasBearing, mHasSpeed, mlsFromMockProvider,
  |  mLatitude, mLongitude, mProvider, mSpeed, mTime}, travelState}, mHasAccuracy, mHasAltitude, mHasBearing, mHasSpeed, mlsFromMockProvider, mLatitude, mLongitude,
  |  mProvider, mSpeed, mTime, timestamp
SmsProbe | address, body, date, locked, person, protocol, read, reply_path_present, status, subject, thread_id, timestamp, type
Telephony | callState, deviceId, deviceSoftwareVersion, hasIccCard, line1Number, networkCountryIso, networkOperator, networkOperatorName, networkType, simCountryIso, simOperator, simOperatorName, simSerialNumber, simState, subscriberId, timestamp, voicemailAlphaTag, voicemailNumber
VideoMediaProbe | display_name, id, size, album, artist, bookmark, bucket_display_name, bucket_id, date_added, date_modified, datataken, duration, isprivate, latitude, longitue, mime_type, mini_thumb_magic, resolution, timestamp, title
WifiProbe | BSSID, SSID, capabilities, distanceCm, distanceSdCm, frequency, level, timestamp, tsf, wifiSsid{octets{buf,count}}}

# Mobile Security Applications

Name                    | Price | Notifications
| --------------------- |:-------------:| -----:|
360                     | free  | ✔
AVG                     | free  | ✔
Avast                   | free  | ✔
Avira                   | free  | ✔
Bitdefender             | free  |
CM                      | free  | ✔
Kaspersky               | free  | ✔
Lookout                 | free  | ✔
McAfee                  | free  | 
Norton                  | free  |
TrendMicro              | free  |

# Scenarios

Scenario                | Found indicators | csv file
| --------------------- |:-------------:| -----:|
Listening to music      | RunningApplicationsProbe mComponent:mClass: "com.google.android.music.ui.HomeActivity"
                        | RunningApplicationsProbe mComponent:mClass: "com.sec.android.app.music.MusicActionTabActivity"
                        | AudioMediaProbe created
                        | ServiceProbe process: com.google.android.music:main
Start browser - browse  | BrowserSearchesProbe appears
                        | RunningApplicationsProbe mComponent:mClass: "com.android.browser.BrowserActivity"  
                        | ServicesProbe: service: mClass: com.sec.android.inputmethod.SamsungKeypad"
Reading mails           | ServicesProbe process: com.android.email service:mClass:"com.android.email.service.MailService"
                        | ServicesProbe service:mClass: "com.android.email.provider.WidgetProvider$WidgetService"
Device is on the table  | Gravity Sensor abs(x) & abs(y) > 0 + small tolerance (table not exact)
User is moving          | LocationProbe mHasSpeed:true, mSpeed > 0.0
Device is moving        | AccelerometerSensorProbe x and y are changing (more than tolerance value?)
Screen (de-)activated   | ScreenProbe shows when a screen gets activated or deactived, but NOT the current value (wanted?!)
Light (lux value)       | Recorded permanently in LightSensorProbe, can combined with other probes be helpful 
Listening to Spotify    | No AudioMediaProbe created, Spotify appears in ServicesProbe and ProcessStatisticsProbe.
Watching YouTube        | No VideoProbe created, Youtube appears in ServiceProbe and ProcessStatisticsProbe.
Watching Netflix        | -"-
Play Music              | works like the standard music player does.

# Problems occured in Scenarios
Scenario                | Description | possible fix
| --------------------- |:-------------:| -----:|
Listening to music      | cannot compare between playing and paused | maybe try to handle the icon in the statusbar
All applications        | foreground in service is not set | write a probe that detects the application that is in the foreground
All scenarios using ServicesProbe | Services are processes that keep on running in the background when they are not really closed, what happens when you go from an app to your desktop using the home button. We are interested in when an app is started. | Each app on Android has an LaunchActivity. We could try to use it, but what happens when a service is already running and "activated" again? Another option to use their "activeSince" attribute.


# Different applications' foreground info
Type             | Application| package name
| --------------------- |:-------------:| -----:|
Messaging | Messaging | com.android.mms
- | chatOn | com.sec.chaton
- | Hangouts | com.google.android.talk
- | WhatsApp | com.whatsapp
- | Facebook Messenger | com.facebook.orca
Music | Music | com.sec.android.app.music
- | Play Music | com.google.android.music
- | Spotify | com.spotify.music
- | Soundcloud | com.soundcloud.android
- | DoubleTwist | com.doubleTwist.androidPlayer
- | Poweramp | com.maxmpz.audioplayer
- | Shuttle Music Player | another.music.player
- | Amazon Music | com.amazon.mp3
- | MixZing | com.mixzing.basic
- | Sensor Music Player | com.zgui.musicshaker
- | JetAudio Music Player | com.jetappfactory.jetaudio
- | Rocket Player | com.jrtstudio.AnotherMusicPlayer
- | Neutron Music Player | com.neutroncode.mpeval
- | n7player | com.n7mobile.nplayer
- | PlayerPro | com.tbig.playerprotrial
Video | Youtube | com.google.android.youtube
- | MY VIDEO | com.samsung.everglades.video
- | Play Movies & TV | com.google.android.videos
- | VLC | org.videolan.vlc.betav7neon
- | MX Player | com.mxtech.videoplayer.ad
- | BSPlayer | com.bsplayer.bspandroid.free
- | MoboPlayer | com.clov4r.android.nil.noplug
- | RockPlayer 2 | com.rockplayer
- | Dice Player | com.inisoft.mediaplayer.a
- | Archos | com.archos.mediacenter.videofree
- | mVideoPlayer | afzkl.development.mVideoPlayer

# Working with the output data*
Operation           | command
| --------------------- |:-------------:| -----:|
get the files from the archive | If your device is plugged in to your computer, a folder "com.example.mlang.funf_sensor" should appear that contains the archive and the backup data.
merge the data | The .db files have to be in the same folder as the scripts (https://code.google.com/p/funf-open-sensing-framework/source/checkout?repo=scripts). Then open your terminal, navigate to this location and type "dbmerge.py " and then add all your .db files that you want to be merged.
visualize your data (location,activity,battery,screen,temperature) | pack all your data in a zip file and add the samples scripts (https://code.google.com/p/funf-open-sensing-framework/source/checkout?repo=samples) to the folder where the zip file is located. Then type "funf_analyze.py" and add your zip file. It will ask you for a password. If you did not set it, press enter. Important: It uses the LocationProbe, if you want to use the SimpleLocationProbe, open viz_gen.py and change line 72 to LOCATION_PROBE = 'edu.mit.media.funf.probe.builtin.SimpleLocationProbe'. A html file named data_visualization should be created where you can see your results. For the LocationData it is recommended using Google Earth that can open most_visited.kml and movement_path.kml that are also created in the same folder.

* Make sure that Python, pycrypto (http://www.voidspace.org.uk/python/modules.shtml#pycrypto) and Pillow are installed. If you run a 64-bit OS, you can install Python 32 bit, but make sure you get the 64-bit Pillow version (https://pypi.python.org/pypi/Pillow/2.7.0 for Winx64 and Python 2.7).

# Extract data from .db files to .csv files
Class           | usage
| --------------------- |:-------------:| -----:|
AccelerometerGetRowsWithCertainTimeDifferenc | You can enter a value for wantedTimeDifferenceInSeconds. Then the program will add all values that differ with at least the given time difference and write them to a csv file in the Temp folder.
DataExtracter | It was meant to extract all Accelerometer,SimpleLocation,Notification and Foreground data into a new file for each probe. I think there was a problem with several different SimplelocationProbeData.
ExtractEachRowSimpleLoc | extracts all the SimpleLocationProbe data to a csv file in the Temp folder.
ExtractEachSecondRow | extracts each second row of the SimpleLocationProbe to a csv file in the Temp folder.
ForegroundProbeExtracter | extracts all the foregound data to a new csv temp file.
ScreenProbeExtracter | makes the same for the ScreenProbe.




