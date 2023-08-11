# Postgres Database Schema
## **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
|* `email`       | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`   | datetime| not null|
| `updated_at`   | datetime| not null|
+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ has_many `:ratings`
+ has_many `:orderHistory`
+ has_one `:cartItem`

## **products**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `product_name` | string    | not null, indexed     |
| `description`  | string    |                       |
| `price`        | float     | not null              |
| `categories`   | string    | not null, indexed     |
| `discount`      | float     |     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
+ index on `product_name, unique: true`
+ index on `categories, unique: true`
+ has_many `:ratings`
+ belongs_to `:orderHistory`
+ belongs_to `:cartItem`

## **ratings**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `product_id`        | bigint    | not null, indexed, foreign key |
| `viewer_id`         | bigint    | not null, indexed, foreign key |
| `overall_rating`    | integer   | not null                       |
| `review_headline`   | string    | not null                       |
| `review`            | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
+ `product_id` references `products`
+ `viewer_id` references `users`
+ index on `product_id and viewer_id unique: true`
+ belongs_to `:product`
+ belongs_to `:user`

## **orderHistory**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `user_id`           | bigint    | not null, indexed, foreign key |
| `order_id`          | bigint    | not null                               |
| `product_id`        | bigint    | not null, foreign key                               |
| `order_date`        | datetime  | not null                               |
| `quantity`          | integer   | not null                               |
| `sale_price`        | float     | not null              |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
+ `user_id` references `users`
+ `product_id` references `products`
+ index on `user_id`
+ belongs_to `:user`
+ has_one`:product`

## **cartItems** (TBC)
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `cart_id`    | bigint    | not null, indexed     |
| `user_id`     | bigint    | foreign key           |
| `product_id`  | integer   | not null              |
| `quantity`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
+ `user_id` references `users`
+ `product_id` references `products`
+ index on `order_id` ,`user_id` and `product_id unique: true`
+ has_one`:product`
+ belongs_to `:user`

