# React Component Hierarchy
---

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `Body` (all other Components are rendered inside here)
    * `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer`
      * `SessionButtons`
    * `UserNavContainer`
      * `UserNav`
  * State: `session`

## Photos
* `PhotoIndexContainer` + `PhotoIndex`
  * Route: `/#/home`
  * State: `photos`, `users`
  * Components:
    * `PhotoIndexItem`
      * State: `photos[:id]`, `users[:id]`, `ui`

* `PhotoShowContainer` + `PhotoShow`
  * Route: `/#/photos/:photoId`
  * State: `photos[:id]`, `users[:id]`, `ui`
  * Components:
    * `Comments`
      * State: `photos[:id]`, `users[:id]`, `comments[:id]`
    * `Tags`
      * State: `photos[:id]`, `tags[:id]`

* `PhotoFormContainer` + `PhotoForm`
  * Route: `/#/photos/new`
  * State:`errors.photoForm`

## Albums
* `AlbumContainer` + `AlbumIndex`
  * Route: `/#/users/:userId/albums`
  * State: `albums`, `users`
  * Components:
    * `AlbumIndexItem`
      * State: `album[:id]`, `users[:id]`, `ui`

* `AlbumShowContainer` + `AlbumShow`
  * Route: `/#/albums/:albumId`
  * State: `albums[:id]`, `photos`, `users[:id]`, `ui`

* `AlbumFormContainer` + `AlbumForm`
  * Route: `/#/albums/new`
  * State:`errors.albumForm`

## Users
* `UserShowContainer` + `UserShow`
  * Route: `/#/users/:userId`
  * State: `users[:id]`, `photos`

## Tags
* `TagShowContainer` + `TagShow`
  * Route: `/#/tags/:tagId`
  * State: `tags[:id]`, `photos`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
