# 13 Privacy in the UI

Scope: what a pom+ app may put into URLs, page titles, browser storage, logs and files, and what it tells people about
it. Applies to: all pom+ apps.

These rules cover what the interface itself can leak. They do not replace pom+'s data protection rules or an app's
own assessment.

## Rules

**PRV-1 (MUST)** No personal data in URLs: never a person's name, sign-in name (UPN) or mail address in a path or a
query. Refer to people and objects by their object id (`?user=<id>`, `?manager=<id>`). Why: URLs end up in browser
history, server and proxy logs, shared links and screenshots.

**PRV-2 (MUST)** Free text that may contain a name stays in memory, never in the URL: search fields over people, filter
and rule expressions, comments being typed. A search also stays in memory when it matches records that hold people's
names (owners, members, organisers). A search over things that are not people and hold no names (rooms, projects by
their code) may go into the URL. When in doubt, memory. Filters made of codes and organisation values (status, team,
Practice, sort order) may go into the URL ([NAV-8](06-navigation.md)). Why: a search for a colleague is personal
data the moment it is in a link.

**PRV-3 (MUST)** No person's name in the document title or in anything else the browser keeps: history entries,
bookmarks, the names of downloaded files. The name of an object that is not a person (a group, a project) may appear
([NAV-7](06-navigation.md)). Why: the title is stored in the history and shown in every tab list and screen share.

**PRV-4 (MUST)** Business and personal data from live systems stays in memory: never in localStorage, sessionStorage,
IndexedDB, cookies, caches or logs, so it is gone when the tab closes or reloads. Browser storage may hold only what
«Browser storage» below allows. Every app lists its storage keys in its documentation (key, storage, content, owner)
and updates the list with every new key. Why: browser storage outlives the session, stays with everyone who uses the
same browser profile, and is readable by any script on the page.

**PRV-5 (MUST)** Data leaves the app only as a file the person chooses to download (an export) or through the calls
the app exists for. Nothing is sent by mail, uploaded or posted elsewhere without the person's explicit action. Why:
people must be able to tell where their colleagues' data went.

**PRV-6 (MUST) · provisional (G-16)** No analytics, telemetry, error-reporting service or third-party request at
runtime (fonts, CDNs, icon services, maps) without an explicit, recorded decision for that app. Self-host fonts and
icons. Why: every third-party request tells someone else who uses the app, when and from where.

**PRV-7 (MUST) · provisional (G-19)** Demo and sample data is fictional unless the owner decided otherwise for that
app, in writing ([DEM-7](16-demo-and-simulated-data.md)). Why: a demo travels further than any production screen.

**PRV-8 (SHOULD)** Say it in the UI where it matters: what the app keeps in this browser and that live data is held in
memory only (lotsee's Settings → About shows a privacy note and the keys of the app frame; the settings of a feature
that stores something name its key), and «Nothing leaves your browser» in a demo. Why: people trust what they can
check.

**PRV-9 (SHOULD)** Sign-in tokens live per tab (sessionStorage) or in memory, not in localStorage. Why: a token in
localStorage outlives the tab and the browser session, so it stays on a shared device after the person has left.

**PRV-10 (SHOULD)** A draft a person is typing may be kept per tab (sessionStorage) so a reload does not lose it; it
is listed among the storage keys, with what personal data it can hold. Why: losing a long form is worse than a
documented, tab-scoped draft.

**PRV-11 (SHOULD)** Every browser-storage key of the app's own starts with the app's id and a dot (`example-app.theme`,
`example-app.locale`); a library's own keys (a sign-in cache) keep their names and are listed as they are. A key that
holds a structure whose shape may change ends with a version (`example-app.demo.v1`); when the shape changes, the
version goes up and the app reseeds or migrates instead of reading the old shape. Why: apps that share an origin
(several apps on one host, or on `localhost` during development) never read each other's keys, and an old structure
never breaks a new release.

## Values

### URLs

| May go into a URL | Never goes into a URL |
|---|---|
| Object ids: `?user=<id>`, `?g=<id>`, `?request=req-0042` | A person's name, sign-in name (UPN) or mail address |
| Codes: status, type, view, sort, tab, a month (`2026-11`) | Free search text that can contain a name |
| Organisation values used as filters: team, Practice, location | Filter or rule expressions typed by a person |
| An object's name in the document title, if it is not a person | A person's name in the document title |

### Browser storage

| What | Allowed | Example in lotsee |
|---|---|---|
| Preferences: theme, language, sidebar, list density, open filter sections | Yes, localStorage | `sgc.settings` (theme), `lotsee.locale`, `sgc.sidebar`, `sgc.groups.density`, `sgc.groups.sections` |
| What the person chose for themselves, by id only: the environment, the demo persona, favourites | Yes, localStorage, listed | `lotsee.tenant`, `lotsee.persona` |
| Sign-in tokens of the identity library | Per tab (PRV-9) | the MSAL cache in sessionStorage |
| A draft a person is typing | Per tab, listed (PRV-10) | `sgc.builder` (can hold owners' sign-in names) |
| Technical markers without data (loop guards) | Yes | `sgc.auth.redirectAttempt`, `lotsee.chunkReload` |
| Aggregate counts without names | Yes, documented | `sgc.history` |
| Exceptions the owner decided, ids only | Only with a recorded decision | `sgc.exemptions`: group id → exempted categories, reason, time |
| The state of a simulated demo (the seed plus what was done in it) | Mock environments only ([DEM-12](16-demo-and-simulated-data.md)) | `lotsee.aiCockpit.v1` |
| People, groups, member lists, records from live systems | Never: memory only | – |
| Search text, filter or rule expressions that can hold a name | Never: memory only | – |

## Do / Don’t

| Do | Don’t |
|---|---|
| `/users?user=3f2a…` | `/users?q=anna%20muster` or `/users/anna.muster@example.com` |
| Title «Team Alpha readers · Groups · SG Checker · lotsee» (a group) | Title «Anna Muster · Users · SG Checker · lotsee» (a person) |
| Keep the loaded people in memory and reload them on the next visit. | Cache the directory in IndexedDB «for speed». |
| Self-host the font files. | Load fonts from a font CDN at runtime. |
| List every storage key in the app's docs and in Settings. | Add a key that nobody documents. |

## Known gaps in the reference

The full list of known gaps is in [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation).

- SG Checker's Groups page puts its search text into the URL (`q`, debounced;
  `src/modules/sg-checker/pages/GroupsPage.tsx` lines 146–161), although the search also matches owner names
  (`docs/CONTRACTS.md` line 125). lotsee decided so because group names are not personal; under PRV-2 a new app keeps
  a search that can match people's names in memory, as lotsee's Users page does.

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-16 Telemetry and third-party requests.** Forbid analytics, telemetry and third-party runtime requests by default,
  with exceptions decided per app? Recommendation: yes.
- **G-19 Real people in demos.** Make «fictional by default, real people only by a recorded owner decision» the rule?
  Recommendation: yes.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- PRV-1, PRV-2: `src/modules/sg-checker/pages/users/query.ts` lines 1–11 (people and groups by object id; no search
  text and no rule filter in the URL); `src/modules/sg-checker/pages/UsersPage.tsx` lines 32–36 and 57–59 (search in
  memory only); `src/modules/sg-checker/state/ruleFilterStore.ts` (rule filters in memory); `docs/CONTRACTS.md` lines
  146–150 and 171–173 (URL parameters carry ids and codes, never a person's name).
- PRV-3: `src/shell/nav.ts` lines 139–147 (the document title); `src/modules/sg-checker/pages/GroupsPage.tsx` lines
  214–216 (a group's name in the title); `src/modules/sg-checker/pages/UsersPage.tsx` lines 32–36 (never a user's).
- PRV-4: `AGENTS.md`, «Rules», «Privacy»; `docs/CONTRACTS.md`, «Storage keys» (lines 193–216) and «Privacy» (lines
  385–404).
- PRV-5, PRV-6: `docs/CONTRACTS.md` lines 385–392 («Nothing leaves the browser except Graph calls») and 402–403 (the
  demo's connectors make no network calls); `src/styles/index.css` lines 2–3 (fonts bundled with the app).
- PRV-8: `src/shell/settings/GeneralSettings.tsx` lines 143–152 and `src/i18n/namespaces/settings/en.ts` lines 37–40
  (the privacy note and the keys of the app frame under Settings → About);
  `src/modules/sg-checker/settings/SgCheckerSettings.tsx` line 644 (the exemptions name their key `sgc.exemptions`);
  `src/i18n/namespaces/shell/en.ts` line 136.
- PRV-9: `src/auth/auth.ts` line 168 (the MSAL cache in sessionStorage).
- PRV-10: `docs/CONTRACTS.md` line 208 (`sgc.builder`).
- PRV-11: `docs/CONTRACTS.md` lines 193–216: every key of lotsee's own starts with `lotsee.`, or with `sgc.` from the
  time the app was called SG Checker; the key of the demo state carries a version (`lotsee.aiCockpit.v1`); the
  sign-in library's cache keeps the library's own key names and is listed as such.

## lotsee-specific, not a pom+ rule

- The storage keys and their names (`sgc.*` from the time lotsee was called SG Checker, `lotsee.*` since).
- `sgc.exemptions` (owner's request of 23 October 2026) and the demo state `lotsee.aiCockpit.v1` (owner's decision) are
  lotsee's two recorded exceptions to «no group data persisted» (`AGENTS.md`, «Privacy»).
- The demo personas of the AI-Cockpit are real pom+ employees by the owner's decision; see
  [DEM-7](16-demo-and-simulated-data.md).
