# Frontend Routes
Components are organized as follows:
  * `Root`
    * `App`
      * (main component(s) go here)

The following routes, defined in `App`, will render components between `NavBar` and `Footer`. 
* `/`
  * `SplashNavBar`
  * `Splash`
  * `SplashFooter`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `NavBar`
  * `PortfolioComponent`
  * `PortfolioSideBarComponent`
    * `ShareIndex`
    * `WatchlistForm`
    * `WatchlistIndex`
  * `NewsIndex`
* `/companies/:companyId`
  * `NavBar`
  * `CompanyComponent`
  * `ShareForm`
* `/watchlists/:watchlistId`
  * `NavBar`
  * `WatchlistComponent`
  * `WatchlistIndex`