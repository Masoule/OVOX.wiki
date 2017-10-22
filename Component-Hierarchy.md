# React Component Hierarchy



## Functional Component Hierarchy

* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `AudioPlayer`


## NavBar
* `GeneralNavBar`
    * Components:
        * `SessionButtonsContainer` + `SessionButtons`
            * State: `session`

* `UserNavBar`
    * Components:
        * `UserHeaderContainer` + `SessionButtons`
            * State: `session`

* `ProfileNavBar`
    * Components:
        * `ProfileHeaderContainer` + `SessionButtons`
            * State: `session`

## SessionModal

* `SessionFormContainer` + `SessionForm`
     * State: `session`


***

**All other components are rendered inside of MainPage**

***


## Audiostream

* `AudioPlayerContainer` + `AudioPlayer`
    * State: `track`
    * Components: 

## Tracks

* `TracksIndexGeneralContainer` + `TrackIndex`
    * Route: `/#/`
    * State: `tracks`, `users`
    * Components:
        * `TrackThumbnailItem`
            * State: `tracks[:id]`, `users[:id]`, `ui`

* `TrackIndexContainer` + `TrackIndex`
    * Route: `/#/stream`
    * State: `tracks`, `users`
    * Components:
        * `TrackIndexItem`
            * State: `tracks[:id]`, `users[:id]`, `ui`

* `ProfileIndexContainer` + `TrackIndex`
    * Route: `/#/:username`
    * State: `tracks`, `users`
    * Components:
        * `TrackIndexItem`
            * State: `tracks[:id]`, `users[:id]`, `ui`

* `TrackShowContainer` + `TrackShow`
    * Route: `/#/:username/:Title`
    * State: `tracks[:id]`, `users[:id]`, `ui`
    * Components:
        * `TrackIndexItem`
        * `CommentsFrom`
        * `CommentsContainer`

* `TrackFormContainer` + `TrackForm`
    * Route: `/#/upload`
    * State: `errors.TrackForm`


## Comments

* `CommentIndexContainer` + `CommentsIndex`
    * Route: `/#/:username/:title`
    * State: `tracks`, `comments`, `users`
    * Components:
        * CommentFrom
        * `CommentIndexItem`
            * State: `tracks[:id]`, `users[:id]`, `ui`


