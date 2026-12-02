# 05 Layout

Scope: breakpoints, the app frame, content widths and how layouts adapt from 390 px to wide desktops. Applies to: web
apps with navigation; an app with a single screen may leave out the sidebar (LAY-10).

## Rules

**LAY-1 (MUST)** Use the five breakpoints (minimum widths): sm 640 px, md 768 px, lg 1024 px, xl 1280 px, 2xl 1536 px.
The sidebar appears from lg; what else changes at each one is in «Breakpoints» below. Why: the same breakpoints in
every app make the apps change in the same places when a window is resized.

**LAY-2 (MUST)** 390 px is the reference width for phones; check 375 px and 360 px as well. At these widths no page
scrolls sideways, no control is cut off, and every action can be reached. 320 px is the floor for reading content
([12 Accessibility](12-accessibility.md)). Why: phones are where layouts break first, and a page that works at 390 px
rarely breaks wider.

**LAY-3 (MUST)** The frame:

- From 1024 px, a fixed sidebar on the left, 248 px wide or 72 px as a collapsed icon rail (`--size-sidebar`,
  `--size-rail`). The content column is padded by the sidebar's width; both change together in 200 ms. Below 1024 px
  there is no sidebar: the navigation opens from the top bar ([NAV-3](06-navigation.md)).
- A top bar, 56 px high (`--size-topbar`), sticky at the top of the content column.
- The page content (`main`) is centred and at most 1400 px wide (`--size-content-max`), with side paddings of 16 px,
  24 px from 640 px and 32 px from 1024 px, and 24 px at top and bottom (32 px from 1024 px). The top bar's inner row
  uses the same maximum width and side paddings, so the top bar's title lines up with the page below it.
- Anything that sticks below the top bar takes the top bar's height as its offset: a sticky section navigation at
  56 px, a filter column at 72 px (56 + 16).

Why: one frame in every app means people know where the navigation, the title and the content are before they read
anything.

**LAY-4 (MUST)** A demo banner, when an app has one, is a 32 px strip above the top bar (`--size-demo-banner`) that
scrolls away with the page; the sticky top bar keeps its 56 px. Why: sticky offsets rely on the top bar's height; a
banner inside the top bar would shift every one of them. Details:
[16 Demo and simulated data](16-demo-and-simulated-data.md).

**LAY-5 (SHOULD)** Respond to the space a component gets, not to the viewport: use container queries, or measure the
component's width (in rem, so it follows the person's font size) and switch with a hysteresis of about 20–24 px. Why:
the same viewport leaves a page 176 px less room with the sidebar expanded (248 px) than with it collapsed (72 px);
and without a hysteresis, a layout that toggles the page scrollbar can flip back and forth. Thresholds of the
reference are in «Thresholds» below.

**LAY-6 (MUST)** Grids step down with the space: KPI tiles 2 per row on phones and tablets, up to 4 from 1024 px; cards
1 per row, 2 from 768 px, 3 from 1280 px; label and value facts 1 column, 2 from 480 px; tables become a list of cards
below 768 px ([PAG-12](07-page-anatomy.md)). Why: content keeps a readable width instead of being squeezed into
columns.

**LAY-7 (MUST)** Page actions sit to the right of the title from 640 px, aligned with the bottom of the title block,
and below the title on phones, wrapping onto further rows if needed. In a toolbar, the search field takes the whole
first row on phones; from 640 px it shares the row (at least 14 rem, at most 36 rem wide). Why: on a phone the title
needs the full width, and a search field narrower than a word is useless.

**LAY-8 (SHOULD)** What is pinned to the bottom of the screen (a bulk action bar, a sheet's footer) keeps clear of the
safe area (`env(safe-area-inset-bottom)`, at least 16 px from the edge) and reserves its height, so toasts stack above
it and the end of the page stays reachable. An app that extends its page into the safe areas (`viewport-fit=cover` in
the viewport tag, which LAY-12 does not set) must keep every fixed element clear of them. Why: a toast that covers the
buttons of a bar, or a bar that covers the last row, blocks the person.

**LAY-9 (MUST)** Full-height layers use dynamic viewport units: the frame at least `100dvh`, a dialog at most
`calc(100dvh - 32px)`, a sticky filter column at most `calc(100dvh - 96px)`. Why: `100vh` ignores the browser bars on
phones and cuts off the bottom of the layer.

**LAY-10 (MAY) · provisional (G-22)** An app with a single screen (a PoC, a small tool) may leave out the sidebar.
It keeps the top bar ([NAV-5](06-navigation.md)) and the content column with its paddings (LAY-3), and then:

- the brand sits at the left of the top bar at every width, as on phones, without the menu button: the mark, or the
  app's name in text ([BRD-9](15-branding.md));
- a 32 px icon button «Settings» (the `Settings` icon) at the right of the top bar, after the language menu and before
  the account menu or the persona switcher, opens Settings in a drawer (md) with the sections a Settings page has:
  Appearance (THM-1), Language with «Use device language» (LNG-1), About with the app's name, version, credit and what
  it stores in the browser (PRV-8), and in a demo «Reset demo data» (DEM-6);
- a footer below the content, aligned with it, shows the «by pom+» credit ([BRD-2](15-branding.md)).

No duty of Settings is dropped; only the way to it changes. Why: a sidebar with one entry is noise, but Settings, the
brand and the credit still need a fixed place.

**LAY-11 (SHOULD)** Pages that are mostly a form or text use a narrower, centred column inside the content area: a long
form in one card at most 56 rem (896 px) wide; a settings page at most 72 rem (1152 px), with a list of its sections
beside the content from 1024 px (210 px wide, sticky at 80 px); a column of reading text at most 48 rem. Why: fields
and lines stretched across 1400 px are hard to read and to fill in.

**LAY-12 (MUST)** In these guidelines «on phones» means a window narrower than 640 px (below sm), and «on touch screens»
means a coarse main pointer (`@media (pointer: coarse)`); a tablet is a touch screen but not a phone. Every page has
the viewport tag `<meta name="viewport" content="width=device-width, initial-scale=1">` (it is part of the snippet in
[14 Theming](14-theming.md#pre-paint-snippet)), and never limits zoom: no `maximum-scale`, no `user-scalable=no`
([A11Y-10](12-accessibility.md)). Why: rules that depend on the device need one definition, and without the tag a
phone shows the page as a shrunken desktop.

**LAY-13 (SHOULD) · provisional (G-24)** On touch screens, text fields, text areas, selects and the date and time
fields use 16 px text (`--font-size-16`) in every size; their heights stay (SPC-2). Why: Safari on iPhones and iPads
zooms the page into a field whose text is smaller than 16 px when the field gets focus, and the person then has to
zoom back out. The reference does not do this (its fields use 13–15 px everywhere).

## Values

### Breakpoints

Tokens `breakpoint.sm` … `breakpoint.2xl` in `tokens/base.tokens.json` (media queries cannot use CSS custom
properties, so `tokens.css` does not carry them).

| Name | Min width | What changes in the reference |
|---|---|---|
| sm | 640 px | Page actions move beside the title; drawers stop taking the full width; the top bar shows the page title and the logo instead of the mark alone; KPI tiles get 20 px padding. |
| md | 768 px | Tables appear as tables instead of cards; the top bar shows the section name and the language code; cards go 2 per row. |
| lg | 1024 px | The sidebar appears; the menu button and the top bar's logo go; KPI rows show up to 4 tiles; page paddings grow to 32 px; settings show their section list. |
| xl | 1280 px | The inline filter column widens to 17.5 rem; cards go 3 per row; the top bar has room for longer names. |
| 2xl | 1536 px | Extra wide desktops: KPI rows of 6 tiles. |

### The frame

| Part | Value | Token |
|---|---|---|
| Sidebar, from 1024 px | 248 px | `--size-sidebar` |
| Collapsed sidebar (icon rail) | 72 px | `--size-rail` |
| Phone and tablet navigation panel | `min(300px, 85vw)` | `--size-mobile-nav` |
| Top bar | 56 px | `--size-topbar` |
| Demo banner | 32 px | `--size-demo-banner` |
| Content and top bar row, maximum width | 1400 px | `--size-content-max` |
| Page side padding | 16 px; 24 px from 640 px; 32 px from 1024 px | `--space-16`, `--space-24`, `--space-32` |
| Page top and bottom padding | 24 px; 32 px from 1024 px | `--space-24`, `--space-32` |
| Sidebar width and content padding change | 200 ms, easing «out» | `--duration-layout`, `--easing-out` |

### Thresholds

Every width at which something changes, besides the breakpoints. «Measured on» says what the reference measures. New
apps measure on the component or the page content where they can (LAY-5); a threshold that the reference measures on
the window gives the same result where the component spans the content column, as the reference's tables and fact
grids do.

| What | Threshold in the reference | Measured on |
|---|---|---|
| Columns of a long list | Members from 24 rem of the list's width, owners from 32 rem, issue counts from 36 rem, topic and category (compact rows) from 48 rem; hidden values move into the row's second line. | the list |
| Filters beside the list instead of in a drawer | Page content at least 58 rem wide; the filter column is 16.5 rem (17.5 rem from 1280 px), 24 px from the list (32 px from 1280 px). | the page content |
| List and detail side by side (master–detail) | Page content at least 880 px wide; below that, list, then detail with a way back. | the page content |
| Labels on the buttons of a floating action bar | Bar at least 40 rem wide; below that, icons with tooltips. | the bar |
| Tables as tables instead of cards (PAG-12) | 768 px (md). | the window |
| Facts in two columns instead of one (LAY-6, CMP-27) | 480 px. | the window |
| The sort button's label in a toolbar (PAG-5) | 400 px; below that, the icon alone. | the window |
| Hysteresis | 1.25 rem (20 px at the default font size) in SG Checker, 24 px in the AI-Cockpit's kit. | – |

### Grids

| Grid | Columns | Gap |
|---|---|---|
| KPI tiles | 2; up to 4 from 1024 px (longer rows: 5 from 1280 px, 6 from 1536 px) | 12 px; 16 px from 640 px |
| Cards | 1; 2 from 768 px; 3 from 1280 px | 16 px |
| Facts (label and value) | 1; 2 from 480 px | 24 × 14 px |
| Sections of a page | 1 (a vertical stack) | 16 px; 20 px from 1024 px |

## Do / Don’t

| Do | Don’t |
|---|---|
| Decide «filters beside the list» by the width the page gets. | Decide it by the viewport, so a collapsed sidebar changes nothing. |
| `min-height: 100dvh` for the frame. | `height: 100vh`, which hides the bottom under the phone's browser bar. |
| At 390 px: actions below the title, search on its own row. | Shrink the title to make room for three buttons. |
| A long form centred, at most 56 rem wide. | Fields stretched across 1400 px. |
| Check 390 px, 1024 px and a wide desktop for every changed screen. | Check only the developer's monitor. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-20 Platforms.** Which platforms must the layout rules cover? A PoC built with another tool may not have a
  sidebar or a top bar of this kind. Recommendation: layout and navigation are binding for web apps and apply «where
  the platform allows» elsewhere.
- **G-22 Single-screen apps.** Where do the brand, Settings and the credit go without a sidebar? Recommendation: the
  brand at the left of the top bar, a Settings button at its right that opens Settings in a drawer, and the credit in a
  footer (LAY-10).
- **G-24 Text size of fields on touch screens.** Accept that phones zoom into fields with 13–15 px text, or use 16 px
  on touch screens? Recommendation: 16 px (LAY-13).

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/shell/AppShell.tsx` lines 63–88: the frame (sidebar offset, demo banner, top bar, `main` with its width and
  paddings, `min-h-dvh`).
- `src/shell/Sidebar.tsx` lines 10–11 and 22–28: 248 px and 72 px, the 200 ms width change.
- `src/lib/hooks/useMediaQuery.ts` lines 20–23: the desktop breakpoint (1024 px).
- `src/shell/TopBar.tsx` lines 39–40: the top bar row with the content's maximum width and paddings.
- `src/shell/DemoBanner.tsx` lines 6–14: the 32 px strip above the top bar.
- `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 85–88: list columns by the list's own width (container
  queries).
- `src/modules/sg-checker/pages/GroupsPage.tsx` lines 60–65 and 404–432: filters inline from 58 rem of page width;
  line 372: the search field's full first row on phones.
- `src/modules/sg-checker/pages/groups/useMinWidth.ts` and `src/modules/ai-shared/ui/kit/useWideLayout.ts`: measured
  widths with hysteresis; `src/modules/ai-cockpit/ui/approvals/ApprovalsScreen.tsx` line 48: master–detail from
  880 px.
- `src/modules/ai-shared/ui/kit/Kpi.tsx` lines 97–119, `src/modules/ai-shared/ui/kit/Facts.tsx` lines 17–20,
  `src/modules/ai-shared/ui/kit/BudgetTable.tsx` lines 140–169: KPI rows, facts and tables that become cards.
- `src/components/ui/PageHeader.tsx` lines 76–89: actions beside the title from 640 px.
- `src/lib/toast.ts` lines 33–52 and `src/modules/sg-checker/pages/groups/BulkActionBar.tsx` lines 95–114 and 162: the
  reserved bottom space and the safe area.
- `src/modules/ai-cockpit/ui/request/RequestForm.tsx` line 194 (a form at most 56 rem),
  `src/shell/pages/SettingsPage.tsx` lines 134–138 (settings at most 72 rem, the sticky section list),
  `src/modules/sg-checker/pages/concept/Section.tsx` line 83 (reading text at most 48 rem).
- LAY-12: `index.html` line 5 (the viewport tag); touch screens as `pointer: coarse` (Tailwind's `pointer-coarse:`) in
  `src/modules/sg-checker/pages/groups/GroupList.tsx` line 466 (row checkboxes always shown),
  `src/modules/sg-checker/pages/groups/GroupDetailDrawer.tsx` line 248 (a keyboard hint hidden) and
  `src/modules/sg-checker/rules/ui/Palette.tsx` line 45 (chips 36 px tall); phones as below `sm` (640 px), for example
  `src/components/ui/StatCard.tsx` line 98.
- Thresholds measured on the window: `src/modules/ai-shared/ui/kit/BudgetTable.tsx` lines 141 and 168 (`md`),
  `src/modules/ai-shared/ui/kit/Facts.tsx` line 19 (`min-[480px]`), `src/modules/sg-checker/pages/GroupsPage.tsx` line
  396 (`min-[400px]`).

## lotsee-specific, not a pom+ rule

- The module list in the sidebar and the tenant switcher come from lotsee being a suite of modules on more than one
  tenant; see [06 Navigation](06-navigation.md).
- The home page centres a hero and the tenant choice in narrower columns (`src/shell/pages/HomePage.tsx`).
