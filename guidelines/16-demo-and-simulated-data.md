# 16 Demo and simulated data

Scope: how an app, a PoC or a single screen shows simulated or sample data: the demo banner, the «What’s real» panel,
open points, personas, the simulated clock, demo controls and who may appear in demo data. Applies to: every pom+ app
or PoC that shows simulated or sample data.

## Rules

**DEM-1 (MUST)** A screen that shows simulated or sample data says so all the time, on every page: a 32 px banner
above the top bar in warning tones (`--warning-soft` background, `--warning-text`, a hairline border of `--warning` at
25 %), a flask icon, the text «Demo – simulated data» and a button «What’s real, what’s simulated» («What’s real?» on
phones). In German: «Demo – simulierte Daten», «Was ist echt, was simuliert?», «Was ist echt?». The banner is a named
region and scrolls away with the page; the sticky top bar keeps its height ([LAY-4](05-layout.md)). Why: a convincing
demo without a label gets mistaken for real data ([PRI-9](01-principles.md)).

**DEM-2 (MUST)** The banner's button opens the panel «What’s real, what’s simulated» (a drawer) with four parts:
**Real** (what the demo proves: the rules, the calculations, the screens), **Simulated** (per area, what is invented
and where it comes from), **Connectors** (each external system: what the mock does now, «Later: …» the real system it
will call, and a «Demo» badge) and a **privacy note** (where the data lives, what leaves the browser). The same panel
opens from the environment switcher and from the start page. Why: people decide what a demo proves only when they
know what is real in it.

**DEM-3 (MUST)** A point that is not decided yet is marked where it shows: a small dashed amber pill «not decided ·
K-08» («nicht entschieden · K-08»), with the tooltip «Open point K-08: not decided yet». The pill carries the id only;
what the point is about stays in the project's documents. Why: an open question that looks settled gets built on.

**DEM-4 (SHOULD)** A demo with roles offers «View as …» («Ansicht als …») in the top bar: a menu of the demo personas,
each with an initials avatar, a name and a role line, and a hint that switching shows each role's screens. A screen
the current persona may not open names the reason and offers the personas who may, as one-click «View as …» buttons.
Why: a role-based demo is only convincing if every role can be shown in a click.

**DEM-5 (MUST)** Simulated time is visible and consistent. Where dates matter, the simulated «now» is shown with the
demo controls (DEM-11), with the `CalendarDays` icon, as precisely as the demo works: the month and its day in a demo
that runs by month (lotsee: «November 2026 · day 20 of 30», German «November 2026 · Tag 20 von 30»), the date and the
time of day where times matter, in the format of LNG-13 («20 Nov 2026, 14:05» / «20. Nov. 2026, 14:05»). Relative
dates and times count from the simulated now, never from the real clock ([LNG-14](11-language-and-formats.md)), and
figures from a simulated provider carry what they cover: «as of 20 Nov 2026, 04:00» («Stand 20. Nov. 2026, 04:00»), or
«as of 20/11/2026» for a whole day. Why: a demo that mixes the real and the simulated time contradicts itself.

**DEM-6 (SHOULD)** «Reset demo data» is offered in the demo controls, in Settings and on the error page. In the demo
controls and in Settings a dialog first says what goes back to the start; on the error page the button resets at
once. A reset returns everything to the seed. Why: a presenter needs a clean start in one click, and an error in a
demo must never leave it broken.

**DEM-7 (MUST) · provisional (G-19)** People in demo and sample data are fictional by default: invented names («Anna
Muster», «Ben Beispiel», «Team Alpha»), no real sign-in names, mail addresses or employee codes. Real people appear only
with the owner's explicit, recorded decision for that app, then with the least data the demo needs, and the «What’s
real» panel says so. A good guard is a test that checks generated data against a list of real names kept as hashes, so
the names themselves never enter the repository. Why: a demo is copied, screenshotted and shown to people outside the
team.

**DEM-8 (MUST)** Every external system sits behind a replaceable connector, and a demo uses mock connectors that are
deterministic and make no network calls; a test fails if a mock calls the network. Why: the demo then works offline,
gives the same result every time, and can be switched to the real system one connector at a time.

**DEM-9 (SHOULD)** A PoC's README says what is real and what is simulated, under the same headings as the panel
(Real, Simulated, Connectors). Why: the README is read by people who never open the app.

**DEM-10 (MUST)** The environment is always visible: the frame shows whether the app runs on simulated data or on real
data, in the banner (DEM-1) and in the environment switcher ([CMP-35](08-components.md): «Simulated data · no
sign-in» against «Real data · Microsoft sign-in»). A demo and a live environment never share stored state. Why: a
person must never wonder whether an action changes real data.

**DEM-11 (SHOULD)** Demo controls (moving the simulated clock, simulating events, reset) live in one clearly labelled
place («Demo controls»), apart from the app's own actions, and say after each action what it changed. Why: a presenter
must see what a control did, and an audience must never mistake a demo control for a feature.

**DEM-12 (SHOULD)** A demo may keep its simulated state in the browser so that a reload does not lose it: one slot per
demo environment, holding the seed and what was done in the demo, never data of a live environment. The slot reseeds
itself when the seed changes and on reset, and it is listed among the app's storage keys
([PRV-4](13-privacy-in-the-ui.md)). Why: a presenter can reload or come back the next day without starting over.

## Values

| Element | Value | lotsee |
|---|---|---|
| Banner | 32 px tall (`size.demo-banner`), above the top bar; `--warning-soft` background, border `--warning` at 25 %; text 12 px, weight 500, `--warning-text`; flask icon 14 px; content as wide as `main` (1400 px) | `DemoBanner.tsx` 13–28 |
| Banner contrast | `--warning-text` on `--warning-soft`: 4.96:1 light, 9.37:1 dark (over `--bg`) | computed |
| «What’s real» panel | drawer, medium width (`size.drawer.md`: 448 px from 640 px, full width below) | `DemoInfoDrawer.tsx` 60, `Drawer.tsx` 28–33 |
| Open-point pill | 20 px tall, 11 px, weight 500; dashed border `--warning` at 50 %; `--warning-soft` at 60 %; `--warning-text`; `CircleHelp` 12 px | `Figures.tsx` 114–132 |
| Simulated now | by month: «{month} · day {day} of {days}» / «{month} · Tag {day} von {days}»; where times matter: the date and time of LNG-13 | `MonthChip.tsx`, `kit/en.ts` 110–113 |
| «As of» stamp | «as of {dateTime}» / «Stand {dateTime}», 12 px, `--fg-subtle`, in `<time>` | `Figures.tsx` 99–112 |
| Personas menu | label «View as …», initials avatar, name, role line, hint | `PersonaSwitcher.tsx` 14–60 |

### The «What’s real» panel

| Part | Content | Example from lotsee |
|---|---|---|
| Real | What the demo proves | «The rules, calculations and screens.» |
| Simulated | Per area: what is invented, where it comes from | «Fictional security groups with owners, members and Conditional Access policies, generated in the browser.» |
| Connectors | Per external system: the mock now, «Later: …» the real system, a «Demo» badge | «Directory: People, profiles and groups from the seed. Later: Microsoft Graph (Entra ID)» |
| Privacy | Where the data lives; what leaves the browser | «Nothing leaves your browser.» |

## Do / Don’t

| Do | Don’t |
|---|---|
| «Demo – simulated data» above every simulated page. | A demo label only on the start page. |
| «Anna Muster, Team Alpha» in the seed. | A colleague's real name «because it looks realistic». |
| «not decided · K-08» next to the figure the open point affects. | A placeholder figure that looks final. |
| Count «in 10 days» from the simulated today. | Mix the real date and the simulated date on one screen. |
| A mock connector that reads the seed. | A mock that calls a public test API. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-19 Real people in demos.** Make «fictional by default, real people only by a recorded owner decision» the rule?
  Recommendation: yes. lotsee follows it: SG Checker's demo directory is fictional, and the AI-Cockpit's personas are
  real pom+ employees by the owner's decision.
- **G-20 Platforms.** Do these rules bind demos built with low-code tools as well? Recommendation: yes; the banner, the
  panel and fictional data work on any platform.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- DEM-1: `src/shell/DemoBanner.tsx`; `src/shell/AppShell.tsx` lines 84–85 (the banner above the top bar);
  `src/i18n/namespaces/shell/en.ts` lines 65–70 and `de.ts` lines 64–69.
- DEM-2: `src/shell/DemoInfoDrawer.tsx` (Real, Simulated, Connectors, privacy); `src/shell/demoInfo.ts` (opened from the
  banner, the tenant menu and the start page); `src/shell/TenantSwitcher.tsx` lines 37–40;
  `src/shell/home/CurrentTenantCard.tsx` line 58; `src/i18n/namespaces/shell/en.ts` lines 71–136.
- DEM-3: `src/modules/ai-shared/ui/kit/Figures.tsx` lines 114–132 (`OpenPoint`);
  `src/modules/ai-shared/i18n/kit/en.ts` lines 114–117.
- DEM-4: `src/shell/PersonaSwitcher.tsx`; `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 236–301 (`AccessDenied`:
  the reason and the personas who may open the screen).
- DEM-5: `src/modules/ai-shared/ui/kit/MonthChip.tsx`; `src/modules/ai-shared/ui/kit/Figures.tsx` lines 74–112
  (`DemoDate` counts from the demo's today, `AsOf`); `src/modules/ai-shared/domain/clock.ts` lines 1–22 (the seed
  shifted so that the demo's today is the 20th of the current month).
- DEM-6: `src/shell/RouteErrorBoundary.tsx` lines 26–28 and 84–88 (reset on the error page);
  `src/modules/ai-shared/ui/demo/DemoControls.tsx` and `src/modules/ai-cockpit/chrome/SettingsCards.tsx` lines 109–117
  (reset after a confirmation); `src/modules/ai-shared/i18n/demo/en.ts` lines 66–73.
- DEM-7: `src/modules/sg-checker/data/fictionGuard.ts` (real surnames and mail domains as truncated SHA-256 hashes);
  `AGENTS.md`, «Rules» (the SG Checker demo directory is fully fictional); `docs/CONTRACTS.md` lines 398–401 (the
  AI-Cockpit's people: name, Practice and role only; no mail, UPN, employee id or manager);
  `src/i18n/namespaces/shell/en.ts` lines 78–79 (the panel says so).
- DEM-8: `docs/CONTRACTS.md` lines 218–245 («Demo modules: connectors») and 402–403 (a test stubs `fetch` and fails
  if a mock uses it); `src/modules/ai-shared/connectors/`.
- DEM-10: `src/shell/TenantSwitcher.tsx` lines 26–52; `src/i18n/namespaces/shell/en.ts` lines 52–59;
  `docs/CONTRACTS.md` lines 393–397 (the demo store never keeps a live tenant).
- DEM-11: `src/modules/ai-shared/ui/demo/DemoMenu.tsx` lines 1–5 and `DemoControls.tsx` lines 1–6 (the demo date in a
  chip, the controls in a popover or a bottom sheet, «what changed» after each action).
- DEM-12: `docs/CONTRACTS.md` line 200 (`lotsee.aiCockpit.v1`) and lines 393–397;
  `src/modules/ai-shared/state/store.ts`.

## lotsee-specific, not a pom+ rule

- The mock tenant «pom+ (Demo)», «Explore the demo» on the start page, and the demo clock that starts on the 20th of
  the current month and moves only with the demo controls.
- The ids of open points (`K-01`, `K-08` …) refer to the AI-Cockpit's concept documents, which stay outside every
  repository.
- The AI-Cockpit's personas are real pom+ employees by the owner's decision (`AGENTS.md`, «Privacy»); its next step
  replaces them with a connection to the real directory. Under DEM-7 this is a recorded exception, not a pattern to
  copy.
