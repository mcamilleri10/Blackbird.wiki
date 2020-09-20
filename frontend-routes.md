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
* `/auth`
    * `NavBar`
      * `Search`
        * `SearchResults`
  * `/auth/users/:userId`
    * `PortfolioComponent`
    * `PortfolioSideBarComponent`
      * `ShareIndex`
      * `WatchlistForm`
      * `WatchlistIndex`
    * `NewsIndex`
  * `/auth/companies/:companyId`
    * `CompanyComponent`
    * `ShareForm`
  * `/auth/watchlists/:watchlistId`
    * `WatchlistComponent`
    * `WatchlistIndex`