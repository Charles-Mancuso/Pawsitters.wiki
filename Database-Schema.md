# Database Schema

## `users`
| column name                      | data type   | details                   |
|:---------------------------------|:-----------:|:--------------------------|
| `id`                             | integer     | not null, primary key     |
| `username`                       | string      | not null, indexed, unique |
| `email`                          | string      | not null, indexed, unique |
| `description`                    | text        | not null                  |
| `pet_type`                       | string      | not null                  |
| `availability`                   | string      | not null                  | 
| `hosting_preferences`            | string      | not null                  |
| `size_preference_for_hosting`    | string      | not null                  | 
| `size_preference_for_travelling` | string      | not null                  |     
| `offered_services`               | string      | not null                  |
| `service_prices`                 | integer     | not null                  |    
| `password_digest`                | string      | not null                  |
| `session_token`                  | string      | not null, indexed, unique |
| `created_at`                     | datetime    | not null                  |
| `updated_at`                     | datetime    | not null                  |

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

## `reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key | 
| `reserved_user_id`| integer   | not null, indexed, foreign key |
| `start_date`      | date      | not null                       |
| `end_date`        | date      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ user_id references users
+ reserved_user_id references users
+ index on [:user_id, :reserved_user_id], unique: true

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

