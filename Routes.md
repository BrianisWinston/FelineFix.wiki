# Routes
## HTML
* GET / StaticPagesController#root
API Endpoints
----
users
* POST /api/users - sign up
session
* POST /api/session - log in
* DELETE /api/session -log out
photos
* GET /api/photos - returns photos (filtered by params)
* GET /api/photos/:id - returns a photo
* POST /api/photos - creates a photo
* PATCH /api/photos/:id - edits a photo's text
* DELETE /api/chirps/:id - remove a photo
likes
* POST /api/likes - like a photo
* DELETE /api/likes - unlike a photo
comments
* GET /api/photos/:id/comments - returns a photos' comments
* POST /api/photos/:id/comments - creates a comment for a photo
* PATCH /api/photos/:id/comments - edits a comment for a photo
* DELETE /api/chirps/:id/comments - removes a comment from a photo

----
Frontend Routes
* /login
* /signup
* /feed - photo feed, homepage
* /users/:userId - user profile
* /photos/new - create a photo
* /photos/:photoId - photo show
* /photos/:photoId/edit - update a photo's text