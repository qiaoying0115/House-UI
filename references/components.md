# Components, states, forms and content

Read this before writing or changing markup. Tokens and core rules are in `../SKILL.md`.

## 1. Behaviour attributes (app.js — use these instead of writing JS)

| Attribute | Does |
|---|---|
| `data-post="/url"` | Button submits a POST with the anti-forgery token |
| `data-confirm="Text?"` | `confirm()` before the post; put it on the same element |
| `data-reason="Why…?"` | `prompt()` for a reason, sent as `reason` with `data-post` |
| `data-trim` | Trims the input on change |
| `data-upper` | Forces uppercase while typing (codes, plates) |
| `data-disable-submit="Saving…"` | On a form: blocks double submit, swaps the button text |
| `data-ajax="true" data-ajax-update="#target"` | Unobtrusive AJAX (search, sort, paging); the URL is kept in history |
| `type="reset"` | Reloads the page (clears server-filled values) |
| `data-get="/url"` | **Legacy.** Button that navigates. Don't use it in new code: navigation must be `<a href>` (see SKILL.md core rules). Replace it when you edit a view that has it. |

State-changing actions **must** use `data-post` (never a GET link) and **should** have `data-confirm` or `data-reason`.

## 2. Component states

Every interactive component **must** have each state that can happen to it. Use these looks, which already exist in app.css:

| State | Look in this site | Notes |
|---|---|---|
| Default | Outline button `#e3d9cc` border, teal filled for `.primary` | |
| Hover | Border `#cfc3b2` (outline) / `#115e59` fill (primary) | Only a hint. Nothing may be reachable only by hover. |
| Focus-visible | 2px `#99e3da` outline, 1px offset | Never removed. Must not be hidden under the sticky topbar. |
| Active (pressed) | `translateY(1px)` | Feedback within 100ms. |
| Selected | `.active`: teal fill (pills, switch, pager), dark fill (`.choice`), amber left bar (sidebar) | Show selection by more than colour where you can (bar, fill + bold). |
| Disabled | `opacity: .6`, `cursor: not-allowed` | If the reason isn't obvious, say why next to it ("Pay after the groom is done"). |
| Loading | Button disabled + text "Saving…" (`data-disable-submit`); `.notice.info` for slow work; placeholder text in `#book` / `#slots` while AJAX loads | Over ~1s needs a visible loading state. |
| Empty | `.empty` block with a next step, or "No record found." row in tables | An empty state **should** offer the action that fills it ("Add Pet"). |
| Error | `.field-validation-error` under the field, `.notice.error` for the whole action | Say what happened + how to fix it. Errors stay until fixed (never toast-only). |
| Success | Toast via `TempData["Info"]`, or `.notice.ok` when the user stays on the page | |
| No permission | Hide actions the role can't do (current pattern: `@if (staff)`) | Don't show a button that always fails. |

## 3. Recipes (copy these)

**Buttons and links**
```html
<button class="primary">Save</button>                      <!-- submits / acts -->
<button type="button">Show more</button>                    <!-- in-page action, not submit -->
<a class="btn primary" href="/Kennel/Create">+ Add Kennel</a>  <!-- navigates -->
<a class="btn" href="/Pet">Back to pets</a>
<a class="text-link" href="/Kennel/Edit/@Model.Id">Edit</a>
```
Rule: if it goes to another page, it's an `<a>`. If it does something, it's a `<button>`.

**Stats row** (top of index/dashboard pages, max 4 per row). `good` / `warn` / `bad` change the top border.
```html
<div class="stats">
    <div><b>@ViewBag.Total</b> total pets</div>
    <div class="bad"><b>@ViewBag.Expired</b> vaccination expired</div>
</div>
```

**Search bar** (AJAX into `#target`; terms stay in the URL)
```html
<form class="search" data-ajax="true" data-ajax-update="#target" id="f">
    <input type="search" name="name" placeholder="Name or id…" aria-label="Search pets" data-trim>
    <select name="status" aria-label="Status"><option value="">All status</option>…</select>
    <button class="primary">Search</button>
    <a class="clear" href="/Pet">Clear</a>
</form>
<div id="target"><partial name="_Index"></div>
```

**List table** (`_Index.cshtml`): sortable headers (`class="asc|des"`), status pill, actions in the last cell, empty row, AJAX pager.
```html
<table class="table">
    <tr><th><a data-ajax="true" data-ajax-update="#target" href="…" class="asc">Id</a></th>…<th></th></tr>
    <tr>
        <td><a href="/X/Detail/@x.Id">@x.Id</a></td>
        <td class="wrap">long text that may wrap</td>
        <td class="num">RM&nbsp;@x.Amount.ToString("0.00")</td>
        <td><span class="status @x.Status">@x.Status</span></td>
        <td class="actions">
            <button class="primary" data-post="/X/Confirm/@x.Id" data-confirm="Confirm @x.Id?">Confirm</button>
            <button data-post="/X/Cancel/@x.Id" data-reason="Why cancel @x.Id?">Cancel</button>
        </td>
    </tr>
    <tr><td colspan="N">No record found.</td></tr>
</table>
```
Cells don't wrap by default; add `class="wrap"` for notes and addresses. `.table.compact` for dense tables. Pager: X.PagedList `ClassicPlusFirstAndLast` with First/Previous/Next/Last labels and unobtrusive AJAX into `target` (see `GroomingAppointment/_Index.cshtml`).

**Card grid** (things with a photo). `.offers` = grid, `.rail` = horizontal scroller.
```html
<div class="offers">
    <article class="offer">
        <a class="offer-link" href="/Pet/Detail/@p.Id">
            <img src="@picture" alt="" loading="lazy" decoding="async" width="400" height="300">
            <div class="offer-body">
                <div class="offer-top"><h3>@p.Name</h3><span class="offer-id">@p.Id</span></div>
                <ul><li>@p.Species, @p.Breed</li></ul>
            </div>
        </a>
        <div class="actions"><a class="btn primary" href="/GroomingAppointment/Create?pet=@p.Id">Book</a></div>
    </article>
</div>
```
Plain info card: `<div class="card"><h3>…</h3><p>…</p></div>` inside `.shops`.

**Detail page** (key/value, 2 pairs per row on desktop, 1 per row on phones)
```html
<table class="table detail pairs">
    <tr><th>Id</th><td>@Model.Id</td><th>Name</th><td>@Model.Name</td></tr>
</table>
<p><a class="text-link" href="/X/Edit/@Model.Id">Edit</a> <button data-post="…" data-confirm="Close this kennel?">Close</button></p>
```

**Form** (centered grid card; label → control → validation span; buttons in `<section>`, first one is primary)
```html
<form class="form" method="post" data-disable-submit="Saving…">
    <div asp-validation-summary="ModelOnly"></div>

    <label asp-for="Phone"></label>
    <input asp-for="Phone" type="tel" inputmode="tel" autocomplete="tel" placeholder="012-345 6789…" data-trim>
    <span asp-validation-for="Phone"></span>

    <section><button class="primary">Save</button><button type="reset">Reset</button></section>
</form>
```
Variants: `.form.roomy` (wider inputs), `.form.fields` (two fields per row for long forms), `.wide` to span the row, `.note-box` (textarea + hint), `.field-help` (hint under a control), `.password` + `<button type="button" class="eye">` (show/hide password).

**Status pill** — `<span class="status @value">`, class = enum value:
- blue: `Confirmed`
- amber: `Pending`, `InProgress`, `CheckedIn`
- green: `Done`, `Paid`, `Active`, `Eligible`, `Accepted`, `Success`
- red: `Cancelled`, `Disabled`, `NotEligible`, `Revoked`, `Failure`
- stone: `CheckedOut`, `Expired`, `Anonymised`

A new value gets a line in the `/* Status */` block using one of these five pairs. Never a sixth colour.

**Other pieces**
- Toast: `TempData["Info"] = "Pet added.";` in the controller (shown 5s). Short success messages only.
- Notice (stays): `<p class="notice warn" role="status">Vaccination ends before checkout. Update it first.</p>`; inside `.form` add `wide`. Errors: `role="alert"`.
- Empty: `<p class="empty">No pets yet. <a href="/Pet/Create">Add your first pet</a> to start booking.</p>`
- Tabs/filters: `.pills` or `.switch` (count in `<b>`), selected gets `.active`.
- Two-way choice: `.choices` > `button.choice` with `<strong>` + `<span>` (Book Now).
- Section heading: `<h2>` inside `.chapter-head` (eyebrow optional, see the AI-defaults rule in SKILL.md).
- Money: `.amount` (big total), `.receipt` (printable).
- Count badge: `<span class="badge">3</span>`.
- Bars: `.bars` grid of label / `<div><span style="width:40%"></span></div>` / value (the width is data, so inline style is allowed here).
- Photos: `.thumbs` (96px) / `.thumbs.small` (56px). Two-pane: `.split`.

## 4. Forms

- **Must** have a visible `<label>` for every field. A placeholder is an example, never the label.
- **Must** use the right input type and hints so phones show the right keyboard and browsers can autofill:

  | Field | Attributes |
  |---|---|
  | Email | `type="email" autocomplete="email"` |
  | Phone | `type="tel" inputmode="tel" autocomplete="tel"` |
  | Name | `autocomplete="name"` |
  | New password | `type="password" autocomplete="new-password"` |
  | Login password | `type="password" autocomplete="current-password"` |
  | Verification code | `inputmode="numeric" autocomplete="one-time-code"` |
  | Money / weight | `inputmode="decimal"` |
  | Search | `type="search"` |
  | Non-personal fields (pet name, notes) | `autocomplete="off"` so browsers don't suggest unrelated data |

  Prefer setting these in the ViewModel (`[DataType(DataType.EmailAddress)]`, `[Phone]`) so `asp-for` renders them.
- **Must not** block paste (including into password and code fields).
- Placeholders show an example of the format and end with "…": `012-345 6789…`, `Max 200 characters…`.
- Validation: keep jQuery Validate's default (checks when the user leaves a field, re-checks while they fix it). Don't add checks that fire on every keystroke of a field the user hasn't finished.
- After a failed submit: keep everything the user typed, show each error under its field, and move focus to the first invalid field. Client-side, jQuery Validate does this; after a server round-trip, focus the first `.input-validation-error`.
- Error text says the cause and the fix: "Weight must be between 0.5 and 80 kg." not "Invalid value".
- The submit button stays enabled until the request starts, then shows "Saving…" (`data-disable-submit`). Don't pre-disable it while the form is incomplete; let validation explain what's missing.
- One `autofocus` per page at most, on the first field of a create/login form. Don't autofocus search boxes on list pages (on phones it pops the keyboard over the list).
- Long forms (pet, veterinary care) **should** warn before leaving with unsaved changes.
- Group long forms into chunks of about 5–7 fields.

## 5. Images

- **Must** reserve space: `width`/`height` attributes or a CSS `aspect-ratio` (`.offer img` and `.mosaic img` already use 4/3), so the page doesn't jump while loading.
- Below the first screen: `loading="lazy" decoding="async"` (card grids, rails, thumbs, pet photos).
- The main image of the first screen (home mosaic, service detail photo): `fetchpriority="high"`, never lazy.
- `alt=""` for decorative images and for photos whose meaning is already in the text next to them (card titles); a real description when the photo is the content (pet photo on its detail page: "Milo, golden retriever").

## 6. Typography and numbers

- Columns of numbers and money, and stat numbers, use `font-variant-numeric: tabular-nums` so digits line up (add class `num` on table cells; `.stats b` and `.amount` should have it).
- Paragraph line length 60–75 characters (`max-width: 38rem` at 15px). Never full-width paragraphs on desktop.
- `text-wrap: balance` on h1/h2 and card titles; `text-wrap: pretty` on paragraphs.
- Heading levels don't skip (the layout's h1 → h2 → h3).
- Use the real ellipsis "…" in loading text and placeholders ("Saving…", "Sending…"), not three dots.
- Keep a value with its unit: `RM&nbsp;40.00`, `12&nbsp;kg`, `60&nbsp;min`, so they never break across lines.
- Format: money `RM 120.00` (`"0.00"`; whole-ringgit prices on cards may use `"0"`; thousands `"#,0.00"`), dates `yyyy-MM-dd`, date-times `yyyy-MM-dd HH:mm`, weight `0.00 kg`, phone `012-345 6789`.

## 7. Copy

- Short, plain sentences, second person ("your pet"), active voice.
- Buttons say exactly what happens, as verbs: "Book grooming", "Add Pet", "Confirm", "Find times", "Save changes". Never "OK", "Submit" or "Continue" when a specific verb exists.
- Title Case for page titles and buttons; sentence case for help text, stats labels and messages.
- Numerals for counts: "3 pets", "1 kennel left".
- Errors don't apologise and don't blame: what happened + what to do.
- Empty states invite the next action.
- Tables: "No record found."; list counts: `@Model.Count() of @Model.TotalItemCount record(s) | Page x of y`.
- Use the shop's words, not database names: "Receipts" not "Payments", "Check in" not "Update status".
