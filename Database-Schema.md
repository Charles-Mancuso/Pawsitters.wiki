# Database Schema

## `users`
| column name                      | data type   | details                   |
|:---------------------------------|:-----------:|:--------------------------|
| `id`                             | integer     | not null, primary key     |
| `username`                       | string      | not null, indexed, unique |
| `email`                          | string      | not null, indexed, unique |
| `description`                    | text        | not null                  |
| `pet_type`                       | string      | not null                  | 
| `hosting_preferences`            | string      | not null                  |
| `size_preference_for_hosting`    | string      | not null                  | 
| `size_preference_for_travelling` | string      | not null                  |         
| `password_digest`                | string      | not null                  |
| `session_token`                  | string      | not null, indexed, unique |
| `created_at`                     | datetime    | not null                  |
| `updated_at`                     | datetime    | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `availabilities`
| column name                      | data type   | details                        |
|:---------------------------------|:-----------:|:-------------------------------|
| `id`                             | integer     | not null, primary key          |
| `sitter_id`                      | integer     | not null, indexed, foreign key |
| `dates_available`                | date        | not null                       |
| `dates_unavailable`              | date        | not null                       |
| `created_at`                     | datetime    | not null                       |
| `updated_at`                     | datetime    | not null                       |

+ sitter_id references users
+ index on `sitter_id`

## `offered_services`
| column name                      | data type   | details                        |
|:---------------------------------|:-----------:|:-------------------------------|
| `id`                             | integer     | not null, primary key          |
| `sitter_id`                      | integer     | not null, indexed, foreign key |
| `dog_boarding`                   | boolean     |                                |
| `house_sitting`                  | boolean     |                                |
| `drop_in_visits`                 | boolean     |                                |
| `doggy_day_care`                 | boolean     |                                |
| `dog_walking`                    | boolean     |                                |
| `created_at`                     | datetime    | not null                  |
| `updated_at`                     | datetime    | not null                  |

+ sitter_id references users
+ index on `sitter_id`

## `service_prices`
| column name                      | data type   | details                        |
|:---------------------------------|:-----------:|:-------------------------------|
| `id`                             | integer     | not null, primary key          |
| `sitter_id`                      | integer     | not null, indexed, foreign key |
| `dog_boarding_price`             | integer     |                                |
| `house_sitting_price`            | integer     |                                |
| `drop_in_visits_price`           | integer     |                                |
| `doggy_day_care_price`           | integer     |                                |
| `dog_walking_price`              | integer     |                                |
| `created_at`                     | datetime    | not null                  |
| `updated_at`                     | datetime    | not null                  |

+ sitter_id references users
+ index on `sitter_id`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `author_id`       | integer   | not null, indexed, foreign key |  
| `body`            | string    | not null                       |   
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ user_id references users
+ author_id references users
+ index on `[:user_id, :author_id], unique: true`

## `reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key | 
| `sitter_id`       | integer   | not null, indexed, foreign key |
| `start_date`      | date      | not null                       |
| `end_date`        | date      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ user_id references users
+ sitter_id references users
+ index on `[:user_id, :sitter_id], unique: true`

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
+ index on `[:user_id, :review_id], unique: true`

