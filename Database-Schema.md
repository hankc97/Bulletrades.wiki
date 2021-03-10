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
* User has_one public_portfolio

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
| watchlist_id | integer | not null, indexed, unique|
| ticker_symbol | string | null null, unique, indexed |
| current_price/market_value | integer | not null |
| company_name | string | not null  |
| shares_purchased | integer | default : 0 |
| todays_volume | integer | not null |
| self_average_holding_cost | integer | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* stock belongs_to private_portfolio
* stock belongs_to watchlist

## public_dashboard (potential joins table)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| user_public_dashboard_id| integer | not null, indexed, unique|
| win / loss_percentage | integer | not null |
| user_about| text | 
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* public_dashboard has_one watchlist
* public_dashboard belongs_to one user

## watchlist(potential joins table)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| public_dashboard_watchlist_id| integer | not null, index , unique|
* watchlist has_many stocks
* watchlist belongs_to public_dashboard


## comments
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| public_dashboard_comments_id | integer | not null, indexed |
| user_comment | text | not null |
* comment belongs_to public_dashboard
* comment has_many likes


## likes
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| commenter_likes_id | integer | not null, indexed|
| liker_id | integer | not null, indexed|
* likes belong_to user
* likes belongs_to commenter

