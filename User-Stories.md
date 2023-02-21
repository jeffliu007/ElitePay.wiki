## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Cards 

### Create Debit Card

* As a logged in user, I want to be able to create new debit cards.
  * When I'm on the `/dashboard/cards` page:
    * I can create and submit a new debit card.
      * So that I can become eligible to send or receive payments on the site.

### Viewing Debit Cards

* As a logged in user, I want to be able to view all my created cards.
  * When I'm on the `/dashboard/cards` page:
    * I can view all my created cards.
      * So that I can view all my different cards and choose one to use.

* As a logged in user, I want to be able to view a specific card and its associated information.
  * When I'm on the `/dashboard/cards/:cardId` page:
    * I can view the content of the card including the card number.
      * So that I can view and choose the specific card I want.

### Updating Debit Cards

* As a logged in user, I want to be able to edit my debit cards by clicking an Edit button associated with the card anywhere that the card appears.
  * When I'm on the `/dashboard/cards/:cardId` page:
    * I can click "Edit" to make permanent changes to card I have created.
      * So that I can fix any errors I make or generate a new card number.

### Deleting Debit Cards

* As a logged in user, I want to be able to delete my cards by clicking a Delete button associated with the card anywhere that the card appears.
  * When I'm on the `/dashboard/cards` page:
    * I can click "Delete" to permanently delete a card I have created.
      * So that I can easily delete expired cards.

## Transactions

### Create Transaction

* As a logged in user, I want to be able to create a new transaction.
  * When I'm on the `/dashboard/transactions page:
    * I can create and submit a new transaction.
      * So that I can send or receive money.

### Viewing Transactions

* As a logged in user, I want to be able to view all my created transactions.
  * When I'm on the `/dashboard/transactions page:
    * I can view all my created transactions.
      * So that I can view all my transactions in one place.

* As a logged in user, I want to be able to view a specific transaction and its associated information.
  * When I'm on the `/dashboard/transactions/:transactionId` page:
    * I can view the content of the transaction like the user's message or the amount.
      * So that I can view and choose the specific transaction I want to view.

### Updating Transactions

* As a logged in user, I want to be able to edit my transactions by clicking an Edit button associated with the transaction anywhere that the transaction appears. A user will be allowed to update a transaction as long as it has not been completed by the other party and all data will be able to be updated.
  * When I'm on the `/dashboard/transactions/:transactionId` page:
    * I can click "Edit" to make permanent changes to the transaction I have created.
      * So that I can fix any errors I make before a user sees it.

### Deleting Transactions

* As a logged in user, I want to be able to delete my transactions by clicking a Delete button associated with the transaction anywhere that the transaction appears, a user should only be able to delete a transaction if it has not been completed already by the other party.
  * When I'm on the `/dashboard/transactions` page:
    * I can click "Delete" to permanently delete a transaction I have created.
      * So that I can easily delete a pending transaction made by mistake.

