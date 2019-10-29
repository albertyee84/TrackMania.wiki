# Database Schema


## `users`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |   
| `username`        | string    | not null, indexed     |   
| `email`           | string    | not null, indexed     |   
| `password_digest` | string    | not null              |   
| `session_token`   | string    | not null, indexed     |   
| `created_at`      | datetime  | not null              |  
| `updated_at`      | datetime  | not null              |  
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
## `projects`
| column name    | data type | details                        |
|----------------|:---------:|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `user_id`      | integer   | foreign key, not null, indexed |
| `project_name` | string    | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on user_id
## `stories`
| column name      | data type | details                        |
|------------------|:---------:|--------------------------------|
| `id`             | integer   | primary key, not null          |
| `project_id`     | integer   | foreign key, not null, indexed |
| `name`           | string    | not null                       |
| `priority_level` | integer   | not null                       |
| `status`         | string    | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* index on project_id