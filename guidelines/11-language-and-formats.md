# 11 Language and formats

Scope: the languages of pom+ apps, how text is written in each, and how numbers, money, dates, times and lists are
formatted. Applies to: all pom+ apps.

## Rules

### Languages

**LNG-1 (MUST) · provisional (G-7) for PoCs** Every pom+ app speaks English and German. Without a choice it follows
the device: the first German (`de-*`, also `gsw`) or English (`en-*`) entry of the preferred languages wins, any other
language gives English, and a change of the device language is followed while the app runs. An explicit choice in the
top bar or in Settings is kept per browser; «Use device language» removes it. Until G-7 is answered, a PoC MAY start in
one of the two languages but MUST keep every string in a message catalogue (LNG-3). Why: pom+ works in both languages,
and the device setting is the best first guess.

**LNG-2 (MUST)** The locales are British English (`en-GB`) and Swiss Standard German (`de-CH`): for the text, for every
number and date format, and for `lang` on the root element, which is set before the first paint
([THM-3](14-theming.md)). Why: spelling, formats and hyphenation then match what people in Switzerland expect.

**LNG-3 (MUST)** No hard-coded UI strings. Every word a person reads or hears comes from the message catalogue: visible
text, accessible names, tooltips, toasts, document titles, empty and error states, export headers. German has the same
keys and the same `{placeholders}` as English; plural forms are complete (`one` and `other`, and `zero` where exactly 0
reads differently, such as «Today» or «No current budget yet»); messages hold no markup, and parts such as code or a
link go in as parameters. An automated check compares the two catalogues. Why: a missing text then fails a check
instead of a person, and the second language is a translation, not a rewrite.

**LNG-4 (MUST)** Translate while rendering, never when a module loads. Why: the language can change while the app
runs, and every text, number and date has to follow without a reload.

**LNG-5 (MUST)** Text the system generates (notifications, log and audit lines, tasks) is stored as a code with
parameters and rendered in the UI language of the moment. What people entered (names, reasons, comments) stays exactly
as entered, and names that are the same in every language (product, person and tenant names) are never translated.
Why: a stored sentence stays in the language of whoever happened to trigger it.

### Writing

**LNG-6 (MUST)** German uses Swiss spelling: `ss`, never the sharp s (U+00DF); and the quotation marks «…», never
„…“, “…” or "…". Why: this is how Swiss Standard German is written, and readers notice when it is not.

**LNG-7 (MUST) · provisional (G-8)** English quotes UI labels, values and names inside a sentence with «…», as German
does («Active», «No owner»), and uses the typographic apostrophe ’ («What’s real»): no straight quotes ("…", '…') and
no “…” in messages. Code that needs straight quotes goes in as a parameter. Why: one quoting style in both languages
keeps translations aligned and makes quoted labels stand out.

**LNG-8 (MUST)** Use the right characters: the minus sign − (U+2212) for negative numbers and deltas, a plus sign for
positive deltas; the en dash – (U+2013) for a missing value; the ellipsis … (U+2026) as one character; the middle dot
· (U+00B7) between the items of a meta line or a document title; a no-break space (U+00A0) between a currency code and
its amount. Why: a hyphen is not a minus and three dots are not an ellipsis; the right characters read, align and
break correctly.

**LNG-9 (MUST)** Product and app names are written exactly as defined, everywhere a person sees them. The app's README
defines the spelling, and an automated check guards it. A coined name (lotsee, SG Checker, AI-Cockpit) is the same in
both languages. A descriptive name, one that says in words what the app or a part of it does, is a catalogue message
like any other text, with a German form that the README defines next to the English one: lotsee's module
«Infrastructure & Lifecycle» is «Infrastruktur & Lifecycle» in German. Why: a name that is spelled three ways looks
like three products, and a descriptive name left in English is English in the German interface. Example: lotsee is
always lowercase.

**LNG-10 (SHOULD) · provisional (G-11) for the German form of address** Write short, concrete and polite. Labels,
titles and buttons use sentence case. A button says what it does («Export groups», «Reset demo data»), never just
«OK». An error says what happened and what to do next («This page could not be loaded» … «reload the page, or go to
the start page»). German addresses people neutrally or with «Sie». Why: people act faster on one precise sentence than
on a polite paragraph.

### Formats

**LNG-11 (MUST)** Numbers are grouped by locale: «1,234,567» in English, «1’234’567» in German with the typographic
apostrophe ’ (U+2019) whatever the locale data of the browser or runtime says; the decimal separator is the point in
both. Numbers people compare use tabular figures ([TYP-3](03-typography.md)). Why: current Unicode CLDR data (48)
groups `de-CH` with the ASCII apostrophe ', older data with ’; without normalising, the same app formats differently
from one browser to the next.

**LNG-12 (MUST)** Money puts the ISO code before the amount, joined by a no-break space: «CHF 1,234.50» /
«CHF 1’234.50»; negative «CHF −1’234.50»; an amount that rounds to zero carries no sign («CHF 0.00»); 2 decimals by
default, 0 for whole amounts such as budgets («CHF 500»); a signed change reads «CHF +200». Why: the code first reads
the same in both languages and never wraps away from its amount.

**LNG-13 (MUST)** Dates and times: with the month name «20 Nov 2026» / «20. Nov. 2026»; numeric for tables and business
dates «20/11/2026» / «20.11.2026»; with the time «20 Nov 2026, 14:05» / «20. Nov. 2026, 14:05»; a month «November 2026»;
the 24-hour clock in both languages. Web apps put the machine-readable value into `<time datetime>`. Why: these are the
forms people in Switzerland read without thinking, in either language.

**LNG-14 (SHOULD)** Recent events may show a relative time, with the absolute date next to it or as its tooltip:
«just now», «5 min ago», «3 h ago», «yesterday», «4 days ago», then «1 week ago», «1 month ago», «1 year ago»; ahead
«in 10 min», «tomorrow»; German «gerade eben», «vor 5 Min.», «vor 3 Std.», «gestern», «vor 4 Tagen», «in 10 Min.»,
«morgen». A simulation counts from its simulated clock ([DEM-5](16-demo-and-simulated-data.md)). Why: «yesterday» is
quicker to read than a date, and the date stays available when it matters.

**LNG-15 (MUST)** Lists are joined by the locale's rules: «A, B and C» / «A, B und C», «A or B» / «A oder B».
Percentages read «25%» in both languages, «33.3%» with one decimal. Why: a list joined by hand reads wrong in the other
language.

**LNG-16 (MUST)** An export follows the UI language at the moment of the export: column headers, labels, the language
of a summary. File names stay technical and are not translated. Why: the file reads like the screen it came from, and
scripts that process it do not break when someone switches language.

**LNG-17 (MUST)** The language switch shows each language in its own name, «English» and «Deutsch», whatever the
current UI language, and marks each name with its language (`lang`). Where there is room it also shows the code, «EN»
or «DE». Why: a person who cannot read the current language still finds their own.

**LNG-18 (SHOULD)** Dates with a weekday, ranges and durations take the forms in «Weekdays, ranges and durations»
below: «Fri 20 Nov», «14:00–15:30», «Fri 20 Nov, 14:00–15:30», «1 h 30 min». The shared helpers format dates and
ranges with the runtime's Intl in the UI locale (`formatRange` for a range, with the options of LNG-13), with one
correction: German drops the «Uhr» that Intl adds to a time range, because the times of LNG-13 never carry it. A
duration is a catalogue message with the abbreviations of the relative times (LNG-14). Why: booking and planning
screens show these forms on every line, and two helpers that write them differently make a screen look careless.

**LNG-19 (MUST)** Dates and times show in the device's time zone, the default of the runtime's Intl: the shared
helpers set no time zone of their own. Why: people read times in the zone they are in, and one zone for every helper
keeps a screen consistent.

**LNG-20 (SHOULD) · provisional (G-23)** A time that belongs to a place in another time zone than the device's (a
meeting room in another country) shows the place's local time and names the zone with the short name Intl gives:
«14:00 CET» / «14:00 MEZ». Times in the device's zone carry no zone name. Why: a person who books a room abroad means
the room's local time, and a time without its zone would be off by the difference.

## Values

### Numbers, money and dates

| Kind | English (`en-GB`) | German (`de-CH`) |
|---|---|---|
| Number | 1,234,567 | 1’234’567 |
| Decimal | 1,234.5 | 1’234.5 |
| Signed change | +3 / −2 / 0 | +3 / −2 / 0 |
| Percentage | 25%, 33.3% | 25%, 33.3% |
| Money | CHF 1,234.50 | CHF 1’234.50 |
| Money, negative | CHF −1,234.50 | CHF −1’234.50 |
| Money, whole amount | CHF 500 | CHF 500 |
| Money, signed change | CHF +200 | CHF +200 |
| Date with month name | 20 Nov 2026 | 20. Nov. 2026 |
| Date, numeric | 20/11/2026 | 20.11.2026 |
| Date and time | 20 Nov 2026, 14:05 | 20. Nov. 2026, 14:05 |
| Time | 14:05 | 14:05 |
| Month | November 2026 | November 2026 |
| List | A, B and C / A or B | A, B und C / A oder B |
| Missing value | – | – |

### Relative times

| Distance | English | German |
|---|---|---|
| Under 45 seconds | just now | gerade eben |
| Under an hour | 5 min ago / in 10 min | vor 5 Min. / in 10 Min. |
| Under a day | 3 h ago | vor 3 Std. |
| One day | yesterday / tomorrow | gestern / morgen |
| Under a week | 4 days ago | vor 4 Tagen |
| From a week | 1 week ago, 3 weeks ago, 1 month ago, 11 months ago, 1 year ago, in 2 months | vor 1 Woche, vor 3 Wochen, vor 1 Monat, vor 11 Monaten, vor 1 Jahr, in 2 Monaten |

### Weekdays, ranges and durations

LNG-18 and LNG-20. The dates and ranges are the output of Node.js 24.20 (ICU 78.3, CLDR 48) for 20 November 2026,
14:00 to 15:30, with the options in the second column, after the one correction of LNG-18. Where Intl puts spaces
around the dash of a range, they are thin spaces (U+2009). A browser with other locale data may differ in such
details; the helpers' tests pin the values the app uses.

| Kind | Intl options | English (`en-GB`) | German (`de-CH`) |
|---|---|---|---|
| Date with its weekday | `weekday: 'short'`, `day: 'numeric'`, `month: 'short'` | Fri 20 Nov | Fr., 20. Nov. |
| The same with the year | and `year: 'numeric'` | Fri, 20 Nov 2026 | Fr., 20. Nov. 2026 |
| Time range | `hour: '2-digit'`, `minute: '2-digit'` | 14:00–15:30 | 14:00–15:30 |
| A day and a time range | weekday, day and month, hour and minute | Fri 20 Nov, 14:00–15:30 | Fr., 20. Nov., 14:00–15:30 |
| Days in one month | day, month and year | 20 – 22 Nov 2026 | 20.–22. Nov. 2026 |
| A range across days | day, month and year, hour and minute | 20 Nov 2026, 14:00 – 21 Nov 2026, 10:00 | 20. Nov. 2026, 14:00 – 21. Nov. 2026, 10:00 |
| Duration | none: catalogue messages | 45 min / 1 h / 1 h 30 min / 2 days | 45 Min. / 1 Std. / 1 Std. 30 Min. / 2 Tage |
| A time with its zone (LNG-20) | hour and minute, `timeZoneName: 'short'` | 14:00 CET | 14:00 MEZ |

### Characters

| Character | Code point | Use |
|---|---|---|
| − minus | U+2212 | Negative numbers and deltas |
| – en dash | U+2013 | A missing value; a range in prose («lines 5–11») |
| … ellipsis | U+2026 | Shortened text, «View as …» |
| · middle dot | U+00B7 | Between facts in a meta line; between the parts of a document title |
| ’ apostrophe | U+2019 | English apostrophes; the German thousands separator |
| «…» guillemets | U+00AB, U+00BB | Quotation marks in both languages |
| no-break space | U+00A0 | Between a currency code and its amount |

## Do / Don’t

| Do | Don’t |
|---|---|
| `t('budgetUsed', { amount })` with «{amount} used» in the catalogue. | `amount + ' used'` in the component. |
| Store a notification as `{ code: 'budget.stopped', params }` and render it when shown. | Store the sentence «Budget stopped» in the language of the moment. |
| «Anna Muster» shown as entered, in both languages. | Translate or reformat a name someone typed. |
| «CHF −1’234.50» | «-1234.5 CHF», «CHF -1'234.50», «Fr. 1234.50» |
| The message `Delete «{name}»?`, the name passed as a parameter. | The message `Delete "{name}"?` with straight quotes. |
| A plural message with `one` and `other`. | «1 groups», or «group(s)». |

## Known gaps in the reference

The full list of known gaps is in [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation).

- Five catalogues of SG Checker (`sgChecker.builder`, `.concept`, `.dataStates`, `.groups`, `.naming`) still use
  straight apostrophes or “…” in English. lotsee's catalogue test skips them for LNG-7 until they are converted
  (`src/i18n/catalog.test.ts` lines 44–54).

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-7 Bilingual proofs of concept.** Must every PoC ship English and German from day one, and is French (Romandie)
  needed? Recommendation: MUST for apps used beyond their own team; a PoC MAY start in one language but keeps every
  string in a catalogue from the start. No French for now; the catalogues leave room for it.
- **G-8 Quotation marks in English.** Confirm lotsee's house rule that English quotes UI labels with «…» (unusual in
  British English, deliberate in lotsee). Recommendation: keep it; one quotation style in both languages.
- **G-11 German form of address.** Neutral or «Sie» (as in lotsee), or «du»? Recommendation: neutral or «Sie».
- **G-23 Time zones of places.** Should a time that belongs to a place in another time zone show that place's time and
  name its zone? Recommendation: yes, with Intl's short name, and only when the zone differs from the device's
  (LNG-20).

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- LNG-1, LNG-2: `src/i18n/locale.ts` lines 1–48 (detection, `en-GB` / `de-CH`, the stored choice `lotsee.locale`);
  `index.html` lines 23–58 (the same rule before the first paint); `src/shell/settings/GeneralSettings.tsx`, section
  «Language» («Use device language»); `docs/ARCHITECTURE.md`, «Internationalisation».
- LNG-3, LNG-6, LNG-7, LNG-9: `src/i18n/catalog.test.ts` (same keys and placeholders, complete plurals, no sharp s, no
  German or straight quotes, no markup, English quotes and apostrophes, the product name in lowercase);
  `src/i18n/translate.ts` lines 43–54 (plural forms `zero`, `one`, `other`).
- LNG-4, LNG-5: `docs/ARCHITECTURE.md`, «Internationalisation», «Rules» (translate while rendering; domain code returns
  codes and parameters; data people entered stays as entered).
- LNG-8, LNG-11 to LNG-15: `src/lib/format.ts` (`formatNumber`, `formatSigned`, `formatPercent`, `formatMoney`,
  `formatDate`, `formatDateNumeric`, `formatDateTime`, `formatTime`, `formatMonthYear`, `formatList`,
  `formatRelativeTime`, `formatAge`) and its tests `src/lib/format.test.ts`, which pin most examples in «Values» (the
  German lists and the German week, month and year forms come from the runtime's Intl data); `src/i18n/intl.ts` lines
  1–47 (the Swiss group separator, normalised).
- LNG-13: `src/modules/ai-shared/ui/kit/Figures.tsx` (dates in `<time>`, figures that never wrap).
- LNG-16: `docs/ARCHITECTURE.md`, «Internationalisation», «Rules»: exports follow the UI language, file names stay
  technical.
- LNG-17: `src/shell/LanguageMenu.tsx` (each language in its own name with `lang`, the code from 768 px).
- LNG-9 (a descriptive name translated): `src/modules/infra-lifecycle/i18n/manifest/de.ts` line 5.
- LNG-18: no reference implementation; lotsee formats no weekdays, ranges or durations. The abbreviations of the
  durations are those of its relative times (`src/i18n/namespaces/common/en.ts` lines 195–205, `de.ts` lines 189–199).
- LNG-19: `src/lib/format.ts` lines 84–118 (no time zone option); `src/modules/ai-shared/domain/clock.ts` lines 384–407
  (wall-clock dates in the device's zone unless a zone is passed).

## lotsee-specific, not a pom+ rule

- The product name «lotsee» is always lowercase (`src/i18n/catalog.test.ts` lines 160–164); other apps define their
  own spelling (LNG-9).
- SG Checker writes the descriptions it generates for new groups in German, whatever the UI language (`AGENTS.md`).
- The catalogue structure (namespaces next to the code, `useT`, `msg()`) is lotsee's implementation of LNG-3 and LNG-4.
