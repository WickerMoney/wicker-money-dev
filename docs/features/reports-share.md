---
sidebar_position: 11.1
description: Reports' Share view, which turns a period into a 1080 by 1920 picture for TikTok and similar, starting with no dollar amounts, merchants or account names, and what a share can still reveal.
---

# Reports: the Share view

The **Share** view in [Reports](./reports) turns the period you have open into a
picture sized for TikTok and similar (1080 by 1920 pixels) and saves it as a PNG.
It starts with **no dollar amounts, no merchant names and no account names**: only
percentages and a ranking. You choose what to add.

*Added in 0.9.0, which is not released yet.* It is the fifth view of Reports, not a
separate page.

## What the card shows

Out of the box, the card shows:

| Part | What it says | You can add |
|---|---|---|
| **Income** | The change from the period before, in whole percent ("Up 5% from October 2026") | The amount |
| **Spending** | The percent of income, and the change from the period before | The amount |
| **Debt payments** (only if there were any) | The percent of income, and the change | The amount |
| **Left over** | In words and percent of income ("Kept 12% of income", "Spent 8% more than came in", "Broke even") | The amount |
| **Saved** | In words and percent of income ("Savings grew by 4% of income", "Savings went down…", "Savings did not change") | The amount |
| **Top 5 categories** | Rank, name and share of spending ("58% of spending"; "under 1%" if smaller) | The amounts |
| **Top 5 merchants** | Off | The names, then, separately, their amounts |
| Footer | "Made with Wicker Money" | |

Each figure has its own choice: **Hidden: percentages only** (the default),
**Rounded** or **Exact amount**. Category amounts have one choice for all five
categories, and merchants have a **Show my top merchants by name** checkbox and,
once on, a **Merchant amounts** choice.

- **Rounded** means the nearest 10 below 1,000, the nearest 100 below 10,000 and
  the nearest 1,000 from there, with "about" before it: "about $1,000".
- **Percentages** are whole numbers.
- **A period that went badly is told in words,** with no dollar sign ("Spent 8% more
  than came in"). When income is zero or less, the card says so in words alone.
- **One fixed light card** whatever the app's theme, laid out inside TikTok's safe
  area so the app's buttons and caption do not cover it. *Not verified:* how it
  looks inside TikTok itself. The safe area follows published guidance.

## What is not on it

What you hide is not on the page, in the picture, in the picture's text description
or in the file name. These are all made from one redacted copy of the report that
never held what you hid, so hiding is not a layer on top of a hidden value: the
value was never in it. **Account names and balances are never copied into it at
all,** whatever you choose, so a share cannot name an account. The file is named
for the period only (`wicker-money-october-2026-share.png`), never a figure or a
name.

A shown amount is shown as it is: choose **Exact amount** and it is exact.

## Saving the picture

The page shows the card as a preview, in real text a screen reader can read, with
the picture's description under **Description of the picture, for its alt text**.
Choose **Save image**, a visible button, with a click or Enter. The browser starts
a download, and the app says "Saved *name* from Reports".

- The picture is drawn in the background when you open the view and again a moment
  after you stop changing settings, so pressing Save only hands it over. If you
  press it before the picture is ready, the page waits a few seconds, and otherwise
  says "Click Save again" and announces "Image ready." when it is drawn.
- Saving is refused, in words, when the press was not counted as a click, when a
  file was saved a moment ago (one file every few seconds), and where saving is
  not available.
- The saved file is a PNG of about 0.2 MB.
- **The settings are not stored.** They live in the page and are forgotten when you
  reload.

## What a share can still reveal

A share with no dollar amounts still says something about your money. Think about
these before you post.

- **Percentages and rankings are about your money.** "Spent 140% of income" or
  "Rent is 52% of spending" says a great deal without a dollar sign.
- **One amount unlocks the rest.** Show your exact income and every percentage of
  income becomes an amount for anyone who can divide. Rounded amounts narrow it to
  a range.
- **Category and merchant names are yours.** The card uses the names you gave your
  categories, and, if you choose, merchants as they appear in your transactions,
  which can identify a place or a habit. A category or merchant named like one of
  your accounts is shown as a category or merchant; only account names are never
  read.
- **The period.** The card names the month, quarter or dates it covers.
- **The picture is yours to guard.** Once saved it is an ordinary file. Wicker Money
  can't take it back.

## What it cannot do

- It makes one picture at a size, 1080 by 1920. No other size, no video and no PDF.
- It cannot post anywhere. It saves a file and you share it.
- It does not remember your choices.
- *Not verified:* saving in Firefox, Safari or on iOS. It was checked in Chromium
  only; the gesture rules and image handling in other browsers were not tested.

The Share view needs nothing beyond what Reports already reads. Saving uses a
feature only the app's own plugins have: a plugin you add yourself cannot ask the
app to save a file.
