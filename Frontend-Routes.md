# User-facing Routes

## /welcome

This page is the landing page, users have the option to login or signup and will be redirected to their portfolio page upon successful form submission.

- `Get /welcome`

## /portfolio

This page displays a registered users portfolio. The user can view their watchlist and news stories about the companies they have purchased stock from.

- `GET /portfolio`

## /stocksymbol

This page displays specific information for a single stock. A user can purchase shares for this stock, view the history of this stock's prices, detailed information about the company, as well as news stories regarding this company and news stories specific to the companies symbol. They will also have access to key statistics and earnings data for this stock.

- `GET /stocksymbol`