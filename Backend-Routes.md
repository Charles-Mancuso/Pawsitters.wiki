# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users` - Returns the users reviews. Also used for the User Search feature.
* `POST /api/users` - Use this to sign up a new user.
## `session`
* `POST /api/session` - Logs in a user.
* `DELETE /api/session` - Logs out a user.
## `reviews`
* `GET /api/reviews` - Returns any relevant reviews.
* `GET /api/reviews/:id` - Returns a review connected to its id.
* `POST /api/reviews` - Ability to create a review
* `PATCH /api/reviews/:id` - Ability to edit a review
* `DELETE /api/reviews/:id` - Ability to delete a review
## `bookings`
* `POST /api/users/:review_id/likes` - Gives the ability to like a review.
* `DELETE /api/reviews/:review_id/likes` - Gives the ability to unlike a review that you've already liked.
## `likes`
* `POST /api/reviews/:review_id/likes` - Gives the ability to like a review.
* `DELETE /api/reviews/:review_id/likes` - Gives the ability to unlike a review that you've already liked.