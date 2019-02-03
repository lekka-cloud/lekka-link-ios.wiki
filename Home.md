Welcome to the lekka-link-ios wiki!

Idea is that developer use an endpoint to upload images automatically. This is a use case during testing and and needed to check each possible state of an application. And to make an inventory of the application. If a screen is uploaded to an ScreenID that is already existing replace the image.

**App-Developer should be able to define**:
– Project
– User authentication
– Host application version
– Custom Dimension (by default empty and the server will push it to the default image-dimension)
– active on app start (default is no -> showing initial notification)
– Replace default iOS screenshot animation (default is yes) 
– Screen ID
– previous screen (to make connection).

**While uploading the image the following data should be transferred**:
- Phone Modell
- Phones ScreenSize
- Image
- Image dimensions
- Image PixelDensity is based on Phone Modell
- Image 
- User
- ScreenID
- Previous Screen ID (later this might be the navigation tree)
- Language of Image
- Image Format ??
- Image orientation 

**Idea is to have**:
LkConfig(user, project, security token, Dimension (optional))
LkPush(ScreenID, PreviousScreen ID (optional), customScreenshotEngine (optional))


**Stretch goal**:
– Take a screenshot of the entire view including content that is vertically outside of the screen (scrolling)

**Response handling**
– The library should display in-app notification error with text provided by server response
– Initially show an indicator that any screenshot will be uploaded to Lekka Designs can be found in Figma (https://www.figma.com/file/UjfBv04zr26nX82jkzDDzLpL/Lekka.cloud?node-id=1500%3A5713)