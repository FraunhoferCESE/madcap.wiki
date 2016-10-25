# WARNING: The information on this page is likely out of date

# Notification and Intent broadcast info
* http://developer.android.com/reference/android/service/notification/NotificationListenerService.html
* http://www.techotopia.com/index.php/Android_Broadcast_Intents_and_Broadcast_Receivers
* http://www.vogella.com/tutorials/AndroidIntent/article.html
* App for intercepting intents: https://play.google.com/store/apps/details?id=uk.co.ashtonbrsc.android.intentintercept&hl=en


# Probe Structure
Probe                | Values
| --------------------- |-------------|
AccelerometerProbe | Provides acceleration in x, y and z direction together with a timestamp 
ActivityProbe | Provides user's physical activity: Walking, Driving, Holding, Still, Shaking, and In-Vehicle Holding
AudioProbe| Provides determination of following modes: normal, ringing (normal, vibrate, silent) , in call (microphone muted? not muted), in communication, headset (plugged / no headset), music (active / inactive).
BluetoothProbe | Records the Bluetooth states: connected to device, disconnected, now connecting, now disconnecting.
CallStateProbe | Provides information about phone calls: called, answer, dial, outgoing call.
LocationProbe | Basic Locating with Longitude and Latitude.
ForegroudProbe | Delivers which App is in foreground every 15 seconds.
NetworkConnectionProbe | Tracks related network event: WiFi state changes, Cellular data network changes.
PowerProbe | Tells the current battery level and if it's charging right now.
RunningApplicationsProbe | Records all running applications.
SMSProbe | Tracks SMS, MSS received, sent, outbox, sent, failed events.
StateProbe | Records Smartphone state: Airplane Mode, Boot completed, Shutdown, User present, Dreaming, Headset plugged.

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




