# pom+ UX guidelines

UX and UI guidelines for apps that pom+ builds itself. They are the single guiding definition of the look, layout and
feel of these apps, from production applications to the proofs of concept that AI Makers build with coding agents. The
rules are written so that people and coding agents can follow them, and the design tokens make the values
machine-readable.

**Version 0.1.0** of 2 December 2026, derived from the reference implementation lotsee. It is a first version: the
owner still has to answer the questions in [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md), and rules that depend on an answer
are marked «provisional».

## Who it is for

- **Developers** who build or change a pom+ app.
- **AI Makers and their coding agents.** Agents start with [AGENTS.md](AGENTS.md).
- **Reviewers**, who check a change against [checklist.md](checklist.md).

## Scope

The guidelines cover **web applications built in code**, whatever the framework. Whether and how they apply to
low-code platforms (Power Apps, Fabric with Rayfin, and others) is open question
[G-20](OPEN-QUESTIONS.md#g-20-platforms).

They hold rules and values only: no component library, no package to install, no scripts and no CI. Each rule states
behaviour and values without assuming a framework; the reference implementation shows one way to build it.

## How to use it

**People:** read [01 Principles](guidelines/01-principles.md), then the chapter for the work at hand. Before you call a
UI change done, go through [checklist.md](checklist.md).

**Coding agents:** follow [AGENTS.md](AGENTS.md), part A. For a new app, start with its section A.9, «Start a new
app»: the files to copy, the frame, the helpers to write and the rules that are easy to miss.

**Rules** have an id made of the chapter's prefix and a number, such as `COL-3`, and a keyword: MUST, SHOULD or MAY.
A change, a review or a commit message can cite a rule by its id. [AGENTS.md](AGENTS.md) explains the keywords and
«provisional».

## Contents

| Chapter | What it covers | Rule ids |
|---|---|---|
| [01 Principles](guidelines/01-principles.md) | The principles behind every other rule | `PRI` |
| [02 Colour](guidelines/02-colour.md) | Semantic colour tokens, the accent, status tones, contrast | `COL` |
| [03 Typography](guidelines/03-typography.md) | Typefaces, the type scale, figures, truncation | `TYP` |
| [04 Space, shape and elevation](guidelines/04-space-shape-elevation.md) | Spacing, control sizes, radii, borders, shadows, layers | `SPC` |
| [05 Layout](guidelines/05-layout.md) | Breakpoints, the app frame, content width, phones at 390 px | `LAY` |
| [06 Navigation](guidelines/06-navigation.md) | Sidebar, rail, phone navigation, top bar, page titles, deep links | `NAV` |
| [07 Page anatomy](guidelines/07-page-anatomy.md) | Header, actions, toolbar, filters, lists, tables, drawers, dialogs, page states | `PAG` |
| [08 Components](guidelines/08-components.md) | Buttons to gauges and figures, described as behaviour | `CMP` |
| [09 Motion](guidelines/09-motion.md) | Durations, easing, springs, reduced motion | `MOT` |
| [10 Icons](guidelines/10-icons.md) | The icon set, sizes, accessible names | `ICO` |
| [11 Language and formats](guidelines/11-language-and-formats.md) | English and German, tone, Swiss rules, numbers, dates, currency | `LNG` |
| [12 Accessibility](guidelines/12-accessibility.md) | The WCAG target, focus, keyboard, names, live regions | `A11Y` |
| [13 Privacy in the UI](guidelines/13-privacy-in-the-ui.md) | URLs, titles, browser storage, exports, third-party requests | `PRV` |
| [14 Theming](guidelines/14-theming.md) | Light and dark, the first paint, the theme switch | `THM` |
| [15 Branding](guidelines/15-branding.md) | pom+ green, the «by pom+» credit, the family of app marks | `BRD` |
| [16 Demo and simulated data](guidelines/16-demo-and-simulated-data.md) | Demo banner, «What’s real», personas, simulated clock | `DEM` |

Also in this repository:

| File | What it holds |
|---|---|
| [checklist.md](checklist.md) | What to check before a UI change is done, with the rule ids of each item |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | The questions for the owner, each with a recommendation, and the known gaps of the reference implementation |
| [tokens/](tokens/README.md) | The design tokens: three JSON files in the Design Tokens Community Group format and `tokens.css` |
| [assets/](assets) | The pom+ logo for the «by pom+» credit and two app marks as examples ([15 Branding](guidelines/15-branding.md)) |
| [AGENTS.md](AGENTS.md) | Instructions for coding agents: part A for apps, part B for this repository |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

## Tokens

[`tokens/tokens.css`](tokens/tokens.css) holds the tokens as CSS custom properties: the colours and shadows of the
light and the dark theme, and the values that do not change with the theme (typefaces, type scale, spacing, sizes,
radii, layers, durations and easing curves). Copy it into an app unchanged. The JSON files next to it,
[`base.tokens.json`](tokens/base.tokens.json), [`light.tokens.json`](tokens/light.tokens.json) and
[`dark.tokens.json`](tokens/dark.tokens.json), are the source of truth for tools; [tokens/README.md](tokens/README.md)
explains the files, the names and the format.

## Assets

- [`assets/pom-logo.svg`](assets/pom-logo.svg) (follows the system's light or dark mode),
  [`pom-logo-light.svg`](assets/pom-logo-light.svg) and [`pom-logo-dark.svg`](assets/pom-logo-dark.svg): the pom+ logo
  for the «by pom+» credit.
- [`assets/marks/lotsee-ring.svg`](assets/marks/lotsee-ring.svg) and
  [`assets/marks/ai-cockpit-triangle.svg`](assets/marks/ai-cockpit-triangle.svg): the marks of lotsee and the
  AI-Cockpit, two members of the family of app marks.

Outside an app (a README, a slide, a mail), use the files unchanged. Inside an app, draw the pom+ logo as an inline
SVG with the two paths of `pom-logo.svg` and fills from the tokens, so that it follows the theme the person chose
([BRD-2](guidelines/15-branding.md)). Never change a path, recolour or redraw a logo or a mark.

## Conformance

An app that follows the guidelines says so in its README, with the version it follows:

> Follows the pom+ UX guidelines 0.1.0.

Where the app cannot meet a MUST, its README lists the deviation under «Deviations from the pom+ UX guidelines» with
the rule id and the reason ([AGENTS.md](AGENTS.md), A.7).

## Versions

The version follows semantic versioning; [AGENTS.md](AGENTS.md), part B, says which change raises which number. 1.0.0
follows once the owner has answered the open questions. [CHANGELOG.md](CHANGELOG.md) records every version.

## Reference implementations

- **lotsee** (`pomplus/lotsee`, private): the source of these guidelines, as of version 0.6.0 at commit `ffdc458`
  (`ffdc458ab7d03a51fba645ec6e02b5e2ba7b6f9b`, 2 December 2026). Each chapter names, under «Reference implementation»,
  the lotsee files that implement its rules; read them at that commit, because the code moves on. lotsee does not meet
  every rule:
  [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation) lists its known gaps.
- **AI-Cockpit** (`pomplus/ai-cockpit`, private): split from lotsee on 2 December 2026; it starts from lotsee's styles.

## Changes

Who owns this repository and approves changes is open question [G-18](OPEN-QUESTIONS.md#g-18-governance). Until it is
answered, send a proposal to the maintainers at pom+ IT: what should change, the rule ids or tokens it touches, and why.
The repository is private in the `pomplus` organisation; whoever builds a pom+ app, and their coding agent, needs read
access.
