---
sidebar_position: 5
description: Rules for plugin code that the manifest schema doesn't tell you, validating a manifest, money and date arithmetic with the SDK, the server contract, shared reads, what happens when a plugin is turned off, and showing form errors.
---

# Writing a plugin

A plugin is a Module Federation remote plus a manifest, built against
`@wickermoney/plugin-sdk` and `@wickermoney/ui-kit` (both Apache-2.0). The
build setup, and the rules that fail at runtime rather than at build time (the
remote must be an ES module, CSS must be injected with `adoptPluginStyles`,
paths are relative to the API root), are in the
[Writing a plugin](https://github.com/wickermoney/wicker-money/blob/main/DEVELOPMENT.md#writing-a-plugin)
section of the app repo's `DEVELOPMENT.md`. This page covers what changed for
plugin code from 0.3.0 to 0.8.0.

## Stability tiers

*Added in 0.5.0.*

Every `@wickermoney/plugin-sdk` entry point has a tier, listed in the package
README and tagged `@stable` or `@experimental` in its module documentation.

| Import | Tier |
|---|---|
| `@wickermoney/plugin-sdk` (manifest, dashboard range) | stable |
| `@wickermoney/plugin-sdk/runtime` | stable |
| `@wickermoney/plugin-sdk/money` | stable |
| `@wickermoney/plugin-sdk/server` | stable |
| `@wickermoney/plugin-sdk/date` | stable |
| `@wickermoney/plugin-sdk/isolated` | experimental |
| `@wickermoney/plugin-sdk/recurrence` | experimental |

- **Stable.** A breaking change (a removed or renamed export, a changed
  signature, type, return value or error) comes with a `BREAKING CHANGE`
  commit footer, an entry under **Breaking** in the changelog and a migration
  note. Additions are not breaking.
- **Experimental.** May change in any pre-1.0 minor release, including
  removals and reshaped types. Changes are still recorded in the changelog,
  but no migration note is promised, so re-check it on each upgrade.
- An export keeps the tier of the entry point it comes from, however it is
  imported: `occurrences` is experimental even when imported from the root.
  `addDays` is stable from the root only because the root takes it from
  `/date`; it used to come from `/recurrence` and was experimental.
- Until `SDK_MAJOR_VERSION` is frozen at 1, the whole contract can still move
  between minor releases. The tiers say how much notice to expect and which
  parts are settled.

No `./recurrence` export was removed in 0.5.0 or in 0.6.0.

### The isolated entry point

*Added in 0.6.0. Experimental. The web app hosts it, and every bundled plugin's
UI runs on it (Budgets and Import CSV since 0.8.0).*

`@wickermoney/plugin-sdk/isolated` is the contract for a UI plugin that runs in
a sandboxed frame instead of in the app's own page. A `PluginContext` is an
object of functions and cannot cross a frame boundary, so the entry point
defines a message protocol (version 1) over a `MessagePort`, validators the
host runs on every message a frame sends, and an in-frame client,
`connectToHost`, that rebuilds the same `PluginContext`. A component written
against `PluginWidgetProps` or `PluginPageProps` runs in either place. The
manifest gains an optional `isolated` flag that declares a plugin was built for
this runtime. It is a declaration, not a grant: it can only move a plugin
towards isolation, and the host decides which runtime a plugin gets.

What this does and doesn't change:

- **It is additive.** `SDK_MAJOR_VERSION` stays `0`, `/runtime` is unchanged,
  and no manifest needs editing, so there is nothing to migrate.
- **The host decides where a plugin runs.** A bundled plugin on a short
  host-internal list would run in the app's own page, and that list is empty
  today; every other plugin, and any plugin whose manifest says `isolated: true`,
  runs in a sandboxed frame. A manifest cannot ask for the page.
  `GET /api/v1/plugins` reports the `runtime` of each. A plugin in a frame
  reaches data only through the host's broker, with a token that carries just
  its manifest's grants. See
  [How much a plugin is trusted](../features/plugins#how-much-a-plugin-is-trusted)
  for what the sandbox does not stop.
- **A frame costs time and memory.** Roughly 6 to 9 MiB and 150 ms for each
  frame after the first, and the first starts its own renderer process, so
  keep a plugin's widgets few and its bundle small. Don't import the SDK root
  in frame code: it carries the Zod manifest schemas (about 85 kB). Import
  from `/runtime`, `/money` and `/date`.
- **Don't eval, and don't let zod try.** The frame's Content Security Policy has
  no `'unsafe-eval'`, so `eval` and `new Function` are refused, and the browser
  logs each refusal as a violation (DevTools Issues shows "blocks the use of
  `eval`"). zod 4 makes a `new Function("")` check when it builds its first
  object schema. The frame turns that off (`z.config({ jitless: true })`) before
  it loads your plugin, and zod 4.4 and later keeps the setting on `globalThis`,
  so a plugin that bundles its own copy of 4.4 or later follows it. An older
  copy keeps its own setting and logs one violation per frame; nothing breaks,
  because zod falls back to its ordinary parser. Update zod, or call
  `z.config({ jitless: true })` before you build your first schema. Never add
  `'unsafe-eval'` to get past it: the policy is fixed by the host.
- **Keep overlays inside the frame.** The protocol has no host-drawn overlay,
  and a frame can't draw outside its own rectangle, so tooltips and menus must
  fit inside it. The host owns the frame's width and clamps the height you
  report (widgets at most 800 px, pages 240 to 20,000 px). A widget that needs a
  dialog should `navigate` to a page.
- **A page's modal dialog works.** *Added in 0.7.0.* A page frame is as tall as
  its content, so a `position: fixed` element in it is placed against the frame,
  not the window. While a native `<dialog>` opened with `showModal()` is open in
  a page, the frame sends the additive protocol message `modal` and the host
  lifts the frame to a fixed layer over the content area, locks the window
  scroll, and answers with `modal-layout` so the page stays where it was. Nothing
  in the plugin has to ask. Only `<dialog>` with `showModal()` is lifted, not a
  hand-made fixed overlay. A widget's `modal` is ignored. A host that predates
  the messages ignores them and the dialog is placed against the frame, as it
  was.
- **A `<form>` works.** *Added in 0.7.0.* The frame's sandbox has no
  `allow-forms`, so the browser blocks every form submission before the `submit`
  event fires. The frame runtime dispatches `submit` itself on a click on a
  submit button or Enter in a field, after checking the form's constraints, so a
  React `onSubmit` handler works unchanged. Nothing is navigated.
- **Frames start when they scroll into view.** *Changed in 0.7.0.* A widget's
  iframe is not created until its card is within 600 px of the viewport, and a
  browser without `IntersectionObserver` starts every frame at load. Find in page
  and printing see only frames that have started. The 15 second "did not start"
  clock begins when the frame is created and stops while the tab is hidden.
- **Tab moves across frames at once.** *Changed in 0.8.0.* At the last control of
  a page or widget frame, Tab (and Shift+Tab at the first) sends the host the
  existing `focus-out` message, and the host moves focus to the next or previous
  control on the page straight away, entering a neighbouring frame with
  `focus-in`. Before, the frame left it to the browser and the host stepped in
  about 60 ms later, so the next Tab could land back in the frame. At the end of
  a page whose last thing is a frame, the host wraps to the skip link. The frame runtime does it; a plugin
  needs no change. Tab is left alone while a modal `<dialog>` is open in the
  frame. The protocol is unchanged.
- **Report your height with `observeSize`.** Chromium does not run an
  off-screen cross-origin frame's rendering updates, so a `ResizeObserver` of
  your own never fires for a widget below the fold. `observeSize` also re-reads
  the height every 250 ms, which is how an off-screen widget gets its size.
- **It stays experimental** until the isolation work has settled, so its
  protocol can change in any minor release.
- The root does not re-export it: a frame has no use for the Zod manifest code
  the root carries.

The protocol is described in the
[SDK README](https://github.com/wickermoney/wicker-money/blob/main/packages/plugin-sdk/README.md#isolated-runtime-experimental).

### Integrity pin and refused permissions

*Added in 0.6.0.*

A manifest can carry an optional `integrity` map of Subresource Integrity values
(for example `sha384-...`), keyed by file path relative to the plugin's directory. A plugin
that isn't bundled, or whose entry the host doesn't serve itself, must have one
that lists its entry file. The frame has the browser verify every listed file
before the plugin runs, and a changed file is refused with a reason. It covers
only the files it lists, not stylesheets. The SDK exports `parseIntegrity` and
`checkRemoteEntryIntegrity`. `integrity` is optional and additive, so existing
manifests are unaffected.

A manifest that declares `network:outbound`, `schedule:daily` or `notify` is now
**refused at load**, with the reason on the plugin list. The host implements
none of them; before this they loaded and were ignored. A non-bundled manifest
also gets no `contributes.endpoints` or `contributes.exporters`: it is refused,
because a third-party plugin has no server-side code, storage or scheduled work.

### Calendar helpers: `addDays` and `addMonths`

*Added in 0.5.0 on `/recurrence`. Moved to the stable `/date` entry point in
0.6.0.*

Import them from `@wickermoney/plugin-sdk/date`:

```ts
import { addDays, addMonths } from '@wickermoney/plugin-sdk/date'

addDays('2026-12-31', 1)     // '2027-01-01'
addMonths('2026-08-31', 6)   // '2027-02-28' ('2028-02-29' in a leap year)
addMonths('2026-03-31', -1)  // '2026-02-28'
```

- `/date` has no dependencies and is safe in the browser and in Node.
  Importing it pulls in nothing else from the SDK.
- Behaviour did not change in the move. `/recurrence` and the package root
  still export both helpers, so existing imports keep working. New code should
  import from `/date`, because that is the stable entry point (see the tier
  rule above).
- `addDays(date, days)` and `addMonths(date, months)` work on `YYYY-MM-DD`
  strings with no time zone involved, and accept negative values.
- `addMonths` clamps to the last day of a shorter month, so Aug 31 plus 6
  months is Feb 28 (Feb 29 in a leap year). Each call clamps on its own, so add
  the total to the original date rather than stepping a month at a time.
- Anything that isn't a real calendar date or a whole number throws
  `RangeError`. An impossible date such as `2026-02-30` no longer rolls over
  to March 2. If you wrote your own helper with that rollover, check what you
  pass to the SDK's.

## Themes, notifications and saving a file

:::note[Not released yet]
These are in 0.9.0, which is not tagged. The plugin SDK's README is the
reference; this page only says what exists.
:::

- **Themes (`contributes.themes`).** A manifest may declare colour themes, each
  with an `id`, a `label`, a `mode` and `tokens`. Only a fixed set of `--wm-`
  colour and length tokens is accepted, with plain values: no `url()`, `calc()`,
  named colours, `;` or braces. At most 8 themes, 16 KiB together. The app
  validates them again before listing them in the theme switcher, and flags one
  that fails a minimum contrast rule as "Low contrast". There is no bundled theme
  plugin yet.
- **Notifications (`ctx.notify`).** With `permissions: ['notify']` in the manifest
  a plugin can show a short text toast: `ctx.notify?.(level, message)`. It is
  fire and forget (no callback, no link, no markup), limited to 3 per 10 seconds
  and 2 visible per plugin. An owner is told which plugins ask for it when
  switching one on.
- **Saving a file (`download`).** A plugin that ships with the app (never one you
  add) can send `host.download({ filename, mime, data })` from a click or key
  press. The host checks the bytes (txt, csv, json, png, jpg or pdf, at most
  5 MiB), picks a safe name, allows one file per 5 seconds and shows "Saved
  *name* from *plugin*". The frame's sandbox and policy are unchanged. Reports'
  Share view uses it.
- **Closing.** The host may send a best-effort `closing` message when a frame is
  about to go; Import CSV uses it to abort an unfinished upload. It can't be
  relied on to arrive.

## Validating a manifest

`parseManifest` checks an untrusted manifest against the SDK's schema. It is
exported from the package root and does not throw:

```ts
import { parseManifest } from '@wickermoney/plugin-sdk'

const result = parseManifest(input)
if ('error' in result) throw new Error(result.error)
const { manifest } = result
```

- On success you get `{ manifest }`. On failure you get `{ error }`, a readable
  message with each problem as `path: message`, separated by `; `.
- It also rejects a manifest built against a newer SDK major version than the
  host's.
- The `PluginManifest`, `TableGrant`, `WidgetContribution` and
  `PageContribution` types and `checkRemoteEntry` are exported from the root as
  before.
- `parseManifest` uses Zod, so `zod` stays a dependency of the SDK and
  importing the root still brings it in. Keep value imports from the root out
  of plugin UI bundles; `/runtime` is the entry point for browser code.

:::caution[Breaking in 0.6.0: the manifest Zod schemas are gone from the root]
`pluginManifestSchema`, `tableGrantSchema`, `widgetContributionSchema`,
`pageContributionSchema` and `remoteEntrySchema` are no longer exported from
`@wickermoney/plugin-sdk`. Exporting them tied the stable root to Zod's major
version. If you imported one to validate a manifest, call `parseManifest(input)`
instead. It returns a result rather than throwing, so replace a `try`/`catch`
around `schema.parse` with the `'error' in result` check above.

The manifest shape and `SDK_MAJOR_VERSION` are unchanged, so existing manifests
still load.
:::

## Money: `@wickermoney/plugin-sdk/money`

Money is `numeric(19,4)` in the database and a decimal string in TypeScript,
never a `number`. Since 0.3.0 the SDK has one module for exact arithmetic on
those strings, at `@wickermoney/plugin-sdk/money` (also exported from the
package root). Use it instead of keeping your own helpers. The bundled
budgets, insights and spending-trends plugins and the recurrence module all
do.

```ts
import { addMoney, compareMoney, equalMoney, sumMoney } from '@wickermoney/plugin-sdk/money'

sumMoney(['0.1', '0.2'])              // '0.3000', not 0.30000000000000004
equalMoney('-81.2000', '-81.20')      // true; `===` would say false
rows.sort((a, b) => compareMoney(a.total, b.total))
```

For loops over many values, work in `bigint` units of 0.0001 and format once:

```ts
import { moneyToUnits, unitsToMoney, divideUnits } from '@wickermoney/plugin-sdk/money'

let total = 0n
for (const row of rows) total += moneyToUnits(row.amount)
unitsToMoney(divideUnits(total * 26n, 12n))   // scale, then round once
```

The rules:

- **Strict input.** A plain decimal string with at most four decimal places.
  Anything else, a fifth decimal place included, throws `RangeError`. Nothing
  is silently truncated, and the API refuses the same input.
- **Canonical output.** Four decimal places, never `'-0.0000'`.
- **One rounding rule.** Only `divideUnits` rounds, half away from zero. That's
  the API's rule too, so a plugin and the server agree to the unit.
- **Not for display.** Show amounts with the host's `ctx.formatMoney`, and
  prefill inputs with `editableMoney` (`'450.0000'` → `'450.00'`).

The string helpers are `addMoney`, `subtractMoney`, `sumMoney`, `negateMoney`,
`absMoney`, `compareMoney`, `equalMoney`, `isNegativeMoney`, `isZeroMoney`,
`normalizeMoney`, `editableMoney` and `ZERO_MONEY`; the `bigint` layer is
`moneyToUnits`, `unitsToMoney`, `divideUnits`, `MONEY_UNIT` and
`MONEY_SCALE`; the type is `Money`.

## Server contract: `@wickermoney/plugin-sdk/server`

*Added in 0.5.0.*

A bundled plugin's server code exports a `register` function that the API
calls with a route context. The types for that, which each plugin used to
copy, now live in one subpath:

```ts
import { PluginRouteError, isUuid } from '@wickermoney/plugin-sdk/server'
import type { RouteContext, RegisterRoute, Query, RunAsPlugin } from '@wickermoney/plugin-sdk/server'
```

- `RouteContext`, `RegisterRoute`, `RouteMethod`, `Query` and `RunAsPlugin`
  describe what `register` is handed. `RuleForMatching`,
  `ConditionForMatching` and `RuleSubject` are the category-rule shapes the
  host injects.
- `RegisterRoute` takes an optional fourth argument. `bodyLimit` raises the
  request-body limit, in bytes, for that route only. `longRunning: true`
  (added in 0.6.0) asks the host to run the route's database work under
  the longer statement limit, `DB_LONG_STATEMENT_TIMEOUT`, instead of
  `DB_STATEMENT_TIMEOUT` (see
  [Pool, statement timeouts and the import limit](../self-hosting/configuration#pool-statement-timeouts-and-the-import-limit)).
  Set it only on a route that does bulk work, such as a file import. The host
  chooses the limit. It is additive: `SDK_MAJOR_VERSION` is unchanged.
- `PluginRouteError(message, statusCode, code, issues?)` refuses a request the
  person can fix. Throw it, or a subclass, and the API answers with that
  status and code.
- `isUuid` is the one id rule: the canonical hyphenated form in either case
  with an RFC 9562 version (1 to 8) and variant, plus the nil and max UUIDs.
  It is the rule the API applies to `:id` params, and every id PostgreSQL
  generates passes.

The subpath has no dependencies (no Zod) and is also re-exported from the
package root. It is additive: nothing already published moved. Budgets and
CSV Import, whose packages are private, dropped their own copies, so there is
nothing for an outside author to migrate. Server-side plugin code is for
bundled plugins only: it runs in the API process, and a third-party plugin is
refused it.

## Reads are shared between widgets

*Added in 0.5.0.*

`ctx.api.get` doesn't always reach the network. Plugins are separate bundles
that can't share module state, so the host's scoped client keeps a small
in-memory record of reads, per user. Identical `GET`s in flight join one
request, and a resolved one is reused for 5 seconds (50 entries per user,
least recently used out first). The three dashboard widgets that read the
same monthly summary make one request, with no plugin changes.

- The key is the signed-in user plus the full URL, so nothing is shared
  between users, and two plugins allowed to read the same table share the
  answer.
- Any write through the client drops that user's whole cache, so a read after
  a write is fresh. Sign-out and a change of user clear it too.
- Failures aren't kept: everyone waiting gets the error, and the next call
  asks again.
- Each caller gets its own copy of the response, so changing it affects
  nobody else.
- To force a fresh read, pass `{ cache: 'no-store' }` (or `'reload'`).

A plugin that was just turned off can still be answered from memory for up
to five seconds. This is a performance feature only: no API change, and no
server-side cache.

## When a plugin is turned off

Since 0.4.0 an owner can turn any plugin off from Settings → Plugins, and
back on, while the app is open (see [Plugins](../features/plugins)). When
yours is turned off:

- The host unmounts its pages and widgets. A remote that's already loaded
  stays in memory but is no longer rendered.
- Its own server routes answer `404 plugin_disabled`.
- A core data request carrying its `x-wickermoney-plugin` header gets
  `403 grant_denied`.
- Its schema, rows and database role are kept. Turning it back on restores
  everything.

So don't assume your code runs at every page load, don't depend on a widget
having mounted since sign-in, and never delete data on unmount.

## Form errors

Since 0.4.0, every `400 validation_failed` from the API carries
`issues: { path, message }[]` (see [API reference](../api/overview#errors)).
A bundled plugin's server can attach `issues` in the same shape to its own
errors, and the host passes them through.

`@wickermoney/ui-kit` turns them into errors on the right fields:

- `useFormErrors()` holds a form's errors. After `show(errors)`, focus moves
  to the first control marked invalid, or to the `FormError` when no field is.
- `formErrorsFrom(error, fields, fallback)` maps each issue to one of your
  field names (a list of dotted paths, or a function from a dotted path to a
  field name) and returns everything else as one form-level message. An error
  with no issues becomes a form-level message, its own or `fallback`.
- `FormError` shows the form-level message. Put it beside the submit button,
  where the person is looking when the form refuses.
- `validationIssuesOf(error)` reads the issues on their own. `NO_FORM_ERRORS`
  and `hasFormErrors` cover the empty case.
- `Field` and `SelectField` take an `error` (wired to `aria-invalid` and
  `aria-describedby`) and, since 0.4.0, an optional `hint`.

```tsx
// `api` is the plugin's scoped client from the SDK.
import { Field, FormError, Button, formErrorsFrom, useFormErrors } from '@wickermoney/ui-kit'

const { errors, ref, show, clearField } = useFormErrors()

async function save() {
  try {
    await api.put('/p/your.plugin.id/thing', { name, amount })
  } catch (e) {
    show(formErrorsFrom(e, ['name', 'amount'], 'Could not save that.'))
  }
}

return (
  <form ref={ref} onSubmit={(e) => { e.preventDefault(); void save() }}>
    <Field label="Name" value={name} error={errors.fields.name}
           onChange={(e) => { setName(e.target.value); clearField('name') }} />
    <Field label="Amount" value={amount} error={errors.fields.amount}
           hint="Up to four decimal places" onChange={(e) => setAmount(e.target.value)} />
    <Button type="submit">Save</Button>
    <FormError message={errors.form} />
  </form>
)
```

Check what you can in the browser first, with the same rules the API uses, so
most mistakes never make a round trip. The server still checks everything.

## Busy controls (ui-kit)

*Added in 0.8.0.* A control that is `disabled` while its request runs loses
keyboard focus, and a screen reader's cursor with it, the moment it is set.
`Button`, `IconButton`, `Field` and `SelectField` take a `busy` prop instead: the
control stays focusable and looks disabled; a button or select is
`aria-disabled="true"` and ignores a click or a change, and a field becomes
read-only. Ignoring an activation says "Still working. Try again in a moment."
politely to a screen reader, in the toast provider's live region when there is one
and in a small hidden region of its own when there is not (as in a plugin frame).
Keep `disabled` for a control that cannot be used for another reason, such as an
empty required field.

For a plain element such as a checkbox or a switch, set
`aria-disabled={busy || undefined}` and wrap its handler in
`guardBusy(busy, handler)`, which returns the handler unchanged when not busy and
otherwise cancels the event and says so.

```tsx
<Button variant="primary" busy={saving} onClick={save}>Save</Button>
<input type="checkbox" checked={on} aria-disabled={saving || undefined} onChange={guardBusy(saving, toggle)} />
```

This is a public addition to `@wickermoney/ui-kit`, not an experimental one:
`busy` defaults to off, so nothing that was there changes. The same release makes
a `Table` whose scroller is wider than its room a Tab stop with a visible focus
ring, named by the table's caption when it has one, so a wide table can be
scrolled with the keyboard; a table that fits adds no Tab stop.

## Toasts, row detail and the link icon (ui-kit)

*Added in 0.7.0. Experimental.* Three additions to `@wickermoney/ui-kit`. None of them
removes or changes anything that was there.

### `ToastProvider`, `ToastViewport` and `useToast`

A toast reports the result of one discrete action ("Deleted 'Coffee'
(-$4.50)."). It is **for the core app only for now**: a plugin's copy of the
package has no provider, so `useToast()` throws there with a message that says
so, and the isolated protocol's `notify` message is still reserved and answered
`not_supported`. A plugin keeps showing its result inline. These exports may
change in any 0.x minor release.

```tsx
import { ToastProvider, ToastViewport, useToast } from '@wickermoney/ui-kit'

// Once, above your routes. `routeKey` is optional: when it changes (pass the
// pathname), every toast except errors is cleared.
<ToastProvider routeKey={pathname}>
  <main>
    <ToastViewport />   {/* first child of the page container */}
    <Routes>...</Routes>
  </main>
</ToastProvider>

const toast = useToast()
toast.show('Deleted Coffee (-$4.50).', { kind: 'success', key: 'txn:delete' })
```

| Member | What it does |
|---|---|
| `useToast()` | Returns `{ show, dismiss }`, stable for the life of the provider. Throws outside a `ToastProvider` |
| `show(message, { kind?, key? })` | Returns an id. `message` is a plain string (keep it under 200 characters). `kind` is `success`, `info` (the default), `warning` or `error`. A toast with the same `key` replaces the earlier one in place and is announced again, with the same id |
| `dismiss(id)` | Removes a visible, waiting or not yet delivered toast |
| `ToastProvider` | Props `children` and `routeKey?`. Owns the queue and the screen-reader announcer |
| `ToastViewport` | No props. Draws the stack; renders nothing when empty or outside a provider |

How it behaves:

- **Nothing dismisses itself.** There is no duration, timer or pause on hover. A
  toast stays until its Close button or Escape (with the toast focused) closes
  it, or the same `key` replaces it. There is no Undo.
- **Announcements.** One always-present, visually hidden `role="status"` region
  (`aria-live="polite"`) speaks each toast once, and warnings and errors are
  prefixed "Warning: " and "Error: ". The visible stack is not a live region, and
  `show()` never moves focus.
- **Limits.** Three toasts show (two at 560 px and narrower); the rest wait and
  appear as slots free, and an error goes ahead of the queue. "Dismiss all"
  appears from two toasts.
- **A modal holds delivery** for up to two seconds, so close a dialog before you
  call `show()`. A toast cannot be reached while a modal is open.
- **Placement.** The viewport is an in-flow banner that sticks at the top of the
  page content and pushes the page down rather than covering it. Set the CSS
  custom property `--wm-toast-offset-top` to the bottom edge of anything fixed to
  the top of the window (the app shell does this for its phone bar). The fade is
  off under `prefers-reduced-motion`.
- **Clearance.** *Added in 0.8.0.* While a banner shows, `ToastViewport` sets the
  custom property `--wm-toast-height` (its height in px, rounded up) on its
  parent element, and removes it when the banner goes. A stylesheet can use it to
  keep a control that is scrolled to (Tab, Shift+Tab) out from behind the banner
  without measuring it: `scroll-margin-top: calc(var(--wm-toast-offset-top, 0px)
  + var(--wm-toast-height, 0px) + 8px)`, on the control rather than its row.
  Like the rest of the toast, the property is experimental.
- **A new token,** `--wm-shadow-raised`, in light and dark.

What the app does with it is on [Notifications](../features/notifications).

### `Table` `rowDetail`

`rowDetail={(row) => node}` renders `node` in a full-width row directly under
`row` (`<tr class="wm-table__detail"><td colSpan>`); return `null`, `undefined`
or `false` for none. The row it belongs to gets the class
`wm-table__row--open`. It is for something that belongs to one row but does not
fit in its cells, such as an inline picker. The content is yours to name
(`role="group"` and `aria-label`), move focus into when it opens and return
focus from when it closes. Experimental, and for the core app until it has a
second user.

### `IconButton` `link`

`IconButton`'s `icon` accepts `link` as well as `edit`, `delete`, `disable`,
`enable`, `archive`, `history`, `end` and `balance`. The label is still
required, and is both the accessible name and the tooltip.
