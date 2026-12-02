# 08 Components

Scope: the behaviour and values of the components that pages are built from. These are guidelines, not a component
library: any framework may implement them; lotsee's files are the reference implementation. Applies to: web apps.

Each entry gives the purpose, the anatomy and sizes, the states, and what keyboard and assistive-technology users get.
Colours, sizes, radii and shadows are the tokens of chapters 02 to 04; durations are those of [09 Motion](09-motion.md).

## Rules

### Actions

**CMP-1 (MUST) Button.** A button starts an action; a link that navigates may look like a button and then gets the same
look, but stays a link. Why: one set of buttons, so the weight of an action reads the same in every app.

- Variants: **primary**, `--accent` fill, `--accent-fg` text, `--shadow-sm`; on hover `--accent-hover` and
  `--glow-accent` (at most one per region, PAG-3). **Secondary**, `--surface-2` with a 1 px `--border`; on hover
  `--border-strong` and `--surface-3`. **Outline**, `--surface` with a 1 px `--border` and `--shadow-sm`; on hover
  `--border-strong` and `--surface-2`. **Ghost**, no fill, `--fg-muted`; on hover `--surface-2` and `--fg`. **Danger**
  · provisional (G-1): a `--danger-strong` fill with `--danger-fg` text and `--shadow-sm`, brightened by 10 % on hover
  (`filter: brightness(1.1)`): 6.15:1, and 5.28:1 on hover. Only for a destructive action, which a dialog confirms
  (PAG-3). The reference fills it with `--danger` and white text, 3.91:1, a known gap
  ([02 Colour, «Known gaps»](02-colour.md#known-gaps-in-the-reference)).
- Sizes: sm 32 px (13 px text, 12 px side padding, 14 px icons), md 36 px (14 px, 14 px, 16 px), lg 44 px (15 px,
  20 px, 18 px); radius 8 px; weight 500; 8 px between icon and text; the text never wraps.
- States: keyboard focus shows a 2 px `--accent-ring` ring with a 2 px offset in `--bg`; pressed scales to 98 %;
  disabled is 50 % opaque and ignores the pointer; busy replaces the left icon with a spinner, hides the right icon,
  sets `aria-busy="true"` and disables the button. Colour, border, shadow and scale change in 150 ms.
- A button is `type="button"` unless it submits its form. An action the person may not take: PAG-4.

**CMP-2 (MUST) Icon button.** A square button with only an icon: 32, 36 or 44 px with a 16, 18 or 20 px icon, ghost by
default. It **must** have an accessible name, and that name is also its tooltip (below the button by default); a
different tooltip may only add to it, for example a shortcut. A toggle shows its «on» state with `--surface-2` and
`--fg` and states it with `aria-pressed`. A close button that receives the focus when its panel opens has no tooltip,
which would otherwise pop up at every opening. Why: an icon alone is a guess.

### Form controls

**CMP-3 (MUST) Text field, text area and select.** Why: one look for every place where people type or choose.

- `--surface` fill, 1 px `--border`, `--shadow-sm`, radius 8 px; 32, 36 or 44 px high with 13, 14 or 15 px text and 10,
  12 or 14 px side padding; placeholder in `--fg-subtle`; technical values in the code font at 13 px (TYP-9).
- An icon inside the field (16 px, `--fg-subtle`) sits 10 or 12 px from the left edge, and the text then starts at
  32 or 36 px. Something inside the right edge (a unit, a clear button) leaves 40 px for itself.
- Hover: `--border-strong`. Focus: the 2 px `--accent-ring` ring with a 2 px offset that buttons have (A11Y-2,
  3.73:1 or more); the border stays. The reference shows an `--accent` border and a 3 px ring of `--accent-ring` at
  40 % instead, below 3:1 in light mode (a known gap, [02 Colour](02-colour.md#known-gaps-in-the-reference)). Invalid
  (`aria-invalid="true"`): a `--danger` border (3.91:1 against `--surface`), with the same focus ring. Disabled:
  `--surface-2` fill, 60 % opacity, a «not allowed» cursor. Border and shadow change in 150 ms.
- Text area: at least 80 px high (3 rows), 14 px text with a 1.625 line height, 12 × 8 px padding.
- A select stays the browser's own select, so the keyboard and the phone's picker keep working; it shows a 16 px
  chevron in `--fg-subtle`, 12 px from the right edge. Dates and times use the browser's own fields too (CMP-32,
  CMP-33).
- The resting boundary reaches 1.26:1 against `--surface`: accepted until G-2 is answered ([COL-11](02-colour.md)).
- On touch screens, the text is 16 px whatever the size · provisional (G-24, [LAY-13](05-layout.md)).

**CMP-4 (MUST) Field: label, hint and error.** Every text field, select and combobox has a visible label above it
(13 px, weight 500, `--fg`), 6 px away; checkboxes and switches have theirs beside them (CMP-7, CMP-8). A required
field shows «*» in `--danger-text` after its label, hidden from assistive technology; the control itself gets
`aria-required`. A hint (12 px, `--fg-subtle`, line height 1.625) sits below the control; an error
(12 px, `--danger-text`) replaces the hint visually while the hint stays the control's description. The control's
`aria-describedby` points to the error and the hint, and `aria-invalid` is set while there is an error. Errors appear
in a live region that is always present: polite while the person types, assertive for errors shown on submit. Why: a
screen-reader user hears the reason whenever they return to the field.

**CMP-5 (SHOULD) Search field.** A text field of the type «search» with a 16 px search icon on the left and the
placeholder «Search…». A 24 px clear button («Clear search») appears once there is text. With a shortcut (PAG-5),
Ctrl+K (⌘K on Apple devices) focuses the field and selects its text, and two key caps show the shortcut on the right
from 640 px while the field is empty. Esc clears the text, a second Esc leaves the field. The browser's own clear
button is hidden; spelling check and autocomplete are off. Why: one search field that works the same way in every
list, reachable from anywhere on the page.

**CMP-6 (SHOULD) Combobox.** A text field with suggestions, where free text stays allowed (`role="combobox"`, the list
`role="listbox"`). The list opens 6 px below the field (radius 12 px, `--shadow-lg`, 4 px padding, at most 256 px high,
then it scrolls) and enters in 140 ms. Suggestions are filtered as the person types (matches at the start first, then
matches anywhere, at most 8); the matching part is highlighted with `--accent-soft`, the current value carries a check
in `--accent-text`, a second line may describe an option (12 px, `--fg-subtle`). ↑ and ↓ move the active suggestion
(`aria-activedescendant`), Enter picks it, Home and End jump, Esc closes the list, Tab closes it and moves on. When
nothing matches, the list says so, or stays closed. Why: suggestions speed up known values without forbidding new
ones.

**CMP-7 (MUST) Checkbox.** A native checkbox under a 16 px box with small rounded corners (`--radius-sm`; 5 px in the
reference): unchecked, a 1 px `--border-strong` border on `--surface` (`--fg-subtle` on hover); checked or mixed, an
`--accent` fill and border with a 12 px check or dash in `--accent-fg`. Keyboard focus shows a 2 px `--accent-ring`
ring with a 2 px offset. The label (14 px, `--fg`) sits 10 px to the right and is clickable; an optional description
(13 px, `--fg-muted`) is linked with `aria-describedby`. Disabled: 50 % opacity. The unchecked border reaches 1.52:1,
accepted until G-2 is answered ([COL-11](02-colour.md)); the check (8.51:1 on `--accent`) carries the checked state.
Why: the native input keeps the keyboard and screen readers working for free.

**CMP-8 (MUST) Switch.** A button with `role="switch"` and `aria-checked` for a setting that applies at once; inside a
form that is submitted, use a checkbox. Track 20 × 36 px (sm 16 × 28 px), round, 2 px padding; a knob of 16 px (sm
12 px) in `--knob` with `--shadow-sm` that springs 16 px (sm 12 px) to the other side. On: an `--accent` track with a
1 px `--accent-ring` border · provisional (G-14): the border is the second cue of COL-12 and reaches 4.18:1 against
`--surface` in light mode, where the green track alone reaches 2.01:1; the reference has no border. Off: a
`--surface-3` track, `--border-strong` on hover; the off track reaches 1.22:1 against `--surface`, accepted until G-2
is answered ([COL-11](02-colour.md)). Focus as the checkbox; disabled 50 %. With a label, the label (14 px, weight
500) and an optional description (13 px, `--fg-muted`) sit on the left and name the switch, the switch sits on the
right, 16 px away. Why: a switch says «this happens now»; a checkbox says «this is part of what I submit».

**CMP-9 (MUST) Segmented control and pill groups.** One choice out of two to five, shown side by side: a radio group
(`role="radiogroup"`, options `role="radio"`). The track is `--surface-2` with a 1 px `--border`, radius 8 px, 2 px
padding and 2 px between options; options are 32 px high (13 px text, 16 px icons, 12 px side padding) or 28 px in the
small size (12 px, 14 px, 10 px). The selected option sits on a pill (`--surface`, 1 px `--border`, `--shadow-sm`,
radius 6 px) that glides to the new choice; the others are `--fg-muted`, `--fg` on hover. There is one tab stop (the
selected option); the four arrow keys, Home and End move and choose at once; an option that shows only an icon has an
accessible name; disabled options are 40 % opaque. The same pattern serves quick status filters (with a dot and a
count, PAG-8) and pills that wrap onto several lines. Why: all options stay visible, and the choice takes one click.

**CMP-32 (SHOULD) Date field.** A date is entered in the browser's own date field (`type="date"`), like a select
(CMP-3), so the keyboard, the phone's date picker and assistive technology work without extra code. It looks like a
text field (CMP-3), uses tabular figures and is at least 11 rem wide; `min` and `max` hold the allowed dates, and the
second date of a range takes the first as its `min`. Inside the field the browser shows the date in its own format,
which may differ from LNG-13, so the hint below the field repeats the choice in the app's words or format («expires in
12 days», «Fri, 20 Nov 2026»). Common choices may sit next to the field as small ghost buttons («+7 d», named
«Expires in 7 days»). An error names the bound in the numeric date format (LNG-13): «Choose a date.», «Choose
20/11/2026 or later.», «Choose 20/11/2026 or earlier.». Why: the platform's date field is accessible and familiar on
every device; a calendar of one's own is a large component that is easy to get wrong.

**CMP-33 (SHOULD) · provisional (G-21) Time field and time range.** A time is entered in the browser's own time field
(`type="time"`), by the pattern of CMP-32: the look of a text field, tabular figures, `min`, `max` and a `step` that
matches the app's slots (900 seconds for quarter hours). Inside the field the browser shows its own clock, which can be
a 12-hour clock where the browser or the device is set to one, so the hint repeats the choice with the 24-hour clock
of LNG-13: «Fri 20 Nov, 14:00–15:30 · 1 h 30 min» (LNG-18). A range is a start field and an end field («From»,
«To»), side by side from 640 px and one below the other on phones, or a start and a duration chosen in a select
(«30 min», «1 h», «1 h 30 min»). The end takes the start as its `min`, and an end that is not after the start gets an
error at the end field: «Choose 14:15 or later.». A range across days has a date and a time at each end. Why: the
pattern of the date field keeps every time entry accessible, and the hint shows the result in the app's format,
whatever the browser shows.

### Tabs and menus

**CMP-10 (MUST) Tabs.** Panels of the same page (`role="tablist"`, `role="tab"`, `role="tabpanel"`). Tabs are 40 px
high, 13 px at weight 500, 12 px side padding, top corners 6 px, 4 px apart; the selected tab is `--fg` with a 2 px
`--accent` underline, 8 px in from each side, that glides to the new tab; the others are `--fg-muted`, `--fg` on hover.
A tab may have a 16 px icon and a count pill (11 px, tabular; `--accent-soft` with `--accent-text` on the selected
tab, `--surface-2` with `--fg-subtle` otherwise). The strip has a 1 px `--border` line along its bottom. ← and →,
Home and End move and select at once; there is one tab stop. A strip wider than its space scrolls sideways, fades its
cut edges over 28 px and keeps the selected tab in view (smoothly, unless reduced motion is on). The panel is
focusable and named by its tab; the selected tab is in the URL (NAV-8). Disabled tabs are 40 % opaque. Why: tabs that
behave like the platform's own need no explanation, and a link brings back the same tab.

**CMP-11 (MUST) Menu.** A button that opens a list of actions or choices. The button gets `aria-haspopup="menu"` and
`aria-expanded`. The panel (`role="menu"`, `--z-menu`) opens 8 px below it, aligned to its end edge unless told
otherwise, at least 208 px wide: `--surface`, 1 px `--border`, radius 12 px, `--shadow-lg`, 4 px padding; it may start
with a header (such as the account's name) above a line. Items: 14 px, 10 × 6 px padding, radius 8 px, a 16 px icon in
`--fg-muted`, an optional shortcut on the right (12 px, `--fg-subtle`); hover and focus `--surface-2`, plus an inset
2 px `--accent-ring` ring for keyboard focus; a destructive item in `--danger-text`; a choice is a `menuitemradio`
with a check in `--accent-text` when chosen; group labels 11 px uppercase in `--fg-subtle`; separators 1 px `--border`;
disabled items 50 %. Keyboard: ↓ or ↑ on the button opens the menu on its first or last item; ↑ and ↓ move (and wrap),
Home and End jump, Enter or Space chooses and closes, Esc closes and returns the focus to the button, Tab closes; a
click outside closes. The panel opens in 140 ms from 96 % scale and closes in 100 ms. Why: every menu then answers the
keyboard the same way, as people know it from their operating system.

**CMP-35 (SHOULD) Environment switcher.** The control in the top bar that shows and switches the environment (NAV-13,
DEM-10): real or simulated data, or one of several tenants. The trigger is a 32 px button that looks like an outline
button (`--surface`, 1 px `--border`, `--shadow-sm`, radius 8 px; 13 px at weight 500), at most 13 rem wide: the
environment's 16 px icon (`FlaskConical` in `--warning-text` for simulated data, `Building2` in `--accent-text` for
real data), the environment's name where there is room (from 1280 px in the reference) and a 14 px `ChevronsUpDown` in
`--fg-subtle` from 640 px; on phones the icon alone. Its accessible name, which is also its tooltip, always names the
environment («Tenant: Demo»). The menu (CMP-11; 288 px wide, never wider than the window minus 32 px) starts with a
group label that names what it switches («Tenant»), then one radio item per environment with its icon, its name and a
line of 12 px `--fg-muted` text that says what it is («Simulated data · no sign-in», «Real data · Microsoft
sign-in»), the current one checked; in a simulated environment it ends with a separator and «What’s real, what’s
simulated» (`Info` icon), which opens the panel of DEM-2. Why: the environment is the first thing a person must be
sure of, and the same switch in every app is read without thinking.

### Labels and status

**CMP-12 (MUST) Badge.** A small pill for a status, a category or a count: 20 px (11 px text, 8 px side padding,
12 px icon) or 24 px (12 px, 10 px, 14 px), weight 500, tabular figures, never wrapping. Tones as in [02 Colour,
«Status tones»](02-colour.md#status-tones): the soft background with the tone's text colour; neutral is `--surface-2`
with `--fg-muted` and a 1 px `--border`. An outline variant has no fill, a 1 px `--border` and the tone's text colour.
An optional 6 px dot in the tone's solid colour pulses only while something is running; an optional icon comes before
the text. Why: one shape for statuses, categories and counts reads the same on every screen.

**CMP-13 (MUST) Status badge.** A status shown on its own always has an icon and a word (a check circle with «Done», a
triangle with «Attention», a crossed circle with «Failed»). Where a dense list leaves room for the icon only, it is a
24 px round tile in the tone, with `role="img"` and the status as its accessible name and tooltip. Why: a status must
never depend on colour alone (COL-9).

**CMP-14 (SHOULD) Chips.** A **chip** is a static label: radius 8 px, 24 px (12 px text, 12 px icon) or 28 px (13 px
text, 14 px icon), tone colours as a badge, the code font for ids; a removable chip ends with a «×» button named
«Remove {item}». A **filter chip** is a toggle (`aria-pressed`): a 32 px pill with 13 px text; off, `--surface` with a
1 px `--border` and `--fg-muted` (`--border-strong` and `--fg` on hover); on, `--accent-soft` with an `--accent`
border at 40 % and `--fg`; an optional count pill (11 px; on `--accent` with `--accent-fg`, off `--surface-2` with
`--fg-subtle`) and an optional separate 24 px «×». Every remove button is at least 24 × 24 px, also where A11Y-8 would
allow a smaller one with space around it; the reference's 20 px buttons inside static chips and active-filter chips
are a known gap. Active-filter chips: PAG-7. Why: chips look alike but do different things, so their names and states
tell them apart; and a remove button sits close to other targets.

### Containers

**CMP-15 (MUST) Card.** `--surface`, 1 px `--border`, radius 12 px, `--shadow-sm`. Header: 20 px at the sides and top,
12 px below, with the title (15 px at 600, its heading level by the page outline, TYP-10) and an optional description
(14 px, `--fg-muted`, 4 px below the title). Content: 20 px at the sides and bottom. Optional footer: `--surface-2` at
40 % with a 1 px top border, 20 × 12 px padding, actions 8 px apart that wrap. A card that opens something lifts by
2 px with `--border-strong` and `--shadow-md` on hover (200 ms) and is one link or one button. Why: the same container
in every app, and a card that opens something is one target, not a cluster of links.

**CMP-16 (SHOULD) Stat (KPI) tile.** One key figure. The label (13 px at 500, `--fg-muted`; it may hyphenate, TYP-7) is
at the top, with an optional 32 px icon tile in a tone at the right. The value is 28/36 px at 600, tabular, tight; a
number counts up to its value in 700 ms, screen readers get only the final value, and with reduced motion the final
value shows at once. An optional change chip follows (12 px at 500, tabular, radius 6 px, a 12 px trend icon): green
(`--accent-soft`, `--accent-text`) when the change is good, red (`--danger-soft`, `--danger-text`) when it is bad, and
neutral (`--surface-2`, `--fg-muted`) at zero; the tile knows whether up is good (more done) or bad (more errors); the
sign is a real minus «−»; after the chip, what it compares with, in `--fg-subtle` («vs. previous load»). An optional
hint line is 12 px `--fg-subtle`. Padding 16 px, 20 px from 640 px. A tile that leads somewhere is one link (the label,
whose clickable area covers the tile) or one button; a button that toggles a filter has `aria-pressed` and, while on,
an `--accent` border at 50 % with a 1 px `--accent` ring at 30 %. On hover a clickable tile shows `--border-strong`
and `--shadow-md`; the button form also lifts by 2 px. Rows of tiles: LAY-6. Why: a key figure, its change and what
the change compares with are read together, at a glance.

**CMP-17 (SHOULD) Note.** A short message inside the content in a tone (info, warning, danger, success, neutral):
radius 8 px, a 1 px border in the tone at 25–30 % (neutral `--border`), the tone's soft background (neutral
`--surface-2` at 60 %), 14 × 10 px padding, 13 px text with a 1.625 line height in `--fg`, a 16 px icon in the tone's
text colour, an optional title at weight 500 above a description in `--fg-muted`, and actions on the right that wrap
below. As feedback it gets `role="status"`, or `role="alert"` for an error. Why: a note is for a condition that lasts
(a limit that waits for someone); a toast is for an event.

### Feedback

**CMP-18 (MUST) Toast.** The confirmation of an event (saved, copied, failed). Why: people need to know that their
action worked, without a dialog in their way.

- The stack sits at the bottom right (bottom centre below 640 px), 16 px from the edges, at most 384 px wide, toasts
  8 px apart, at most 5 (the oldest goes first). A new toast springs in from below; a closed one leaves sideways in
  160 ms. A toast with the same id replaces the previous one (a second «Copied» does not stack).
- Card: `--surface`, 1 px `--border`, radius 12 px, `--shadow-lg`, `--z-toast`; a 3 px bar at the left and an 18 px
  icon in the tone: success (`--accent`, check circle in `--accent-text`), error (`--danger`, crossed circle in
  `--danger-text`), info (`--info`, info circle in `--info-text`). Title 14 px at 500; an optional description 13 px
  `--fg-muted`; one optional action (13 px at 500, `--accent-text`, underlined on hover), which also closes the toast,
  for example «Undo»; a 28 px close button named «Dismiss notification».
- It closes by itself after 4 s, an error after 6.5 s (or never, for one that must stay); the timer pauses while the
  pointer is over the toast or the focus is in it.
- The stack is a region named «Notifications» with a polite live region; an error toast has `role="alert"`.
- The stack moves up above anything pinned to the bottom of the screen (LAY-8).
- Not for something the person must act on later: that is a note or a state on the page.

**CMP-19 (MUST) Tooltip.** A short explanation of a control. It is supplementary only: what a person needs in order
to act is also in the accessible name or on the page. It appears after 350 ms of mouse hover (150 ms in the icon
rail), at once on keyboard focus, and never on touch; it closes on Esc, when the pointer leaves or presses, on blur, on
scroll and on resize. It sits 8 px from its trigger, flips to the other side when there is no room and stays 8 px
inside the window. Look: `--surface`, 1 px `--border`, radius 8 px, `--shadow-lg`, 12 px text with a 1.375 line height,
10 × 6 px padding, at most 320 px wide, `--z-tooltip`; `role="tooltip"`, linked to its trigger with
`aria-describedby` while it is open; it appears in 120 ms and goes in 80 ms. Why: a tooltip adds an explanation, and
touch users never see it, so it must never be the only place of something a person needs (A11Y-15).

**CMP-20 (SHOULD) Popover.** A non-modal panel that explains something next to its trigger, a small text button
(12 px at 500, `--accent-text`, underlined on hover) with `aria-haspopup="dialog"` and `aria-expanded`. The panel
(`role="dialog"`, named by its title, `--z-popover`) opens next to the button, flips and stays inside the window,
prefers a width of 360 px, is at most 70 % of the window's height (32 rem at most) and then scrolls: `--surface`, 1 px
`--border`, radius 12 px, `--shadow-lg`, 16 px padding, 13 px text with a 1.625 line height. It takes the focus once
when it opens, so screen readers read it; Esc, Tab, a click outside or the button again close it and return the focus
to the button. Why: an explanation next to a figure answers a question without leaving the page.

**CMP-21 (MUST) Progress bar.** A track in `--surface-3`, fully rounded, 2, 6 (the default) or 8 px high, with a fill in
a tone (`--accent` by default; `--warning`, `--danger`, `--info`, or `--fg-subtle` for neutral). A known value moves
the fill smoothly; an unknown one sweeps a segment of 40 % across in 1.2 s, again and again. It has
`role="progressbar"`, an accessible name and its value (`aria-valuemin`, `aria-valuemax`, `aria-valuenow`; none while
the value is unknown). The value is also written next to the bar («3 of 6»), because in light mode the fill reaches
only about 1.65:1 against the track. Why: people see how far a job has come, and screen readers hear the same value.

**CMP-22 (MUST) Spinner.** A turning circle of 12, 16 or 20 px (the icon sizes of ICO-2; the reference's component also
offers 32 px, which none of its screens uses), in the current text colour, with `role="status"` and
the name «Loading»; hidden from assistive technology when its container already says it is busy (a busy button with
`aria-busy`). Only inside a control or a small area; a page that loads shows a skeleton (PAG-19). Why: a small sign
that something is busy, announced once.

**CMP-23 (MUST) Skeleton.** Placeholder blocks in the shapes of the final layout (lines of 14 px with a shorter last
line, tiles, rows): a gradient from `--surface-2` through `--surface-3`, moving once every 1.6 s; corners
`--radius-md`, round for avatars and pills; hidden from assistive technology, while their container announces the
loading (PAG-19). With reduced motion, the shimmer stops. Why: a skeleton shows the shape of what is coming, so
nothing jumps when it arrives.

### Data

**CMP-24 (MUST) Meter.** A value within a known range, such as the share of a budget used. Why: the same reading of a
meter in every app, and nothing drawn as enforced that is not ([PRI-6](01-principles.md)).

- Track `--surface-3`, fully rounded, 10 px high in the full form and 6 px in the compact form (a table row).
- Fill tone: `--accent` below 80 % of the range, `--warning` from 80 %, `--danger` at 100 % or when blocked.
- Marks: thresholds as 2 px gaps in `--surface`; a forecast as a dashed 2 px line in `--fg` at 55 % (`--danger` when
  it lies beyond the end, with a 14 px chevron after the track); a temporary extension as a stretch hatched with
  `--info-soft`; a hard stop as a solid 3 px marker **only when the stop is enforced**; a stop that is only reported
  as a dashed `--warning` marker, with the words «Not enforced» next to the meter.
- Text: the full form has a header such as «CHF 310 of CHF 500» with a percentage chip in the tone (its soft
  background and text colour, 12 px at 600), labels under the thresholds (11 px `--fg-subtle`; `--fg-muted` at 500 once
  reached) and a legend for every mark (12 px `--fg-muted`). The compact form shows the percentage next to the track
  (12 px at 500, tabular, `--fg-muted` below 80 %, the tone's text colour from there).
- `role="meter"` with an accessible name, the range and the value, and `aria-valuetext` that says everything in words:
  «CHF 310 of CHF 500 used (62%), forecast by month end CHF 480 (96%)».
- The fill grows into place in 800 ms.

**CMP-25 (MUST) Figures.** Numbers, money, percentages and dates are formatted with the app's shared helpers in the UI
language ([11 Language and formats](11-language-and-formats.md)), never by hand on a screen: money with the ISO code
before the amount and a no-break space, 2 decimals (0 for whole budgets): «CHF 1’234.50» in German, «CHF 1,234.50» in
English, negative «CHF −1’234.50»; percentages «62%»; dates in a `time` element with a machine-readable `datetime`;
figures copied from another system carry «as of …» (12 px, `--fg-subtle`); a missing value is «–». Figures use tabular
figures and never break across lines (TYP-3). Why: shared helpers format every figure the same way in both languages.

**CMP-26 (SHOULD) Charts.** Colours come from the tokens only: the series that means «used» or «OK» in `--accent`,
whatever exceeds a limit in `--danger`, a forecast dashed in `--fg-subtle`, a limit line in `--fg-muted`, grid lines in
`--border`, axis labels in `--fg-subtle`. Dashed and solid lines tell kinds apart, not colour alone (COL-9). A text
summary tells screen readers what the chart shows; hover, touch and the arrow keys read one point at a time. Charts
with several categories wait for a categorical palette (G-12). Hand-built SVG or a library are both fine if these
hold. Why: colours from the tokens keep a chart readable in both themes and keep the meaning of the status tones.

**CMP-27 (SHOULD) Facts.** Label and value pairs as a description list (`dl`, `dt`, `dd`): the label 12 px at 500 in
`--fg-subtle`, the value 14 px in `--fg`, 4 px below; one column, two from 480 px; 24 × 14 px gaps. Why: a description
list keeps each label with its value, for screen readers and in narrow columns.

**CMP-28 (SHOULD) Meta line.** A line of short facts separated by «·» in `--fg-faint`, hidden from assistive
technology; when it wraps, no line starts with a dot. Why: short facts fit on one line, and screen readers read the
facts, not the dots.

**CMP-29 (SHOULD) People.** An **avatar** shows initials in a circle: 20, 24, 32 or 40 px with initials of 9, 10, 11 or
13 px at 600; the accent tone (`--accent-soft`, `--accent-text`) for the person in focus, the neutral tone
(`--surface-3`, `--fg-muted`) in lists of many, a cog icon on `--surface-2` for the system itself (a job, an
automation); decorative when the name stands next to it, otherwise `role="img"` with the name. A **person chip** is the
avatar, the name (14 px at 500, 13 px small) and an optional line under it for the role or relation (12 px
`--fg-muted`, 11 px small); a person who has left shows in `--fg-muted` with a short marker. **Several people** are
stacked avatars overlapping by 6 px with a 2 px `--surface` ring, at most 5 and then «+N», with the names in tooltips
and accessible names, or a wrapping list of chips. Names are data: shown exactly as entered, never translated, never in
URLs or titles ([13 Privacy in the UI](13-privacy-in-the-ui.md)). Why: people recognise each other by initials and
name, and a name belongs to the person, not to the interface.

**CMP-30 (SHOULD) Key caps.** A shortcut is shown as key caps: 20 px high and at least 20 px wide, small rounded corners
(`--radius-sm`; 5 px in the reference), `--surface-2`, a 1 px `--border` with an inner line at the bottom, 11 px at 500
in `--fg-muted`. The modifier follows the platform («⌘» on Apple devices, «Ctrl» elsewhere). Key caps are hints only:
hidden on touch-first devices, and hidden from assistive technology where they repeat a label. Why: people learn a
shortcut where they see it, and screen readers do not read it twice.

**CMP-31 (SHOULD) Code block and copy button.** A **code block** is a card with radius 12 px, a 1 px `--border` and
`--surface-2` at 60 %; its 40 px header on `--surface` with a line below holds an optional title (12 px at 500), the
language as a small pill in the code font, actions and a copy button; the code is 12.5 px with a 24 px line height
(TYP-4) and 16 × 12 px padding, scrolls sideways (or wraps on request) and scrolls down after 28 rem; optional line
numbers in `--fg-subtle`, tabular, stay in place while the code scrolls sideways. A **copy button** is an icon button
(tooltip «Copy», then «Copied») or a button with a label; after copying, its icon turns into a check in
`--accent-text` for 1.6 s, and a toast confirms «Copied to clipboard» for 2 s, replacing the previous one; if the
browser blocks the clipboard, an error toast says so. Why: code is only useful if it keeps every character and can be
copied in one step.

**CMP-34 (SHOULD) · provisional (G-21) Availability.** Where people choose a time for a resource (a room, a device), its
free and booked times are shown as text first: a list of slots in time order, each with its time range (LNG-18) and its
status as a badge in the app's tones (COL-13): «08:00–10:00 · Free», «10:00–11:30 · Booked». A strip that draws the
day may sit above the list; it repeats the list and never replaces it: booked slots differ from free ones by more than
colour (a hatching or a label, COL-9), and the strip has a text equivalent (A11Y-13). Choosing a free slot fills the
time fields (CMP-33). Why: a timeline that only colours its slots fails for screen-reader users and for people who
cannot tell the tones apart; a list in text works for everyone.

**CMP-36 (SHOULD) · provisional (G-27) Image.** A photo or another raster image (a room's photo) sits in a frame with a
fixed ratio of width to height, set per kind of image and listed in the app's documentation, so that nothing jumps when
it loads;
the image fills the frame (`object-fit: cover`). The frame takes the radius of the controls around it (`--radius-lg`
inside a card, SPC-5). While the image loads, and when it fails, the frame shows `--surface-2`; on failure a 20 px
`ImageOff` icon in `--fg-subtle` sits in its middle, never the browser's broken-image icon. An image that carries
information has a text alternative from the message catalogue in the UI language (LNG-3); a decorative image has an
empty `alt`. Images below the first screen load lazily (`loading="lazy"`), and every image comes from the app itself or
from the system the app exists for, never from a third-party host (PRV-5, PRV-6). Why: a fixed frame keeps the layout
calm, and an image is information only when it has words for those who cannot see it.

## Values

### Control sizes

| Size | Height | Text | Side padding: button / text field | Icon in a button | Icon button / its icon |
|---|---|---|---|---|---|
| sm | 32 px (`--size-control-sm`) | 13 px | 12 / 10 px | 14 px | 32 / 16 px |
| md | 36 px (`--size-control-md`) | 14 px | 14 / 12 px | 16 px | 36 / 18 px |
| lg | 44 px (`--size-control-lg`) | 15 px | 20 / 14 px | 18 px | 44 / 20 px |

### Timing

| What | Value | Token |
|---|---|---|
| Colour, border and shadow changes of controls | 150 ms | `--duration-control` |
| Tooltip delay on hover (rail: 150 ms) | 350 ms | `--duration-tooltip-delay` |
| Tooltip appears | 120 ms | `--duration-tooltip` |
| Menu or suggestion list appears | 140 ms | `--duration-popup` |
| Menu closes | 100 ms | `--duration-exit` |
| Number counts up | 700 ms | `--duration-count-up` |
| Meter fills | 800 ms | `--duration-gauge` |
| Unknown progress, one sweep | 1200 ms | `--duration-sweep` |
| Skeleton shimmer, one cycle | 1600 ms | `--duration-shimmer` |
| Toast closes; error toast closes | 4000 ms; 6500 ms | `--duration-toast`; `--duration-toast-error` |

## Do / Don’t

| Do | Don’t |
|---|---|
| An icon button named «Delete project», with the same tooltip. | A trash icon without a name. |
| The browser's own select. | A custom drop-down that loses the phone's picker and the keyboard. |
| The browser's own date field, with the choice repeated in the hint («Fri, 20 Nov 2026»). | A calendar of your own that only works with a mouse. |
| A switch for «Show archived», applied at once. | A switch inside a form that applies only after «Save». |
| A toast «Project saved» after saving. | A toast for «Your licence ends in 3 days»; that is a note on the page. |
| A status badge with an icon and a word. | A coloured dot alone. |
| «3 of 6» next to a progress bar. | A bar alone. |
| A meter whose planned stop is dashed and says «Not enforced». | A solid stop line for a limit that nobody has set. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-1 Danger button contrast** and **G-2 Control border contrast**: see [02 Colour](02-colour.md#open-questions).
- **G-12 Categorical palette** for charts with several series: see [02 Colour](02-colour.md#open-questions).
- **G-14 Accessibility target** (the switch). With WCAG 2.2 AA as the target, a switch that is on needs a second cue
  besides the green track. Recommendation: AA, and the 1 px `--accent-ring` border of CMP-8.
- **G-15 Touch targets.** The reference's controls are 32–36 px high, which meets WCAG 2.5.8 (24 px) but not 44 px.
  Require 44 px (the lg size) for primary actions on touch screens? Recommendation: MUST 24 × 24 px for every target,
  SHOULD 44 px for the main actions on touch screens.
- **G-21 Times and availability.** The reference enters dates in the browser's own field (CMP-32) but has no time
  field and no view of free and booked times. Recommendation: the browser's own time field by the pattern of the date
  field (CMP-33), and availability as a list of slots in text, with an optional strip (CMP-34).
- **G-24 Text size of fields on touch screens.** Recommendation: 16 px, so that phones do not zoom into a field
  ([LAY-13](05-layout.md)).
- **G-27 Images.** The reference shows no photos. Recommendation: the frame, placeholder and text alternative of
  CMP-36.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/components/ui/`: `Button.tsx` (CMP-1, CMP-2), `Input.tsx` (CMP-3 to CMP-5: lines 21–39 the control, 150–234
  the search field, 236–301 text area and select, 303–366 the field), `Combobox.tsx`, `Checkbox.tsx`, `Switch.tsx`,
  `SegmentedControl.tsx`, `Tabs.tsx`, `Menu.tsx`, `Badge.tsx` (CMP-12, CMP-13), `Chip.tsx`, `Card.tsx`, `StatCard.tsx`
  and `AnimatedNumber.tsx` (CMP-16), `Toast.tsx` with `src/lib/toast.ts`, `Tooltip.tsx`, `ProgressBar.tsx`,
  `Spinner.tsx`, `Skeleton.tsx`, `Kbd.tsx`, `CodeBlock.tsx` and `CopyButton.tsx`.
- `src/modules/sg-checker/pages/groups/StatusTabs.tsx` (a pill group with dots and counts) and
  `src/modules/sg-checker/pages/groups/ActiveFilters.tsx` (active-filter chips).
- `src/modules/ai-shared/ui/kit/`: `Kpi.tsx` (tiles as links), `Facts.tsx` (CMP-17 `Note`, CMP-27 facts),
  `InfoPopover.tsx` (CMP-20), `BudgetGauge.tsx` with `gauge.ts` (CMP-24), `Figures.tsx` (CMP-25), `UsageChart.tsx` with
  `chart.ts` (CMP-26), `MetaLine.tsx` (CMP-28), `People.tsx` (CMP-29), `ChoicePills.tsx` (wrapping pills).
- CMP-32: `src/modules/ai-shared/ui/kit/ActionDialog.tsx` lines 229–250 (a date field with `min` and `max`) and
  126–131 (the errors, with the bound as a numeric date); `src/modules/ai-shared/i18n/kit/en.ts` lines 180–182 (their
  texts); `src/modules/sg-checker/pages/builder/DescriptionStep.tsx` lines 188–244 (a date field with its hint in words
  and quick choices).
- CMP-35: `src/shell/TenantSwitcher.tsx` (trigger, menu, the link to the «What’s real» panel); `src/shell/tenantUi.ts`
  (one icon per kind of environment); `src/i18n/namespaces/shell/en.ts` lines 52–59 (the texts).
- CMP-33, CMP-34 and CMP-36 have no reference implementation: lotsee enters no times, shows no availability and no
  photos.

## lotsee-specific, not a pom+ rule

- The statuses of `StatusBadge` («compliant», «warning», «non-compliant») and `SeverityIcon` are SG Checker's
  vocabulary for the naming concept; the general rule is CMP-13.
- The four figures of a budget (approved budget, limit at the provider, thresholds, stop), CHF as the unit and the
  soft or hard stop of a provider are the AI-Cockpit's; the general rules are those of CMP-24.
- `CodeBlock.tsx` highlights PowerShell with lotsee's segment colours (G-12); `GroupName.tsx`, `GroupNameTooltip.tsx`
  and `TopicIcon.tsx` show SG Checker's group names.
- The environment switcher of lotsee chooses between two tenants, «pom+ (Demo)» and «pom+» with a Microsoft sign-in;
  the general rule is CMP-35.
