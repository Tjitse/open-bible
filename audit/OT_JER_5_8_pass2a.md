# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 5–8

- **Scope:** `json/ot/JER/ch_05.json`–`ch_08.json` (`4` chapters, **`118` verses**)
- **Governance:** `CHARTER.md` v2.0, `data\ot\JER\brief_JER.md`, `data\ot\glossary_major_prophets.json`
- **Status:** **`auditor_model` kept `""` on all 4 chapters** (reserved for Pass 3). **`11` surgical edits** applied across `ch_05`–`ch_08`.

---

## 1. Ground-Truth Programmatic Checks (All Verified)

| Check | Result | Notes |
|---|---|---|
| Verse count | **`118/118`** | `5: 31`, `6: 30`, `7: 34`, `8: 23` (exact WLC `Jer.xml` parity) |
| Divine name tokens (`H3068` / `H3069`) | **`53 + 1 = 54`** | `5: 15`, `6: 10`, `7: 16 + 1 H3069 (7:20)`, `8: 12`; **`54/54/54`** across `OAV`/`OLV`/`ODV`, `0` all-caps `LORD` |
| Compound `אֲדֹנָי יְהוִה` (`H136+H3069`) | **`1/1`** | `7:20`: `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) |
| Glossary formula locks | **Pass** | `יְהוָה צְבָאוֹת`, `יְהוָה אֱלֹהֵי צְבָאוֹת`, `נְאֻם־יְהוָה`, `כֹּה אָמַר יְהוָה`, `כֹּה אָמַר אֲדֹנָי יְהוִה` verified across all 3 tiers (`5:14, 6:6, 6:21, 7:3, 7:20, 7:21` use natural sentence-mid capitalization) |
| Masoretic *Ketiv/Qere* | **`11v / 12p` noted** | `5:6, 5:7, 5:24, 6:7, 6:21, 6:25 (2×), 6:29, 7:22, 8:1, 8:6, 8:7`; all primary tiers follow Masoretic *Qere* and all notes record both *Ketiv* and *Qere* |
| Poetry/prose & `\n` line parity | **`82` poetry / `36` prose** | Matches `brief_JER.md` §3 (`5:1–31`, `6:1–30`, `7:29`, `8:4–23` poetry); `0` `\n` mismatches across `OAV`/`OLV`/`ODV` |
| Typography & register | **Pass** | `0` straight ASCII quotes, chapter-level balanced double curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall` in `OLV`/`ODV`, `0` stray `*` in `exegetical_note`, `0` `lepro*`, all `word_ratio` within `[0.85, 4.20]` |
| Swete LXX CSV verification | **`104/104` Greek quotes exact** | Checked directly against `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (accent normalization only: grave vs. acute on 6 quotes); **`8:11–12`** verified empty in Swete; **`MT 8:23`** verified against **`Swete Jer.9:1`** (`EV 9:1` shift) |
| NT citations (`SR.tsv` + `RP2018-2023`) | **Pass** | Verified verbatim: `5:21` → `Mark 8:18`; `6:10` → `Acts 7:51`; `6:16` → `Matt 11:29`; `7:11` → `Matt 21:13` (`SR-GNT` present `ποιεῖτε`; Byzantine `RP2018-2023` aorist `ἐποιήσατε`), `Mark 11:17`, `Luke 19:46`; `7:34` → `Rev 18:23` |
| WLC corpus counts & hapax claims | **Verified (`1` error fixed)** | Confirmed true hapax (`1×`): `5:8` `H2109`, `H7904`, `5:10` `H8284`, `6:9` `H5552`, `6:16` `H4771`, `6:27` `H969`, `6:29` `H4647`, `8:16` `H5170` f. `נַחֲרָה` (m. `נַחַר` in `Job 39:20`), `8:18` `H4010`. Confirmed `5:27` `כְּלוּב` (`H3619`, only `Amos 8:1–2` + `Jer 5:27`); `7:13` `הַשְׁכֵּם` (`H7925`, `11×` = `7:13, 7:25` + `9` others); `6:25` `מָגוֹר מִסָּבִיב` (`H4032` `6:25, 20:4, 20:10, 46:5, 49:29` + `H4036` proper name `20:3`). **Fixed `7:32` (`16×` → `15×`).** |
| WLC `petuchah`/`setumah`/`paseq` | **Verified (`1` error fixed)** | All `x-pe`, `x-samekh`, and `x-paseq` claims verified against `Jer.xml` (`4:31`–`8:23`). **Fixed `6:1`** (no `x-pe`/`x-samekh` closes `5:31` in `Jer.xml`). |
| BDB Roman-numeral homonyms (`mod=`) | **Verified (`6` fixes)** | Checked directly against `sources/HebrewLexicon/BrownDriverBriggs.xml`. Confirmed accurate: `5:6` `עָצַם I`, `5:8` `צָהַל I`, `5:28` `עָשַׁת I`, `5:31` `רָדָה I`, `6:2` `דָּמָה II`, `6:6` `עֵצָה II`, `6:16` `רָגַע II`, `6:19/30/7:29/8:9` `מָאַס I`, `6:25` `גּוּר I/III`, `7:13/27` `עָנָה I`, `7:18/20` `בָּעַר I`, `8:23` `חָלָל I`. **Fixed `5:1, 5:6, 5:7, 6:7, 6:9, 7:21, 8:14`.** |
| OSHB morphological quirks verified | **Noted / Accurate** | `6:15` & `8:12` `הֹבִשׁוּ`/`הֹבִשׁוּ` (tagged `H3001` in WLC, actually Hiphil `בּוֹשׁ` `H954`); `7:16` `אֹתָךְ` (tagged `Sp2fs` in WLC, actually 2ms pausal); `8:15` `קַוֵּה` (tagged `HVpv2ms` in `8:15` vs. `HVpa` in `14:19` — clarified in note). |

---

## 2. Itemized Surgical Edits (`11` Verses Modified)

| # | Ref | Field(s) | Error Found (Source-Verified) | Fix Applied |
|---:|---|---|---|---|
| 1 | **`JER 5:1`** | `exegetical_note` | Cited `homograph שׁוּט II ‘row’`; in BDB, **`שׁוּט II`** (`v.bt.aa`) is *‘treat with despite’*, while *‘row’* (`v.bs.ae`) is a denominative verb under **`שׁוּט I`** (`v.bs.aa`). | Corrected to `distinct from homograph שׁוּט II ‘treat with despite’ and the denominative verb ‘row’`. |
| 2 | **`JER 5:6`** | `exegetical_note` | Reversed BDB homonyms: cited `יַעַר II` for *‘forest’*. BDB `j.cl.ab mod="I"` = *‘wood, forest, thicket’*; `j.cm.ab mod="II"` = *‘honeycomb’*. | Corrected to `יַעַר I H3293 ‘forest’, distinct from homograph יַעַר II ‘honeycomb’`. |
| 3 | **`JER 5:7`** | `exegetical_note` | Spurious Roman numeral `גָּדַד II`; BDB `c.ao.aa` (`mod=""`) groups both *‘cut oneself’* and *‘gather troops / throng’* under one root entry `גָּדַד`. | Removed spurious `II` and clarified single BDB root entry. |
| 4 | **`JER 6:1`** | `exegetical_note` | Claimed `A Masoretic petuchah opens the chapter`; WLC `Jer.xml` `Jer.5.31` ends with `x-sof-pasuq` only (no `x-pe` or `x-samekh`). | Replaced with `Note that WLC/Jer.xml has no petuchah or setumah closing 5:31; a Masoretic paseq punctuates v. 1.` |
| 5 | **`JER 6:7`** | `exegetical_note` | Cited non-existent verb `קוּר II (‘keep cool / keep fresh / well up’)`; in BDB, `קוּר I` (`s.az.aa`) = *‘bore, dig’* (parent of `מָקוֹר`), `קוּר II` (`s.ba.aa`) = noun *‘thread, film’*, and *‘be cold / keep cool’* is **`קָרַר I`** (`s.dk.aa`, parent of `קַר`). | Replaced with exact BDB relationship linking WLC `H6979` `קוּר I`, `קָרַר I`, and Swete LXX `ψύχει`. |
| 6 | **`JER 6:9`** | `exegetical_note` | Wrong BDB homonym `עָלַל II` for *‘glean thoroughly’*. In BDB, **`עָלַל I`** (`p.cu.aa`) includes denom. Poel *‘glean’* (under `עֹלֵלוֹת`); `עָלַל II` (`p.cv.aa`) = *‘act / play the child’*; `עָלַל III` (`p.cw.aa`) = *‘insert’*. | Corrected to `עָלַל I (denominative Poel ‘glean thoroughly’, H5953 ... distinct from BDB homographs עָלַל II ‘act / play the child’ and עָלַל III ‘insert’)`. |
| 7 | **`JER 6:29`** | `OAV`, `ODV`, `exegetical_note` | `OAV` (`In vain [the] refiner refines,`) and `ODV` (`The refiner labors in vain,`) read consonantal `צרף` as participle `צֹרֵף` (*refiner*), whereas WLC `Jer.6.29` points **`צָרַף צָרוֹף`** (`HVqp3ms + HVqa`, Qal perf. 3ms + inf. abs.). `OLV` already read `In vain the refining goes on,`. | Aligned `OAV` (`In vain refining has gone-on,`) and `ODV` (`All the refining goes on in vain,`) to WLC pointing while preserving `\n` parity; documented `HVqp3ms + HVqa` vs. participle `צֹרֵף` / Swete LXX `ἀργυροκόπος ἀργυροκοπεῖ`. |
| 8 | **`JER 7:21`** | `exegetical_note` | Spurious Roman numeral `סָפָה II`; BDB `o.cd.aa` (`mod=""`) has only one entry `סָפָה` (*‘sweep or snatch away, catch up’*). | Removed spurious `II` and cited `יָסַף H3254` accurately (`as if from יָסַף H3254`). |
| 9 | **`JER 7:32`** | `exegetical_note` | Count error: stated `הִנֵּה־יָמִים בָּאִים` recurs `sixteen times` in Jeremiah. Exact WLC `Jer.xml` count is **`15×`** (`7:32, 9:24, 16:14, 19:6, 23:5, 23:7, 30:3, 31:27, 31:31, 31:38, 33:14, 48:12, 49:2, 51:47, 51:52`). | Changed `sixteen times` → `fifteen times`. |
| 10 | **`JER 8:14`** | `exegetical_note` | Reversed BDB homonyms: cited `דָּמַם II` for *‘be silent / perish’*. BDB `d.bu.aa mod="I"` = *‘be silent / dumb / still’* (explicitly citing Jer 8:14 Hiphil); `d.bv.aa mod="II"` = *‘wail’* (`Isa 23:2`). | Corrected to `דָּמַם I` (distinct from homograph `דָּמַם II` *‘wail’*). |
| 11 | **`JER 8:15`** | `exegetical_note` | Missing BDB Roman numeral `קָוָה I` and unnoted WLC/OSHB tagging discrepancy: `8:15` tags `קַוֵּה` as `HVpv2ms` (Piel imperative 2ms) whereas verbatim parallel `14:19` tags `קַוֵּה` as `HVpa` (Piel infinitive absolute). | Added `קָוָה I` and transparently noted `HVpa` (`14:19`) vs. `HVpv2ms` (`8:15`). |

---

## 3. Post-Edit Verification Output

- **`pipeline/verify_major_prophets.py JER`** (filtered to `ch 5..8`):
  - **Only** the `4` expected notices: `[ERR] JER 5..8: missing auditor_model` (`0` other errors or warnings in `ch 5..8`).
  - Book snapshot at verification time: `Chapters: 52 | Verses: 538 | auditor_model: 4/52 | Divine Name tokens: H3068=265, H3069=6, H3050=0 | OAV YHWH=271, OLV Yahweh=271, ODV Yahweh=271 | Poetry: 343 | Sheol: 0/0 | K/Q noted: 58/58 (64 pairs)`.
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`**:
  - `CH 5`: `errors=0, warnings=0, auditor_model=''`
  - `CH 6`: `errors=0, warnings=0, auditor_model=''`
  - `CH 7`: `errors=0, warnings=0, auditor_model=''`
  - `CH 8`: `errors=0, warnings=0, auditor_model=''`
