---
sidebar_position: 13.5
description: Undo for a deleted transaction or transfer, how long the saved copy is kept, what it restores and what stops it working.
---

# Undo for a deleted transaction

:::note[Not released yet]
This describes 0.9.0, which is not tagged. It is taken from the project's
changelog and code, not from a release.
:::

When you delete a transaction, or a transfer (which removes both sides), the
notification that says what was deleted has an **Undo** button. **Undo** puts the
transaction back as it was, including:

- its splits;
- its link to the recurring item occurrence it paid;
- the suggestions you had dismissed for it.

A transfer comes back as two linked legs.

## How long you have

Wicker Money keeps a saved copy of what you deleted for 10 minutes by default.
After that the deletion is final and **Undo** no longer works. An instance
owner sets the time with `UNDO_TTL_SECONDS`: 30 to 3600 seconds, or `0` to turn
Undo off. See [Configuration](../self-hosting/configuration#undo-for-a-deleted-transaction).

## What stops it

- **An account or a category it uses was deleted in the meantime.** The
  transaction can't be put back into something that no longer exists, so Undo is
  refused.
- **The time ran out.**
- **A plugin can't restore.** A plugin's token is refused by the restore route;
  only you, signed in, can.

## What the saved copy is, and isn't

- It is a copy kept in the database for the time above, then removed.
- **Erase my data** removes saved copies along with everything else of yours.
- The data export does **not** include them.

## For API clients

`DELETE /api/v1/transactions/:id` still answers `204` with no body. With `?undo=1`
it answers `200` with `{ "undo": null | { "id", "expiresAt", "kind" } }`, and
`POST /api/v1/transaction-undos/:id/restore` puts the transaction back. Migration
039 adds the table that holds the copies.

*Added in 0.9.0 (not released yet).* Not verified here: how long the notification
with the **Undo** button stays on screen. The saved copy is kept for the time
above whatever the notification does.
