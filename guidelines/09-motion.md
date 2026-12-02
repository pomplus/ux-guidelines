# 09 Motion

Scope: how things move in a pom+ app (easing, durations, springs, entrances, loops) and what changes when a person
asks for reduced motion. Applies to: all pom+ apps.

Motion is fast, calm and purposeful ([PRI-8](01-principles.md)): it shows where something came from or where it went,
and it never makes anyone wait. The easing and duration tokens are in `tokens/base.tokens.json` (`easing.*`,
`duration.*`) and `tokens/tokens.css` (`--easing-*`, `--duration-*`); they win if a value here ever differs.

## Rules

**MOT-1 (MUST)** Ease with the two pom+ curves: **out**, `cubic-bezier(0.16, 1, 0.3, 1)`, for everything that
enters, moves, fills or counts, and **in-out**, `cubic-bezier(0.45, 0, 0.55, 1)`, for sweeps that loop (an
indeterminate progress bar). Three cases may use the platform's standard curves: a change of colour, border, shadow or
opacity, a cross-fade or a small hover lift of 200 ms or less may use the platform's default or any ease-out curve; an
exit of 160 ms or less may use a plain ease-in; and a loop such as the skeleton shimmer may use the platform's
ease-in-out, which is almost the same curve as in-out. Why: one curve family makes every pom+ app feel like the same
product; in these cases the difference between the curves is hard to see.

**MOT-2 (MUST)** Keep durations within the bands of «Durations» below: 80–160 ms for small elements and exits
(tooltips, menus, dismissals), 150 ms for colour, border and shadow changes on controls, 160–200 ms for scrims, page
changes and layout shifts, 220–300 ms for entrances and for content that moves to make room. Only a figure that fills
or counts (700–800 ms) and the fade-out of a background progress bar (400 ms) take longer, and none of them blocks
input; loops repeat every 1.1–1.6 s (MOT-10). Why: short motion explains a change without slowing the work.

**MOT-3 (SHOULD)** Things that travel in space (sheets, dialogs, current-place indicators, switch knobs, toasts) move
on springs: snappy ones for small indicators, soft ones for sheets («Springs» below). Without a spring engine, use the
out curve at 200–280 ms. Why: a spring settles naturally and can be interrupted half-way without a jump.

**MOT-4 (SHOULD)** Content enters with a fade and a short rise of 6–8 px; sections and tiles that enter together follow
each other at 50–60 ms. A page change fades the old page out in 100 ms and brings the new one in over 180 ms with a
6 px rise. Why: people see what is new without watching a show.

**MOT-5 (MUST)** Honour reduced motion. When the system setting asks for it (`prefers-reduced-motion: reduce`), nothing
travels, scales, turns or loops: CSS transitions and animations end at once, script-driven position, size and
transform animations jump to their end state, scrolling jumps instead of gliding, numbers show their final value, and
spinners, shimmers, pulsing dots and sweeps stop. Fades may stay. The screen is complete without any motion. Why:
motion can make people unwell, and the setting is their explicit request.

**MOT-6 (MUST)** Switch the theme or the language in one step: every colour flips in the same frame (transitions are
off while the switch runs); where the platform supports it and motion is allowed, one cross-fade of 180 ms may soften
the change. Why: otherwise elements with a colour transition fade while the rest snaps, and light cards flash on a dark
page. Details: [THM-5](14-theming.md).

**MOT-7 (MUST)** Motion never carries information on its own. A pulsing dot or a moving bar always comes with a label
or a value that reads the same without motion: «Running», «Loading data», a percentage. Why: reduced motion and screen
readers remove the motion, and the meaning has to survive.

**MOT-8 (SHOULD)** «You are here» indicators glide from the old item to the new one instead of jumping: the pill of the
current navigation entry, the underline of the selected tab, the selected pill of a segmented control. Why: the glide
shows what changed.

**MOT-9 (SHOULD)** A number that changes counts to its new value (700 ms, out curve). Assistive technology gets only
the final value, and with reduced motion the final value shows at once. Why: the count draws the eye to the change;
the final value stays the only truth.

**MOT-10 (MUST)** Loops run only while something is in progress (an indeterminate progress bar, a skeleton while
content loads, a pulsing dot while a job runs) and stop when it ends. Why: a loop that keeps running claims that work
is going on when nothing is.

**MOT-11 (SHOULD)** A pressed control answers at once: a button shrinks to 98 % while pressed, a clickable tile to
99 %, and the action itself never waits for an animation. Why: immediate feedback tells people their press counted.

## Values

### Easing

| Name | Value | Token | Use |
|---|---|---|---|
| out | `cubic-bezier(0.16, 1, 0.3, 1)` | `easing.out`, `--easing-out` | Entrances, moves, fills, count-ups, layout shifts (MOT-1). |
| in-out | `cubic-bezier(0.45, 0, 0.55, 1)` | `easing.in-out`, `--easing-in-out` | Indeterminate progress sweeps and other loops (MOT-1). |

### Durations

Durations in milliseconds. In the curve column, «out» and «in-out» are the pom+ curves (MOT-1); «ease-out» is the
reference's framework curve `cubic-bezier(0, 0, 0.2, 1)`; «ease», «ease-in» and «ease-in-out» are the standard CSS
curves; «–» means that no curve is set, so the platform's or the library's default applies. A value without a token
of its own is the reference's exact value, and a new app uses it as given (the dialog's scrim 160 ms, its exit
120 ms); only a motion that no row describes takes the nearest token ([AGENTS.md](../AGENTS.md), A.3).

| What moves | Duration | Curve | Token | lotsee |
|---|---|---|---|---|
| Tooltip appears / disappears | 120 / 80 | out / – | `duration.tooltip` / – | `Tooltip.tsx` 175–176 |
| Tooltip opens on mouse hover, after | 350 | – | `duration.tooltip-delay` | `Tooltip.tsx` 72 |
| Menu opens / closes | 140 / 100 | out / – | `duration.popup` / `duration.exit` | `Menu.tsx` 145–146 |
| Page change: old page out / new page in (6 px rise) | 100 / 180 | ease-in / out | `duration.exit` / – | `App.tsx` 48–50 |
| Colour, border and shadow of buttons, fields, navigation entries | 150 | ease-out, – | `duration.control` | `Button.tsx` 11 (ease-out), `Input.tsx` 22, `NavList.tsx` 59 |
| Dialog scrim in / dialog out | 160 / 120 | – | – / – | `Modal.tsx` 62, 74 |
| Toast leaves | 160 | – | – | `Toast.tsx` 46 |
| Drawer and phone-navigation scrim | 180 | – | `duration.scrim` | `Drawer.tsx` 75, `MobileNav.tsx` 39 |
| Theme or language cross-fade (MOT-6) | 180 | ease | `duration.scrim` | `index.css` 264–268 |
| Sidebar width, content padding | 200 | out | `duration.layout` | `Sidebar.tsx` 25, `AppShell.tsx` 81 |
| Card hover lift (2 px), switch track colour | 200 | ease-out, – | `duration.layout` | `Card.tsx` 17 (ease-out), `Switch.tsx` 53 |
| One-off entrance: fade and 6 px rise | 220 | out | `duration.enter` | `motion.ts` 22–26 |
| Staggered entrance of a child: fade and 8 px rise | 280 | out | `duration.enter-section` | `motion.ts` 16–19 |
| Stagger between siblings entering together | 50–60 | – | `duration.stagger` (50) | `motion.ts` 11, `AiPage.tsx` 411 |
| Toast stack moves up for a pinned bottom bar | 300 | out | – | `Toast.tsx` 106 |
| Top progress bar fades out, after a 150 ms pause | 400 | – | – | `TopProgress.tsx` 27 |
| A number counts to its new value (MOT-9) | 700 | out | `duration.count-up` | `AnimatedNumber.tsx` 24, 42 |
| A gauge fills, after a 50 ms pause | 800 | out | `duration.gauge` | `BudgetGauge.tsx` 150 |
| Indeterminate sweep: top progress bar / progress bar (loops) | 1100 / 1200 | in-out | `duration.sweep` (1200) | `TopProgress.tsx` 34, `ProgressBar.tsx` 55 |
| Skeleton shimmer (loops) | 1600 | ease-in-out | `duration.shimmer` | `index.css` 223 |
| A toast closes by itself / an error toast ([A11Y-14](12-accessibility.md)) | 4000 / 6500 | – | `duration.toast` / `duration.toast-error` | `toast.ts` 14–15 |
| Press: button / clickable tile (MOT-11) | while pressed | – | – | `Button.tsx` 13 (98 %), `StatCard.tsx` 113 (99 %) |

### Springs

Mass 1 unless stated. Springs have no tokens: use the values below as given. Without a spring engine, use the out
curve at 200–280 ms (MOT-3).

| Spring | Stiffness | Damping | Used for | lotsee |
|---|---|---|---|---|
| Snappy | 520 | 40 | Pill of the current navigation entry | `motion.ts` 7, `NavList.tsx` 75 |
| Tab underline | 500 | 40 | Underline of the selected tab | `Tabs.tsx` 159 |
| Segment | 500 | 38 | Selected pill of a segmented control | `SegmentedControl.tsx` 90 |
| Knob | 700 | 38 | Switch knob | `Switch.tsx` 65 |
| Toast in | 520 | 38 | A toast enters | `Toast.tsx` 47 |
| Tile lift | 400 | 30 | A clickable stat tile lifts 2 px on hover | `StatCard.tsx` 111–114 |
| Dialog in | 460 | 34 | A dialog enters (fade, scale from 96 %, 8 px rise) | `Modal.tsx` 72–75 |
| Soft | 380 | 36, mass 0.9 | A drawer slides in from the right | `motion.ts` 8, `Drawer.tsx` 88 |
| Drawer out | 480 | 44 | A drawer leaves | `Drawer.tsx` 87 |
| Phone navigation in / out | 420 / 520 | 38 / 46 | The navigation slides in from the left | `MobileNav.tsx` 51–52 |
| Progress fill | 120 | 24 | A determinate progress bar fills | `ProgressBar.tsx` 62 |
| Top progress fill | 90 | 22 | The 2 px top progress bar, when the total is known | `TopProgress.tsx` 41 |

### Reduced motion (MOT-5)

| Kind of motion | With reduced motion |
|---|---|
| CSS transitions and animations | Last 0.01 ms and run once: they end at once. |
| Script-driven position, size and transform animations | Jump to the end state. |
| Fades | May stay. |
| Scrolling into view | Jumps (no smooth scrolling). |
| Counting numbers | Show the final value at once. |
| Spinner, shimmer, pulsing dot, sweep | Stop; the label or value stays (MOT-7). |
| Theme and language cross-fade | Off: the switch is instant. |

## Do / Don’t

| Do | Don’t |
|---|---|
| Fade a new section in with a 6 px rise. | Slide whole pages in from the side. |
| Move keyboard focus into a drawer as soon as it opens. | Wait for the drawer's spring to settle before it accepts input. |
| Under reduced motion, show a still spinner with its «Loading» label. | Swap the spinner for another moving indicator. |
| Flip the theme in one frame. | Let colour transitions run during a theme switch. |
| Fill a gauge once when it appears. | Loop, bounce or pulse a figure to draw attention. |

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- MOT-1, MOT-3, MOT-4: `src/lib/motion.ts` (`EASE_OUT`, `SPRING_SNAPPY`, `SPRING_SOFT`, `stagger()`, `fadeRise`,
  `enter`); `src/App.tsx` lines 45–51 (the page change).
- MOT-2, MOT-3: the components named in «Durations» and «Springs» (`src/components/ui/`, `src/shell/`).
- MOT-5: `src/styles/index.css` lines 294–302 (the global reduced-motion block); `src/main.tsx` line 38
  (`<MotionConfig reducedMotion="user">`: Motion 14.4 then makes position, size and transform animations instant and
  keeps fades); `src/components/ui/Tabs.tsx` lines 62–63 (scrolling without the smooth behaviour);
  `src/shell/useApplyTheme.ts` lines 29–37 (no cross-fade with reduced motion).
- MOT-6: `src/shell/useApplyTheme.ts` (`withoutTransitions`, `crossFade`, `switchTheme`, `switchLocale`) and
  `src/styles/index.css` lines 252–268.
- MOT-7, MOT-10: `src/components/ui/Badge.tsx` lines 42–43 and 69–74 (the dot pulses only for a live or loading
  state); `src/shell/TopProgress.tsx` (a labelled progress bar that exists only while a module reports activity).
- MOT-8: `src/shell/NavList.tsx` lines 70–76, `src/components/ui/Tabs.tsx` lines 154–160,
  `src/components/ui/SegmentedControl.tsx` lines 85–91 (indicators shared between items, so they glide).
- MOT-9: `src/components/ui/AnimatedNumber.tsx` (the count, the final value for screen readers, reduced motion).
- MOT-11: `src/components/ui/Button.tsx` line 13, `src/components/ui/StatCard.tsx` lines 111–114.

## lotsee-specific, not a pom+ rule

- The logo's hover turn (a 78° spring) and the splash «landfall» (1920 ms, with curves of its own) are lotsee's brand
  motion: `docs/LOGO.md`, «Motion». The general rule for any splash is [BRD-8](15-branding.md).
- Motion for React (`motion/react`) and Tailwind's `duration-*` classes are lotsee's tools, not requirements.
