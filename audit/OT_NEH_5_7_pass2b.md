# Pass 2B Literary Polish, Register & Clean-Room Audit — Nehemiah (`NEH`) 5–7

- **Scope:** `NEH` chapters `5`, `6`, `7` (`110` prose verses, `1,259` WLC/OSHB tokens; `ch_05`: `19` vv / `328` tokens, `ch_06`: `19` vv / `305` tokens, `ch_07`: `72` vv / `626` tokens)
- **Status:** **PASS** — `50` targeted surgical edits applied (`ch_05`: `14` vv, `ch_06`: `18` vv, `ch_07`: `18` vv); `auditor_model` left unstamped (`""`) for Pass 3.
- **Files Modified:**
  - `json/ot/NEH/ch_05.json`
  - `json/ot/NEH/ch_06.json`
  - `json/ot/NEH/ch_07.json`

## 1. Automated Verification & Pass 2A Lock Preservation

| Gate | `NEH 5` | `NEH 6` | `NEH 7` | Status |
|---|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | `""` | **PASS** (unstamped) |
| Poetry / `\n` (`is_poetry: false`) | `0` / `0` | `0` / `0` | `0` / `0` | **PASS** (`110/110` prose) |
| `H3068` (`YHWH` / `Yahweh`) | `1` (`5:13`) | `0` | `0` | **PASS** (`0` `LORD`) |
| `H430` / `H136` | `4` / `0` | `4` / `0` | `2` / `0` | **PASS** |
| `behold` / `shall` / archaisms (`OLV`/`ODV`) | `0` | `0` | `0` | **PASS** (`5:5` `behold` removed!) |
| Contractions / single `[...]` (`OLV`/`ODV`) | `0` | `0` | `0` | **PASS** |
| Curly quotes balanced (`OAV`/`OLV`/`ODV`) | `9/9` ea. | `7/7` ea. | `1/1` ea. | **PASS** (`0` ASCII quotes) |
| Stray `*`/`_`, doubled words, meta-language | `0` | `0` | `0` | **PASS** |
| Qumran / DSS citations | `0` | `0` | `0` | **PASS** |
| Short-verse word ratios (`7:25`, `7:56`) | — | — | `1.25–2.25` | **PASS** (within `[0.85, 4.20]`) |

**Verified Pass 2A Content Locks (all intact):**
- `4/4` Masoretic *Ketiv/Qere* pairs follow *Qere* with both cited (`5:7` `נשאים`/`נֹשִׁים`, `5:9`, `7:3`, `7:52`).
- `5:13`: `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`), *fold of my garment* (`OAV`/`OLV`) / *fold of my robe* (`ODV`, tightened from plural *folds*).
- `6:16`: `OLV` preserves *in their own eyes*.
- `7:2`: *fortress* (`OAV`/`OLV`) / *citadel* (`ODV`).
- `7:26–27, 68`: genuine `LXX-B` blank notes intact; `7:68–72` one-verse MT-vs-EV/Swete shift notes intact; `7:48` factual note intact; `7:65, 69` *governor [Tirshatha]* intact.

## 2. Summary of Surgical Pass 2B Edits (`50` Replacements)

### Chapter 5 (`14` verse edits — `5:1–5, 7–8, 10, 13, 15–19`)
- **Archaism removal:** **`5:5` `OLV`** — replaced prohibited `yet behold, we are forcing` with `yet now we are forcing` (and tightened `reduced to bondage`; refined `ODV` to preserve `כֹבְשִׁים` rather than softening to *place*).
- **Clean-room freshness (`OLV`):** Eliminated close/verbatim commercial translation echoes in **`5:3, 4, 7, 10, 13, 16, 17, 18, 19`**, re-anchoring directly in the Hebrew (`עֹרְבִים` *pledging*, `לְמִדַּת הַמֶּלֶךְ` *king’s tribute*, `יִמָּלֵךְ לִבִּי` *deliberating within myself*, `כֶּסֶף` *silver*, `נְעָרַי` *retainers*, `הֶחֱזַקְתִּי` *applied myself steadfastly*, `לְטוֹבָה` *Remember me for good*).
- **Clarity & lexical consistency (`ODV`):** Refined `5:1` (*loud outcry*), `5:2` (removed awkward *large families with our sons and daughters*), `5:7` (*fellow Israelites* → *fellow Jews*, matching `5:1, 8`), `5:8` (removed invented posture *sat in silence* → *kept silent* and tightened *forcing us to buy them back again*), `5:13` (plural *folds* → singular *fold of my robe* to match `חָצְנִי`).
- **Naturalness (`OLV`):** `5:15` *out of the fear of God* → *out of fear of God*.

### Chapter 6 (`18` verse edits — `6:1, 3–19`)
- **Clean-room freshness (`OLV`):** Systematically cleared verbatim and near-verbatim commercial translation echoes across Nehemiah’s dialogue, Sanballat’s open letter, Shemaiah’s false prophecy, and the wall completion (**`6:1, 3, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14, 15, 16, 19`**), preserving exact Hebrew idioms (`כַּדָּבָר הַזֶּה` chiasmus in `6:4`, *open letter* in `6:5`, `הֹוֶה` *becoming their king* in `6:6`, `מִלִּבְּךָ` *out of your own heart* in `6:8`, `יִרְפּוּ יְדֵיהֶם` *grow slack* and sudden arrow-prayer without supplied *O God* in `6:9`, *in their own eyes* in `6:16`, ongoing participles in `6:17, 19`).
- **Register separation (`OLV` vs. `ODV`):** Polished `6:7` (`ODV` *let us talk this over* vs. `OLV` *let us take counsel together*), `6:15` (removed `month` in `OLV` where MT omits `חֹדֶשׁ`, lowering `OLV`/`ODV` overlap), `6:17` (`ODV` trimmed redundant *back and forth... kept arriving*), and `6:18` (separated previously `0.94`-similarity `OLV`/`ODV` pair).

### Chapter 7 (`18` verse edits — `7:1–7, 61, 63–72`)
- **Clean-room freshness (`OLV`):** Cleared close/verbatim commercial translation echoes across the guard instructions, archival heading, unverified priests, totals, and resettlement (**`7:1, 2, 3, 4, 5, 6, 61, 64, 65, 66, 67, 68, 69, 70, 71, 72`**), rendering `וַיְגֹאֲלוּ` accurately as *debarred from the priesthood as ritually disqualified* (`7:64`), `כְּאֶחָד` as *as one* (`7:66`), `כָּתְנוֹת` as *priestly tunics* (`7:69, 71`), and resolving the ambiguous *he* in `7:2` to *Hananiah*.
- **Register separation (`OLV` vs. `ODV`):** Refined `7:7` (previously `0.92` `OLV`/`ODV` and `0.96` `OAV`/`OLV`) and `7:63` (previously `0.94` `OAV`/`OLV`). Note `7:6` (`0.90`) and `7:66` (`0.91`) remain formulaic archival heading/total clauses with clear diction differences.
- **Lists (`7:8–60`):** Inspected and left untouched — clean, consistent formulaic register separation (`[the] sons of` / `the sons of` / `the descendants of` or `the people of`).

## 3. Clean-Room & Readability Notes
- All `exegetical_note` fields were verified free of straight quotes, markdown italics, stray internal tags, Qumran/DSS claims, and commercial-translation citations. Note `5:13` uses plain public wording (*analytical version / literary and dynamic versions*) and `7:68` spells out *Westminster Leningrad Codex (MT)* cleanly (zero raw `WLC`/`OAV`/`OLV`/`ODV` codes).
- Ready for **Pass 3 (final independent sign-off & `auditor_model` stamping)**.
