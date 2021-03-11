HTML
***
* GET/ StaticPagesController#root

API Endpoints
***
## stock
* **GET /api/stock/:id** - return single stock information based on id of stock (stock search feature)
* **GET /api/users/:userId/stock/:stockId** - return stock information for specific user

## users
* **POST /api/users** - sign up feature saves new username, email, password into database schema

## session
* **POST /api/session** - log in existing user
* **DELETE /api/session** - log out existing user

## watchlist
* **GET /api/watchlist/:id** - show current_user watchlist