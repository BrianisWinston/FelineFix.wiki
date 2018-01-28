## React Component Hierarchy
### Functional Component Hierarchy
----
* Root 
   * App
      * NavBar
      * MainPage
      * Footer
### NavBar
----
* NavBar
   * Components
      * SessionButtonsContainer + SessionButtons
        * State: session
### Photos
---
* PhotoIndexContainer + Photo Index
   * Route:/#/dashboard
   * State: photos, users
   * Components:
      * PhotoIndexItem
        * State: photos[:id], users[:id]
* PhotoShowContainer + PhotoShow
   * Route: /#/photos/:photoId
   * State: photos[:id], users[:id]
* PhotosFormContainer + PhotoForm
   * Route: /#/photos/new
   * State: errors.photoForm
### Session
----
* SessionFormContainer + SessionForm
   * Route: /#/login and /#/signup
   * State: errors.login