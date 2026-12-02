# Checklist for a UI change

Go through this list before you call a UI change done: a new screen, a changed screen, a new component, a proof of
concept. The ids in brackets are the rules behind each item; read them when an item is unclear.

For every item, say how you checked it (screenshots in light and dark, at 390 px and on a desktop; a walk with the
keyboard; both languages; a test) or write «not applicable» with the reason. Never mark an item done without a check.
Coding agents report the list as [AGENTS.md](AGENTS.md), A.5, describes.

## Look

1. **Only tokens.** No raw colour value and no colour from a framework's palette (a token at a percentage is
   `color-mix()` of the token); no size, radius, shadow, layer (z-index), duration or easing curve that neither a token
   nor a chapter's table gives ([AGENTS.md](AGENTS.md), A.3). (PRI-2, COL-1, TYP-4, SPC-1, SPC-2, SPC-5, SPC-7, SPC-8,
   MOT-1, MOT-2)
2. **Accent only where it is allowed**, and at most one primary button per region. (COL-3, PAG-3)
3. **Status by tone and by an icon, a label or a pattern**, never by colour alone; the app's statuses map onto the
   tones in one documented place. (COL-4, COL-9, COL-13)
4. **Light and dark** checked on every changed screen, including dialogs, drawers, menus, toasts, and empty and error
   states. (THM-1, THM-7)
5. **No flash** of the wrong theme or of a white page when the app loads. (THM-3)

## Layout

6. **390 px wide:** the page never scrolls sideways, nothing is clipped, every action can be reached, filters sit in a
   drawer and tables show as cards; the viewport tag is set and zoom is not limited. Also checked at 1024 px (the
   sidebar appears) and on a wide desktop (1360 px or more). (LAY-2, LAY-6, LAY-12, PAG-6, PAG-12)
7. **Page header:** one h1, a description, and the actions placed as LAY-7 says. (PAG-1, LAY-7)
8. **Page states** wherever they can occur: loading skeleton, empty («nothing here yet» and «no match»), error, not
   found (a page, and an item behind a link), access denied, partial data. (PAG-18, PAG-19, PAG-20, PAG-21, PAG-22,
   PAG-23, PAG-28, PAG-29)

## Language

9. **Both languages**, switched while the app runs, on every changed screen: no raw message keys, no unfilled
   `{placeholders}`, no English left in German, plural forms right for 0, 1 and many. (LNG-1, LNG-3)
10. **Typography of text:** German in Swiss spelling (`ss`, no sharp s) and with «…»; English with «…» and ’; a real
    minus (−) for negative numbers; numbers, amounts, dates, times, ranges and durations as LNG-11 to LNG-13 and LNG-18
    say, in both languages and in the device's time zone. (LNG-6, LNG-7, LNG-8, LNG-9, LNG-10, LNG-11, LNG-12,
    LNG-13, LNG-18, LNG-19)
11. **Long German words** do not break the layout: KPI labels, buttons and tabs at 390 px. (TYP-7)

## Keyboard and assistive technology

12. **Tab through the screen:** focus is visible everywhere and moves in a logical order; the skip link works.
    (A11Y-2, NAV-9)
13. **Keyboard patterns:** menus, tabs, segmented controls, lists, dialogs and drawers work with the keyboard; Esc
    closes; focus returns to where it came from; Back closes an open drawer. (A11Y-3, NAV-8, NAV-14)
14. **Names and announcements:** icon-only controls have names; live counts and errors are announced; images and marks
    have the right names, or none when they are decorative. (A11Y-4, A11Y-5, ICO-3)
15. **Reduced motion on:** nothing travels, turns or loops, and the screen is complete. (MOT-5)

## Privacy

16. **No personal data in the URL, the page title or the history:** no name, sign-in name (UPN) or mail address.
    Search text that may contain a name stays in memory. (PRV-1, PRV-2, PRV-3)
17. **Browser storage:** no new key holds business or personal data, and every new key starts with the app's id and
    is documented. (PRV-4, PRV-11)
18. **No new request to a third party** while the app runs (fonts, CDNs, analytics). (PRV-6)

## Demo

19. **Simulated data:** the demo banner and the «What’s real» panel are up to date, undecided points are marked, and
    the demo data is fictional unless the owner decided otherwise. (DEM-1, DEM-2, DEM-3, DEM-7)

## Brand

20. **pom+ brand:** the «by pom+» credit is there, its logo inline with fills from the tokens; where the app has a
    mark, the mark and the favicon come from the family of marks, and an app without one shows its name in text and
    no favicon of its own; logos are SVG, never live text. (BRD-2, BRD-3, BRD-4, BRD-5, BRD-6, BRD-9)

## Process

21. **The app's own checks ran** (type check, tests, build), and their exact commands and results are reported.
    ([AGENTS.md](AGENTS.md), A.5)

## Report template

Copy this into the change summary or the pull request and fill in every line:

```text
UI checklist, pom+ UX guidelines 0.1.0
 1 Only tokens:
 2 Accent:
 3 Status tones:
 4 Light and dark:
 5 No flash:
 6 390 px, 1024 px, wide desktop:
 7 Page header:
 8 Page states:
 9 Both languages:
10 Typography of text:
11 Long German words:
12 Focus and tab order:
13 Keyboard patterns:
14 Names and announcements:
15 Reduced motion:
16 No personal data in URL or title:
17 Browser storage:
18 Third-party requests:
19 Simulated data:
20 pom+ brand:
21 Own checks (commands and results):
```
