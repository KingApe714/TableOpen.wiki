# TableOpen Database Schema

## `users`
**column name**       | **data type** | **details**
------------------|-----------|----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

## `restaurants`
**column name**       | **data type** | **details**
------------------|-----------|----------------------
`id`              | integer   | not null, primary key
`restaurant_name` | string    | not null, indexed, unique

## `reviews`
**column name**       | **data type** | **details**
------------------|-----------|----------------------
`id`              | integer   | not null
`title`           | string    | not null
`body`            | string    | not null
`user_id`         | integer   | not null