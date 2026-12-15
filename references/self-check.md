# AI self-check (secondary sources)

Run this **after** building or changing UI and **before** saying the work is done, and as the last pass of a UI review. It condenses three public skills into checklists. They are **secondary**: `../SKILL.md`, `components.md` and `hci.md` are the primary rules for this site. When a check below disagrees with them, the house rule wins (see "Conflicts" at the end).

Sources (paraphrased, not copied):
- A. [vercel-labs/agent-skills · web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) (rules from [vercel-labs/web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines))
- B. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (priority table and quick reference)
- C. [addyosmani/agent-skills · frontend-ui-engineering](https://github.com/addyosmani/agent-skills/tree/main/skills/frontend-ui-engineering)

## How to run it

1. Only check the files you changed (and the pages they render on).
2. Go through B first (it is ordered by impact), then A for detail, then C's red flags and verification.
3. Fix every failed item that applies, or say why it doesn't apply.
4. End your reply with a short self-check block:

```
Self-check (house-ui + secondary):
- house-ui checklist: pass
- B priority checks: pass (touch targets 44px on new buttons)
- A web interface rules: fixed 2 (img dimensions, "..." → "…")
- C states & red flags: empty state added; error state not reachable in this view
- Not checked: pages behind login at 375px
```

Never claim "pass" for something you didn't look at; list it under "Not checked".

## B. Priority checks (ui-ux-pro-max)

Checked in this order; stop and fix a higher category before polishing a lower one.

| # | Category | Check | Fail if |
|---|---|---|---|
| 1 | Accessibility | Text 4.5:1, large text 3:1; error/success text also 4.5:1; focus ring 2–4px and visible; not hidden by sticky UI; labels on inputs and icon buttons; colour not the only signal | A focus ring is removed, an icon button has no name, a field has only a placeholder |
| 2 | Touch & interaction | Targets 44×44px on touch (24×24px minimum anywhere), 8px between targets; feedback within 100ms; no hover-only actions; inputs at least 44px tall on phones | Two small buttons touch each other, something appears only on hover |
| 3 | Performance | Images sized and lazy below the fold; animation only on transform/opacity; long lists paged (this site pages server-side) | Layout jumps while images load, `transition: all` |
| 4 | Style | Consistent tokens, no raw new hex in components, one visual language (no mixing flat and skeuomorphic), no emoji as icons | A new colour or emoji icon appears |
| 5 | Layout | Works at 375 / 768 / 1024 / 1440px; text reflows; no page-level sideways scroll; `dvh` not `vh` for full-height areas | Anything except a table scrolls sideways on a phone |
| 6 | Typography & colour | Body line-height 1.5–1.75; line length 60–75 chars desktop, 35–60 phone; consistent type scale | A paragraph runs the full width of a wide screen |
| 7 | Animation | 1–2 animated elements per view; stagger 30–50ms; exit ≈ 60–70% of enter; respects reduced motion | Every section fades in |
| 8 | Forms | Visible labels; validate on leaving a field; input kept after a failed submit; first error focused; paste allowed; right input types and autocomplete; password show/hide; errors say cause + fix | A failed submit clears the form |
| 9 | Navigation | Current place is visible (active nav item, title, back link); menus reachable on touch and keyboard | The user can't tell which page they're on |
| 10 | Charts / data | Charts and data blocks have loading, empty and error states | A blank area when there is no data |

Also from B:
- Disabled controls look disabled (reduced opacity + not-allowed cursor) and stay readable.
- Toasts auto-dismiss in 3–5s; errors never auto-dismiss.
- Empty states have a message and an action.
- Slow loads (> ~1s) show a loading state; prefer a placeholder of the final shape over a bare spinner when the shape is known.

## A. Web interface rules (Vercel)

**Accessibility & semantics**
- [ ] Icon-only buttons have `aria-label`; decorative icons `aria-hidden="true"`; decorative images `alt=""`.
- [ ] Toasts and validation messages are announced (`aria-live="polite"` / `role="status"`, `role="alert"` for errors).
- [ ] Semantic HTML before ARIA; headings in order; anchors to headings have `scroll-margin-top`.
- [ ] No `<div>`/`<span>` with click handlers.

**Focus**
- [ ] Visible focus via `:focus-visible`; never `outline: none` without a replacement.
- [ ] Sticky elements never cover the focused element.

**Forms**
- [ ] Correct `type`, `inputmode`, `autocomplete`, and a meaningful `name`.
- [ ] Paste never blocked.
- [ ] Checkbox/radio and its label are one click target (`<label><input> text</label>` or `for`).
- [ ] Submit stays enabled until the request starts, then shows progress ("Saving…").
- [ ] Errors inline next to the field; first error focused after submit.
- [ ] Placeholders show an example and end with "…".
- [ ] `autocomplete="off"` on non-personal fields that browsers would wrongly fill.
- [ ] Warn before leaving a form with unsaved changes (long forms).

**Animation**
- [ ] Honors `prefers-reduced-motion`.
- [ ] Only `transform`/`opacity` animate; never `transition: all`.
- [ ] Auto-moving content over 5s can be paused; animations can be interrupted.

**Typography & content**
- [ ] Real ellipsis "…", curly quotes where quotes appear in copy.
- [ ] Non-breaking space between a number and its unit (`RM&nbsp;40`, `12&nbsp;kg`).
- [ ] Loading text ends with "…".
- [ ] `tabular-nums` for number columns.
- [ ] `text-wrap: balance` on headings.
- [ ] Layout survives very short, average and very long content (long pet names, empty notes, long addresses).
- [ ] Empty lists and empty strings render a proper empty state, not a broken layout.

**Images**
- [ ] Explicit `width`/`height` (or CSS `aspect-ratio`).
- [ ] `loading="lazy"` below the fold; `fetchpriority="high"` on the main first-screen image.

**Navigation & state**
- [ ] URL reflects filters, tabs, sort, pagination and open panels.
- [ ] Navigation uses real `<a href>` so Ctrl/Cmd-click works.
- [ ] Destructive actions need a confirmation (or an undo window).

**Touch & layout**
- [ ] `touch-action: manipulation` on controls (no double-tap delay).
- [ ] Drawers/modals use `overscroll-behavior: contain` so the page behind doesn't scroll.
- [ ] Gestures have a tap/keyboard alternative.
- [ ] Autofocus only for a single primary input, and not where it would pop a phone keyboard over content.
- [ ] Respect `env(safe-area-inset-*)` for anything fixed to screen edges on phones.
- [ ] Native `<select>` has explicit `background-color` and `color`.

**Hover & copy**
- [ ] Every button and link has a hover state; interactive states increase contrast.
- [ ] Active voice, second person; specific button labels ("Save changes", not "Continue"); numerals for counts; error messages include the fix.

**Anti-patterns to grep for**
`user-scalable=no`, `maximum-scale=1`, `onpaste` + `preventDefault`, `transition: all`, `outline: none`, `onclick` on `div`/`span`, `<img` without size, `...` in UI text.

## C. Frontend engineering checks (Addy Osmani)

**Every component has these states** (house mapping in `components.md` §2): loading, empty, error, success, and no-permission. A component that only handles the happy path fails.

**Design system adherence**
- [ ] Spacing only from the scale (house: 4–48px steps); no one-off values like 13px.
- [ ] Colours and radii from tokens; no new ones.
- [ ] Reuse an existing component before making a new one; a new pattern needs a reason.

**Accessibility (WCAG AA)**
- [ ] Headings don't skip levels.
- [ ] Native `<button>` for actions; keyboard works end to end (Tab through the whole page once).
- [ ] Dialogs/drawers move focus in when opened and back to the opener when closed.

**Responsive**
- [ ] Checked at 320, 768, 1024 and 1440px.

**Avoid the "AI aesthetic"** (overlaps with SKILL.md §5): default purple/indigo, gradients everywhere, the same big radius on everything, generic hero, lorem ipsum, stock card grids, heavy shadows everywhere.

**Reference-led quality**: before a new page, look at 2–3 existing pages of this site that do something similar and match them (never copy another product's branding).

**Red flags — stop and fix if you catch yourself:**
- Saying "it looks fine" without opening it in a browser.
- Only testing the happy path (no empty / error / long-text case).
- Adding a new colour, spacing value or component "just this once".
- Making something clickable that isn't a button or link.
- Hiding information on mobile instead of reflowing it.
- Skipping keyboard testing because "people use a mouse".

**Common rationalizations — not accepted:**
- "Accessibility can come later" → it's priority 1 here.
- "It's just an internal staff page" → staff use it all day; same rules.
- "The design system doesn't have this, so I'll invent it" → extend the system in app.css with tokens, or reuse the nearest pattern.

**Verification before done:**
- [ ] No errors in the browser console.
- [ ] Tab through the page: every control reachable, focus visible, order sensible.
- [ ] Viewed at phone and desktop width.
- [ ] Empty, error and long-content cases looked at (or stated as not checked).

## Not applicable here (skip)

React/component-file structure, state-management ladders, optimistic updates, list virtualization (lists are paged on the server), dark mode / `color-scheme`, `theme-color` meta, RTL, `Intl.*` formatting (formats are fixed by house rules), CSV design search tools, design "dials".

## Conflicts — the house rule wins

| Secondary says | House rule |
|---|---|
| Body text at least 16px on mobile (B) | Body stays 15px; inputs are 16px on phones (iOS zoom). Don't change body size per page. |
| Type scale 12/14/16/18/24/32 (B) | Use the house sizes in SKILL.md §2. |
| No horizontal scroll (B) | No **page** scroll; `.table` may scroll sideways inside its own card on phones. |
| Breakpoints 375/768/1024/1440 (B), 320/768/1024/1440 (C) | Layout breakpoints are 1100 / 900 / 560px; *test* at 375, 768, 1024 and 1280–1440px. |
| Title Case for headings and buttons (A) | Title Case for page titles and buttons; sentence case for help text, labels and messages. |
| Spacing in 0.25rem steps (C) | House spacing steps 4, 6, 8, 10, 12, 14, 16, 18, 22, 28, 36, 48px. |
| Skeletons instead of spinners (B, C) | Pages render on the server; use loading text / `.notice.info`, and a placeholder of the final shape only for AJAX areas that take > 1s. |
| Avoid cream background, uppercase eyebrows, middle dots (C's and Anthropic's AI-aesthetic lists) | Keep the existing ones, add no new ones (SKILL.md §5). |
