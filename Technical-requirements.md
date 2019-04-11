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

### Extended functionality
* Take a screenshot of the entire view including content that is vertically outside of the screen (scrolling)
* The library should display in-app notification error with text provided by server response
* Initially show an indicator that any screenshot will be uploaded to Lekka Designs can be found in Figma (https://www.figma.com/file/UjfBv04zr26nX82jkzDDzLpL/Lekka.cloud?node-id=1500%3A5713)