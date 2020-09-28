# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns a users' dashboard/portfolio
* `PATCH /api/user/:id` - update user (update available_funds)

### `shares`
* `GET /api/shares/:id` - fetch shares owned
* `POST /api/companies/:id/shares` - buy shares (if no shares are owned from that company)
* `PATCH /api/shares/:id` - buy/sell some shares from a company
* `DELETE /api/shares/:id` - sell all shares from a company

### `companies`
* `GET /api/companies/:id` - returns a companies' asset/detail page
* `POST /api/companies` - add company to database

### `watchlists`
* `GET /api/watchlists/:id` - returns a watchlist
* `POST /api/users/:id/watchlists` - creates a watchlist
* `PATCH /api/watchlists/:id` - edits a watchlist
* `DELETE /api/watchlists/:id` - removes a watchlist