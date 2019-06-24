# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users/user_id` - Used for the User Search feature.
* `POST /api/users` - Use this to sign up a new user.
## `session`
* `POST /api/session` - Logs in a user.
* `DELETE /api/session` - Logs out a user.
## `reservations`
* `GET /api/reservations` - Returns any relevant reservations.
* `GET /api/users/:id/reservations/:id` - Returns a reservation connected to its id.
* `POST /api/users/:id/reservations` - Gives the ability to reserve a user to dogsit.
* `PATCH /api/users/:id/reservations/:id` - Ability to edit a reservation.
* `DELETE /api/users/:id/reservations/:id` - Gives the ability to unreserve a user to dogsit.
## `reviews`
* `POST /api/reviews` - Ability to create a review
* `DELETE /api/reviews/:id` - Ability to delete a review
## `likes`
* `POST /api/reviews/:review_id/likes` - Gives the ability to like a review.
* `DELETE /api/reviews/:review_id/likes` - Gives the ability to unlike a review that you've already liked.