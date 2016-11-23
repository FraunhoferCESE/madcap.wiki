We want to achieve the following behavior:
* The user should always be prompted how his last upload data result was, regardless if the app has been closed, in background or in foreground when the upload happened.
* If there was no last upload (typically, when the App is opened for the first time) Madcap should prompt that there has no data been uploaded yet.

_The old structure had a listener interface which has been implemented in one of the UI components and has been listening to upload status updates. For our new structure is not sufficient anymore, because uploads can be in the background even when there is no Activity active at all._

So our new structure is the following:

![Uploadstatus.](https://github.com/FraunhoferCESE/madcap/blob/newApplicationsProbe/uml/Uploadstatus.jpeg)

The DataCollectionService is now the one implementing the UploadStatusListener. It calls methods from the uploadStatusGuiListener which is implemented by the StartFragment, but only if it there is a UploadStatusGuiListener bound to the DataCollectionService. It might not be bound in cases when no Activity is shown (so there is no UI) but an upload could happen because the cache is handling the upload by it self.