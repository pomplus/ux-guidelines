# 03 Typography

Scope: typefaces, the type scale, weights, figures and how text wraps. Applies to: all pom+ apps built in code (the
typeface is open, G-3).

## Rules

**TYP-1 (MUST) · provisional (G-3)** The interface font is **Inter** (variable), the code font **JetBrains Mono**
(variable), each with the fallback stack in «Values». The app ships the font files itself (self-hosted, for example
from the npm packages `@fontsource-variable/inter` and `@fontsource-variable/jetbrains-mono`); it never loads fonts
from a font CDN at runtime. Why: no third-party request on every page view
([13 Privacy in the UI](13-privacy-in-the-ui.md)), demos that work offline, and the same rendering everywhere. Both
fonts are free under the SIL Open Font License 1.1.

**TYP-2 (SHOULD) · provisional (G-3)** Use the font features of the reference: Inter with `'cv11', 'ss01', 'ss03'` on
the body; code, key caps and preformatted text with `'zero'` on and `'calt'` off (a slashed zero and no ligatures).
Why: Inter then looks the same in every pom+ app, and an id in the code font reads exactly as typed.

**TYP-3 (MUST)** Numbers that are compared or that update use tabular figures (`font-variant-numeric: tabular-nums`):
counts, money, percentages, dates in tables and lists, badges, KPI values, counters in tabs and navigation. A figure
never breaks across lines (`white-space: nowrap`), so «CHF 1’234.50» stays together. Why: tabular figures line up in
columns and do not jitter when a value changes.

**TYP-4 (MUST)** Use only the sizes of the type scale in «Values», each for its role. Why: a fixed scale keeps the
hierarchy the same on every screen and in every app.

**TYP-5 (MUST)** Three weights only: 400 for running text, 500 for labels, buttons, navigation, badges and table
headers, 600 for titles, KPI values and other key figures, initials in avatars, and the navigation entry of the
current area (NAV-4). No 700. Why: with Inter, 600 already reads as bold; a fourth weight adds noise, not hierarchy.

**TYP-6 (SHOULD)** Uppercase only for micro labels (the eyebrow above a page title, navigation section labels, menu
group labels, list column headers), at 11–12 px, weight 500, with +0.025em letter spacing. The catalogue holds the
text in sentence case and CSS transforms it (`text-transform: uppercase`); version numbers keep their case («NAMING
CONCEPT v1.0.0», not «V1.0.0»). Why: text that is uppercase in the source is spelled out letter by letter by some
screen readers, and an uppercase «V» changes what a version string means.

**TYP-7 (MUST)** Long words may break. Labels in narrow places (KPI tiles, tabs, chips) use `hyphens: auto` together
with `overflow-wrap: anywhere`, which needs the right `lang` on `<html>` (`en-GB` or `de-CH`, see
[11 Language and formats](11-language-and-formats.md)). Why: German compounds such as «Berechtigungsanfragen» otherwise
push icons out of a narrow tile at 375 px.

**TYP-8 (MUST)** Cut text with an ellipsis only where the full text stays reachable: in a tooltip, in the detail view
or in the accessible name. A page title may be cut in the top bar, never in the page heading, which wraps. A name that
identifies an object wraps (at its hyphens, if it has any) rather than being cut. Why: a cut name that cannot be read
anywhere is lost information.

**TYP-9 (MUST)** Identifiers, codes, file names, paths and other technical values are set in the code font: in text,
in inputs (13 px) and in tables. Why: in the code font, 0 and O, 1, l and I are told apart, and values line up.

**TYP-10 (MUST)** Heading levels follow the page outline, never the size: one `h1` per page (the page title, or the
title of a state that fills the page, such as «Page not found»), `h2` for sections, dialogs and drawers, `h3` inside a
section. Why: screen-reader users move through a page by its headings.

**TYP-11 (SHOULD)** Keep running text readable: a page lead at most 42 rem wide, a column of reading text at most
48 rem ([LAY-11](05-layout.md)), the text of an empty state at most 28 rem. Titles wrap balanced
(`text-wrap: balance`); leads may wrap «pretty» (`text-wrap: pretty`). Why: long lines are hard to follow, and a lone
word on the last line of a title looks like a mistake.

## Values

### Typefaces

| Token | Value |
|---|---|
| `--font-sans` | `'Inter Variable', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif` |
| `--font-mono` | `'JetBrains Mono Variable', ui-monospace, 'Cascadia Code', Consolas, monospace` |

| Where | Font features and rendering |
|---|---|
| `body` | `font-feature-settings: 'cv11', 'ss01', 'ss03'`; `-webkit-font-smoothing: antialiased`; `-moz-osx-font-smoothing: grayscale`; `text-rendering: optimizeLegibility` |
| `code`, `kbd`, `pre` and text in the code font | `font-feature-settings: 'zero', 'calt' 0` |

### Type scale

Sizes and fixed line heights in px; a factor such as 1.25 is a line height relative to the size. Token names: each
size is `--font-size-<px>`; fixed line heights are `--font-line-height-<px>`, relative ones `--font-leading-tight`
(1.25), `--font-leading-snug` (1.375), `--font-leading-normal` (1.5) and `--font-leading-relaxed` (1.625); weights are
`--font-weight-normal` (400), `--font-weight-medium` (500) and `--font-weight-semibold` (600); letter spacing is
`--font-tracking-tight` (−0.025em) or `--font-tracking-wide` (+0.025em).

| Role | Size / line height | Weight | Letter spacing | Notes |
|---|---|---|---|---|
| Page title (`h1`) | 24 / 32; 28 / 36 from 640 px | 600 | tight | balanced wrapping; one per page |
| KPI value | 28 / 36 | 600 | tight | tabular figures |
| Dialog and drawer title (`h2`) | 16 / 1.25 | 600 | tight | |
| Card and section title | 15 / 1.25 | 600 | tight | |
| Lead (the page description) | 15 / 1.625 | 400 | normal | `--fg-muted`; at most 42 rem wide |
| Large controls | 15 | 500 | normal | |
| Body; md controls; navigation; menu items | 14 / 20 | 400; 500 for labels, buttons, navigation | normal | |
| Dense: sm controls, field labels, tabs, breadcrumbs, descriptions in cards and toasts | 13 / 1.5 | 400; 500 for labels and tabs | normal | code in inputs is 13 px too |
| Small: hints, meta lines, table headers, badges (md), eyebrows | 12 / 16 | 400; 500 for headers, badges, eyebrows | normal; wide when uppercase | |
| Micro: counts in pills, small badges, micro labels | 11 / 1.5 (20 inside a 20 px pill) | 500 | normal; wide when uppercase | |
| Code blocks | 12.5 / 24 | 400 | normal | `--font-mono`; no size token yet |
| Initials in avatars of 20 and 24 px | 9 and 10 | 600 | normal | the only text below 11 px ([CMP-29](08-components.md)); no token yet |

The base line height is 1.5 wherever the table gives none. Two rows have no size token in 0.1.0 (code blocks and the
initials in small avatars): use the values in the table. The scale has no sizes between 16 and 24 or above 28; a screen
that seems to need one uses the nearest size of the scale and says so in its change summary.

## Do / Don’t

| Do | Don’t |
|---|---|
| «CHF 1’234.50» in tabular figures, on one line. | Let an amount break between «CHF» and the number. |
| Wrap a long project name in its detail heading. | Cut it to «Projektportfolio-Aus…» with no way to read the rest. |
| 600 for a card title, 500 for a label. | 700 for emphasis inside a sentence. |
| `prj-0042` in the code font. | Ids in the interface font, where 0 and O look alike. |
| «Filters» in the catalogue, uppercased with CSS. | «FILTERS» typed in capitals in the catalogue. |
| One `h1`, then `h2` sections, whatever their size. | An `h4` because it looked the right size. |

## Known gaps in the reference

lotsee at `ffdc458` uses sizes and a weight outside the rules of this chapter. New apps keep to the scale and the
three weights. [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation) lists the gaps
with their files and a proposed fix.

- **Sizes outside the scale (TYP-4):** 9.5 and 10 px micro labels, among them the persona switcher's «View as …»
  caption; 11.5, 12.5 and 13.5 px in SG Checker and Infrastructure & Lifecycle screens, among them technical values
  in the code font at 12.5 px inside running text; 17 px names on SG Checker's concept page; 18 and 20 px for the
  headings of detail panes and standalone sections (for example `src/shell/pages/HomePage.tsx` line 78) and for the
  title of the crash screen; 22 to 30 px for large figures on single AI-Cockpit screens and on SG Checker's concept
  page; 36 px rising to 48 px from 640 px for the title of SG Checker's welcome screen
  (`src/modules/sg-checker/gate/WelcomeScreen.tsx` line 107).
- **Weight 700 (TYP-5):** the day numbers of two decorative calendar glyphs in the demo modules.

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-3 Typeface.** Inter and JetBrains Mono (open source, made for screens), or the pom+ corporate typeface of the
  Word templates? Recommendation: Inter and JetBrains Mono for apps, the corporate typeface for documents.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/styles/index.css` lines 2–3 (the self-hosted fonts), 220–221 (the font stacks), 242–250 (body features and
  rendering), 286–291 (code font features).
- `src/components/ui/PageHeader.tsx` line 40 (eyebrow), 85 (page title), 86 (lead); lines 26–41 keep version numbers in
  their case inside the uppercase eyebrow (`splitVersionTokens` in `src/lib/format.ts`).
- `src/components/ui/StatCard.tsx` line 72 (KPI value); `src/components/ui/Card.tsx` line 31 (card title);
  `src/components/ui/Drawer.tsx` line 97 and `src/components/ui/Modal.tsx` line 85 (dialog and drawer titles).
- `src/components/ui/Badge.tsx` lines 62–63 (badge sizes, tabular figures); `src/shell/NavList.tsx` lines 59, 108 and
  174 (navigation text, counts, section label); `src/components/ui/Menu.tsx` line 158 (menu group label).
- `src/modules/ai-shared/ui/kit/Kpi.tsx` lines 44–48 (labels that may hyphenate and break).
- `src/modules/ai-shared/ui/kit/Figures.tsx` line 35 (figures: no wrapping, tabular).
- `src/shell/TopBar.tsx` line 94 (a page title that truncates in the top bar);
  `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 563–565 (a name that wraps instead of being cut).
- `src/shell/pages/NotFoundPage.tsx` line 19 (a path in the code font); `src/components/ui/CodeBlock.tsx` line 104 (code
  blocks); `src/components/ui/EmptyState.tsx` lines 17–18 (the heading level of a state is chosen by the page).

## lotsee-specific, not a pom+ rule

- The logotype font Azeret Mono is used only as outlines inside lotsee's logo; see [15 Branding](15-branding.md).
