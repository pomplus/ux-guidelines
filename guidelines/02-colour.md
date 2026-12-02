# 02 Colour

Scope: the colour tokens, what each one is for, and the contrast they reach. Applies to: all pom+ apps.

Light values are the `:root` block. Dark values apply under `@media (prefers-color-scheme: dark)` for
`:root:not([data-theme='light'])`, and under `:root[data-theme='dark']` ([14 Theming](14-theming.md)). The values are
lotsee's as of `ffdc458`; `tokens/*.tokens.json` and `tokens/tokens.css` hold the same values and win if they ever
differ.

## Rules

**COL-1 (MUST)** Choose a colour by its role, not by its look: `--fg-subtle` for a hint, `--danger-text` for an error
message, `--surface-2` for a hovered row, never «a light grey» or «a red». Why: roles keep their meaning in both themes;
looks do not.

**COL-2 (MUST)** Green text is always `--accent-text`, never `--accent`. The same holds for the status tones: text and
icons use `--danger-text`, `--warning-text` and `--info-text`; the plain `--danger`, `--warning` and `--info` are for
fills, bars, dots and borders only. Why: `--accent` reaches only 2.01:1 on white, the `*-text` tokens reach 4.5:1 or
more.

**COL-3 (MUST)** Use the accent sparingly. `--accent` as a fill or mark, and its tint `--accent-soft`, are allowed
for:

- the primary button (one per region, [PAG-3](07-page-anatomy.md));
- checked checkboxes, switches that are on, and count pills on an active filter;
- the current-place indicator: the 3 px bar of the current navigation entry, the 2 px underline of the selected tab;
- progress and meter fills in the OK range, and the success tone ([COL-4](#rules));
- `--accent-soft` as the tint of selected rows, selected filter chips and text selection.

It is not allowed for large fills, section backgrounds, headings, decorative icons, or chart series that do not mean
«OK» or «used». Keyboard focus uses `--accent-ring` and `--focus-outline` (COL-7). Why: green that marks everything
marks nothing ([PRI-1](01-principles.md)).

**COL-4 (MUST)** Status tones have one meaning each: green = working as intended, done, OK; amber = needs attention
soon; red = stopped, refused or an error; blue = in flight or waiting for someone; grey = history or a neutral fact.
Success reuses the accent, so green always means OK. Why: a tone that means two things makes people read every label.
The token behind each tone is in «Status tones» below.

**COL-5 (MUST)** Soft tints (`--accent-soft`, `--warning-soft`, `--danger-soft`, `--info-soft`) are backgrounds for
badges, chips, notes, banners and selected rows, always with the matching `*-text` token on top. Why: each pair reaches
at least 4.5:1 over `--bg`, `--surface` and `--surface-2` (table below); a different text colour on a tint is untested.

**COL-6 (MUST)** Every text colour reaches at least 4.5:1 against what it sits on: the text tokens on `--bg`,
`--surface` and `--surface-2`, each `*-text` on its own tint, and text on solid fills (`--accent-fg` on `--accent`:
8.51:1; `--danger-fg` on `--danger-strong`: 6.15:1). Text never sits on a plain `--danger`, `--warning` or `--info`
fill. `--fg-faint` is exempt because it is decorative only: separators («·»), chevrons between breadcrumb items,
never information. Why: 4.5:1 is the WCAG AA minimum for text of normal size (below 24 px, or below 18.66 px when
bold), which is almost all UI text. The reference's danger button, white on `--danger`, reaches only 3.91:1 (a known
gap); new apps use `--danger-strong` and `--danger-fg`, provisional until G-1 is answered ([CMP-1](08-components.md)).

**COL-7 (MUST)** The keyboard focus indicator reaches at least 3:1 against `--bg`, `--surface` and `--surface-2`. The
global outline uses `--focus-outline` (2 px, 2 px offset); components that draw their own ring use `--accent-ring`
(2 px). Why: a focus ring that cannot be seen leaves keyboard users lost. In light mode the ring is an opaque darker
green (3.73–4.18:1); a translucent brand green would reach only about 1.4:1.

**COL-8 (MUST)** The scrim behind drawers, dialogs and the phone navigation is `--overlay` with a 2 px backdrop blur.
Why: one scrim everywhere tells people that the page behind is paused.

**COL-9 (MUST NOT)** Convey a state by colour alone. Pair every tone with an icon, a label or a pattern: a status badge
has an icon and a word, a forecast is a dashed line, a temporary extension is hatched, a row's tone bar comes with a
badge that says why. Why: about one man in twelve cannot tell red from green, and screen readers do not see colour.

**COL-10 (SHOULD)** Translucent surfaces with a backdrop blur only for what floats or sticks over scrolling content:
the top bar (`--bg` at 80 %, 24 px blur), the sidebar (`--surface` at 85 %, 24 px blur), sticky in-page bars
(`--bg` at 85 %) and floating action bars (`--surface` at 95 %). Cards, menus, dialogs and drawers are opaque. Why:
translucency shows that content scrolls underneath; on static content it only costs legibility.

**COL-11 (MUST) · provisional (G-2)** The resting boundary of a form control uses the tokens of
[08 Components](08-components.md): `--border` for text fields, text areas and selects (1.26:1 against `--surface`),
`--border-strong` for an unchecked checkbox (1.52:1), `--surface-3` for the track of a switch that is off (1.22:1).
These stay below the 3:1 of WCAG 1.4.11. Until G-2 is answered they are an accepted exception, on two conditions:
every such control has a visible label (CMP-4), and its focused, checked and invalid states reach 3:1 (CMP-3, CMP-7,
CMP-8). Do not record the exception as a deviation, and do not invent a stronger border. Why: the label, the shadow
and the placeholder identify a field today; whether the boundary itself must reach 3:1 is the owner's decision.

**COL-12 (SHOULD) · provisional (G-14)** A state drawn in `--accent` on a light surface (a border, a bar, an
underline, a track) gets a second cue that does not depend on the green: a check mark or symbol that reaches 3:1, an
opaque `--accent-ring` ring or border, a pill with a border, or a change of text weight. The switch uses the border
([CMP-8](08-components.md)). Why: pom+ green reaches only about 1.8–2.0:1 against the light surfaces.

**COL-13 (MUST)** An app maps its own statuses onto the tones of COL-4 by their meaning, in one place in its code (a
map from status to tone), and lists the mapping in its documentation. A status that is about to change says so in its
label, not with another tone. Example, for rooms that people book: free = success (available, as intended); occupied
= neutral (a fact, not a problem); waiting for a confirmation = info; out of service = danger (stopped); «Free until
14:00» keeps the success tone. Why: without one map, two screens, or two coding agents, give the same status
different tones, and the tones stop meaning anything.

## Values

### Colour tokens

| Token | Light | Dark | Role |
|---|---|---|---|
| `--bg` | `#f4f5f7` | `#08090b` | Page background; also the colour painted before the first frame (THM-3). |
| `--surface` | `#ffffff` | `#0f1114` | Cards, sheets, menus, dialogs, inputs. |
| `--surface-2` | `#f0f2f5` | `#15181c` | Hover, selected and active rows, table headers, secondary buttons, neutral badges. |
| `--surface-3` | `#e6e9ed` | `#1c2025` | Tracks (progress, meters, a switch that is off), the skeleton's highlight, pressed. |
| `--knob` | `#ffffff` | `#ffffff` | The knob of a switch ([CMP-8](08-components.md)). |
| `--overlay` | `rgb(10 12 16 / 0.4)` | `rgb(0 0 0 / 0.6)` | Scrim behind drawers, dialogs and the phone navigation (COL-8). |
| `--border` | `#e2e5e9` | `#22262d` | Hairlines, card and control borders. |
| `--border-strong` | `#ccd2d9` | `#313741` | Hover borders, the unchecked checkbox, scrollbar thumbs, dashed empty states. |
| `--fg` | `#0b0d10` | `#eceff3` | Primary text. |
| `--fg-muted` | `#586170` | `#9aa3ae` | Secondary text, descriptions, inactive navigation entries. |
| `--fg-subtle` | `#636b77` | `#808996` | Hints, deltas, table headers, axis labels, eyebrows, placeholders. |
| `--fg-faint` | `#8a929e` | `#6a7280` | Decorative glyphs only (COL-6). |
| `--accent` | `#12d268` | `#12d268` | pom+ green: primary button fill, current-place marks, checked controls, OK fills (COL-3). |
| `--accent-hover` | `#0fbf5e` | `#2ee07f` | Primary button on hover. |
| `--accent-fg` | `#03210e` | `#03210e` | Text and icons on an `--accent` fill. |
| `--accent-text` | `#067535` | `#34e283` | Green text and icons: success, links in toasts, the icon of the current navigation entry. |
| `--accent-soft` | `rgb(18 210 104 / 0.12)` | `rgb(18 210 104 / 0.14)` | Success and selected tints; text selection. |
| `--accent-ring` | `#098f43` | `rgb(18 210 104 / 0.5)` | Focus ring drawn by components (COL-7). |
| `--focus-outline` | `var(--accent-ring)` | `var(--accent)` | The global `:focus-visible` outline (COL-7). |
| `--danger` | `#e5484d` | `#e5484d` | Error, refused and stopped: fills, bars, dots, borders; never behind text. |
| `--danger-soft` | `rgb(229 72 77 / 0.1)` | `rgb(229 72 77 / 0.16)` | Danger tint. |
| `--danger-text` | `#b82a33` | `#ff6f74` | Danger text and icons. |
| `--danger-strong` | `#b82a33` | `#b82a33` | Provisional (G-1): a danger fill that carries text, such as the danger button. |
| `--danger-fg` | `#ffffff` | `#ffffff` | Provisional (G-1): text and icons on `--danger-strong`. |
| `--warning` | `#f5a524` | `#f5a524` | Needs attention: fills, bars, dots, borders. |
| `--warning-soft` | `rgb(245 165 36 / 0.14)` | `rgb(245 165 36 / 0.16)` | Warning tint; the demo banner. |
| `--warning-text` | `#955400` | `#fbbf4a` | Warning text and icons. |
| `--info` | `#3b82f6` | `#3b82f6` | In flight, waiting: fills, bars, dots, borders. |
| `--info-soft` | `rgb(59 130 246 / 0.1)` | `rgb(59 130 246 / 0.16)` | Info tint. |
| `--info-text` | `#1d5fd6` | `#6ea8ff` | Info text and icons. |
| `--logo-pom` | `#000000` | `#ffffff` | The letters of logos ([15 Branding](15-branding.md)). |
| `--logo-plus` | `#12d268` | `#12d268` | The green of logos and app marks. |

Base rules that come with the tokens: `::selection` uses `--accent-soft` behind `--fg`; the `:focus-visible` outline
is 2 px `--focus-outline` with a 2 px offset and a 6 px radius; scrollbars are thin, with a `--border-strong` thumb on
a transparent track.

### Status tones

| Tone | Meaning (COL-4) | Solid: dot, bar, fill, border | Soft background | Text and icon |
|---|---|---|---|---|
| success | working as intended, done, OK | `--accent` | `--accent-soft` | `--accent-text` |
| warning | needs attention soon | `--warning` | `--warning-soft` | `--warning-text` |
| danger | stopped, refused, error, destructive | `--danger`; behind text `--danger-strong` with `--danger-fg` (G-1) | `--danger-soft` | `--danger-text` |
| info | in flight, waiting for someone, information | `--info` | `--info-soft` | `--info-text` |
| neutral | history, a neutral fact | `--fg-subtle` | `--surface-2` with a `--border` border | `--fg-muted` |
| accent | selected or emphasised (not a status) | `--accent` | `--accent-soft` | `--accent-text` |

### Colours at a percentage

Some rules give a token at a percentage: «`--surface-2` at 70 %», «`--bg` at 80 %», «an `--accent` border at 30 %».
In CSS that is the token mixed with transparent, `color-mix(in oklab, var(--surface-2) 70%, transparent)`, the form
Tailwind 4 compiles lotsee's `bg-surface-2/70` into. It counts as the token (PRI-2); never write the mixed result as a
raw value. [tokens/README.md](../tokens/README.md) shows the fallback for browsers without `color-mix()`.

### Contrast

WCAG 2.x contrast ratios of the values above, computed with the relative-luminance formula; translucent tints are
composited over the ground first, without rounding to 8-bit channel values. «Min» is the lowest of `--bg`,
`--surface` and `--surface-2`.

| Pair | Light (min) | Dark (min) | Required |
|---|---|---|---|
| `--fg` on the grounds | 17.35 | 15.44 | 4.5 |
| `--fg-muted` on the grounds | 5.57 | 6.97 | 4.5 |
| `--fg-subtle` on the grounds | 4.80 | 5.03 | 4.5 |
| `--accent-text` on the grounds | 5.20 | 10.47 | 4.5 |
| `--warning-text` on the grounds | 5.28 | 10.73 | 4.5 |
| `--danger-text` on the grounds | 5.48 | 6.60 | 4.5 |
| `--info-text` on the grounds | 5.12 | 7.38 | 4.5 |
| `--accent-text` on `--accent-soft` over the grounds | 4.78 | 8.14 | 4.5 |
| `--warning-text` on `--warning-soft` over the grounds | 4.84 | 7.95 | 4.5 |
| `--danger-text` on `--danger-soft` over the grounds | 4.85 | 5.61 | 4.5 |
| `--info-text` on `--info-soft` over the grounds | 4.60 | 6.07 | 4.5 |
| `--accent-fg` on `--accent` | 8.51 | 8.51 | 4.5 |
| `--danger-fg` on `--danger-strong` (danger button, provisional G-1); brightened by 10 % on hover | 6.15; 5.28 | 6.15; 5.28 | 4.5 |
| `--focus-outline` on the grounds | 3.73 | 8.86 | 3 |
| `--accent-ring` on the grounds | 3.73 | 3.10 | 3 |
| `--fg-faint` on the grounds (decorative only) | 2.80 | 3.67 | none |
| white on `--danger` (the reference's danger button) | 3.91 | 3.91 | 4.5: known gap, G-1 |
| `--border` on `--surface` (control boundary) | 1.26 | 1.25 | 3: accepted until G-2 (COL-11) |

## Do / Don’t

| Do | Don’t |
|---|---|
| `--accent-text` for a green word or icon. | `--accent` for text: 2.01:1 on white. |
| A warning badge: `--warning-soft` background, `--warning-text`, an icon and a word. | Amber text on white without an icon. |
| `--fg-faint` for the «·» between facts. | `--fg-faint` for a hint, a date or a count. |
| One accent fill per region: the primary button. | A green panel to make a section stand out. |
| `--overlay` with a 2 px blur behind every drawer and dialog. | A scrim of your own, such as black at 50 %. |
| The same tone for the same meaning in every app (red = stopped or refused). | Red for «new» or blue for «done». |

## Known gaps in the reference

lotsee at `ffdc458` does not meet every rule above. These gaps are stated here so that nobody copies them; ratios are
computed as in «Contrast» above. The full list of known gaps, beyond colour, is in
[OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation).

- **G-1 Danger button text.** White text on `--danger` (`#e5484d`) reaches 3.91:1 in both themes, and 3.29:1 on hover
  (the reference brightens the fill by 10 %). Button text is 13–15 px at weight 500 and needs 4.5:1. The fix, which
  0.1.0 ships as provisional tokens and new apps use ([CMP-1](08-components.md)): solid danger fills get their own pair
  of tokens, like `--accent` and `--accent-fg`: `--danger-strong` `#b82a33` (the light theme's `--danger-text`) in
  both themes, with `--danger-fg` `#ffffff` on it: 6.15:1, and 5.28:1 on a hover that brightens it by 10 %; against
  the dark `--bg` the fill still stands out at 3.24:1. The owner may still choose the other option, dark text
  (`#0b0d10`) on `#e5484d` in dark mode (4.97:1). lotsee keeps `#e5484d` until the decision.
- **G-2 Control boundaries.** The 1 px `--border` of text fields, selects and textareas reaches 1.26:1 against
  `--surface` in light mode and 1.25:1 in dark mode; the unchecked checkbox's `--border-strong` reaches 1.52:1 (1.58:1
  in dark mode), and the track of a switch that is off (`--surface-3`) 1.22:1 (1.15:1). The reference relies on the
  label above every field, the placeholder and a soft shadow. COL-11 accepts this until the owner decides, so new apps
  use the same tokens. A fix the owner may choose: a token `--border-control` that reaches 3:1 against `--bg`,
  `--surface` and `--surface-2`, for example `#7d8592` in light mode (3.41 / 3.72 / 3.32) and `#6a7280` in dark mode
  (today's dark `--fg-faint`: 4.11 / 3.90 / 3.67), for the resting border of text fields and selects, unchecked
  checkboxes and switches that are off. Today's light `--fg-faint` (`#8a929e`) would not do: 2.80:1 on `--surface-2`.
  The token does not exist in 0.1.0; the decision is due before 1.0.
- **Accent as a state mark in light mode (for the review under G-14).** pom+ green reaches about 1.8–2.0:1 against the
  light surfaces. The focused text field shows only an `--accent` border (2.01:1) and a 3 px ring of `--accent-ring` at
  40 % (1.66:1 against `--bg`); new apps use the opaque 2 px `--accent-ring` ring every other control uses (3.73:1 or
  more, [CMP-3](08-components.md)). A switch that is on shows a green track (2.01:1) with a white knob (2.01:1 against
  the track); new apps add a 1 px `--accent-ring` border to the track ([CMP-8](08-components.md), provisional G-14).
  The 2 px underline of the selected tab (1.84:1 against `--bg`) and the 3 px bar of the current navigation entry
  (1.79:1 against `--surface-2`) come with a second cue: the text colour, and for navigation a pill with a border and an
  icon in `--accent-text`. COL-12 asks for such a cue everywhere.
- **Raw white.** The switch knob and the text of the danger button are written as Tailwind's `bg-white` and
  `text-white` (`src/components/ui/Switch.tsx` line 62, `src/components/ui/Button.tsx` line 20), and so are the white
  icons on `--danger` that mark a rejection in two AI-Cockpit components: raw colours under PRI-2. New apps use
  `--knob`, and `--danger-fg` on `--danger-strong`.
- **`--fg-faint` as a chart series.** SG Checker's dashboard draws one data series of its trend chart, the exempt
  groups, in `--fg-faint` (`src/modules/sg-checker/pages/dashboard/dashboard.css` line 21), although COL-6 keeps the
  token for decoration. As a graphic it reaches 3.14:1 on `--surface` in light mode (3.90:1 in dark mode), but only
  2.88:1 on the light `--bg`. Proposed fix: draw the series in `--fg-subtle`, or allow `--fg-faint` for non-text
  graphics on `--surface` only.

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-1 Danger button contrast.** Which fix: a separate fill such as `#b82a33` with white text, or dark text on
  `#e5484d` in dark mode? Recommendation: the separate fill with its text token, in both themes; 0.1.0 ships both as
  provisional tokens (`--danger-strong`, `--danger-fg`).
- **G-2 Control border contrast.** Add a control-border token that reaches 3:1, or document the exception?
  Recommendation: document the exception for 0.1.0 (COL-11) and decide before 1.0.
- **G-4 pom+ green.** Is `#12d268` the official corporate value? lotsee took it from the logo; a raster sample of the
  logo read `rgb(19 217 107)`. Recommendation: confirm it against the pom+ corporate design.
- **G-9 Token prefix.** Keep the unprefixed names (`--bg`, `--border`, …), with which lotsee and the AI-Cockpit conform
  as they are, or prefix them (`--pom-bg`) to avoid clashes with UI kits that define `--border` or `--background`?
  Recommendation: unprefixed in 0.1.0; an app that uses such a kit maps the names once.
- **G-12 Categorical palette.** Should pom+ apps get a general palette for categories and chart series, checked in
  both themes? Recommendation: later (0.2), together with a chapter on charts, starting from SG Checker's chart palette
  rather than the segment colours, with every series at 3:1 or more against its surface.
- **G-14 Accessibility target.** WCAG 2.2 AA? Recommendation: yes.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/styles/index.css`: lines 23–90 (light), 92–132 and 134–172 (dark; the two blocks are identical), 35–58 (the
  contrast notes on `--fg-subtle`, `--fg-faint`, the `*-text` tokens and the focus ring), 270–284 (selection, focus
  outline, scrollbars).
- `src/components/ui/Badge.tsx` lines 10–35 (tone to background, text and dot) and 120–142 (a status badge always has
  an icon and a label).
- `src/modules/ai-shared/ui/kit/tones.ts` lines 6–8: what each tone means, and the maps from status to tone (COL-13).
- `src/components/ui/Button.tsx` lines 15–22: the accent and danger fills; `src/components/ui/Switch.tsx` lines 57–62:
  the switch's track and its white knob.
- `src/components/ui/Drawer.tsx` line 71 and `src/components/ui/Modal.tsx` line 58: the scrim.
- `src/shell/TopBar.tsx` line 39 and `src/shell/Sidebar.tsx` line 24: translucent chrome.
- `src/modules/ai-shared/ui/kit/UsageChart.tsx`: colours of a chart from tokens only (used in `--accent`, over the
  budget in `--danger`, the forecast dashed in `--fg-subtle`).

## lotsee-specific, not a pom+ rule

- The segment colours `--seg-prefix` … `--seg-unknown` (`src/styles/index.css` lines 70–80 and 117–126) colour the
  parts of a group name in SG Checker and the PowerShell syntax in `src/components/ui/CodeBlock.tsx` (`TOKEN_CLASS`).
  They are not part of the pom+ token set (G-12).
- SG Checker's dashboard has its own chart palette, `--viz-1` … `--viz-4` (blue, orange, violet, magenta, with dark
  variants; `src/modules/sg-checker/pages/dashboard/dashboard.css` lines 11–41), chosen so that no series looks like a
  status. It is the proposed starting point for G-12, not yet a pom+ token.
