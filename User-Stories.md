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

## Transcations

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

* As a logged in user, I want to be able to edit my transactions by clicking an Edit button associated with the transaction anywhere that the transaction appears.
  * When I'm on the `/dashboard/transactions/:transactionId` page:
    * I can click "Edit" to make permanent changes to the transaction I have created.
      * So that I can fix any errors I make before a user sees it.

### Deleting Transactions

* As a logged in user, I want to be able to delete my transactions by clicking a Delete button associated with the transaction anywhere that the transaction appears.
  * When I'm on the `/dashboard/transactions` page:
    * I can click "Delete" to permanently delete a transaction I have created.
      * So that I can easily delete a pending transaction made by mistake.

