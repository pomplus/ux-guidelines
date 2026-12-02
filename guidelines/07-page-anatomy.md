# 07 Page anatomy

Scope: how a page is built from top to bottom: the header, actions, toolbar and filters, lists and tables, detail
drawers, dialogs, page forms, and the states every page can be in. Applies to: every page of a web app.

## Rules

### Header

**PAG-1 (MUST)** The page header has this order, each part optional except the title: a breadcrumb or a back link
(NAV-11); an icon tile (40 px, radius 12 px, `--surface`, 1 px `--border`, `--shadow-sm`, a 20 px icon in
`--accent-text`; hidden below 640 px); an eyebrow (12 px, weight 500, uppercase, `--fg-subtle`); the **`h1`**; a
one-line lead (15 px, `--fg-muted`, at most 42 rem wide, 6 px below the title); a meta row (badges and key facts, 12 px
below the lead); and the actions (LAY-7). There is one `h1` per page. Why: people find the title, the purpose and the
main action in the same place on every page.

**PAG-2 (SHOULD)** Counts that describe the whole page go into the lead, in tabular figures and joined with «·»: «215
projects · 140 on track». Why: the headline figures are read first and need no extra box.

### Actions

**PAG-3 (MUST)** At most one primary button in the page header, in a drawer, in a dialog and in a section; every other
action is an outline, secondary or ghost button ([CMP-1](08-components.md)). Where the actions of a drawer go: PAG-27.
A destructive action uses the danger button and is confirmed in a dialog. An action that shows only its icon on phones
keeps its accessible name. Why: one primary button tells people what the page is for; a second one makes them
hesitate.

**PAG-4 (MUST)** An action the person may not take stays visible but unavailable: it keeps its place, looks disabled
(50 % opacity, no hover change, a «not allowed» cursor), stays focusable (`aria-disabled="true"` instead of
`disabled`), does nothing when clicked, and gives the reason as its tooltip and its accessible description («Not
available: only the team lead approves»). The domain checks the permission again when the action runs. Hide an action
only where it makes no sense for that person at all. Why: keyboard and screen-reader users learn the reason too, and
nobody wonders where the button went ([PRI-10](01-principles.md)).

### Toolbar, search and sort

**PAG-5 (SHOULD)** Above a long list, one toolbar row: the search field (LAY-7), a «Filters» button when the filters do
not sit beside the list (with a count pill in `--accent` and `--accent-fg` while filters are active), and a sort menu
at the far right whose button shows the current sort (its label may hide below 400 px; its accessible name always says
it). The search field: Ctrl+K (⌘K on Apple devices) focuses it and selects its text, with the shortcut shown in key
caps from 640 px; Esc first clears it, then leaves it; ↓ and Enter move into the list; the text applies after a short
pause (about 200 ms). Why: the same toolbar in every list means nobody has to look for search and sort.

### Filters

**PAG-6 (MUST)** Filters sit in a column beside the list when the page content is at least 58 rem wide: 16.5 rem wide
(17.5 rem from 1280 px), sticky 72 px from the top with its own scroll, in a card with the title «Filters» and «Clear
all» (only while something is set). Below that width they open in a drawer (md, 448 px) whose description says how
many items match and whose footer has «Clear all» (ghost, disabled while nothing is set) and a primary button that
names the result («Show 42 projects»). The drawer opens from the right, like every drawer, and works like the column:
each change applies at once, so the list, the count in the drawer's description and the URL follow while the person
chooses. The primary button only closes the drawer; Esc, the close button and the scrim close it the same way, and
every filter stays. «Clear all» keeps the focus inside the drawer, on the primary button. Why: on a wide page the
filters stay in view; on a narrow one the list keeps its width; and filters that apply at once behave the same in the
column and in the drawer.

**PAG-7 (MUST)** Filters are faceted: the count next to each value reflects every other active filter, and a value
that drops to 0 stays listed, dimmed, instead of disappearing from under the cursor. The active values appear above the
list as removable chips («Status: Open ×»), followed by «Clear all». Removing a chip moves focus to the next chip, or to
the search field when none is left, and a polite live region confirms it («Status: Open removed»). «Clear all» adds a
history entry (NAV-8) and offers Undo in a toast, except inside the filter drawer, where the toast would cover the
drawer's footer on phones. Why: people see why the list looks the way it does, and no complex filter is lost with one
click.

**PAG-8 (SHOULD)** A quick status filter sits above the list as a group of pills with live counts («All 215 · Open 12
· Closed 203»), a status dot in front of each status: a radio group whose arrow keys move and choose. Why: the most
common filter takes one click.

**PAG-9 (MUST)** A line next to the list says how many items it shows, in a polite live region: «Showing 12 of 215
projects», or «215 projects» when nothing is filtered (12 px, `--fg-muted`, tabular). Why: screen-reader users hear the
effect of a filter, and everybody sees how much is hidden.

### Lists and tables

**PAG-10 (MUST)** A list sits in one card (`--surface`, 1 px `--border`, radius 12 px, `--shadow-sm`); rows are
separated by 1 px lines. A long list is virtualised (only the visible rows are rendered). A list of items that open is
one tab stop: ↑, ↓, Home, End, Page Up and Page Down move the active row (announced through
`aria-activedescendant`), Enter opens it. The active row is `--surface-2` with a 2 px `--accent` bar at its left; the
row whose detail is open is `--accent-soft` at 60 % with the same bar; hover is `--surface-2` at 70 %. Why: a list of
hundreds of items stays fast, and the keyboard moves through it like a native list.

**PAG-11 (SHOULD)** A list shows its columns by its own width (LAY-5); values whose column is hidden move into the
row's second line, so nothing is lost. Where people scan many rows, a density switch (comfortable and compact rows, a
segmented control of two icons, remembered per browser) sits in the page header. Why: the same list works in a
narrow column beside the filters and on a wide screen.

**PAG-12 (MUST)** Tabular data is a real table (`table`, `th`, a caption for screen readers) where the table has room
for its columns, and the same rows as cards where it has not. The reference switches at a window width of 768 px (md),
where its tables span the content column; a table in a narrower column switches by its own width (LAY-5). The header
row is 12 px at weight 500 in `--fg-subtle` on `--surface-2` at 60 %; cells have 12 × 10 px padding, rows a 1 px
`--border` line and `--surface-2` at 50 % on hover. A row that needs attention may carry a 4 px tone bar at its left
edge, together with a badge that says why (COL-9). As a card, a row shows, in this order: its link (the row's title)
with its status badge at the right on the first line, both wrapping when they do not fit; secondary values in 12 px
`--fg-muted`; the main value (such as a compact meter); a line of small badges. The card has radius 12 px, a 1 px
`--border` (`--border-strong` on hover), `--surface`, 14 × 12 px padding and 8 px between its lines; cards are 10 px
apart, and the tone bar sits at the card's left edge. The whole row or card may be clickable, but the link inside it
is the real target, and a click on a link or button inside does only that. Why: tables read well where there is room;
cards read well on phones; and a row that hijacks every click breaks the links in it.

**PAG-13 (SHOULD)** Lists that support several selected items: each row has a checkbox with a 32 px hit area, shown on
hover, on the active row, while anything is selected, and always on touch screens; the list header has a «select all»
box (mixed while some are selected). Space selects the active row, Shift with Space, a click or ↑/↓ selects a range,
Ctrl or ⌘ with a click selects one row without opening it, and Ctrl+A (⌘A) selects every listed row. While anything is
selected, a bar floats at the bottom of the list (sticky, 16 px from the edge, radius 16 px, `--surface` at 95 % with a
blur, `--shadow-lg`) with the count (polite live region), «Select all 215» when not all are selected, the actions
(labels from a bar width of 40 rem, icons with tooltips below) and «Clear». Esc clears the selection unless focus is in
a field, a dialog or a menu. The bar reserves its height so that toasts stack above it (LAY-8). Why: batch work
without a separate mode, with the conventions people know from file managers.

**PAG-26 (SHOULD)** Choose between a list and a table by what people do with the rows. Items that people search, filter
and open one at a time, often many of them, form a list (PAG-10, PAG-11): one card, columns by the list's own width,
one tab stop, several selected where needed (PAG-13). A short collection whose values people compare across rows
(amounts, limits, usage, statuses side by side) is a table (PAG-12). In both, a row opens the item's detail. Example:
lotsee shows security groups and users as lists, and budgets as a table. Why: a list keeps a long collection fast and
usable with the keyboard; a table lines values up for comparison.

### Detail drawers

**PAG-14 (MUST)** The detail of an item opens in a drawer from the right: full width below 640 px; from 640 px 384,
448, 576 (the default) or 768 px wide. Its header holds the title (the item's name; it may wrap), an optional line
below it (status, category), the header actions and then the close button; the body scrolls, with 20 px padding; an
optional footer stays in view below it (what goes where: PAG-27). Esc and a click on the scrim close it; focus stays
inside, starts on the element marked to receive it (else the first control; a detail drawer may start on its title,
so that no tooltip pops up on every opening), and returns to where it was when the drawer closes. A body that scrolls
but holds nothing focusable becomes a focusable, named region, so keyboard users can scroll it. The URL holds the
item's id; Back closes the drawer (NAV-8). It SHOULD offer previous and next within the filtered list, with the
position («3 / 42») and the shortcuts J and K shown in the tooltips. Why: people keep the list in view and step
through items without losing their place.

**PAG-27 (SHOULD)** Actions in a drawer and in rows:

- The drawer's header holds only tools for the drawer, such as copy, previous and next, before its close button
  (PAG-14).
- The main action on the item, at most one primary button per drawer (PAG-3), sits at the top of the body, to the
  right of the item's summary, and below it when the drawer is narrow (the reference: «Retry» next to a failed run).
- An action on one part of the item sits at the end of that part, as a small secondary or ghost button.
- A form inside a drawer ends with its submit button, aligned right.
- The footer holds what applies to the drawer as a whole (a filter drawer's «Clear all» on the left and its primary
  button on the right, PAG-6), links that lead elsewhere, and hints; a keyboard hint («Esc to close») is hidden on touch
  screens ([LAY-12](05-layout.md)).
- A row of a list or a table holds no action buttons: it opens its item, and the actions live in the item's detail. A
  row may hold its selection checkbox (PAG-13), and a table row its links.

Why: actions in the same places in every drawer are found without searching, and a list that is one tab stop
(PAG-10) cannot hold buttons in its rows.

### Dialogs

**PAG-15 (MUST)** A dialog is centred (on phones anchored to the bottom, 16 px from the edges), 384, 512 (the default)
or 672 px wide, radius 16 px, at most `calc(100dvh - 32px)` high with a scrolling body. The header has an optional
icon, the title (`h2`) and an optional description; the footer is right-aligned on `--surface-2` at 40 % with a top
border, and its primary button comes last. Esc and the scrim close it, except while it is busy; focus stays inside
and returns to the trigger. A confirmation that needs an explicit choice may leave out the close button. Why: one
dialog shape in every app, and the decisive button always in the same corner.

**PAG-16 (MUST)** A dialog that submits validates each field when it is left, and all fields when the person submits,
moving focus to the first invalid one; the number of errors is announced. Errors the server returns for a field show
at that field; any other refusal shows inside the dialog as a danger note (`role="alert"`). While it runs, the submit
button shows a spinner and `aria-busy`, the fields and Cancel are disabled and the dialog cannot be closed. On success
it closes and a toast confirms what happened. A decision about someone else's request or record (rejecting a request,
ending a budget) and a request that someone else decides (asking for more budget) require a reason, because that person
or the approver needs it; an approval may take an optional comment; withdrawing or cancelling one's own request or
booking asks for none. Why: people fix errors where they made them, nothing is submitted twice, and a reason is asked
only where somebody will read it.

**PAG-17 (SHOULD)** A dialog remembers the options a person chose (a file format, extra columns) while the page lives,
but starts each opening with a fresh scope (which items it acts on). Why: preferences carry over; the subject of the
last action does not.

### States

**PAG-18 (MUST)** An empty state has an icon tile (48 px with a 24 px icon, or 40 px with a 20 px icon in its small
form; radius 12 px; by default `--surface` with a 1 px `--border`, `--shadow-sm` and the icon in `--fg-muted`, in a
tone the tone's soft background and text colour, COL-5), a title (16 px at 600, or 14 px), one helpful sentence (14 px
`--fg-muted`, 13 px in the small form, at most 28 rem) and optionally an action. It distinguishes «nothing here yet»
(what will appear and how) from «no match» (with «Clear filters»). Inside a section it has a dashed `--border-strong`
frame (SPC-6). Its heading level fits the page (`h1` when it is the whole page, TYP-10). Why: an empty screen without
a reason looks broken.

**PAG-19 (MUST)** While a page loads, a skeleton mirrors the layout it will have: grey blocks with a shimmer of 1.6 s
inside a container with `role="status"` and a translated label («Loading page»); the blocks themselves are hidden from
assistive technology. The real page header shows at once, only the content waits. Work in the background shows as the
2 px progress bar at the very top of the window (`--accent` with `--glow-accent`; with a value when the total is known,
otherwise a moving segment). A busy button shows a spinner and `aria-busy`. Why: a skeleton shows what is coming and
avoids a jump when it arrives.

**PAG-29 (SHOULD) · provisional (G-26)** A skeleton appears only after a pause of 200 ms, so that data which arrives
sooner (simulated data, a cache) never makes it flash; once it shows, it stays until the content is complete. A drawer
whose item is still loading opens at once, with the title when it is known (otherwise a skeleton line in its place)
and a skeleton of the detail in its body (PAG-19). Why: a skeleton that flashes for a few frames reads as flicker, and
a drawer that waits for its data before it opens feels broken.

**PAG-20 (MUST)** When a page fails, the error shows inside the frame, so the navigation keeps working: a danger icon,
«This page could not be loaded», a sentence on what to do, «Reload» (primary), «Start page» (outline), in a demo
«Reset demo data» (ghost), and a collapsed «Technical details» with the raw error (11 px code font, not translated);
the whole state has `role="alert"`. A failing part of the frame (a status slot) disappears quietly. A last-resort
screen for a failure of the frame itself uses plain markup and the tokens only. A code chunk that fails to download
reloads the page once by itself before the error shows. Why: one broken page never takes the app down
([PRI-5](01-principles.md)).

**PAG-21 (MUST)** An address that matches no page shows, inside the frame: a compass icon, the `h1` «Page not found»,
a sentence with the address in the code font, and a primary link back to the start page. Why: people see what they
typed and have a way out.

**PAG-28 (MUST)** A link to an item that does not exist (deleted since, never loaded, or a wrong id) still opens the
item's drawer, with a not-found state in place of the detail. The drawer's title says what is missing («Group not
found»). Its body is a small empty state (PAG-18) with `SearchX`, a title («This group is not in the loaded data»), a
sentence with the id in the code font and the likely reasons («No group with the id … was found. It may have been
deleted, or it is hidden by your view settings.»), and a small outline button «Back to the list» that closes the
drawer. The page and its list stay as they are, and closing works as for any drawer (NAV-8). An item that exists but
is hidden by the current filters opens normally, with «Not in the current filter» in the footer in place of its
position (PAG-14). An item that disappears while its drawer is open turns into the same not-found state. Why: a shared
link must never fail silently, and a missing item must never blank the page.

**PAG-22 (MUST)** A page the person may not open shows a lock icon, a title that says it is not available, and the
translated reason. In a demo with personas, it also offers the personas who may open it as one-click «View as …»
buttons ([16 Demo and simulated data](16-demo-and-simulated-data.md)). Why: «not allowed» without a reason or a way
forward is a dead end.

**PAG-23 (MUST)** Partial data is shown with its warnings: when some data could not be loaded (a missing permission, a
failed call), the page shows what it has and a toggle in the lead («ⓘ 2 load warnings», `--info-text`) opens the list
of what is missing. One missing permission or failed call never fails the whole page. Why: people can work with most
of the data and know what is missing ([PRI-5](01-principles.md)).

### Sections

**PAG-24 (SHOULD)** The content of a page is a vertical stack of section cards: a title row (15 px at 600, an optional
16 px icon in `--fg-subtle`, an optional description in 14 px `--fg-muted`, actions on the right that wrap below), then
the body with 20 px padding; sections are 16 px apart, 20 px from 1024 px. Sections and KPI tiles enter one after the
other (60 ms and 50 ms apart, [09 Motion](09-motion.md)). Why: one container for all content keeps pages calm and
predictable.

### Page forms

**PAG-25 (SHOULD)** A long form on a page (not in a dialog) sits in one card at most 56 rem wide (LAY-11), its sections
32 px apart, with a footer that sticks to the bottom of the screen (`--z-sticky`, `--surface` at 95 % with a blur):
«Cancel» (ghost) on the left, the submit button (primary) on the right. Why: the submit button stays in reach however
long the form is.

## Values

| Part | Value |
|---|---|
| Page header bottom margin; rows inside the header | 24 px, 32 px from 1024 px; 16 px |
| Page icon tile | 40 px, radius 12 px, 20 px icon |
| Lead | 15 px / 1.625, `--fg-muted`, at most 42 rem |
| Filter column; minimum page width for it | 16.5 rem (17.5 rem from 1280 px), sticky at 72 px; 58 rem |
| Filter drawer | md, 448 px |
| Active-filter chips | 28 px pills, `--accent-soft`, `--accent` border at 30 %, 12 px text |
| List rows | comfortable about 92 px, compact 46 px; 16 px side padding |
| Table header | 12 px at 500, `--fg-subtle`, `--surface-2` at 60 % |
| A table row as a card | radius 12 px, 14 × 12 px padding, 8 px between its lines, 10 px between cards |
| Row tone bar; active row bar | 4 px; 2 px `--accent` |
| Drawer widths from 640 px | 384 / 448 / 576 / 768 px (`--size-drawer-sm` … `-xl`), default 576 px |
| Dialog widths | 384 / 512 / 672 px (`--size-dialog-sm` … `-lg`), default 512 px |
| Empty state | icon tile 48 px (40 px small), text at most 28 rem |
| Skeleton shimmer; top progress bar | 1.6 s (`--duration-shimmer`); 2 px, `--z-progress` |
| Pause before a skeleton appears | 200 ms, no token (provisional, G-26) |
| Floating bulk bar | 16 px from the bottom, radius 16 px, `--surface` at 95 %, `--shadow-lg` |

## Do / Don’t

| Do | Don’t |
|---|---|
| One primary button in the header; export and sort as outline buttons. | Three green buttons side by side. |
| A disabled «Approve» with its reason in the tooltip. | No «Approve» at all for people who may not approve. |
| «No projects match these filters» with «Clear filters». | The same «No projects yet» for an empty list and an empty search result. |
| A skeleton that has the shape of the list. | A spinner in the middle of an empty page. |
| The page error inside the frame, with Reload and Start page. | A blank window, or the raw error as the only text. |
| The drawer's id in the URL, so Back closes it. | A drawer that a reload forgets. |
| «Group not found» in the drawer, with the id, when a link points to a deleted group. | A blank drawer, or a page error, for an unknown id. |
| The main action at the top of the drawer's body, next to the summary. | A «Book» button in every row of a list. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-26 Loading delay.** Should a skeleton wait before it appears, and what does a drawer show while its item loads?
  Recommendation: a pause of 200 ms, and a drawer that opens at once with a skeleton (PAG-29).

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- Header: `src/components/ui/PageHeader.tsx` lines 43–94; `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 53–112 (with
  the meta row); counts in the lead: `src/modules/sg-checker/pages/GroupsPage.tsx` lines 305–325.
- Actions: `src/modules/ai-shared/ui/kit/PermissionButton.tsx` (unavailable with a reason, lines 1–12);
  `src/modules/ai-shared/ui/kit/ActionDialog.tsx` (danger confirmations, lines 1–20).
- Toolbar, filters, list: `src/modules/sg-checker/pages/GroupsPage.tsx` lines 349–401 (toolbar), 404–432 (inline
  filters), 435–452 (status pills, live count, active filters), 454–478 (the two empty states), 503–529 (filter
  drawer); `src/components/ui/Input.tsx` lines 150–234 (search field);
  `src/modules/sg-checker/pages/groups/ActiveFilters.tsx`, `StatusTabs.tsx`, `FilterPanel.tsx` lines 81–96 (values
  with 0 matches stay listed, dimmed).
- Filter drawer (PAG-6): `src/modules/sg-checker/pages/GroupsPage.tsx` lines 502–529 (the same panel as the column,
  applied at once; the primary button only closes; «Clear all» keeps the focus inside).
- Lists and tables: `src/modules/sg-checker/pages/groups/GroupList.tsx` lines 75–89 (keyboard, columns, selection) and
  489–498 (row states); `src/modules/sg-checker/pages/groups/BulkActionBar.tsx`;
  `src/modules/ai-shared/ui/kit/BudgetTable.tsx` lines 1–9 and 121–232 (lines 140–165: a row as a card on phones).
- Drawers: `src/components/ui/Drawer.tsx` (always from the right; the footer stays in view while the body scrolls);
  `src/modules/sg-checker/pages/groups/GroupDetailDrawer.tsx` lines 123–256 (title as initial focus, previous and next
  with J and K; lines 235–250 the header's tools and the footer's links and hints).
- Actions in a drawer (PAG-27): `src/modules/infra-lifecycle/ui/runs/RunDetail.tsx` lines 119–150 (the main action
  beside the summary); `src/modules/infra-lifecycle/ui/inventory/ResourcePanel.tsx` lines 183–194 (actions at the end
  of a section); `src/modules/ai-cockpit/ui/champions/NominationForm.tsx` line 193 (a form's submit, aligned right).
- An item not found (PAG-28): `src/modules/sg-checker/pages/groups/GroupDetailDrawer.tsx` lines 178–198 and 241–250;
  `src/modules/sg-checker/pages/users/UserDetailDrawer.tsx` lines 43–57;
  `src/modules/sg-checker/pages/GroupsPage.tsx` lines 223–231 (an item hidden by the filters still opens);
  `src/modules/sg-checker/i18n/groups/en.ts` lines 163–168 and 178 (the texts).
- Dialogs: `src/components/ui/Modal.tsx`; `src/modules/ai-shared/ui/kit/ActionDialog.tsx` lines 85–312 (validation,
  server errors, busy state, toast); `src/modules/sg-checker/pages/groups/ExportDialog.tsx` lines 38–54 (options kept,
  scope fresh). Reasons (PAG-16): `src/modules/ai-cockpit/ui/approvals/ApprovalsScreen.tsx` lines 339 (an optional
  comment on approval) and 360 (a required reason on rejection); `src/modules/ai-cockpit/ui/budget/BudgetDialogs.tsx`
  lines 133 and 171 (required for a request and for ending a budget);
  `src/modules/ai-cockpit/ui/champions/ChampionsScreen.tsx` lines 186–199 (withdrawing one's own request asks for
  none).
- Page forms: `src/modules/ai-cockpit/ui/request/RequestForm.tsx` lines 194–220.
- States: `src/components/ui/EmptyState.tsx` (lines 47–58: the icon tile's colours); `src/shell/PageSkeleton.tsx`;
  `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 114–197 (skeletons of lists, cards, details and forms) and 232–301
  (access denied);
  `src/shell/TopProgress.tsx`; `src/shell/RouteErrorBoundary.tsx` lines 26–100; `src/shell/AppCrash.tsx`;
  `src/shell/pages/NotFoundPage.tsx`; `src/modules/sg-checker/pages/groups/LoadWarnings.tsx`.
- Sections: `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 367–415.

## lotsee-specific, not a pom+ rule

- SG Checker's filter sections (topic, category, descriptors, assignment …) and its membership-rule filter are
  specific to Entra security groups; the general rules are the faceted counts and the chips (PAG-7).
- The AI-Cockpit's access-denied state names the persona («Not available for …») because its demo switches between
  personas; an app with real sign-in shows the reason without a name.
