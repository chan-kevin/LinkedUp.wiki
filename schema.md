# Postgres Database Schema
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many posts`

## `posts`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | textarea  | not null                       |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` references `users`
* index on `author_id`
* belongs_to `users`
* `has_many comments`
* `has_many likes`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | textarea  | not null                       |
| `commenter_id`    | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `commenter_id` references `users`
* `post_id` references `posts`
* index on `commenter_id`
* index on `post_id`
* belongs_to `users`
* belongs_to `posts`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `liker_id`        | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `liker_id` references `users`
* `post_id` references `posts`
* index on `liker_id`
* index on `post_id`
* belongs_to `users`
* belongs_to `posts`

