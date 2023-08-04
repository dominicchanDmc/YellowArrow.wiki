# Postgres Database Schema
## **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
+ index on username, unique: true
+ index on session_token, unique: true
+ has_many :ratings

