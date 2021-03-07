# Postgres Database Schema
______________________________________________________________________

## users
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| username  | string  | not null, unique, indexed  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| full_name  | string  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |