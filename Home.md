# Idea 
Developer use an endpoint to upload images automatically. This is a use case during testing and and needed to check each possible state of an application. And to make an inventory of the application. If a screen is uploaded to an ScreenID that is already existing replace the image.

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

### While uploading the image the following data should be transferred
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

**Idea is to have**:
* LKLConfig(user, project, security token, mode, targetDimension (optional))
* LKLPush(ScreenID, PreviousScreen ID (optional), customScreenshotEngine (optional))

# Technical Specifications
The public endpoint is https://lekka.cloud/not-complete
More specifications will follow by Mariusz.

**Stretch goal**:
* Take a screenshot of the entire view including content that is vertically outside of the screen (scrolling)

**Response handling**
* The library should display in-app notification error with text provided by server response
* Initially show an indicator that any screenshot will be uploaded to Lekka Designs can be found in Figma (https://www.figma.com/file/UjfBv04zr26nX82jkzDDzLpL/Lekka.cloud?node-id=1500%3A5713)