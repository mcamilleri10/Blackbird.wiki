## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns a users' dashboard/portfolio

### `shares`
* `GET /api/users/:id/shares` - return shares owned by a user
* `POST /api/users/:id/shares` - buy shares
* `PATCH /api/users/:id/shares:id` - sell some shares from a company
* `DELETE /api/users/:id/shares/:id` - sell all shares from a company

### `stocks`
* `GET /api/stocks/:id` - returns a companies' asset/detail page

### `watchlists`
* `GET /api/users/:id/watchlists` - returns all of a users' watchlists
* `GET /api/users/:id/watchlists/:id` - returns a watchlist
* `POST /api/users/:id/watchlists` - creates a watchlist
* `PATCH /api/users/:id/watchlists/:id` - edits a watchlist
* `DELETE /api/users/:id/watchlists/:id` - removes a watchlist