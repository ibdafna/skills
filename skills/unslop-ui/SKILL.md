---
name: unslop-ui
description: Use before drafting UI and for the first feedback pass on UI design, frontend screens, mockups, landing pages, and visual audits. Cut redundant copy and decoration, then check hierarchy, layout, optical math, data, icons, motion physics, touch, and focus before review or release.
---

# Unslop UI

## When to use

Before drafting any UI, identify the decision the reader needs to make and
the mode of the surface. Operational tools (apps, dashboards, admin views)
optimize for scan speed, consistency, and restraint. Persuasion or showcase
surfaces (landing pages, onboarding) earn expressive polish. Open the
design system, inspect the current render if one exists, and trace the
data in rule 6. Pick a difficult record for the first draft.

Make **the delete round** your first feedback pass on every draft.
Run it before requesting design review or shipping. Remove the tells
below, render again, then adjust what remains. Finish with the audit.

If the project has its own design file (such as `DESIGN.md`), read it
alongside this skill. Use the product's tokens and components wherever
examples differ. Never override product requirements, accessibility, or
the existing design system to satisfy a rule below.

## The Slop List

1. **Eyebrows.** Cut generic all-caps kickers above headings.
2. **Pulse icons.** Stop pulsing dots and icons. Allow a pulse only for
   a live activity state explicitly defined by the design system.
3. **Glowing text.** Remove neon halos. Fix the foreground contrast.
4. **Section naming.** Delete scaffolding like "FEATURES" and "SECTION 01".
5. **Decorative separators.** Remove rules between sections when a
   larger gap already shows the boundary.
6. **Mixed typefaces.** Remove stray serif headings from a sans product.
7. **Emoji and Unicode chrome.** Replace pictograms and symbol separators
   with proper icons or space.
8. **Scroll reveals.** Make content visible without a fade-up on scroll.
9. **Default icons.** Question automatic Lucide installs on new sites.
   Remove hand-drawn SVGs mixed into a library.
10. **Purple gradients.** Strip unrequested purple and off-palette washes.
11. **Nested cards and side accent stripes.** Never nest cards inside cards,
    and drop colored bars down one side of a rounded box. Use spacing, a
    divider, or a full subtle border.
12. **Dashboard heroes and filler metric grids.** Operational screens start
    inside the task, not with a marketing hero, fake dashboard screenshot,
    or default metric-card grid.

## 1. Delete the text and name things concretely

Hide one line at a time. Can someone still tell what happened, what
they can do, and what the action will cost? If yes, cut the line.

- Under "Invite a teammate", drop "Enter their email below to invite
  them". Keep the Email label and the invitation's access level.
- Above a chart titled "Requests per day", cut "This chart shows daily
  requests". Keep the time range, units, and any gaps in collection.
- If the navigation and panel repeat a title, keep one visible heading.
  Preserve accessible names, heading structure, and recovery instructions.
- Cut SaaS filler ("command center", "seamless", "unlock clarity"). Name
  buttons for the specific action ("Save API key", not "Continue") and
  include recovery steps in error messages.

Never use emoji or raw symbols such as `->`, `·`, `✓` or `•` in UI chrome.
Split "Brand name · 3h" into separate name and time elements with a gap.
Let the name wrap while the time stays intact. Preserve user content.

Name tokens, classes, and components for the control, state, or job.
Use `button-hover`, `border-focus`, and `InviteButton`. Replace a vague
name like `button-quiet` with the actual role, such as `button-secondary`.

## 2. Use one typeface, fewer sizes, and optical alignment

Choose one UI family. If the brand reserves serif for a marketing hero
`h1`, forbid it in product UI. Check the diff for font imports, family
overrides, and shared heading styles that could leak across surfaces.

Start with three or four steps. On a new screen, try 20px for the title,
16px for headings and primary content, and 14px for metadata. When the
project defines a type scale, select roles from it instead of inventing
literals.

On a chat screen with a single input, use an ordinary heading for the
prompt. A semantic `h1` needn't occupy 32px. Keep the sender and time
at the same size and step the time down one neutral shade. Squint at
the render to see whether the message still reads first.

Apply these typography and optical alignment rules by default:

- Set `font-variant-numeric: tabular-nums` on live counters, prices,
  timers, and numeric table columns so digits align and never jitter.
- Pair `text-wrap: balance` on headings with `text-wrap: pretty` on body
  paragraphs, and use `-webkit-font-smoothing: antialiased` on macOS.
- Align sidebar icons, labels, and counts on dedicated columns rather
  than ad-hoc padding.
- Align optically where geometry looks off: give icon+text buttons
  slightly less padding on the icon side, reserve uniform title lines in
  card grids so prices and buttons sit on one baseline, and match eye
  height across portrait rows.

## 3. Group by proximity, align nested corners, and keep edges quiet

Use the spacing scale for every gap and inset. If the scale jumps from
16px to 20px, replace every 18px spacing literal. Choose 16px within a
group or 20px between groups. Use the project's actual steps.

Apply the **principle of proximity**. A label should sit closer to its
input than to the previous field. Try 4px from label to input and 16px
between fields. Keep an error with its field. Compare the rendered
heights of neighboring buttons and inputs against the control tokens.

For nested rounded rectangles with an even inset, align the centers of
the two arcs. Measure from the outer edge to the inner shape's edge.

**`outer_radius = inner_radius + padding`**

- A 12px inner radius with 8px padding needs a 20px outer radius.
- A 6px field radius plus an 8px inset fits a 14px sheet.
- Count any border in the total inset. A 1px border plus 8px of space
  measures 9px edge to edge.

Choose the two radius tokens and the inset together. Snap to a combination
that satisfies the equation. Equal radii with positive padding widen
the gap at the corners. If no tokens fit, simplify the nesting. Check
the gap along the curve at high zoom.

Keep 1px hairlines for structural seams (sidebars, table rows, inputs).
For raised surfaces (cards, popovers, menus) prefer a subtle translucent
shadow over heavy solid borders, and give photos a subtle inset outline
(`outline: 1px solid rgba(0, 0, 0, 0.1); outline-offset: -1px`, lightened
in dark mode) so light images do not melt into the background.

## 4. Give color a job

Reserve the strongest accent for one primary action per screen.
On an invite form, emphasize "Send invite". Keep "Cancel" neutral.
Remove any wash or tint outside the palette. Never add purple by default.

Build hierarchy with a multi-step neutral ramp. Move a loud timestamp
one step toward the surface. Move a faint label or focus ring one step
away. Recheck contrast in both themes after each change.

Pair status color with a word or an established icon. Hide color and
check that a failed job still looks different from a queued one.

## 5. Use one icon system and size it in context

On greenfield projects and marketing sites without a prescribed set,
prefer Phosphor Icons, Hugeicons, or Tabler. Compare the same few actions
at their intended size and pick one family. Skip the automatic Lucide
install.

In a locked system, keep its library, wrapper, and native platform icons.
Never add a second pack or hand-draw matching SVGs. Explicit brand
marks and dedicated product glyphs are separate assets.

- Inline, match a chevron to the visible letter height. Reduce it if
  the arrow draws the eye before the link.
- In an icon-only button, center the glyph in a generous hit target.
  Use the platform control height, give the button an accessible name
  (`aria-label`), and tap near each edge to confirm the whole button
  responds.

## 6. Design with real data, honest geometry, and overflow guards

Read the backend handler, API contract, and database schema before
drawing the happy path. Check nullability, length limits, ordering,
pagination, and which actions the current user can take.

Inspect an authorized sample. Reproduce its shape locally with private
values removed. Keep long names, uneven counts, missing fields, and
outliers. Use official brand marks at their real aspect ratios. Skip
cliche placeholder names ("Sarah Chen", "Jane Doe").

- Try the longest name beside an error and a retry action at phone width.
- Plot the spike and the quiet days. Leave missing observations distinct
  from zero. Use monotone interpolation so curves never draw false peaks
  above measured values, and pick domain-true axis origins (start sleep
  charts at noon so overnight spans do not split).
- Fix geometric edge bugs: trim `strokeWidth / 2` off each end of rounded
  segmented arcs so gaps stay visible, leave a 4-module quiet zone around
  QR codes, and include bottom-sheet height in map camera fit padding.
- Render loading, empty, partial, and failed responses. Offer Retry only
  when the operation can actually be repeated.
- Enforce the CSS overflow floor: `min-width: 0` on flex/grid text columns,
  `flex-shrink: 0` on avatars, icons, and badges, `overflow-wrap: anywhere`
  on emails and URLs, top-align (`align-items: flex-start`) on rows that
  can wrap, and `Intl.NumberFormat` / `Intl.DateTimeFormat` /
  `Intl.PluralRules` for numbers, dates, and counts.

## 7. Move only what changes, with real physics

First decide whether the interaction should animate at all:

- **100+ times/day or keyboard-initiated actions:** zero animation.
- **Frequent navigation and hovers:** instant or near-imperceptible.
- **Occasional UI (modals, drawers, toasts):** crisp, under 300ms.
- **Rare moments (onboarding, major completion):** the only place for
  expressive delight.

When something does animate, use concrete physics:

- Animate `transform` and `opacity` only. Never write `transition: all`.
- Never use `ease-in` on UI and never start an entrance from `scale(0)`
  (start from `scale(0.95)` + `opacity: 0`). Use strong `ease-out`
  (`cubic-bezier(0.23, 1, 0.32, 1)`) for enters and exits.
- Use CSS transitions rather than keyframes for rapid interactions so
  they stay interruptible mid-flight.
- Anchor popovers and menus at their trigger (`transform-origin`), add
  `visibility: hidden` to closed mounted overlays so they leave tab order,
  and fade then collapse height when deleting a list row so the list does
  not jump.
- Protect destructive actions with hold-to-confirm (slow fill ~2s, fast
  drain ~0.2s), confirmation, or undo. Use a safe triangle on nested hover
  menus and drop tooltip delay to 0ms when moving across adjacent controls.
- Honor `prefers-reduced-motion` and the native reduced-motion setting:
  replace travel with a gentle fade or instant state, keeping focus and
  selection clear.

## 8. Mobile, touch, and focus hygiene

- Gate `:hover` behind `@media (hover: hover) and (pointer: fine)` so
  touch taps never leave stuck hover states.
- Pair `-webkit-tap-highlight-color: transparent` with an explicit
  `:active` press state (such as `scale(0.97)`).
- Add `touch-action: manipulation`, `overscroll-behavior: contain` in
  modals and sheets, `100dvh`/`100svh` instead of `100vh`, `16px` minimum
  font size on touch inputs so iOS Safari never zooms, and
  `env(safe-area-inset-*)` on full-bleed layouts.
- Set `color-scheme: dark` on dark roots. Keep visible `:focus-visible`
  rings (never `outline: none` without a replacement), use semantic
  `<button>` for actions and `<a>` for navigation, never block paste, and
  use `aria-live="polite"` for async status updates.

## Pre-Ship 60-Second Unslop Audit

Before calling UI ready, compare rendered screenshots side by side in
light and dark on desktop and mobile. Compare before and after from the
**same starting state** (matching records, filters, selection, scroll
position, viewport, and theme). For inputs, include the keyboard open
and closed. Use the live render for interaction checks.

1. Can you cut another eyebrow, repeated title, nested card, or line of narration?
2. Do groups read clearly without decorative rules, side stripes, glows, or washes?
3. Do one UI family, a tight scale, `tabular-nums`, and optical alignment put the task first?
4. Are gaps on scale, labels close, baselines even, and adjacent controls aligned?
5. Do nested curves share a center and keep an even gap?
6. Is one action primary, with legible metadata, status, and `:focus-visible` rings?
7. Is chrome free of emoji and raw symbols, with one consistent icon set?
8. Are inline icons subordinate and icon buttons easy to hit with `aria-label`?
9. Do actual logos, honest charts, long strings, overflow guards, errors, and empty states hold?
10. Does motion obey the frequency gate, stay interruptible, gate hover on touch, and honor reduced motion?

Fix misses and recapture the affected views before review.

For deep dives on specific passes, reach for `emil-design-eng` (motion recipes),
`break-ui` (worst-case stress testing), `mobile-native` (native phone feel), or
`web-design-guidelines` (mechanical accessibility and form audit).

Adapted from [Hewar's "How I unslop design"](https://x.com/hewarsaber/status/2133864530132214094),
with mechanics synthesized from Emil Kowalski, Jakub Krehel, Leo Stehlik,
Jaimin, Luckforest, Vercel Web Interface Guidelines, and Impeccable.
