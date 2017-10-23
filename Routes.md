# Routes

## API Endpoints

### Session

* `POST /api/session` - login
* `DELETE /api/session` - logout

### users

* `GET /api/users` - returns the user information for the User Search and rendering user show
* `GET /api/users/:user_id` - user show
* `POST /api/users` - sign up

### tracks

* `GET /api/tracks` - returns relevanttracks (filtered by data/params)
* `GET /api/tracks/:id` - returns track
* `POST /api/tracks` - creates a track
* `DELETE /api/tracks/:id` - remove a track
* `EDIT /api/tracks/:id/edit` - edit a track

### comments

* `POST /api/tracks/:id/comments` - comment on a track
* `DELETE /api/comments/:id` - delete a comment

### likes

* `POST /api/tracks/:id/likes` - like a track
* `DELETE /api/tracks/:id/likes` - unlike a track


***

## Frontend Routes

* `/login`
* `/signup`
* `/logout` 
* `/stream` (user homepage)
* `/username/trackname` - track show page
* `/username` - user page
* `/username/sets` - user playlists
* `/username/sets/setname` - playlist show
