**Users**
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

 * index on username, unique: true
 * index on email, unique: true
 * index on session_token, unique: true

**Events**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| Title       | string    | not null              |
| Description | string    | not null              |
| Creator_id  | integer   | not null, foreign Key |
| Capacity    | integer   | not null              |
| Location    | string    | not null              |
| Date        | datetime  | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* Creator_id references Users
* index on Creator_id

**Reviews**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| User_id     | integer   | not null              |
| Event_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| content     | string    | not null              |

* User_id references Users

* Event_id references Events
* index on [:Event_id, :User_id], unique: true