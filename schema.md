# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `nickname`        | string    | not null                  |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `phone_number`    | string    | not null, unique          |
| `address`         | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `zip_code`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `companies`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `name`         | string    | not null, indexed, unique |
| `ticker`       | string    | not null, indexed, unique |
| `about`        | text      | not null                  |
| `ceo`          | string    | not null                  |
| `employees`    | integer   | not null                  |
| `headquarters` | string    | not null                  |
| `founded`      | integer   | not null                  |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |
* index on `name, unique: true`
* index on `ticker, unique: true`

## `watchlist_joins`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `company_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `company_id` references `companies`

## `shares_owned_joins`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `company_id`       | integer   | not null, indexed, foreign key |
| `num_shares_owned` | integer   | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* `user_id` references `users`
* `company_id` references `companies`