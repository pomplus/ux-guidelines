# Changelog

Every version of the pom+ UX guidelines. Versions follow semantic versioning as [AGENTS.md](AGENTS.md), part B,
describes.

## 0.1.0 — 2026-12-02 · the first version, derived from lotsee

The first version of the guidelines, extracted on 2 December 2026 from the reference implementation lotsee 0.6.0 at
commit `ffdc458` (`pomplus/lotsee`, private). It replaces the one-line German README of the repository's initial
commit.

### Guidelines

- Sixteen chapters in `guidelines/`, from 01 Principles to 16 Demo and simulated data, with 233 rules. Every rule has a
  stable id (prefixes `PRI`, `COL`, `TYP`, `SPC`, `LAY`, `NAV`, `PAG`, `CMP`, `MOT`, `ICO`, `LNG`, `A11Y`, `PRV`,
  `THM`, `BRD`, `DEM`), a keyword (MUST, SHOULD, MAY) and a one-line reason. Rules that depend on an open question are
  marked «provisional» and state what a new app does until the question is answered. Scope: web applications built
  in code.
- `checklist.md`: 21 checks for any UI change, each with the ids of its rules, and a report template.
- `OPEN-QUESTIONS.md`: the questions G-1 to G-27 for the owner, each with facts, a recommendation and the rules it
  affects. It also lists sixteen known gaps of lotsee against the rules, each with a proposed fix; the chapters name
  the gaps that concern them under «Known gaps in the reference».
- `AGENTS.md`: part A for coding agents that build or change a pom+ app, with a quick start for a new app (A.9); part
  B for agents that edit this repository.
- `README.md` in English.
- `.gitattributes` keeps the line endings LF.

### Tokens

- `tokens/base.tokens.json`, `tokens/light.tokens.json` and `tokens/dark.tokens.json` in the format of the W3C Design
  Tokens Community Group: **Format Module 2025.10** (Final Community Group Report of 28 October 2025) with the
  **Color Module 2025.10**. The light and the dark file have the same token paths.
- Colours and shadows are those of lotsee's `src/styles/index.css` (the light block and the two identical dark
  blocks), without lotsee's own `--seg-*` palette. Three colour roles are not in lotsee's style sheet, each the same in
  both themes: `color.knob` names the white of lotsee's switch knob, and `color.danger-strong` and `color.danger-fg`
  are provisional (G-1), the fill and text of a danger button that reaches 4.5:1. The other values (type scale,
  spacing, control and frame sizes, radii, layers, durations, easing curves, breakpoints) are the ones lotsee's
  components use, checked in its code.
- `tokens/tokens.css`, derived from the JSON files by hand: the colours and shadows under lotsee's names, the
  theme-independent values as custom properties (`--font-*`, `--space-*`, `--size-*`, `--radius-*`, `--z-*`,
  `--duration-*`, `--easing-*`), and lotsee's base rules (page colours and font features, the theme switch in one
  frame, text selection, the focus outline, scrollbars, monospace features, reduced motion).
- Where the format or the reference forced a choice (font features are not tokens, letter spacing is a number in em,
  pixels instead of rem, no resolver document, no Tailwind adapter), [tokens/README.md](tokens/README.md) says so.
- Three sizes of the type scale have no token yet: 12.5 px for code blocks and 9 and 10 px for the initials in small
  avatars ([03 Typography](guidelines/03-typography.md)).

### Assets

Copied unchanged from lotsee at `ffdc458`:

| File | Source in lotsee |
|---|---|
| `assets/pom-logo.svg` | `public/pom-logo.svg` |
| `assets/pom-logo-light.svg` | `public/pom-logo-light.svg` |
| `assets/pom-logo-dark.svg` | `public/pom-logo-dark.svg` |
| `assets/marks/lotsee-ring.svg` | `public/favicon.svg` |
| `assets/marks/ai-cockpit-triangle.svg` | `src/modules/ai-cockpit/brand/icon.svg` |

### Trial with a sample app

Before release, a coding agent that had not seen the guidelines used them to plan a sample app (a tool for booking
meeting rooms) and reported 25 gaps. Closed in 0.1.0:

- **«Provisional» means one thing.** A provisional rule states what a new app does now; what lotsee does differently
  is a known gap, never the rule ([AGENTS.md](AGENTS.md), A.2; [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md)). So the danger
  button uses the new provisional tokens (CMP-1); text fields get the focus ring of every other control (CMP-3);
  COL-11, now a MUST and still provisional (G-2), states the accepted exception for the resting boundary of form
  controls, and A11Y-7 names it; a switch that is on gets a 1 px `--accent-ring` border (CMP-8, provisional G-14).
- **From the reference implementation** (lotsee at `ffdc458`): list or table (PAG-26); actions in a drawer and in rows
  (PAG-27); an item that is not found (PAG-28); the filter drawer applies at once and opens from the right (PAG-6);
  a table row as a card, and the width at which a table switches (PAG-12); when a reason is required (PAG-16); the
  colours of the empty state's tile (PAG-18); date fields (CMP-32); the environment switcher (CMP-35); an app's own
  statuses mapped onto the tones (COL-13); a German form for descriptive names (LNG-9); dates and times in the
  device's time zone (LNG-19); phones, touch screens and the viewport tag (LAY-12, THM-3, A11Y-16); closing a drawer
  that a link opened (NAV-8); searches over things that are not people (PRV-2); names of storage keys (PRV-11); the
  pom+ logo inside an app (BRD-2, README); 16 px card padding below 640 px (SPC-3); a simulated now with the time of
  day (DEM-5); the icons for dates, waiting, history and environments ([10 Icons](guidelines/10-icons.md)); spinner
  sizes within the icon scale (CMP-22); the CSS form of a token at a percentage
  ([02 Colour](guidelines/02-colour.md), [tokens/README.md](tokens/README.md)); what each width threshold is measured
  on ([05 Layout](guidelines/05-layout.md)).
- **New open questions**, each with provisional rules that follow its recommendation: G-21 times and availability
  (CMP-33, CMP-34), G-22 single-screen apps (LAY-10, which depended on G-20 before), G-23 time zones of places
  (LNG-20), G-24 text size of fields on touch screens (LAY-13), G-25 Back and dialogs (NAV-14), G-26 loading delay
  (PAG-29), G-27 images (CMP-36). G-5 now also asks where a proof of concept ends and which favicon an app without a
  mark shows (BRD-9), and names whom to ask for a shape; G-14 covers the switch; G-15 speaks of touch screens.
- **Formats** (LNG-18): dates with a weekday, time ranges, ranges across days and durations, in both languages.
- **AGENTS.md:** section A.9, «Start a new app»: the files to copy, the frame with and without a sidebar, the helpers
  and checks to write, and the rules that are easy to miss. One rule for values without a token (A.3), which 04 Space
  and 09 Motion now follow. The «Reference implementation» sections are optional for agents without access to lotsee.
- `checklist.md` cites the new rules in its 21 items.

### Checks

For the first draft, run on 2 December 2026 with throwaway scripts outside the repository, against the frozen copy of
lotsee at `ffdc458`:

- **Tokens.** The three JSON files parse. All 168 tokens (102 in the base file, 33 in each theme file) have a type and
  a value in the shapes of the 2025.10 format (names, types, value shapes and references checked against the rules of
  the specification; no third-party validator). The light and the dark file have the same 33 paths. The CSS derived
  from the JSON files equals `tokens.css`: the 95 theme-independent custom properties, the light block and the two
  identical dark blocks; the colour blocks equal lotsee's `src/styles/index.css` without `--seg-*`. Every custom
  property and token path that the Markdown files name exists, except the tokens G-1 and G-2 propose.
- **Values.** The theme-independent token values were compared with lotsee's components (a script for the control and
  frame sizes, the durations, the easing curves and the fourteen layers; the type scale, radii, spacing and icon sizes
  by reading the component classes). The values the chapters quote were compared with the cited component, shell and
  kit files by reading them; where a chapter and the code differ, the chapter follows the code.
- **References.** Every lotsee path the repository cites exists at `ffdc458`, and every cited line number lies within
  its file.
- **Contrast.** Every ratio in the chapters, in `OPEN-QUESTIONS.md` and in the token descriptions was computed again
  with the WCAG 2.x formula; a translucent colour is composited over its ground without rounding.
- **Rules.** 215 rule ids, each unique, with no gaps in the numbering of a prefix; every rule has a keyword and a
  reason, and every rule id cited anywhere in the repository is defined.
- **Links.** Every relative link and anchor in the Markdown files resolves (anchors as GitHub derives them from
  headings).
- **Assets.** The five files are byte-identical to their sources.
- **Language.** No sharp s; curly quotes only where a rule names them; no American spelling in the prose; German only
  in quoted examples.
- **Privacy.** Every file was searched for the 30 person names of lotsee's demo seed and for their 61 name parts of
  three or more letters: no full name occurs, and the only part found is a German preposition in quoted German
  labels. The only mail address is the fictional `anna.muster@example.com`.
- **Concept documents.** No text comes from concept documents. A search for the phrase, in English and in German,
  finds it only in the rule never to copy them ([AGENTS.md](AGENTS.md), B.8), in a note that the AI-Cockpit's open
  points refer to documents kept outside every repository, and in this entry.

After the trial, run again on 2 December 2026 with throwaway scripts outside the repository, against the same frozen
copy:

- **Rules.** 233 rule ids, each unique, with no gaps in the numbering of a prefix, each in the chapter of its prefix;
  every one of the 949 mentions of a rule id in the repository names a defined rule. The 27 open questions each have
  a heading and a row in the table, and each of the 220 mentions of a question names one of them.
- **Links.** All 320 relative links and their anchors resolve (anchors as GitHub derives them from headings).
- **Tokens.** The three JSON files parse: 174 tokens (102 in the base file, 36 in each theme file), and the light and
  the dark file have the same paths. Every colour token equals its custom property in `tokens.css` (the light block and
  both dark blocks, which are identical), and so do the 95 theme-independent tokens that have one. Every custom
  property that the Markdown files name exists, except the proposed `--border-control` (G-2) and names the text
  mentions on purpose (lotsee's own, other kits').
- **References.** All 407 lotsee paths that the repository cites exist at `ffdc458`, and all 552 line numbers cited
  right after a path lie within its file. The new references were read at the lines they cite.
- **Values.** The new contrast ratios were computed with the WCAG 2.x formula (6.15 and 5.28 for the danger button,
  3.24 against the dark `--bg`, 4.18 for the switch's border). The forms of LNG-18 and LNG-20 were computed with
  Node.js 24.20 (ICU 78.3, CLDR 48), thin spaces included. The CSS form of a token at a percentage was compiled with
  Tailwind 4.3.3, the version lotsee uses.
- **Assets.** The five files are still byte-identical to their sources.
- **Language.** No sharp s; curly quotes only where a rule names them; no American spelling from a list of common
  ones in the prose (the house term «dialog» is the ARIA role's name).
- **Privacy.** Every file was searched for the 30 person names of lotsee's demo seed and for their 61 name parts of
  three or more letters: no full name occurs, and the only part found is a German preposition in quoted German labels.
