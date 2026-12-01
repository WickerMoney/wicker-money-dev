---
sidebar_position: 11
description: The Reports plugin, a page that answers "where did the money go?" for a month, quarter or year, with what was left over, what was saved, your merchants and your largest purchases.
---

# Reports

**Reports** answers *where did the money go, and how am I doing?* for a stretch of
time you choose. It shows what came in, what went out, what was left over and what
you saved, each against the period before, then the merchants you spent most at,
your biggest single purchases, and how many months your emergency fund would last.

*Added in 0.9.0, which is not released yet,* as a bundled plugin
(`wickermoney.reports`). It shows up as **Reports** in the main navigation. Like
every plugin, an owner can turn it off from [Settings → Plugins](./plugins); what
you set up in it is kept while it's off. It runs in a sandboxed frame, as the other
bundled plugins do, and works out its figures on the server. Its Share view has a
[page of its own](./reports-share).

## Choosing a period

Under **Period**, choose last month (the default, the first complete period to look
back on), this month, last or this quarter, last or this year, year to date, or a
custom range. Each is compared with the same kind of period one step back: last
month with the month before, a quarter with the quarter before. Year to date is
compared with the same days of the year before. A custom range is compared with
the range of equal length just before it. For a custom range you give the first and
last day, and the last day is included. A range can be at most 1,830 days (five
years); a longer one is refused, with the field named.

"Today" is yours, from your time zone setting (UTC if there is none).

## The views

A row of buttons at the top switches between five views.

### Summary

- **Income, Spending, Debt payments, Left over and Saved,** each with its change
  from the period before in words ("up $50.00 (+5.0%) from March 2026").
- **By month,** one row for each month in the period.
- **Spending by category,** with the previous period beside it and the change.
- **Your Savings and Emergency fund accounts and any Sinking funds,** as set up
  under [Setup](#setup).
- **Runway,** how many months the emergency fund would last (below). When you have
  no Emergency fund account the page says so and points to Setup. When left over is
  negative, it says how much of the shortfall left a savings account.

### Merchants

Spending grouped by business. `SQ *BLUE BOTTLE #12` and `Blue Bottle Coffee` become
one group: store numbers and payment-processor prefixes are removed and the case is
ignored. Your own aliases come next, and **suggested merges** are offered for groups
that look like the same business: names that differ only in spacing, names where
one is the other followed by more words, and, for names of eight characters or
more, names that differ by one letter. You accept them one at a time, and each
accepted merge is saved as an exact alias you can remove under Setup. **Your stored
transactions are never changed.** The largest 100 groups are shown.

### Largest purchases

The biggest single purchases of the period: 5, 10, 20 or 50 (10 by default), with a
switch to leave out purchases matched to a [recurring item](./recurring-items), so
that bills don't crowd out the rest. A split transaction appears once for each
line, in that line's category. Transfers, debt payments and refunds are left out.

### Share

A picture of the period to post. See [Reports: the Share view](./reports-share).

### Setup

What each account and category is for, and your merchant aliases.

- **Accounts.** A savings account counts as **Savings** by default. Any other
  account has no role, so it is **not counted as saved until you give it one**: a
  checking account is not savings unless you say so. The roles are Savings,
  Emergency fund and Sinking fund. A card, loan or investment account can't have a
  role.
- **Categories.** A category counts as everyday spending unless you mark it
  **Debt payment**. Income and transfer categories are not offered.
- **Aliases.** A name, whether it matches exactly or contains the text, and what to
  show it as. An exact alias beats a contains alias; among contains aliases the
  longest wins. You can have 200.

Choosing "default" for a role removes the stored choice.

## What the numbers mean

These are the decisions the figures rest on.

- **What counts.** Income, spending and debt payments use the same classification
  as the monthly summary in the rest of the app: a transaction's amount less its
  splits, plus each split in its own category, with transfers and transfer-kind
  categories left out. A refund on an expense category reduces spending.
- **Debt payments** are spending in a category you marked **Debt payment**. A
  transfer from checking into a loan or card account is **not** counted as a debt
  payment, because it is a transfer. If your payments are recorded as transfers,
  Debt payments will show nothing.
- **Saved** is the net change in the balance of your Savings and Emergency fund
  accounts over the period, from the balance at its start. Money moved between two
  counted accounts nets to zero. Money moved to or from a Sinking fund is shown as
  moved, so setting money aside for a known expense is not counted as saving twice.
  Money taken out is shown as "taken out": it is the money used to cover expenses.
- **Left over** is income less spending less debt payments. A switch removes what
  came out of Sinking funds from spending (never more than spending), for "how did
  I do apart from the expenses I saved up for?"
- **Runway** is your Emergency fund accounts' balance at the end of the period,
  divided by the average monthly spending plus debt payments over the twelve months
  before the period's end, transfers left out. Debt payments are included because
  they have to leave the fund every month. With less than twelve months of history
  it uses what there is and says it is partial; with less than 30 days there is no
  answer.

## What it cannot do

- **It does not read your bank.** Everything comes from the transactions in Wicker
  Money, so a month you have not imported is a month with nothing in it.
- **It does not guess your savings.** Until you give an account a role, only
  savings-type accounts count as saved.
- **It does not change anything it reads.** It writes only its own roles and
  aliases; merging two merchants is a label, not an edit.
- **No PDF, no household link and no net worth.** These are not built.
- **A transfer into a loan or card is not a debt payment** (above).

*Not verified:* the page with a screen reader (it is built for one: a live region
announces each result, controls stay focusable while a report loads and say "Still
working", and the whole page can be used from the keyboard, checked by script and
axe only).

## Your data and what the plugin can read

Your account and category roles and your merchant aliases are stored in the
plugin's own tables, under row-level security. They are in your [data
export](./erasing-data#export-first) (`accountRoles`, `categoryRoles` and
`merchantAliases`) and [erasing your data](./erasing-data) removes them. There is
no import yet. An account or category that has a role can't be deleted with a plain
delete: the message names it ("1 report role"); remove the role first.

The plugin reads your transactions, their splits, your categories, your accounts
and your recurring items (and their occurrences), read-only. That is the widest
read access of any bundled plugin, and every read stays under row-level security as
you. It cannot write to any of those tables, cannot read your category rules or
another plugin's tables, and the recurring items are read for one purpose: to tell
which purchases were bills, for the Largest purchases switch.

For the endpoints, see [API reference](../api/overview#reports).
