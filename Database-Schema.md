| column name      | column name |  details                      |
|------------------|-------------|-------------------------------|
| id               | integer     | primary key, not null, unique |
| email            | string      | not null, unique              |
| password_digest  | string      | not null                      |
| session_token    | string      | not null                      |