```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        ticker: "Aapl",
        Company name: Apple,
        Market Cap: ...,
        Price: ...,
        Popularity: ...
      },
      2: {
        id: 2,
        ticker: "Googl",
        Company name: "Alphabet",
        Market Cap: ...,
        Price: ...,
        Popularity: ...
      },
      3: {
        id: 3,
        ticker: "Amzn",
        Company name: "Amazon",
        Market Cap: ...,
        Price: ...,
        Popularity: ...
      }
      76: {
          ...}
      87: {
          ...}
      ...  
    },
    users: {
      11: {
        id: 11,
        username: "wacum_eulb",
        portfolio: [1, 3, 87, 456],
        
      },
      25: {
        id: 25,
        username: "nacuot_eulb",
        portfolio: [23, 76, 345, 2, 89]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```