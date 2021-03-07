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
* User has_one private_portfolio


## private_portfolio
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| user_private_portfolio_id | integer| not null, indexed  |
| buying_power  | integer  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* private_portfolio belongs_to One User
* private_portfolio has_many stocks

## stock
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| stock_id | integer | not null, indexed, unique |
| ticker_symbol | string | null null, unique, indexed |
| current_price/market_value | integer | not null |
| company_name | string | not null  |
| shares_purchased | integer | default : 0 |
| todays_volume | integer | not null |
| self_average_holding_cost | integer | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* stock belongs_to private_portfolio

## public_dashboard
|column name|data type|details|
|---|---|---|
| 






