# `Users`
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id  `            | integer   | not null, primary key |
| `username`        | string    | not null, unique      |
| `email `          | string    | not null, unique      |
| `password_digest` | string    | not null              |
| `session_token `  | string    | not null, unique      |
| `created_at`      | datetime  | not null              |
| `updated_at  `    | datetime  | not null              |

 * index on `username, unique: true`
 * index on `email, unique: true`
 * index on `session_token, unique: true`

# `Events`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | primary key, not null |
| `title `      | string    | not null              |
| `description` | string    | not null              |
| `creator_id ` | integer   | not null, foreign Key |
| `capacity `   | integer   | not null              |
| `location  `  | string    | not null              |
| `date  `      | datetime  | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `creator_id` references `users`
* index on `creator_id`

# `Reviews`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | primary key, not null |
| `user_id `    | integer   | not null              |
| `event_id`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `content`     | string    | not null              |

* `user_id` references `users`
* index on `user_id, unique: true`
* `event_id` references `events`
* index on `[:event_id, :user_id], unique: true`