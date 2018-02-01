# Database Schema

## `users`
| column name       | data type     | details                    |
|-------------------|:-------------:|:---------------------------|
| `id`              | integer       | not null, primary key      |
| `username`        | string        | not null, indexed          |
| `email`           | string        | not null, unique, indexed  |
| `profile_pic_url` | string        |                            |
| `password_digest` | string        | not null                   |
| `session_token`   | string        | not null, unique, indexed  |
| `created_at`      | datetime      | not null, unique, indexed  |
| `updated_at`      | datetime      | not null, unique, indexed  |

## `chats`
| column name       | data type     | details                    |
|-------------------|:-------------:|:---------------------------|
| `id`              | integer       | not null, primary key      |
| `name`            | string        | not null, indexed          |
| `chat_pic_url`    | string        |                            |
| `created_at`      | datetime      | not null, unique, indexed  |
| `updated_at`      | datetime      | not null, unique, indexed  |

## `chatMembership`
| column name       | data type     | details                        |
|-------------------|:-------------:|:-------------------------------|
| `id`              | integer       | not null, primary key          |
| `chat_id`         | string        | not null, indexed, foreign key |
| `member_id`       | array         | not null, indexed, foreign key |
| `created_at`      | datetime      | not null, unique, indexed      |
| `updated_at`      | datetime      | not null, unique, indexed      |

* `member_id` references `users`
* `chat_id` references `chats`
* index on `[:chat_id, :member_id], unique: true`

## `messages`
| column name       | data type     | details                                 |
|-------------------|:-------------:|:----------------------------------------|
| `id`              | integer       | not null, primary key                   |
| `body`            | text          | not null*                               |
| `giphy_url`       | string        | not null*                               |
| `author_id`       | integer       | not_null, indexed, foreign key          |
| `chat_id`         | integer       | not_null, indexed, foreign key          |
| `created_at`      | datetime      | not null, unique, indexed               |
| `updated_at`      | datetime      | not null, unique, indexed               |

* either the `body` or `giphy_url` must be filled, but not both *
* `author_id` references `users`
* `chat_id` references `chats`