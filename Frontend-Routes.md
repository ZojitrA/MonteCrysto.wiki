Our components are organized as follows:
+ `Root`
  + `App`
    + (main component goes here)
    + `Footer`

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `StockIndex`
    + `StockIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `StockIndex`
    + `StockIndexItem`
  + `CryptoIndex`
    + `CryptoIndexItem`
+ `/stocks/buy`
  + `StockForm`
+ `/stocks/:stockId`
  + `StockShow`
+ `/stocks/:stockId/sell`
  + `StockForm`