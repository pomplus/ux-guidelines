# 12 Accessibility

Scope: the accessibility level pom+ apps aim for and the behaviour that reaches it: focus, keyboard, names and roles,
announcements, contrast, target sizes, language, motion, zoom and forms. Applies to: all pom+ apps.

The other chapters already hold many accessibility rules (contrast in 02, motion in 09, icons in 10, language in 11).
This chapter collects the behaviour every screen needs and points to them.

## Rules

**A11Y-1 (SHOULD) · provisional (G-14)** Every screen meets WCAG 2.2 level AA. The rules below are how pom+ apps get
there; where the reference implementation falls short, «Known gaps in the reference» says so. Why: AA is the level
most accessibility requirements refer to, and it covers contrast, keyboard use and screen readers in one target
([PRI-12](01-principles.md)).

**A11Y-2 (MUST)** Every interactive element shows where keyboard focus is: a 2 px outline or ring in the focus colour
(`--focus-outline` for the global outline, `--accent-ring` for rings drawn by components), 2 px outside the element, the
outline with a 6 px radius. Inside lists, menus and tab strips the ring is drawn inset, so neighbours do not cover it.
The indicator reaches 3:1 against `--bg`, `--surface` and `--surface-2` ([COL-7](02-colour.md)), and a sticky bar never
hides the focused element completely (WCAG 2.4.11). Why: a keyboard user who cannot see the focus is lost.

**A11Y-3 (MUST)** Everything works with the keyboard alone, with the usual patterns:

- menus: ↓ or ↑ on the menu button opens on the first or last item; ↑, ↓, Home and End move; Esc closes and returns
  focus to the button; Tab and a click outside close;
- tabs and segmented controls: one tab stop; the arrow keys move between options; Home and End jump to the ends;
- long lists: one tab stop with an active row (`aria-activedescendant`); ↑, ↓, Home, End, PageUp and PageDown move;
  Enter opens;
- comboboxes: focus stays in the field; the arrow keys move through the suggestions;
- dialogs and drawers: focus moves in (to the element marked for autofocus, else the first control), stays inside
  while they are open, Esc closes them, and focus returns to the element that opened them;
- toasts: keyboard focus, like the mouse pointer, pauses their timer.

Why: a person who cannot use a mouse must be able to do everything a mouse user can.

**A11Y-4 (MUST)** Every element has the right name, role and state. Icon-only buttons have a name
([ICO-3](10-icons.md)). Toggles say whether they are on (`aria-pressed`, `role="switch"`, `aria-checked` on radio items
of a menu). Meters and progress bars give their value and, where a number is not enough, the value in words
(`aria-valuetext`). A dialog or drawer is named by its title and described by its description. Breadcrumbs mark the
current page (`aria-current="page"`). Each page has one h1; dialog and drawer titles are h2. Landmarks: the main
navigation (`nav`, named), `main` (the target of the skip link), side panels such as filters (`aside`, named), and
named regions for the list, the notifications and the demo banner. Why: screen-reader users move by roles, names and
landmarks.

**A11Y-5 (MUST)** Changes that happen without a page load are announced: list counts («Showing 12 of 215») and field
errors politely, errors that appear only on submit assertively; toasts politely, error toasts as alerts; a client-side
page change with a polite «{title} page»; loading states as `role="status"` with a translated label. Why: a
screen-reader user learns about a change at the moment it happens, not by searching for it.

**A11Y-6 (MUST)** An action the person may not take stays visible and focusable, marked disabled with `aria-disabled`
(not the `disabled` attribute), with the reason as its accessible description and its tooltip; a click does nothing,
and the domain checks the permission again when the action runs. Why: a hidden or unfocusable button leaves keyboard
and screen-reader users guessing. Details: [PAG-4](07-page-anatomy.md).

**A11Y-7 (MUST)** Text and icons reach the contrast of [COL-5 to COL-7](02-colour.md): 4.5:1 for text, 3:1 for large
text, for icons that carry meaning, for component boundaries and for focus indicators. Text on a danger fill uses
`--danger-fg` on `--danger-strong` ([CMP-1](08-components.md)). The one accepted exception is the resting boundary of
form controls, until G-2 is answered ([COL-11](02-colour.md)). Information is never conveyed by colour alone
([COL-9](02-colour.md)): a status has an icon and a word, a forecast a dashed line, an extension a hatching. Why: low
vision and colour blindness are common, and screen readers do not see colour.

**A11Y-8 (MUST)** Pointer targets are at least 24 × 24 px (WCAG 2.5.8), or so spaced that a 24 px circle centred on
each target touches no other target. Primary actions on phones: A11Y-16. Why: small targets cost everyone time and
shut out people with a tremor.

**A11Y-9 (MUST)** The root element carries the page language (`lang="en-GB"` or `lang="de-CH"`, set before the first
paint), and text in another language carries its own `lang`, such as the language names in the language switch
([LNG-17](11-language-and-formats.md)). Why: screen readers then pronounce each word in its language, and the browser
hyphenates German correctly.

**A11Y-10 (MUST)** The screen works with reduced motion ([MOT-5](09-motion.md)), at 200 % zoom and with increased text
spacing without losing content or function, and reading content reflows without horizontal scrolling at 320 CSS px
(WCAG 1.4.10). 390 px is the design reference for phones ([LAY-2](05-layout.md)); 320 px is the floor. Why: many
people enlarge text or zoom in, and 320 CSS px is what a window 1280 px wide shows at 400 % zoom.

**A11Y-11 (SHOULD)** A region that scrolls on its own but holds nothing focusable (a drawer with only text) becomes
focusable and named while its content overflows. Why: otherwise a keyboard user cannot scroll it.

**A11Y-12 (MUST)** Forms: every control has a visible label. A required field shows a «*» that assistive technology
skips and is marked required in code. Hint and error are the control's description, so a screen reader reads them
whenever focus returns to the field. An error replaces the hint visually and never the label. Why: a field is
understood by its label, and an error that is only red is not understood at all.

**A11Y-13 (MUST)** Graphics have a text equivalent. A chart has a summary for screen readers and lets keyboard users
read single points where people need them; a gauge or meter says in words everything it shows (used, of what,
forecast, limit); a number that animates exposes only its final value ([MOT-9](09-motion.md)). Why: a picture of data
is not data for someone who cannot see it.

**A11Y-14 (SHOULD)** A message that disappears by itself stays at least 4 seconds (an error 6.5 seconds), pauses while
the pointer or the keyboard focus is on it, and never holds the only copy of something a person needs later; the page
shows that too. Why: some people read slowly or are interrupted, and a message they missed must not cost them
anything.

**A11Y-15 (SHOULD)** What a tooltip says is also available on touch screens, where tooltips do not open: show it as
text next to the control, or open it on a tap. Why: on a phone, a reason that lives only in a tooltip is invisible.

**A11Y-16 (SHOULD) · provisional (G-15)** On touch screens ([LAY-12](05-layout.md)), the main actions are at least
44 px tall, the lg size; the other buttons in the same row may take the same height so that the row lines up. Why:
44 px is the comfortable size for a fingertip; 24 px (A11Y-8) is the minimum, not the goal.

## Values

| What | Value | Rule |
|---|---|---|
| Focus outline | 2 px solid `--focus-outline`, 2 px offset, 6 px radius | A11Y-2 |
| Focus ring of components | 2 px `--accent-ring`; on buttons offset 2 px over `--bg`; inset inside menus, lists and tab strips | A11Y-2 |
| Focus colour, light | `#098f43`: 3.73–4.18:1 against `--bg`, `--surface`, `--surface-2` | A11Y-2, COL-7 |
| Focus colour, dark | outline `#12d268`: 8.86–9.91:1; component ring `#12d268` at 50 %: 3.10–3.13:1 | A11Y-2, COL-7 |
| Contrast, text | 4.5:1; large text (24 px, or 18.66 px bold) 3:1 | A11Y-7 |
| Contrast, non-text | 3:1 for meaningful icons, component boundaries and focus indicators | A11Y-7 |
| Target size | at least 24 × 24 px, or spaced (A11Y-8); 44 px for the main actions on touch screens (A11Y-16) | A11Y-8, A11Y-16 |
| Tooltip | opens after 350 ms (`duration.tooltip-delay`) on mouse hover, at once on keyboard focus, never on touch; Esc closes it | A11Y-15 |
| Toast | 4000 ms (`duration.toast`), errors 6500 ms (`duration.toast-error`); paused by hover and focus; at most 5 at a time | A11Y-14 |
| Reflow | 390 px design reference, 320 CSS px floor; 200 % zoom | A11Y-10 |

Smallest targets in the reference: 24 px (the remove button of a filter chip, the clear button of a search field),
28 px (the toast's close button), 32 px (small buttons; the hit area of a list row's checkbox), and the 20 px remove
buttons of «Known gaps» below.

## Known gaps in the reference

These guidelines do not claim that lotsee meets WCAG 2.2 AA. These are the accessibility gaps known when this version
was written; nobody should copy them. The list of all known gaps is in
[OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation).

- **G-1 Danger button text** (3.91:1) and **G-2 control boundaries** (1.26:1): details in
  [02 Colour, «Known gaps in the reference»](02-colour.md#known-gaps-in-the-reference), which also covers the weak
  focus indicator of text fields in light mode. New apps use the provisional danger tokens (CMP-1) and the focus ring
  of every other control (CMP-3); the boundaries are accepted until G-2 is answered (COL-11).
- **Small remove buttons.** The remove button of a plain chip (`src/components/ui/Chip.tsx` line 45) and the one of
  an active-filter chip on SG Checker's Groups page (`src/modules/sg-checker/pages/groups/ActiveFilters.tsx` line 94)
  are 20 × 20 px. They meet WCAG 2.5.8 and A11Y-8 only where the spacing exception applies, and they are smaller
  than the 24 × 24 px that [CMP-14](08-components.md) asks for every remove button. Proposed fix: 24 px, like the
  filter chip's (`Chip.tsx` line 133).
- **A reason that touch users cannot see.** A disabled action shows its reason as a tooltip and as text for screen
  readers only (`src/modules/ai-shared/ui/kit/PermissionButton.tsx` lines 71–89 and 118–124). Tooltips open on mouse
  hover and keyboard focus, never on touch (`src/components/ui/Tooltip.tsx` lines 147–161), so on a phone the reason
  is not visible. Proposed fix (A11Y-15): show the reason as text next to the action on touch screens, or open it on a
  tap.
- **Checks.** lotsee's own validation rule names 390 px and both themes (`AGENTS.md`, «Validate every change»); 320 px
  reflow, 200 % zoom and text spacing are not part of it.

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-14 Accessibility target.** Is WCAG 2.2 AA the target for every pom+ app? Recommendation: yes.
- **G-15 Touch targets.** lotsee's controls of 32–36 px meet WCAG 2.5.8 (24 px) but not 44 px. Require 44 px for the
  main actions on touch screens? Recommendation: yes, as SHOULD; keep 24 px as the MUST.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- A11Y-2: `src/styles/index.css` lines 275–279 (the global outline); `src/components/ui/Button.tsx` line 12 (ring with
  offset); `src/components/ui/Menu.tsx` lines 177–180 (the inset ring of menu items, and why).
- A11Y-3: `src/components/ui/Menu.tsx` (roving focus; Esc, Tab and an outside click close);
  `src/components/ui/Tabs.tsx`, `src/components/ui/SegmentedControl.tsx`;
  `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 75–90 (the list as one tab stop);
  `src/components/ui/Combobox.tsx` lines 155 and 203; `src/lib/hooks/useFocusTrap.ts` lines 56–122 (initial focus,
  trap, focus returned); `src/components/ui/Drawer.tsx`, `src/components/ui/Modal.tsx`;
  `src/components/ui/Toast.tsx` lines 48–52.
- A11Y-4: `src/components/ui/PageHeader.tsx` lines 48 and 60; `src/shell/NavList.tsx` line 163; `src/shell/AppShell.tsx`
  line 86; `src/modules/sg-checker/pages/GroupsPage.tsx` lines 412 and 434; `src/components/ui/Toast.tsx` line 102;
  `src/shell/DemoBanner.tsx` line 13; `src/components/ui/Switch.tsx` line 45; `src/components/ui/Chip.tsx` line 106;
  `src/modules/ai-shared/ui/kit/BudgetGauge.tsx` lines 126–133.
- A11Y-5: `src/modules/sg-checker/pages/GroupsPage.tsx` line 439; `src/components/ui/Input.tsx` lines 309–313 and
  350–357; `src/components/ui/Toast.tsx` lines 48 and 104; `src/shell/AppShell.tsx` lines 49–54 and 73–75;
  `src/shell/PageSkeleton.tsx` line 9.
- A11Y-6: `src/modules/ai-shared/ui/kit/PermissionButton.tsx` lines 1–12.
- A11Y-8: `src/components/ui/Chip.tsx` line 133, `src/components/ui/Input.tsx` line 220,
  `src/components/ui/Toast.tsx` line 77, `src/components/ui/Button.tsx` line 25,
  `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 434–438.
- A11Y-9: `index.html` lines 23–58; `src/shell/LanguageMenu.tsx` line 21.
- A11Y-10: `src/styles/index.css` lines 294–302; `src/main.tsx` line 38.
- A11Y-11: `src/components/ui/Drawer.tsx` lines 63–65 and 109–117.
- A11Y-12: `src/components/ui/Input.tsx` lines 303–366 (`Field`).
- A11Y-13: `src/modules/ai-shared/ui/kit/UsageChart.tsx` lines 1–6; `src/modules/ai-shared/ui/kit/BudgetGauge.tsx`
  lines 1–7 and 126–133; `src/components/ui/AnimatedNumber.tsx` lines 19 and 56–60.
- A11Y-14: `src/lib/toast.ts` lines 14–15 and 45; `src/components/ui/Toast.tsx` lines 48–52.
- The keyboard model for selecting rows of a long list (Space, Shift with Space or the arrows, Ctrl or ⌘ with a click)
  is PAG-13 in [07 Page anatomy](07-page-anatomy.md); lotsee implements it in
  `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 75–90.
