HTML
***
* GET/ StaticPagesController#root

API Endpoints
***
## stock
* **GET /api/stocks/:id** - return single stock information based on id of stock (stock search feature)
* **POST and DELETE stocks from currentUser

## users
* **POST /api/users** - sign up feature saves new username, email, password into database schema

## session
* **POST /api/session** - log in existing user
* **DELETE /api/session** - log out existing user

## watchlist
* **GET /api/watchlist/:id** - show current_user watchlist
* **POST /api/watchlist/:id - Post new watchlist to current user 
* **DELETE /api/watchlist/:id - DELETE watchlist stock from currentuser