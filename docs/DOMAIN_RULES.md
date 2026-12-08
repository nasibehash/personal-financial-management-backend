# SpendWise Domain Rules

## 1. Account Balance

- `OpeningBalance` represents the initial amount recorded when an account is created.
- `Balance` represents the current amount recorded for an account.
- For bank accounts, such as Chequing and Savings, a positive balance represents available funds.
- For credit card accounts, a positive balance represents outstanding debt.
- Both `OpeningBalance` and `Balance` must be zero or greater.


## 2. Account Operations

- `Deposit(amount)` is used to add funds to bank accounts, such as Chequing , Savings , DigitalWallet , Cash , and Investment.
- `Withdraw(amount)` is used to remove funds from chequing , savings , digital wallet , cash , and investment accounts. A withdrawal must not exceed the available balance.
- Investment accounts support `Deposit(amount)` and `Withdraw(amount)`. The `Balance` represents the amount recorded in SpendWise and does not necessarily reflect the current 
  market value of investments. 
- Investment trading and market-value calculations are outside the current scope.
- `PayCreditCard(amount)` is used to pay outstanding credit card debt and decreases the credit card balance.
- A credit card purchase increases the outstanding credit card balance.
- All operation amounts must be greater than zero.
- Account operations must respect the account type and must not allow the balance to become negative.
- **Note:** These rules describe the implemented behavior. Changes should be agreed with the team.


## 3. Transaction Rules

- A transaction must belong to a user.
- The transaction amount must be greater than zero.
- An Income transaction must have a destination account and must not have a source account.
- An Expense transaction must have a source account and must not have a destination account.
- A Transfer transaction must have both a source account and a destination account.
- A transaction cannot have the same source and destination account.
- The source and destination accounts must belong to the transaction's user.
- A transaction date cannot be in the future.
- Income increases the destination account balance.
- Expense decreases the source account balance.
- Transfer decreases the source account balance and increases the destination account balance.
- Account balances must be updated consistently with the transaction.
- A transaction must not cause an account balance to become negative, except where the account type explicitly permits it under the agreed domain rules.
- Deleting a transaction must restore the balances of the accounts it affected: the destination is debited and the source is credited, with the direction reversed for credit cards.
- A transaction cannot be deleted if restoring the balances would break a rule, for example when the money has already been spent or the credit card debt has already been paid off.

## 4. Budget Rules

- A budget must belong to a user and a category.
- The budget amount must be greater than zero.
- The budget start date must be earlier than its end date.
- A budget applies to expenses associated with its category during its defined date range.
- Budget spending is calculated from the user's expense transactions associated with the budget category within the budget period.
- Income and transfer transactions do not count toward budget spending.
- A budget does not prevent a user from making an expense that exceeds the budget amount.
- A budget may be exceeded, but the application should be able to identify and report the over-budget amount.

## 5. Financial Goal Features

### Goals
- A goal must belong to a user.
- The goal name must not be empty and cannot exceed 100 characters.
- The target amount must be greater than zero and in USD.
- The target date must be in the future, based on the user's local date.
- An archived goal cannot be updated.

### Contributions
- A contribution allocates money to a financial goal and is held in an account chosen by the user (`accountId`).
- The contribution amount must be greater than zero, in USD, and cannot exceed the amount still missing to reach the goal target.
- The contribution date cannot be in the future.
- If a source account is provided (`sourceAccountId`), a transfer transaction is created from the source account to the holding account in the same save, and the contribution is linked to it.
- If no source account is provided, the money is already in the holding account and no transfer transaction is created.
- Archived goals cannot receive new contributions.

### Releases
- A release returns part of a contribution to an account.
- If the contribution was funded by a transfer, the release creates a reverse transfer from the holding account back to the original funding account in the same save. The user does not choose the destination.
- If the contribution had no transfer, the release only reduces the allocated amount and no transaction is created.
- The release amount must be greater than zero, in USD, and cannot exceed the remaining amount of that contribution.
- The release date cannot be before the contribution date or in the future.

### Allocation
- The remaining amount of a contribution is its amount minus the sum of its releases.
- The total saved amount of a goal is the sum of the remaining amounts of its contributions.
- Allocated money is tracked separately for each contribution and its releases.

### Archiving
- Archiving a goal automatically releases the remaining amount of every contribution (reverse transfers go back to the original funding accounts) and then marks the goal as archived.
- An already archived goal cannot be archived again.
- Goal, contribution, and release history is preserved after archiving.

### Atomicity
- The release transfers, release records, and the archive operation succeed or fail together.
- If any part of the operation fails, none of its changes are committed.

## 6. Category Rules

- A category must belong to a user.
- A category name must not be null, empty, or whitespace.
- A category name must be trimmed before being stored.
- A category description is optional.
- A category description must not exceed 500 characters.
- A user must not have two categories with the same name and the same type (Income or Expense); a `409 Conflict` is returned.
- Default categories cannot be deleted.
- A category that is referenced by transactions or other financial records cannot be deleted; a `409 Conflict` is returned.
- Categories are used to classify transactions and organize budgets.

## 7. Recurring Transaction Rules

- A recurring transaction must belong to a user.
- The transaction name must not be null, empty, or whitespace.
- The transaction name must be trimmed before being stored.
- The transaction amount must be greater than zero.
- A recurring transaction must have at least one account.
- An Income recurring transaction must have a destination account and must not have a source account.
- An Expense recurring transaction must have a source account and must not have a destination account.
- A Transfer recurring transaction must have both a source account and a destination account.
- The source and destination accounts must not be the same.
- The source and destination accounts must belong to the recurring transaction's user.
- A category is optional. If provided, its ID must not be empty, and the category must belong to the recurring transaction's user.
- The start date cannot be in the past.
- The next occurrence date must be on or after the start date.
- If an end date is provided, it cannot be before the start date.
- If an end date is provided, the next occurrence date cannot be after the end date.
- The recurring frequency must be a valid RecurringFrequency value.
- Recurring transactions generate individual transactions according to their frequency and schedule.

### Updating Recurring Transactions

- Users can update the name, amount, source account, destination account, transaction type, category, frequency, and end date of a recurring transaction.
- The user ID cannot be changed.
- The start date cannot be changed through a normal update.
- Updated values must satisfy all existing recurring transaction business rules.
- The next occurrence date must remain consistent with the updated frequency and schedule.
- Updating a recurring transaction must not modify transactions that have already been generated.

## 8. Currency Rules

- The initial version of SpendWise supports **US Dollar (USD) only**.
- All monetary amounts throughout the application are expressed in USD.
- Every account must have a valid Currency value object.
- During the initial version, an account's currency must be USD.
- Account currency cannot be changed through normal account updates.
- Transactions must use the currency of their associated accounts. Since all accounts use USD, all transactions are expressed in USD.
- Transfers are allowed only between accounts using USD.
- Budget amounts and financial goal target amounts are expressed in USD.
- Goal contributions and releases are expressed in USD.
- Recurring transaction amounts are expressed in USD.
- Currency conversion and foreign exchange rates are outside the scope of the initial version.
- The application must preserve the currency-related design so that multi-currency support can be introduced in a future version.