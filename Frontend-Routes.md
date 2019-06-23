Components:
* `Root`
  * `App`
    * `NavBar`
    * The main component will go here
    * `Footer`

Main components between NavBar and Footer:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `ReviewIndex`
    * `ReviewIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `ReviewIndex`
    * `ReviewIndexItem`
* `/reviews/new`
  * `/ReviewForm`
* `/reviews/:reviewId`
  * `ReviewShow`
* `/reviews/:reviewId/edit`
  * `/ReviewForm`
