### Registration
* As a USER, I can register for the application by entering my email, password, confirming my password, and choose the difficulty level
  * See a signup button that prompts inputs for username, email, password, confirm password, choose the difficulty level, and complete signup button
  * Enter a unique username
  * Enter an email
  * Enter a password
  * Enter a hashed password
  * See a 'Complete Signup' button
  * Redirects to user home upon successful registration validation
* At registration, I can choose my difficulty which affects my starting balance. Novice[$100,000] -- Advanced[$10,000] -- Expert[$1,000] -- Custom [Any Amount]
  * Select difficulty level from a dropdown menu: Novice, Advanced, Expert, Custom
  * User can enter any amount of starting money for Custom input

### Login
* As a USER, I can log into the application by entering my email or username and password, and be redirected to the user home page.
  * See a login button that prompts inputs for email/username, password
  * Enter an email
  * Enter a password
  * See a 'Login' button
  * Redirects the user to the user home page once they click the login button with the correct username/email and password

### Dashboard/Portfolio
* As a LOGGED IN USER, I can see a navbar on the top of the page consisting of the Zorro icon, a search bar, balance amount, portfolio amount and logout button
  * See a 'Logout' button on user home page
  * Ends user session and redirects to splash page once clicked
  * Be redirected to user dashboard when you click on Zorro icon
  * See a balance amount which will reflect the user's current balance that can be invested
  * See a portfolio amount which will reflect the user's gains/loss amount in real-time based on their invested stocks
* As a LOGGED IN USER, I can view my Dashboard with a summary of my assets/stock.
  * See a section located under the navbar which displays sections of all the stocks that the user has invested in
  * Be able to click each individual stock that renders details on selected stock
* As a LOGGED IN USER, I can individually view my asset/stock balance.
* As a LOGGED IN USER, I can buy and sell my stock.
  * See a 'Buy' button next to each stock that I currently have in my portfolio
  * Clicking 'Buy' will allow user to buy more of the selected stock
  * See a 'Sell' button next to each stock that I currently have in my portfolio
  * Clicking 'Sell' will allow user to sell the selected stock

### Stock Detail
* As a USER, I can view individual stock details
  * Click on my specific asset which will display the asset detail.
  * Click to buy the stock
  * If I own stock, I can click to sell my shares.

### Watchlist
* As a LOGGED IN USER, I can view my watchlist which will include stocks that I have saved.
  * See a section on the right side of the page with user's saved stock
  * Each stock will be a small display of the current price and spark chart of that stock

### Stock Search
* As a USER, I can search for real-time stock prices
  * Search for a specific stock in the search bar
  * Selecting a search stock will render details of the selected stock including