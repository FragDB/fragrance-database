# Changelog

All notable changes to the FragDB database will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.23.0] - 2026-12-01

### Changed
- Fragrances: 145,426 → **146,435** (+1,009 added, none removed)
- Brands: 8,583 → **8,678** (+95)
- Perfumers: 3,218 → **3,253** (+35)
- Notes: 2,638 → **2,663** (+25) — `n2720`–`n2744`: 9 notes new at the source (for example Electricity, Detergent, Guava Leaf, Encaustic Wax) and 16 new names of existing source notes (for example Orris Butter, Robusta Coffee, Virginia Tobacco, Brunei Oud)
- Incremental release: the source was crawled for new pages on 2026-12-01 and only the new pages were read. The 145,426 fragrance records carried over from v5.22 are unchanged
- Photos: 644,614 → **646,142**
- Companion parquet refreshed: user reviews 5,066,033 → **5,067,950** (+1,917, all English; the other 22 languages keep their v5.22 row counts); editorial articles 26,139 → **26,236** (+97); news comments 282,443 → **283,583** (+1,140)
- Perfumers: 2 existing perfumers gained a `photo_url`. Perfumers with a photo: 1,444 → **1,480** (2 existing + 34 new). No other column of an existing perfumer changed
- Brands: no brand renamed and no brand pages folded in this release; `brands.csv` still has 14 names carried by more than one id
- No previously published perfume changed brand
- Count columns (`brand_count`, `perfumes_count`, `fragrance_count`) re-counted
- Derived figures re-measured against the v5.23 files: review coverage 67.9% → **67.5%** (most of the new fragrances are recent launches without reviews yet), PID references 128,381 → **128,869** (178 point to perfumes no longer in the catalogue), archived article share 59.1% → **58.9%**, reply rate **5.8%**

### Fixed
- Note translations: 222 `note_name_<lang>` cells in 22 notes were updated from the source pages. 14 notes (206 cells) now carry their own translation instead of the one of a related note that shares its page at the source — for example Cyperus Scariosus (German now Cypriol), Green Pepper, Yellow Cherry, Rooibos Red Tea, Ambertonic™ (IFF). 8 notes (16 cells) follow corrections made at the source — Ube now translated in 9 languages, 6 Turkish and 1 Dutch spelling fixes. No languages added or removed; no note ids or English names changed
- All articles that v5.22 shipped without a publication date (NID 26,622 and above) are now dated

### Known gaps
- 21 of the 28 newest articles (NID 26,719 and above) have `date_unix = 0`: the source adds the date to the article page a few days after publication, and the next news refresh picks it up. 10,757 of 10,778 non-archived articles (99.8%) are dated
- 9 notes new at the source carry the English name in all languages until the source translates them

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.22 and v5.23, so the 10-record previews in `samples/` are byte-identical

## [5.22.0] - 2026-11-19

### Changed
- Fragrances: 144,452 → **145,426** (+974 added, none removed)
- Brands: 8,537 → **8,583** (+46)
- Perfumers: 3,209 → **3,218** (+9)
- Notes: 2,633 → **2,638** (+5) — `n2715` Ambertonic™ (IFF), `n2716` Capim Dourado, `n2717` Endorphinoflor ®, `n2718` Hongyu Tea, `n2719` Wool Scarf
- Incremental release: the source was crawled for new pages on 2026-11-19 and only the new pages were read. The 144,452 fragrance records carried over from v5.21 are unchanged, still as of the full crawl of 2026-11-09
- Photos: 643,197 → **644,614**
- Companion parquet refreshed: user reviews 5,064,371 → **5,066,033** (+1,662, all English; the other 22 languages keep their v5.21 row counts); editorial articles 26,048 → **26,139** (+91); news comments 281,566 → **282,443** (+877)
- Perfumers: 2 existing perfumers gained a `photo_url`. Perfumers with a photo: 1,433 → **1,444** (2 existing + 9 new). No other column of an existing perfumer changed
- Brands: the display name of 6 brands now matches the name on the source's perfume pages, which `fragrances.csv` already carried in its `brand` column — for example `b855` Caswell Massey → **Caswell-Massey**, `b3759` Matiere Premiere → **Matière Première**. Brand ids are unchanged. No brand pages folded in this release; `brands.csv` still has 14 names carried by more than one id
- No previously published perfume changed brand
- Count columns (`brand_count`, `perfumes_count`, `fragrance_count`) re-counted
- Derived figures re-measured against the v5.22 files: review coverage 68.4% → **67.9%** (most of the new fragrances are recent launches without reviews yet), PID references 127,938 → **128,381** (178 point to perfumes no longer in the catalogue), archived article share 59.3% → **59.1%**, reply rate 5.7% → **5.8%**

### Fixed
- Note translations: 1,014 `note_name_<lang>` cells in 88 notes had carried the translation of a related note that shares its page at the source (for example `n14` Chinese Jasmine showed the word for Jasmine, `n77` Amalfi Lemon the word for lemon peel). 49 notes were corrected in 13 to 22 languages each, 39 notes in one language (38 Turkish, 1 Italian). No languages added or removed; no note ids or English names changed
- Another 23 `note_name_<lang>` cells in 6 notes changed as well: `n2014` Coconut Milk in 18 languages (it had shown the translation of Coconut), and one cell each in `n324` Aquatic notes, `n2119` Guaiac Wood and `n2391` Rose de Mai (Turkish), `n2480` Vanilla and `n2564` Woody Notes (Dutch)
- The 16 articles that v5.21 shipped without a publication date (NID 26,542 and above) are now dated

### Known gaps
- 26 of the 29 newest articles (NID 26,622 and above) have `date_unix = 0`: the source adds the date to the article page a few days after publication, and the next news refresh picks it up. 10,655 of 10,681 non-archived articles (99.8%) are dated

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.21 and v5.22, so the 10-record previews in `samples/` are byte-identical

## [5.21.0] - 2026-11-09

### Changed
- Fragrances: 143,855 → **144,452** (+597: 603 added, 6 removed)
- Brands: 8,501 → **8,537** (+36)
- Perfumers: 3,198 → **3,209** (+11)
- Notes: 2,626 → **2,633** (+7)
- Photos: 635,680 → **643,197**
- Full crawl: every page of the source was re-read on 2026-11-09, not only the new ones. The 143,849 fragrance records carried over from v5.20 were all re-captured on that date, so their ratings, votes, notes and accords are as of 2026-11-09 (in v5.20 they were as of 2026-10-08 and 2026-10-19)
- Companion parquet refreshed: user reviews 5,026,322 → **5,064,371** (+38,049, all English; the other 22 languages keep their v5.20 row counts); editorial articles 25,981 → **26,048** (+67); news comments 280,874 → **281,566** (+692)
- Perfumers: 11 existing perfumers gained a `photo_url`. Perfumers with a photo: 1,418 → **1,433** (11 existing + 4 new). No other column of an existing perfumer changed
- Notes: 7 new notes — `n2708` Blowout Accord, `n2709` Bubble Bath, `n2710` Charred Pineapple, `n2711` Grapefruit Flare, `n2712` Pink Paloma Cocktail, `n2713` Roasted Pineapple, `n2714` Solar Flowers. Existing translations updated at the source: `n2224` Madagascar Vanilla in 19 languages (the localized pages now call it Bourbon vanilla), `n2450` Terebinth Tree in 5 languages that previously showed the English name (Czech, Greek, Serbian, Romanian, Turkish), `n132` Black Currant (Turkish), `n2044` Ebony Wood and `n2480` Vanilla (Dutch)
- Count columns (`brand_count`, `perfumes_count`, `fragrance_count`) re-counted
- Derived figures re-measured against the v5.21 files: review coverage 68.3% → **68.4%**, PID references 127,609 → **127,938** (180 point to perfumes no longer in the catalogue), archived article share 59.5% → **59.3%**, reply rate **5.7%** (unchanged)
- Brand identity (the continuity policy of v5.18: when the source renames a brand page or folds one brand page into another, the brand keeps its id and takes the new name and page URL):
  - Renamed at the source: `b7452` Al Fares → **Al Fares by Emper** (27 perfumes); `b5941` Jillian Switzerland → **Jillian** (15); `b7363` Nu Wilds → **NuWilds** (8); `b8072` Stallion 53 → **Stallion 53 by Emper** (3)
  - Folded pages — each of these ids now carries the same name and page URL as the brand it was folded into. Perfumes already published under the old id keep it; group by `id` to keep them apart:
    - `b2228` (121 perfumes, formerly "Le Chameau") alongside `b8490` (3) — Le Chameau by Emper
    - `b6816` (49, formerly "Opal Perfumes") and `b8233` (1, formerly "LAMAR") alongside `b8451` (9) — Opal Perfume
    - `b4433` (1, formerly "Laura Tonatto") alongside `b792` (41) — Tonatto Profumi
    - `b8441` (1, formerly "ATRAILA") alongside `b6050` (27) — Atralia
  - `brands.csv` now has 14 names carried by more than one id (10 in v5.20); Opal Perfume is carried by three
- 33 previously published perfumes moved to another brand because the source moved them: 20 from Khadlaj Perfumes `b4465` → **La Fede** `b6897`; 6 from Lolita Lempicka `b64` → **Lempicka Paris** `b8513` (a brand new in this release); 4 from HANOK `b8232` → **Opal Perfume** `b8451`; 2 from French Avenue `b5698` → **Fragrance World** `b5589`; 1 from Vivace `b7063` → **By Islamov** `b8502`

### Removed
- 6 perfumes whose pages were deleted at the source: PIDs 90751, 120557, 145109, 145311, 146511, 146512

### Fixed
- The 27 articles that v5.20 shipped without a publication date (NID 26,464 and above) are now dated
- The two articles that did not respond during the v5.20 collection (NID 26,404 and 26,462) are now included

### Known gaps
- 16 of the 17 newest articles (NID 26,542 and above) have `date_unix = 0`: the source adds the date to the article page a few days after publication, and the next news refresh picks it up. 10,574 of 10,590 non-archived articles (99.8%) are dated

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.20 and v5.21, so the 10-record previews in `samples/` are byte-identical

## [5.20.0] - 2026-11-01

### Changed
- Fragrances: 142,676 → **143,855** (+1,179 added, none removed)
- Brands: 8,433 → **8,501** (+68)
- Perfumers: 3,171 → **3,198** (+27)
- Notes: 2,618 → **2,626** (+8)
- Photos: 633,541 → **635,680**
- Incremental release: the source was crawled for new pages on 2026-11-01 and the 1,179 new fragrances were added. The 142,676 existing fragrance records are carried over unchanged from v5.19, so their ratings and votes are as of their capture dates (2026-10-08, and 2026-10-19 for the 1,135 added in v5.19)
- Companion parquet refreshed: user reviews 5,024,093 → **5,026,322** (+2,229, all English; the other 22 languages keep their v5.19 row counts); editorial articles 25,875 → **25,981** (+106); news comments 279,843 → **280,874** (+1,031)
- Perfumers: 52 existing perfumers gained a `photo_url`. Portraits are now read from the fragrance pages on every crawl, so a photo added at the source after the perfumer first appeared is picked up. Perfumers with a photo: 1,363 → **1,418** (52 existing + 3 new). No other column of an existing perfumer changed
- Notes: 2 of the 8 new rows are new names the source now shows on existing note pages — `n2707` Schisandra (the page of `n1290` Chinese Magnolia) and `n2702` Cocoa Shell (the page of `n1553` cocoa shell). The old ids keep their names. Three existing translations were updated at the source: `n1229` Balsamic Notes and `n2067` Floral Notes (Turkish), `n1070` Timur (Italian)
- Count columns (`brand_count`, `perfumes_count`, `fragrance_count`) re-counted with the new fragrances
- Derived figures re-measured against the v5.20 files: review coverage 68.9% → **68.3%** (most of the new fragrances are recent launches without reviews), PID references 127,137 → **127,609** (177 point to perfumes no longer in the catalogue), archived article share 59.7% → **59.5%**, reply rate 5.6% → **5.7%**
- Brand identity: no renames or folded brand pages at the source in this release, and no perfume changed brand. `brands.csv` still has 10 names carried by two ids

### Known gaps
- 27 of the 30 newest articles (NID 26,464 and above) have `date_unix = 0`: the source adds the date to the article page a few days after publication, and the next news refresh picks it up. 10,496 of 10,523 non-archived articles (99.7%) are dated
- Two new articles (NID 26,404 and 26,462) did not respond during collection; they will be added with the next news refresh

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.19 and v5.20, so the 10-record previews in `samples/` are byte-identical

## [5.19.0] - 2026-10-19

### Changed
- Fragrances: 141,541 → **142,676** (+1,135 added, none removed)
- Brands: 8,384 → **8,433** (+49)
- Perfumers: 3,154 → **3,171** (+17)
- Notes: 2,615 → **2,618** (+3)
- Photos: 631,816 → **633,541**
- Incremental release: the source was crawled for new pages on 2026-10-19 and the 1,135 new fragrances were added. The 141,541 existing records are carried over unchanged from the 2026-10-08 snapshot (v5.18), so their ratings and votes are as of that date
- Companion parquet refreshed: user reviews 5,022,398 → **5,024,093** (+1,695, all English; the other 22 languages keep their v5.18 row counts); editorial articles 25,780 → **25,875** (+95); news comments 278,905 → **279,843** (+938)
- Derived figures re-measured against the v5.19 files: review coverage 69.4% → **68.9%** (most of the new fragrances are recent launches without reviews), PID references 126,749 → **127,137**, archived article share 60.0% → **59.7%**, reply rate **5.6%** (unchanged)
- Brand identity: no renames or folded brand pages at the source in this release, and no perfume changed brand. `brands.csv` still has 10 names carried by two ids

### Fixed
- The 23 articles that v5.18 shipped without a publication date (NID 26,262 and above) are now dated. In v5.19, 19 of the 23 newest articles (NID 26,363 and above) have `date_unix = 0`; 10,398 of 10,417 non-archived articles (99.8%) are dated

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.18 and v5.19, so the 10-record previews in `samples/` are byte-identical

## [5.18.0] - 2026-10-08

### Changed
- Fragrances: 140,946 → **141,541** (+595: 601 added, 6 removed)
- Brands: 8,359 → **8,384** (+25)
- Perfumers: 3,144 → **3,154** (+10)
- Notes: 2,610 → **2,615** (+5)
- Photos: 625,052 → **631,816**
- Companion parquet refreshed: user reviews 4,988,692 → **5,022,398** (+33,706, all English; the other 22 languages keep their v5.17 row counts); editorial articles 25,709 → **25,780** (+71); news comments 277,446 → **278,905** (+1,459)
- Derived figures re-measured against the v5.18 files: review coverage **69.4%** (unchanged), PID references 126,428 → **126,749**, archived article share 60.1% → **60.0%**, reply rate 5.5% → **5.6%**
- **Brand identity continuity (new policy).** When the source renames a brand page, or folds one brand page into another, the brand keeps its existing id and takes the new name and page URL. Every perfume keeps its `brand_id`, so joins on `brand_id` are unaffected
- Renamed: `b7118` Saleel → **Saleel Parfums** (27 perfumes); `b4760` Aromatic Families → **Aromatic** (14). Spelling only: `b3656` Mesonsol → **MÉSONSOL** (3); `b8130` L'Affair → **L'AFFAIR** (21)
- Folded pages — each of these brands now carries the same name and page URL as a second id. Grouping by brand name or URL merges each pair; group by `id` to keep them apart:
  - `b532` (417 perfumes) alongside `b8330` (15) — Novaya Zarya, The New Dawn. The name is stored in Cyrillic with "(Novaya Zarya – The New Dawn)" in brackets; `b532` previously had "(The New Dawn)" only
  - `b8124` (13, formerly "Dream Brand Collection") alongside `b8293` (17) — Brand Collection
  - `b7999` (3, formerly "Zhiwuzhi") alongside `b8353` (17) — Zhiwuzhi 挚物志
  - `b4599` (1, formerly "Mobius Fragrances 莫比乌斯") alongside `b8259` (11) — L'Atelier Mobius 莫比乌斯
  - `b8043` (1, formerly "Shaikh Saeed Perfumes") alongside `b5121` (29) — Shaikh Mohd Saeed
  - `brands.csv` now has 10 names carried by two ids (5 in v5.17)
- 2 perfumes moved to another brand because the source moved them: PID 115180 (Brucia In Me) Maison Incens `b2089` → **Rocco d'Orazio** `b8322`; PID 141384 (Illuminati Red) Opula Perfumes `b6072` → **Opal Perfumes** `b6816`

### Removed
- 6 perfumes whose pages were deleted at the source: PIDs 122906, 123027, 134700, 138184, 138572, 142797

### Fixed
- The 84 articles that v5.17 shipped without a publication date (NID 25,970–26,219) are now dated. In v5.18, 23 of the 29 newest articles (NID 26,262 and above) have `date_unix = 0`; 10,299 of 10,322 non-archived articles (99.8%) are dated
- `SPEC.md` still quoted May 2026 figures in a few places: the NID range (1..25000, now 1..26290) and the row count behind the comment-ID uniqueness check (4.6M, now 5.0M)

### Unchanged
- Schema: every CSV header and parquet schema is identical between v5.17 and v5.18, so the 10-record previews in `samples/` are byte-identical

## [5.17.0] - 2026-09-30

### Changed
- Fragrances: 140,230 → **140,946** (+716)
- Brands: 8,316 → **8,359** (+43)
- Perfumers: 3,126 → **3,144** (+18)
- Notes: 2,606 → **2,610** (+4)
- Photos: 623,790 → **625,052**
- Companion parquet refreshed: user reviews 4,986,774 → **4,988,692** (+1,918); editorial articles 25,619 → **25,709** (+90); news comments 276,483 → **277,446** (+963)
- Derived figures re-measured against the v5.17 files: review coverage 69.8% → **69.4%**, PID references 125,890 → **126,428**, archived article share 60.3% → **60.1%**
- `SPEC.md` restated from the v5.17 files where it still carried its May 2026 snapshot: language table, perfume coverage, category table, date coverage by NID range, sizes and ranges

### Fixed
- `SPEC.md` said every non-archived article has a publication date. In v5.17, 84 of the 250 newest articles (NID 25,970 and above) have `date_unix = 0`; the specification now states this
- `SPEC.md` reported 0 orphans for `comments.pid` and `news.related_pids`; it now gives the measured counts (48 reviews on 10 perfumes, 175 references) that the README already showed

### Unchanged
- Schema: no column moved between v5.16 and v5.17, so the 10-record previews in `samples/` are byte-identical

## [5.16.0] - 2026-09-19

### Added
- **Data API** — per-record HTTP access to the same catalogue, priced per record. Endpoints, detail levels and limits are described in the README.

### Changed
- Fragrances: 139,501 → **140,230** (+729)
- Brands: 8,272 → **8,316** (+44)
- Perfumers: 3,116 → **3,126** (+10)
- Notes: 2,596 → **2,606** (+10)
- Photos: 622,513 → **623,790**
- **Companion parquet refreshed for the first time since June.** User reviews 4,643,851 → **4,986,774** (+342,923); editorial articles 24,440 → **25,619** (+1,179); news comments 263,798 → **276,483** (+12,685)
- Derived figures re-measured against the new parquet: review coverage 66.9% → **69.8%**, English share 1.69M → **1.88M**, PID references 119,662 → **125,890**, archived article share 63.1% → **60.3%**, reply rate 4.9% → **5.5%**
- NID range restated as 1 — 26,129 with 510 ids absent from the source. The previous wording called them "truly deleted"; absence from our file is all that can be verified

### Unchanged
- Schema: no column moved between v5.15 and v5.16, so the 10-record previews in `samples/` are byte-identical

## [5.15.0] - 2026-09-10

### Changed
- Fragrances: 137,789 → **139,501** (+1,712) — full source recrawl
- Brands: 8,247 → **8,272** (+25)
- Perfumers: 3,110 → **3,116** (+6)
- Notes: 2,592 → **2,596** rows in `notes.csv` (+7 new, 3 retired). This is now the published
  notes figure; v5.14 listed 2,586 unique note names from an earlier snapshot.
- Photos: 615,066 → **622,513**
- README figures restated from the release files: the records badge and the full-database
  totals had stayed at v5.10.

### Removed
- Note IDs `n473`, `n653`, `n813` — case duplicates the source merged into `n2661`, `n2646`,
  `n2660`. No fragrance references the retired IDs.

### Unchanged
- Reviews, news and news comments (parquet) — the same files as v5.14.
- Sample files: the schema is identical to v5.14, so the 10-record previews in `samples/`
  were not rebuilt.

## [5.14.0] - 2026-09-01

### Changed
- Fragrances: 137,147 → **137,789** (+642)
- Brands: 8,210 → **8,247** (+37)
- Perfumers: 3,102 → **3,110** (+8)
- Unique note names: **2,586** (unchanged — the notes reference only moves on a full crawl)
- Photos: 613,933 → **615,066**

### Unchanged
- Sample files: the schema is identical to v5.13, so the 10-record previews in `samples/`
  were not rebuilt. A sample shows structure, not freshness.

## [5.13.0] - 2026-08-20

### Changed
- Data update from an incremental delta (parser run 260819)
- Fragrances: 136,682 → **137,147** (+465)
- Brands: 8,175 → **8,210** (+35)
- Perfumers: 3,090 → **3,102** (+12)
- Notes: 2,586 → **2,588** (+2)
- Clean delta: 0 canonical-URL changes, 0 records removed (the 9 Aug full recrawl had 59 URL moves)
- New note `Kiwano` arrived with all 22 translations in the same cycle
- Free sample refreshed: 10-record CSV samples in `samples/` rebuilt from v5.13 data

### Unchanged
- CSV + Parquet schema (column counts 30/54/42/55/27/25 identical)
- Accords: 92 · Languages: 23
- Field coverage flat across all 30 columns (max movement 0.22 pp)

## [5.12.0] - 2026-08-11

### Changed
- Data update from a full source recrawl (parser run 260809)
- Fragrances: 135,308 → **136,682** (+1,374)
- Brands: 8,093 → **8,175** (+82)
- Perfumers: 3,057 → **3,090** (+33)
- Notes: 2,573 → **2,586** (+13)
- Covers two upstream releases (v5.11, v5.12) — the previous public snapshot was v5.10
- 784 records restored: a resume-scan defect had marked them done since May, so they carried a three-month drift in votes, ratings and note pyramids
- Free sample refreshed: 10-record CSV samples in `samples/` rebuilt from v5.12 data

### Unchanged
- CSV + Parquet schema (column counts 30/54/42/55/27/25 identical)
- Accords: 92 · Languages: 23

## [5.9.0] - 2026-07-10

### Changed
- Data update from v5.8 source (parser run 260710)
- Fragrances: 134,022 → **134,577** (+555)
- Brands: 8,000 → **8,036** (+36) — **154 brand names canonicalized** (restored `Fragrance(s)` suffix; IDs stable)
- Perfumers: 3,035 → **3,046** (+11)
- Notes: 2,562 → **2,567** (+5)
- URL hygiene: pyramid anchors single-domain (`www.`), photo cache-busters stripped
- Free sample refreshed: 10-record CSV samples in `samples/` rebuilt from v5.9 data

## [5.8.0] - 2026-07-02

### Changed
- Data update from v5.7 source (parser run 260701)
- Fragrances: 133,392 → **134,022** (+630)
- Brands: 7,953 → **8,000** (+47)
- Perfumers: 3,020 → **3,035** (+15)
- Notes: 2,559 → **2,562** (+3)

### Unchanged
- CSV + Parquet schema
- `samples/` CSV files (10-record samples; schema identical)

## [5.7.0] - 2026-06-26

### Changed
- Data update from v5.6 source (parser run 260619)
- Fragrances: 132,858 → **133,392** (+534)
- Brands: 7,927 → **7,953** (+26)
- Perfumers: 3,005 → **3,020** (+15)
- Notes: 2,550 → **2,559** (+9)
- Total records: 146,432 → **146,924** (+492)

### Unchanged
- CSV/Parquet schema (same column structure as v5.6)
- `samples/` files (10-record samples remain from v5.5; schema/structure unchanged)

### Known limitations (unchanged from v5.6)
- Perfumers transliteration coverage: `perfumer_name_ru` 62%, 8 other scripts 36% — parser skips tier-2/3 perfumers (<5 fragrances)
- Brands `country` / `main_activity` coverage: 93% / 90% — upstream data gap

## [5.6.0] - 2026-06-10

### Changed
- Data update from v5.5 source (parser run 260609)
- Fragrances: 132,124 → **132,858** (+734)
- Brands: 7,881 → **7,927** (+46)
- Perfumers: 2,988 → **3,005** (+17)
- Notes: 2,533 → **2,550** (+17)
- Total records: 145,612 → **146,432** (+820)

### Improved
- **Notes multilingual 100% coverage** (was 99.8%) — 6 previously incomplete notes (Cider Apple, Ghaf tree, Barnyard, Black Lemon, Dark cane sugar, Orange Jasmine) now have all 22 language translations
- **Photo URL stability** — source cache-buster query params (`?t=<unix_ts>`) stripped from `main_photo`. Diff between releases no longer shows phantom changes on 2,921 URLs where files are byte-identical.

### Unchanged
- CSV/Parquet schema (same column structure as v5.5)
- `samples/` files (10-record samples remain from v5.5 — schema and structure unchanged)

### Known limitations (unchanged from v5.5)
- Perfumers transliteration coverage: `perfumer_name_ru` 62%, 8 other scripts 36% — parser skips tier-2/3 perfumers (<5 fragrances)
- Brands `country` / `main_activity` coverage: 93% / 90% — upstream data gap

## [5.5.0] - 2026-06-01

### Changed
- Data update from v5.4 source (parser run 260601)
- Fragrances: 130,949 → **132,124** (+1,175)
- Brands: 7,815 → **7,881** (+66)
- Perfumers: 2,968 → **2,988** (+20)
- Notes: 2,522 → **2,533** (+11)
- Year max in dataset: 2026 → **2027** (advance-stamped fragrances)
- Gender distribution refreshed
- License badge updated to reflect CC-BY-NC-4.0 (was MIT in display, actual license was CC-BY-NC-4.0)

### Unchanged
- Schema: column counts identical to v5.4 (30/54/42/55/27/25) — existing scripts work without modification
- Companion parquets: `comments.parquet` (4.6M), `news.parquet` (24.4K), `news_comments.parquet` (264K) — content unchanged since 2026-05-05
- Accords: still 92
- Multilingual: still 23 languages, same 22 translation columns
- Sample 10 F PIDs identical to v5.4 release (Angel, Tobacco Vanille, Eros, Baccarat Rouge 540, Terre d'Hermès, By the Fireplace, Le Male, 1 Million, Euphoria, CK One)

### Database Statistics
- **Total Records**: 145,612 (across 6 CSV files)
- **Fragrances**: 132,124 in `fragrances.csv` (+1,175)
- **Brands**: 7,881 in `brands.csv` (+66)
- **Perfumers**: 2,988 in `perfumers.csv` (+20)
- **Notes**: 2,533 in `notes.csv` (+11)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv`
- **Languages**: 23

---

## [5.4.0] - 2026-05-19

### Changed
- Database updated with latest fragrance data
- **perfumers.csv: 42 columns** (was 39) — added 3 new transliteration languages

### Added
- **Perfumer name transliterations**: he, el, mn (Hebrew, Greek, Mongolian)
- Total perfumer transliteration languages: 9 (ru, uk, ja, zh, ko, ar, he, el, mn)

### Database Statistics
- **Total Records**: 144,280 (across 6 files)
- **Fragrances**: 130,949 in `fragrances.csv` (+863)
- **Brands**: 7,815 in `brands.csv` (+39)
- **Perfumers**: 2,968 in `perfumers.csv` (+8)
- **Notes**: 2,522 in `notes.csv` (+5)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv`
- **Languages**: 23

### Companion Parquet Datasets (unchanged)
- `comments.parquet` — 4,643,851 user reviews × 23 languages
- `news.parquet` — 24,440 editorial articles
- `news_comments.parquet` — 263,798 threaded news comments

---

## [5.3.1] - 2026-05-11

### Added
- **Companion Parquet datasets** mentioned in README/DATA_DICTIONARY:
  - `comments.parquet` — 4.6M user reviews in 23 languages
  - `news.parquet` — 24,440 editorial articles
  - `news_comments.parquet` — 263,798 threaded news comments
- **Parquet samples** in `samples/` (25 / 20 / 20 records)
- `SPEC.md` — Apache Parquet schema documentation
- Note: parquet datasets ship in all paid tiers except $200 Core

### Changed
- No CSV data changes (v5.3 data is identical)

---

## [5.3.0] - 2026-05-10

### Changed
- Database updated with latest fragrance data
- All translations now 100% complete (no missing values)

### Database Statistics
- **Total Records**: 143,465 (across 6 files)
- **Fragrances**: 130,086 in `fragrances.csv` (+489)
- **Brands**: 7,776 in `brands.csv` (+37)
- **Perfumers**: 2,960 in `perfumers.csv` (+18)
- **Notes**: 2,517 in `notes.csv` (+2)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv`
- **Languages**: 23

---

## [5.2.0] - 2026-05-01

### Changed
- Database updated with latest fragrance data
- **perfumers.csv: 39 columns** (was 36) — added 3 new transliteration languages

### Added
- **Perfumer name transliterations**: zh, ko, ar (Chinese, Korean, Arabic)
- Total perfumer transliteration languages: 6 (ru, uk, ja, zh, ko, ar)

### Database Statistics
- **Total Records**: 142,927 (across 6 files)
- **Fragrances**: 129,597 in `fragrances.csv` (+1,351)
- **Brands**: 7,739 in `brands.csv` (+78)
- **Perfumers**: 2,942 in `perfumers.csv` (+22)
- **Notes**: 2,515 in `notes.csv` (+5)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv`
- **Languages**: 23

---

## [5.1.0] - 2026-04-19

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 141,463 (across 6 files)
- **Fragrances**: 128,246 in `fragrances.csv` (+667)
- **Brands**: 7,661 in `brands.csv` (+52)
- **Perfumers**: 2,920 in `perfumers.csv` (+15)
- **Notes**: 2,510 in `notes.csv` (+2)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv`
- **Languages**: 23

---

## [5.0.0] - 2026-04-14

### Breaking Changes
- **New file: `translations.csv`** — vocabulary for gender values and voting labels in 23 languages (34 entries)
- **`gender` field** now contains translation IDs (`gender_for_women`) instead of text (`for women`)
- **All voting fields** (`appreciation`, `longevity`, `sillage`, `season`, `time_of_day`, `gender_votes`, `price_value`) now use translation IDs (`like_love:15500:59` instead of `love:15500:59`)
- **`notes_pyramid` format** simplified to `note_id,opacity,weight` (was `name,note_id,img_url,opacity,weight`). Name and icon via notes.csv JOIN.

### Added
- **22 language translations** for note names, note groups, accord names, brand countries, brand activities, perfumer statuses
- **Perfumer name transliterations** for Russian, Ukrainian, Japanese
- **2,508 notes** — each name variant (Rose, Damask Rose) gets its own ID with translations (was ~1,834 by URL)
- **Translation ID system** — readable prefixes: `like_`, `longevity_`, `sillage_`, `season_`, `price_`, `gvotes_`, `gender_`

### Changed
- `notes.csv`: 55 columns (was 11), 2,508 rows (was ~1,834)
- `brands.csv`: 54 columns (was 10) — added `country_{lang}`, `main_activity_{lang}`
- `perfumers.csv`: 36 columns (was 11) — added `status_{lang}`, `perfumer_name_ru/uk/ja`
- `accords.csv`: 27 columns (was 5) — added `name_{lang}`
- `notes.csv` `main_icon` now shows icon from perfume pyramid (was from note page)
- `fragrances.csv` reduced from 336 MB to 284 MB (-15%) due to compact pyramid format

### Database Statistics
- **Total Records**: 140,727 (across 6 files)
- **Fragrances**: 127,579 in `fragrances.csv` (+721)
- **Brands**: 7,609 in `brands.csv` (+36)
- **Perfumers**: 2,905 in `perfumers.csv` (+12)
- **Notes**: 2,508 in `notes.csv` (+674)
- **Accords**: 92 in `accords.csv`
- **Translations**: 34 in `translations.csv` (NEW)
- **Languages**: 23 (EN + 22)

---

## [4.7.0] - 2026-04-03

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 139,910 (across 5 files)
- **Fragrances**: 126,858 in `fragrances.csv` (+1,160)
- **Brands**: 7,573 in `brands.csv` (+73)
- **Perfumers**: 2,893 in `perfumers.csv` (+12)
- **Notes**: 2,494 in `notes.csv` (+668)
- **Accords**: 92 in `accords.csv`
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [4.6.0] - 2026-03-20

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 137,997 (across 5 files)
- **Fragrances**: 125,698 in `fragrances.csv` (+969)
- **Brands**: 7,500 in `brands.csv` (+34)
- **Perfumers**: 2,881 in `perfumers.csv` (+12)
- **Notes**: 1,826 in `notes.csv` (-653)
- **Accords**: 92 in `accords.csv`
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [4.5.0] - 2026-03-11

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 137,635 (across 5 files)
- **Fragrances**: 124,729 in `fragrances.csv` (+564)
- **Brands**: 7,466 in `brands.csv` (+33)
- **Perfumers**: 2,869 in `perfumers.csv` (+10)
- **Notes**: 2,479 in `notes.csv` (+9)
- **Accords**: 92 in `accords.csv`
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [4.4.0] - 2026-03-03

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 136,919 (across 5 files)
- **Fragrances**: 124,165 in `fragrances.csv` (+713)
- **Brands**: 7,433 in `brands.csv` (+52)
- **Perfumers**: 2,859 in `perfumers.csv` (+15)
- **Notes**: 2,470 in `notes.csv` (+8)
- **Accords**: 92 in `accords.csv`
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [4.3.0] - 2026-02-23

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 136,231 (across 5 files)
- **Fragrances**: 123,452 in `fragrances.csv` (+1,085)
- **Brands**: 7,381 in `brands.csv` (+37)
- **Perfumers**: 2,844 in `perfumers.csv` (+19)
- **Notes**: 2,462 in `notes.csv` (+3)
- **Accords**: 92 in `accords.csv`
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [4.2.0] - 2026-02-12

### Changed
- Database updated with latest fragrance data

### Database Statistics
- **Total Records**: 135,087 (across 5 files)
- **Fragrances**: 122,367 in `fragrances.csv` (+828)
- **Brands**: 7,344 in `brands.csv` (+28)
- **Perfumers**: 2,825 in `perfumers.csv` (-3)
- **Notes**: 2,459 in `notes.csv` (+6)
- **Accords**: 92 in `accords.csv`
- **User Photos**: 358,181
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [3.1.0] - 2026-02-05

### Added
- **New field: `video_url`** — YouTube video URLs related to the fragrance (semicolon-separated)

### Removed
- **Field: `ownership`** — Ownership status votes (have_it/had_it/want_it) - data no longer available

### Database Statistics
- **Total Records**: 134,228 (across 5 files)
- **Fragrances**: 121,539 in `fragrances.csv` (+668)
- **Brands**: 7,316 in `brands.csv` (+20)
- **Perfumers**: 2,828 in `perfumers.csv` (+13)
- **Notes**: 2,453 in `notes.csv` (+5)
- **Accords**: 92 in `accords.csv`
- **Fragrances with videos**: 1,591
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

---

## [3.0.0] - 2026-01-26

### Breaking Changes
- **Voting field format changed**: All voting fields now use `category:votes:percent` format instead of just percentages or counts
- **`accords` field format changed**: Now contains `accord_id:percent` pairs, use accords.csv for names and colors
- **`notes_pyramid` field format changed**: Now includes `opacity` and `weight` attributes for each note
- **`reminds_of` field format changed**: Now contains `pid:likes:dislikes` instead of just PIDs
- **Database structure**: Now consists of 5 CSV files instead of 3

### Added
- **New file: `notes.csv`** with 11 fields per note (2,448 records)
  - `id`, `name`, `url`, `latin_name`, `other_names` (Identity)
  - `group`, `odor_profile` (Description)
  - `main_icon`, `alt_icons`, `background`, `fragrance_count` (Media)
- **New file: `accords.csv`** with 5 fields per accord (92 records)
  - `id`, `name` (Identity)
  - `bar_color`, `font_color`, `fragrance_count` (Style)
- **New field: `reviews_count`** — Total number of user reviews per fragrance
- **New field: `pros_cons`** — What People Say (pros and cons with user voting)

### Changed
- All voting fields now include absolute vote counts AND percentages:
  - `appreciation`: `love:12:13.19;like:48:52.75;...`
  - `price_value`: `way_overpriced:0:0;overpriced:2:29;...`
  - `ownership`: `have_it:68:22;had_it:102:33;want_it:137:45`
  - `gender_votes`: `female:5:63;more_female:1:13;unisex:2:25;...`
  - `longevity`: `very_weak:4:18;weak:4:18;moderate:8:36;...`
  - `sillage`: `intimate:5:19;moderate:11:42;strong:5:19;...`
  - `season`: `winter:8:18;spring:15:33;summer:30:67;fall:12:27`
  - `time_of_day`: `day:45:100;night:5:11`
- `notes_pyramid` now includes note ID, opacity (0-1), and weight (visual size)
- `accords` now references accords.csv via ID instead of inline colors

### Database Statistics
- **Total Records**: 133,522 (across 5 files)
- **Fragrances**: 120,871 in `fragrances.csv` (+1,871)
- **Brands**: 7,296 in `brands.csv` (+91)
- **Perfumers**: 2,815 in `perfumers.csv` (+110)
- **Notes**: 2,448 in `notes.csv` (NEW, 11 fields)
- **Accords**: 92 in `accords.csv` (NEW)
- **Total Data Fields**: 67 (30 + 10 + 11 + 11 + 5)

### Migration Guide
See [docs/VERSION_3.0_RELEASE.md](docs/VERSION_3.0_RELEASE.md) for detailed migration instructions.

---

## [2.0.0] - 2026-01-14

### Breaking Changes
- **`brand` field format changed**: Now contains `brand_name;brand_id` instead of `brand_name;brand_url;brand_logo_url`
- **`perfumers` field format changed**: Now contains `name;id;name;id;...` pairs instead of `name,url,photo;...`
- **Database structure**: Now consists of 3 CSV files instead of 1

### Added
- **New file: `brands.csv`** with 10 fields per brand (~7,200 records)
  - `id`, `name`, `url`, `logo_url` (Identity)
  - `country`, `main_activity`, `website`, `parent_company` (Business)
  - `description`, `brand_count` (Description)
- **New file: `perfumers.csv`** with 11 fields per perfumer (~2,700 records)
  - `id`, `name`, `url`, `photo_url` (Identity)
  - `status`, `company`, `also_worked`, `education`, `web` (Career)
  - `perfumes_count`, `biography` (Description)
- **Relational structure**: Link fragrances to brand/perfumer profiles via unique IDs

### Database Statistics
- **Total Records**: 129,000+ (across 3 files)
- **Fragrances**: 119,000+ in `fragrances.csv`
- **Brands**: 7,200+ in `brands.csv`
- **Perfumers**: 2,700+ in `perfumers.csv`
- **Total Data Fields**: 49 (28 + 10 + 11)

### Migration Guide
See [docs/VERSION_2.0_RELEASE.md](docs/VERSION_2.0_RELEASE.md) for detailed migration instructions and code examples.

---

## [1.0.0] - 2026-01-07

### Database Statistics
- **Total Fragrances**: 119,000+
- **Unique Brands**: 7,200+
- **Unique Notes**: 2,400+
- **Unique Accords**: 92
- **Data Fields**: 28

### Initial Release
- Complete fragrance database with 119,000+ entries
- 28 data fields per fragrance
- Pipe-delimited CSV format
- UTF-8 encoding

### Data Coverage
- Fragrances from 1900 to 2026
- Designer, niche, and celebrity fragrances
- Community ratings and votes
- Notes pyramid (top/middle/base)
- Accords with percentages
- Longevity and sillage data
- Seasonal recommendations

## Update Schedule

### Annual Subscription
- Updates released up to 3 times per month
- New fragrances added as they launch
- Existing data refreshed with latest community votes
- Email notification sent with each update

### One-Time Purchase
- Snapshot of database at time of purchase
- No automatic updates included
- Upgrade to subscription available

## Version Naming

- **Major** (X.0.0): Significant structural changes or new fields
- **Minor** (1.X.0): New fragrances added, data updates
- **Patch** (1.0.X): Data corrections, bug fixes

## Previous Versions

This is the initial public release. Previous versions were internal only.
