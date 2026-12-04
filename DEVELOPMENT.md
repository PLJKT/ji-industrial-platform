# Jababeka Asset Optimization — development notes

Technical companion to `README.md`. The README explains what the console does and what the data
means; this file explains how the single file is built, where each piece lives, the contracts that
must not be broken, and how to test and publish a change.

## 1. Shape of the build

One file, `index.html` (~29.9 MB; the size is almost entirely base64 survey photographs embedded as file constants — the CSS, seed and application code stay inline and small), no build step, no package manager, no server, no test runner in CI.
Everything is inline: CSS in one `<style>` block, data in a JS seed, application code in one
`<script>` block wrapped in an IIFE. The only external calls are the chart and map libraries
(ECharts 5.5.0, Leaflet 1.9.4, markercluster 1.5.3) pulled from jsDelivr at runtime.

That shape is deliberate: GitHub Pages serves the file as-is, a copy opened from disk still works,
and nothing secret is involved. The cost is that line numbers drift between edits, all views share
one namespace, and any automated check has to go through a browser. When a change grows past a
few hundred lines, keep it in its own banner section and reuse the primitives below.

| File | Role |
| --- | --- |
| `index.html` | The whole system: shell, styles, dictionaries, seed, views, drawer, storage |
| `README.md` | Product description, data model, field meanings, operating notes |
| `DEVELOPMENT.md` | This file: architecture, contracts, test and release procedure |
| `enrich_diff_report.md` | Evidence trail for the screenshot enrichment pass (per-record anchors and exceptions) |
| `build_seed.py`, `export_register.py`, `audit_*.py`, `verify_*.py` | Offline scripts used to build and audit the seed; not needed at runtime |

## 2. Code map

The `<script>` block is split by banner comments of the form `/* ================= NAME ================= */`.
Navigate by banner, never by line number.

| Banner section | Holds |
| --- | --- |
| `APP` | The three dictionaries: `STR` string table, `ENUM` code groups, `GLOSS` term definitions |
| `STATE & HELPERS` | `LS_KEY`, `COMM_SEED_VERSION`, `DV_SEG_KEY`, `LANG`, `STATE`, `VIEW`, `TAB`, `PAGE`, `FILTER`, `dvSegPref`, `setDvSeg`, and `t`, `E`, `tl`, `gl`, `fmt*` (`fmtInt`, `fmtDec`, `fmtArea`, `fmtDate`, `fmtTime`, `fmtStamp`, `fmtDur`), `uid`, `nextAssetId` |
| `SEED DATA` | `seedData()` — the 188-plot industrial register (`REAL_ASSETS`), the 142-plot commercial register (`REAL_COMMERCIAL`), 171 owners, and seven October 2026 industrial bill samples (quantities only, no amounts); `deals`, `leads` ship empty and `metrics` feeds the hidden utility view |
| `STORAGE` | `loadData()`, `save()` — read, migrate, seed-on-first-run |
| `SHARED UI` | `openDrawer`, `closeDrawer`, `toast`, `chipFor`, `paginate`, `pagerHtml`, `filterRows`, `termLine` |
| `METRICS` / `DASHBOARD` | `kpis()` (recovery potential from the vacant base) and `viewDashboard()` — the whole-system snapshot: eight computed KPIs, a nine-module table, four comparison charts and the attention list |
| `TABLE PRIMITIVE` | `tableHtml`, `emptyRow`, `kpiCard` |
| `ASSETS VIEW` / `COMMERCIAL VIEW` / `SERVICES VIEW` / `UTILITIES VIEW` | `viewAssets`, `viewCommercial` (own collection, own sort list `COMM_SORTS`, ownership chips), `viewServices`, `viewUtilities` (retained, hidden from navigation) |
| `GLOSSARY` / `SETTINGS` | `viewGlossary`, `viewSettings` |
| `FIELD SCHEMA` | `E_TYPES`, `openDetail`, `openForm`, `saveForm`, `deleteRecord`, `initAllMap`, `assetDetailExtra` |
| `EXPORT / IMPORT` | `exportJson`, `importJson` |
| `NAV & RENDER` | `ICONS`, `DRAWER`, `renderNav`, `renderView`, `go` |
| `DATA VALIDATION` | the whole field-verification page: enrolment, scoring, photo pipeline, drawer; `valFields(seg)` picks the asset or commercial template, `dvSegTabs` renders the queue switch, `viewValidationCom` is the commercial twin, and the registry entry buttons use `data-dvopen` |
| `EVENTS` | `bindEvents()` — three delegated listeners (click, change, input), the search debounce and the gate form submit |
| `SIGN IN` | `ACCOUNTS`, `accountFor`, `SESSION_KEY`, `session`, `signedIn`, `isAdmin`, `renderGate`, `showGate`, `submitLogin`, `signOut` |
| `ACCESS LOG` (inside `SIGN IN`) | `ACCESS_KEY`, `ACCESS_MAX`, `readAccessLog`, `logAccess`, `accessHtml`, `ACT_LABEL` — browser-local trail of sign-in / sign-out / resume / failed attempts |
| `INIT` | `setLang`, `init()` — i18n parity check, `?v=` / `?tab=` / `?lang=` / `?seg=` handling, first render, gate state |

## 3. Data and storage

`STATE` is one plain object: `owners`, `assets`, `commercial`, `demands`, `deals`, `leads`, `plants`,
`metrics` and `validations`. `assets` and `commercial` are two separate collections on purpose: the
industrial register is never widened by commercial plots, and every join, KPI and queue keys off
`asset_id`, which is `JI-CKR-26-nnnn` for assets and `JI-CML-26-nnnn` for commercial records. Nothing is derived at rest — views compute joins, KPIs and scores at render time.

The store key is `ji_platform_public_v20` (`LS_KEY`). **Bump the version digit whenever a stored shape
changes meaning** — a new collection, a renamed field, a new enum code that old records cannot
carry — so every browser reseeds instead of reading a half-migrated record. A bump is a one-line
change plus the note in `README.md`; the current value must be stated there.

`loadData()` reads the key, repairs missing fields on older records (price basis, geo status,
latitude/longitude, survey, zone, building type, industry, data-source flags), and seeds
`commercial` from `seedData()` when a store predates the commercial register — that collection is
reference data owned by the estate layer, so it is restored on load rather than treated as a
user-edited record.

That restore is gated by `COMM_SEED_VERSION` (`2026-12-03.thamrin.r2`), not by `LS_KEY`. When the stored
`commercialVersion` differs, `loadData()` maps every seeded record onto the stored one by `asset_id`
and copies only the source-derived keys (`asset_id`, `code`, `kawasan`, `sector`, `blok`, `nomor`,
`alamat`, `ownerName`, `ownership`, `btype`, `land`, `build`, `lat`, `lon`, `geo`, `geoArea`, `oid`,
`globalid`, `flags`); price, notes, survey and every other hand-entered value survive. Do not replace
the collection wholesale: an early build did, and it would have wiped manual commercial edits.
Records the seed no longer carries are dropped, new ones are added, and `commercialVersion` is then
written, so the merge runs once per browser and version. The branch ends with `applySurvey(parsed)`,
and `loadData()` calls `syncValidations(parsed)` for every path.

The first-run branch seeds, syncs and writes. Unreadable JSON falls through to the seed rather than
throwing. `save()` stringifies the whole `STATE`; a quota error
raises the `dv.full` toast instead of failing silently.

`exportJson()` writes the entire `STATE` as `ji-platform-YYYY-MM-DD.json`, validations included. The
access log is deliberately **not** part of `STATE` and never enters the export (section 12).
`importJson()` guards on the shape (`assets` + `owners`), re-syncs validations, saves and re-renders.
Validation photos are the one exception: the JSON carries only their metadata, because blobs live
in IndexedDB (section 7).

## 4. Language contract

- `STR` maps a key to exactly `['English', 'Indonesian']`, both non-empty. `t(key, vars)` picks by
  `LANG` and substitutes `{name}` placeholders. `init()` warns `i18n gaps` with the offending keys
  when any record breaks the shape — after editing strings, load the page once with the console open.
- `ENUM` holds data codes (`vacant`, `kij1`, `pending` …) and `E(group, code)` resolves them.
  Codes are stored in records; translated labels never are.
- `GLOSS` is `{t:[en,id], d:[en,id]}`; `termLine([...])` renders the hover strip at the top of a view,
  `gl(key, plain)` wraps a term inside running copy. Every new professional term needs an entry and a
  place in the term line of the view where it first appears.
- Counts and plurals get their own keys (`dv.photoOne` / `dv.photoMany`) rather than string
  concatenation, which produces "1 photos".
- Company, plant and personal names are never translated.
- All HTML is built from template strings, so every value that comes from data goes through `esc()`,
  including values placed inside attributes.

## 5. Primitives

`tableHtml(cols, bodyHtml, pager, minWidth)` takes `cols` as `[{w, label, align}]` where `w` is a
percentage string. **The widths must sum to 100 by hand** — nothing normalises them, and a stray
1% shows up as a squeezed header or a wrapped label at the 1140 px minimum. Add a column by taking
space from the widest content column (owner name), then re-check the rendered header row.

`paginate(key, rows, size)` reads/stores `PAGE[key]`; `filterRows(rows, key, fields)` reads
`FILTER[key]`; toolbar controls are declared as `data-sel="<view>" data-f="<field>"` and a search
box as `data-q="<view>"`, so `bindEvents` needs no per-view code. Numeric bounds use the same store
under the reserved keys `min.<field>` / `max.<field>`: `filterRows` skips those keys in the string
pass and then calls `applyBounds(rows, f, get)`, which drops any row outside `>= min` / `<= max`
(either bound alone works, and a blank field fails both). The optional `get(row, field)` lets a view
whose rows wrap another record read the number from the nested object (Data validation passes
`r.a.land`). Markup is `data-num="<view>" data-f="min.land"`, and a clear button carries
`data-rngclear="<view>"`. Filters with custom semantics (completion bands) adjust `rows` inside the
view function before pagination.

`chipFor(group, code)`, `kpiCard(label, value, foot, tone)`, `emptyRow(cols)`, `toast(msg)`,
`openDrawer(title, sub, bodyHtml, footerHtml)` / `closeDrawer()`. Drawer content goes into
`#drawerBody`; any action inside a drawer is a `data-*` attribute handled by the delegated listeners
— there are no inline `onclick` handlers anywhere.

### Dashboard snapshot contract

`viewDashboard()` is a derived view. It reads `STATE.assets`, `commercial`, `owners`, `demands`,
`deals`, `leads`, `plants`, `metrics` and `validations` on every render and never stores totals:
land and building area are summed per register, validation coverage is `surveyed / records`, source
gaps count only non-empty `flags[]` arrays, and the owners row compares the owner collection with the
`owner_id` set on assets. The header count sums the nine stored collections; the module table also
includes Glossary and Settings, which are browser-resident rather than part of `STATE`, so its row
totals need not equal the header count.

KPI totals must reconcile with the table: adding a module means one `snapRow()` row, one
`d.row.*` string pair, and including its collection in `totalRecords` when it lives in `STATE`.
The table columns are 21 / 11 / 56 / 12 = 100; change them by hand and re-check at 1140 px. Chart
containers are `ch-mix`, `ch-own`, `ch-area`, `ch-val`; `chart()` owns their ECharts instances and
`clearCharts()` runs before a view swap. `data-tab-to` on a snapshot button sets the remembered
`TAB[view]` before `go(view)`, which is how the Demand row lands on the Demand tab instead of the
asset list. A successful sign-in calls `renderView()` after `logAccess()`, so the Settings row shows
the entry that was just written.

## 6. Field schema

`E_TYPES.<entity>` is `{coll, idKey, prefix, title, sub, fields[]}`, one field per
`{k, t, g|opts, sec, req, hint}`. `t` is `text`, `number`, `date`, `select` or `textarea`; `sec` is
the section id (`identity`, `physical`, `compliance`, `commercial`, `quality`) and drives the section
headings in both the edit form and the validation evidence block.

Adding an asset field therefore means: one entry in `E_TYPES.asset.fields`, the strings `F.<key>`
and `sec.<section>` (only if the section is new), and a value in the seed or a blank default. Then
confirm the edit form renders it, the asset drawer shows it via `showVal`, and the validation drawer
gains one more input — the completion denominator is computed from the field count, so it moves by
itself.

## 7. Data validation module

`STATE.validations[]` holds one record per queued register record:
`{asset_id, seg, plannedDate, pic, outcome, checkedAt, findings, evidence{}, photos[], updatedAt}`.
`seg` is `ind` or `com` and decides which template, queue and scoring denominator the record uses.
Outcome codes live in `ENUM.voutcome` (`pending`, `scheduled`, `surveyed`, `blocked`, `mismatch`).

**Enrolment.** `syncValidations(state)` is idempotent and gives every register record a record — all
188 assets and all 142 commercial plots — whatever its register flag says — the flag is derived from here, so record existence cannot depend on it. It
canonicalises the array, adds a blank record for every asset without one, backfills evidence keys /
photo arrays / outcome, then `applySurvey`, and returns the number added. It runs from `loadData`,
the seed branch, the reset path, `importJson`, `saveForm`, `viewValidation`, `openValidation` and
`saveValidation`. Records outliving their queue membership is intentional — the visit history stays
visible after the register row turns to `Survey = Yes`. `deleteRecord` drops the asset's validation
row with the asset.

**Zero baseline.** `resetSurveyOnce(state)` runs once, from `loadData`'s stored-state branch only
(gated by `state.surveyFromZero`, so imports and later saves are untouched): every non-`pending`
outcome returns to `pending` and `checkedAt` is cleared, while evidence, photos, findings and dates
stay. It clears the results the first build had carried over from hand-ticked register rows, so the
whole register starts at No. Bumping `LS_KEY` would lose real edits — use a one-time migration like
this instead.

**Evidence set.** `valFields(seg)` returns the template for the queue: `E_TYPES.asset.fields` minus
`VAL_SKIP` (`asset_id`, `survey`, `verified` — those live in the schedule block), 37 fields today,
and `E_TYPES.commercial.fields` minus the same three (37 of the 40 identity-first template) when
`seg === 'com'`. `dvSegTabs` switches the page between the 188 industrial records and the 142
commercial plots; `emptyEvidence(seg)`, `newValidation(assetId, seg)`, `valScore`, `valEvidenceN`
and the drawer all read `rec.seg` so one page serves both queues.

**Queue selection and entry points.** The active segment lives in `FILTER.validation.seg`; `setDvSeg()`
also writes `localStorage.ji_dv_seg` (key `DV_SEG_KEY`), and `viewValidation()` falls back to that
preference when the view opens without a segment, so a reload reopens the queue the user left. Both
registers carry a `[data-dvopen]` button with their record count, and every asset / commercial drawer
carries `[data-vrec]`; both handlers call `setDvSeg()` before `go('validation')` or `openValidation()`,
so the queue and the drawer always agree on the register. `?v=validation&seg=com` (or `seg=ind`) is
the shareable deep link; `?v=commercial` is in the whitelist for the same reason.

**Labels.** `evidenceHtml` prints `t(f.label || ('F.' + f.k))`. Commercial fields reuse the `c.*`
labels (`c.code`, `c.sector`, `c.ownerName`), so a raw `F.code` on screen means a template entry lost
its `label` — fix the schema, do not add a duplicate `F.*` string. Keys, order and section headings are
inherited from the register, so the drawer mirrors the register row field by field. `regHint(k, asset)`
prints the current register value under each input, formatted the same way the register formats it,
and is omitted entirely when the register has no value.

**Completion.** `valScore(rec)` returns `{ev, evN, evT, coreN, phN, total}` with
`total = round(100 · (0.5·evidence coverage + 0.3·core/3 + 0.2·photo))`, where core is planned date,
person in charge and a non-`pending` outcome, one third each. Changing the weights means changing
`dv.formula` (shown in the drawer), the README paragraph and this section in the same commit; the
three component bars must stay visible, because the total alone is a progress indicator, not a grade.
`refreshValScore(assetId)` rewrites only `#dvBig`, `#dvEvBar`, `#dvEvN`, `#dvCoreBar`, `#dvCoreN`,
`#dvPhBar`, `#dvPhN` — it must never re-render the form, or the caret and the unsaved values are lost.

**Unsaved-edit guard.** `captureValInputs(rec)` writes the drawer's inputs back into the record
before any action that re-renders the drawer (`addPhotos`, `removePhoto`, `saveValidation`), and
`valDrawer` saves and restores `#drawerBody.scrollTop`. This is not optional: the first version
re-rendered after an upload and silently dropped the typed person-in-charge, moving the score from
55% back to 35%. Any new drawer action follows the same sequence — capture, mutate, re-render.

**Photos.** JPG only, checked by MIME type or extension, unlimited count.
`shrinkToJpeg(file, 720, 0.62)` draws to a canvas on a white matte and re-encodes with
`toBlob('image/jpeg')`; the blob goes to IndexedDB (`ji_validation_photos`, store `p`, keyed by photo
id) and the record keeps `{id, w, h, bytes}`. `PH.get(id)` returns a cached object URL used by the
thumbnail grid; `PH.forget` / `PH.del` revoke it. If IndexedDB is unavailable the module sets
`PH.broken`, counts the upload as rejected and continues — the page never fails hard. A typical
phone photo lands at 720 px on the long side and 5–120 KB.

**One-way derivation.** The register's Survey column is a derived mirror: `surveyOf(assetId, state)`
returns `'yes'` only when a record exists with `outcome === 'surveyed'`, else `'no'`, and
`applySurvey(state)` rewrites `asset.survey` for every asset. `saveValidation` still fills `checkedAt`
(today by default) and `verified` when the outcome is `surveyed`, then calls `applySurvey`, and
`syncValidations` ends with the same call, so load, seed, import, reset and every save agree. Do
not reintroduce a direct `asset.survey = 'yes'` write anywhere else — changing the outcome and letting
`applySurvey` run is the only supported path, and it also works backwards (changing `surveyed` back to
`pending` returns the row to `No`). `E_TYPES.asset.fields` marks `survey` with `derived: 1`;
`openForm` then renders a read-only `.derived` block (chip plus `f.derivedSurvey`) instead of an input,
`saveForm` never sees that key and keeps the stored value, and `openDetail` appends `dv.derivedTag`
after the value so the source of the flag is visible.

**List.** `viewValidation` joins assets and owners, applies zone, building type, outcome,
completion-band, land-area bounds and free-text filters, sorts through `VAL_SORTS` (completion low to
high by default, so untouched rows surface first), shows 12 rows, and prints four KPIs: in queue,
scheduled, result recorded and average completion. The rows wrap the asset (`r.a`), so bounds go
through `applyBounds(rows, FILTER.validation, (r, fl) => fl === 'land' ? r.a.land : r[fl])`; the land
figure is also a column, so a filtered queue is verifiable on screen. The global search box and the
New button are hidden on this view, since the queue is derived and rows are opened, not created.

**Commercial twin.** `viewValidationCom` mirrors the industrial view against `STATE.commercial`: same
scoring (`valScore`), same 12-row paging, same four KPIs, but ownership (Owner / GBC / Belum BAST),
result, completion-band and land bounds instead of zone and building type, and 11 columns keyed to the
commercial register (plot code, sector, name on record, ownership, land, plan, PIC, result, done,
proof). Rows carry `r.a` as the commercial record, so `regHint` and the drawer compare against the
commercial fields; `dv.noteCom` states that visits are stored on the `JI-CML` record and travel with
the JSON export. The industrial queue keeps `dv.note`.

## 8. Adding a view

1. `ICONS.<view>` — one path inside a 24×24 `viewBox`.
2. `renderNav()` — `item('<view>', 'nav.<view>')` in the intended position.
3. `renderView()` — an `else if (VIEW === '<view>') view<Name>();` branch, plus any hide rules for the
   search box and New button.
4. `init()` — add `'<view>'` to the `?v=` whitelist, otherwise a deep link silently falls back.
5. Strings — `nav.<view>`, `v.<view>.title`, `v.<view>.sub`, and every label the view prints.
6. Toolbar/filters — `data-sel="<view>" data-f="<field>"`, then read `FILTER.<view>` in the view.
7. `README.md` view table row, `DEVELOPMENT.md` code-map row if the section is new.

## 9. Test harness

Browser APIs need an `http` origin; `file://` blocks or degrades `localStorage` and IndexedDB in
some modes. Serve the folder with `python -m http.server 8123` and open
`http://127.0.0.1:8123/index.html`.

| Script | Use |
| --- | --- |
| `extract_js.py` | Extracts the script body to `check.js` |
| `node --check check.js` | Syntax gate after every edit — silent output means pass |
| `make_test.py` | Builds `test_dv.html` from `index.html` with an appended harness (`?t=A` drawer, photo, compression; `?t=B` save, write-back, language switch) |
| `cdp_test.js` | Drives Chrome headless over CDP (Node 22 with global `WebSocket`), polls `document.title` for harness completion, returns the console log and a screenshot |
| `cdp_live.js` | Live smoke on the published page: title, row count, KPIs, drawer opens, evidence inputs, photo input, filter, bilingual switch |
| `cdp_dash.js` | Dashboard regression: KPI labels and values, nine table rows, four chart canvases, absence of the old roadmap / demo strip, console errors, screenshot |
| `cdp_shot.js` / `cdp_drawer.js` | Clean screenshots of a URL / of the drawer top and bottom for review |
| `verify_val.py` | Static check: every `STR` entry has two non-empty strings, validation functions exist |

Two pitfalls worth remembering:

- **Do not use `--virtual-time-budget` for interaction tests.** Under virtual time `Image.onload`
  and blob decoding never fire, so a photo upload fails for reasons that have nothing to do with the
  code. Drive Chrome with a real remote-debugging port and poll for a completion marker instead.
- **PowerShell cannot run multi-line Python inline**, and quoting mangles `python -c`. Write the
  script to a `.py` file, then run it.

## 10. Release checklist

1. Edit `index.html`; touch `README.md` / `DEVELOPMENT.md` when behaviour, schema or rules change.
   Product-name edits are the exception: §14 lists the eight strings and three sizes that must move
   together, and the identifiers that must not move at all.
2. `python extract_js.py`, then `node --check check.js`.
3. Bump `LS_KEY` if the stored shape changed, and update the key in `README.md`.
4. Local smoke on `8123`: the edited view plus the drawer it opens.
5. On Overview, check the eight KPIs and ten module rows against `localStorage.ji_platform_public_v20`
   counts, confirm all four charts draw, and switch to ID — no literal `d.*` / `nav.*` keys should
   appear and the Demand row must open on its own tab.
6. `test_dv.html` harness `?t=A` and `?t=B` when the validation page is affected.
7. Publish from a temporary clone (the repo has no `.deploy` directory): copy `index.html` in,
   commit as `PLJKT`, push `main`.
8. Verify content, not just the push: fetch
   `https://raw.githubusercontent.com/PLJKT/ji-industrial-platform/<commit-sha>/index.html`,
   strip CR, and compare SHA-256 against the local file. They must match. The `/main/` raw URL lags
   a minute or two behind the push; the commit SHA URL is authoritative.
9. Open `https://pljkt.github.io/ji-industrial-platform/?v=<view>` with a cache-busting query and
   confirm the title, the row count, the drawer and the language switch.

## 11. Sign in gate

`ACCOUNTS` holds the credential pairs and their roles. Credentials are not written in this document;
they live only in `index.html` (`ACCOUNTS`) and must be rotated if that file is ever exposed:

| User | Role |
| --- | --- |
| `admin` | Administrator |
| `coordinator` | Coordinator |

`accountFor(u, p)` is the only place that compares credentials; never test a password inline.
`sessionStorage.ji_session` holds a JSON session record `{user, role, at, sid}` for this tab only
(`at` is the ISO sign-in time, `sid` an id such as `S-MWUNBO6M-ASV6`). `session()` parses it and
tolerates the legacy bare-username string (mapping it to the Administrator role), so an old tab is
not locked out on deploy; `signedIn()` is `!!session()` and `isAdmin()` is
`session().role === 'Administrator'`.

`init()` calls `renderGate()` and `showGate(!signedIn())`, which also toggles `html.locked` so the
page behind does not scroll. The card is `<div class="gate">` placed before `.app`, z-index 100 —
above the drawer (70) and toast (95) — and its form submits through `submitLogin()`: a correct pair
stores the session, writes a `ji_resume_sid` marker, appends an `in` entry to the access log, sets
`#acctUser`, hides the gate, re-renders the current view so the Settings access count includes the
entry just written, and toasts `lg.welcome` with the account name; a wrong pair clears the
password, prints `lg.err`, keeps focus and appends a `fail` entry. The header carries the signed-in
name plus a log-out icon (`signOut()` appends an `out` entry with the session duration, clears both
session keys and re-locks). The card has its own EN / ID switch (`#gateLang`) using the same
`data-lang` delegation as the header, and `setLang` re-renders the gate because otherwise the locked
page would keep the old language.

Both accounts can open both registers and both validation queues; the only role difference today is
that `isAdmin()` gates the *Clear log* action. Do not build a data permission on `role` without first
moving the check to a backend — section 13's caveat applies.

This is deliberately a front gate, not authentication: it is a static file, the credentials are in
plain sight in this source, and anyone can read `localStorage` or open the JSON export. Keep the
wording in the UI honest ("internal console") rather than implying access control. Real protection
requires serving the data from a backend that checks a password or an SSO session first. Role checks
such as `isAdmin()` are therefore UI conventions against accidental misuse, **not** a security
boundary — the data is already readable by anyone who opens the file.

## 12. Access log

`localStorage.ji_access_log` holds a flat array, newest first, capped at `ACCESS_MAX = 300` entries.
It sits beside `ji_platform_public_v20` and is never merged into `STATE`, so `save()`, the JSON export and
the import path leave it alone; clearing the register seed does not clear it either.

One entry is `{at, tz, ev, user, role, sid, dur?}`:

| Field | Meaning |
| --- | --- |
| `at` | ISO timestamp of the event; `tz` is the fixed label `WIB` |
| `ev` | `in` (credentials accepted), `out` (log-out), `resume` (a tab reopened an existing session), `fail` (wrong user or password) |
| `user`, `role` | Account that acted; a failed attempt stores the typed username and `role: '—'` |
| `sid` | Session id from the session record, or `—` for a failure |
| `dur` | Seconds between sign-in and sign-out, written only on `out` |

`logAccess(ev)` stamps `at` and `tz` when missing, unshifts, and swallows quota errors. `init()`
reads the session after `loadData()` and writes exactly one `resume` entry per tab and session id —
the marker is `sessionStorage.ji_resume_sid`, which `submitLogin()` sets to the new `sid`, so a plain
reload does not duplicate the entry and a fresh sign-in gets its own.

`accessHtml()` renders the last eight entries as a small table (date and time on two lines, account
with role underneath, event, session id, duration); `viewSettings` places it in the Access log card
with a *Clear log* button. **Only the Administrator sees that button**, and the click handler in
`bindEvents` re-checks `isAdmin()` and refuses with `st.adminOnly` even if a button is forged into the
DOM — both the render and the handler must keep the guard. `t('st.act.*')` translates the event codes;
adding an event means a new code there and a row in `ACT_LABEL`.

## 13. Known limits

- Photos live in the browser profile. They survive reloads and JSON export/import on the same
  machine, but a different browser, a cleared profile or a JSON moved to another device arrives with
  metadata and no thumbnails. Bundling photos into the export would need a zip path that does not
  exist yet.
- The layout is desktop-first: below roughly 1100 px the tables scroll horizontally. That is
  site-wide behaviour, not a regression in any single view.
- No automated test suite runs on push. Coverage is the harness plus the live smoke, both manual.
- The access log (section 12) is per browser, not per estate: two devices produce two unrelated logs,
  there is no central trail, and clearing browser data erases it.
- The validation queue's segment preference (`ji_dv_seg`) and the validation records themselves are
  browser-local like the register. Export/import carries the records, but not the UI preference or
  the photos.
- This repository and the published Pages site ship the internal-review build (`PUBLIC_BUILD = true`):
  owner and surveyor names are retained, while `scrubState()` still clears contact phone numbers and
  asset PIC/pic2 fields. Names are shown on a public static site by deliberate decision — re-check the
  data-protection posture before relying on it; the private contact master must never be committed here.
  Credentials in `ACCOUNTS` are plain text in the static file and are not real authentication (section 11).

## 14. Naming: one system name, two asset books, a set of frozen identifiers

The system is **Jababeka Asset Optimization**. That is the product name and the only one: `<title>`,
the sign-in card, the sidebar brand, the sidebar footer and the exported report covers all read it.

It is **not** "Jababeka Infrastructure" and not "JI Platform". JI and GBC are the two asset books the
system holds; they name the data, never the system:

| Term | What it names | Where it appears |
| --- | --- | --- |
| **Jababeka Asset Optimization** | the system | title, sign-in card, sidebar, footers, report covers |
| **Jababeka Infrastructure (JI)** | industrial book — 188 vacant plots, ids `JI-CKR-26-nnnn` | Industrial registry, Service revenue |
| **Grahabuana Cikarang (GBC)** | commercial book — 142 plots, 20 held by GBC, ids `JI-CML-26-nnnn` | Commercial registry, both validation queues |

A short sub-line `JI + GBC · Cikarang` sits under the brand in both places so the reader sees the
scope without opening a register. The one remaining "Jababeka Infrastructure" in `index.html` is
`PT Jababeka Infrastructure` inside the estate clauses (EN and ID) — a company name, not the system;
leave it.

**Where the brand strings live — eight places, no others.** Change all eight together or the name
splits: the static markup is what paints before `setLang()` runs, and `STR` is what survives a
language switch and re-sets `document.title`.

| # | Place | Key / selector |
| --- | --- | --- |
| 1 | `<title>` in `<head>` | plain text, `— Asset &amp; Service Operations` suffix |
| 2 | `<meta name="description">` | the only prose that reaches search engines and share previews |
| 3 | favicon data-URI SVG | `%3EJAO%3C` and `font-size='11'` |
| 4 | `.monogram` — two nodes (gate, sidebar) | text `JAO`; sizes in `.monogram` and `.gate-brand .monogram` |
| 5 | sign-in card | `#gateName`, `#gateSub` |
| 6 | sidebar brand | `#brandName`, `#brandSub` |
| 7 | sidebar footer | `<b>` (company line) and `#sideFoot` copy |
| 8 | `STR` dictionary | `app.name`, `app.brandSub`, `app.foot`, `app.docTitle` — both languages |

Three numbers are sized to this name and must be re-checked after any change, not just the text:
`.brand-name` is `11.5px` with `line-height:1.35` because the name wraps to two lines in the 252 px
sidebar; `.monogram` is `12.5px` and `.gate-brand .monogram` is `12px` so three letters sit inside the
34 px / 32 px square. The sign-in card still holds the full name on one line at 12 px.

**Identifiers that keep the old form on purpose — do not "finish" the rename here:**

| Identifier | Value | Why it stays |
| --- | --- | --- |
| Storage keys | `ji_platform_public_v20`, `ji_change_log_public_v20`, `ji_lang`, `ji_session`, `ji_access_log`, `ji_dv_seg` | renaming reseeds every browser and discards local edits |
| Record prefixes | `JI-CKR-26-nnnn`, `JI-CML-26-nnnn` | primary keys joined across registers, validations and photo maps |
| Repository / Pages | `PLJKT/ji-industrial-platform`, `pljkt.github.io/ji-industrial-platform/` | the URL is the deployment |
| Seed marker | `COMM_SEED_VERSION = 2026-12-03.thamrin.r2` | versioned to the data, not to the name |
| JSON export file name | `ji-platform-YYYY-MM-DD.json` | file name only; `importJson()` never reads it |
| Dated snapshots | `index_after_*`, `index_before_*`, `archive/old-html/*`, `JI Industrial Platform - Verified Asset Register.xlsx`, `index_after_ipl_calibration_2026-12-03.html` | audit trail of older builds — the old name there is a date stamp, not a product claim |

**Renaming again** means: the eight places above, the three size numbers, the opening paragraph of
`README.md` that explains the change, the `brand` line and both `FOOT_*` strings in
`render_brief.py`, then re-render both PDFs and add a dated entry below. Nothing else in the file
carries the product name.

## 15. Change log — 1 December 2026

> **Reading note.** The entries below are a dated release history: the counts, rates and photo
> numbers in each entry describe the build at that date and are kept as a record, not as the current
> state. Current KPIs, record counts and area totals are recomputed live from `STATE` on the Overview
> view; treat the Overview screen, not this log, as the source of truth after a rebuild.

Four changes landed together; all of them are visible on Overview as new or re-scoped rows.

1. **Estate management.** New view `?v=estate`, data in `estate_block.js` (`ESTATE_META`,
   `ESTATE_CONTACTS`, `ESTATE_CHARGES`, `ESTATE_PARTS` — seven parts, 82 clauses, EN/ID, with source
   page numbers), rendered by `viewEstate()`. Sidebar entry under *Operations*. Overview row
   “Estate management · 82 records · 7 parts · 82 clauses in the 2023 revision”.
2. **Industrial register replaced.** The seed now holds 188 vacant plots from `Data Tenant Kosong.xlsx`
   (seven kawasan sheets), replacing the 203-plot workbook. New per-row fields: `debtor` (Debtor a/c),
   `bstatus` (gedung / lahan), `tstatus` (aktif / tunda), `pic` and `pic2`, with the phone number kept in
   `contact`. `zone` gained `kij7`. 171 owners replace 185. `viewAssets()` was rewritten: 12 columns,
   four KPIs, filters for zone, building type, building status, billing status and land range, plus six
   sorts. The “all assets on one map” panel was removed: the new sheet carries no coordinates, so every
   row would sit at `geo = pending`.
3. **Service revenue rebuilt from invoices.** Module-level constants `SERVICE_FX` (16,000),
   `SERVICE_ITEMS` (4 charge items and their Rp rates) and `SERVICE_INVOICES` (4 invoices with line
   items, DPP, PPN, PPh 23, due date, VA). They are declared **outside** `seedData()` — the view reads
   them directly, and a nested `const` would raise a ReferenceError in the view. `viewServices()` now
   has two tabs, `rates` and `billing`.
4. **All dummy data removed.** `seedData()` returns `deals: []`, `leads: []`, `metrics: []`; the
   `DUMMY_*` constants and the `deal` / `lead` record templates are gone; `ENUM.source` no longer has a
   `dummy` code; the service page lost its ten `Sample` rows and the demo banners. `LS_KEY` moved to
   `ji_platform_v14` so an existing browser cannot replay the old 203-plot seed.

5. **Commercial field survey imported.** `Survey form.xlsx` (142 rows, 15 columns) was matched
   to the 142 commercial records on sector + block + number (136 exact, 6 by nearest centroid in
   the same block), and every answer is stored verbatim in new `srv*` fields
   (`srvAvail`, `srvIntent`, `srvCond`, `srvFloors`, `srvPower`, `srvWater`, `srvWw`, `srvPrice`,
   `srvSc`, `srvNotes`, `srvPic`, `srvVerified`, `srvPriceLo`, `srvPriceHi`, `photos`).
   `viewCommercial()` gained a tab bar (`TAB.commercial`, *register* / *survey*) and a new
   `commSurveyHtml()` table; the drawer gained a *Survey findings* card inside
   `commercialDetailExtra()`. `applySurvey()` now keeps `survey = yes` for a commercial row that
   carries `srvVerified`, instead of resetting it to the validation-record result. `LS_KEY` moved
   to `ji_platform_v15`. Two derivations only: Condition Good/Fair/Poor → A/B/C, and a parsed
   price range; service charge stays as written.

6. **Cover photographs embedded.** `COMM_PHOTOS` (57 entries, asset id → 480 px JPEG data URL)
   sits at top level, between `seedData()` and the storage section — not inside `seedData()`, which
   would make it a function-local and invisible to `commercialDetailExtra()`. The drawer appends a
   *Cover photograph* card after the survey fields; the image toggles a `.zoom` class for a
   full-screen view. Covers were selected outside the app: keyword match for the 27 photos with
   descriptive filenames, and a hand-picked façade frame for the 30 WhatsApp folders. Page size
   grew from 636 KB to 2.53 MB; `localStorage` stays at 570 KB because the covers are file
   constants, not state.

7. **Second pass on the survey data (accuracy re-check).** Every one of the 142 pairs was re-read
   from the workbook and compared field by field. Two real errors and one omission came out:
   (a) `Last Verified` is **two different things** — the visit date on the 67 answered rows, and a
   **planned date** (4 Jan – 17 Mar 2027) on the other 73. Only the visit dates had been kept, so
   the schedule was lost and the dashboard read `0 scheduled`; `srvPlan` now holds those 73 dates
   and `syncValidations()` pushes them into the queue as *Scheduled* with `plannedDate`.
   (b) The two `D16 · 000` rows carry status `No` ("nobody was there") — their date had also been
   dropped, and `applySurvey()` was keyed on `srvVerified`, which would have mislabelled them as
   surveyed. `srvStatus` now keeps the form's own Yes/No, and the flag follows it.
   (c) Matching was rebuilt: 26 sector + block groups each hold exactly as many rows as records;
   unique numbers are locked first, the rest assigned by shortest coordinate distance. 14 pairs
   moved, all placeholders. `srvPlot` keeps the form's own `Blok` / `No.` so a register `000` that
   is actually `01` on the building can still be tied to its photograph. `LS_KEY` moved to
   `ji_platform_v17`. Re-checked after the pass: 142 records, 67 Yes / 2 No / 73 planned,
   73 scheduled in the queue, 67 surveyed, 190 pending.

8. **Third pass: photo evidence, cover shots, service-charge unit.** The owner confirmed two
   readings and asked for the photographs to be re-checked. (a) `IPL: 660/bulan` is **thousands of
   rupiah**; 28 rows were relabelled in place to `660k/bulan` and `600k-700k/bulan`, the survey note
   now spells out `660k = Rp 660,000 a month`, and nothing else in the string changed.
   (b) The `Pics` count had been taken from `os.listdir`, so 25 WhatsApp `Salinan …` copies were
   counted twice, and 20 estate-level shots were counted against no record; 13 records were fixed
   and `JI-CML-26-0085` gained the six frames of `Blok B19 - No. 01`. Attributed total is 266 on 58
   plots. (c) All 58 cover photographs were re-picked frame by frame — the façade shot, never an
   interior, a car park or a street-only frame — and redrawn at 480 px long edge / quality 72 with
   `ImageOps.exif_transpose` applied first, because the phone's portrait shots were coming out
   sideways. `COMM_PHOTOS` holds 58 entries, 1.82 MB. `LS_KEY` moved to `ji_platform_v18`.

9. **All survey photographs embedded.** `COMM_PHOTOS` now holds every attributed frame, not one
   cover: 58 keys → ordered arrays, 266 frames in total, the cover first and the folder's remaining
   frames in filename order. Same pipeline as the covers — `ImageOps.exif_transpose`, `thumbnail`
   to a 480 px long edge (never cropped), JPEG quality 70, `optimize`, progressive — 8.04 MB of
   JPEG, 11.3 MB as base64, about 31 KB a frame. The drawer keeps the *Cover photograph* card and
   adds an *All photographs* card: a three-column grid, each cell numbered with its pixel size,
   either image toggling `.zoom` for a full-screen view (the toggle clears any other zoomed frame
   first, so two images cannot stack). New CSS `.srv-grid` / `.srv-thumb` / `.srv-cell`; new i18n
   key `c.srv.all` (All photographs / Semua foto). Page size 3.09 MB → 11.4 MB, still far inside
   the GitHub Pages 1 GB published-site limit, so no paid tier is needed. `localStorage` unchanged
   (570 KB): the photographs are file constants. Verification before release: 58 units, 266 frames,
   every unit's frame count equals its `photos` field, every first frame equals the previously
   approved cover, every payload decodes to a JPEG ≤480 px, no file sits outside its own folder,
   12 random frames recomputed byte-for-byte from the originals matched, and 0 frames repeat inside
   a single unit. 39 files in 20 groups are byte-identical across neighbouring plots (the same
   entrance or access-road frame saved into each adjacent folder); they are kept where the folder
   put them, so `Pics` still equals the folder count.

10. **Full-screen viewer with frame navigation.** The old behaviour — a bare `.zoom` class toggle on
   the image — could only be undone by clicking the same picture, and the cover and the thumbnails
   shared it, so a second image stacked on the first. Replaced by a single viewer: `<div id="srvLb">`
   (fixed, z-index 400) with a stage, a large `<img>`, ×, ‹ › and a `3 / 6` counter. Frames are
   addressed by `data-aid` / `data-k` on every `<img>`, so one delegated click handler on the
   document opens the viewer from either the cover or any thumbnail; `Next` / `Prev` wrap around,
   ArrowLeft / ArrowRight do the same, and ×, Escape, a click on the picture or on the backdrop all
   close it. `document.body.style.overflow` is restored on close. The handler is registered in the
   capture phase and retries until the viewer element exists, because the block lives at the end of
   the main script while the markup is parsed after it. The grid header now reads *7 Photos · cover
   included* and the drawer keeps the plot's own *Photos* figure, so the on-screen count can be
   compared directly with *Survey findings*. Verified by walking all 58 plots: every grid holds
   exactly the *Photos* number of cells, the cover card is present for all 58, and 0 mismatches.

11. **Commercial validation queue reads the survey form.** *Planned survey* became *Survey date*,
    driven by the source workbook instead of a blank `plannedDate`: 67 plots marked Yes show the real
    visit date (`srvVerified`, falling back to `checkedAt`), the 2 marked No show the attempted visit
    labelled *visited, not completed*, and the 73 unvisited plots show the 2027 window labelled
    *planned*. *Done* and *Proof* were replaced by *Photos*, the real frame count of that plot
    (`COMM_PHOTOS[aid].length`), so a row can never read 0 photos for a plot whose frames are
    embedded. KPI 4 became *Photographs 266* with the foot *58 plots with photographs*, and the
    completion-band filter became a photo filter (58 with photos / 84 without). `valDrawer` hands off
    to `valDrawerCom`, which renders a read-only survey summary, the plot's photo grid (same viewer)
    and four editable queue fields — date, person in charge, result, notes — with no evidence block
    and no IndexedDB upload. `saveValidation` hands off to `saveValidationCom`, which writes the
    date, PIC and notes back onto the commercial record (`srvPlan` / `checkedAt` / `srvPic` /
    `srvNotes`) and re-runs `applySurvey`, so the Commercial register's Survey results tab shows the
    same date. Why the old columns never moved: `valScore` is 50% evidence coverage + 30% schedule
    (date, PIC, result, one third each) + 20% at least one uploaded photo; the commercial rows have
    an empty evidence block and zero `rec.photos`, so every row scored exactly 20% and *Proof* read
    0 — a score about the drawer's own paperwork, not about the field visit. The industrial queue
    keeps that scoring, its *Done* / *Proof* columns and its upload form, because it still records
    evidence by hand. Verified before release: KPIs 75 / 73 / 67 / 266 (58 plots); date coverage
    67 actual + 2 attempted + 73 planned + 0 blank; column widths 10 + 13 + 10 + 15 + 8 + 6 + 11 + 8
    + 7 + 12 = 100; the 0003 drawer shows 6 frames, 2026-12-01 and Ribat with no upload control;
    changing 0084 from 2027-01-04 to 2027-02-01 moved the Commercial survey row to 2027-02-01 and
    was set back; photo filter returns 58 / 84 / 142 rows; no console errors on the full-site pass.

12. **Both queues on one behaviour; one date format.** The industrial queue was rebuilt to match the
    commercial one. *Planned survey* became *Survey date* with the same three states (Surveyed and
    Access blocked are real dates, anything else is the plan), *Completion* and *Done* / *Proof* were
    dropped, and the fourth KPI became *Visits logged* — rows with a real visit date, currently 0 of
    188, which is the honest state: no industrial visit has been recorded yet. The photo column went
    with the upload; the industrial queue has no survey photographs. `VAL_SORTS` lost the two
    completion keys and gained `dateAsc` / `dateDesc`, so both queues sort by survey date or by the
    last update, and the default is earliest date first. The industrial drawer moved to
    `valDrawerInd`: a read-only *Register summary* (owner, estate, block / lot, zone, building type
    and status, land and building area) plus the same four editable fields as the commercial queue —
    date, person in charge, result, notes — with no evidence sheet and no upload. `saveValidation`
    now hands both segments to their own saver; `saveValidationInd` treats Surveyed and Access
    blocked as real dates (writing `checkedAt`), anything else as the planned date
    (`plannedDate`), then re-runs `applySurvey` so the register's Survey column follows the result.
    The old evidence drawer code is left in place but unreachable. Dates are now printed through
    `fmtDate` on the survey table (`srvPlan`, `srvVerified`), the commercial record drawer and the
    Survey findings hint, so every page shows *30 Nov 2026* instead of a mix of ISO and long form;
    the survey table's column widths were rebalanced to 14 / 7 / 9 / 12 / 6 / 11 / 10 / 8 / 10 / 9 / 4
    = 100 and its minimum width raised to 1180 px so *HOLLYWOOD ARCADE* no longer truncates.
    Verified: industrial KPIs 188 / 0 / 0 / 0, columns ID / Block / Owner / Zone / Land / Survey date
    / PIC / Result / Register / Updated summing to 100, dated filter 0 / undated 188; setting row
    0001 to 2027-03-01 with result Scheduled wrote `plannedDate` and rendered *01 Mar 2027 · planned*,
    then returned to Pending; the commercial survey tab reads *04 Jan 2027*; the commercial queue
    still reads 75 / 73 / 67 / 266 with 67 actual + 2 attempted + 73 planned; full-site pass and both
    queue passes with no console errors.

Current anchors to check after a rebuild (recompute from the seed; Overview shows the live values):
industrial 188 plots / 862,796 m² land / 306,549 m² building; commercial 142 / 7,806 m² /
17,865.5 m²; owners 171; validation queue 330 (188 + 142) — 142 surveyed and 0 scheduled on the
commercial side, the 188 industrial rows still pending; 624 embedded photographs on 128 commercial
plots; recovery potential Rp 1.33 bn a month at full use; stock value Rp 3.45 tn; estate 82 clauses
in 7 parts. The commercial survey carries 142 `Yes` rows, of which 111 state an availability
conclusion and 31 do not; no commercial plot holds a planned visit date.

## 2026-12-02 — Service revenue rebuilt as a recovery model

1. **Invoices are calibration, not data.** `SERVICE_INVOICES` is gone; `SERVICE_CALIBRATION` keeps
   only the four sample invoices' type, billed area and water / wastewater / waste quantities, which
   derive the two intensities (0.0414 m³ water and 0.00087 m³ waste per m² built). No billed amount
   is stored, exported or shown. `SERVICE_ITEMS` and `SERVICE_FX` stay for the rate card.
2. **New page.** `viewServices` renders two blocks, Industrial (188) and Commercial (30 confirmed
   Kosong), each with four KPIs, a revenue bridge (line, basis, quantity, unit rate, monthly, annual),
   a by-building-type table, a 0–100% occupancy ladder with a stacked chart, a top-ten contributor
   table, editable assumptions and a method card. `recModel`, `recLine`, `recSum`, `recByType`,
   `recAssump` sit next to the view; constants `REC_RATE`, `REC_DEFAULT`, `REC_KEY`,
   `SAMPLE_WI`, `SAMPLE_WSI`.
3. **Basis.** Billed area: land on Kavling, building on every other type. Utilities: built floor area
   only, so land-only plots recover maintenance alone. Waste hauling modelled on TOB and Kavling only.
   Occupancy applies to utilities, never to the maintenance base.
4. **Assumptions persist per browser** under `ji_rec_assump`, with a reset button wired through
   `data-reclear` in the click handler; typed values are saved in the `data-num` branch.
5. **Overview updated** to the new figure: recovery potential Rp 1.30 bn a month at full use
   (Rp 1.29 bn industrial + Rp 10.5 m commercial), and the module row now counts 218 vacant plots
   instead of four invoices. `d.k.rev`, `d.k.revFoot`, `d.row.svc`, `d.snapNote` and `v.services.sub`
   reworded in both languages.

Numbers to check after a rebuild: industrial base Rp 974.0 m / utilities Rp 315.8 m / total
Rp 1.29 bn a month (Rp 15.48 bn a year); commercial base Rp 5.7 m / utilities Rp 4.7 m / total
Rp 10.5 m a month (Rp 125.7 m a year); portfolio Rp 1.30 bn a month, Rp 1.13 bn at 50%; Kavling
Rp 829.8 m of the industrial base; 30 Kosong, 29 in use, 83 unanswered; estate 82 clauses in 7 parts.

## 2026-12-02 — Service revenue reframed as a portfolio monetisation model

1. **The question changed.** The page no longer answers "what can the utility lines bill"; it answers
   "what can the idle stock monetise", and it names the three levers before showing any number —
   bill now (maintenance, already invoiced, the floor), activate (utilities and rent on occupation,
   the upside), transact (sale or lease, priced on the owner register, outside this page). A three-cell
   strip carries the framing on both tabs, so nobody reads the page as a rent model.
2. **Industrial is priced; commercial is not.** The commercial tab now refuses to compute money until
   a commercial rate exists. It shows only the known facts (30 confirmed vacant, 4,775 m², 12 types,
   the 29 in use excluded, the 83 unanswered listed but not valued), a four-item list of what is
   missing, and a planning-rate input with a one-click "use industrial rate" proxy. Later the tab
   renders the full detail under a "planning figure — not a measured tariff" banner; every commercial
   figure is graded P. `recAssump` gained `comRate` (default 0 = unpriced) and `recLine` gates
   commercial money on it, so the dashboard total is industrial-only until a rate is entered.
3. **Evidence grading.** The revenue bridge gained an evidence column: A rate and volume from
   invoices (maintenance on buildings), B rate from invoices and volume modelled (Kavling land on a
   single invoice at 85% of the base; water and wastewater intensities from four bills), C thin sample
   (waste, two bills), P planning. The bridge also splits maintenance into buildings and Kavling land
   so the 85% concentration is visible instead of buried in one line.
4. **Energy of the page kept, order changed.** The tabs, KPI row, bridge, type table, occupancy ladder,
   chart, top-ten and method card stay; the levers strip and the algorithm line were added above them,
   and the page states that occupancy applies to the utility terms only.
5. **Wording and numbers.** `s.portfolio` reads "priced today … the commercial block holds N vacant
   units over X m² but has no rate"; a second key covers the priced case. `d.k.revFoot` gained
   `d.k.revFoot2` for the unpriced case. `s.k.noprice` became "Monthly potential". The old
   `s.scope.blankFoot` valuation of the 83 unanswered plots (+Rp 20.4 m) is gone — answering them is
   now a data-collection item, not a number.

Numbers to check after a rebuild: industrial 188 plots, 812,766 m² billed, base Rp 974.0 m, utilities
Rp 315.8 m, Rp 1.29 bn a month and Rp 15.48 bn a year, Rp 1.13 bn at 50%; Kavling land Rp 829.8 m of
the base and buildings Rp 144.3 m; commercial 30 plots / 4,775 m² / 12 types, monthly potential "not
priced", three KPIs read — / no rate card / not priced; the proxy button yields Rp 5.7 m base +
Rp 4.7 m utilities = Rp 10.5 m at full use, flagged planning; reset returns to unpriced; dashboard
recovery potential Rp 1.29 bn with the foot "industrial — the commercial block is not priced yet".

## 2026-12-02 (later) — Sale and lease value becomes the second layer of Service revenue

The page answered only half of the portfolio question: what the idle stock recovers each month. The
other half — what it is worth if sold or let — is a capital event, so it got its own layer instead of
being mixed into the monthly figure.

1. **Two layers, one page.** A switch at the top (`data-svc-layer`, `TAB.svcLayer` defaulting to
   `rec`) swaps between Recurring recovery and Sale and lease value, and each button carries its own
   headline: Rp 1.29 bn/mo against Rp 3.45 tn, or "not priced" on the commercial recovery side.
   `viewServices()` returns `viewTx(seg)` when the second layer is active, so the tabs and the layer
   bar stay in the same place across both.
2. **The value base cannot come from the register.** Every industrial row is `intent=lease`,
   `priceUnit=m2mo`, empty `price`; every commercial row is `priceUnit=tot`, empty `price`. The layer
   therefore applies market rates to register areas and says so above the KPI row: the value base is
   external evidence, cited in a market-anchor table with source links, not a stored price.
3. **Method.** sale value = land m² × land rate + built m² × build rate; annual rent = built m² ×
   monthly rent × 12; gross yield = rent / value; years = value / rent. Industrial defaults Rp 3.0 m
   land, Rp 2.8 m build, Rp 60 k rent; commercial Rp 18 m, Rp 8 m, Rp 45 k. Editable per segment and
   kept in `ji_tx_assump`, reset back to the defaults (`data-txreset`); the `data-num` handler now
   persists `FILTER.tx` as well as `FILTER.services`.
4. **Calibration.** Commercial rates reproduce the Artha Niaga listing: 48 m² land and 80 m² built
   at Rp 18 m and Rp 8 m is Rp 1.504 bn against a Rp 1.5 bn ask. Industrial rent reproduces the 541
   m² warehouse at Rp 380 m a year (Rp 60 k gives Rp 389 m).
5. **Reading as a portfolio.** Industrial value is 75% land; the rent yields 6.4% against it. Commercial
   yields 3.6% on land and frontage, so the shophouse is a land position, not an income one. The closing
   line compares both segments and drives the sale-versus-hold argument.
6. **Value of the stock, not proceeds.** Owners are recorded per plot, so the page states under the
   value table that this is the value of the stock under management, not a receivable of the estate.

Numbers to check: industrial 862,796 m² land and 306,549 m² built → Rp 3.45 tn (2.59 tn land + 0.86
tn buildings), rent Rp 220.72 bn, 6.4%, 15.6 years, Rp 18.33 bn per plot; commercial 30 units,
1,904.5 m² land and 4,775 m² built → Rp 72.48 bn (34.28 + 38.20), rent Rp 2.58 bn, 3.6%, 28.1 years,
Rp 2.42 bn per unit; layer buttons read Rp 1.29 bn/mo and Rp 3.45 tn; commercial recovery reads
"not priced". Both tables and every KPI were checked in EN and ID with no console errors.

## 2026-12-02 (later still) — Sale and lease split, lease at four discounts

One value number and one rent number were hiding a decision. The layer now separates the exit from the
income, and puts the income under four prices instead of assuming the asking rent clears.

1. **Two cards, not one.** `x.bridge` became the sale card (land, buildings, total, owner note, no rent
   rows), and a new lease card carries `scCols` with four rows generated from `[1, 0.75, 0.5, 0.25]`.
   KPI row follows: sale value, lease at market rent, gross yield at market, gross yield at a quarter.
2. **Each row is derived, not typed.** rent = market rate × share; income = full rent × share;
   yield = income / sale value; years = value / income; given up = full rent − income. The 100% row
   shows a dash in the given-up column instead of Rp 0.
3. **A bar in the first cell** is 86px wide and fills to the share, so the four rows read as a fade
   without a chart component. Track `#EFECE5`, fill `#B98A2E`, matching the card palette.
4. **Wording.** Sale card hint "Land and buildings at market rates"; lease hint "Rent goes to the
   owner, not to service revenue"; a closing line under the table says every 25 points of discount
   removes a quarter of the rent and doubles the years to value. `x.col.item` dropped "Charge" because
   the sale card charges nothing.
5. **Compare line** now carries both ends: industrial 6.4% at market and 1.6% at a quarter, commercial
   3.6% and 0.9%, closing on "land, not rent, carries both".

Numbers to check, industrial: 60,000 / 45,000 / 30,000 / 15,000 per m² per month; Rp 220.72 / 165.54 /
110.36 / 55.18 bn a year; 6.4 / 4.8 / 3.2 / 1.6%; 15.6 / 20.8 / 31.2 / 62.5 years; given up — /
55.18 / 110.36 / 165.54 bn. Commercial: 45,000 / 33,750 / 22,500 / 11,250; Rp 2.58 bn / 1.93 / 1.29 /
644.6 m; 3.6 / 2.7 / 1.8 / 0.9%; 28.1 / 37.5 / 56.2 / 112.4 years; given up — / 644.6 m / 1.29 bn /
1.93 bn. Both languages, both segments, no console errors.

## 2026-12-03 — Service revenue value layer rebuilt as one screen

The two-card layer was honest but long: a sale table, a lease table, a type table, a top-ten and an
anchor table, all open at once. The rebuild keeps the same arithmetic and cuts the reading to one
screen.

1. **Order.** Layer switch, tabs, scope line, a one-sentence verdict, three numbers, one table with a
   sell row and four lease rows, a land-versus-buildings bar, editable assumptions, three method lines,
   then a single toggle for the detail. Industrial and commercial still swap by tab.
2. **Net, not gross.** `TX_NETF = 0.90 × 0.92 × 35/36 = 0.805`, applied to gross rent: 10% vacancy,
   8% operating cost, one month of agent fee amortised over a three-year term. Every lease row now
   shows net in bold with gross beneath it, gross and net yield side by side, and years computed on net.
3. **One table.** The sale row carries the value as a one-off before a 3% fee and dashes in the yield
   and payback columns; the four lease rows share the same columns, so the reader compares sell against
   each price without switching cards.
4. **Value split as a bar.** Land and buildings as one stacked bar with two labels and a sentence that
   says buildings are 25% of industrial value and 53% of commercial — which is why the commercial rent
   yield looks low against its value.
5. **Detail behind a toggle.** `TAB.txMore` with `data-txmore` renders the type table, the top ten and
   the anchors only on request. The page height at default is about 1,370px instead of 2,700px.
6. **31 retired keys.** The old sale/lease card and comparison keys are gone; 80 `x.*` keys remain, all
   referenced.

Numbers to check, industrial: sale Rp 3.45 tn (75% land), gross Rp 220.72 bn, net Rp 177.68 bn, net
yield 5.2%, 19.4 years; 75% → 133.26 bn / 3.9% / 25.9; 50% → 88.84 bn / 2.6% / 38.8; 25% → 44.42 bn /
1.3% / 77.6; given up 55.18 / 110.36 / 165.54 bn. Commercial: sale Rp 88.74 bn (49% land), gross
Rp 3.07 bn, net Rp 2.47 bn, 2.8% / 35.9 years; 75% 1.86 bn / 2.1% / 47.8; 50% 1.24 bn / 1.4% / 71.7;
25% 618.5 m / 0.7% / 143.5. Detail toggle opens three tables; no console errors in either language.

Entry 35 — Service revenue, calibration finished: seven industrial samples, commercial IPL in the model
(3 Dec 2026)

**What changed.** The recovery layer had two thin spots: the industrial rate card rested on four bills
that did not cover every type, and the commercial block had no rate at all, so the whole shop-house
stock sat outside the portfolio total. Both are now closed — one with more bills, one with a filed
tariff — and the page copy that said otherwise is gone.

1. **Seven industrial samples.** COB `26/10/1498` (1,104 m²), SMH `26/10/2175` (718 m²) and Bizpark
   `26/10/1626` (500 m²) join Kavling, TOB, SIB and SFB, so every industrial type now has a bill
   behind it. Amounts still never enter the register; only the quantities that calibrate the method do.
2. **The 30 m³ meter floor.** Five of the seven bills bill exactly 30 m³ of clean water and 25.5 m³ of
   wastewater whether the plot is 500 m² or 1,741 m². That is a per-connection minimum, so `REC_MINW =
   30` makes the water term `max(30, built m² × intensity)`. 76 of the 188 plots land on it, and total
   water jumps 12,262 → 13,343.1 m³.
3. **A rate card the reader can audit.** A table under the method prints the four USCen rates as they
   appear on the bill, the Rp conversion at 16,000, the charge basis and the floor, so the arithmetic
   can be followed line by line without reading code.
4. **Commercial IPL.** The filed schedule (`TARIF IURAN PENGELOLAAN LINGKUNGAN (IPL) - RUKO`, per unit
   per month, exclude tax) prices six clusters; five have no line and are left blank rather than
   proxied. 62 of the 142 records now carry a `serviceCharge`, 23 of the 40 vacant units do. The
   commercial layer gains an IPL KPI — Rp 16.2 m a month, Rp 194.2 m a year, 23 of 40 units priced,
   17 blank — and the portfolio sentence names it.
5. **Rulings written into the data.** Hollywood Arcade, Education Park and Sudirman Boulevard stay
   empty (decision, not an estimate); where field collections span a range the higher end is kept;
   where a verified collection differs from the printed tariff the collection wins, which is why Trace
   reads 660 k, Rodeo 700 k, Green Market 660/720 k, Wimbledon and Mekar Indah 1.0 m.
6. **Copy that no longer contradicts the numbers.** `s.portfolio` no longer says the commercial block
   has no rate; the "what is missing" list now asks for the five uncovered clusters, commercial utility
   bills and occupancy for the 61 unanswered plots, instead of a schedule that has since been filed.
   The dashboard recovery KPI adds the IPL line to its total and says so in the footnote.

Numbers to check, industrial: maintenance Rp 974.0 m unchanged; utilities Rp 342.7 m (water 179.3,
wastewater 152.4, waste 10.9); total **Rp 1.32 bn a month, Rp 15.80 bn a year**, Rp 1.15 bn at the 50%
target. Commercial: IPL **Rp 16.18 m a month, Rp 194.16 m a year** from 23 of 40 units over 2,666 m²
built; 17 blanks carry 3,025 m², 53% of the vacant floor. Register-wide 62 of 142 records, Rp 47.11 m
a month. Portfolio Rp 1.33 bn a month. Verified in headless Chrome, EN and ID, no console errors; the
`serviceCharge` merge needed `COMM_SEED_VERSION` bumped to `2026-12-03.ipl.r1` so browsers holding the
old localStorage state pick the new field up.

## 2026-12-03 — Names retained in build; availability column on the validation queue

1. **Owner and surveyor names restored.** The seed now carries real owner names (`REAL_OWNERS.name`,
   `REAL_COMMERCIAL.ownerName`) and real surveyor names (`srvPic`, backfilled to validation `pic`),
   joined from the private master by id. `scrubState()` no longer tokenizes names or `srvPic`; it still
   clears owner/asset contact phones and asset `pic`/`pic2`, which stay private. `LS_KEY` and
   `CHANGE_KEY` moved to `..._v20` so existing browsers reseed instead of replaying the anonymized
   v19 state.
2. **Availability column.** The commercial validation queue table gained an *Availability* column
   (`c.srv.avail`, value `srvAvail`); the industrial queue has no availability field and is unchanged.
3. **Compliance note.** Publishing owner names to a public static site is a deliberate posture
   decision; re-check the data-protection rules before relying on it. Contact phone numbers remain
   scrubbed, and the private master JSON must not be committed to this repository.
4. **Menu move.** *Estate management* was moved from the *Operations* sidebar group to *Reference*.
   View routing (`?v=estate`), `viewEstate()` and the Overview row are unchanged; only the grouping in
   `renderNav()` changed.

## 2026-12-03 — 38 new commercial surveys (M. H. THAMRIN + NIAGA RAYA)

1. **Scope.** `Survey form.xlsx` gained rows 106–143: 36 plots on M. H. THAMRIN
   (B2 001A/B/C, 3; B1 055–058, 006, 068–075; A 001, 018–020, 033, 035, 037, 039, 055, 056,
   070, 072, 076) and 2 on NIAGA RAYA (CAPITOL 8O and 8I). Every row has `Survey Status = Yes`,
   `PIC = Ribat`, `Last Verified = 2026-12-03`; coordinates were matched exactly to the register,
   never by row order or fuzzy address. All 38 `srvPlan` values were cleared.
2. **Fields copied, not inferred.** Availability, owner intent, condition, power, water,
   wastewater, price, service charge, notes and verification date were copied into the `srv*`
   fields. Blank cells remain blank; notably the six B01 006 rows have no availability, intent or
   condition, and the two NIAGA RAYA rows have only the visit note ("Alamat tidak ditemukan,
   dokumentasi berdasarkan titik di gmaps").
3. **Floors anomaly in the source.** The `Floors` column in 30 of the 36 M. H. THAMRIN rows
   contains `2026-05-02`, a date rather than a floor count. Those values were not written as
   floors; the field stays blank and the anomaly is recorded here. The six B01 006 rows carry
   usable text (`2,5 (berdasarkan ruko sudirman boulevard)`) and were copied.
4. **Photographs.** 27 photo folders map one-to-one to a register id: 12 A, 12 B1, 1 B2
   (No. 3) and 2 NIAGA RAYA. Each frame was rotated by EXIF, resized to a 480 px long edge and
   embedded at JPEG quality 72; 156 new frames add 5.29 MB. The two NIAGA RAYA folders are
   byte-identical copies (same SHA-256), so the `No. 81` folder is used for the form row `8I`.
5. **Ambiguous numbers deliberately left without photos.** 11 visited records share a base
   number but have no one-to-one folder: B2 001A/B/C (folder `Blok B2 - No. 1`), five B01 006
   records (folder `Blok B1 - No. 6` already belongs to `JI-CML-26-0119`), and A 001A/B/C
   (folder `Blok A - No. 01`). No photo set was copied across those records; they remain
   surveyed with 0 photographs rather than claiming evidence that cannot be tied to one plot.
6. **Counts.** 142 of 142 commercial plots surveyed, 0 scheduled, 0 blank. `COMM_PHOTOS` now
   holds 624 frames across 128 plots; 14 plots have no photo. Four Hollywood Junction records
   (`JI-CML-26-0052`–`0055`) had two embedded frames but `photos = 0`; the count field was aligned
   to the array, so register, drawer and queue now agree.
7. **Seed bump and verification.** `COMM_SEED_VERSION` is `2026-12-03.thamrin.r2`. Headless Chrome
   loaded the local file: 142 commercial records / 142 surveyed / 142 validation rows; commercial
   queue reads 0 in queue, 142 surveyed, 624 photographs, 14 without; CAPITOL `JI-CML-26-0001`
   opens with 8 photos and the correct note; B2 No. 3 opens with 5 photos and its price / power;
   no console or page errors. Screenshots: `commercial-after-thamrin.png`,
   `validation-commercial-tab.png`, `capitol-drawer-survey.png`.

## 2026-12-03 — System renamed to Jababeka Asset Optimization

1. **Why.** The console holds two asset books — Jababeka Infrastructure (JI) industrial assets and
   Grahabuana Cikarang (GBC) commercial plots — so "Jababeka Infrastructure / JI Platform" named one
   of them and misread the other. The product name is now **Jababeka Asset Optimization**; §14 is the
   contract that keeps the system name, the two book names and the frozen identifiers apart.
2. **What changed.** Eight brand places, three CSS numbers, nothing else: `<title>`, meta description,
   favicon letters `JI`→`JAO`, both `.monogram` squares, `#gateName`/`#gateSub`,
   `#brandName`/`#brandSub`, the sidebar footer `<b>` and copy, and the four `STR` keys `app.name`,
   `app.brandSub`, `app.foot`, `app.docTitle` in EN and ID. Sub-lines read `JI + GBC · Cikarang`.
3. **Sizing.** `.brand-name` 12.5 → 11.5 px with `line-height:1.35` (the name wraps to two lines in the
   252 px sidebar), `.monogram` 16 → 12.5 px, `.gate-brand .monogram` 15 → 12 px. The sign-in card
   still fits the name on one line.
4. **Kept deliberately.** `LS_KEY`, `CHANGE_KEY`, `COMM_SEED_VERSION`, the `JI-CKR`/`JI-CML` prefixes,
   the repository name, the Pages URL and the `ji-platform-YYYY-MM-DD.json` export name — §14 lists all
   of them with the reason. No shape change, so no version bump and no data migration: a browser that
   already holds state keeps it.
5. **Docs.** `README.md` opening rewritten to name both books and to say why the old name was retired;
   the dated snapshots and the verified-register workbook keep their old file names on purpose.
6. **Report covers.** Both PDFs re-rendered from `render_brief.py`: cover brand line
   `Jababeka Asset Optimization · JI + GBC · internal operating system 2026`, footers
   `Jababeka Asset Optimization · Commercial plot survey / Survei kios komersial · 3 December 2026`.
   Still 31 pages with the same page map (1:3 2:3 3:4 4:5 5:6 A:8 B:16); neither text layer contains
   "Infrastructure" or "JI Platform".
7. **Verification.** Commit `183dc9b`, headless Chrome against the local file and the live Pages site:
   title, sign-in card, sidebar and footer read the new name in EN and ID; 0 console errors; commercial
   still 142 records / 128 photo units / 20 GBC · 114 Owner · 8 Belum BAST; industrial still 188 rows;
   the Overview KPI row is unchanged, so the rename carried no data side effect.

## 2026-12-04 — Second pass: photo sort, photo filter, and the plots with no register row

- **Sort is a filter field, not a tab.** `FILTER.asurvey.sort` picks between `block` (default),
  `photos` (frame count desc, block as tie-break) and `latest` (visit date desc). The sort runs on
  the filtered rows before `paginate`, so the pager counts the sorted list.
- **`FILTER.asurvey.pics`** narrows to `yes` / `no` by `r.pics`, which is `v.photos.length`; a plot
  with a visit but no frames counts as *Without photos*.
- **`IND_ORPHAN_2026_12_04`** carries the ten photographed plots that have no row in the 188
  (28 frames, 480 px). `PH_SEED` indexes them beside the visit frames, so `orphanHtml()` can render a
  thumbnail and `openOrphan()` can paint the drawer through `PH.get` with no upload step.
- **Why they are not merged into `STATE.assets`**: the register total, the land and building figures
  and both revenue layers are derived from the asset rows, and these blocks have no area or owner on
  record. They are displayed under the table and stay out of every count.
- **Matching keys, in order:** block name with separators normalised, then building type from the
  cluster folder. `C 3 A` matches by block but its folder sits under `COB` while the register says
  `TOB` — kept, but flagged in `survey-round-2026-12-04.md`. GPS was tried and dropped: `lat`/`lon`
  are empty on all 188 rows, so the watermark coordinates have nothing to compare against.

## 2026-12-04 — Field round: ready list and the first seven visits

- **Seeds, then ordinary records.** `IND_READY_2026_12_04`, `IND_VISIT_2026_12_04` and
  `IND_PHOTOS_2026_12_04` ship with the build; `mergeIndRound()` copies them into `STATE` once
  behind `state.indRound1204` and the records behave like anything typed in by hand afterwards.
- **The one-time zeroing had to learn about them.** `resetSurveyOnce()` clears every non-pending
  outcome on the first load of an older state, which wiped the seeded visits. Records carrying
  `seed = 'field round 2026-12-04'` are skipped: a result that shipped with the build is a real
  visit, not a hand-ticked register row.
- **Photos without IndexedDB.** `PH_SEED` maps each seeded frame id to its data URL and `PH.get()`
  answers from it before touching the photo store, so `paintPhotos()` works unchanged. Frames whose
  id starts with `ind-1204-` render without the delete button — the file is the only copy.
- **Industrial drawer shows proof.** `valDrawerInd()` gained a read-only photo block (previously the
  drawer deliberately had none) plus the note that a photograph answers nothing about condition,
  availability or price.
- **Counts split into visits and answers.** The survey tab now counts *visited* and *with answers*
  separately (`valEvidenceN` per record); the queue's photo KPI reads the records instead of the
  commercial seed table, which had it hard-wired to zero.
- **Ready is a first-class filter.** `ready` / `readyOn` on the validation record, a `Ready` chip in
  the queue and in the survey tab's Plot column, a `Ready: All / Ready to survey` select on both, and
  `· Ready 6` appended to the queue KPI foot.

## 2026-12-04 — Both registers carry the same three tabs

1. **Why.** The industrial registry had *Assets* and *Demand*; the commercial registry had *Register*
   and *Survey results*. Each page therefore missed the one tab the other already had, and the header
   buttons behind those tabs still pointed at the industrial record: *New record* on the commercial
   page opened an asset form, and the global search box wrote into `FILTER.commercial` even when a
   survey tab was open.
2. **Survey results, industrial side.** New `indSurveyHtml(all, f)` reads `STATE.validations`
   (`seg = ind`) and renders the same four KPI cards and the same nine columns as `commSurveyHtml`:
   plot, condition, availability, owner intent, floors, price quoted, survey date, pics. Nothing is
   retyped: condition / status / intent / price / floors come from the evidence block, photos from
   the record's own count. It pages 20 rows at a time in block order, filters by condition,
   availability and zone, and opens the validation record (`data-vrec`) rather than the asset drawer.
   Availability uses the register's own vocabulary (`ENUM.status`), so the tab speaks the same words
   as the register behind it.
3. **Demand, commercial side.** `demandHtml(seg)` is now one renderer shared by both tabs; the rows
   are `STATE.demands` filtered by a new `seg` field (`ind` / `com`), with a fallback for records
   written earlier: an `assetLink` starting `JI-CML-` counts as commercial. `E_TYPES.demand` gained
   the `seg` field (`dseg` enum), `openForm` accepts a preset so a new commercial demand is born with
   `seg = com`, and `saveForm` checks *Matched asset* against both collections instead of only the
   industrial one.
4. **Wiring.** Header *New record*: `assets`→asset, `assets/survey`→asset, `assets/demands`→demand
   (`seg = ind`), `commercial/register|survey`→commercial, `commercial/demand`→demand (`seg = com`).
   Global search writes to the filter of the open tab (`assets`, `asurvey`, `demands`, `commercial`,
   `cdemand`). Empty demand pipelines show a "no records yet" line instead of a filtered-table
   message, and no pager.
5. **Verification.** `node check.py` → blocks 1, rc 0; headless Chrome, EN and ID, 0 console errors:
   industrial tabs `Assets 188 · Survey results 0 · Demand 0`, survey tab 20 of 188 rows pending,
   commercial tabs `Register 142 · Survey results 142 · Demand 0`; a test demand saved from the
   commercial tab appeared there and not on the industrial tab; a bogus `assetLink` was refused;
   search typed on the demand tab landed in that tab's own box. Browser state cleared afterwards.
   Shots: `r24-ind-survey-en.png`, `r24-ind-survey-id.png`, `r24-com-demand-en.png`,
   `r24-com-demand-id.png`.

