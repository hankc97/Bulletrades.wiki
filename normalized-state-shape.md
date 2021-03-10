### {
###   entities: {
###     users: {
###       1: {
###         id: 1,
###         username: "henry chop",
###       },
###       2: {
###         id: 2,
###         body: "Yuki Jojo",
###       }
###     },
###     private_portfolio: {
###       11: {
###         id: 11,
###         user_private_portfolio_id: 1,
###         buying_power: 25000,       
###       },
###     },
###     stock: {
###       33: {
###         id: 33,
###         stock_id: 11,
###         watchlist_id: 25,
###         ticker_symbol: "TSLA",
###         current_price: 670,
###         company_name: "Tesla",
###         shares_purchased: 4,
###         todays_volume: 1100,
###         self_average_holding_cost: 670,
###       }
###     },
###     watchlist: {
###        25 : {
###           id: 25,
###           public_dashboard_watchlist_id: 70,
###        },
###     },
###     public_dashboard: {
###        70 : {
###           id: 70,
###           user_public_dashboard_id: 1,
###           win/loss_percentage: 60,
###           user_about: "I am henry chop!",
###   },
###   ui: {
###     loading: true/false,
###     modal: true/false
###   },
###   errors: {
###     login: ["Incorrect username/password"],
###     userLoginForm: ["user and password cannot be blank"],
###   },
###   session: { currentUserId: 1 }
### }