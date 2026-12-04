# Jababeka Asset Optimization

Operating console for two Cikarang asset books under one roof: **Jababeka Infrastructure (JI)**
industrial assets and **Grahabuana Cikarang (GBC)** commercial plots — vacant asset matching and
one-stop service revenue. The water / waste utility register and indicator framework are retained
in the data model but hidden from the navigation for this release, so they can be re-enabled later.
Bilingual English (default) and Indonesian, purpose-built for internal operating use rather than marketing.

The console used to be presented as “Jababeka Infrastructure / JI Platform”. Because it holds both books,
a name that pointed at one of them misrepresented the other, so it was renamed in December 2026. Record
prefixes (`JI-CML-…`), the storage keys and the repository name are technical identifiers and were kept.
`DEVELOPMENT.md` §14 fixes the naming contract: the system name, the two book names, and the identifiers
that stay on the old form with a reason for each.

## What this is

A single-page static system. No server, no database; the only account is the local sign-in described
below. Records live in the browser's
`localStorage` under the key `ji_platform_public_v20`; the language choice lives under `ji_lang`.
Data can be exported to a JSON snapshot and re-imported on another device. Validation photos are
browser-local Blobs in IndexedDB and travel with the browser profile, not with the JSON snapshot.

This repository and the published GitHub Pages site hold the internal-review build
(`PUBLIC_BUILD = true`). Owner and surveyor names are shown as recorded; `scrubState()` still
clears contact phone numbers and asset PIC/pic2 fields, which are kept private and are never pushed
here. Publishing owner names to a public static site is a deliberate posture decision — confirm it
still complies with the data-protection rules before relying on it. The full contact list remains in
the private master JSON, which must not be committed to this repository.

**Sign in.** The page opens on a sign-in card and stays locked until the right username and password
are typed. Two accounts exist, one per role: an Administrator and a Coordinator. The credentials are
held only in the `ACCOUNTS` table inside `index.html` and are not written in this document; rotate
them if that file is ever exposed. The session is kept per tab (`sessionStorage` key `ji_session`)
as a small record of account, role, sign-in time and session id, so a reload in the same tab stays
open and closing the tab signs out. A small account line in the header shows the signed-in name with
a log-out icon, and the card carries its own EN / ID switch so the language can be chosen before
signing in.

**Access log.** Every sign-in, sign-out, reopened tab session and failed attempt is appended to
`ji_access_log` in localStorage (newest first, capped at 300 entries) with the account, role,
timestamp in WIB and the session id; a sign-out also records how long the session lasted. Settings →
*Access log* lists the last eight entries; only the Administrator account can clear the list, the
Coordinator sees it read-only and a forged clear request is refused in the click handler. The log is browser-local: each
device keeps its own, and clearing browser data erases it. This whole gate is still a front door, not
authentication: the console is a static file, so the credentials sit in `index.html` (`ACCOUNTS`) and
anyone who can read the file can read them. Real protection would need a server that checks the
password before serving the data.

| View | Purpose | Records |
| --- | --- | --- |
| Overview | Whole-system data snapshot: eight derived KPIs, a nine-module register table, four comparison charts, and a live attention panel | derived |
| Industrial registry | One asset-centric register: each vacant plot joins its owner name, business industry, contact, zone, building type, building area, location identification, survey status, motive, ask price, pressure and KYC, plus matched demand | assets, owners, demands |
| Commercial registry | Separate register for the estate's commercial plots (shophouses, resto and kiosk parcels): plot code, sector, street, block / number, land and building area, name on record, ownership (Owner / GBC / Belum BAST), building type, survey status and source gaps, with its own filters, KPI row and estate map, plus a second tab carrying the 142-row field survey through 3 Dec 2026 (all 142 plots visited, queue synced) | commercial |
| Data validation | Field verification queue for every record not yet surveyed — industrial assets and commercial plots on two separate queues: visit date (actual, attempted or planned), person in charge, result and photographs. Both queues are read-only views of what is already recorded — the commercial one of the field survey form, the industrial one of the register — plus the four fields a visit actually produces | assets, commercial, validations |
| Service revenue | Monetisation view of the vacant stock: bill-now maintenance, activate-on-occupancy utilities, industrial priced and commercial unpriced; second layer prices sale and lease from market anchors | assets, commercial, rate calibration |
| ~~Water & waste~~ | Hidden from navigation in this release. The plants / metrics register, efficiency indicator framework and readings view are kept in the code and data for future re-enablement | plants, metrics (retained) |
| Glossary | Regulatory and technical terms with definitions in both languages | 36 entries |
| Settings | Language, import / export, storage status, record ownership, data rules | — |

## System snapshot overview

The Overview is a live snapshot, not a narrative cover page. Every number is recomputed from
`STATE` on each render, so the screen always matches the registers, queues and service data behind it:

- A snapshot strip records the generation time in WIB, the total count across the stored
  collections, and the commercial seed version. It also states the provenance boundary: every
  collection now carries real records — the two property registers come from the estate workbooks,
  the service rate card from seven October 2026 sample invoices, kept for the rates and the method only — and no format sample remains.
- Eight KPIs: industrial plots 188 (862,796 m² land / 306,549 m² building), commercial plots 142
  (7,806 m² land / 17,865.5 m² building), total land 870,602 m² plus 324,414.5 m² building, owners 171
  with all 188 plots linked, validation coverage 43.0% (142 surveyed of 330), open demand 0, recovery
  potential Rp 1.33 bn a month at full use — industrial priced, commercial priced on IPL only — and 22
  commercial plots carrying source gaps (47 flags). Exact figures are recomputed live on Overview;
  the numbers above are the last verified anchor, not a hard-coded snapshot.
- A nine-row module table with record counts and a snapshot line per module: Industrial registry,
  Owners, Commercial registry (including the Owner 114 / GBC 20 / Belum BAST 8 split), Data validation,
  Demand, Service revenue (monetisation potential, industrial priced and commercial unpriced), Water & waste (retained but hidden), Glossary,
  and Settings (access-log count against the 300-entry cap). Each row has a shortcut into its view;
  Demand lands directly on the Demand tab.
- Four charts: records by register, commercial ownership, land and building area by register, and
  validation status by register.
- A needs-attention panel with three data-quality items: the 188 industrial records still pending
  field visits, 22 commercial plots with source gaps, and industrial records whose source list names
  no on-record PIC (contact-person phone and PIC fields are scrubbed; owner names are retained in
  this build, and the full contact split lives in the private master).

The old workstream cards, three-phase roadmap and asset-status pie are removed. The snapshot is
current-state only; plans and marketing copy do not belong on this page.

## Language rules

- English is the default; Indonesian is the second language. Every label, table header, status,
  chart axis, tooltip and message switches together.
- Strings are stored as `[English, Indonesian]` pairs, so a missing translation cannot silently
  stay in the other language.
- Enumerations are stored as codes (`vacant`, `lease`, `delivered` …) and translated at render time;
  changing language never rewrites the data.
- Company names, plant names and personal names are not translated.
- Numbers, dates and currency follow `en-US` / `id-ID` conventions (`Rp 1.16 bn` / `Rp 1,16 miliar`).
- Professional terms carry a hover definition on first appearance in each view.

## Data model

`owners`, `assets`, `demands`, `deals`, `leads` drive the visible views. `plants` and `metrics` are
retained below for the hidden utility view described above. Asset IDs follow
`JI-<estate>-<yy>-<seq>` (`JI-CKR-26-0001`); new asset records inherit the estate code and the next
sequence number. Owner terms are kept separate from the physical asset record so price concessions and
decision authority can change without rewriting the property; the register view joins the owner record
onto each asset row, and the full owner record opens from the asset drawer.

`assets` mirrors the intake workbook (`JI 闲置资产登记模板`, sheet `资产主表`) field for field: asset
ID, estate, zone, block / lot, address, owner ID, owner contact, land area, building area, building
type, floors, clear height, floor load, loading docks, power, water, wastewater connection, gas or
steam, permits, land title, status, owner intent, asking price, condition, retrofit estimate, data
quality, last verified, access tier and notes. All fields are editable in the form, including the ID;
renaming an asset keeps demand links pointing at the renamed record.

`zone` records the Cikarang-corridor sub-zone from the ledger screenshots (KIJ 1–6, UKM); the parent
estate field still reads Cikarang. `btype` records the ledger building-type code (TOB, SFB, SIB,
Kavling, BizPark, SMH, E-Space, COB); the codes are kept as reported and their full expansions are to
be confirmed against the estate master plan.

`owners` carries name, business industry, contact, legal form, beneficial owner, ownership
structure, motive, floor / asking price, time pressure, encumbrances, transaction preference,
commission tolerance, decision authority and KYB. The register joins the owner's industry onto
each asset row under the Industry column. Industry follows the category recorded in the ledger
screenshots, which overrides the earlier name-based mapping; where the screenshot category is blank
the prior mapping is kept, and companies that could not be verified stay blank (`—`) rather than
being guessed. The 18-key bilingual taxonomy covers food & beverage, agriculture & plantation,
pharma & healthcare, textile & apparel, plastic & packaging, metal & machinery,
machinery & automation, electronics & electrical, chemicals, automotive components, wood &
furniture, building materials, logistics & warehousing, trade & distribution, services &
consulting, finance & investment, private individual and other.

Each asset row also carries two bilingual Yes/No statuses. **Location identification** is derived from the resolved road coordinate: Yes when the record has a road-level pin, No when the road is still pending. **Survey** is derived, not typed: it reads the result recorded on the Data validation page and is Yes only when that asset's validation record is set to Surveyed, so a register row can never claim a site visit that the validation page has not recorded. Nothing is editable in the asset record: the field renders as a read-only chip with a "set in Data validation" hint. The register starts from zero — all 188 rows read No, including the rows whose predecessor workbook carried a tick, because a tick in a spreadsheet is not a recorded field visit: those rows are queued like the rest and each one reads Yes only after its validation result is set to Surveyed.

The asset detail drawer embeds a Google Maps frame only when the record's location is
identified: the frame pins that single asset by its stored coordinates, and a link opens the
same query in Google Maps. Records whose road is still pending show no map card at all. No API
key is required.

Below the asset register table, a wide Leaflet map (OpenStreetMap tiles, no API key) plots every
asset whose road was resolved offline once during the build; markers cluster on the map and a popup
opens the asset record. Records without a resolved road are counted as pending and are not pinned,
because parcel coordinates are not in the source register and are not invented. The pending list
needs parcel coordinates from the estate master plan to be located. A header link still opens the
whole estate in Google Maps.

Phone contacts are stored as text. Cikarang / Bekasi fixed lines carry the `021` area code; numbers
already in `08xx` mobile format are kept as mobiles. Multi-number cells, `HO` / `Jababeka` labels
and range suffixes (`-58`) are preserved. One 10-digit entry (`5349268001`) is kept as reported and
still needs owner confirmation.

Commercial fields follow industrial leasing practice: price basis (`Rp/m²/month` for lease,
`Rp/m²` or `Rp total` for sale), service charge (Rp/m²/month), security deposit in months, minimum
lease term, annual escalation, payment schedule, handover condition, fit-out cost (Rp/m²), VAT (PPN)
included, and availability date. These are the parameters buyers and tenants actually compare;
reference ranges observed in Greater Jakarta listings: rent Rp 13,500–81,000 per m² per month,
service charge Rp 1,500–3,000 per m² per month, deposit two to three months, minimum term three years
with 5–10% annual escalation, VAT excluded.

Sorting covers the key metrics: recently verified, rent per m², asking price high to low and low to
high, building area, land area, zone, building type, clear height, connected power, data quality and
availability date.
Asking price is normalised to Rp per m² using building area when the record is quoted as a total, so
one ranking holds across both quoting conventions.

Next to the search box the register carries a manual land-area range (`Land — Min / Max — m²`): both
boxes are optional and independent, either bound alone works, and `×` clears both. The test is
`>= min` and `<= max` against the recorded land area in m², so a 10,000–20,000 filter returns only
rows inside that band; a row whose land area is blank drops out as soon as either bound is set, because
an unknown area cannot be confirmed to fall inside the range. Values are integers as recorded; the box
does not round or guess. Filters compose with search, industry, zone and status.

`plants` holds design capacity as reported by the operator (this collection feeds only the hidden utility view): estate, plant / unit, phase, treatment
stream (WTP, WWTP or solid waste), technology, design capacity with its original unit (`Lps` or `m³/day`),
status. The register stores the reported unit and derives the equivalent once, at 1 Lps = 86.4 m³/day, so
mixed units stay comparable without touching the source figure. Units reported separately from a
declared total are flagged and excluded from the operating total until the reporting basis is confirmed.

`metrics` holds one line per plant, indicator and month (this collection feeds only the hidden utility view): treated flow (m³/day), energy intensity
(kWh/m³), chemical dose (kg/m³), effluent compliance (%), pollutant removal (%), sludge output
(kg DS/m³), reuse rate (%), unit cost (Rp/m³), and solid-waste coverage, material recovery, landfill
diversion and cost per tonne. Loading rate is derived as actual flow ÷ design capacity; the reference
band is 80–90% utilisation, below 70% indicates under-use and above 100% indicates overload. The
readings tab also carries an indicator framework: each indicator lists its stream, unit, public
benchmark range and what it measures. Benchmarks are KPI reference ranges from public WWTP / WTP and
solid-waste practice sources, not JI measured results; plant values are entered only from metered
readings.

Retained utility seed data: 10 treatment units — Cikarang WTP 1+2 740 Lps; Cikarang WWTP 1+2 15,750 m³/day (IFAS)
and an oxidation-ditch line of 12,000 m³/day reported separately; Kendal Phase 1 WTP 2×70 + 2×70 +
2×100 Lps, WWTP 1A 1,000, 1B 4,000 (IFAS/FCR), 1B extension 16,200 (MBBR), new build 16,000 m³/day
under technology review. Design totals: 1,220 Lps water, 36,950 m³/day wastewater operating, 16,000
m³/day in delivery. No solid-waste plant capacity record has been reported yet; the solid-waste
indicators exist in the framework and reading form, with capacity rows to be added when the waste plant
register is supplied.

Seed register: 188 vacant plots from the 1 Dec 2026 tenant workbook (seven *kawasan* sheets: KIJ 1
94 rows, KIJ 2 52, KIJ 3 7, KIJ 5 12, KIJ 6 3, KIJ 7 3, UKM 17), matched to 171 unique owner records
(one owner can hold several plots). Every row is either an empty building (164) or empty land (24);
billing is active on 184 and on hold on 4. Land area totals 862,796 m² and built-up area 306,549 m²;
15 plots are recorded at 0 m² built (kavling / empty plot). Contact phone and asset PIC fields are
scrubbed empty by `scrubState()`; owner and surveyor names are retained, and the source-workbook PIC
name and phone split is kept only in the private master. Building type, zone and industry category were filled from the 11 ledger
screenshots, anchored by block + land area; the reconciliation, anchor exceptions and source-internal
inconsistencies are listed in `enrich_diff_report.md`. Utility connections, commercial terms,
compliance, data quality and verification dates remain blank on purpose and are completed during owner
follow-up.
`demands` starts empty; `plants` keeps the 10 reported treatment units above, and `metrics` carries the
indicator readings for the hidden utility table, filters and KPI aggregations; metered values are
entered only from real readings once supplied.

`deals`, `leads` and `metrics` carry a **Data source** flag, and only `Real` (`Nyata`) is in use: the
three collections ship empty, so nothing on screen is a format sample. Signed agreements, real
respondents and metered readings are entered with `Real`. KPI cards and dashboard aggregates count
every visible record in the register regardless of its source flag; the flag marks provenance, not inclusion.

`deals` service-line taxonomy follows estate-operator charges cross-checked across IEAT
estate tariffs, the Jababeka CODB schedule and shared-utility SEZ sources: permits and
compliance, energy and power, clean water supply, environmental treatment, solid and
hazardous waste, estate management, people, supply chain, and finance and insurance.

## Commercial register

The **Commercial registry** (`?v=commercial`) holds the estate's commercial plots in their own
collection (`STATE.commercial`), so their count, area totals and survey queue never mix with the
188 industrial assets.

- **Source.** The live estate dashboard *Kavling Komersial* layer
  (`GBC_Sales/Kavling_Commercial_Sold_V2_View`, the ArcGIS feature layer behind
  `tmaps.jababeka.com`), read on 24 Nov 2026. The layer's own count is 142 — identical to the
  dashboard tile *Total Kavling Komersial 142* and to the rows sampled on screen. The register is
  the full extract of that layer, not a screen scrape.
- **Field mapping.** `kav_ref` → plot code, `sec_nme` → sector, `str_nme` → street, `str_blk` /
  `str_num` → block and number, `cus_nme` → name on record, `status_kepemilikan` → ownership,
  `hos_typ` → building type, `lnd_are` / `bld_are` → land and building area (exact m², one decimal where the layer
  carries a fraction), polygon
  rings → WGS84 centroid for the map. Every record carries an internal id `JI-CML-26-nnnn`, assigned
  in the layer's object-id order, plus the layer's `objectid` and `globalid` for traceability.
- **Totals.** 142 plots across 12 sectors; land 7,806 m², building 17,865.5 m²; ownership Owner 114,
  GBC 20, Belum BAST 8. Both totals are straight sums of the layer's own values, so the 33 plots
  whose land or building area ends in .5 m² keep their fraction instead of being rounded; the
  register reconciles to the square metre, not to a rounded figure.
- **Values are copied, never cleaned.** Codes, blocks and numbers keep the layer's exact characters,
  including letters that sit inside a number (`38.NGARYA.000.008O`, `8I`, `2I`) and the single-space
  values on the four Hollywood Junction rows. Each such row carries a *Source gap* flag
  (`letter O/I in code`, `letter O/I in number`, `duplicate parcel in source`), so a 0/O or 1/I can be
  checked against the source without guessing. `BAST` is *Berita Acara Serah Terima*, the signed
  handover certificate; *Belum BAST* means it has not been signed yet and the plot is still carried
  by the developer. The term is also defined in the glossary.
- **Rebuild marker.** `COMM_SEED_VERSION` (`2026-12-03.thamrin.r2`) refreshes the source-derived fields of
  `STATE.commercial` once per browser: a copy saved under the older rounded build has its code, sector,
  block, number, street, owner, ownership, building type, both areas, centroid and flags replaced from the
  seed, while price, notes, survey and every other hand-entered field are kept. Survey and validation
  records live in their own collection and are re-applied, not lost.
- **Source gaps kept visible rather than invented.** Four Hollywood Junction rows arrive with no
  code, street, block, building type or area (only number and ownership); 19 rows carry no name on
  record; one code (`55.HOLCEN.GF0.1819`) appears twice because the layer holds the same parcel
  object twice. Each such row is flagged in the *Source gap* column and in the detail drawer. The
  register keeps all 142 rows so the total still reconciles with the dashboard; the duplicates are
  left for the estate's own cleanup rather than silently merged.
- **Template.** The commercial record repeats the industrial 40-field template section for section
  (identity, physical, compliance, commercial, quality), with the identity block filed by sector /
  block / number / plot code instead of zone and owner id. Fields the layer does not carry (floors,
  clearance, power, water, permits, price terms, quality) stay blank until the field check.
- **Scope note.** The dashboard's occupancy pie (Kosong / Booking / Sold / Lost) is computed on a
  different field of another layer; it is not the ownership status carried here, so the two
  numbers are not compared in this view.

### Survey results — 30 Nov and 1 Dec 2026

The commercial register now carries the field team's own answers, entered on the spot and imported
verbatim. The register has a second tab, **Survey results** (`?v=commercial`, tab *survey*), so the
source register and the answers can be read side by side instead of overwriting each other.

- **Source.** `Comercial Land Survey/Survey form.xlsx`, sheet *Data Survey*: 15 columns, 142 rows —
  one row per commercial plot, the same count as the register. The attributed survey photographs are
  embedded in `COMM_PHOTOS`: 624 frames across 128 plots; estate-level shots and duplicate WhatsApp
  copies are not attributed to a record. The workbook was last read on 3 Dec 2026.
- **Row matching.** Rows were grouped by sector and block first: all 26 groups hold exactly the
  same number of rows as register records, so no row can be left over. Inside each group a unique
  block + number pair is locked first, and the remaining rows — the placeholders `000` / `001` /
  `0011` and the duplicated `B19-01` — are assigned by shortest coordinate distance (the form's
  Google Maps pin against the register lat/lon). 14 pairs changed hands under this rule, all of them
  placeholders in A5A, A5B, B2 and B01/B1; every pair sits within 76 m, median 0 m. Re-checked 1 Dec
  2026 against the workbook, row by row.
- **The form's own plot number is kept.** Several register records carry a placeholder number (`000`)
  while the building is painted `01` (D16-01, B18-01, B19-02). The workbook's `Blok` / `No.` is stored
  in `srvPlot` and shown as *form 01* beside the register lot, and in the drawer as *Plot on the field
  form*, so the photograph and the lot can be tied together without editing the ledger id.
- **Answers are copied, never inferred.** `Availability` (Kosong / Sedang Digunakan / Disewakan),
  `Owner Intent`, `Condition`, `Floors`, `Power`, `Water`, `Wastewater`, `Price`, `Service Charge`,
  `Notes`, `PIC` and `Last Verified` are stored as written, in `srv*` fields, and shown in the
  drawer's *Survey findings* card. A blank cell stays blank on screen — a dash means the question
  could not be answered, not a zero and not a "no". 142 of 142 plots were marked visited (`Yes`);
  111 of those state an availability conclusion, and 31 leave availability blank. No planned visit
  remains in the commercial queue.
- **Two derivations only.** `Condition` is mapped onto the existing code (Good → A, Fair → B,
  Poor → C) so it lines up with the register's condition chip, and `Price` free text is also parsed
  into a range (`50jt - 70jt per tahun` → Rp 50,000,000 – 70,000,000 per year) for sorting; the
  original sentence is kept beside it. The one row that quotes a sale and a rent price in the same
  cell (`harga jual : 1,2M, harga sewa : 32/tahun`) is left unparsed on purpose.
- **Service charge is quoted in thousands.** The field holds a template ("rata-rata listrik dan air:
  500-1jt/bulan … IPL: 660/bulan") that mixes electricity, water and the estate's IPL in one
  sentence. The team confirmed the unit on 1 Dec 2026: the IPL figure is thousands of rupiah, so
  29 rows now read `IPL: 660k/bulan` or `IPL: 600k-700k/bulan` while the rest of the sentence stays
  untouched; the survey note above the table spells out `660k = Rp 660,000 a month`. Prices in
  `jt` (juta) are untouched. No row is converted to a single number.
- **Survey flag and queue.** For commercial plots the flag follows the form's own status column:
  `Yes` (142) reads survey = yes. The same import fills the matching Data
  validation record — result *Surveyed*, check date, PIC and the field team's own note — so the
  queue and the dashboard agree: 142 surveyed, 0 scheduled, 188 pending across both registers
  (the pending rows are the industrial assets). Industrial assets keep the stricter rule and are
  untouched.
- **No scheduled rows remain.** The 38 plots that previously carried a planned 2027 visit were
  visited on 3 Dec 2026 (M. H. THAMRIN 36, NIAGA RAYA 2). Their `srvPlan` value is cleared and the
  date shown is the real visit date, 3 Dec 2026.
- **Incomplete visits kept honest.** The `D16 · 000` records could not be fully interviewed
  (nobody was on site, or the address was incomplete). Their 30 Nov 2026 date is kept and the note is
  preserved; availability is left blank rather than guessed, and the record is not claimed as a
  completed conclusion.
- **Photos.** 624 photographs belong to 128 plots and are counted in the *Pics* column, one number
  per plot taken from the attributed folder. Estate-level shots (street, parking, entrance) and
  duplicate WhatsApp `Salinan …` copies are not attributed to a record. The `Blok B19 - No. 01`
  folder, which the workbook number could not match on its own, is attached to `JI-CML-26-0085` — the
  second `No. 001` row — because that row's note says the tenant forbade interior shots, which is
  exactly what its six exterior frames are. Photograph dates and coordinates were taken from the
  on-image GPS Map Camera watermark where present; the WhatsApp copies carry no EXIF, so no date or
  coordinate was invented for them.
- **All 624 photographs, inside the file.** Every frame that belongs to a plot is embedded — a
  480 px long-edge JPEG at quality 72, about 34 KB each — held in the `COMM_PHOTOS` constant as an
  ordered list per plot: the first entry is the cover, the rest follow the folder's filename order.
  The drawer shows the *Cover photograph* card first, then an *All photographs* grid of three
  columns, each frame numbered with its pixel size; clicking the cover or any thumbnail opens a
  full-screen viewer with the frame count (`3 /
  6`), a previous and a next button, and arrow-key support, closed by the ×, Escape, or a click on
  the picture. The grid header repeats the plot's own count with *cover included*, so the number on
  screen always equals the *Photos* line in the drawer's *Survey findings* card. The constant sits
  outside
  `seedData()`, so photographs never enter `localStorage` and cannot push the register towards the
  5 MB quota. The page as a whole is about 21.7 MB, almost all of it these embedded frames. Cover
  choice is visual, not automatic: each
  folder was reviewed frame by frame on 1 Dec 2026 and the façade shot picked for each, never an interior,
  a car park or a street-only frame. EXIF orientation is applied before drawing, so the phone's
  portrait shots stand upright. Frames that are byte-identical across neighbouring plots — the same
  entrance or access-road shot saved into each adjacent folder — are left
  where the folder put them rather than deleted, so *Pics* still equals the folder count. Only these
  480 px derivatives are embedded; the originals stay in `Comercial Land Survey` on the Box backup.
- **Rebuild marker.** `LS_KEY` moved to `ji_platform_public_v20`, so every browser re-seeds once and
  cannot keep an older commercial row set with the earlier photo counts.

### Tabs shared by both registers

Both registries now carry the same three tabs, and each tab reads only its own stock.

| Tab | Industrial registry (`?v=assets`) | Commercial registry (`?v=commercial`) |
| --- | --- | --- |
| Register / Assets | 188 industrial plots | 142 commercial plots |
| Survey results | answers from the industrial validation form, one row per plot | answers from the commercial survey workbook |
| Demand | industrial inquiries only | commercial inquiries only |

- **Survey results on the industrial side.** The tab is built from `STATE.validations` (`seg = ind`),
  not from a second copy of the answers: condition, occupancy, owner intent, floors, asking price and
  photo count are read from the evidence block of each plot's validation record. All 188 rows are
  *Pending* today, so the four KPIs read zero and every answer column is a dash — a dash means the
  visit has not answered, never a zero and never a "no". The tab lists 20 plots per page in block
  order so the list follows the walk plan, and a row opens the validation record itself
  (`Data validation · <asset id>`) instead of the asset drawer. Condition is shown as the letter
  read on site (A–D) with the full wording on hover; availability uses the register's own vocabulary
  (Vacant / Operating / Partially idle / Production stopped) rather than the commercial form's
  Indonesian answers.
- **Demand on the commercial side.** Demand records are one collection (`STATE.demands`) serving
  both registers; each record names its register in a new `seg` field (`ind` / `com`), and records
  written before that field existed fall back to the prefix of the plot they were matched to
  (`JI-CML-…` → commercial). Both tabs render the same nine columns, the same stage filter and the
  same search fields; the stage filter now lives on both, not only on the industrial tab.
- **Links are checked against both stocks.** A demand's *Matched asset* may point at an industrial
  or a commercial plot: the save path checks both collections, and the error text says so. A new
  demand opened from the commercial tab is preset to `seg = com`, so it cannot drift into the
  industrial pipeline.
- **Ready to survey, and the visits that followed.** The estate's vacancy list of 4 Dec 2026 named
  14 tenants that can be surveyed. Ten of them are plots in this register; those ten carry a
  `Ready` chip and the estate's PIC and phone on their validation record (`ready`, `readyOn`), and
  the survey tab and the queue both filter on it (`Ready: All / Ready to survey`). The field team
  photographed seven plots the same afternoon — W 9, W 3-6, J 5 S, BIZ A 18, C 3 A, J 12 D, P 8 B —
  and those are recorded as visits on 4 Dec 2026 with their frames (17 in total, 520 px JPEG).
  The frames are seeded in the file (`IND_PHOTOS_2026_12_04`) and read through `PH.get`, so they
  open on a browser that never uploaded anything, and they carry no delete button.
- **A photograph is proof of a visit, not an answer.** The seven visits leave condition,
  availability, intent, floors and price empty; the survey tab shows a dash and the words
  *photo only, no answers* instead of a number. That is why *Plots with an answer* reads 0 while
  the same card's foot reads *7 visited on site · 6 ready to survey*, and why the tab badge (7)
  and the answer count (0) disagree on purpose: one counts visits, the other counts answers.
- **Finding a plot by its photos.** The survey tab sorts three ways — *Block order* (the walk
  route, default), *Photos, most first*, *Latest visit* — and filters on `Photos: All / With photos
  / Without photos`, so the seven plots someone stood in front of today answer in one click.
- **Ten photographed plots are outside the 188.** C 2 R, C 3 M, C2 A, C2 D-F, A 26, B6 A, U 35 B,
  P 10 G, P 10 H and B2 A have no row in the register, so their 28 frames are not attached to
  anything: putting them on a neighbouring block would file the wrong evidence against the wrong
  plot. They appear under the table as a strip of thumbnails (block, cluster, frame count) that opens
  all their frames in a drawer, and they are listed plot by plot in
  `survey-round-2026-12-04.csv` beside the tree. Shown, never attached.
- **Wiring follows the tab, not the page.** The header *New record* button opens the record type of
  the open tab (asset, commercial plot, or demand with the right `seg`); the global search box writes
  into the filter of the open tab (`assets`, `asurvey`, `demands`, `commercial`, `cdemand`), so a
  search typed on the survey tab no longer lands on the register table behind it.

## Estate regulations

`?v=estate` — menu *Estate management*. A working digest of the **Estate Regulations, English revision,
revised January 2023** (52 pages), kept clause by clause so every line can be checked against the source.

- **Navigation.** Seven part chips (Part I–VII) jump to the section cards; each card lists its clauses as
  an ordered list with the clause letter, the English text, the Indonesian text and the source page.
  In total 82 clauses across seven parts: introduction, general provisions, safety and environment,
  traffic, technical, building coefficients, water / wastewater and solid waste.
- **Important contacts.** Ten rows from Part I.B: Security (021) 2947 1000, Tenant Relations
  (021) 893 4321 / 0800 170 8090, Firefighters (021) 893 4900, Cikarang Listrindo, Bekasi Power, PLN,
  the Jababeka police sector, Bekasi city police, the Marketing Gallery and the billing portal.
- **Service charge lines.** The seven cost lines of Part II.A clause 12 (a–g): estate maintenance charge,
  estate improvement programme, connection / deposit / monthly utilities, clean water, wastewater,
  domestic waste and waste transport, each with what it is charged on.
- **Scope discipline.** Only text found in the 52-page source is shown. Items that circulate verbally —
  18:00 street lighting, rooftop solar, EV charging stations, six-monthly air testing — were searched in
  the full text and are absent, so they are deliberately not written into the page.

## Service revenue

`?v=services` — the monetisation view of the idle stock, not a billing ledger.

**What monetisation means here.** Three levers, and the page says which one it measures:

- **Bill now** — maintenance charge on the vacant register. Already invoiced, no tenant needed, so it
  is the floor of the recovery.
- **Activate** — water, wastewater, waste and rent start when a unit is occupied. This is the upside,
  and it needs a tenant and fit-out.
- **Transact** — sale or lease of the asset itself. This one is a capital event, so it sits in its own
  layer of the same page rather than inside the monthly figure.

The page therefore has two layers, switched at the top and each carrying its own headline
(Rp 1.32 bn a month against Rp 3.45 tn): **Recurring recovery** models the first two levers,
**Sale and lease value** models the third.

**The two blocks are priced on different evidence.** Seven October 2026 bills calibrate the
industrial rate card and the method. The commercial block is priced from a filed tariff — the Rescom
Kota Jababeka IPL schedule (`TARIF IURAN PENGELOLAAN LINGKUNGAN (IPL) - RUKO`), per unit per month,
excluding tax — which covers six clusters and leaves five uncovered. Where the field collections give a range, the higher
end is kept; where a verified collection differs from the printed tariff, the collection is kept as the
rate that is actually charged in that cluster; clusters with no line at all are left blank rather than
proxied. So the industrial block contributes money on two lines (maintenance and
utilities) while the commercial block contributes on one (the service charge), and the page says so
on both tabs.

**Evidence grades.** Each revenue line carries a grade, so a reader can see which numbers are hard:

| Grade | Meaning | Lines |
|---|---|---|
| A | rate and volume both from invoices | maintenance on building area; IPL where the schedule and the collection agree |
| B | rate from a document, volume modelled from the register | maintenance on Kavling land (one invoice, 85% of the base); clean water and wastewater (intensity from seven bills); IPL on clusters carrying only a printed rate |
| C | thin sample | waste hauling (two of the seven bills); IPL where the printed rate and the collection diverge and the collection is kept |
| D | no line at all | shophouses outside the schedule — Hollywood Arcade, Education Park, Sudirman Boulevard — left blank by decision |
| P | planning input, not measured | any line priced by hand in the assumptions card |

**Seven October 2026 bills, read once.** One per industrial type (Kavling, TOB, SFB, SIB, COB, SMH,
Bizpark). They fix the unit rates and the method; no billed amount is stored, and the page shows no
invoice ledger and no sample quantity — only the rates below.

**The 30 m³ floor.** The bills show a meter minimum per connection: a 500 m² plot and a 1,741 m² plot
bill the same 30 m³ of clean water and 25.5 m³ of wastewater. The model therefore charges
`max(30, built m² × intensity)`, and 76 of the 188 plots land on it.

**Rate card**, converted at the Rp 16,000 per US$ printed on the bills:

| Charge item | Unit rate | Charged on | Floor |
|---|---|---|---|
| Maintenance charge | Rp 1,198.4 / m² | billed area, one month | none |
| Clean water | Rp 13,440 / m³ | built floor area | 30 m³ per connection, per month |
| Wastewater treatment | Rp 13,440 / m³ | 85% of the billed water | none |
| Waste hauling | Rp 56,000 / m³ | TOB and Kavling built area only | none |

**The algorithm, per plot**

```
potential = billed m² × maintenance rate
          + max(30, built m² × intensity) × (water rate + 0.85 × wastewater rate)
          + built m² × waste intensity × waste rate
          with the utility terms multiplied by occupancy
```

- Maintenance = billed area × rate, chargeable while the unit stands empty. Kavling is billed on land
  and every other type on building area, as the invoices show.
- Utilities follow built floor area with the meter floor applied; a plot with no building recovers
  maintenance only. Commercial plots are not invoiced for waste, so that line is absent there.
- Occupancy ladder: the maintenance base stays at 100%; the target occupancy applies to the utility
  lines only, so total = base + occupancy × utility. The page never counts money it is already
  collecting as new recovery.

**Scope**

- Industrial: all 188 plots are vacant; billing is active on 184 and on hold on 4. Base Rp 974.0 m a
  month, utilities **Rp 342.7 m** (water 179.3, wastewater 152.4, waste 10.9) → **Rp 1.32 bn a month,
  Rp 15.80 bn a year at full use**, Rp 1.15 bn at the 50% target. Kavling land carries Rp 929.8 m of
  the base (85%) on a single invoice — the first assumption to test against a second Kavling bill.
- Commercial: 40 confirmed vacant (5,691 m², 15 building types), 41 seen in use excluded, 61 with no
  answer listed but not valued. **IPL Rp 16.2 m a month, Rp 194.2 m a year**, from 23 of the 40
  vacant units over 2,666 m² of priced floor; 17 units — Arcade 9, Education Park 7, Sudirman 1 —
  carry no line and are left blank. Across the register, 62 of 142 records carry a service charge
  (Rp 47.11 m a month). Water, wastewater, waste and rent on shophouses carry no rate.
- Portfolio: **Rp 1.33 bn a month priced** — Rp 1.32 bn industrial plus Rp 16.2 m commercial IPL —
  and Rp 1.15 bn at the 50% target on the industrial base alone.

**What the commercial block still needs**: IPL for the five clusters the schedule does not cover
(Hollywood Arcade, Education Park, Sudirman and Thamrin Boulevard, Hollywood Junction, Capitol —
80 of 142 records, 17 of them vacant); commercial utility invoices, because IPL is a flat fee and the
shophouse water and waste lines still borrow the industrial rate with no commercial bill behind them;
and occupancy for the 61 unanswered plots so vacant area is not overstated.

**Assumptions are editable** — water intensity, waste intensity, wastewater index, target occupancy and
the commercial planning rate — kept in this browser only (`ji_rec_assump`), with a reset to the sample
values.

### Second layer — sale and lease value

One screen answers two questions: what the stock fetches if sold, and what a lease pays once the costs
a buyer would carry are in it. Neither register carries a price — every industrial row is `lease` /
`m2mo` with an empty price, every commercial row is `tot` with an empty price — so the value base is
market evidence applied to register areas, cited in the page and in this section.

```
sale value   = land m² × land Rp/m² + built m² × build Rp/m²
gross rent   = built m² × rent Rp/m²/month × 12
net rent     = gross × 0.90 occupancy × 0.92 operating × 35/36 agent fee   (= 0.805 × gross)
net yield    = net rent / sale value
years        = sale value / net rent

lease at a discount d:  net d × full, years ÷ d, rent given up (1 − d) × gross
```

**Default rates and their anchors**

| Item | Industrial | Commercial | Anchor |
|---|---|---|---|
| Land | Rp 3.0 m /m² | Rp 18 m /m² | Bekasi industrial average, Colliers Q1 2025; ruko land around Jababeka |
| Build | Rp 2.8 m /m² | Rp 8 m /m² | Class B warehouse turnkey Rp 2.8–3.5 m; ruko construction |
| Rent | Rp 60 k /m²/month | Rp 45 k /m²/month | Jababeka warehouse Rp 50–70 k; ruko Rp 60–150 m a year per unit |

Two calibrations hold the rates in range: 48 m² of land and 80 m² built at Rp 18 m and Rp 8 m gives
Rp 1.504 bn, against the Artha Niaga ruko listing at Rp 1.5 bn; 541 m² of warehouse at Rp 60 k gives
Rp 389 m a year, against a Rp 380 m listing.

**One table, sell against four lease prices — industrial**

| Case | A year, net | Gross yield | Net yield | Years to value | Given up a year |
|---|---|---|---|---|---|
| Sell at market | Rp 3.45 tn once | — | — | — | — |
| 100% of market rent | Rp 177.68 bn | 6.4% | 5.2% | 19.4 | — |
| 75% | Rp 133.26 bn | 4.8% | 3.9% | 25.9 | Rp 55.18 bn |
| 50% | Rp 88.84 bn | 3.2% | 2.6% | 38.8 | Rp 110.36 bn |
| 25% | Rp 44.42 bn | 1.6% | 1.3% | 77.6 | Rp 165.54 bn |

**Commercial**, same construction on the 40 units now confirmed vacant and 5,691 m² built: sale
Rp 88.74 bn, gross rent Rp 3.07 bn, net Rp 2.47 bn, Rp 2.22 bn a unit. Net yield 2.8% at market rent,
2.1% at 75%, 1.4% at 50%, 0.7% at 25%; years to value 35.9 / 47.8 / 71.7 / 143.5. The unit count moves
with the survey: it was 30 when the layer was first built, and the register now confirms 40.

**Where the value sits.** Land is 75% of industrial value (Rp 2.59 tn against Rp 0.86 tn of buildings)
but only 49% of commercial (Rp 43.21 bn against Rp 45.53 bn). That is the whole story: industrial
value is a land position with sheds on it, commercial value is half building, and both rent yields look
thin against the value a buyer would pay.

**Reading the four prices.** A discount buys occupancy, it does not add revenue. At a quarter of market
rent the industrial stock yields 1.3% net on Rp 3.45 tn — the tenant is being paid to stand on the
land — and the years to value stretch to 77.6. Lease income also accrues to the owner, not to the
service revenue of the estate.

**The sale price is before a 3% transaction fee** and is the value of the stock under management, not
a receivable of the estate: owners are recorded per plot, so a sale of a third-party plot would not
accrue to the estate. The page states both under the table.

Assumptions (land, build, rent per segment) are editable and kept in this browser only
(`ji_tx_assump`), with a reset to the defaults above. The detail — by building type, largest holdings
and the market anchors with links — sits behind a single toggle.

**Two rate questions stay open.** The waste line prints 3.50 under the US¢ column but bills Rp 56,000
per m³ (= US$ 3.50, i.e. 350 US¢); the model uses the billed rate. SIB and SFB are billed a 30 m³
reference water volume while their meters read 21 m³ and 0 m³; the model uses the billed quantity.

Outside the model: PPN and PPh 23 (pass-through taxes, not revenue), the utility cost of supply,
the owner's rental income (the value layer only estimates it at market) and fit-out cost.

## Data validation

The **Data validation** page (`?v=validation`) records the field check of each asset that is not yet
surveyed. It is derived from the register, not a second register:

- **Automatic enrolment.** Every register record gets a validation record on load (`syncValidations`): the 188 industrial assets and the 142 commercial plots, so the page always holds one row per record on the queue it belongs to. New records added through a form are enrolled on the next save. The industrial register starts from zero: on the first load after this build every result is returned to `Pending` (one-time, `resetSurveyOnce`), which also clears the
  three results that the earlier build had carried over from hand-ticked rows. Evidence, photos,
  findings and dates already recorded on this page are kept. Records are never deleted when an asset
  is surveyed, so the visit history stays visible.
- **Schedule and result.** Person in charge, result (`Pending`, `Scheduled`, `Surveyed`,
  `Access blocked`, `Data mismatch`), survey date and findings / discrepancies. `Surveyed` fills the
  verification date when it is empty and, on every save, the register's Survey column is recomputed
  from the stored results (`applySurvey`): Yes only where a record reads `Surveyed`, No everywhere
  else. The column is read-only in the asset record and detail drawer, so the two views can never
  disagree.
- **One date column, three states, both queues.** *Survey date* is never typed into the register.
  On the commercial queue it reads the form: a plot marked Yes shows the real visit date
  (`srvVerified`, falling back to `checkedAt`), a plot marked No shows the attempted visit labelled
  *visited, not completed*, and an unvisited plot shows the planned 2027 window labelled *planned*.
  Saving writes it back (`srvPlan` or `checkedAt`), so the Commercial register and its Survey results
  tab show the same value; the 142 rows read 142 actual, 0 planned, 0 blank. The
  industrial queue uses the same three labels from its own record: *Surveyed* and *Access blocked*
  are real dates, anything else is the plan. All 188 rows start blank, because no industrial visit
  has been recorded yet — the queue reports that instead of inventing a schedule.
- **No completion score.** The old score — `50% evidence coverage + 30% schedule + 20% photo` — is
  gone from both queues. It measured how full the drawer's own form was, not what happened on site:
  with an empty evidence block and no uploads every row sat at exactly 20%, which read as progress
  while nothing had been visited. Four counts replace it: in queue, scheduled, result recorded, and
  visits logged (rows with a real visit date).
- **Photographs (commercial queue).** The *Photos* column is the number of frames actually held
  for that plot in `COMM_PHOTOS`, not a browser upload, so it cannot drift from the photographs the
  drawer shows: 624 frames across 128 plots, 14 plots with none. The fourth KPI reads *Photographs
  624* with the foot *128 plots with photographs*, and the third filter is *With photos / Without
  photos* instead of a completion band.
- **Commercial drawer.** A read-only *Survey findings* block (status, availability, owner intent,
  condition, floors, quoted price, service charge) read straight from the form, the plot's photo
  grid with the full-screen viewer, then four editable queue fields — survey date, person in
  charge, result and notes. There is no evidence sheet and no upload on this queue, because nothing
  about the visit is typed twice.
- **Photos.** Neither queue offers an upload. The commercial queue's *Photos* count and grid come
  from the embedded `COMM_PHOTOS` set (624 frames / 128 plots), and the industrial queue carries no
  photo column because no industrial survey photographs exist. The IndexedDB photo store and its
  720 px JPEG pipeline remain in the file for old records but have no entry point.
- **Two queues, one page.** Segment tabs at the top of the page (`Industrial registry 188` /
  `Commercial registry 142`) switch the queue. Both share the same column order — ID, block / lot,
  owner or sector, zone, land, *Survey date*, person in charge, result, register flag, updated — and
  the same three sorts (survey date earliest / latest, recently updated). The industrial queue greps
  by zone and building type, the commercial one by ownership and plot code, and neither list can show
  a record from the other register.
- **Industrial drawer.** A read-only *Register summary* (owner, estate, block / lot, zone, building
  type and status, land and building area) then the same four editable fields as the commercial
  queue: survey date, person in charge, result, notes. Saving a date, a person or a result writes it
  back, and the register's Survey column is recomputed from the result.
- **Entry points and memory.** Both registers carry a `Data validation` button with the register
  count that opens its own queue, and a record drawer carries the same button for that plot or asset.
  The queue remembers the last segment in `localStorage.ji_dv_seg`, so it reopens where the user left
  off, and `?v=validation&seg=com` deep-links straight to the commercial queue.
- **List controls.** KPIs (in queue, scheduled, result recorded, and photographs on the commercial
  queue or visits logged on the industrial one), then search, the same land-area range as the
  register (`Land — Min / Max — m²`, either bound alone, `×` clears), zone and building type on the
  industrial queue, ownership, result and photos on the commercial one, a dated / not-dated filter on
  the industrial queue, sorting (survey date earliest / latest, recently updated) and 12 rows per
  page.
- **One date format everywhere.** Dates render through `fmtDate` on every queue, table and drawer —
  *30 Nov 2026* — so the validation queue, the Commercial register's Survey results tab and the
  survey drawer all show the same string for the same day. The land figure sits on the row itself,
  so a filtered queue can be checked without opening each record.
- **Storage.** `STATE.validations[]` with one record per register record: `asset_id`, `seg`
  (`ind` or `com`), `plannedDate`, `pic`,
  `outcome`, `checkedAt`, `findings`, `evidence{}`, `photos[]`, `updatedAt`. Local storage key
  `ji_platform_public_v20`. Photo blobs are browser-local and are not part of the exported JSON, which
  carries the metadata only.

## Run locally

Open `index.html` in a browser. Publishing through GitHub Pages serves the same file.

## Documentation map

- `README.md` (this file) — what the console does, the data model, field meanings and operating rules.
- `DEVELOPMENT.md` — code map, the contracts that must hold (language pairs, field schema, completion
  formula, photo pipeline, storage version), the test harness and the release checklist.
- `enrich_diff_report.md` — the evidence trail behind the screenshot enrichment: per-record anchors,
  exceptions and source inconsistencies.

## Publish on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
The site then appears at `https://pljkt.github.io/ji-industrial-platform/`.

## Operating notes

- Export a JSON snapshot before reloading the register seed, before clearing browser storage, and at the end
  of each reporting month.
- Required fields are validated before a write; a record stays unsaved until the missing field is filled.
- Runtime libraries load from jsDelivr at run time: ECharts 5.5.0 (charts), Leaflet 1.9.4 and
  Leaflet.markercluster 1.5.3 (estate map). Google Maps appears only as outbound links and an
  address embed, with no API key. There is no analytics and no other external call.
