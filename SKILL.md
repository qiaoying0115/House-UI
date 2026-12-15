---
name: house-ui
description: UI rules, design tokens and component recipes for "The House" pet grooming & boarding site (ASP.NET MVC Razor views + Demo/wwwroot/css/app.css). Use whenever you create or change a page, view (.cshtml), partial, form, table, card, button, status pill, notification, CSS, animation, responsive layout or front-end behaviour in this project; when asked to "make it look like the rest of the site" or restyle; and when asked to "review my UI", "check accessibility", "audit design" or "review UX".
---

# The House — UI skill

The site has one hand-written design system in `Demo/wwwroot/css/app.css` and one behaviour file `Demo/wwwroot/js/app.js`. There is **no Bootstrap / Tailwind**. Build new UI from the existing classes; add CSS only when no pattern fits, and then use the tokens below exactly.

Look and feel: deep teal as the action colour, amber as the accent, a serif display face for headings and numbers, soft rounded cards with a gentle shadow. Calm and friendly, not a "corporate dashboard".

**Must** = non-negotiable. **Should** = the default; break it only with a stated reason.

## 0. How to use this skill

| Task | Read |
|---|---|
| Any UI change | This file (tokens, core rules, AI defaults, checklist) |
| Writing or changing markup: buttons, tables, cards, forms, states, images, copy | [references/components.md](references/components.md) |
| New page or flow, responsive work, animation, accessibility, or a UI review | [references/hci.md](references/hci.md) |
| **After every UI change, before saying it's done**, and as the last pass of a review | [references/self-check.md](references/self-check.md) — AI self-check built from three secondary sources (Vercel web-design-guidelines, ui-ux-pro-max, Addy Osmani frontend-ui-engineering). Secondary: the house rules in this file win on any conflict. |

When rules conflict, the higher one wins:
1. Accessibility (contrast, keyboard, labels, focus)
2. Touch and interaction (target size, feedback, no hover-only)
3. Never losing the user's data or state (input kept, URL state, confirm before destroying)
4. Performance (no layout jumps, lazy images, light animation)
5. Consistency with this site's tokens and patterns
6. Layout and spacing
7. Typography and colour details
8. Motion

## 1. Where things live

| What | Where |
|---|---|
| Layout shell (sidebar "dock", topbar, title, user menu, toast) | `Demo/Views/Shared/_Layout.cshtml` |
| All styles | `Demo/wwwroot/css/app.css` (`pager.css` is a legacy Bootstrap pager, overridden in app.css — don't edit it) |
| Global JS behaviours (`data-*` attributes) | `Demo/wwwroot/js/app.js` |
| Page-only JS | `@section foot { <script>…</script> }` in the view |
| Buttons next to the page title | `@section top { … }` in the view |
| Images / icons | `Demo/wwwroot/images/` (`logo.svg`, `dog.svg`, `cat.svg`, `service-defaults/`) |

Pattern per entity: `Index.cshtml` (stats + search form + `<div id="target"><partial name="_Index"></div>`), `_Index.cshtml` (the AJAX-replaceable list), `Create` / `Edit` (`.form`), `Detail` (`.table.detail.pairs`).

## 2. Design tokens

The CSS uses literal hex values (no CSS variables). Reuse these exact values; never invent a new grey, green or red.

**Colour**

Background colours (page, card surface, sidebar, input fill) are deliberately **not** part of these tokens. Keep whatever the stylesheet already uses and don't add new ones.

| Role | Value |
|---|---|
| Text | `#241f1a` |
| Muted text | `#6f675e` |
| Border | `#e3d9cc` (hover `#cfc3b2`), row divider `#efe8dc` |
| Primary (teal) | `#0f766e`, hover/dark `#115e59`, focus ring `#99e3da`, tint `#d7f3ee` |
| Accent (amber) | `#e08a2c`, price text `#b86112` |
| Error | `#c24141` |

Status pill colours (fill / text): blue `#dbeafe/#1d4ed8`, amber `#fdecc8/#9a5b08`, green `#d8f5e3/#157347`, red `#fde2e2/#b42323`, stone `#ece7df/#57534e`.

**Notification colours**

Every message the system shows uses one of these kinds. The kind follows from meaning, not taste: same meaning, same colour, everywhere.

| Kind | When | Fill | Border | Text | Class |
|---|---|---|---|---|---|
| Info / busy | Working on it, neutral info, "code sent to your email" | `#e7f6f3` | `#b7ebe4` | `#115e59` | `.notice.info` |
| Success | Saved, paid, confirmed | `#d8f5e3` | `#a7e3bf` | `#157347` | `.notice.ok` |
| Warning | Needs attention but not failed: cooldown, limit close, expiring soon | `#fdecc8` | `#f3d28e` | `#9a5b08` | `.notice.warn` |
| Error | Failed or blocked: server error, not allowed, expired session | `#fde2e2` | `#f3b5b5` | `#b42323` | `.notice.error` |
| Neutral | Plain hint with no state | `#f6f1e7` | `#e3d9cc` | `#241f1a` | `.notice` |
| Toast | One-line result after a redirect (`TempData["Info"]`) | `#115e59` | none | `#fff`, shadow `rgba(17,94,89,.28)` | `.info` (layout) |
| Field error | Validation under one input | input border `#c24141`, input fill `#fff7f7` | | `#c24141`, 13px | `.field-validation-error` (automatic) |
| Count badge | Unread / waiting count on a nav item or tab | `#e08a2c` | none | `#2a1604`, 12px bold | `.badge` |

Notification rules:
- Put the message **where the user is looking**: field errors under the field, a form-level problem at the top of the form (`asp-validation-summary`), a page result in the toast, a long-running action in a `.notice` next to its button.
- Toasts disappear after 5s: never put anything the user must read or act on in a toast. Errors stay until fixed.
- Text says what happened and what to do next: "Code expired. Register again." not "Error 400".
- Colour is never the only signal: the words carry the meaning too.
- Live notices get `role="status"` (info/ok/warn) or `role="alert"` (error).

**Type**
- Body/UI: `"Outfit", Roboto, sans-serif`, 15px / 1.5 (16px for inputs on phones). Weights used: 400, 500, 550, 650, 700.
- Display: `"Fraunces", "Iowan Old Style", Palatino, serif`, weight 640, negative letter-spacing (−.02 to −.045em). For h1/h2/h3, big numbers (`.stats b`, `.amount`), prices.
- Sizes: h1 32px, h2 28px, card h3 19–22px, small/meta 12–13px.
- Numbers in columns use tabular figures; paragraphs max 60–75 characters per line (details in components.md §6).

**Shape & depth**
- Radius: inputs/buttons 10px, small chips 8px, cards/tables 16–20px, hero board 28px, pills/search bar `999px`.
- Shadow (standard card): `0 1px 2px rgba(36,31,26,.04), 0 10px 28px rgba(36,31,26,.06)`. Primary button: `0 6px 14px rgba(15,118,110,.22)`.
- Motion: .15s buttons, .18s cards, .2s drawer, .35s image zoom; only `transform`/`opacity` move (hci.md §5).

**Spacing by relatedness (proximity)**

Distance tells the user what belongs together. Pick the gap from **how related** two things are:

| Relationship | Gap | Examples |
|---|---|---|
| Parts of one item | 2–6px | number + caption in `.stats`, label text + its hint, icon + text |
| Items in one group | 8–12px | buttons in a row (8), pills (8), form rows (10–12), search controls (8) |
| Sibling blocks of the same kind | 14–18px | card grid (18), stats tiles (15), search bar → list (18) |
| Different sections of a page | 22–28px | stats → search (22), chapter → chapter (28) |
| Major page regions | 36–48px | intro steps → menu (36), end of page (48) |

- The gap **between** groups is clearly bigger than the gap **inside** a group (about 2×).
- A label sits closer to its own input than to the field above it.
- A validation message sits directly under its field.
- Actions sit next to the thing they act on.
- A container's padding is at least the gap between the things inside it.
- Only these steps: 4, 6, 8, 10, 12, 14, 16, 18, 22, 28, 36, 48px.

## 3. Page skeleton

```cshtml
@{
    ViewBag.Title = "Kennel | Index";   // "Entity | Action" — layout shows it as the h1
    // ViewBag.Bare = true;             // hide the title bar (home / landing pages)
    // ViewBag.Back = "/Kennel"; ViewBag.BackName = "Kennels";  // override the ← back pill
}

@section top {
    <a class="btn primary" href="/Kennel/Create">+ Add Kennel</a>
}

<!-- page content -->
```

- The layout already renders the h1, back pill, user menu and toast. Don't add another page title.
- One primary action per screen, in `@section top`.
- New sidebar links go in `_Layout.cshtml` with an `Active()` match; grouped ones inside `<details class="nav-menu">` with `<b>` labels.

## 4. Core rules

- **Must** navigate with `<a href>` (styled `.btn` / `.btn.primary` when it should look like a button) so Ctrl/Cmd-click and "open in new tab" work. `<button>` is only for actions. `data-get` is legacy.
- **Must** change data only with POST (`data-post` or a form), and **should** confirm or ask a reason before destructive actions.
- **Must** keep page state in the URL: search terms, filters, sort, page, selected tab. Refresh or a shared link shows the same view (`ajaxSuccess` in app.js already does this for AJAX lists).
- **Must** give every component the states it can be in: default, hover, focus-visible, active, selected, disabled, loading, empty, error, success (components.md §2).
- **Must** keep what the user typed after a failed submit and focus the first error.
- **Must** use the right input `type` / `inputmode` / `autocomplete` and never block paste (components.md §4).
- **Must** reserve image space (`width`/`height` or `aspect-ratio`) and lazy-load images below the first screen.
- **Must** keep the focus ring, text contrast 4.5:1, labels on every input, `aria-label` on icon-only buttons.
- **Should** use one primary button per area, at most 4 stat tiles per row, and only the columns the role needs.

## 5. AI design defaults to avoid

AI-generated pages tend to fall into the same handful of looks. They make a site feel templated rather than designed for its subject. Don't reach for any of these by default. Use one only when it is clearly the best fit for this site, and say why.

| Default to avoid | Do instead |
|---|---|
| Cream / off-white "paper" background with a terracotta or orange accent | Colours drawn from the subject (here: grooming-room teal, warm amber) used with purpose |
| Near-black background with an acid-green or neon accent | A dark surface only where it means something (the sidebar), with the brand accent |
| Purple / indigo gradients, gradient accents on everything | Flat brand colours; at most one gradient, where it explains something |
| "Broadsheet" layout with hairline rules everywhere | Group with spacing and cards, not lines |
| Generic SaaS card kit: identical icon + title + text cards in a 3-column grid | Cards only for real objects (a pet, a service, a branch) with real content and photos |
| Hero = huge number, tiny label, supporting stats, gradient accent | Open with the most characteristic thing of the subject: pets being groomed, the booking action |
| ALL-CAPS eyebrow labels above every heading | A plain heading; a label only when it adds information |
| Middle-dot meta strings ("A · B · C") | Normal sentences or separate fields |
| "WORD — fragment" labels and taglines | A plain sentence |
| One accented / italic / coloured word inside a headline | Let the whole headline carry the weight |
| Labels above content that just repeat what the content says | Remove the label |
| Numbered markers (01 / 02 / 03) for things that aren't a sequence | Numbers only for real steps in order |
| Monospace font for data labels and ids | The body font; tabular figures for numbers |
| Arrows on every link ("Read more →") | Clear link text; arrows only for "next step" in a flow |
| Fade-and-slide-up on every section, hover lift on every card | One considered motion moment; motion that answers a user action |
| The same large radius and heavy shadow on everything | Radius and depth by role (inputs 10px, cards 16–20px; shadow only on raised surfaces) |
| Overused fonts (Inter, Roboto, Arial, Space Grotesk) as the visible face | This site's pair: Fraunces for display, Outfit for UI (Roboto stays only as a fallback) |
| Lorem ipsum, stock-photo filler, fake stats | Real content from the database or real copy |

**How this applies to The House.** The site already uses a few of these: a warm paper-tone background with amber, uppercase eyebrows (`.eyebrow`, `.lead`, table headers, hero stat labels), middle-dot strings (the "Entity · Action" title, the home eyebrow, the footer), the big-number stats board in the home hero, and hover lift on `.offer` cards. These are the established brand, and the owner's wishes win over this list. So:
- Keep them where they are. Don't add more of them: no new eyebrows, no new middle-dot strings, no new number-stat heroes, no new hover-lift card types.
- In new pages and components, use the "Do instead" column.
- If a page is being redesigned anyway, prefer replacing these with the alternative, and say so in the summary.

Also: **spend boldness in one place per page** (one strong photo, or one big number, or one dark panel, not all three). After building, do a "remove one accessory" pass: take out one decoration, label or effect and check the page is still clear.

## 6. Code anti-patterns (flag in reviews, never write)

- `<div>` / `<span>` with a click handler → `<button>` or `<a>`.
- `<button data-get>` to go to another page → `<a class="btn">`.
- A GET link that changes data → `data-post`.
- `outline: none` with no visible replacement.
- `user-scalable=no` or `maximum-scale=1` in the viewport meta.
- `transition: all`, or animating `top`/`left`/`width`/`height`/`margin`.
- A placeholder used as the only label.
- Anything that blocks paste.
- Actions reachable only by hover.
- Emoji as icons (use inline SVG with `aria-hidden="true"`, or text).
- Icon-only button without `aria-label`.
- `<img>` without dimensions or aspect-ratio.
- New hex colours outside the tokens; new inline `style=""` (except data-driven widths like `.bars`).
- More than one `autofocus` on a page, or autofocus on a list page's search box.
- An error message only in a toast.

## 7. Before building a new page: design contract

Write these 4–5 lines (in your plan or reply) before writing markup:
1. **Job** — what the user comes here to do, in one sentence.
2. **Primary action** — the one main button and where it sits.
3. **Content per role** — what Customer / Staff / Admin each see.
4. **States** — empty, loading, error, success, no permission: which apply and what each shows.
5. **Patterns** — the existing classes it uses, and which AI defaults (§5) it deliberately avoids.

## 8. Reviewing UI

When asked to review UI, check against this file and the references in the priority order of §0, then run the secondary checklists in `references/self-check.md` and add what they find (house rules decide any conflict). Output findings grouped by file, one line each, highest priority first, no preamble:

```
Demo/Views/Pet/Index.cshtml:10 - [must] navigation uses <button data-get>; use <a class="btn primary" href="/Pet/Create">
Demo/wwwroot/css/app.css:754 - [should] toast animates `top`; animate transform instead
✓ Demo/Views/Kennel/Create.cshtml
```

Tag each finding `[must]` or `[should]`. Keep each line short: the problem and the fix. End with one line saying what wasn't checked (e.g. pages that need a login).

## 9. Known gaps (fix when touching them, don't copy them)

Fixed on 2026-12-15 (don't reintroduce): `data-get` navigation buttons, toast animating `top`, "..." in loading text, Home category not in the URL, autofocus on list search boxes, missing `scroll-margin-top`, page-wide sideways scroll from wide tables, unlabeled search boxes and filters, destructive buttons styled like normal ones.

Still open:
- Colours are repeated hex literals. For a big restyle, introduce `:root` custom properties with the token names above first and replace all literals; don't half-convert.
- `.muted` uses `#6b7280` (off-palette); prefer `#6f675e`.
- Some views still use inline `style=""`.

## 10. Checklist before finishing a UI change

1. Existing classes used; any new CSS sits in the right `/* Section */` of app.css and uses only the tokens (no new background colours).
2. No new AI defaults from §5; boldness spent in one place; one accessory removed.
3. Spacing follows relatedness; labels next to inputs; actions next to their object.
4. Navigation is `<a>`, data changes are POST, page state is in the URL.
5. Every component has its states; results and errors use the right notification kind and place.
6. Forms: visible labels, right input types, paste allowed, input kept and first error focused after failure, `data-disable-submit` on create/payment forms.
7. Images have dimensions and lazy loading where below the fold; numbers use tabular figures; units don't wrap.
8. Accessibility: contrast, focus ring, keyboard, `aria-label`s, live regions.
9. Works at 375 / 768 / 1024 / 1280px and with the drawer open; nothing scrolls sideways except tables.
10. Motion only on transform/opacity, short, respects reduced motion.
11. Title set as `"Entity | Action"`; main action in `@section top`.
12. Checked in a browser (run the Demo project), including keyboard focus and the print view for receipts.
13. Ran the secondary AI self-check (`references/self-check.md`) and ended the reply with its short self-check block, listing anything not checked.
