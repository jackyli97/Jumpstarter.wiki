# Postgres Database Schema

**`users`**
| column name     | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | primary key      |
| name            | str       | not null         |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| session_token   | string    | unique, not null |
| biography       | text      |                  |
| location        | string    |                  |

**projects**

| column name          | data type | details     |
|----------------------|-----------|-------------|
| title                | integer   | not null    |
| description          | text      | not null    |
| risks_and_challenges | text      | not null    |
| author_id            | string    | foreign key |
| amount_pledged       | int       | not null    |
| funding_goal         | int       | not null    |
| end_date             | date      | not null    |
| cateogry_id          | int       | foreign key |
| location             | str       | not null    |
| campaign             | text      | optional    |

**rewards**

| column name        | data type | details     |
|--------------------|-----------|-------------|
| id                 | integer   | primary key |
| project_id         | integer   | foreign key |
| title              | string    | not null    |
| description        | text      | not null    |
| estimated_delivery | date      | not null    |
| shipping_loc       | string    | not null    |
| cost               | int       | not null    |

**backings**

| column name | data type | details     |
|-------------|-----------|-------------|
| id          | integer   | primary key |
| backer_id   | integer   | foreign key |
| reward_id   | integer   | foreign key |

**categories**

| column name   | data type | details     |
|---------------|-----------|-------------|
| id            | integer   | primary key |
| category_name | string    | not null    |

