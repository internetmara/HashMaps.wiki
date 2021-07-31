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

### `orders`
* `GET /api/orders/:id` - shows specific order
* `POST /api/orders` - add an order
* `PATCH /api/orders/:id` - edit an order
* `DELETE /api/orders` - delete an order

### `dispensaries`
* `GET /api/dispensaries` - returns all the dispensaries
* `GET /api/dispensary/:id` - shows specific dispensary
* `POST /api/dispensaries` - adding a dispenary

### `products`
* `GET /api/products` - shows all products
* `GET /api/product/:id` - return a specific product 
* `POST /api/products` - adding products
