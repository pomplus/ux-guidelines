# Instructions for coding agents

This repository holds the pom+ UX guidelines: rules and design tokens for the look, layout and feel of pom+ apps.

- **Part A** is for agents that build or change a pom+ app, including proofs of concept.
- **Part B** is for agents that edit this repository.

---

## Part A: building or changing a pom+ app

### A.1 Read first

**A new app:** start with [A.9](#a9-start-a-new-app). It lists the files to copy, the frame with and without a
sidebar, the helpers and checks to write and the rules that are easy to miss, so you can build a first screen before
you have read every chapter. Read each chapter when you build the part it covers.

Before any UI work, read in this order:

1. [checklist.md](checklist.md): what «done» means for a UI change.
2. [guidelines/01-principles.md](guidelines/01-principles.md).
3. The chapters for the work:

| The work | Read |
|---|---|
| Any new screen | 02, 03, 04, 05, 12, 14 |
| A page with a list or a table | 05, 06, 07, 08, 12 |
| A dialog or a drawer | 07, 08, 12 |
| A form | 07, 08, 11, 12 |
| Dates, times, ranges, availability | 08, 11 |
| Navigation or the app frame | 05, 06, 15 |
| An app with a single screen | 05 (LAY-10), 06, 15 |
| Any text, number, date or amount | 11 |
| Animation and transitions | 09 |
| Icons | 10 |
| Anything that shows personal data, stores something in the browser or exports a file | 13 |
| Light and dark, the first paint | 14 |
| Logos, marks, the «by pom+» credit | 15 |
| A demo or a proof of concept on simulated data | 16 |

The chapters are the files `guidelines/NN-*.md`; [README.md](README.md) lists them.

### A.2 How the rules work

- **Ids.** Every rule has an id: the chapter's prefix and a number, such as `COL-3` or `NAV-5`. Ids never change. A
  rule that no longer applies stays in its chapter, marked «retired».
- **Keywords** as in RFC 2119 and RFC 8174, and only when written in capitals:
  - **MUST** and **MUST NOT**: required. A change that breaks one is not done, unless the deviation is recorded as A.7
    describes.
  - **SHOULD** and **SHOULD NOT**: the default. Deviate only for a reason you can state, and state it in the change
    summary with the rule id.
  - **MAY**: allowed, not required.
- **«Provisional».** The rule depends on a question the owner has not answered yet; the question's id (`G-1` …
  `G-27`) stands next to it, and [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) explains it. A provisional rule states what to
  do now: follow it as written, and do not record it as a deviation. It may change when the owner decides, so keep the
  choice easy to change (a token, a catalogue entry, one component) rather than repeating it across the code. If a
  provisional rule ever seems to contradict a MUST, the MUST wins, and the contradiction is a defect of these
  guidelines: report it (A.7).
- **Known gaps.** What lotsee does differently from a rule is listed under «Known gaps in the reference» and in
  [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation). A known gap is never a rule:
  build what the rule says.
- **Values.** A chapter's value table quotes the token files. If a table and `tokens/*.tokens.json` ever differ, the
  token files win; report the difference to the person you work for.
- **«Reference implementation».** Each chapter names, under this heading, the files in lotsee (`pomplus/lotsee`, at
  commit `ffdc458`) that implement its rules. Look there to see a rule in code, but the rule text decides. The
  repository is private: if you cannot read it, skip these sections. Every rule, value and text you need is in the
  rules, the tables and the token files.
- **«lotsee-specific, not a pom+ rule».** Notes under this heading describe lotsee only. Do not copy them into other
  apps.

### A.3 Tokens, never invented values

- Copy [`tokens/tokens.css`](tokens/tokens.css) into the app unchanged, or feed the JSON files into the app's token
  pipeline ([tokens/README.md](tokens/README.md)).
- Style only through the semantic tokens: `var(--surface)`, `var(--fg-muted)`, `var(--accent-text)`. Never a raw colour
  value (`#12d268`, `rgb(…)`), never a colour from a framework's palette (`bg-gray-100`, `text-green-600`). Green text
  is always `--accent-text`, never `--accent`.
- Never invent a colour, size, radius, shadow, layer (z-index), duration or easing curve. A value that a chapter's
  table gives is used as given, also where it has no token (the dialog scrim's 160 ms, the 56 px padding of an empty
  state, the 12.5 px of code blocks, the springs of [09 Motion](guidelines/09-motion.md)). Only for a value that no
  table gives, use the nearest token and say so in the change summary.
- A token at a percentage («`--surface-2` at 70 %») is `color-mix(in oklab, var(--surface-2) 70%, transparent)`. It
  counts as the token ([tokens/README.md](tokens/README.md)).

### A.4 Every text in both languages

- Every string a user reads or hears (visible text, accessible names, page titles, tooltips, toasts) comes from the
  app's message catalogue, in English and in German, with the same keys and placeholders in both
  ([11 Language and formats](guidelines/11-language-and-formats.md)).
- Provisional ([G-7](OPEN-QUESTIONS.md#g-7-bilingual-proofs-of-concept)): a proof of concept may start in one language,
  but every string still goes into the catalogue from the first commit, so the second language is a translation, not a
  rewrite.
- Data that people entered (names, reasons, comments) stays as entered.

### A.5 Before you say «done»

1. Go through [checklist.md](checklist.md) item by item. For each item, report how you checked it (screenshots in
   light and dark, at 390 px and on a desktop; a walk with the keyboard; both languages; a test) or «not applicable»
   with the reason.
2. Run the app's own checks (type check, tests, build, linters) and report the exact commands and their results.
3. Never claim a check you did not run. If you could not check something (no browser, no screen reader), say so, so a
   person can check it.

### A.6 Cite rule ids

Name the rule ids in the commit message or the pull request text when a rule drove a decision, and always when you
knowingly break one. For example: «Filters move into a drawer when the page is narrower than 58 rem (PAG-6).»

### A.7 When a rule does not fit

- **A SHOULD does not fit:** deviate and give the reason in the change summary, with the rule id.
- **A MUST cannot be met** (the platform cannot do it, or it conflicts with another MUST): do not work around it
  silently. Meet every other rule, record the deviation in the app's README under «Deviations from the pom+ UX
  guidelines» (rule id, reason, what would fix it), and tell the person you work for.
- **Two rules conflict:** a MUST wins over a provisional rule; otherwise follow the one that protects people
  (accessibility, privacy). Report the conflict either way: it is a defect of these guidelines.
- **A rule is wrong or missing for a whole kind of app:** propose a change to this repository ([README.md](README.md),
  «Changes») instead of inventing a local rule.
- **The app is not a web app built in code** (provisional, [G-20](OPEN-QUESTIONS.md#g-20-platforms)): apply the
  tokens and the rules on language, privacy, branding and demo data; apply layout, navigation and components where the
  platform allows, and record what it does not allow as deviations.

### A.8 Put this into the app's own AGENTS.md

```markdown
## UI
This app follows the pom+ UX guidelines 0.1.0 (https://github.com/pomplus/ux-guidelines).
Before any UI change, read its AGENTS.md and checklist.md. Tokens: tokens/tokens.css, copied unchanged.
```

Write the version the app follows in place of 0.1.0.

### A.9 Start a new app

This section gets a new app to a first screen that follows the guidelines. It names the rules; the chapters hold the
details. lotsee's code is not needed.

**1. Copy and install.**

| What | From | Rules |
|---|---|---|
| `tokens/tokens.css`, unchanged, loaded before the app's own styles | this repository | PRI-2, A.3 |
| Inter and JetBrains Mono as self-hosted variable fonts (`@fontsource-variable/inter`, `@fontsource-variable/jetbrains-mono`) | npm | TYP-1, PRV-6 |
| The head snippet: viewport tag, pre-paint style and script, with the app's own storage keys | [14 Theming](guidelines/14-theming.md#pre-paint-snippet) | THM-3, LAY-12, PRV-11 |
| The two paths of `assets/pom-logo.svg`, inline, filled from `--logo-pom` and `--logo-plus`, for the credit | this repository | BRD-2 |
| Lucide icons, bundled with the app | npm, or the SVG files | ICO-1 |
| The app's mark as its favicon; without a mark, an empty favicon | the maintainers at pom+ IT | BRD-4, BRD-9 |

**2. Build the frame.** With a sidebar, for an app with more than one page:

```text
body
├─ «Skip to content», the first focusable element, leads to main            NAV-9
├─ demo banner, 32 px, scrolls away (only on simulated data)                DEM-1, LAY-4
├─ sidebar from 1024 px: 248 px, or a 72 px rail                            LAY-3, NAV-1, NAV-2
│  ├─ brand row, 56 px: mark or logotype, a link to the start page          BRD-6, BRD-7
│  ├─ navigation entries; the pages of the current area                     NAV-4
│  ├─ Settings, pinned at the bottom                                        NAV-1
│  └─ footer row, 56 px: «by pom+» and the collapse button                  BRD-2
└─ content column, padded by the sidebar's width
   ├─ top bar, 56 px, sticky                                                NAV-5
   │  ├─ below 1024 px: menu button and brand                               NAV-3
   │  ├─ «Area › Page» from 640 px
   │  └─ status slot · environment · theme · language · account or persona  NAV-5, NAV-13
   ├─ main: at most 1400 px; side padding 16 / 24 / 32 px                   LAY-3
   │  ├─ page header: h1, lead, actions                                     PAG-1, LAY-7
   │  └─ sections                                                           PAG-24
   └─ a polite live region that announces page changes                      NAV-9
```

With a single screen (provisional, G-22):

```text
body
├─ «Skip to content» → main                                                 NAV-9
├─ demo banner (only on simulated data)                                     DEM-1
├─ top bar, 56 px, sticky                                                   NAV-5, LAY-10
│  ├─ brand at every width: the mark, or the name in text                   BRD-7, BRD-9
│  └─ environment · theme · language · Settings · account or persona        LAY-10
├─ main: at most 1400 px; side padding 16 / 24 / 32 px                      LAY-3
│  ├─ page header: h1, lead, actions                                        PAG-1
│  └─ sections                                                              PAG-24
└─ footer: «by pom+»                                                        BRD-2, LAY-10
```

Then the parts of a page, as needed: a toolbar with search, filters and sort (PAG-5 to PAG-9), a list or a table
(PAG-26), a detail drawer (PAG-14, PAG-27, PAG-28), dialogs (PAG-15, PAG-16), and every state (PAG-18 to PAG-23,
PAG-29).

**3. Write these helpers and checks.** Each is small, and each guards rules that are easy to break later.

| Helper or check | Rules | Test it against |
|---|---|---|
| A message catalogue in English and German, with a check that both have the same keys, placeholders and plural forms, and no sharp s, straight quotes or “…” | LNG-3, LNG-6, LNG-7 | both catalogues |
| A check that the app's name is spelled as its README defines | LNG-9 | the README |
| Shared helpers for numbers, money, percentages, dates, times, ranges, durations, lists and relative times, in `en-GB` and `de-CH` | LNG-11 to LNG-15, LNG-18, LNG-19 | the «Values» tables of [11](guidelines/11-language-and-formats.md), as test vectors |
| One map from the app's statuses to the tones, listed in its docs | COL-13 | – |
| A check that the colours of the pre-paint style equal the `--bg` tokens | THM-9 | `tokens.css` |
| The list of browser-storage keys in the app's docs | PRV-4, PRV-11 | – |
| For a demo: mock connectors and a test that fails on any network call; a guard against real names in the demo data | DEM-7, DEM-8 | – |

**4. Rules that are easy to miss.**

- Green text or icons in `--accent` instead of `--accent-text` (COL-2).
- A raw colour, or a colour from a framework's palette (PRI-2).
- A string outside the catalogue, often an accessible name, a tooltip or a toast (LNG-3).
- A person's name, sign-in name or mail address in a URL or a page title, or a search over people in the URL (PRV-1
  to PRV-3).
- A missing state: empty, no match, error, an item not found, loading (PAG-18 to PAG-23, PAG-28).
- Screens never looked at in the dark theme or at 390 px (THM-7, LAY-2).
- `100vh` instead of dynamic viewport units (LAY-9).
- Straight quotes, the sharp s, a hyphen for a minus (LNG-6 to LNG-8).
- A second primary button in one region (PAG-3).
- A focus ring that cannot be seen, or a target smaller than 24 px (A11Y-2, A11Y-8).

---

## Part B: editing this repository

### B.1 Language

English with British spelling (colour, behaviour, organisation), in plain and concrete sentences. Identifiers keep the
spelling of CSS and of the token format (`color`). A German example is fine where the rule is about German text.

### B.2 Keep values in sync

A value lives in up to four places: `tokens/*.tokens.json` (the source of truth), `tokens/tokens.css`, the value
tables of the chapters that quote it, and sometimes [checklist.md](checklist.md). Change all of them in the same
change, and add a [CHANGELOG.md](CHANGELOG.md) entry. There is no generator and no CI: compare the files by reading,
or with a throwaway script outside the repository, and say in the change what you compared and how.

### B.3 Rule ids

- Never renumber a rule and never reuse an id. A new rule takes the next free number of its prefix, wherever it sits
  in the chapter.
- A rule that no longer applies keeps its id and its place, marked «(retired in x.y.z)», with one line on why and what
  replaces it.
- [checklist.md](checklist.md) and [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) cite rule ids: update them together with the
  rule.

### B.4 How a chapter is written

Every file in `guidelines/` follows the same template, in this order:

1. The title (`# NN Title`) and a scope line («Scope: … Applies to: …»), optionally followed by a short introduction.
2. «Rules».
3. «Values», where the chapter has values: tables with the same values as the token files. A value without a token
   is the reference's exact value, and the table says that it has no token.
4. «Do / Don’t», optional.
5. «Known gaps in the reference», where lotsee does not meet a rule of the chapter. Every gap is also in the list at
   the end of [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).
6. «Open questions», where the chapter touches one: each question's id and title as in
   [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md), with its recommendation.
7. «Reference implementation»: lotsee files and what to look at.
8. «lotsee-specific, not a pom+ rule», where needed.

A rule reads as below. A rule that depends on an open question adds «· provisional (G-n)» after its keyword; a rule
in [08 Components](guidelines/08-components.md) adds the component's name: `**CMP-1 (MUST) Button.**`.

```markdown
**XYZ-1 (MUST)** Statement. Why: one line.
```

### B.5 Open questions

[OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) is the one list of open questions. Never decide one yourself. When the owner
answers: record the answer and its date there, change the rules and tokens it affects, remove «provisional» from them,
and add a [CHANGELOG.md](CHANGELOG.md) entry.

### B.6 Versions and the changelog

Every change gets a [CHANGELOG.md](CHANGELOG.md) entry and a new version, following semantic versioning:

| From 1.0.0 | Raises |
|---|---|
| A new or stricter MUST or MUST NOT; a token removed or renamed | major |
| A new SHOULD or MAY; a looser or retired rule; a new token or chapter; a changed token value | minor |
| Wording, examples and references that change no rule and no value; corrections | patch |

Before 1.0.0, a change that would raise the major version raises the minor version, and every other change raises the
patch version.

### B.7 Examples and privacy

- Examples are fictional: invented people and teams such as «Anna Muster» or «Team Alpha». Never a real person's
  name, sign-in name (UPN), mail address or employee code, never customer data, never a screenshot with real data.
- The reference implementation's comments and demo data name real pom+ employees. Never copy them.

### B.8 Concept documents

Never copy pom+ concept documents, or text from them, into this repository. Write rules in your own words, from the
behaviour of the reference implementation.

### B.9 Scope

Guidelines and values only: no component code, no package, no scripts or generators, no CI, no wiki and no issue
templates. The owner wants the repository to stay simple.

### B.10 References to lotsee

Point to `pomplus/lotsee` at the commit the chapter names (0.1.0: `ffdc458`), with the path and what to look at. To
move a chapter to a newer lotsee commit, check every path and line it cites at that commit.

### B.11 Assets

Logos and marks are copies of their source files and are never edited by hand. [CHANGELOG.md](CHANGELOG.md) names the
source of each file.

### B.12 Files

Markdown, JSON, CSS and SVG in UTF-8 with LF line endings; `.gitattributes` keeps them LF on every machine. One
chapter per file, each short enough to read on its own: aim for about 300 lines (08 Components is longer, because it
covers every component).
