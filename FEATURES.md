# GradPlan — Feature Overview

GradPlan is a single-user personal finance planner: a plan for what *should* happen each
month (income, expenses, installments, subscriptions, savings goals, budgets) plus a real
transaction ledger for what *actually* happened, tied together on one dashboard. Everything
lives server-side in Postgres — there's no offline mode, and the app has exactly one account
per deployment (configured via env vars, no sign-up).

## Dashboard

- Tiles for monthly income, monthly expenses (with a vs.-last-month comparison), net cash
  flow, and savings rate.
- **Last month in review** — money in/out, top spending categories, biggest single expense,
  with a link into the full Statement.
- **Where your money goes** — a category breakdown toggle between *planned* (from your
  recurring items) and *actual* (from logged transactions).
- **Due soon** — anything not linked to auto-pay that's coming up, with a one-click
  **Mark paid** that logs the transaction and advances its next date.
- Budget progress and recent activity at a glance.
- A **Get started** checklist for empty accounts (add an account → income → expense →
  savings goal → first transaction), or **Load sample data** to explore with realistic
  numbers.

## Accounts & the transaction ledger

- **Accounts** — bank accounts, wallets, credit cards. Each shows current balance; the
  view totals cash, credit owed, overall balance, and net worth over time.
- **Balance adjustment** — reconcile an account to its real-world balance; GradPlan logs
  the delta as a transaction (filed under "Adjustment" or any category you choose) instead
  of silently overwriting the balance, so the ledger stays the single source of truth.
- **Transactions** — the full ledger, with keyword search (multi-word AND matching, quoted
  phrases, `-exclude` terms), category chips, and an account filter. A quick-add is
  reachable from anywhere (top-bar **+ Log**, mobile **+**, or the `n` shortcut) with
  amount-first entry, category chips for your most-used categories, Today/Yesterday date
  buttons, description autocomplete, and "Save & add another" for logging a batch.
- **Transaction types** — Expense, Income, Transfer (between your own accounts), Savings
  (contribute to / withdraw from a goal), and Debt (lend, borrow, or repay).
- Deletes are undoable — every delete shows a temporary **Undo** button.

## Planning tools

- **Income** — sources at any frequency (weekly → yearly), normalized to a monthly figure;
  optionally linked to an account for auto-deposit.
- **Expenses** — recurring costs by category, each shown as a share of total spend; paired
  with **Budgets** (a monthly limit per category, tracked against actual spending).
- **Installments / loans** — principal, term, APR, start date → auto-computed monthly
  payment, remaining balance, lifetime interest, payoff date, and progress, with proper
  amortization when interest applies.
- **Subscriptions** — recurring services with billing cycle, monthly-equivalent cost, and a
  next-renewal countdown.
- **Savings goals** — optional target and deadline; log contributions/withdrawals and watch
  progress and projected completion date update live.
- **Debts** — money owed to you or by you, per person, independent of account balances.
- All recurring amounts are stored in their original frequency and converted to monthly
  only at display time — nothing is pre-rounded or silently converted.

## Auto-pay & recurring catch-up

Linking an income, expense, subscription, or installment to an account makes GradPlan post
it automatically as each due date arrives (a server-side catch-up pass advances the item's
next date and posts the matching transaction). Anything left unlinked instead surfaces under
**Due soon** with a manual **Mark paid** action.

## Statement (reporting)

A period report — This month, Last month, a quarter, a year, or a custom range, with
month-by-month `‹ ›` stepping. Filterable by account, type, category, or keyword search
(same syntax as the ledger). Filtering by account turns it into a single-account statement;
other filters hide rows and switch the view to filtered totals (running balance is suppressed
since hidden rows would have moved it). Export to CSV or print/save as PDF, and exports
respect whatever filters are active.

## Data management

Under **⚙ Data**:

- Export a full JSON backup or a CSV spreadsheet.
- Import a JSON backup (e.g. onto a new device).
- Print/save the current view as a PDF.
- Load sample data, or erase everything.
- Changing the display currency only changes the symbol shown — it never converts stored
  amounts.

## Auth & security

Single user, no `users` table — credentials come from env vars (`AUTH_USERNAME`,
`AUTH_PASSWORD_HASH` via argon2). Sessions are a JWT in an httpOnly cookie with a 30-day
sliding expiry. Login attempts are throttled per IP (10 failures / 15 min), persisted in the
database so the throttle survives across serverless instances. Rotating `JWT_SECRET` signs
every session out at once; logout alone only clears the local cookie.

## Appearance & shortcuts

- Light/dark **theme** toggle.
- **Effects** toggle between the full neon visual style and a calmer, subtler one
  (remembered per device).
- Installable as a PWA (home screen / desktop) — there's deliberately no service worker,
  since the app is online-only by design.
- Keyboard shortcuts: `n` to log a transaction, `/` to focus keyword search, and `g` then
  `d` / `t` / `a` / `s` to jump to Dashboard / Transactions / Accounts / Statement.

## Calculation engine

All financial math (frequency normalization, amortization, goal projections, dashboard
summaries, DTI/savings-rate health indicators) lives in a pure, DOM-free module
(`public/js/calc.js`) with its own unit test suite — the only part of the codebase currently
under automated test.
