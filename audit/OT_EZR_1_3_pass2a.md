# Pass 2A Exegetical Fidelity & Apparatus Audit — Ezra (`EZR`) 1–3

> **Scope:** `EZR 1:1–3:13` (`3` chapters, `94` prose verses, `979` WLC/OSHB tokens)
> **Files Audited & Edited:** `translations/ot/EZR/ch_01.json`, `ch_02.json`, `ch_03.json`
> **Pass 3 Status:** `auditor_model` intentionally left `""` across all three chapters.
> **Governance:** Strictly verified against `CHARTER.md` (v2.0), `data/ot/EZR/ch_01..03.json`, `sources/morphhb/wlc/Ezra.xml`, `sources/morphhb/wlc/Neh.xml`, `data/ot/2CH/ch_36.json`, `data/ot/NEH/ch_07.json`, Swete LXX (`Ezr` = *2 Esdras 1–3*, Codex Vaticanus), `data/ot/EZR/brief_EZR.md`, and `data/ot/glossary_historical.json`.

---

## 1. Automated Gate & Lock Summary (Post-Edit)

| Check | `EZR 1` | `EZR 2` | `EZR 3` | Total / Status |
|---|---:|---:|---:|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| Verses / WLC tokens | `11` / `186` | `70` / `542` | `13` / `251` | **`94` vv / `979` tok** |
| `H3068` (`YHWH` in OAV / `Yahweh` in OLV & ODV) | `6` | `1` | `11` | **`18` exact; `0` `LORD`; `0` leakage** |
| `H430` (`God` / `gods` in 1:7) | `7` | `1` | `4` | **`12` exact** |
| `H426` / `H136` / `H3069` / `H3050` | `0` | `0` | `0` | **`0` exact** |
| Prose lock (`is_poetry: false`, `0` `\n`) | `11/11` | `70/70` | `13/13` | **`94/94` prose** (incl. `3:11` inline refrain) |
| Masoretic *Ketiv/Qere* (`4` vv / `5` pairs) | `0/0` | `3/4` (`2:1, 46, 50[2×]`) | `1/1` (`3:3`) | **PASS** — all tiers follow *Qere*, notes cite both |
| Swete `LXX-B` (`2 Esdras 1–3`) | `11/11` | `69/70` (`2:39` blank) | `13/13` | **`93/94` extant; `2:39` slot `279957` documented** |
| Short verses (`<= 4` tok; `[0.85, 4.20]`) | `0` | `5` (`2:20, 22, 24, 29, 54`) | `0` | **PASS** — OAV `1.75–2.00`, OLV/ODV `1.25–2.25` |
| Qumran / DSS citations | `0` | `0` | `0` | **PASS** (`4Q117` covers only `4:2–6, 9–11, 5:17–6:5`) |
| Public-note hygiene / tags / ASCII quotes / `*italics*` | `0` | `0` | `0` | **PASS** (`0` violations across `94` vv) |
| Curly quotes (`“`/`”`, `‘`/`’`) | balanced* | balanced | balanced | **PASS** (*`1:2–4` multi-verse speech quote opens in `1:2`, closes in `1:4`) |
| `auditor_model` | `""` | `""` | `""` | **Left unstamped for Pass 3** |

---

## 2. Verification of Required Philological & Text-Critical Checks

- **Masoretic *Ketiv/Qere* (all `4` vv / `5` pairs verified against `Ezra.xml`):**
  - `2:1`: `נבוכדנצור` (K) / `נְבוּכַדְנֶצַּר` (Q) — primary tiers follow Qere; both cited.
  - `2:46`: `שמלי` (K) / `שַׁלְמַי` (Q) — primary tiers follow Qere; both cited (**corrected `Neh 7:48` shin/qamets note**, see §3).
  - `2:50` (double K/Q): `מעינים` / `מְעוּנִים` AND `נפיסים` / `נְפוּסִים` — primary tiers follow both Qere readings; all four forms cited (plus `Neh 7:52` K/Q `נפושסים`/`נְפִישְׁסִים`, verified in `Neh.xml`).
  - `3:3`: `ויעל` (K) / `וַיַּעֲלוּ` (Q, WLC `n="a"` adaptation) — primary tiers follow Qere; both cited with Swete LXX `καὶ ἀνέβη ἐπ᾽ αὐτὸ ὁλοκαύτωσις`.
- **Parallels, Lexical Traps & Tallies:**
  - `1:1–4` vs `2CH 36:22–23`: Verified `מִפִּי יִרְמְיָה` vs `בְּפִי יִרְמְיָהוּ` and `יְהִי אֱלֹהָיו עִמּוֹ` vs `יְהוָה אֱלֹהָיו עִמּוֹ`; `1:1` OLV tightened to `from the mouth of Jeremiah`.
  - `1:4` `H1481` (`גּוּר`): rendered *sojourn* / *living as an exile* (not *dread*).
  - `1:8` `H5387` (`נָשִׂיא`): rendered *prince* (not *vapour/mist*).
  - `1:9–11`: Swete `Κυρίῳ` corruption of `אֲגַרְטְלֵי` noted; itemized vessels verified (`30 + 1,000 + 29 + 30 + 410 + 1,000 = 2,499` vs grand total `5,400`).
  - `2:3–69` roster & arithmetic: All `33` lay entries (`24,144`), `4` priestly houses (`4,289`), Levites (`74`), singers (`128`), gatekeepers (`139`), temple servants + Solomon’s servants (`392`), unverified (`652`), itemized sum (`29,818`), grand total (`42,360`, diff `12,542`), full caravan (`49,897`) verified across MT, OAV, OLV, and ODV. Note `2:63` Swete `Ezr` reads **`Ἁθερσαά`** (distinct from `Neh 7:65` `Ἁσερσαθά`).
  - `2:63`: `H8660` *the governor [Tirshatha]* (OAV) / *the governor* (OLV/ODV); `H5411` *temple-servants [Nethinim]* (OAV) / *temple servants* (OLV/ODV) at `2:43, 58, 70`.
  - `3:5`: **Added missing WLC `exegesis` word-division note** (`וְאַחֲרֵיכֵן` divided into `וְאַחֲרֵי` + `כֵן`, H310 + H3651).
  - `3:10`: **Added missing Swete `LXX-B` omission note** for `בַּמְצִלְתַּיִם` (*with cymbals*).
  - `3:11`: `H2617` *steadfast love* refrain kept inline (`is_poetry: false`, `0` `\n`).
  - `3:12`: `H5869` *eyes* (`בְּעֵינֵיהֶם`).
- **Swete `LXX-B` Greek Citation Verification:** Every cited Greek string in `ch_01..03.json` verified against `data/ot/EZR/ch_01..03.json` (`Ezr` CSV code = *2 Esdras 1–3*). `2:39` confirmed blank in `LXX-B` (slot `279957`) and documented cleanly as a manuscript omission.

---

## 3. Itemized Surgical Edits Applied (`24` edits across `ch_01..03.json`)

### `ch_01.json` (`3` edits)
1. **`1:1` (`literary` & `exegetical_note`):** Tightened `literary` to `"from the mouth of Jeremiah"` (reflecting `מִפִּי` vs `2CH 36:22` `בְּפִי`) and removed ESV phrasing echo (`"so that he sent a proclamation..."` → `"and he issued a proclamation throughout all his kingdom and also set it in writing, saying:"`). Removed meta-language (`WLC tokens`, `Honors locked`).
2. **`1:2` (`literary` & `exegetical_note`):** Changed `"at Jerusalem"` → `"in Jerusalem"` (closer to `בִּירוּשָׁלִַם`); removed `Honors locked`.
3. **`1:5` (`exegetical_note`):** Corrected Hebrew lemma spelling `לֵוִיִּי` → `לֵוִי` (`H3881`).

### `ch_02.json` (`13` edits)
1. **`2:1` (`literary` & `exegetical_note`):** Tightened `literary` to `"from the captivity of the exile whom Nebuchadnezzar king of Babylon had carried into exile to Babylon"` (restores `גּוֹלָה`/`גָּלָה` wordplay, removes ESV phrasing). Removed `WLC tokens` and `primary tiers`; clarified `MT Neh 7:6–72 (English versions 7:6–73)`.
2. **`2:45` (`exegetical_note`):** Fixed factual error — `Neh 7:48` (WLC) spells `חֲגָבָה` with final **`he`**, not final *aleph*.
3. **`2:46` (`exegetical_note`):** Fixed factual error — `Neh 7:48` (WLC) reads **`שַׁלְמָי`** with **`shin` dot (`U+05C1`) and *qamets***, not *sin*; removed `primary tiers`.
4. **`2:47` (`exegetical_note`):** Corrected `Neh 7:49` alignment (contains *Hanan, Giddel, Gahar*; *Reaiah* opens `Neh 7:50`).
5. **`2:48` (`exegetical_note`):** Corrected `Neh 7:50` alignment (contains *Reaiah, Rezin, Nekoda*; *Gazzam* opens `Neh 7:51`).
6. **`2:49` (`exegetical_note`):** Corrected `Neh 7:51` alignment (contains *Gazzam, Uzza, Paseah*; *Besai* opens `Neh 7:52`).
7. **`2:50` (`exegetical_note`):** Replaced `primary tiers` with `translation tiers`.
8. **`2:56` (`exegetical_note`):** Fixed *niqqud* typo on `Neh 7:58`: `יַעֲלָא` → **`יַעְלָא`** (*shewa* under *ayin* in WLC).
9. **`2:64` (`exegetical_note`):** Replaced `Honors locked` with `Renders`.
10. **`2:66` (`exegetical_note`):** Fixed MT-vs-EV error — WLC/MT `Neh 7` omits the horses-and-mules entry (some Hebrew MSS/EV restore it as `Neh 7:68`, shifting camels/donkeys to `7:69`).
11. **`2:67` (`exegetical_note`):** Clarified `(matching MT Neh 7:68; English versions 7:69)`.
12. **`2:69` (`exegetical_note`):** Replaced vague `"slightly different subtotals"` with exact verified `MT Neh 7:69–71` sums (`41,000` gold darics, `4,200` silver minas, `597` priestly tunics, and `50` bowls).
13. **`2:70` (`exegetical_note`):** Clarified `MT Neh 7:72; English versions 7:73`; replaced `Honors locked` with `Renders`.

### `ch_03.json` (`8` edits)
1. **`3:1` (`exegetical_note`):** Removed `WLC tokens`; clarified `MT Neh 7:72b (English versions 7:73b)`.
2. **`3:2` (`exegetical_note`):** Removed meta-language (`locked`, `Honors locked`).
3. **`3:3` (`literary` & `exegetical_note`):** Tightened `literary` `"in its place"` → **`"firmly on its foundations"`** (faithful to `עַל־מְכוֹנֹתָיו`, removes ESV echo); replaced `primary tiers` with `translation tiers`.
4. **`3:5` (`exegetical_note`):** **Added WLC `exegesis` word-division note** (`וְאַחֲרֵיכֵן` divided into `וְאַחֲרֵי` + `כֵן`, `H310 + H3651`); removed `locked`.
5. **`3:6` (`exegetical_note`):** Removed `locked`.
6. **`3:10` (`exegetical_note`):** Removed `locked`; **added Swete `LXX-B` omission note** for `בַּמְצִלְתַּיִם` (*with cymbals*).
7. **`3:11` (`exegetical_note`):** Replaced `Honors locked` with `Renders`.
8. *(Note: `ch_03.json` `3:10` had two separate `edit_file` replacements in the same verse — 8 total edit operations across 7 verses.)*

---

## 4. Note for Coordinator / Brief Maintenance
- `brief_EZR.md` §2 mentions `Ἁθερσάθα` for `EZR 2:63` and §3 #2 mentions `NEH 7:48` `שַׂלְמָי`. Programmatic checks against the local clean-room source files show Swete `Ezr` reads **`Ἁθερσαά`** (`2:63`, vs `Neh 7:65` `Ἁσερσαθά`), and WLC `Neh.xml` (`Neh 7:48`) reads **`שַׁלְמָי`** (*shin* dot `U+05C1`). Both translation JSONs now accurately reflect the clean-room source witnesses. (`brief_EZR.md` was NOT modified.)
