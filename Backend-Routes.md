## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user's information including the portfolio, watchlist and funds
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## stocks
* GET /api/stocks/:id - returns information on single stock

## portfolios
* GET /api/portfolios/:id - returns information on single portfolio
* POST /api/portfolios - create a portfolio
* PATCH /api/portfolios/:id - edit a portfolio
* DESTROY /api/portfolios/:id - remove a portfolio

## watchlists
* GET /api/watchlists/:id - returns information on single watchlist
* POST /api/watchlists - create a watchlist
* PATCH /api/watchlists/:id - edit a watchlist
* DESTROY /api/watchlists/:id - remove a watchlist

## Transaction
* GET /api/transactions/:id - returns information on single transaction
* POST /api/watchlists - create a transaction
