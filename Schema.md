Users
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

