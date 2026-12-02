# 10 Icons

Scope: the icon set of pom+ apps, its sizes and colours, how icons are named for assistive technology, and which icon
stands for which concept. Applies to: all pom+ apps.

## Rules

**ICO-1 (SHOULD) · provisional (G-13)** Use **Lucide** as the one icon set of an app. It is open source (ISC licence)
and comes as plain SVG files and as packages for most frameworks. Keep its defaults: a 24-unit grid, a 2-unit stroke,
round caps and joins, no fill, the stroke in the current text colour. Never mix icon sets in one app. Why: one set
gives every icon the same weight, corners and optical size.

**ICO-2 (MUST)** Size icons from the scale 12, 14, 16, 18, 20 and 24 px, matched to what they sit in («Sizes» below).
Inside a button, chip or badge the icon follows the control's size, never a size of its own. The spinner takes the
same sizes ([CMP-22](08-components.md)). Why: matched sizes keep icons and text on one optical line in every control.

**ICO-3 (MUST)** Name icons for assistive technology by their role. An icon next to visible text is decorative and
hidden (`aria-hidden`). An icon-only control has an accessible name, and the same text appears as its tooltip. A status
icon that stands alone is an image (`role="img"`) labelled with the status in words. Why: a screen reader then
announces every action and state once, and never an empty button or a file name.

**ICO-4 (MUST)** Colour icons with the text colour of their context or with a semantic tone: `--danger-text`,
`--warning-text`, `--info-text`, `--accent-text`. Inactive and secondary icons use `--fg-muted` or `--fg-subtle`.
`--accent-text` is for the current place, success and the page's own icon tile; an icon on an `--accent` fill uses
`--accent-fg`. Never colour an icon that carries meaning with `--accent` or `--fg-faint`. Why: `--accent` reaches
2.01:1 on white and light `--fg-faint` as little as 2.80:1 ([COL-2, COL-6](02-colour.md)), while an icon that carries
meaning needs 3:1 (WCAG 1.4.11).

**ICO-5 (SHOULD)** One icon per concept and one concept per icon across an app: start from «Concepts» below and add
the app's own concepts to its documentation. Why: people learn an icon once and then trust it everywhere.

**ICO-6 (SHOULD)** Use icon-only controls only for actions people recognise without words (close, open the
navigation, search, copy, theme, language, collapse the sidebar) or where a label does not fit; every other action has
a visible label, with or without an icon. A labelled button may drop its text on phones if it keeps its accessible name
([PAG-3](07-page-anatomy.md)). Why: icons support words; they rarely replace them.

**ICO-7 (MAY)** A mark inside a very small indicator (the tick in a 16 px checkbox, a step marker) may use a heavier
stroke of 2.5–3.5 units. Why: at 12 px the default stroke thins to 1 px and the mark becomes hard to see.

**ICO-8 (MUST)** Icons are not brand marks. Never draw the pom+ logo or an app mark with an icon from the set (a «plus»
icon is not the pom+ plus), and never use an app mark as an icon for anything else. Marks and logos come from
[15 Branding](15-branding.md). Why: a brand that is redrawn from parts stops being recognisable.

## Values

### Sizes

The sizes are the tokens `size.icon.12` to `size.icon.24` in `tokens/base.tokens.json` (`--size-icon-12` to
`--size-icon-24` in `tokens/tokens.css`), which win if a value here ever differs.

| Icon | Where | lotsee |
|---|---|---|
| 12 px | Small badges (20 px tall), small chips (24 px), the open-point pill | `Badge.tsx` 63, `Chip.tsx` 31, `Figures.tsx` 128 |
| 14 px | Small buttons (32 px), badges (24 px), chips (28 px), breadcrumb chevrons and back links, the clear button of a search field, the demo banner | `Button.tsx` 25, `Badge.tsx` 63, `Chip.tsx` 31, `PageHeader.tsx` 67, `AiPage.tsx` 90, `Input.tsx` 222, `DemoBanner.tsx` 15 |
| 16 px | Medium buttons (36 px), small icon buttons (32 px), menu items, icons inside fields, section titles, the toast's close button | `Button.tsx` 26 and 31, `Menu.tsx` 180, `Input.tsx` 137 and 296, `AiPage.tsx` 392, `Toast.tsx` 79 |
| 18 px | Large buttons (44 px), medium icon buttons (36 px), navigation entries, toast icons | `Button.tsx` 27 and 32, `NavList.tsx` 83, `Toast.tsx` 56 |
| 20 px | Large icon buttons (44 px), the page header's icon tile (40 px), small empty states (40 px tile) | `Button.tsx` 33, `PageHeader.tsx` 79–80, `EmptyState.tsx` 51 and 56 |
| 24 px | Empty states (48 px tile) | `EmptyState.tsx` 51 and 56 |

Lucide's defaults (ICO-1): `viewBox="0 0 24 24"`, `fill="none"`, `stroke="currentColor"`, `stroke-width="2"`,
`stroke-linecap="round"`, `stroke-linejoin="round"`. Scaled to 16 px, the stroke draws about 1.33 px wide.

### Concepts

The icon names are Lucide's.

| Concept | Icon | lotsee |
|---|---|---|
| Success, compliant, done | `CircleCheck` | `Badge.tsx` 88–95, `Toast.tsx` |
| Warning, needs attention | `TriangleAlert` | `Badge.tsx` 96–102 and 144–148 |
| Error, refused, not compliant | `CircleX` | `Badge.tsx` 103–109 and 144–148, `Toast.tsx` |
| Information | `Info` | `Badge.tsx` 147, `Toast.tsx` |
| A page could not be loaded | `TriangleAlert`, danger tone | `RouteErrorBoundary.tsx` 69–71 |
| No match for a search or a filter | `SearchX` | `GroupsPage.tsx` 462–464, `AiPage.tsx`, `RunList.tsx` |
| Nothing here yet | the icon of the list's subject | `GroupsPage.tsx` 455–457 (`UsersRound` for groups); `Inbox` for requests, tasks and mails |
| Page not found | `Compass` | `NotFoundPage.tsx` 13 |
| Access denied; a note on privacy | `LockKeyhole` | `AiPage.tsx` 261, `DemoInfoDrawer.tsx` 92 |
| Demo, simulated data | `FlaskConical` | `DemoBanner.tsx` 15, `DemoInfoDrawer.tsx` 69 |
| Open point, not decided yet | `CircleHelp` | `Figures.tsx` 128 |
| A date or a month: a date field, a month picker, the simulated date | `CalendarDays` | `MonthPicker.tsx` 40, `MonthChip.tsx` 15 |
| An end date, something that runs for a limited time | `CalendarClock` | `BudgetDialogs.tsx` 128, `RequestsSection.tsx` 157 |
| The current step, in progress | `Clock3` | `ApprovalStages.tsx` 46, `Callout.tsx` 18–19 |
| Waiting for someone | `Hourglass` | `Callout.tsx` 20, `PocsScreen.tsx` 57 |
| History, the audit log | `History` | `HistorySection.tsx` 21, `AuditTrail.tsx` 139 |
| Real data, a live environment / simulated data | `Building2` / `FlaskConical` | `tenantUi.ts` 8 |
| Switch between environments | `ChevronsUpDown` | `TenantSwitcher.tsx` 58 |
| An image that could not be loaded (CMP-36, provisional) | `ImageOff` | – |
| An external system, a connector | `Plug` | `DemoInfoDrawer.tsx` 80 and 86 |
| Reload | `RotateCw` | `RouteErrorBoundary.tsx` 78 |
| Reset to the start | `RotateCcw` | `RouteErrorBoundary.tsx` 85, `DemoControls.tsx` |
| Start page | `House` | `RouteErrorBoundary.tsx` 81 |
| Back | `ArrowLeft` | `AiPage.tsx` 90, `NotFoundPage.tsx` 24 |
| Between breadcrumb items | `ChevronRight` | `PageHeader.tsx` 67 |
| Loading | `LoaderCircle`, turning (MOT-10), at 12, 16 or 20 px | `Spinner.tsx` 26–27 |
| Filters / sort | `SlidersHorizontal` / `ArrowUpDown` | `GroupsPage.tsx` 3 |
| Theme: System, Light, Dark | `Monitor`, `Sun`, `Moon` | `TopBar.tsx` 118 |
| Language | `Languages` | `LanguageMenu.tsx` 51 |
| Settings / sign out / open the navigation | `Settings` / `LogOut` / `Menu` | `TopBar.tsx` |
| Close, remove | `X` | `Drawer.tsx` 107, `Chip.tsx` 47 |
| Search | `Search` | `Input.tsx` |
| Copy, then copied | `Copy`, then `Check` | `CopyButton.tsx` |
| Download, export | `Download` | `ExportDialog.tsx` |

## Do / Don’t

| Do | Don’t |
|---|---|
| A 16 px icon in a medium button, 18 px in the navigation. | An 18 px icon squeezed into a small 32 px button. |
| An icon-only «Close» button with the accessible name «Close» and the tooltip «Close». | An icon-only button without a name, or with the name «X». |
| A status badge with `CircleX` and the word «Not compliant». | A red `CircleX` alone in a table cell with no label. |
| `--accent-text` for the icon of the current navigation entry. | `--accent` for an icon on a white card. |
| The concept table in the app's docs, extended with the app's own icons. | `FlaskConical` for the demo on one page and for an experiment on the next. |

## Known gaps in the reference

The full list of known gaps is in [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation).

- lotsee uses `FlaskConical` for two concepts: the demo (banner, «What’s real» panel) and the AI-Cockpit's register of
  proofs of concept (`src/modules/ai-cockpit/ui/pages/PocsPage.tsx`). Under ICO-5 an app gives one of them another
  icon.

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-13 Icon set.** Is Lucide the icon set of every pom+ app? Recommendation: yes; it is open source, complete for
  admin tools and available as plain SVG for platforms without an icon package.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- ICO-1: `package.json` line 28 (`lucide-react` 1.60); lotsee imports no other icon library.
- ICO-2: `src/components/ui/Button.tsx` lines 24–34 (icon sizes per button size), `src/shell/NavList.tsx` line 83,
  `src/components/ui/PageHeader.tsx` lines 79–80, `src/components/ui/EmptyState.tsx` lines 51–56.
- ICO-3: `src/components/ui/Button.tsx` lines 83–86 and 128–133 (an icon button's name is also its tooltip);
  `src/components/ui/Badge.tsx` lines 125–135 (a status icon alone is `role="img"` with a label) and 157–169
  (`SeverityIcon`: named, or hidden when its text is shown).
- ICO-4: `src/shell/NavList.tsx` lines 80–87 (inactive and current icon colours); `src/components/ui/Menu.tsx` line
  184 (menu icons in `--fg-muted`, danger items in `--danger-text`).
- ICO-5: the files in «Concepts»; `src/components/ui/TopicIcon.tsx` shows how an app keeps its own concept icons in one
  map.
- ICO-7: `src/components/ui/Checkbox.tsx` lines 65–67 (a 12 px tick with a 3-unit stroke).

## lotsee-specific, not a pom+ rule

- The topic icons of SG Checker's naming concept (`src/components/ui/TopicIcon.tsx`, `TOPIC_ICONS`) belong to that
  module's domain.
