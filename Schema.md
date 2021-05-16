# Postgres Database Schema

## `users`
|    column_name    | data_type |          details          |
|:-----------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|      `fname`      |   string  |     not null, indexed     |
|      `lname`      |   string  |     not null, indexed     |
|     `location`    |   string  |     not null, indexed     |
|     `headline`    |   string  |     not null, indexed     |
|     `industry`    |   string  |     not null, indexed     |
|     `summary`     |    text   |                           |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |

* index on `email` & `session_token`, `unique: true`
* index on `name`, `location`, `headline`, `industry`

## `experiences`
|   column_name   | data_type |        details        |
|:---------------:|:---------:|:---------------------:|
|       `id`      |  integer  | not null, primary key |
|    `user_id`    |  integer  | not null, foreign key |
|     `title`     |   string  |        not null       |
|`employment_type`|   string  |                       |
|    `company`    |   string  |        not null       |
|    `location`   |   string  |                       |
|   `start_date`  |  datetime |        not null       |
|    `end_date`   |  datetime |                       |
|    `industry`   |   string  |                       |
|    `headline`   |   string  |                       |
|  `description`  |    text   |                       |
|   `created_at`  |  datetime |        not null       |
|   `updated_at`  |  datetime |        not null       |

* `user_id` references `users`
* `employment_type` will be included in `[null, 'full-time', 'part-time', 'self-employed', 'freelance', 'contract', 'internship', 'apprenticeship', 'seasonal']`
* `industry` will be included in an array of industries
* if `end_date` is null, then it means present date

## `education`
| column_name | data_type |        details        |
|:-----------:|:---------:|:---------------------:|
|     `id`    |  integer  | not null, primary key |
|  `user_id`  |  integer  | not null, foreign key |
|   `school`  |   string  |        not null       |
|   `degree`  |   string  |                       |
|   `field`   |   string  |                       |
| `start_year`|  integer  |                       |
|  `end_year` |  integer  |                       |
|   `grade`   |   string  |                       |
| `activities`|    text   |                       |
|`description`|    text   |                       |
| `created_at`|  datetime |        not null       |
| `updated_at`|  datetime |        not null       |

* `user_id` references `users`

## `posts`
|  column_name  | data_type |             details            |
|:-------------:|:---------:|:------------------------------:|
|      `id`     |  integer  |      not null, primary key     |
|     `body`    |    text   |                                |
|   `user_id`   |  integer  | not null, indexed, foreign key |
|  `created_at` |  datetime |            not null            |
|  `updated_at` |  datetime |            not null            |

* index on `user_id`
* `user_id` references `users` 
* users may post text or photo/video

## `comments`
|     column_name     | data_type |             details            |
|:-------------------:|:---------:|:------------------------------:|
|         `id`        |  integer  |      not null, primary key     |
|        `body`       |    text   |                                |
|      `user_id`      |  integer  | not null, indexed, foreign key |
|      `post_id`      |  integer  | not null, indexed, foreign key |
| `parent_comment_id` |  integer  |      indexed, foreign key      |
|     `created_at`    |  datetime |            not null            |
|     `updated_at`    |  datetime |            not null            |

* index on `user_id`, `post_id` & `parent_comment_id`
* `user_id` references `users` 
* `post_id` references `posts`
* `parent_comment_id` references `comments`
* users may comment text or photo/video

## `likes`
|   column_name   | data_type |             details            |
|:---------------:|:---------:|:------------------------------:|
|       `id`      |  integer  |      not null, primary key     |
|    `user_id`    |  integer  | not null, indexed, foreign key |
|  `likeable_id`  |  integer  | not null, indexed, foreign key |
| `likeable_type` |   string  |            not null            |
|   `created_at`  |  datetime |            not null            |
|   `updated_at`  |  datetime |            not null            |

* index on `user_id` & `likeable_id`
* `user_id` references `users` 
* `likeable_id` references `posts` or `comments`
* `likeable_type` values will be `Post` or `Comment`

## `connections`
|   column_name  | data_type |             details            |
|:--------------:|:---------:|:------------------------------:|
|      `id`      |  integer  |      not null, primary key     |
| `connector_id` |  integer  | not null, indexed, foreign key |
| `connected_id` |  integer  | not null, indexed, foreign key |
|   `accepted`   |  boolean  |    not null, default: false    |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |

* index on `connector_id` & `connected_id`
* `connect_id` & `connected_id` both reference `users`

## BONUS
## `tags`
|   column_name   | data_type |             details            |
|:---------------:|:---------:|:------------------------------:|
|       `id`      |  integer  |      not null, primary key     |
|   `tagged_id`   |  integer  | not null, indexed, foreign key |
|  `taggable_id`  |  integer  | not null, indexed, foreign key |
| `taggable_type` |   string  |            not null            |
|   `created_at`  |  datetime |            not null            |
|   `updated_at`  |  datetime |            not null            |

* index on `tagged_id` & `taggable_id`
* `tagged_id` references `users`
* `taggable_id` references `posts` or `comments`
* `taggable_type` values will be `post` or `comment`