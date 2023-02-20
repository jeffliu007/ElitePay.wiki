# API Routes

## Cards

- A logged in User may be able to create, read, update, or delete a card. The User should also be able to get both all cards or a specific card by cardId
  - GET /api/dashboard/ (dashboard will show all cards)
  - GET /api/dashboard/cards/:cardId
  - POST /api/dashboard/cards
  - PUT /api/dashboard/cards/:cardId
  - DELETE /api/dashboard/cards/:cardId

## Transactions

- A logged in User may be able to create, read, update, or delete a transaction. The user should also be able to get both all transactions or a specific transaction by transaction Id
  - GET /api/dashboard/transactions
  - GET /api/dashboard/transactions/:transactionId
  - POST /api/dashboard/transactions
  - PUT /api/dashboard/transcations/:transactionId
  - DELETE /api/dashboard/transactions/:transactionId
