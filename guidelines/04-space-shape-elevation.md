# 04 Space, shape and elevation

Scope: spacing, sizes of controls, corner radii, borders, shadows and the order of layers. Applies to: all pom+ web
apps.

## Rules

**SPC-1 (MUST)** Spacing comes from one scale on a 4 px grid, with 2 px fine steps for the inside of small components:
`--space-2` to `--space-32` (2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 32 px). The few larger distances that the tables of
this chapter give, such as the 56 px padding of an empty state, are used as given; they stay on the 4 px grid. Why:
one scale gives every screen the same rhythm, and agents never have to guess a value.

**SPC-2 (MUST)** Controls have three heights: sm 32 px, md 36 px (the default), lg 44 px (`--size-control-sm`, `-md`,
`-lg`), shared by buttons, text fields and selects; icon buttons are squares of the same sizes. Other fixed heights are
in «Sizes» below. Why: controls of the same size line up in a row of mixed buttons and fields.

**SPC-3 (SHOULD)** Use the paddings in «Paddings» below: 20 px inside cards, dialogs and drawers. On phones (below
640 px, [LAY-12](05-layout.md)) a card whose content needs the width, such as a KPI tile, a form or a detail card,
may use 16 px, as the reference does. Why: the same padding everywhere makes a card look like a card in every app.

**SPC-4 (SHOULD)** Use the distances in «Rhythm» below: 24 px under the page header (32 px from 1024 px), 16 px
between sections (20 px from 1024 px), 6 px between a label and its control. Why: consistent distances show what
belongs together without extra lines or boxes.

**SPC-5 (MUST)** Use only the six radii: 4, 6, 8, 12, 16 px and full (`--radius-sm` to `--radius-2xl`,
`--radius-full`), each for the elements listed in «Radii». Why: the radius tells the kind of element at a glance:
8 px is something you operate, 12 px a container or panel, 16 px a dialog or a large floating panel.

**SPC-6 (MUST)** Borders are 1 px `--border`; interactive elements darken to `--border-strong` on hover. A dashed
`--border-strong` frame means «empty» (an empty state inside a section), a dashed amber frame means «not decided» (an
open point, [16 Demo and simulated data](16-demo-and-simulated-data.md)). A selected element may tint its border with
the accent at 30–50 %; a note may tint its border with its tone at 25–30 %. Why: dashed always means «not there yet»,
so it must never be used for decoration.

**SPC-7 (MUST)** Elevation uses three shadows and one glow, nothing else: `--shadow-sm` for things resting on the page,
`--shadow-md` for interactive cards on hover, `--shadow-lg` for everything that floats (menus, tooltips, toasts,
drawers, dialogs), and `--glow-accent` only on the primary button's hover and the top progress bar. Interactive cards
lift by 2 px on hover. Why: the shadow tells how far an element is from the page; mixed shadows make that unreadable.

**SPC-8 (MUST)** Layers use one z-index scale in every app («Layers» below). Values below 20 are local to a component
(a selected pill above its siblings). Why: with one scale, a tooltip is above a dialog and a toast above both, in
every app and without trial and error.

**SPC-9 (SHOULD)** Nest corners: a rounded element inside a rounded container with padding uses the container's radius
minus the padding. Examples: menu 12 px with 4 px padding, so items 8 px; the segmented control's track 8 px with 2 px
padding, so its pills 6 px. Why: parallel curves look calm; equal radii inside each other look pinched.

## Values

### Sizes

| Element | Size (px) | Token |
|---|---|---|
| Button, text field, select: sm / md / lg | 32 / 36 / 44 high | `--size-control-sm` / `-md` / `-lg` |
| Icon button: sm / md / lg | 32 / 36 / 44 square | `--size-control-sm` / `-md` / `-lg` |
| Navigation entry | 36 high | `--size-control-md` |
| Filter chip; status tab; segmented option (md) | 32 high | `--size-control-sm` |
| Segmented option (sm); chip (md); active-filter chip | 28 high | none |
| Tab | 40 high | none |
| Chip (sm); badge (md); icon-only status badge | 24 high | none |
| Badge (sm); key cap | 20 high | none |
| Checkbox | 16 square | none |
| Switch: md / sm | 20 × 36 / 16 × 28 | none |
| Avatar: xs / sm / md / lg | 20 / 24 / 32 / 40 round | none |
| Icon tile: list line / KPI tile / dialog header / page header / empty state | 24 / 32 / 36 / 40 / 48 (40 small) | none |
| Top bar; header and footer rows of the sidebar | 56 high | `--size-topbar` |
| Demo banner | 32 high | `--size-demo-banner` |
| Sticky section navigation strip | 48 high | none |

The frame (sidebar, rail, content width) is in [05 Layout](05-layout.md); icon sizes are in [10 Icons](10-icons.md).

### Paddings

| Element | Padding (px) |
|---|---|
| Page content (`main`) | 16 sides, 24 top and bottom; sides 24 from 640 px; 32 all round from 1024 px |
| Card header / content / footer | 20 sides and top, 12 bottom / 20 sides and bottom / 20 × 12 |
| Stat (KPI) tile | 16; 20 from 640 px |
| Dialog header / body / footer | 20 sides and top, 12 bottom / 20 sides and bottom / 20 × 12 |
| Drawer header / body / footer | 20 × 16 / 20 / 20 × 12 |
| Menu panel; menu item | 4; 10 × 6 |
| Tooltip | 10 × 6 |
| Popover | 16 |
| Toast | 14 left, 12 top and bottom, 8 right (room for the close button) |
| Note (inline message in a tone) | 14 × 10 |
| Button sm / md / lg | 12 / 14 / 20 at the sides |
| Text field sm / md / lg | 10 / 12 / 14 at the sides |
| List row (comfortable) | 16 × 12 |
| Table cell; table header cell | 12 × 10; 12 × 8 |
| Empty state: md / sm | 24 × 56 / 16 × 32 |
| Page form in a card | 16 × 20; 24 × 24 from 640 px |

### Rhythm

| Between | Distance (px) |
|---|---|
| The page header and the content | 24; 32 from 1024 px |
| The rows of the page header (breadcrumb, title row, toolbar) | 16 |
| The page title and its lead; the lead and the meta row | 6; 12 |
| Sections of a page | 16; 20 from 1024 px |
| KPI tiles | 12; 16 from 640 px |
| Cards in a grid | 16 |
| Fields of a form in a dialog; sections of a long page form | 16; 32 |
| A label and its control; a control and its hint | 6 |
| Buttons in a row; chips in a row | 8; 6 |
| Navigation entries; before a navigation section label | 2; 20 |
| Facts in a grid (columns × rows) | 24 × 14 |

### Radii

| Token | Value | Used for |
|---|---|---|
| `--radius-sm` | 4 px | Inline code, text links such as breadcrumb links. |
| `--radius-md` | 6 px | The global focus outline, segmented and status-tab pills, the top corners of tabs, skeleton blocks, delta chips, small buttons inside fields, chips and toasts. |
| `--radius-lg` | 8 px | Buttons, text fields, selects, navigation entries, menu items, chips, tooltips, notes, the segmented control's track, icon tiles of 32–36 px. |
| `--radius-xl` | 12 px | Cards, menus, toasts, list and table containers, popovers, suggestion lists, code blocks, icon tiles of 40–48 px. |
| `--radius-2xl` | 16 px | Dialogs, the crash screen's card, floating action bars and other large floating panels. |
| `--radius-full` | pill | Badges, filter chips, active-filter chips, count pills, avatars, switches, progress and meter tracks, status dots. |

### Elevation

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--shadow-sm` | `0 1px 2px rgb(16 24 40 / 0.06)` | `0 1px 2px rgb(0 0 0 / 0.4)` | Cards at rest, buttons with a fill or an outline, text fields, the current navigation pill, the selected pill of a segmented control, icon tiles, switch knobs. |
| `--shadow-md` | `0 4px 12px -2px rgb(16 24 40 / 0.08), 0 2px 4px -2px rgb(16 24 40 / 0.05)` | `0 4px 14px -2px rgb(0 0 0 / 0.5), 0 2px 4px -2px rgb(0 0 0 / 0.4)` | Interactive cards and tiles on hover. |
| `--shadow-lg` | `0 18px 40px -12px rgb(16 24 40 / 0.18), 0 6px 12px -6px rgb(16 24 40 / 0.08)` | `0 20px 44px -12px rgb(0 0 0 / 0.7), 0 6px 12px -6px rgb(0 0 0 / 0.5)` | Menus, tooltips, toasts, popovers, drawers, dialogs, the phone navigation, floating bars, the visible skip link. |
| `--glow-accent` | `0 0 0 1px rgb(18 210 104 / 0.35), 0 8px 28px -8px rgb(18 210 104 / 0.45)` | the same | The primary button on hover; the top progress bar. |

### Layers

| Layer | z-index | Token |
|---|---|---|
| Local stacking inside a component | below 20 | none |
| Sticky bars inside a page: section navigation, form footers | 20 | `--z-sticky` |
| The top bar; bars that float over the content, such as the bulk action bar | 30 | `--z-topbar` |
| The sidebar; floating page controls (back to top, bottom bars); popups anchored in the page | 40 | `--z-sidebar` |
| Menus and suggestion lists | 50 | `--z-menu` |
| Bottom sheets a page opens itself | 90 | `--z-sheet` |
| Drawers and the phone navigation | 100 | `--z-drawer` |
| Dialogs | 110 | `--z-dialog` |
| Sheets that open over a dialog or drawer | 120 | `--z-dialog-sheet` |
| Popovers | 160 | `--z-popover` |
| Tooltips | 200 | `--z-tooltip` |
| Toasts | 300 | `--z-toast` |
| The 2 px top progress bar | 400 | `--z-progress` |
| A splash screen, where an app has one | 450 | `--z-splash` |
| The «Skip to content» link while it has focus | 500 | `--z-skip-link` |

## Do / Don’t

| Do | Don’t |
|---|---|
| `--space-20` inside a card. | 18 px «because it looked better». |
| A 36 px button next to a 36 px text field. | A 40 px button next to a 36 px field. |
| `--radius-xl` for a card and `--radius-lg` for the buttons in it. | The same 16 px radius on cards, buttons and inputs. |
| `--shadow-lg` for a menu. | A custom shadow, or a menu without a shadow that blends into the card below it. |
| `--z-dialog` for a dialog. | `z-index: 9999`. |
| A dashed frame for an empty list. | A dashed frame as decoration around a filled card. |

## Known gaps in the reference

lotsee at `ffdc458` does not keep every rule of this chapter. New apps follow the rules;
[OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation) lists the gaps with a proposed
fix.

- **Radii outside the set (SPC-5):** 5 px for the checkbox box and the key cap (`src/components/ui/Checkbox.tsx` line
  59, `src/components/ui/Kbd.tsx` line 9) and 3 px for a highlighted match in a suggestion list
  (`src/components/ui/Combobox.tsx` line 67). New apps use `--radius-sm` (4 px).
- **The glow beyond its two uses (SPC-7):** the AI-Cockpit's «submitted» confirmation and SG Checker's builder
  preview, when it is ready, also use `--glow-accent`. Whether a moment of success is a third use is for the owner to
  decide.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- `src/styles/index.css` lines 86–89 (shadows, light) and 128–130 (dark).
- `src/components/ui/Button.tsx` lines 9–34: sizes, radius, shadows and the glow of the primary button.
- `src/components/ui/Input.tsx` lines 21–34: the heights and side paddings of text fields.
- `src/components/ui/Card.tsx`: radius 12, 1 px border, `--shadow-sm`, the 2 px lift on hover, paddings of 20.
- `src/components/ui/Modal.tsx` line 77 and `src/components/ui/Drawer.tsx` lines 95–118: radius 16, paddings.
- `src/components/ui/Menu.tsx` lines 148 and 177: radius 12 with 4 px padding, items radius 8 (SPC-9).
- `src/components/ui/SegmentedControl.tsx` lines 56 and 78: track radius 8 with 2 px padding, pills radius 6.
- `src/components/ui/EmptyState.tsx` line 43: the dashed `--border-strong` frame.
- `src/modules/ai-shared/ui/kit/Figures.tsx` lines 118–132: the dashed amber frame of an open point.
- `src/components/ui/PageHeader.tsx` lines 46, 76–89: the header's distances; `src/shell/AppShell.tsx` line 86: the page
  paddings.
- `src/modules/ai-shared/ui/kit/AiPage.tsx` lines 367–415: section cards and the 16/20 px stack.
- Layers: `src/modules/sg-checker/pages/concept/SectionNav.tsx` line 97, `src/shell/TopBar.tsx` line 39,
  `src/modules/sg-checker/pages/groups/BulkActionBar.tsx` line 162, `src/shell/Sidebar.tsx` line 24,
  `src/components/ui/Menu.tsx` line 148, `src/modules/sg-checker/pages/builder/MobilePreview.tsx` line 37,
  `src/components/ui/Drawer.tsx` line 68, `src/shell/MobileNav.tsx` line 32, `src/components/ui/Modal.tsx` line 55,
  `src/modules/ai-shared/ui/demo/DemoMenu.tsx` line 171, `src/modules/ai-shared/ui/kit/InfoPopover.tsx` line 110,
  `src/components/ui/Tooltip.tsx` line 179, `src/components/ui/Toast.tsx` line 102, `src/shell/TopProgress.tsx` line
  24, `src/brand/SplashScreen.tsx` line 86, `src/shell/AppShell.tsx` line 69.

## lotsee-specific, not a pom+ rule

- The code block's header shows three decorative dots in `--border-strong` (`src/components/ui/CodeBlock.tsx` lines
  77–81).
