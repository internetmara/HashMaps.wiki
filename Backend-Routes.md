## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `Users`
* `POST /api/users` -signs up a new user/ returns information
* `GET /api/user/:id` - returns the user's information 
* `PATCH /api/users/:id` - edits a user's information

### `Session`
* `POST /api/session` -logging in user, returns the current user 
* `DELETE /api/session` -signing out a user

### `Dispensaries`
* `GET /api/dispensaries` - returns all the dispensaries
* `GET api/dispensary/:id` -shows specific dispensary

### `Products`
* `GET /api/products` - shows all products
* `GET /api/product/:id` -return a specific product 