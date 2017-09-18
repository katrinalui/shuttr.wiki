# Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `photos`
+ `GET /api/photos` - returns relevant photos (filtered by `data`/`params`)
+ `GET /api/photos/:id` - returns a photo
+ `POST /api/photos` - creates a photo
+ `PATCH /api/photos/:id` - update a photo
+ `DELETE /api/photos/:id` - remove a photo

### `albums`
+ `POST /api/users/:user_id/albums` - create an album
+ `GET /api/users/:userId/albums/:id` - returns user's albums
+ `GET /api/albums/:id` - returns an album
+ `PATCH /api/albums/:albumId` - update an album
+ `DELETE /api/albums` - delete an album

### `comments`
+ `POST /api/photos/:photo_id/comments` - create a new comment
+ `PATCH /api/comments/:commentId` - update a comment
+ `DELETE /api/comments/:commentId` - delete a comment

### `tags`
+ `GET /api/tags/:tagId` - returns relevant tagged photos
+ `POST /api/tags` - create a new tag

---

## Frontend Routes
+ `/signup`
+ `/login`
+ `/feed` - photo feed, homepage
+ `/users/:userId` - user profile/photos
+ `/photos/new` - upload a new photo
+ `/photos/:photoId` - photo show
+ `/photos/:photoId/edit` - update a photo
+ `/users/:userId/albums` - user's albums
+ `/albums/:albumId` - album show
+ `/albums/new` - create new album
+ `/tags/:tagId` - tag show
