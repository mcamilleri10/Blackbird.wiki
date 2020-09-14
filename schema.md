# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `available_funds` | integer   | not null                  |
| `account_value`   | integer   | not null                  |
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
| `symbol`       | string    | not null, indexed, unique |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |
* index on `name, unique: true`
* index on `symbol, unique: true`

## `watchlist`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `company_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `company_id` references `companies`

## `shares_owned`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `company_id`       | integer   | not null, indexed, foreign key |
| `transaction_id`   | integer   | not null, indexed, foreign key |
| `num_shares_owned` | integer   | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* `user_id` references `users`
* `company_id` references `companies`
* `transaction_id` references `transactions`

## `transactions`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `company_id`       | integer   | not null, indexed, foreign key | 
| `buy_price`        | integer   |                                |
| `buy_timestamp`    | datetime  |                                |
| `sell_price`       | integer   |                                |
| `sell_timestamp`   | datetime  |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* `user_id` references `users`
* `company_id` references `companies`