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
* user_id references users

## `stories`
| column name      | data type | details                        |
|------------------|:---------:|--------------------------------|
| `id`             | integer   | primary key, not null          |
| `project_id`     | integer   | foreign key, not null, indexed |
| `name`           | string    | not null                       |
| `priority_level` | integer   | not null                       |
| `status`         | string    | not null                       |
| `description`    | string    | not null                       |
| `labels`         | string    | not null                       |
| `requestor_id`   | string    | foreign key, not null          |
| `owner_id`       | string    | foreign, key, not null, indexed|
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* index on project_id
* index on requestor_id
* index on owners_id
* project_id references projects
* requestor_id references users
* owner_id references users

## `followers`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `user_id`    | integer   | foreign key, not null, indexed |
| `story_id`   | integer   | foreign key, not null, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on user_id
* index on story_id
* user_id references users
* story_id references stories

## `reviewers`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | primary key, not null          |
| `review type` | string    | not null                       |
| `reviewer_id` | integer   | foreign key, not null, indexed |
| `story_id`    | integer   | foreign key, not null, indexed |
| `status`      | string    |                                |
* index on reviewer_id
* index on story_id
* reviewer_id references users
* story_id references stories