# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users/:id` - Used for the User Search feature. Shows user profile.
* `POST /api/users` - Use this to sign up a new user.
## `session`
* `POST /api/session` - Logs in a user.
* `DELETE /api/session` - Logs out a user.
## `reservations`
* `GET /api/reservations` - Returns any relevant reservations.
* `GET /api/reservations/:id` - Returns a reservation connected to its id.
* `POST /api/users/:id/reservations` - Gives the ability to reserve a user to dogsit.
* `PATCH /api/reservations/:id` - Ability to edit a reservation.
* `DELETE /api/reservations/:id` - Gives the ability to unreserve a user to dogsit.
## `reviews`
* `GET /api/reviews` - Returns any relevant reviews (filtered by user)
* `POST /api/user/:id/reviews` - Ability to create a review
* `PATCH /api/reviews/:id` - Ability to edit a review
* `DELETE /api/reviews/:id` - Ability to delete a review
## `likes`
* `POST /api/reviews/:review_id/likes` - Gives the ability to like a review.
* `DELETE /api/reviews/:review_id/likes` - Gives the ability to unlike a review that you've already liked.