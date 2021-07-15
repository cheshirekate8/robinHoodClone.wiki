# API Documentation

## API-Routes

This web app uses the following routes to dynamically update the page to create a single page app feel for the user for specific features.

### Users

- An unregistered user can signup for an account via Signup Modal

  - `POST /signup`

- A registered user can login via a Login Modal.

  - `POST /login`

- A logged in user can logout to keep their information secure.

  - `POST /logout`

### Watches

- A logged in user may see all watches they have added to their watchlist, add a new stock, or delete a stock from that list.

  - `GET /users/userId/watches`
  - `POST /users/userId/watches`
  - `DELETE /watches/watchId`

### Transactions

- A logged in user may see their own transaction history, and they may post a new transaction. The users balance is updated upon transaction submission.

  - `GET /users/userId/transactions`
  - `POST /users/userId/transactions`
  - `PATCH /users/userId`