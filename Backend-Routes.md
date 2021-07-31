## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - signs up a new user/ returns information
* `GET /api/user/:id` - returns the user's information 
* `PATCH /api/users/:id` - edits a user's information

### `session`
* `POST /api/session` - logging in user, returns the current user 
* `DELETE /api/session` - signing out a user

### `dispensaries`
* `GET /api/dispensaries` - returns all the dispensaries
* `GET /api/dispensary/:id` - shows specific dispensary
* `POST /api/dispensaries` - adding a dispenary

### `products`
* `GET /api/products` - shows all products
* `GET /api/product/:id` - return a specific product 
* `POST /api/products` - adding products
