# 06 Navigation

Scope: the sidebar, the icon rail, the phone navigation, the top bar, page titles, deep links and in-page navigation.
Applies to: web apps with more than one page (a single-screen app keeps the top bar, see LAY-10).

## Rules

**NAV-1 (MUST)** The sidebar (from 1024 px) holds, from top to bottom: the app's brand in a 56 px row (a link to the
start page); the top-level entries; the pages of the current area under a micro label; a flexible gap; **Settings**,
pinned at the bottom; and a 56 px footer row with the «by pom+» credit ([15 Branding](15-branding.md)) and the button
that collapses the sidebar. The sidebar is `--surface` at 85 % with a 24 px backdrop blur and a 1 px `--border` on its
right. Whether it is collapsed is remembered per browser (a preference, see
[13 Privacy in the UI](13-privacy-in-the-ui.md)). An app without a sidebar reaches Settings from the top bar
([LAY-10](05-layout.md)). Why: the same order in every app; Settings is always found in the same corner.

**NAV-2 (MUST)** The collapsed sidebar is a 72 px icon rail: entries are 40 px wide and centred, icons only. Every
entry has an accessible name and a tooltip on its right, shown after 150 ms. A count becomes an 8 px `--accent` dot with
a 2 px ring in `--surface`, and the exact count moves into the tooltip and the accessible name («Approvals (3)»); the
section label becomes a 24 px divider line; the footer row keeps only the button that expands the sidebar. Why: an
icon alone does not say where it leads, and a number on an 18 px icon covers it.

**NAV-3 (MUST)** Below 1024 px, a menu button at the left of the top bar opens the navigation as a panel from the left,
`min(300px, 85vw)` wide, with the same entries. The panel is a modal dialog: the scrim (COL-8) and Esc close it, focus
stays inside and starts on its close button, the page behind does not scroll. It closes when a page is chosen and when
the window grows to desktop width. Its header row (56 px) has the brand and the close button, its footer the credit.
Why: the same entries in the same order as on the desktop, one tap away.

**NAV-4 (MUST)** Navigation entries:

- 36 px high, radius 8 px, 14 px text at weight 500, an 18 px icon, 10 px side padding, 12 px between icon and text,
  2 px between entries; a label too long for the width ends with an ellipsis (the name of a top-level area may wrap to
  a second line instead).
- At rest: text `--fg-muted`, icon `--fg-subtle`. On hover: `--surface-2` at 70 %, text `--fg`, icon `--fg-muted`.
- The current page: a pill (`--surface-2`, 1 px `--border`, `--shadow-sm`) with a 3 px `--accent` bar on its left
  edge, 8 px from its top and bottom; text `--fg`, icon `--accent-text`; its link has `aria-current="page"`. When the
  page changes, the pill glides to the new entry ([09 Motion](09-motion.md)).
- The top-level entry whose area holds the current page: `--surface-2` at 60 % and weight 600. The pill always marks the
  page itself, never the area.
- A count: a pill of 11 px text at weight 500 in tabular figures; on the current entry `--accent-soft` with
  `--accent-text`, otherwise `--surface-2` with `--fg-subtle`.

Why: one look for «you are here» across all pom+ apps, visible in both themes without relying on the green alone
(COL-12).

**NAV-5 (MUST)** The top bar is 56 px high, sticky (`--z-topbar`), `--bg` at 80 % with a 24 px backdrop blur and a
1 px `--border` underneath; its row has the content's maximum width and side paddings (LAY-3). From left to right:

1. Below 1024 px: the menu button (a 32 px icon button), then the brand, linking to the start page: the app's mark
   alone below 640 px, the logo from 640 px; an app without a mark shows its name in text (G-5,
   [BRD-9](15-branding.md)). An app without a sidebar shows the brand at every width and has no menu button
   ([LAY-10](05-layout.md)).
2. «Area › Page»: the area as a link in `--fg-muted` (from 768 px, or from 1280 px when the area shows a status slot),
   a 14 px chevron in `--fg-faint`, then the page title (14 px, weight 500, `--fg`). The title is cut with an ellipsis
   and hidden rather than shown as a sliver; below 640 px it is hidden, because every page starts with its own `h1`.
3. On the right, 6 px apart (8 px from 640 px): the area's status slot, if it has one (a slot that fails disappears,
   PRI-5); the environment switcher (NAV-13); the theme menu; the language menu; in an app without a sidebar, the
   Settings button (LAY-10); and last the account menu (signed in, NAV-6) or, in a demo, the persona switcher
   ([16 Demo and simulated data](16-demo-and-simulated-data.md)).

The theme menu is an icon button that shows the current choice (monitor, sun or moon); its menu, labelled «Theme»,
offers «System», «Light» and «Dark» as radio items. The language menu is an icon button that adds the current code
(«EN», «DE»: 11 px, code font, uppercase) from 768 px; its accessible name says the language («Language: English»); its
menu lists each language in its own name («English», «Deutsch»), each marked with its own `lang` (`en-GB`, `de-CH`).
Both choices are remembered per browser and are also in Settings ([14 Theming](14-theming.md),
[11 Language and formats](11-language-and-formats.md)); the language menu exists while the app has more than one
language (PRI-3). For PoCs, both menus are provisional (G-7, G-17). Why: the top bar answers «where am I, in which
environment, and as whom» on every page.

**NAV-6 (MUST)** The account menu (signed in): a 32 px round avatar with initials (`--surface-2`, 1 px `--border`,
11 px at weight 600) whose accessible name includes the person's name («Account: Anna Muster»). The menu's header
shows the name (14 px, weight 500) and the sign-in name (12 px, `--fg-muted`), then «Settings», a separator, and «Sign
out», whose text and icon are `--danger-text`. Signed out, a ghost «Sign in» button takes its place. Why: the same
place and the same two actions in every app.

**NAV-7 (MUST)** Every page has its own document title, from the specific to the general, joined with « · »:
«Detail · Page · Area · App», for example «prj-0042 · Projects · Planning · Example App»; a page without an open
object drops the detail, a page outside an area drops the area («Settings · Example App»). Titles follow the UI
language and never contain a person's name ([13 Privacy in the UI](13-privacy-in-the-ui.md)). Why: browser tabs,
history and screen readers tell pages apart by their titles.

**NAV-8 (MUST)** Deep links: what the person filtered and sorted, the tab they chose and the object they opened (by
its id) live in the URL, so Back, Forward, a reload and a shared link restore the view. A change of filter, sort or
tab replaces the current history entry; opening a detail adds one, so Back closes it; «Clear all» adds one, so Back
brings the filters back. Moving to the previous or next item replaces the entry. Closing a detail that was opened in
the app goes back one entry; closing one that a link or a reload opened removes the id and replaces the entry, so that
Back does not leave the page. An id that matches no item: PAG-28. Text that may contain a person's name (a search, a
rule expression) stays out of the URL ([13 Privacy in the UI](13-privacy-in-the-ui.md)). Why: a link is the cheapest
way to share what one sees, and people expect Back to close what they just opened.

**NAV-9 (MUST)** A «Skip to content» link is the first focusable element of every page: hidden until it has focus,
then shown at the top left (12 px from the edges, `--surface`, `--shadow-lg`, radius 8 px, `--z-skip-link`), and it
moves focus to `main`. After a page change inside the app, a polite live region announces the new page («Projects
page»); the first load is not announced, because screen readers read the title then. Why: keyboard users skip the
navigation on every page, and screen-reader users learn that the page changed although no new document loaded.

**NAV-10 (SHOULD)** In an app that loads its pages as separate code chunks, a page's code starts loading when its link
is hovered or focused. Why: the page is ready by the time the click lands.

**NAV-11 (SHOULD)** A detail page shows either a breadcrumb or a «Back to …» link above its title, not both. The
breadcrumb is a `nav` named «Breadcrumb»: 13 px `--fg-subtle`, 14 px chevrons between the items, the current page last
in `--fg-muted` with `aria-current="page"`. The back link: 13 px at weight 500 in `--fg-subtle`, «Back to Projects»,
with a 14 px arrow that moves 2 px to the left on hover. Why: two ways back above one title compete; one is enough.

**NAV-12 (SHOULD)** A long page with sections gets an in-page section navigation: a sticky strip under the top bar
(48 px, `--z-sticky`, `--bg` at 85 % with a blur, its pills scrolling sideways), or on a settings page from 1024 px a
sticky list beside the content. The section in view is marked (`aria-current="location"`, a pill like a segmented
control's); each link is a `#section` anchor, and the hash stays in the URL so that a section can be linked. The jump
scrolls smoothly unless reduced motion is on. Why: people see where they are in a long page and can jump.

**NAV-13 (MUST)** When an app can work on more than one environment (a tenant, a data source, real or simulated data),
the top bar always shows which one is active and offers the switch ([CMP-35](08-components.md)); simulated data is
marked as such (PRI-9). Why: acting on the wrong environment is among the most expensive mistakes an admin tool
allows.

**NAV-14 (SHOULD) · provisional (G-25)** Opening a dialog adds no history entry, as in the reference: Back acts on the
page or drawer under the dialog. A dialog belongs to the page or drawer that opened it and closes with it, so Back
never leaves a dialog open over a view it does not belong to. Where a dialog holds input whose loss would cost real
work (a long text, more than a few fields), the input is kept as a draft for the tab (PRV-10), so that opening the
dialog again brings it back. Why: Back keeps one meaning, closing what was opened as a view, and nobody loses a long
text to one press of a button.

## Values

| Element | Value |
|---|---|
| Sidebar; icon rail | 248 px; 72 px (`--size-sidebar`, `--size-rail`) |
| Sidebar header and footer rows; top bar | 56 px (`--size-topbar`) |
| Sidebar padding around the entries | 12 px |
| Navigation entry | 36 px high (40 × 36 px in the rail), radius 8 px, 14 px text at 500, 18 px icon |
| Current-page bar | 3 px wide, `--accent`, 8 px from the pill's top and bottom |
| Count dot in the rail | 8 px, `--accent`, 2 px `--surface` ring |
| Section label | 11 px, weight 500, uppercase, +0.025em, `--fg-subtle`, 20 px above the section |
| Phone navigation panel | `min(300px, 85vw)` (`--size-mobile-nav`), `--surface`, `--shadow-lg`, `--z-drawer` |
| Tooltip delay in the rail | 150 ms (elsewhere 350 ms, see [08 Components](08-components.md)) |
| Sidebar width change | 200 ms (`--duration-layout`) |
| Phone navigation scrim | 180 ms fade (`--duration-scrim`) |
| Top bar | `--bg` at 80 %, 24 px backdrop blur, 1 px `--border` underneath, `--z-topbar` |
| Sticky section strip | 48 px, sticky at 56 px, `--z-sticky` |
| Avatar of the account menu | 32 px, round, 11 px initials at 600 |

## Do / Don’t

| Do | Don’t |
|---|---|
| Settings pinned to the bottom of the sidebar. | Settings in the middle of the list, or only in the account menu. |
| A tooltip and an accessible name on every icon of the rail. | Icons alone in the rail. |
| `?tab=history` and `?project=prj-0042` in the URL. | Tabs and drawers that are lost on reload. |
| Back closes the drawer that is open. | Back leaves the page while a drawer is open. |
| «prj-0042 · Projects · Example App» as the title. | «Example App» on every page. |
| Announce «Projects page» after a page change. | Change pages silently. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-5 App-mark family.** Does every pom+ app get a mark from the family of app marks, and who assigns the shapes?
  Recommendation: PoCs have no mark and show their name in text next to the pom+ credit; an app gets a mark when it
  goes into production.
- **G-7 Bilingual proofs of concept** (the language menu): see [01 Principles](01-principles.md#open-questions).
- **G-17 Dark mode for proofs of concept** (the theme menu). Must a PoC support dark mode? Recommendation: yes; with
  the tokens it costs nothing.
- **G-22 Single-screen apps.** Where do the brand and Settings go without a sidebar? Recommendation: the brand at the
  left of the top bar at every width, and a Settings button at its right ([LAY-10](05-layout.md)).
- **G-25 Back and dialogs.** Does a dialog add a history entry? Recommendation: no, as in the reference; a dialog
  closes with the view it belongs to and keeps long input as a draft (NAV-14).

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/shell/Sidebar.tsx`: the sidebar's rows, the blur, the collapse button; `src/shell/AppShell.tsx` line 19 (the
  collapsed state is remembered per browser).
- `src/shell/NavList.tsx` lines 24–141 (entries: the pill, the bar, the area entry, counts, the rail's dot and tooltip)
  and 143–188 (the order of the list, Settings at the bottom).
- `src/shell/MobileNav.tsx`: the panel below 1024 px (focus trap, Esc, scroll lock, close button first).
- `src/shell/TopBar.tsx` lines 38–116 (the top bar's order and breakpoints), 118–145 (theme menu), 147–196 (account
  menu); `src/shell/LanguageMenu.tsx` (language menu, each language with its own `lang`).
- `src/shell/AppShell.tsx` lines 44–54 (document title and page announcement) and 67–75 (skip link and live region);
  `src/shell/nav.ts` lines 135–147 (the title's order).
- `src/modules/sg-checker/pages/groups/useGroupQuery.ts` lines 26–56 (replace by default, push on request);
  `src/modules/sg-checker/pages/GroupsPage.tsx` lines 171–199 («Clear all» pushes and offers Undo) and 237–252 (opening
  a detail pushes with a marker in the history state; closing goes back when the marker is there and replaces the URL
  when a link opened the detail; previous and next replace); `src/modules/ai-cockpit/ui/overview/Overview.tsx` lines
  1–5 (`?tab=`); `src/modules/ai-cockpit/ui/approvals/ApprovalsScreen.tsx` lines 8–9 (`?request=`).
- NAV-14: `src/components/ui/Modal.tsx` (a dialog never touches the history); the AI-Cockpit's long request form has
  the browser ask before a reload or a closed tab would lose unsent input
  (`src/modules/ai-cockpit/ui/request/RequestForm.tsx` lines 106–116).
- `src/modules/sg-checker/pages/UsersPage.tsx` lines 32–37: no names in the URL or the title.
- `src/components/ui/PageHeader.tsx` lines 47–75 and `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 57–93: breadcrumb
  or back link.
- `src/shell/NavList.tsx` lines 54–55: code loads on hover and focus.
- `src/modules/sg-checker/pages/concept/SectionNav.tsx` lines 93–130 and `src/shell/pages/SettingsPage.tsx` lines
  134–175: in-page section navigation.
- `src/shell/TenantSwitcher.tsx`: the environment switcher.

## lotsee-specific, not a pom+ rule

- lotsee's top-level entries are its home page and its modules (SG Checker, Infrastructure & Lifecycle; the
  AI-Cockpit until the split), and the area of a page is its module. Other apps have their own top-level areas.
- The environment switcher of lotsee chooses a tenant («pom+» with a Microsoft sign-in, or the simulated «pom+
  (Demo)»); its look is the general [CMP-35](08-components.md).
- The splash screen whose logo flies into the brand slot of the sidebar or top bar, and the logo's hover animation,
  belong to lotsee's brand ([15 Branding](15-branding.md)).
