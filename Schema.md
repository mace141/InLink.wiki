# Postgres Database Schema

## `users`
|    column_name    | data_type |          details          |
|:-----------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|       `name`      |   string  |     not null, indexed     |
|     `location`    |   string  |     not null, indexed     |
|     `headline`    |   string  |     not null, indexed     |
|     `industry`    |   string  |     not null, indexed     |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |

* index on `email` & `session_token` `unique: true`

## `posts`
|  column_name  | data_type |             details            |
|:-------------:|:---------:|:------------------------------:|
|      `id`     |  integer  |      not null, primary key     |
|     `body`    |    text   |            not null            |
|   `user_id`   |  integer  | not null, indexed, foreign key |
|  `created_at` |  datetime |            not null            |
|  `updated_at` |  datetime |            not null            |

## `comments`
|     column_name     | data_type |             details            |
|:-------------------:|:---------:|:------------------------------:|
|         `id`        |  integer  |      not null, primary key     |
|        `body`       |    text   |            not null            |
|      `user_id`      |  integer  | not null, indexed, foreign key |
|      `post_id`      |  integer  | not null, indexed, foreign key |
| `parent_comment_id` |  integer  |      indexed, foreign key      |
|     `created_at`    |  datetime |            not null            |
|     `updated_at`    |  datetime |            not null            |

## `likes`
|   column_name   | data_type |             details            |
|:---------------:|:---------:|:------------------------------:|
|       `id`      |  integer  |      not null, primary key     |
|    `user_id`    |  integer  | not null, indexed, foreign key |
|  `likeable_id`  |  integer  | not null, indexed, foreign key |
| `likeable_type` |   string  |            not null            |
|   `created_at`  |  datetime |            not null            |
|   `updated_at`  |  datetime |            not null            |

## `connections`
|   column_name  | data_type |             details            |
|:--------------:|:---------:|:------------------------------:|
|      `id`      |  integer  |      not null, primary key     |
| `connector_id` |  integer  | not null, indexed, foreign key |
| `connected_id` |  integer  | not null, indexed, foreign key |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |

## `tags`
|   column_name   | data_type |             details            |
|:---------------:|:---------:|:------------------------------:|
|       `id`      |  integer  |      not null, primary key     |
|   `tagger_id`   |  integer  | not null, indexed, foreign key |
|   `tagged_id`   |  integer  | not null, indexed, foreign key |
|  `taggable_id`  |  integer  | not null, indexed, foreign key |
| `taggable_type` |   string  |            not null            |
|   `created_at`  | datetime  |            not null            |
|   `updated_at`  |  datetime |            not null            |