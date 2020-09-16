# Frontend Routes
Components are organized as follows:
  * `Root`
    * `App`
      * `NavBar`
      * (main component(s) go here)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`. 
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `PortfolioComponent`
  * `ShareIndex`
  * `WatchlistForm`
  * `WatchlistIndex`
  * `NewsIndex`
* `/companies/:companyId`
  * `CompanyComponent`
  * `ShareForm`
* `/watchlists/:watchlistId`
  * `WatchlistComponent`
  * `WatchlistIndex`