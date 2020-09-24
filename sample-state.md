```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "reallycoolusername",
        firstName: "Fela",
        lastName: "Kuti",
        email: "felakuti@gmail.com",
        availableFunds: 200.00,
        watchlistIds: [1, 2],
        sharesOwned: [4, 5, 9, 10, 22]
      }
      2: {
        id: 2,
        username: "wowthisisaagreatusername",
        firstName: "John",
        lastName: "Prine",
        email: "johnprine@gmail.com",
        availableFunds: 500.00,
        watchlistIds: [3],
        companySharesOwned: []
      }
    }
    shares: {
      1: {
        id: 1,
        userId: 1,
        companyId: 'AAPL',
        numSharesOwned: 12,
        totalCost: 1875
      }
      2: {
        id: 2,
        userId: 1,
        companyId: 'TSLA',
        numSharesOwned: 3,
        totalCost: 429
      }
    }
    companies: {
      AAPL: {
        name: "Apple",
        symbol: "AAPL",
        delayedPrice: 143.08,
        delayedSize: 200,
        delayedPriceTime: 1498762739791,
        high: 143.90,
        low: 142.26,
        change: -1.67,
        changePercent: -0.01158,
        openPrice: 142.52,
        week52High: 159.65,
        week52Low: 93.63,
        totalVolume: 33547893,
        processedTime: 1498763640156,
        description: "...descriptive paragraph...",
        sector: "Electronic Technology",
        ceo: "Timothy Donald Cook",
        employees: 137000,
        headquarters: "Cupertino, California",
        founded: 1976,
        marketCap: 1751627174400,
        priceEarningsRatio: 34.05,
        dividendYield: 0.57,
        averageVolume: 228310000,
        historicalData: {
          range: "1m",
          data: [
            {
              date: "2017-04-03",
              open: 143.1192,
              high: 143.5275,
              low: 142.4619,
              close: 143.1092,
              volume: 19985714,
              uOpen: 143.1192,
              uHigh: 143.5275,
              uLow: 142.4619,
              uClose: 143.1092,
              uVolume: 19985714,
              change: 0.039835,
              changePercent: 0.028,
              label: "Apr 03, 17",
              changeOverTime: -0.0039
            }, {
              ...
            }
          ]
        }
      }
    }
    watchlists: {
      1: {
        id: 1,
        name: 'Really Cool Watchlist',
        userId: 1,
        companyIds: ['TTD', 'SNE', 'MSFT', 'AMZN']
      }
      2: {
        id: 2,
        name: 'Another Really Cool Watchlist',
        userId: 1,
        companyIds: ['AAPL', 'TSLA', 'PTON']
      }
    }
  }
  ui: {
    loading: true/false,
    theme: light/dark
  }
  errors: {
    login: ["Incorrect username or password"],
    signup: ["A user with this email already exists"],
    stockSearch: ["Unknown symbol provided"],
    stockBuy: ["Rejected: Insufficient funds"]
  }
  session: { 
    currentUserId: 2 
  }
}

```