# Postgres Database Schema
______________________________________________________________________

## users
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| username  | string  | not null, unique, indexed  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| buying_power  | integer  | not null  |
| full_name  | string  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

## stock
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| current_user_id | integer | not null, indexed, unique |
| watchlist_id | integer | not null, indexed, unique|
| ticker_symbol | string | null null, unique, indexed |
| current_price/market_value | integer | not null |
| company_name | string | not null  |
| shares_purchased | integer | default : 0 |
| todays_volume | integer | not null |
| self_average_holding_cost | integer | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

## watchlist (joins table)
|column name|data type|details|
|---|---|---|
| stock_id | integer | not null, indexed, unique |
| watchlist_id | integer | not null, indexed, unique |

## watchlist
|column name|data type|details|
|---|---|---|
| id | integer | not null, index , unique|

## public_dashboard (potential joins table) (bonus)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| user_public_dashboard_id| integer | not null, indexed, unique|
| win / loss_percentage | integer | not null |
| user_about| text | 
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

## comments (bonus)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| public_dashboard_comments_id | integer | not null, indexed |
| user_comment | text | not null |


## portfolio (removed)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| user_portfolio_id | integer| not null, indexed  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |


## likes (bonus)
|column name|data type|details|
|---|---|---|
| id  | integer  | not null, primary key, indexed  |
| commenter_likes_id | integer | not null, indexed|
| liker_id | integer | not null, indexed|

