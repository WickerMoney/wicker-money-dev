---
sidebar_position: 10.1
description: One-off payments in the Debt payoff plan, such as a bonus or a tax refund, and the what-if that shows what one would change before you save it.
---

# Debt payoff: lump sums and the what-if

A **lump sum** is a one-off payment toward your debts: a bonus, a tax refund, a
sale. You record it on the [Debt payoff](./debt-payoff) page with a date and an
amount, and the plan pays it on that date. The **What if?** form tries one out
first and shows what it would change without saving anything.

*Added in 0.9.0, which is not released yet.*

## Recording a lump sum

**Add a lump sum**, in the **Lump sums** section of the page, takes:

| Field | What to enter |
|---|---|
| Date paid | The day the money goes to your debts |
| Amount | The whole lump sum |
| Note (optional) | What it is, such as "Tax refund". Up to 200 characters |
| To *debt* (optional) | An amount of it to aim at one particular debt. One box per debt |

Each lump sum is listed with its date, amount, note, where it goes ("$600.00 to
Rewards Credit Card; the rest follows the strategy") and, once the plan has
worked it out, the date it is paid in the plan. **Edit** opens it again, with a
way to remove it; a lump sum whose date has passed also gets a **Remove** button
in the list. You can keep up to 200 lump sums, past ones included; remove a past one to make
room.

## What the plan does with it

- **When it is paid.** On the first payment date on or after the date you gave,
  after that month's interest and minimums. Payment dates are the plan's own, one
  a month with the first a month from today (see [How the plan is worked
  out](./debt-payoff#how-the-plan-is-worked-out)), so a lump sum dated the 9th
  is paid on the next payment date after the 9th, not on the 9th itself. The
  list says which date: "Paid on 1/30/2027 in the plan".
- **Where it goes.** First the parts you aimed at a debt (never more than the
  debt owes), then whatever is left goes to the debt the strategy would pay next.
  That holds for snowball, avalanche and [Custom order](./debt-payoff#custom-order)
  alike.
- **Money nobody can take.** If every debt is already paid off, or not yet due
  because it is in deferment, the rest is not used, and the page says how much.
- **A date that has passed is ignored.** Your balances already include money paid
  before today, so counting it again would pay the debt twice. The page tells you
  and offers to remove it. A date after the plan's last month (the plan stops at
  600 months) is ignored too.
- **Plans without lump sums are unchanged.** A plan with none comes out exactly as
  it did before 0.9.0.

## The what-if

**What if?**, under the lump sums, asks: *if I paid this much on this date, when
would I be debt free, and how much interest would it save?* Enter a date and an
amount, and optionally parts for single debts, then press **Show what it
changes**. The answer is one sentence, for example "With $800.00 on 12/20/2026
you would be debt free on 2/28/2029, 2 years 3 months from now: 1 month sooner,
saving $134.46 in interest." It is read out by the page's live region, so a
screen reader hears it without searching for it.

- **It is measured against your current plan,** with the lump sums you have
  already saved counted in.
- **It saves nothing.** If you like the answer, **Save as a lump sum** records the
  same date, amount and parts. If you change a number after the answer, it is marked
  "Out of date", and the save button goes away until you run it again.
- **A date that has passed, or one after the plan ends,** is not an error. The
  answer says the plan would ignore it and nothing would change.

## What it cannot do

- **It does not move money.** A lump sum is a plan, not a payment. It records no
  transaction and changes no balance. When you really pay the debt, update its
  balance, or let [the estimate from your payments](./debt-balance-estimate)
  follow it.
- **It does not repeat.** For a regular extra amount, use the extra for all debts
  or [a debt's own extra](./debt-payoff#an-extra-amount-for-one-debt).
- **It does not know about fees or rate changes,** like the rest of the plan.

## Your data and the API

Lump sums are stored in the plugin's own tables, under row-level security, and
are in your [data export](./erasing-data#export-first) (as `lumpSums`; an older
export without it is unaffected). [Erasing your data](./erasing-data) removes
them. There is no import yet. The endpoints are `GET` and `POST /lump-sums`,
`PUT` and `DELETE /lump-sums/:id` and `POST /plan/what-if`, under
`/api/v1/p/wickermoney.debt-payoff`; `GET /plan` reports what it did with each
lump sum when there are any. For the rest, see [API
reference](../api/overview#debt-payoff).
