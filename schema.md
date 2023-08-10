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
| `on_sale`      | boolean   |     |
| `discount`      | float     |     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
+ index on `product_name, unique: true`
+ index on `categories, unique: true`
+ has_many `:product_details`
+ has_many `:ratings`
+ belongs_to `:orderHistory`
+ belongs_to `:cartItem`

## **product_details**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `product_id`    | bigint    | not null, indexed, foreign key |
| `column_name`  | string    | not null, indexed                       |
| `column_value` | string    | not null                                |
| `data_type`    | string    | not null                                 |
| `seq`          | integer   | not null                                 |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
+ `product_id` references `products`
+ index on `product_id and column_name unique: true`
+ belongs_to `:product`
+ type: **rating** and **detail**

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
+ has_many `:subRatings`
+ belongs_to `:product`
+ belongs_to `:user`

## **subRatings**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `rating_id`         | bigint    | not null, indexed, foreign key |
| `sub_rating_name`   | string    | not null, indexed                           |
| `sub_rating_mark`   | integer   | not null                               |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
+ `rating_id` references `ratings`
+ index on `rating_id and sub_rating_name unique: true`
+ belongs_to `:ratings`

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
| `order_id`    | bigint    | not null, indexed     |
| `user_id`     | bigint    | foreign key           |
| `guest_token` | string    | (session_token for guest)                      |
| `product_id`  | integer   | not null              |
| `quantity`    | integer   | not null              |
| `price`       | float     | not null              |
| `discount`    | float     |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
+ `user_id` references `users`
+ `product_id` references `products`
+ index on `order_id` ,`user_id` and `product_id unique: true`
+ index on `order_id` ,`user_id` and `guest_token unique: true`
+ has_one`:product`
+ belongs_to `:user`

