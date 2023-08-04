# Postgres Database Schema
## **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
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
| `description`  | string    |                       |
| `categories`   | string    | not null, indexed     |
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
+ index on `product_id`, unique: true`
+ belongs_to `:product`