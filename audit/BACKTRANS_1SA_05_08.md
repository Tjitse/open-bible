# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — 1 Samuel 5–8 (`1SA 5–8`)

- **Scope:** `json/ot/1SA/ch_05.json` – `ch_08.json` (**4 chapters, 72 prose verses, 1,171 WLC tokens**)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/1SA/brief_1SA.md`, `data/ot/glossary_historical.json`
- **Prior Passes:** `OT_1SA_05_08_fidelity_audit.md` (Pass 2A: 12 edits) & `OT_1SA_05_08_literary_audit.md` (Pass 2B: 58 edits)
- **Stage 1 Blind Scratch File:** `<local-path>` *(reconstructed blindly from `OLV`/`ODV` alone before reading WLC, `OAV`, `exegetical_note`, `brief_1SA.md`, or prior audits)*
- **Pass 3 Surgical Edits Applied:** **2** (`6:5 OLV`, `8:7 OLV`) + `auditor_model` stamp in all 4 JSON files
- **`auditor_model` Stamp (`ch_05.json` – `ch_08.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Verification Gate:** `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` for `c in (5, 6, 7, 8)` → **`0 errors, 0 warnings`** on ALL 4 chapters

---

## 1. Per-Chapter Final Quantitative & Hard-Lock Matrix

| Ch | Vv | Tokens | `is_poetry: false` | `\n` Count | `H3068` (Src/OAV/OLV/ODV) | Foreign `H430` (Lowercase) | K/Q (v/p) | Ratio Range | Curly Balance | ASCII / `[...]` / `ODV shall`/contr. / MD Ital. | `auditor_model` | Gate (`errs/warns`) |
|---:|---:|---:|---:|---:|---|---|---|---|---|---|---|---|
| 5 | 12 | 218 | 12/12 | 0 | **`4/4/4/4`** | `5:7` *our god* (3/3) | **3/3** (vv. 6, 9, 12) | `[1.24, 2.25]` | PASS | `0 / 0 / 0 / 0` | STAMPED | **`0 / 0`** |
| 6 | 21 | 395 | 21/21 | 0 | **`13/13/13/13`** | `6:5` *your gods* (3/3) | **2/2** (vv. 4, 5) | `[1.44, 2.85]` | PASS | `0 / 0 / 0 / 0` | STAMPED | **`0 / 0`** |
| 7 | 17 | 287 | 17/17 | 0 | **`17/17/17/17`** | `7:3` *foreign gods* (3/3) | **1/1** (v. 9) | `[1.19, 2.20]` | PASS | `0 / 0 / 0 / 0` | STAMPED | **`0 / 0`** |
| 8 | 22 | 271 | 22/22 | 0 | **`6/6/6/6`** | `8:8` *other gods* (3/3) | **1/1** (v. 3) | `[1.33, 3.50]` | PASS | `0 / 0 / 0 / 0` | STAMPED | **`0 / 0`** |
| **Total** | **72** | **1,171** | **72/72** | **0** | **`40/40/40/40`** | **4/4 (100%)** | **7/7** | **`[1.19, 3.50]`** | **PASS** | **`0 / 0 / 0 / 0`** | **4/4 OK** | **`0 / 0`** |

*`0` all-caps `LORD` across all 3 tiers of all 4 chapters.*

---

## 2. Pass 3 Surgical Edits Applied (`2` tier replacements across `2` files)

| # | Ref | Tier | Stage 1 Blind Flag | WLC Source Anchor | Before → After | Rationale |
|---:|---|---|---|---|---|---|
| 1 | `6:5` | `OLV` | Dropped possessive `"your"` before `mice` | `וְצַלְמֵי עַכְבְּרֵיכֶם הַמַּשְׁחִיתִם אֶת הָאָרֶץ` | `and images of the mice ravaging the land,` → **`and images of your mice ravaging the land,`** | Restores omitted 2mp suffix `-êkem`, matching `your tumors` and `OAV` while preserving `images` ×2, `render glory`, lowercase `gods`, and non-echoing `ravaging the land`. |
| 2 | `8:7` | `OLV` | Dropped `voice` (`בְּקוֹל`) & redundant `tell you ... say` | `שְׁמַע בְּקוֹל הָעָם לְכֹל אֲשֶׁר יֹאמְרוּ אֵלֶיךָ` | `“Heed what the people tell you in everything they say;` → **`“Heed the people’s voice in everything they tell you;`** | Restores the 4-fold `שָׁמַע בְּקוֹל` *voice* Leitmotif across `8:7, 9, 19, 22`, removes redundancy, and retains clean-room independence plus the emphatic fronted `אֹתְךָ`/`אֹתִי` contrast. |

*(Zero changes to `ch_05.json` text, `ch_07.json` text, `OAV`, `ODV`, `exegetical_note`, or `pericopes`. Only the `auditor_model` stamp was added to `ch_05.json` and `ch_07.json`.)*

---

## 3. Complete Stage 1 Blind Flag Reconciliation (`15` priority items)

| # | Ref | Stage 1 Blind Observation | WLC / Apparatus Reality | Disposition |
|---:|---|---|---|---|
| 1 | `5:4` | `only Dagon’s trunk/torso was left` & `across the threshold` | `רַק דָּגוֹן נִשְׁאַר עָלָיו`; `OAV` keeps `only Dagon [his trunk] remained to him` and `upon the threshold`; note explains metonymy and Swete B `ἡ ῥάχις` | **KEEP** (accurate idiomatic rendering + full note) |
| 2 | `5:10–11` | `1pl` (`to us ... us and our people`) vs. expected Hebrew `1sg` collective | MT `אֵלַי ... לַהֲמִיתֵנִי וְאֶת־עַמִּי`; `OAV` preserves literal `1sg` (`me and my people`), `OLV`/`ODV` idiomatize collective voice to `1pl` (like Swete B `ἡμᾶς`); both notes explicitly document this | **KEEP** (intentional 3-tier calibration) |
| 3 | `6:4` | `2pl` (`all of you and your lords`) vs. possible MT `3pl` `לְכֻלָּם` | MT indeed reads `לְכֻלָּם וּלְסַרְנֵיכֶם`; `OAV` preserves `all of them and upon your lords [rulers]`; `OLV`/`ODV` smooth to 2nd person (like Swete B); note explicitly documents MT shift | **KEEP** (intentional 3-tier calibration) |
| 4 | `6:5` | Dropped possessive `your` before `mice` | MT `עַכְבְּרֵיכֶם` carries 2mp suffix `-kem`; `OAV` has `your mice`, `OLV` dropped `your` | **FIXED** (`6:5 OLV` → `your mice`) |
| 5 | `6:6` | `OLV` `the people` vs. `ODV` `Israel`; `dealt harshly` vs. `made a mockery of` | MT `וַיְשַׁלְּחוּם` (unstated antecedent `them` = Israel/the people); `הִתְעַלֵּל בָּהֶם` (`H5953`, Exod 10:2; Swete B `ἐνέπαιξεν`) spans both senses | **KEEP** (both accurate and complementary) |
| 6 | `6:11` | `OLV` 3-item list vs. `ODV` `box containing` | MT lists `וְאֵת הָאַרְגַּז וְאֵת עַכְבְּרֵי הַזָּהָב וְאֵת צַלְמֵי טְחֹרֵיהֶם`; `OLV` mirrors Pass 2B MT list fidelity, `ODV` clarifies container relation from `6:8`; `טְחֹרֵיהֶם` written without K/Q here | **KEEP** (intentional; preserves `images` lock) |
| 7 | `6:18` | `great meadow` instead of `great stone` | MT literally reads `אָבֵל הַגְּדוֹלָה` (*great meadow*); Pass 2A removed `landmark` bleed from `ODV` (`remains to this day`) | **KEEP** (MT fidelity lock) |
| 8 | `6:19` | Asyndetic `seventy men, fifty thousand men` | Exact MT crux `שִׁבְעִים אִישׁ חֲמִשִּׁים אֶלֶף אִישׁ`; Pass 2A locked without silent deletion | **KEEP** (MT fidelity lock) |
| 9 | `6:20` | `OLV` `To whom shall he go up` vs. `ODV` `to whom can we send the ark` | MT `וְאֶל־מִי יַעֲלֶה מֵעָלֵינוּ` (3ms ambiguous: Yahweh or `ʾărôn` masc.); `OAV` has `it`, `OLV` `he`, `ODV` clarifies `the ark` (Swete B `κιβωτὸς Κυρίου`); note documents all three | **KEEP** (intentional apparatus transparency) |
| 10 | `7:2` | `lamented after` / `longed mournfully for` | Rare Niphal `וַיִּנָּהוּ` (`נָהָה`, `H5091`, BDB *lament/yearn after*); Swete B `ἐπέβλεψεν` noted | **KEEP** (exact lexical match) |
| 11 | `7:14` | `OLV` `reclaimed their territory` antecedent | MT `וְאֶת־גְּבוּלָן` (3fp referring to `הֶעָרִים` *the cities*); closest plural noun in `OLV` is *cities*, and `ODV` clarifies *surrounding countryside* | **KEEP** (accurate Hebrew reference) |
| 12 | `7:17` | `OLV` `Afterward his return was to Ramah` | Mirrors nominal `וּתְשֻׁבָתוֹ` (defective WLC orthography from `תְּשׁוּבָה H8666`) and preserves Pass 2B clean-room break | **KEEP** (faithful, readable literary tone) |
| 13 | `8:3` | *Ketiv/Qere* `bdrkw` / `bidrākāyw` | Primary tiers strictly follow *Qere* (`in his ways`); note cites both *Ketiv* and *Qere* | **KEEP** (K/Q hard lock) |
| 14 | `8:7` | Dropped `voice` (`בְּקוֹל`) & `tell you ... say` redundancy | MT `שְׁמַע בְּקוֹל הָעָם לְכֹל אֲשֶׁר יֹאמְרוּ אֵלֶיךָ` | **FIXED** (`8:7 OLV` → `Heed the people’s voice in everything they tell you;`) |
| 15 | `8:16` | MT `young men` vs. LXX `cattle` | MT `בַּחוּרֵיכֶם הַטּוֹבִים`; Swete B `τὰ βουκόλια ὑμῶν καὶ τὰ ἀγαθὰ` verified verbatim in Pass 2A note | **KEEP** (MT fidelity lock) |

---

## 4. Verification of Pass 2A/2B Hard Locks (100% Preserved)

- **`H3068`:** `40/40/40` (`ch 5`: 4, `ch 6`: 13, `ch 7`: 17, `ch 8`: 6; `0` all-caps `LORD`)
- **Foreign `H430` lowercase:** `5:7` (*our god*), `6:5` (*your gods*), `7:3` (*foreign gods*), `8:8` (*other gods*) — 100% lowercase across all 3 tiers
- **`Ketiv/Qere` (`7/7` vv):** `5:6`, `5:9`, `5:12`, `6:4`, `6:5`, `7:9`, `8:3` — primary tiers match *Qere*, notes cite both *Ketiv* and *Qere*
- **Glossary / Prior-Pass Locks:** `6:5 ODV` (`Make images of your tumors`), `6:11 ODV` (`images of their tumors`), `6:18 ODV` (`remains to this day`), `6:19 OLV` (`he struck down seventy men, fifty thousand men, among the people.`), `7:1 ODV` (`set his son Eleazar apart as holy`), `8:9 OLV` (`custom of the king`), `8:11 OLV` (`custom of the king`), `8:15 OLV` (`grain crops`)
- **Formatting & Hygiene:** `is_poetry: false` (`72/72`), `\n` count (`0`), ASCII quotes (`0`), curly quote balance (`PASS`, `0` errors), single `[...]` in `OLV`/`ODV` (`0`), `ODV` `shall`/contractions (`0`), stray markdown italics/backticks in `exegetical_note` (`0`), word-to-token ratio `[1.19, 3.50]`

---

## 5. Final Sign-Off

**PASS 3 COMPLETE — 1 SAMUEL 5–8 (`ch_05.json` – `ch_08.json`, 72 prose verses) SIGNED OFF FOR PUBLICATION.**
All 4 chapters carry the exact `auditor_model` stamp and pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**.
