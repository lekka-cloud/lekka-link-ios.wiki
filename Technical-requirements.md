# Technical requirements


### App-Developer should be able to define

* Project
* Project branch (at the moment Lekka does not support this yet)
* User authentication (at the moment only google authentication works)
* Host application version
* Custom Dimension (by default empty -> the server will push it to the default image-dimension)
* Mode on app start (default is stealth)
* Replace default iOS screenshot animation (default is no)
* Screen ID
* previous screen (optional, to automatically create connection).

### While uploading the image the following data should be transferred (with as least as possible setup needed)
* Phone Modell
* Phones ScreenSize
* Image file
* Image dimensions
* Image PixelDensity (based on Phone Modell)
* User
* ScreenID
* Previous Screen ID (later this might be the navigation tree)
* Language of Image
* Image Format ??
* Image orientation
* Host app version
* Lekka link version

### How I imagine the app-developer might want to use it
* LLConfig(user, project, security token, mode, targetDimension (optional))
* LLPush(ScreenID, PreviousScreen ID (optional), customScreenshotEngine (optional))