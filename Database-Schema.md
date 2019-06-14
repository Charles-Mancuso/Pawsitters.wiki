# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |     
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ author_id references users
+ index on author_id

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | string    | not null, indexed, foreign key |
| `review_id`       | string    | not null, indexed, foreign key |     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ user_id references users
+ review_id references reviews
+ index on [:review_id, :user_id], unique: true

