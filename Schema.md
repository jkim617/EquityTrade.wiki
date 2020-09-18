## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## stocks

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| ticker      | string    | not null, unique      |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## portfolios

| column name | data type | details               |
|-------------|-----------|-----------------------|
| stock_id    | integer   | not null              |
| user_id     | integer   | not null, indexed     |
| num_shares  | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## watchlists

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| user_id     | integer   | not null, indexed     |
| title       | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## watchlist joins table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| stock_id    | integer   | not null              |
| watchlist_id| integer   | not null, indexed     |





