---
sidebar_position: 10.3
description: Telling a debt where its payments are recorded so its balance follows them, what is counted, what is not, and what to check before trusting the estimate.
---

# Debt payoff: balance from payments

Normally a debt's balance in [Debt payoff](./debt-payoff) is the number you
typed, and it stays that way until you type another. You can instead tell a debt
where its payments are recorded, and its balance becomes an **estimate**: the
balance you set, plus the interest since, less the payments made since.

*Added in 0.9.0, which is not released yet.* A debt you don't change works
exactly as before.

## Setting it up

Open the debt's [own page](./debt-page) and find **Balance and payments**. Under
**Count payments from** choose:

| Choice | What it counts |
|---|---|
| **No source** | Nothing. The balance is the one you typed, with no tag, no date and no list of payments. This is how every existing debt starts |
| **A category (and optionally a merchant)** | Spending coded to a category, optionally only where the merchant text contains what you type, such as the lender's name. Matched the way [Reports](./reports) matches merchants |
| **A recurring bill** | The transactions matched to that bill's occurrences. See [Matching](./matching) |

The lists name who else already counts each category or bill ("also counted by
*another debt*"), so an overlap is a choice and not a surprise. A bill that has
ended is still listed, marked "ended". The category list is all your categories, and a
transfer between your own accounts is never counted, only spending coded to the
category.

Where a debt has a source, its balance in the list and on its page carries a tag,
**Estimated from *date***, the day the balance you set was true.

## How the estimate is worked out

The balance you set, with the day it was set (the **anchor**), plus the interest
since, less the payments counted since. Nothing is stored for the estimate and
nothing runs on a schedule: it is worked out when the page or the plan asks. It
uses the same interest rules as the plan, so the estimate and the plan agree month
by month.

- **Which payments count.** Those after the anchor day and up to today. A payment
  on the anchor day is taken as already in the balance, and one before it is
  ignored. So a debt whose balance you set today counts no payment yet: its page
  says "No payments counted since *today*".
- **Splits and refunds.** A split transaction counts the part in the category. A
  refund (money back in the category) counts back, and the list says "(refund)".
- **Transfers are never payments.** Money moved between your own accounts is not
  counted, even into the debt's account. Count the spending coded to a category, or
  a bill matched to its transactions.
- **Today** is your own, from your time zone setting (UTC if the page has none).
- **The first and the current month** are pro-rated by days.
- **Archived debts** are not estimated and claim no payments. A debt left out of the
  plan (**In plan** off) is still estimated and does claim its payments.
- **What you see.** A line such as "3 payments since Oct 1: $1,200.00" that opens to
  the payments behind the sum, any interest added since, and any occurrence of a
  bill that was expected with no matching transaction. Those are not counted: match
  the transaction to the bill, or Reconcile.

## Reconcile

**Balance on your statement** and **Reconcile** set the real balance from what your
lender says you owe today. It replaces the estimate, dates the balance today and
counts payments from today on. Do it when a statement arrives, or when the notes
below say to. In the API, setting a balance on a debt (`PUT /debts/:id` with
`balance`) is Reconcile. Whether the **Edit this debt** form does the same: not
verified.

## Notes the page can show

The estimate tells you when it may be off. The notes appear under **Balance and
payments**:

- **The balance was last set more than 45 days ago,** so the estimate has had that
  long to drift.
- **Two debts match the same payment.** See below.
- **No payments in the last 2 months,** so check the category, merchant or bill.
- **More was paid than the debt was estimated to owe,** so it looks paid off.
- **Interest is being tracked for a deferred promotion** that would be charged back
  if it ends unpaid. It is not in the estimate, and the plan starts from today and
  does not count it either.
- **Only the first 20,000 payments were read,** so the estimate is partial.
- **The category or bill it counted was deleted.** Nothing is counted, and the
  balance shown is the one you last set. Choose a new source.
- **The balance is dated in the future** (a clock or time zone change), so no
  payments are counted yet. Reconcile sets the date.

### When two debts match a payment

A payment counts toward one debt. A recurring bill beats a category. If both debts
use a category, or both use a bill, the debt earlier in your own list order wins,
whichever strategy is on; that is the list you arranged (see [Custom
order](./debt-payoff#custom-order)), not the payoff order. Both debts show a note
saying so.

### Deleting what a debt counts

A category a debt counts cannot be deleted while it is counted: the message says
"debt payment source". A recurring bill, or a category deleted together with its
history, is unlinked instead, and the debt keeps its source kind and shows the note
above.

## What it cannot do

- **Cards are payoff-only.** A new charge coded to the payment category would count
  as a payment. Use a category you only pay into, or a bill.
- **Mortgage escrow and extra principal** paid from somewhere the source can't see
  are not known to it. Reconcile corrects them.
- **It is not a statement.** Interest is worked out on the plan's convention, so a
  lender's figure can differ a little. Treat it as an estimate and Reconcile now
  and then.
- **It can only see Wicker Money.** A payment that is not in your ledger, or not
  coded to the category or matched to the bill, is not counted.
- **A balance is dated the day you set it.** There is no input for an earlier "as
  of" date, so payments made before you set the balance are never counted.

## Your data and what the plugin can read

The estimate adds five columns to a debt (the day the balance is true, the source
kind, the category, the merchant text and the bill), and the [data
export](./erasing-data#export-first) includes them. There is no import yet.

To do this the plugin can now **read your transactions, their splits, your
categories and your recurring items** (and their occurrences), read-only. That is
wider than before (it read only accounts) and it is deliberate: it is how it can
see a payment. It still cannot read your category rules, users or sessions or
another plugin's tables, and it cannot write to any of them. Every read stays
under row-level security as you.

For the endpoints (`GET /payment-sources` lists what the picker offers), see
[API reference](../api/overview#debt-payoff).
