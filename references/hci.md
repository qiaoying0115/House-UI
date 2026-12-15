# HCI, accessibility, responsive layout and motion

Read this when designing a new flow or page, doing responsive or animation work, or reviewing UI. Tokens and core rules are in `../SKILL.md`.

## 1. Nielsen's 10 heuristics, applied here

| Heuristic | How it shows up in this site |
|---|---|
| 1. Visibility of system status | Toast after every change; "Save" turns into "Saving…"; status pills on every booking; "x of y record(s), page n of m" above lists; active item in the sidebar; busy `.notice` for slow actions (email). |
| 2. Match the real world | Shop words, not database words: "Check in", "Kennel", "Receipts", "Book grooming". RM money, local date format. Pet name next to every pet id. |
| 3. User control and freedom | ← back pill, Cancel next to Save, Clear on the search bar, Reset on forms, `Esc` closes the menu. Cancelling a booking is possible until the rules say no. |
| 4. Consistency and standards | Primary action always top-right of the title; same pill colour = same meaning; same `Index` / `_Index` / `Detail` pattern for every entity; logo top-left goes home, account menu top-right (Jakob's law: work like the sites people already know). |
| 5. Error prevention | Dropdowns instead of free text; past time slots and full kennels not offered; `maxlength` from the ViewModel; confirm or reason before destructive actions; double-submit lock; right keyboard per field. |
| 6. Recognition over recall | Names shown with ids; search words stay in the box and in the URL; filters visible, not in a menu; selected options stay highlighted. |
| 7. Flexibility and efficiency | Autofocus on the first create/login field; Enter submits search; sortable columns; AJAX updates; deep links (`/GroomingAppointment/Create?service=G001`); links open in a new tab with Ctrl/Cmd-click. |
| 8. Aesthetic and minimal design | One primary button per area; at most 4 stat tiles per row; only the columns the role needs; empty sections replaced by one `.empty` line. |
| 9. Help users recover from errors | Message next to the problem, in plain words, with the way out ("Code expired. Register again." + link). Input kept after a failed submit; focus on the first error. |
| 10. Help and documentation | Short `.field-help` under tricky fields and one-line rules under detail tables ("Type must match the pet species…"), not a separate help page. |

## 2. Laws for sizing and placing things

- **Fitts's law** (bigger and closer = faster to hit): the primary button is the largest; actions sit next to their object; touch targets at least 44×44px on phones, at least 24×24px anywhere (WCAG 2.2), with at least 8px between neighbouring targets; destructive buttons away from the primary one and never the same colour.
- **Hick's law** (more choices = slower decision): split big choices into steps (Book Now first asks Grooming or Boarding, then shows one form); group the sidebar into Records / Manage with sub-labels; pick defaults (sort, filters) so most people never change them.
- **Miller / chunking**: forms in groups of about 5–7 fields; long numbers broken up (`RM 1,250.00`, `012-345 6789`).
- **Gestalt**: proximity (spacing by relatedness in SKILL.md), similarity (same style = same kind of thing), common region (a card or table border groups its content), figure–ground (dark sidebar vs light content).
- **Response time**: under 0.1s feels instant (hover, press, selection); around 1s needs a busy state (button text, disabled); over 10s needs progress text and a timeout message (email resend: 25s, then a clear error).
- **Progressive disclosure**: common fields first, details on the Detail page; `<details>` for secondary info; admin tools only in Manage.
- **Serial position / F-pattern**: most important column first (Id / name), most important stat first, main action where the eye ends the line (top-right, or the first button in a form's `<section>`).

## 3. Accessibility (WCAG 2.2 AA)

- Contrast: text at least 4.5:1, large text (24px, or 19px bold) 3:1, icons and input borders 3:1. Error and success text must also pass 4.5:1. Muted text stays `#6f675e`, never lighter.
- Every input has a visible label; icon-only buttons have `aria-label` (‹ › rail buttons, ☰ menu).
- Native elements first: `<button>` for actions, `<a href>` for navigation, `<details>` for disclosure. ARIA only when HTML has nothing.
- Keyboard: everything reachable with Tab in reading order, operable with Enter/Space, menus closable with `Esc`, focus never trapped except inside an open drawer/dialog, and returned to the opener when it closes.
- Focus ring always visible (`#99e3da`, 2px). The sticky topbar must not cover the focused element: give anchor targets and focusable blocks `scroll-margin-top` of about the topbar height.
- Live messages: `role="status"` / `aria-live="polite"` for notices and the toast, `role="alert"` for errors. Link field errors with `aria-describedby` (unobtrusive validation's span is next to the field; keep that order).
- Images: `alt=""` for decoration, real alt for content. Decorative SVG icons `aria-hidden="true"`.
- Colour is never the only signal (pills show words, selected items also change fill or weight).
- Headings in order (h1 from the layout, then h2, h3).
- Never disable zoom (`user-scalable=no`, `maximum-scale=1`).

## 4. Responsive layout

Implemented in the `/* Responsive */` block at the end of `app.css`. Desktop-first breakpoints:

| Width | Layout |
|---|---|
| > 1100px | Fixed 252px sidebar, 4 stat tiles per row, two-column hero, `.form.fields` 4 columns. |
| ≤ 1100px | Sidebar stays. Stats 3 per row; `.split` and `.form.fields` 2 columns; `.ways` 2 columns. |
| ≤ 900px | Sidebar becomes an off-canvas drawer (☰ `.nav-toggle`, `.scrim` behind; `Esc` or tapping the scrim closes it). Logo in the topbar, page title on its own row. One column for `.cover`, `.choices`, `.ways`, `.split`, `.shops`. Stats 2 per row. Forms one column, label above the input. Search bar full-width. List tables scroll sideways inside their card; `.detail.pairs` one pair per row. Inputs 16px (stops iOS zoom). |
| ≤ 560px | Logo icon only, avatar-only user menu, title buttons full width, smaller headings. |
| `pointer: coarse` | Buttons, nav links and menu links at least 44px tall. |

Rules for new UI:
- Let it reflow on its own first: `grid-template-columns: repeat(auto-fill, minmax(min(240px, 100%), 1fr))` or `flex-wrap`. Media queries only for real layout changes.
- Nothing in `main` wider than the screen: any fixed width over 320px also gets `max-width: 100%`.
- Wide data stays in a `.table`: at every width a list table scrolls sideways inside its own card, never the page. Keep all rows in one `<tbody>` (no `<thead>`), or header and body columns won't line up. Don't hide the column that holds a row's only action.
- Row actions go in `<td class="actions">`; destructive ones get `class="danger"`.
- Anything that opens on hover must also open on tap and keyboard focus.
- Use `min-height: 100dvh` rather than `100vh` for new full-height areas (mobile browser bars).
- Test at 375px, 768px, 1024px and 1280px, plus with the drawer open.

## 5. Motion

- Motion explains a change (something opened, moved, was added). It is never decoration on its own.
- For movement, animate only `transform` and `opacity`. Colour changes on hover are fine. **Never** `transition: all`, and never animate `top`, `left`, `width`, `height` or `margin`.
- Durations: 100–150ms for press/hover, 180–250ms for opening panels and drawers, at most ~350ms for anything. Exit animations are shorter than entry (about 60–70%).
- Visible feedback within 100ms of a click or tap.
- One considered moment per page beats effects everywhere: no fade-and-slide-up on every section, no lift-on-hover on every card in new components.
- If several items animate in, stagger by 30–50ms, and keep it short.
- Animations must not block input and must be interruptible.
- Toasts stay 3–5s (ours: 5s). Errors never disappear on their own.
- `prefers-reduced-motion: reduce` turns transitions off (already global in app.css); anything new must respect it.
- Nothing auto-moves for more than 5s without a way to pause it.
