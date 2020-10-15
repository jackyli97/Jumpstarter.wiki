# Postgres Database Schema

**`users`**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | str       | not null, indexed        |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| biography       | text      |                           |
| location        | string    |                           |

  * index on `name, unique: true`
  * index on `email, unique: true`
  * index on `session_token, unique: true`

**`projects`**

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| id                   | integer   | not null, primary key          |
| title                | string    | not null                       |
| description          | text      | not null                       |
| risks_and_challenges | text      | not null                       |
| updates              | text      |                                |
| faq                  | text      |                                |
| author_id            | string    | not null, indexed, foreign key |
| amount_pledged       | int       | not null                       |
| funding_goal         | int       | not null                       |
| end_date             | date      | not null                       |
| cateogry_id          | int       | not null, indexed, foreign key |
| location             | str       | not null                       |

  * `author_id` references `users`
  * index on `author_id`
  * index on `category_id`
  * `category_id` references `categories`

**`comments`**

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| id                   | integer   | not null, primary key          |
| comment              | integer   | not null                       |
| project_id           | text      | not null, indexed, foreign_key |
| commenter_id         | text      | not null, indexed, foreign key |

**`rewards`**

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| id                 | integer   | not null, primary key          |
| project_id         | integer   | not null, indexed, foreign key |
| title              | string    | not null                       |
| description        | text      | not null                       |
| estimated_delivery | date      | not null                       |
| shipping_loc       | string    | not null                       |
| cost               | int       | not null                       |

  * `author_id` references `users`
  * index on `email, unique: true`
  * index on `session_token, unique: true`

**`backings`**

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| backing_amount   | integer   | not null, indexed, foreign key |
| backer_id        | integer   | not null, indexed, foreign key |
| reward_id        | integer   | not null, indexed, foreign key |

  * `backer_id` references `users`
  * `reward_id` references `rewards`

**`categories`**

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| category_name | string    | not null              |