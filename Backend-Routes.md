

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/user/:id` - returns the user portfolio of stocks and the stock search feature, and links to watch lists
+ `POST /api/users` - sign up


### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `watchlists`
+ `GET /api/id/watchlists` - returns all of a particular user's watchlists
+ `GET /api/watchlist/:id` - returns particular watchlist and its information
+ `POST /api/watchlist` - creates new watchlist
+ `PATCH /api/watchlist/:id` - 
+ `DELETE /api/stocks/:id` - remove a stock from watchlist or portfolio

### `stocks`
+ `GET /api/stocks` - returns relevant stocks (filtered by `data`/`params`)
+ `GET /api/stock/:id` - returns particular stock and its information
+ `POST /api/stock` - subscribes current user to a stock
+ `PATCH /api/stocks/:id` - edit a subscribed stock's notes and possibly create notifications based on stocks price
+ `DELETE /api/stocks/:id` - remove a stock from watchlist or portfolio

### `CryptoCurrencies`
+ `GET /api/currencies` - returns all 16 supported currencies (filtered by `data`/`params`)
+ `GET /api/currency/:id` - returns particular currency and its information
+ `POST /api/currency` - subscribes current user to a currency
+ `PATCH /api/currency/:id` - edit a subscribed currency's notes and possibly create notifications based on stocks price
+ `DELETE /api/currency/:id` - remove a currency from watchlist or portfolio
