

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/user/:id` - returns the user portfolio of stocks and the stock search feature, and links to watch lists
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `stocks`
+ `GET /api/stocks` - returns relevant stocks (filtered by `data`/`params`)
+ `GET /api/stock/:id` - returns particular stock and its information
+ `POST /api/stock` - subscribes current user to a stock
+ `PATCH /api/stocks/:id` - edit a subscribed stock's notes and possibly create notifications based on stocks price
+ `DELETE /api/stocks/:id` - remove a stock from watchlist or portfolio


