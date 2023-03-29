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

## `connections`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `connecter_id`    | bigint    | not null, indexed, foreign key |
| `connectee_id`    | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `connecter_id` references users
* `connectee_id` references users
* index on `[connecter_id, connectee_id]`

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
* `has_many likes`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `liker_id`        | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |
| `comment_id`      | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `liker_id` references `users`
* `post_id` references `posts`
* `comment_id` references `comments`
* index on `liker_id`
* index on `post_id`
* index on `comment_id`
* belongs_to `users`
* belongs_to `posts`
* belongs_to `comments`

