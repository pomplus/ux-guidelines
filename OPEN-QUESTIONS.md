# Open questions

The questions the owner of the guidelines still has to answer, each with a recommendation. Until a question is
answered, the rules that depend on it are marked «provisional» and follow the recommendation: a provisional rule
always states what a new app does now. Where the reference implementation does something else, that is one of its
known gaps (second part of this file), not the rule. Version 1.0.0 follows once all of them are answered. When one is
answered, record the decision and its date under the question, change the rules it affects and add a
[CHANGELOG.md](CHANGELOG.md) entry ([AGENTS.md](AGENTS.md), B.5).

The contrast ratios below were computed with the WCAG 2.x formula for relative luminance from the token values; a
translucent colour was first composited over the background it sits on, and no channel value was rounded to 8 bits.
The second part of this file lists the known gaps of the reference implementation.

| Id | Question | Status |
|---|---|---|
| [G-1](#g-1-danger-button-contrast) | Danger button contrast | open |
| [G-2](#g-2-control-border-contrast) | Control border contrast | open |
| [G-3](#g-3-typeface) | Typeface | open |
| [G-4](#g-4-pom-green) | pom+ green | open |
| [G-5](#g-5-app-mark-family) | App-mark family | open |
| [G-6](#g-6-logotype-font) | Logotype font | open |
| [G-7](#g-7-bilingual-proofs-of-concept) | Bilingual proofs of concept | open |
| [G-8](#g-8-quotation-marks-in-english) | Quotation marks in English | open |
| [G-9](#g-9-token-prefix) | Token prefix | open |
| [G-10](#g-10-tailwind-adapter) | Tailwind adapter | open |
| [G-11](#g-11-german-form-of-address) | German form of address | open |
| [G-12](#g-12-categorical-palette) | Categorical palette | open |
| [G-13](#g-13-icon-set) | Icon set | open |
| [G-14](#g-14-accessibility-target) | Accessibility target | open |
| [G-15](#g-15-touch-targets) | Touch targets | open |
| [G-16](#g-16-telemetry-and-third-party-requests) | Telemetry and third-party requests | open |
| [G-17](#g-17-dark-mode-for-proofs-of-concept) | Dark mode for proofs of concept | open |
| [G-18](#g-18-governance) | Governance | open |
| [G-19](#g-19-real-people-in-demos) | Real people in demos | open |
| [G-20](#g-20-platforms) | Platforms | open |
| [G-21](#g-21-times-and-availability) | Times and availability | open |
| [G-22](#g-22-single-screen-apps) | Single-screen apps | open |
| [G-23](#g-23-time-zones-of-places) | Time zones of places | open |
| [G-24](#g-24-text-size-of-fields-on-touch-screens) | Text size of fields on touch screens | open |
| [G-25](#g-25-back-and-dialogs) | Back and dialogs | open |
| [G-26](#g-26-loading-delay) | Loading delay | open |
| [G-27](#g-27-images) | Images | open |

## G-1 Danger button contrast

**Question.** Which fill and which text colour does a danger button use?

**Facts.** In the reference, a danger button is white text on `--danger` (`#e5484d`) in both themes: **3.91:1**, below
the 4.5:1 that WCAG 2.2 AA (1.4.3) asks for text of this size (13 to 15 px). Its hover, 10 % brighter, is 3.29:1.

**Recommendation.** Two new tokens: `color.danger-strong`, `#b82a33` in both themes (the light theme's
`--danger-text`), as the fill of a danger button and of any other solid danger fill that carries text, and
`color.danger-fg`, `#ffffff`, for the text on it: **6.15:1**, and 5.28:1 on the 10 % brighter hover. Against the dark
`--bg` the fill still stands out at 3.24:1. This mirrors `--accent` and `--accent-fg`. Version 0.1.0 ships both tokens
as provisional, and CMP-1 uses them, so that a new app meets 4.5:1 now. The alternative without new tokens: in the
light theme, fill with `--danger-text` and white text (6.15:1); in the dark theme, keep `--danger` with dark text
`#0b0d10` (4.97:1); the two tokens would then change or go. lotsee follows the decision.

**Affects.** The danger button: CMP-1 in [08 Components](guidelines/08-components.md); COL-6, A11Y-7; the tokens
`color.danger-strong` and `color.danger-fg`.

**Status.** Open.

## G-2 Control border contrast

**Question.** Must the resting border of a form control reach 3:1 against its background?

**Facts.** WCAG 2.2 AA (1.4.11, non-text contrast) asks 3:1 for the visual information that identifies a control,
unless something else identifies it. In the reference, against `--surface`:

- inputs and selects have a 1 px `--border`: **1.26:1** (light) and 1.25:1 (dark);
- an unchecked checkbox has `--border-strong`: 1.52:1 and 1.58:1;
- the track of a switch that is off is `--surface-3`: 1.22:1 and 1.15:1.

lotsee relies on the label above each field, the field's shadow and its placeholder. An earlier candidate for a
stronger border, `#8a929e` (the light `--fg-faint`), reaches 3:1 only on white: 3.14 on `--surface`, 2.88 on `--bg`,
2.80 on `--surface-2`.

**Recommendation.** For 0.1.0, document the exception (fields are identified by their label, shadow and placeholder)
and decide before 1.0.0; COL-11 states the exception as the rule for now, with its conditions. If the owner wants
3:1: a new token `color.border-control` for the resting border of inputs,
selects and unchecked checkboxes and for the track of a switch that is off, with some margin above 3:1 against
`--bg`, `--surface` and `--surface-2`: for example `#7d8592` in the light theme (3.41, 3.72 and 3.32:1) and `#6a7280`,
today's dark `--fg-faint`, in the dark theme (4.11, 3.90 and 3.67:1). Hover and focus keep their own colours.

**Affects.** COL-11; inputs, selects, checkboxes and switches: CMP-3, CMP-7 and CMP-8 in
[08 Components](guidelines/08-components.md); A11Y-7.

**Status.** Open.

## G-3 Typeface

**Question.** Do pom+ apps use Inter and JetBrains Mono, as the reference does, or the corporate typeface pom+ uses in
its documents?

**Facts.** The reference self-hosts Inter and JetBrains Mono as variable fonts; both are open source (SIL Open Font
License). It never loads fonts from a third party at runtime.

**Recommendation.** Inter and JetBrains Mono for apps: made for screens, free to use, variable, with tabular figures.
The corporate typeface stays the typeface of documents.

**Affects.** TYP-1, TYP-2; the tokens `font.sans` and `font.mono`.

**Status.** Open.

## G-4 pom+ green

**Question.** Is `#12d268` the official value of pom+ green?

**Facts.** lotsee took the value from the supplied raster of the pom+ logo, whose green reads `rgb(19 217 107)` there
because of lossy compression (lotsee `docs/LOGO.md`, «The pom+ credit logo»). The green is 2.01:1 on white, so it never
carries text; `--accent-text` does.

**Recommendation.** Confirm the value against the pom+ corporate design. If the official value differs, change every
token that uses it (`brand.green`, `color.accent`, `color.accent-soft`, the dark `color.accent-ring`,
`color.logo-plus`, `glow.accent`), check `--accent-hover`, `--accent-fg` and the contrasts again, and replace the logo
and mark files.

**Affects.** BRD-1; the token `brand.green`.

**Status.** Open.

## G-5 App-mark family

**Question.** Does every pom+ app get a mark from one family: one simple outline shape on a 16-unit grid, stroke 2.8,
in pom+ green, without fill or background? Who assigns the shapes? Do proofs of concept get marks, where does a proof
of concept end, and which favicon does an app without a mark show?

**Facts.** Two members exist ([`assets/marks/`](assets/marks)): lotsee's ring, its icon at every size since
2 December 2026, and the AI-Cockpit's triangle, drawn in the ring's style on the same day. Both follow the owner's
requests.

**Recommendation.** Adopt the family for apps that go into production. The owner of the guidelines gives each new app
a shape no other app uses (a square, a hexagon, a diamond …); until G-18 names the owner, the maintainers at pom+ IT
do. An app is a proof of concept until people outside the team that builds it use it for their work, the same line as
in G-7. Proofs of concept get no mark: they show the «by pom+» credit and write their name in text, and they have no
favicon of their own: an empty one (`<link rel="icon" href="data:,">`) lets the browser show its neutral default
without asking for a missing file. Never the pom+ logo or an icon of the set as a favicon.

**Affects.** BRD-3, BRD-4, BRD-7, BRD-9; the brand in the top bar (NAV-5).

**Status.** Open.

## G-6 Logotype font

**Question.** Is Azeret Mono Medium the font of every app's logotype, or only of lotsee's and the AI-Cockpit's?

**Facts.** Both logotypes are outlined from Azeret Mono Medium (500), with the mark in place of one letter. The font is
used only when the logotype files are built (SIL Open Font License 1.1); apps never load it.

**Recommendation.** Azeret Mono Medium for every app that has a mark (G-5): the same font and construction make the
family recognisable. An app without a mark writes its name in the UI typeface.

**Affects.** BRD-5, BRD-7; the token `font.logotype`.

**Status.** Open.

## G-7 Bilingual proofs of concept

**Question.** Must every proof of concept speak English and German from the first day? Is French needed?

**Facts.** The reference is bilingual throughout, with German in Swiss spelling, and its tests check that both
catalogues have the same keys and placeholders.

**Recommendation.** Both languages are a MUST for every app used beyond the team that builds it. A proof of concept
MAY start in one language but MUST keep every string in a message catalogue from the first commit, so the second
language is a translation, not a rewrite. No French for now; the catalogues leave room for it.

**Affects.** PRI-3, LNG-1, LNG-3; the language menu in the top bar (NAV-5); [AGENTS.md](AGENTS.md), A.4.

**Status.** Open.

## G-8 Quotation marks in English

**Question.** Do English texts quote with «…», as the reference does?

**Facts.** lotsee quotes UI labels, values and names inside a sentence with «…» in both languages and uses the
typographic apostrophe (’) in English. Its catalogue tests reject straight apostrophes and “…” in English (five
catalogues are still exempt; see the known gaps below) and „…“ and "…" in German. In British English, «…» is unusual.

**Recommendation.** Keep the house rule: one quotation style in both languages, which the reference already tests.

**Affects.** LNG-7.

**Status.** Open.

## G-9 Token prefix

**Question.** Keep the unprefixed token names (`--bg`, `--surface`, `--border` …) or prefix them (`--pom-bg`)?

**Facts.** The names are lotsee's, so lotsee and the AI-Cockpit conform without renaming anything. Other UI kits use
some of the same names with other meanings; shadcn/ui, for example, defines `--border`, `--accent` and `--background`.

**Recommendation.** Unprefixed in 0.1.0. Decide before 1.0.0, while a rename is still cheap. An app that uses another
kit maps that kit's names onto these tokens.

**Affects.** Every name in [tokens/](tokens/README.md).

**Status.** Open.

## G-10 Tailwind adapter

**Question.** Should this repository ship a Tailwind 4 theme file, so that utilities such as `bg-surface` and
`text-muted` work as in lotsee?

**Facts.** Many web apps built with coding agents use Tailwind. lotsee maps its tokens in an `@theme inline` block
(`src/styles/index.css`, lines 174 to 224). Version 0.1.0 ships no adapter, so the rules stay independent of any
framework; [tokens/README.md](tokens/README.md) describes the mapping in a few lines.

**Recommendation.** No adapter in 0.1.0. Add `tokens/tailwind-theme.css` later if most pom+ apps turn out to use
Tailwind.

**Affects.** [tokens/](tokens/README.md).

**Status.** Open.

## G-11 German form of address

**Question.** Do German texts address people with «Sie» or neutral wording, or with «du»?

**Facts.** lotsee uses «Sie» or neutral wording («Wechseln Sie …»).

**Recommendation.** «Sie» or neutral wording, as in the reference.

**Affects.** LNG-10.

**Status.** Open.

## G-12 Categorical palette

**Question.** Should pom+ apps get a general palette for categories and chart series (`--cat-1` …), in both themes
and checked for contrast? Should it come from lotsee's segment colours (`--seg-*`)?

**Facts.** lotsee colours the parts of group names and of code with ten segment colours (`--seg-*`); they are
lotsee-specific and not part of [tokens/](tokens/README.md). Its SG Checker dashboard has a chart palette of its own
(`src/modules/sg-checker/pages/dashboard/dashboard.css`, lines 11 to 41): four series colours, blue, orange, violet
and magenta, with dark variants, chosen so that no series looks like a status; status series use the status tokens.
In the light theme the magenta reaches 2.69:1 on white, below the 3:1 for graphics, which the dashboard makes up for
with values in the legend and a table view; in the dark theme every series is above 3:1 on `--surface`.

**Recommendation.** Later, in 0.2, together with a chapter on charts. Start from the dashboard's palette rather than
from `--seg-*`: it was made for charts and already keeps clear of the status colours. Make every series reach 3:1
against the surfaces it sits on.

**Affects.** [02 Colour](guidelines/02-colour.md); charts (CMP-26).

**Status.** Open.

## G-13 Icon set

**Question.** Is Lucide the icon set of pom+ apps?

**Facts.** lotsee uses Lucide (`lucide-react` 1.60). Lucide exists as plain SVG files and as packages for most
frameworks.

**Recommendation.** Yes: one set, with its 2 px strokes, and never mixed with another set in one app.

**Affects.** ICO-1.

**Status.** Open.

## G-14 Accessibility target

**Question.** Is WCAG 2.2, level AA, the target for every pom+ app?

**Facts.** The reference meets most of level AA, not all of it (G-1, G-2 and the known gaps below).

**Recommendation.** Yes, WCAG 2.2 AA. For the switch, the second cue that COL-12 asks for is a 1 px `--accent-ring`
border on a track that is on (4.18:1 against `--surface` in the light theme); CMP-8 uses it.

**Affects.** A11Y-1, PRI-12, COL-12; the switch (CMP-8). The focus of text fields (CMP-3) follows A11Y-2 whatever the
answer.

**Status.** Open.

## G-15 Touch targets

**Question.** Must the main actions on touch screens (LAY-12), phones included, be 44 px tall?

**Facts.** WCAG 2.2 AA (2.5.8) asks for targets of at least 24 × 24 px, or enough space around a smaller one. The
reference's controls are 32, 36 and 44 px tall; its smallest targets are 20 px (the remove buttons inside a chip and
inside an active-filter chip, a known gap below), 24 px (removing a filter chip) and 28 px (closing a toast).

**Recommendation.** MUST 24 × 24 px for every target; SHOULD 44 px, the large control size, for the main actions on
touch screens.

**Affects.** A11Y-8, A11Y-16.

**Status.** Open.

## G-16 Telemetry and third-party requests

**Question.** Are analytics, telemetry and requests to third parties at runtime (fonts, CDNs) ruled out unless a
decision allows them?

**Facts.** The reference hosts its fonts itself and makes no such requests.

**Recommendation.** Yes: ruled out by default, allowed for an app only by a recorded decision.

**Affects.** PRV-6.

**Status.** Open.

## G-17 Dark mode for proofs of concept

**Question.** Must every proof of concept support the dark theme?

**Facts.** With the tokens, the dark theme costs little: [`tokens/tokens.css`](tokens/tokens.css) carries both themes.

**Recommendation.** Yes.

**Affects.** THM-1; the theme menu in the top bar (NAV-5).

**Status.** Open.

## G-18 Governance

**Question.** Who owns this repository and approves changes? When does 1.0.0 come? Who gets read access?

**Facts.** The repository is private in the `pomplus` organisation. AI Makers and their coding agents need read access
to follow it.

**Recommendation.** pom+ IT owns the repository, and one named maintainer approves every change. 1.0.0 follows once the
questions in this file are answered. Everyone at pom+ who builds apps gets read access.

**Affects.** [README.md](README.md), «Changes»; [AGENTS.md](AGENTS.md), part B.

**Status.** Open.

## G-19 Real people in demos

**Question.** Is «fictional by default; real people only by a recorded decision of the app's owner» the rule for demo
data?

**Facts.** lotsee's SG Checker demo is fictional. The AI-Cockpit's demo personas are real pom+ employees, by the
owner's decision.

**Recommendation.** Yes.

**Affects.** DEM-7, PRV-7.

**Status.** Open.

## G-20 Platforms

**Question.** Which platforms must the rules cover besides web apps built in code: Power Apps, Fabric with Rayfin
(where the AI-Cockpit is going), Streamlit, Office add-ins?

**Facts.** Version 0.1.0 covers web apps built in code. Low-code platforms limit layout, navigation and components.

**Recommendation.** The tokens and the rules on language, privacy, branding and demo data apply on every platform.
Layout, navigation and components bind web apps built in code and apply elsewhere where the platform allows.

**Affects.** [README.md](README.md), «Scope»; [AGENTS.md](AGENTS.md), A.7; the «Applies to» line of every chapter.
(An app built in code with a single screen is G-22.)

**Status.** Open.

## G-21 Times and availability

**Question.** How do pom+ apps enter times and time ranges, and how do they show when a resource is free?

**Facts.** The reference enters dates in the browser's own date field (CMP-32) but never a time, and it shows no free
and booked times. A browser's own time field shows the clock that the browser or the device is set to, which can be a
12-hour clock, while LNG-13 asks for the 24-hour clock. A strip of coloured slots on its own fails COL-9 and A11Y-13.

**Recommendation.** The browser's own time field, by the pattern of the date field: the hint repeats the choice with
the 24-hour clock; a range is two fields or a start and a duration; the end takes the start as its minimum (CMP-33).
Availability as a list of slots in text with status badges, and a drawn strip only as an addition (CMP-34).

**Affects.** CMP-33, CMP-34; the forms of LNG-18.

**Status.** Open.

## G-22 Single-screen apps

**Question.** Where do the brand, Settings, About and the credit go in an app without a sidebar, and may it drop any
of the duties of Settings?

**Facts.** In the reference, the brand sits in the sidebar from 1024 px; Settings is pinned at the bottom of the
sidebar and is also in the account menu, but not in the persona switcher of the demo; «Use device language» and the
note on what the app stores are on the Settings page; the credit is in the sidebar's footer. LAY-10 lets an app with
one screen leave out the sidebar.

**Recommendation.** The brand at the left of the top bar at every width; a 32 px «Settings» icon button at the right
of the top bar that opens Settings in a drawer with the usual sections; the credit in a footer below the content; no
duty of Settings dropped (LAY-10).

**Affects.** LAY-10; NAV-1, NAV-5; BRD-2.

**Status.** Open.

## G-23 Time zones of places

**Question.** In which time zone does a time show that belongs to a place, and when is the zone named?

**Facts.** The reference formats every date and time in the device's time zone and names no zone (LNG-19). The
question arises for a place in another zone than the device's, for example when the person travels or books a room
abroad.

**Recommendation.** The device's zone for everything (LNG-19). A time that belongs to a place in another zone shows the
place's local time with the short zone name that Intl gives: «14:00 CET» / «14:00 MEZ» (LNG-20).

**Affects.** LNG-20.

**Status.** Open.

## G-24 Text size of fields on touch screens

**Question.** Do text fields use 16 px text on touch screens?

**Facts.** The reference's fields use 13, 14 and 15 px text. Safari on iPhones and iPads zooms the page into a field
whose text is smaller than 16 px when it gets focus, and the person then has to zoom out again. Turning zoom off would
stop it, but breaks A11Y-10.

**Recommendation.** 16 px text (`--font-size-16`) in every field on touch screens, with the heights unchanged
(LAY-13).

**Affects.** LAY-13; CMP-3, CMP-32, CMP-33.

**Status.** Open.

## G-25 Back and dialogs

**Question.** Does opening a dialog add a history entry, so that Back closes the dialog? What happens to typed input
when Back closes the view under a dialog?

**Facts.** In the reference a drawer is a history entry, so Back closes it (NAV-8); a dialog is not (`Modal.tsx` never
touches the history), so Back acts on the page or drawer under it. The AI-Cockpit's long request form has the browser
ask before a reload or a closed tab would lose its input.

**Recommendation.** No history entry for dialogs, as in the reference. A dialog closes with the page or drawer it
belongs to, and input whose loss would cost real work is kept as a draft for the tab (PRV-10), so that it is back when
the dialog opens again (NAV-14).

**Affects.** NAV-14; PRV-10.

**Status.** Open.

## G-26 Loading delay

**Question.** Does a skeleton wait before it appears? What does a drawer show while its item loads?

**Facts.** The reference shows its skeletons at once, and none of its drawers loads its own item: data is loaded per
page. Simulated or cached data arrives almost at once, so a skeleton without a pause flashes.

**Recommendation.** A pause of 200 ms before a skeleton appears, then the skeleton until the content is complete; a
token `duration.skeleton-delay` once this is decided. A drawer opens at once, with its title or a skeleton line and a
skeleton of the detail (PAG-29).

**Affects.** PAG-29; the duration tokens.

**Status.** Open.

## G-27 Images

**Question.** How do pom+ apps show photos and other raster images?

**Facts.** The reference shows no photos: avatars are initials (CMP-29), logos and marks are SVG. Apps such as a tool
for booking rooms will show photos.

**Recommendation.** A frame with a fixed ratio of width to height for each kind of image, the radius of the controls
around it, `--surface-2` while the image loads and when it fails (then with `ImageOff`), a text alternative from the
catalogue or an empty one, lazy loading, and images only from the app or the system it exists for (CMP-36).

**Affects.** CMP-36.

**Status.** Open.

---

## Known gaps of the reference implementation

lotsee is the reference implementation, not a fully conforming app. These deviations from the rules are known in
lotsee 0.6.0 at commit `ffdc458`, each with a proposed fix; the chapters name the ones that concern them under «Known
gaps in the reference». They were found while the guidelines were extracted, not by a full audit. Paths are relative
to the lotsee repository at that commit.

1. **Danger button contrast.** White text on `--danger`: 3.91:1 in both themes, 3.29:1 on hover
   (`src/components/ui/Button.tsx`, line 20). Rule: A11Y-7. Fix: `--danger-strong` with `--danger-fg`, which new apps
   use (CMP-1), provisional until [G-1](#g-1-danger-button-contrast) is answered.
2. **Boundaries of form controls.** Against `--surface`: input and select borders 1.26:1 (light) and 1.25:1 (dark),
   the unchecked checkbox 1.52:1 and 1.58:1, the track of a switch that is off 1.22:1 and 1.15:1
   (`src/components/ui/Input.tsx`, line 22; `Checkbox.tsx`, line 61; `Switch.tsx`, line 57). WCAG 1.4.11 asks 3:1.
   Rule: A11Y-7. Fix: [G-2](#g-2-control-border-contrast).
3. **Targets below 24 px.** The remove button inside a chip (`src/components/ui/Chip.tsx`, line 45) and the one
   inside an active-filter chip on SG Checker's Groups page (`src/modules/sg-checker/pages/groups/ActiveFilters.tsx`,
   line 94) are 20 × 20 px. WCAG 2.5.8 and A11Y-8 ask 24 × 24 px, or enough space around a smaller target, so these
   buttons pass only where the spacing exception applies; CMP-14 asks 24 × 24 px for every remove button. The remove
   button of a filter chip (24 px, `Chip.tsx`, line 133) and the close button of a toast (28 px, `Toast.tsx`, line 77)
   meet both. Rules: CMP-14, A11Y-8. Fix: 24 px, as in the filter chip.
4. **English typography not converted everywhere.** Five SG Checker catalogues (builder, concept, data states, groups,
   naming) still use straight apostrophes or “…” in English; the catalogue test skips them until they are converted
   (`src/i18n/catalog.test.ts`, lines 44 to 54). Rule: LNG-7. Fix: convert them and remove them from the list.
5. **Type sizes outside the scale.** Some screens use sizes the scale of
   [03 Typography](guidelines/03-typography.md) does not have: 9.5 and 10 px for micro labels in several screens (among
   them the persona switcher's «View as …» caption and the day number of a calendar glyph); 11.5, 12.5 (outside code
   blocks) and 13.5 px in SG Checker and Infrastructure & Lifecycle screens; 17 px on SG Checker's concept page; 18 px
   for the title of the crash screen (`src/shell/AppCrash.tsx`, line 42) and on the home page; 20 px for a home page
   heading (`src/shell/pages/HomePage.tsx`, line 78); 22 to 30 px for large figures, such as the AI-Cockpit's KPI
   values at some widths (`src/modules/ai-shared/ui/kit/KpiValue.tsx`, line 8); 36 and 48 px for the title of SG
   Checker's welcome screen (`src/modules/sg-checker/gate/WelcomeScreen.tsx`, line 107). Rule: TYP-4. Fix: use the
   nearest step of the scale when a screen is next changed, or add a step where a role needs one (for example 18 px for
   the title of the crash screen). Three sizes of the scale have no token yet: 12.5 px for code blocks and 9 and 10 px
   for the initials in small avatars.
6. **Bold in two places.** The day numbers of two calendar glyphs use weight 700
   (`src/modules/ai-cockpit/chrome/SettingsCards.tsx`, line 34; `src/modules/ai-shared/ui/demo/DemoMenu.tsx`,
   line 24). Rule: TYP-5. Fix: 600.
7. **The glow beyond its two uses.** The AI-Cockpit's «submitted» confirmation
   (`src/modules/ai-cockpit/ui/request/Submitted.tsx`, line 54) and SG Checker's builder preview, when it is ready
   (`src/modules/sg-checker/pages/builder/PreviewPanel.tsx`, line 233), also use `--glow-accent`. Rule: SPC-7. Fix:
   the owner decides whether a moment of success is a third use; if not, the glow is removed there.
8. **A decorative token carries data.** The SG Checker dashboard draws one data series of its trend chart, the
   exempt series, in `--fg-faint` (`src/modules/sg-checker/pages/dashboard/dashboard.css`, line 21), the token meant
   for decoration only. As a graphic on `--surface` it reaches 3.14:1 (light) and 3.90:1 (dark), but only 2.88:1 on
   `--bg`. Rule: COL-6, which keeps `--fg-faint` for decoration ([02 Colour](guidelines/02-colour.md)). Fix: allow
   `--fg-faint` for non-text graphics on `--surface` only, or draw the series in `--fg-subtle`.
9. **The focus of text fields in the light theme.** A focused text field, textarea or select shows an `--accent`
   border, 2.01:1 against `--surface`, and a 3 px ring of `--accent-ring` at 40 %, 1.65 to 1.70:1 against `--bg`,
   `--surface` and `--surface-2`; an invalid field shows a ring of `--danger` at 25 % (`src/components/ui/Input.tsx`,
   lines 24 and 26). WCAG 1.4.11 asks 3:1 for the indicator of a state. In the dark theme the green border itself is
   clearly visible. Rules: A11Y-2, COL-7. Fix, which new apps use (CMP-3): the opaque 2 px `--accent-ring` ring that
   every other control uses (3.73:1 or more against the light backgrounds).
10. **Other state marks in pom+ green in the light theme.** A switch that is on shows an `--accent` track, 2.01:1
    against `--surface`, with a white knob, 2.01:1 against the track (`src/components/ui/Switch.tsx`, lines 57 and
    62). The 2 px underline of the selected tab (1.84:1 against `--bg`, `Tabs.tsx`, line 158) and the 3 px bar of the
    current navigation entry (1.79:1 against `--surface-2`, `src/shell/NavList.tsx`, line 77) come with a second cue:
    the text colour, and for navigation a pill with a border and an icon in `--accent-text`. Rule: COL-12, provisional
    ([G-14](#g-14-accessibility-target)). Fix, which new apps use: a 1 px `--accent-ring` border on the switch's track
    while it is on (CMP-8).
11. **Radii outside the set.** The checkbox box and the key caps have a 5 px radius (`src/components/ui/Checkbox.tsx`,
    line 59; `Kbd.tsx`, line 9), the highlighted match in a suggestion list 3 px (`Combobox.tsx`, line 67). Rule:
    SPC-5. Fix: `--radius-sm` (4 px).
12. **One icon for two concepts.** `FlaskConical` marks the demo (`src/shell/DemoBanner.tsx`, line 15) and the
    AI-Cockpit's register of proofs of concept (`src/modules/ai-cockpit/ui/pages/PocsPage.tsx`, line 19). Rule: ICO-5.
    Fix: another icon for the register.
13. **A reason that touch users cannot see.** A disabled action shows its reason as a tooltip and as text for screen
    readers only (`src/modules/ai-shared/ui/kit/PermissionButton.tsx`, lines 71 to 89 and 118 to 124); tooltips open
    on mouse hover and keyboard focus, never on touch (`src/components/ui/Tooltip.tsx`, lines 147 to 161). Rule:
    A11Y-15. Fix: on touch screens, show the reason as text next to the action, or open it on a tap.
14. **Search text in the URL.** SG Checker's Groups page puts its search text into the URL (`q`, debounced;
    `src/modules/sg-checker/pages/GroupsPage.tsx`, lines 146 to 161), although the search also matches owner names
    (`docs/CONTRACTS.md`, line 125). lotsee decided so because group names are not personal. Rule: PRV-2. Fix: keep
    the search text in memory, as lotsee's Users page does.
15. **Zoom and reflow not checked.** lotsee's own validation rule names light and dark mode and a width of 390 px
    (`AGENTS.md`, «Validate every change»); reflow at 320 px, 200 % zoom and text spacing are not part of it, so it is
    not known whether lotsee meets them. Rule: A11Y-10. Fix: add them to lotsee's checks.
16. **Raw white.** The switch knob and the text of the danger button are Tailwind's `bg-white` and `text-white`
    (`src/components/ui/Switch.tsx`, line 62; `src/components/ui/Button.tsx`, line 20), raw colours that no token
    names; so are the white icons on `--danger` that mark a rejection in the AI-Cockpit
    (`src/modules/ai-cockpit/ui/approvals/DecisionReceipt.tsx`, line 92;
    `src/modules/ai-shared/ui/kit/ApprovalStages.tsx`, line 40). Rule: PRI-2. Fix: `--knob`, and `--danger-fg` on
    `--danger-strong`.
