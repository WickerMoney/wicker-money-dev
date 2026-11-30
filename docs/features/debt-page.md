---
sidebar_position: 10.2
description: The page for one debt in Debt payoff, with its balance, its place in the plan, its schedule and a calculator that shows what putting money on that debt would change.
---

# Debt payoff: a page for each debt

Choose a debt's name in **Your debts** on the [Debt payoff](./debt-payoff) page
to open its own page. It answers the questions about one debt that the list can't:
where it stands in the plan, when it will be paid off, which lump sums touch it,
and what it would change to put more money on it.

*Added in 0.9.0, which is not released yet.* It is a second page of the Debt
payoff plugin, so it is not in the sidebar: you reach it from the list, and
**Back to Debt payoff** takes you back.

## What is on it

| Section | What it shows |
|---|---|
| **This debt** | The balance (with an "Estimated from" tag when it is [estimated from your payments](./debt-balance-estimate)), the rate, the minimum, the debt's own extra amount, its linked account and how its interest is worked out. **Edit this debt** opens the same form as the list, which is also where you remove it |
| **Balance and payments** | Where the balance comes from, the payments counted, notes about the estimate, **Reconcile**, and where payments are counted from. See [Balance from payments](./debt-balance-estimate) |
| **Its place in the plan** | The strategy and the debt's number in it ("Avalanche: number 2 of 4"), what reaches it and when, and what is paid to it each month. For a debt that has no place, the reason: archived, left out of the plan, or nothing owed. A debt left out of the plan has a **Put it back in the plan** button |
| **Payoff** | The date it is paid off and how many months that is, the interest on this debt, what is paid to it in total, and a **Month by month** table of what is paid, the interest added and what is still owed |
| **Lump sums for this debt** | The [lump sums](./debt-payoff-lump-sums) aimed at it, and how many others have no part aimed at a debt, so the strategy decides where they go |
| **Put money here** | The calculator below |

**Previous debt** and **Next debt** step through your debts in the order of the
list, without going back to it.

## Put money here

The calculator asks: *if I put this much more on this debt, when would I be debt
free and how much interest would it save?* Under **How**, choose **Every month,
from the next payment** or **Once, on a date**, enter the amount and press **Show
what it changes**. The answer is a sentence such as "With $100.00 more a month on
*Debt* you would be debt free on *date*, *n* years *m* months from now: 1 month
sooner, saving $44.95 in interest." The page's live region reads it out, so a
screen reader hears it.

- **It compares with your current plan,** the same plan the Debt payoff page
  shows, lump sums and all. It uses the same engine as the [what-if on a lump
  sum](./debt-payoff-lump-sums#the-what-if).
- **It saves nothing.** To make it real, set the debt's own extra amount under
  **Edit this debt**, or add a lump sum on the Debt payoff page. The answer says
  so.
- **A monthly amount** is paid on top of what the plan already pays the debt and
  stops when the debt is paid off. **A one-time amount** that the debt cannot take
  goes on to the next debt in the plan.
- **A date that has passed, or after the plan ends,** is not an error: the answer
  says the plan would ignore it and nothing would change.
- **A debt that is archived or left out of the plan** shows its facts and no
  calculator, because there is no plan to compare with. The server refuses the
  question too. Put it back in the plan to ask. A debt with nothing owed has no
  calculator either.
- **A deferred debt** is still in the plan, so the answer follows the plan's own
  treatment of its deferment (see [Loans, promotions and
  compounding](./debt-payoff#loans-promotions-and-compounding)).

## What it cannot do

- It answers one amount at a time. To compare several, run it several times.
- It uses the plan's rules and has the plan's limits: no new spending, no fees, no
  rate changes other than a promotion you entered, and it stops at 600 months. See
  [How the plan is worked out](./debt-payoff#how-the-plan-is-worked-out).
- It is not a different plan for one debt. Its place in the order comes from the
  strategy; to change it, change the strategy or use [Custom
  order](./debt-payoff#custom-order).

For the endpoint (`POST /plan/put-here`, which only reads), see [API
reference](../api/overview#debt-payoff).
