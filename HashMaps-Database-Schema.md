## `users`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has many `orders`

## `dispensaries`
| **column name**   | **data type** | **details**                   |
|---------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `address` | string   | not null, indexed, unique |
| `type` | string   | not null |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index on `name, unique: true`
* has many `products`

## `orders`
| **column name** | **data type** | **details**                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `user_id`     | integer   | not null, unique |
| `dispensary_id`     | integer   | not null, unique, foreign key |
| `product_id`     | integer   | not null, unique, foreign key |
| `purchase_num`     | string   | unique|
| `quantity`     | integer   | not null |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* `user_id` references `users`
* `dispensary_id` references `dispensaries`
* `product_id` references `products`
* belongs to `user`

## `products`
| **column name** | **data type** | **details**               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `dispensary_id`  | integer   | not null, unique, foreign key |
| `name`        | string    | not null, indexed             |
| `brand`       | string    | not null, indexed              |
| `price`       | integer   | not null              |
| `strain`      | string    | not null              |
| `category`    | string    | not null              |
| `quantity`    | string    | not null              |
| `type`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `dispensary_id` references `dispensaries`
* index on `name`
* index on `brand`