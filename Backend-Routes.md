# **Backend Routes**
## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user profile for self, the host of a property, or the guest of a booking
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `housings`
* `GET /api/housings` - returns relevant housings (filtered by `data`/`params`)
* `GET /api/housings/:id` - returns housing post
* `POST /api/housings` - creates a housing post
* `PATCH /api/housings/:id` - edit a housing post
* `DELETE /api/housings/:id` - remove a housing post
### `reviews`
* `GET /api/housings/:housing_id/reviews` - returns all reviews of housing
* `POST /api/housings/:housing_id/reviews` - creates a review
* `PATCH /api/housings/:housing_id/reviews/:id` - edit a review
* `DELETE /api/housings/:housing_id/reviews/:id` - remove a review
### `bookings`
* `GET /api/housings/:housing_id/bookings` - returns all booked dates of housing
* `POST /api/housings/:housing_id/bookings` - creates a booking for a housing
* `DELETE /api/housings/:housing_id/bookings/:id` - remove a booking for a housing

