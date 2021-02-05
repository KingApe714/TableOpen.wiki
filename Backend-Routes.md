## Backend Routes
### `users`
+ `GET /api/users` - returns the user information for the User search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - signs in a user with an account
+ `DELETE /api/session` - signs out a signed in user

### `restaurants`
+ `POST /api/restaurants` - sign up a restaurant
+ `GET /api/restaurants` - returns a restaurant
+ `GET /api/restaurants/:id` - returns a specific restaurant
+ `DELETE /api/restaurants/:id` - remove a restaurant

### `ratings`
+ `POST /api/ratings` - rate a restaurant
+ `DELETE /api/ratings` - remove rating from restaurant