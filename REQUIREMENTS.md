# Expense Tracker API Requirements

## 1. Purpose

The backend API will help individual users record personal expenses and income, then understand their financial activity through reports.

The primary MVP success criterion is reliable expense recording. Income recording and spending analysis are supporting priorities.

This project delivers the backend API only. It does not deliver a web, mobile, or other client application.

This document defines the user workflows, business rules, and API capabilities that the backend must support. It does not prescribe how the requirements should be implemented.

## 2. Users And Access

- The MVP supports individual users only.
- Each user can access only their own profile, expenses, income, categories, and reports.
- There are no shared accounts, household accounts, team accounts, or administrative users.
- Registration requires:
  - Email address
  - Password of at least eight characters
  - Display name
  - Preferred currency
  - Timezone
- Preferred currency must be selected from the supported fixed list: USD, EUR, GBP, BRL, MXN, or CAD.
- A user has one currency for their account. Currency cannot be changed after registration in the MVP.
- Email verification is not required before using the application.
- Users must be able to register, sign in, sign out, request password recovery, reset a forgotten password through email, and change their password while signed in.
- Users must be able to view and edit their display name.
- Account deletion is not supported in the MVP.

## 3. Transaction Model

Expenses and income are separate transaction types and separate API resources.

### 3.1 Transaction Fields

Each expense and income record must support:

- Positive amount with exactly two decimal places
- Date and time
- Optional category
- Optional description or notes

The transaction uses the user account's fixed currency. Currency is not independently selected or changed on each transaction, but API responses must identify the user's currency alongside monetary amounts.

The following are not part of the MVP transaction model:

- Merchant or payee
- Payment account or method
- Tags
- Receipts or attachments
- Location

### 3.2 Transaction Rules

- Amounts must be greater than zero.
- Amounts with more than two decimal places are invalid.
- Date and time are required and interpreted in the user's timezone.
- Future-dated transactions are allowed.
- Future-dated transactions appear in lists and reports immediately according to their transaction date.
- A transaction may have no category.
- Users may remove a category from an active transaction during editing.
- An expense may use only an expense category; an income record may use only an income category.
- Unknown or inaccessible categories must be rejected.
- Expenses and income are entered one record at a time.

### 3.3 Transaction Deletion

- Deleting a transaction is a soft deletion.
- Deleted transactions are excluded from normal lists and all reports.
- Deleted transactions cannot be edited or restored by users.
- Deleted transactions are retained indefinitely.
- The MVP does not provide a deleted-items view, transaction recovery, or a change history.

## 4. Categories

- Users start with no default categories.
- Categories are user-created and are separate for expenses and income.
- A category requires:
  - Non-empty name
  - Permanent transaction type: expense or income
  - Six-digit hexadecimal color in the form `#RRGGBB`
- Category names must be unique within the same transaction type.
- Category names are case-sensitive, so `Food` and `food` are different names.
- Expense and income categories may have the same name.
- A category's transaction type cannot be changed after creation.
- Categories can be viewed, created, edited, and deleted.
- Category deletion is a real deletion, not a soft deletion.
- If a category has associated transactions, deletion must require the user to choose one of these outcomes:
  - Make the associated transactions uncategorized.
  - Soft-delete the associated transactions.
- When associated transactions are deleted through category cleanup, they follow the normal transaction soft-deletion rules.
- A new category may reuse the name and transaction type of a deleted category.

## 5. Reports

Reports use active transactions only. Deleted transactions never contribute to totals, breakdowns, trends, or percentages.

### 5.1 Report Periods And Filters

- The default report period is the current calendar month.
- Users may provide a custom start and end date instead.
- Both boundary dates are inclusive.
- Reports must support filtering by:
  - Expense, income, or both transaction types
  - One or more categories
  - Uncategorized transactions
  - Amount range
- Uncategorized transactions must be includable or excludable through a report filter.
- If no transactions match, the report returns zero totals and empty breakdowns.
- Reports do not compare two periods in the MVP.

### 5.2 Required Report Types

The API must provide:

- Totals for expenses and income separately
- Net amount calculated as income minus expenses
- Category breakdowns for expenses and income separately
- Trends over time

Category breakdowns must include, where applicable:

- Category identifier
- Category name
- Category color
- Transaction count
- Amount total
- Percentage of the relevant total
- A separate uncategorized row

If the relevant total is zero, percentage values are zero percent.

For trends, the user must be able to choose the metric: expenses, income, or net amount. The user must also be able to choose the grouping: day, week, month, or year.

Each trend period must provide an amount total and transaction count. Net trends must provide the net amount for the period.

## 6. API Requirements

All personal data operations require authentication. The public authentication operations are registration, sign-in, and starting password recovery. Completing password recovery is available through the recovery mechanism.

The API action matrix below defines the required capabilities without prescribing endpoint paths or implementation details.

| API area | Required actions |
| --- | --- |
| Authentication | Register, sign in, sign out, request password recovery, reset password, change password |
| Profile | View profile, edit display name, view fixed currency and timezone |
| Expenses | Create, retrieve, update, list, filter, sort, paginate, and soft-delete expenses |
| Income | Create, retrieve, update, list, filter, sort, paginate, and soft-delete income |
| Categories | List, create, retrieve, update, and hard-delete categories, including associated-transaction cleanup decisions |
| Reports | Request totals, category breakdowns, and trends with the required periods, metrics, and filters |

### 6.1 Transaction List APIs

Expense and income list APIs must support:

- Date-range filtering
- Category filtering with multiple categories
- Explicit filtering for uncategorized records
- Amount-range filtering
- Newest-first and oldest-first transaction-date sorting
- Highest-amount-first and lowest-amount-first sorting
- Most-recently-created and oldest-created sorting
- Paged results

When no date filter is supplied, the list covers all active history, subject to pagination.

Paged responses must provide:

- Current page
- Page size
- Total matching records
- Total pages
- Whether another page is available

Text search by description or notes is not required.

### 6.2 API Response Information

Transaction responses must include:

- Transaction data
- The user's currency
- Category identifier and category details when a category exists, including name, type, and color
- An explicit indication when the transaction is uncategorized

Validation responses must clearly identify invalid requests, including missing required fields, invalid amounts, excessive decimal precision, missing date/time, wrong category type, and unknown categories.

## 7. API Consumer Expectations

- API request and response contracts must be clear and consistent for any authorized client.
- Totals and reports must accurately follow the rules in this document.
- Validation responses must clearly explain rejected requests to API consumers.
- Transaction list APIs must provide the filtering, sorting, pagination, and pagination metadata defined above.
- Personal data must remain isolated to its owning user in every API area.
- The API should respond reliably during normal use.
- There are no numeric performance or availability targets defined for the MVP.

## 8. MVP Exclusions

The following are explicitly out of scope for the MVP:

- Budgets, spending limits, budget alerts, or savings goals
- Bank, cash, card, wallet, or account-balance tracking
- Multiple currencies per user or currency conversion
- Recurring transactions, installments, or reminders
- Merchant, payment-method, tag, location, receipt, or attachment tracking
- Data import or export
- Household, team, or other shared access
- Third-party integrations
- Web, mobile, or other client applications
- User-interface, visual-design, and client-specific accessibility requirements
- Notifications other than the password-recovery email capability
- Transaction or category recovery
- Transaction change history or audit history
- Text search
- Account deletion
- Tax preparation features
- Administrative APIs
