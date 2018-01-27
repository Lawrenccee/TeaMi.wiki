# Database Schema

## `users`
| column name       | data type     | details                    |
|-------------------|:-------------:|:---------------------------|
| `id`              | integer       | not null, primary key      |
| `username`        | string        | not null, indexed          |
| `email`           | string        | not null, unique, indexed  |
| `profile_pic`     | string        |                            |
| `password_digest` | string        | not null                   |
| `session_token`   | string        | not null, unique, indexed  |
| `created_at`      | datetime      | not null, unique, indexed  |
| `updated_at`      | datetime      | not null, unique, indexed  |

## `chats`
| column name       | data type     | details                    |
|-------------------|:-------------:|:---------------------------|
| `id`              | integer       | not null, primary key      |
| `name`            | string        | not null, indexed          |
| `member_ids`      | array         | not null, unique, indexed  |
| `profile_pic`     | string        |                            |
| `created_at`      | datetime      | not null, unique, indexed  |
| `updated_at`      | datetime      | not null, unique, indexed  |

* `member_ids` references an array of `users`

## `messages`
| column name       | data type     | details                    |
|-------------------|:-------------:|:---------------------------|
| `id`              | integer       | not null, primary key      |
| `body`            | string        | not null                   |
| `img_url`         | string        |                            |
| `sender_id`       | integer       | not_null, indexed          |
| `chat_id`         | integer       | not_null, indexed          |
| `created_at`      | datetime      | not null, unique, indexed  |
| `updated_at`      | datetime      | not null, unique, indexed  |

* `sender_id` references `users`
* `chat_id` references `chats`