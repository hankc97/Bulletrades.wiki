* /
  * Homepage (Overview Platform information + Sign in and Sign up)
* /login
  * SessionForm
* /signup
  * SessionForm
* /portfolio
  * Main left Portfolio component
      * Contains Chart API
      * Swiping feature for current news
      * List of buttons that group stocks
      * News API 
  * /watchlist Watchlist Component 
      * Overflow Scrolling feature
      * Lists all stocks current user has added
      * Ability to POST and DELETE watchlist stocks
  * Stock Chart Visual Component ( buying power / win (loss) percentage ) 
* /stocks/:stockSymbol
  * current stock price
  * Stock Information Component
  * Stock Chart Visual Component
  * Ability to click on chart to open /stocks/${stock}/charts page for enhanced readability
