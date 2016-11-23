We want to achieve the following behavior:
* The user should always be prompted how his last upload data result was, regardless if the app has been closed, in background or in foreground when the upload happened.
* If there was no last upload (typically, when the App is opened for the first time) Madcap should prompt that there has no data been uploaded yet.

_The old structure had a listener interface which has been implemented in one of the UI components and has been listening to upload status updates. For our new strucutre is not sufficient anymore, because uploads can be in the background even when there is no Activity active at all_

So our new structure is the following:
