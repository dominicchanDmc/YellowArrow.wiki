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

## **products**
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `product_name` | string    | not null, indexed     |
| `price`        | float     | not null              |
| `categories`   | string    | not null, indexed     |
| `on_sale`      | boolean   |     |
| `discount`      | float     |     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
+ index on `product_name, unique: true`
+ index on `categories, unique: true`
+ has_one `:product_details`
+ has_many `:ratings`

## **product_details**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `product_id`    | bigint    | not null, indexed, foreign key |
| `description`  | string    |                       |
| `detail_name1`  | string    |                                |
| `detail_value1` | string    |                                |
| `detail_name2`  | string    |                                |
| `detail_value2` | string    |                                |
| `detail_name3`  | string    |                                |
| `detail_value3` | string    |                                |
| `detail_name4`  | string    |                                |
| `detail_value4` | string    |                                |
| `detail_name5`  | string    |                                |
| `detail_value5` | string    |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
+ `product_id` references `products`
+ index on `product_id, unique: true`
+ belongs_to `:product`

## **ratings**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `product_id`        | bigint    | not null, indexed, foreign key |
| `viewer_id`           | bigint    | not null, indexed, foreign key |
| `overall_rating`    | integer   | not null                       |
| `sub_rating_name_1` | string    |                                |
| `sub_rating_1`      | integer   |                                |
| `sub_rating_name_2` | string    |                                |
| `sub_rating_2`      | integer   |                                |
| `sub_rating_name_3` | string    |                                |
| `sub_rating_3`      | integer   |                                |
| `review_headline`   | string    | not null                       |
| `review`            | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
+ `product_id` references `products`
+ `viewer_id` references `users`
+ index on `product_id, unique: true`
+ index on `viewer_id, unique: true`
+ belongs_to `:product`
+ belongs_to `:user`