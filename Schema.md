# Postgres Database Schema

## `users`
|   column_name   | data_type |          details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|      email      |   string  | not null, indexed, unique |
| password_digest |   string  |          not null         |
|       name      |   string  |     not null, indexed     |
|     location    |   string  |     not null, indexed     |
|     headline    |   string  |     not null, indexed     |
|     industry    |   string  |     not null, indexed     |

## `posts`
| column_name | data_type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|     body    |    text   |            not null            |
|   user_id   |  integer  | not null, indexed, foreign key |
|  created_at |  datetime |            not null            |
|  updated_at |  datetime |            not null            |