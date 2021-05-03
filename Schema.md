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

## `