# 01 Principles

Scope: the ideas behind every other chapter; read this one first. Applies to: all pom+ apps (web apps built in code;
other platforms where the platform allows, see G-20 below).

Keywords follow RFC 2119 and RFC 8174, and only in capitals: **MUST** is required; **SHOULD** is the default, and a
deviation needs a stated reason; **MAY** is optional. A rule marked «provisional (G-n)» depends on an open question for
the owner (listed under «Open questions» in its chapter) and may change when it is answered; until then it states what
to do, so follow it as written. Rule ids never change and are never reused.

## Rules

**PRI-1 (MUST)** Calm and dense, not decorative. Neutral greys carry the interface; pom+ green marks only what matters:
the primary action, keyboard focus, the current place and success. Why: when green is rare, people find the next step
and the current place at a glance. Details: [COL-3](02-colour.md).

**PRI-2 (MUST)** Style only with the semantic tokens of this repository (`tokens/tokens.css` or the
`tokens/*.tokens.json` files): never a raw colour value, never a framework's palette colour such as `gray-100` or
`green-600`. Why: semantic tokens switch with the theme, so light and dark mode keep working and every app looks
related. Details: chapters 02 to 04 and [14 Theming](14-theming.md).

**PRI-3 (MUST) · provisional (G-7) for PoCs** Every screen exists in English and German, and no user-visible string is
hard-coded: visible text, accessible names, page titles, tooltips and toasts all come from a message catalogue. Why: a
string outside the catalogue is the one that stays English in the German interface; a catalogue makes the second
language a translation, not a rewrite. Details: [11 Language and formats](11-language-and-formats.md).

**PRI-4 (MUST)** It works at 390 px and with the keyboard alone: nothing on a page scrolls sideways, nothing is cut off,
and every action can be reached and operated without a mouse. Why: phone and keyboard users are ordinary users, and
both failures are cheap to prevent and expensive to fix later. Details: [LAY-2](05-layout.md) and
[12 Accessibility](12-accessibility.md).

**PRI-5 (MUST)** Never fail the whole screen. A missing permission, a failed call or a part that breaks degrades with a
visible, translated message, and the rest keeps working: load warnings next to the data, a broken slot of the frame
that disappears, a page error inside the frame instead of a blank window. Why: a partial answer with an honest note is
more useful than an empty page. Details: [PAG-20 and PAG-23](07-page-anatomy.md).

**PRI-6 (MUST)** Honest figures. A value that is not in force never looks as if it were: a planned limit is drawn
dashed and labelled «not enforced», an estimate is marked as an estimate, and data copied from another system shows
the time it covers («as of …»). Why: people act on what they see, and a figure that looks more certain than it is
leads to wrong decisions. Example: the AI-Cockpit draws a provider limit that is not set as a dashed marker with «Not
enforced at the provider» ([CMP-24](08-components.md)).

**PRI-7 (MUST)** Private by default. Business and personal data stays in memory: no person's name, sign-in name or
mail address appears in a URL or a page title, and none is written to browser storage or a log unless the app
documents it as an exception. Why: URLs, titles and storage leak into history, bookmarks, screenshots and support
tickets. Details: [13 Privacy in the UI](13-privacy-in-the-ui.md).

**PRI-8 (SHOULD)** Motion is fast, calm and purposeful: it shows where something came from or went, it never blocks
input, and it always honours the reduced-motion setting. Why: motion that explains helps; motion that decorates costs
time and makes some people unwell. Details: [09 Motion](09-motion.md).

**PRI-9 (MUST)** Simulated is labelled as simulated. A screen that shows sample or simulated data says so, permanently
and on every page. Why: a convincing demo that is not labelled gets mistaken for real data. Details:
[16 Demo and simulated data](16-demo-and-simulated-data.md).

**PRI-10 (SHOULD)** The domain decides, the UI explains. An action the person may not take stays visible but disabled,
with the reason; the rule itself lives in the domain code and is checked again when the action runs. Why: a hidden
button teaches nothing, a disabled one with its reason tells people what to do instead. Details:
[PAG-4](07-page-anatomy.md).

**PRI-11 (MUST)** One look across pom+ apps. Use the tokens, the app frame and the component behaviour of these
guidelines before inventing anything; a new pattern is the exception, and the app's documentation says why it was
needed. Why: these guidelines exist so that pom+ apps look, lay out and feel the same; every local invention makes the
next app look less related.

**PRI-12 (SHOULD) · provisional (G-14)** Aim for WCAG 2.2 level AA. Where the reference implementation falls short,
these guidelines say so openly instead of copying the gap ([02 Colour, «Known gaps in the
reference»](02-colour.md#known-gaps-in-the-reference)). Why: AA is the level accessibility standards commonly require,
and it covers contrast, keyboard use and screen readers in one target.

## Do / Don’t

| Do | Don’t |
|---|---|
| One green primary button per region; everything else neutral. | Green section backgrounds, green headings, green decorative icons. |
| A disabled «Approve» button whose tooltip and accessible description say «Not available: only the team lead approves». | Hide the button and leave people looking for it. |
| Show three of four data sources with the note «1 source could not be loaded». | Replace the whole page with an error because one call failed. |
| `?project=prj-0042` in the URL. | `?owner=anna.muster@example.com` in the URL. |
| «Demo – simulated data» above every simulated screen. | Realistic sample data with no label. |
| A value from the tokens or a chapter's table; where none fits, the nearest token, named in the change summary. | Invent a colour, size, radius, shadow or duration for one screen. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-7 Bilingual proofs of concept.** Must every proof of concept ship English and German from day one? And is
  French (for Romandie) needed? Recommendation: MUST for apps used beyond their own team; a PoC MAY start in one
  language but MUST keep every string in a catalogue from the start (LNG-3), so that the second language is a
  translation. No French for now; the catalogues leave room for it.
- **G-14 Accessibility target.** Is WCAG 2.2 AA the target for every pom+ app? Recommendation: yes.
- **G-20 Platforms.** Which platforms must these rules cover besides web apps built in code (Power Apps,
  Fabric/Rayfin, Streamlit, Office add-ins)? Recommendation: the tokens and the rules on language, privacy, branding
  and demo data apply everywhere; layout, navigation and components are binding for web apps and apply «where the
  platform allows» elsewhere.

## Reference implementation

lotsee at commit `ffdc458` (private repository `pomplus/lotsee`). Files under `src/modules/ai-cockpit/` and
`src/modules/ai-shared/` were moved in the split of 2 December 2026 (to `pomplus/ai-cockpit`, or within lotsee to
`src/modules/infra-lifecycle/`); read them at `ffdc458`.

- `AGENTS.md`, section «Rules»: semantic tokens only, accent «sparingly», bilingual UI, privacy, «degrade with a
  translated load warning»; section «Validate every change»: light and dark mode at 390 px.
- `src/styles/index.css` lines 5–11 (the theme model) and 43–58 (how the accent and the focus ring are meant to be
  used).
- `docs/ARCHITECTURE.md`, «Shell» (errors never blank the app) and «Presentation rules» (a figure that is not in force
  never looks enforced).
- `src/modules/ai-shared/ui/kit/PermissionButton.tsx` lines 1–12: disabled with a reason, checked again by the use case.
- `src/shell/DemoBanner.tsx`: the permanent demo label.
- `src/lib/motion.ts` line 3: «fast, calm, purposeful».

## lotsee-specific, not a pom+ rule

- lotsee's documented exceptions to PRI-7 (exemptions stored by group id, the demo state of its simulated tenant, a
  builder draft kept for one browser tab) are listed in its `docs/CONTRACTS.md`, section «Storage keys». Each app
  decides and documents its own.
