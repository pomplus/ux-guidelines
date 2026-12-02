# 15 Branding

Scope: pom+ green, the «by pom+» credit, the family of app marks, logotypes, brand slots and splash screens.
Applies to: all pom+ apps; marks and logotypes to apps that have their own (G-5).

## Rules

### pom+ green and the credit

**BRD-1 (MUST) · provisional (G-4)** pom+ green is `#12d268`: the token `--logo-plus` and the fill `--accent`. Inside
logos and marks it is exempt from text contrast, like the plus of the pom+ logo (2.01:1 on white); as text or as an
icon that carries meaning, use `--accent-text` ([COL-2](02-colour.md)). Never tint, darken or replace it inside a logo
or mark. Why: one exact green is what makes pom+ apps recognisable as a family.

**BRD-2 (MUST)** Every pom+ app shows the credit «by pom+» («von pom+» in German): the word in 12 px `--fg-subtle`,
followed 6 px later by the pom+ logo 14 px tall. It sits in the app's frame (the sidebar footer, or the footer of a
single-screen app), in the phone navigation, in the app's About section and on a splash screen if there is one. Inside
the app, the logo is an inline SVG with the two paths of `assets/pom-logo.svg` (`viewBox="0 0 1454 394"`): the path
of class `pom` filled with `var(--logo-pom)`, the path of class `plus` with `var(--logo-plus)`, so that it follows the
theme the person chose (THM-6). Copying the paths and taking the fills from the tokens is how the asset is meant to be
used, not an edit of it; never change a path, recolour, stretch or retype the logo. The files in `assets/` serve
outside the app (a README, a slide, a mail): `pom-logo.svg` follows the system's light or dark mode,
`pom-logo-light.svg` and `pom-logo-dark.svg` are fixed. The logo's accessible name is «pom+», so a screen reader
reads «by pom+». Why: people see at once who built the app and whom to ask.

### App marks and logotypes

**BRD-3 (MUST) · provisional (G-5)** An app's mark is one member of a family: a single simple geometric outline on a
16-unit grid, stroke 2.8 units, in pom+ green `#12d268`, no fill, no background, round joins, filling 14 to 15 units of
the grid. Members today:

- lotsee: the **ring**, `circle cx 8 cy 8 r 5.6`, 14 units across with 1 unit of air on every side;
- AI-Cockpit: the **triangle** with rounded corners, `M8 2.4 L14.1 12.97 L1.9 12.97 Z`, 15 units wide, because a
  triangle reads smaller than a circle of the same width.

A new app gets a new shape from the owner of these guidelines (for example a square, a diamond or a hexagon); until
G-18 names that owner, ask the maintainers at pom+ IT ([README.md](../README.md), «Changes»). A shape is never reused.
Why: one construction makes every app recognisably pom+, and one shape per app tells them apart in a row of tabs.

**BRD-4 (MUST) · provisional (G-5)** The mark is the app's icon at every size: favicon, browser tab, bookmark,
shortcut; one drawing from 16 px up, never a second, more detailed drawing for large sizes. A proof of concept has no
mark (BRD-9); an app counts as a proof of concept until people outside the team that builds it use it for their work,
the same line as for both languages (G-7). Why: one picture is recognised faster than two, and marks are kept for
apps that last.

**BRD-5 (SHOULD) · provisional (G-6)** An app's logotype is its name outlined from Azeret Mono Medium (weight 500),
with the mark in place of one letter (lotsee: the o; AI-Cockpit: the A); letters in `--logo-pom`. Minimum height
18 px (below, use the mark); clear space half the x-height on every side. Never set the logotype as live text: it is
outlines in SVG, and the font (SIL Open Font License 1.1) is only an input of the build, never shipped. Why: outlines
look the same everywhere and need no font download.

**BRD-6 (MUST)** A logo inside a link is decorative (hidden from assistive technology), and the link carries the name:
«lotsee home». A logo that stands alone is an image named with the app's name. Why: a screen reader then says where
the link goes, once.

**BRD-7 (SHOULD)** Brand slots: the logotype 28 px tall in the sidebar header, 24 px in the top bar on tablets, the
mark alone where space is tight (the top bar on phones, the collapsed sidebar). Without a logotype (G-5, G-6), an app
shows its mark and its name in text; without a mark, its name alone (BRD-9). Why: the same places on every app make
the frame familiar.

**BRD-9 (SHOULD) · provisional (G-5)** An app without a mark, such as a proof of concept, shows its name in text in
every brand slot: 15 px at weight 600 in `--fg` (the role of a card title, [TYP-4](03-typography.md)), as a link to
its start page (BRD-6), and the «by pom+» credit as BRD-2 says. It has no favicon of its own and declares an empty one,
`<link rel="icon" href="data:,">`, so that the browser shows its neutral default and does not ask for a missing file.
It never uses the pom+ logo, its plus or an icon from the icon set as a favicon or a mark ([ICO-8](10-icons.md)). Why:
the name in text is honest about an app's stage, and a borrowed favicon would make it look like another product.

### Splash

**BRD-8 (MUST)** A splash screen is optional. If an app has one, it plays at most once per page load, any click, tap
or plain key skips it, it honours reduced motion ([MOT-5](09-motion.md)), and it never delays the use of the app: the
app renders underneath from the start, and a watchdog ends the splash after a few seconds at the latest (lotsee: 4 s).
Why: a brand moment that blocks work turns into an annoyance by the third visit.

## Values

### Colours

| What | Light | Dark | Token |
|---|---|---|---|
| pom+ green: the plus, every app mark, the green of logotypes | `#12d268` | `#12d268` | `--logo-plus` (`color.logo-plus`; the brand value `brand.green`) |
| Letters of logos and logotypes | `#000000` | `#ffffff` | `--logo-pom` (`color.logo-pom`) |
| The word of the credit («by», «von») | `#636b77` | `#808996` | `--fg-subtle` (`color.fg-subtle`) |

### Marks

Both marks: `viewBox="0 0 16 16"`, `fill="none"`, `stroke="#12d268"`, `stroke-width="2.8"`.

| App | Shape | Drawing | Extent on the grid |
|---|---|---|---|
| lotsee | Ring | `<circle cx="8" cy="8" r="5.6"/>` | 1 to 15 in both directions (14 units) |
| AI-Cockpit | Triangle, round joins | `<path d="M8 2.4L14.1 12.97L1.9 12.97Z" stroke-linejoin="round"/>` | 0.5 to 15.5 across (15 units), 1 to 14.37 down |

Example files: `assets/marks/lotsee-ring.svg` and `assets/marks/ai-cockpit-triangle.svg`.

### Sizes

| What | Size |
|---|---|
| Credit | text 12 px, pom+ logo 14 px tall |
| Mark, minimum | 16 px |
| Logotype, minimum | 18 px tall |
| Logotype in the sidebar header / in the top bar on tablets | 28 px / 24 px tall |
| Clear space around a logotype | half its x-height on every side |
| Logotype font | Azeret Mono Medium, weight 500 (outlines only; `font.logotype`) |

## Do / Don’t

| Do | Don’t |
|---|---|
| «by» followed by the vector pom+ logo, 14 px tall. | «by pom+» typed as text, or a screenshot of the logo. |
| The ring at 16 px as the favicon. | A detailed illustration that turns to mush in a browser tab. |
| A new app asks the owner of these guidelines for its shape. | Reuse the ring or the triangle for another app. |
| A proof of concept with its name in text and the browser's default tab icon. | The pom+ logo, or a Lucide icon, as a proof of concept's favicon. |
| Inside the app, the logo's paths inline, filled from `--logo-pom` and `--logo-plus`. | An `<img>` of `pom-logo.svg`, which follows the system instead of the theme the person chose. |
| The logotype as SVG outlines. | The app's name set in Azeret Mono as live text. |
| `--accent-text` for a green word next to the logo. | `#12d268` for text, because «it is the brand colour». |
| A source file or script for every mark, kept with the app. | Edit a generated SVG by hand. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-4 pom+ green.** Is `#12d268` the official corporate value? lotsee took it from the pom+ logo; a raster sample of
  the logo read `rgb(19 217 107)`. Recommendation: confirm it against the pom+ corporate design.
- **G-5 App-mark family.** Adopt «one outline shape on the 16-unit grid, stroke 2.8, pom+ green» for every pom+ app?
  Who assigns the shapes? Do PoCs get a mark, and which favicon does an app without one show? Recommendation: adopt
  it; the owner assigns shapes (until G-18 is answered, the maintainers at pom+ IT); an app counts as a PoC until people
  outside its team use it for their work; PoCs use the pom+ credit and their name in text, no favicon of their own
  (BRD-9), and get a mark when they go into production.
- **G-6 Logotype font.** Is Azeret Mono the font of every app's logotype, or only of lotsee's and the AI-Cockpit's?
  Recommendation: Azeret Mono Medium for every app that has a mark (G-5); an app without a mark writes its name in the
  UI typeface.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- BRD-1: `src/styles/index.css` lines 48 and 82–84; `docs/LOGO.md` lines 136–147 («Colours and tokens») and 394–399
  (why `#12d268` and not the raster's green).
- BRD-2: `src/shell/PomCredit.tsx` (the credit, 6 px between word and logo); `src/components/Logo.tsx` (the vector
  pom+ logo: its lines 38–39 fill the paths from the tokens, and its lines 13–20 hold the same viewBox and paths as
  `public/pom-logo.svg`; `role="img"` with the title «pom+»); `src/shell/Sidebar.tsx` line 44,
  `src/shell/MobileNav.tsx` line 70 and `src/shell/settings/GeneralSettings.tsx` line 130 (where it sits);
  `public/pom-logo*.svg`; `docs/LOGO.md` lines 365–392.
- BRD-3, BRD-4: `public/favicon.svg` (the ring); `src/modules/ai-cockpit/brand/icon.svg` (the triangle);
  `scripts/ai-cockpit/build-mark.mjs` lines 1–27 and 45–46 (the triangle's construction on the ring's grid);
  `docs/LOGO.md` lines 164 and 178–186 («Favicon»); `docs/CHANGELOG.md` lines 3–27 (the owner's decision of
  2 December 2026: the ring at every size, a triangle for the AI-Cockpit).
- BRD-5: `docs/LOGO.md` lines 9–20, 28–43 and 157–166 («Concept», «Font and letters», «Sizes»);
  `src/modules/ai-cockpit/brand/logo.svg`, `logo-light.svg`, `logo-dark.svg`.
- BRD-6: `docs/LOGO.md` lines 282–283; `src/shell/Brand.tsx` (a link named «lotsee home» around a decorative logo).
- BRD-7: `docs/LOGO.md` lines 166 and 270–280 («Slots»).
- BRD-8: `docs/ARCHITECTURE.md` lines 449–456; `docs/LOGO.md` lines 194 and 223–233 (skip, never blocks, the 4 s
  watchdog) and 262–264 (reduced motion).

## lotsee-specific, not a pom+ rule

- The monocular that forms lotsee's o, its hover turn, the home hero that follows the pointer, the splash «landfall»,
  the shade token `--logo-shade`, the compact geometry of the rail and the generated brand sheet (`docs/LOGO.md`,
  `src/brand/`, `scripts/brand/`).
- The generator scripts with a `--check` mode run by the tests (`scripts/brand/build-wordmark.mjs`,
  `scripts/ai-cockpit/build-mark.mjs`) are lotsee's way to keep generated brand files honest; any way that keeps a
  source with every mark is fine.
