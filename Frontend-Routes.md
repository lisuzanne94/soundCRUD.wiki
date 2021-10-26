# Frontend Routes

## Organization for Frontend Components:
* Root
  * App
    * `NavBar`
      * `NavLinks`
    * [ Main Component ] 

## If not logged in:
* `/` 
  * `Splash`
  * `LoginForm`

## If logged in:
* `/discover`
  * `NavBar`
  * `TrackIndex`
    * `TrackItem`
  * `ContinuousPlayBar`
* `/users/:userId`
  * `NavBar`
  * `UserProfile`
    * `UserTrackList`
      * `TrackItem`
  * `ContinuousPlayBar`
* `/upload`
    * `TrackUploadForm`
  * `ContinuousPlayBar`
* `/tracks/trackId`
  * `TrackItemShow`
    * `CommentForm`
    * `CommentsIndex`
  * `ContinuousPlayBar`

## Modals:
* Signup
* Login