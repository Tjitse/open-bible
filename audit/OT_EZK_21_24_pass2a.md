# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 21–24

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit on `translations/ot/EZK/ch_21.json`–`ch_24.json` (`144` verses, `1,916` WLC tokens).
> **Governance:** Strictly aligned with `CHARTER.md` v2.0, `data/ot/EZK/brief_EZK.md`, and `data/ot/glossary_major_prophets.json`. `auditor_model` remains `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative Ground-Truth Verification (WLC `Ezek.xml`)

| Metric | `EZK 21` | `EZK 22` | `EZK 23` | `EZK 24` | Total (`21–24`) | Status |
|---|---:|---:|---:|---:|---:|---|
| Verses | `37` | `31` | `49` | `27` | **`144`** | PASS (exact) |
| WLC/OSHB tokens | `530` | `390` | `621` | `375` | **`1,916`** | PASS (exact) |
| Poetry / Prose | `14 / 23` | `0 / 31` | `0 / 49` | `0 / 27` | **`14 / 130`** | PASS (`21:14–22, 33–37` poetic) |
| `H3068` (`YHWH`/`Yahweh`) | `10` | `7` | `2` | `5` | **`24`** | PASS (`24/24/24`) |
| `H3069` (`אֲדֹנָי יְהוִה`) | `7` | `5` | `7` | `6` | **`25`** | PASS (`25/25/25` compound) |
| Standalone `H136` (`Lord`) | `1` (`21:14`) | `0` | `0` | `0` | **`1`** | PASS (`1/1/1`) |
| `בֶּן־אָדָם` (`H1121+H120`) | `8` | `3` | `2` | `3` | **`16`** | PASS (`son of man` / `mortal`) |
| Ketiv/Qere (`vv / pairs`) | `1 / 1` | `1 / 1` | `4 / 5` | `1 / 1` | **`7 / 8`** | PASS (all Qere in text, K/Q noted) |
| `x-pe` / `x-samekh` | `8 / 2` | `3 / 1` | `1 / 7` | `2 / 3` | **`14 / 13`** | PASS (all noted; incl. `20:44` `x-pe` before `21:1`) |
| `x-paseq` | `4` (`3,20,24,27`) | `1` (`11`) | `0` | `3` (`6,17,21`) | **`8`** | PASS |
| `auditor_model` | `""` | `""` | `""` | `""` | `""` | Preserved untouched |

- **Ketiv/Qere pairs verified (`7v/8p`):** `21:28` (`כקסום`/`כִּקְסָם`), `22:18` (`לסוג`/`לְסִיג`), `23:14` (`כשדיים`/`כַשְׂדִּים`), `23:16` (`ותעגב`/`וַתַּעְגְּבָה`), `23:42` (`סובאים`/`סָבָאִים`), `23:43` (2×: `עת`/`עַתָּה` and `יזנה`/`יִזְנוּ`), `24:2` (`כתוב`/`כְּתָב`).
- **Divine-name & formula locks:** Zero all-caps `LORD` across all tiers. All `49` Tetragrammaton occurrences (`24` `H3068` + `25` `H3069`) strictly match `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); all `25` compound `אֲדֹנָי יְהוִה` strictly match `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`); all `נְאֻם` formulas match `glossary_major_prophets.json`.
- **Formatting & quote nesting:** `0` ASCII straight quotes, `0` single brackets `[...]` in `OLV`/`ODV`, `0` stray markdown asterisks in `exegetical_note`, 100% line-break parity across `OAV`/`OLV`/`ODV`, and balanced chapter-level curly quotes (`22:28` double quotes are valid level-3 nesting inside `22:24` `“` → `‘` → `22:28` `“...”` → `22:31` `’”`).

---

## 2. Apparatus, Lexicon & External Witness Audits

1. **Swete LXX (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, book code `Eze`):** All Greek LXX quotations across `ch. 21–24` verified with **0 mismatches** under exact versification alignment **`MT 21:1–5 = Eze.20:45–49`** and **`MT 21:6–37 = Eze.21:1–32`** (note `21:27` correctly flags `ἐκ δεξιῶν αὐτοῦ` placed at end of `Eze.21:21` = `MT 21:26`, and `21:33` correctly notes `ch_21.json`’s 5-verse `lxx_text` shift).
2. **NT Citations (`sources/SR/SR.tsv`):** All **9** NT Greek quotations verified character-for-character against `SR.tsv`: `Luke 23:31` (`21:3`), `Heb 12:12` (`21:12`), `Luke 1:52` (`21:31`), `1 Cor 5:1` (`22:10`), `Matt 7:15` & `Acts 20:29` (`22:27`), `Matt 23:27` & `Acts 23:3` (`22:28`), `Luke 1:64` (`24:27`).
3. **BDB Homonyms (`LexicalIndex.xml` → `BrownDriverBriggs.xml` `mod=`):** All **49** unique `BDB ... I/II/III` homonym labels verified accurately against `BrownDriverBriggs.xml`, plus crux notes for `H19` (`אִבְחָה`), `H4593` (`מְעֻטָּה`, cross-referenced under `מָרַט`), `H1656` (`גֹּשֶׁם`), `H2021` (`הֹצֶן`), `H258` (`חָדַד`), `H2314` (`חָדַר`), `H8383` (`תְּאֻנִים`), `H4767` (`מִרְבָּה`), `H4263` (`מַחְמָל`), and `H2045` (`הַשְׁמָעוּת`).
4. **Hapax legomena (`19` claims) & WLC corpus-wide counts (`175` pattern-matched claims):** All **19** biblical hapax claims confirmed `1× OT` in WLC (excluding `<note>/<rdg>`). **11** factual/numerical errors caught (8 Ketiv/Qere double-counts, 1 base-vs-sub Strong’s conflation, and 3 wrong rare-word cross-references — itemized in §3).
5. **Crux & morphology line-by-line review:** Verified `21:15, 18` (scepter crux, `מֹאֶסֶת` 3fs / `בֹחַן` Pual), `21:26` (belomancy/teraphim/hepatoscopy), `21:31` (two BHS `n="1"` mappiq notes), `21:32` (`עַוָּה` 3×), `21:33–37` (Ammon sword oracle, `לְהָכִיל`, 2ms `הָשַׁב` / 2ms `תִּהְיֶה`), `22:4` (`וַתָּבוֹא`), `22:18` (dross/alloys), `22:24` (`גֻשְׁמָהּ`), `22:30` (breach intercessor), `23:1–49` (Oholah/Oholibah, `23:15, 20, 23–24, 42–43, 45, 47–48`), and `24:1–27` (siege date Jan 15, 588 BCE; `24:5` `דּוּר הָעֲצָמִים`; `24:10` `וְהַרְקַח`; `24:14` 3cp `שְׁפָטוּךְ`; `24:15–27` wife’s death / Temple sign-act).

---

## 3. Itemized Surgical Edits Applied (`12` edits across `3` chapters)

### `EZK 21` (`ch_21.json`) — `0` edits
Clean across all 37 verses, poetry/prose flags, K/Q, versification notes, BDB homonyms, NT quotes, and Swete `Eze.20:45–49 / 21:1–32` citations.

### `EZK 22` (`ch_22.json`) — `2` edits
1. **`22:12` `exegetical_note`:** `H8636 7× OT / 4× EZK` → `H8636 6× OT / 4× EZK` *(removed K/Q double-count of `Prov 28:8` Qere `וְתַרְבִּית`)*.
2. **`22:18` `exegetical_note`:** `סִיג H5509, 9× OT / 4× EZK` → `סִיג H5509, 8× OT / 3× EZK` *(removed K/Q double-count of `Ezek 22:18` Qere `לְסִיג`)*.

### `EZK 23` (`ch_23.json`) — `7` edits (across `6` verses)
1. **`23:5` `exegetical_note`:** `occurring 8× OT—7× in Ezek 23 plus Jer 4:30` → `occurring 7× OT—6× in Ezek 23 plus Jer 4:30` *(removed K/Q double-count of `Ezek 23:16` Qere `וַתַּעְגְּבָה`)*.
2. **`23:7` `exegetical_note`:** `occurring strictly 22× OT` → `occurring strictly 20× OT` *(removed K/Q double-counts of `Ezek 16:20, 25` Qeres)*.
3. **`23:15` `exegetical_note`:** `2 Kgs 3:21; Ezek 23:15` → `Prov 31:24; Ezek 23:15` *(`2 Kgs 3:21` is `חֲגֹרָה` `H2290b`, not `חָגוֹר` `H2289`)*.
4. **`23:15` `exegetical_note`:** `H7991c ‘adjutants/officers’, 17× OT / 2× EZK` → `H7991c ‘adjutants/officers’, 14× OT / 2× EZK` *(distinguished sub-entry `H7991c` from base `H7991` total `17×`)*.
5. **`23:35` `exegetical_note`:** `1 Kgs 14:9; Isa 38:17; Ezek 23:35` → `1 Kgs 14:9; Ezek 23:35; Neh 9:26` *(`Isa 38:17` is `גֵּו` `H1460a`, not `גַּו` `H1458`)*.
6. **`23:43` `exegetical_note`:** `Hos 2:4; Ezek 23:43` → `Jer 13:27; Ezek 23:43` *(`Hos 2:4` is `נַאֲפוּפֶיהָ` `H5005`, not `נִאוּפִים` `H5004`)*.
7. **`23:46` `exegetical_note`:** `זַעֲוָה H2189, 6× OT / 1× EZK; בַּז H957, 25× OT / 12× EZK` → `זַעֲוָה H2189, 2× OT / 1× EZK [Deut 28:25; Ezek 23:46; plus 4× Qere against Ketiv זְוָעָה H2113 in Jer 15:4; 24:9; 29:18; 34:17]; בַּז H957, 24× OT / 11× EZK` *(removed K/Q double-counts in `Jer` and `Ezek 25:7` Qere `לְבַז`)*.

### `EZK 24` (`ch_24.json`) — `3` edits
1. **`24:7` `exegetical_note`:** `צְחִיחַ H6706, 5× OT / 4× EZK` → `צְחִיחַ H6706, 4× OT / 4× EZK` *(removed K/Q double-count of `Neh 4:7` Qere `בַּצְּחִיחִים`)*.
2. **`24:16` `exegetical_note`:** `מַחְמַד H4261, 13× OT / 3× EZK` → `מַחְמַד H4261, 12× OT / 3× EZK` *(removed K/Q double-count of `Lam 1:11` Qere `מַחֲמַדֵּיהֶם`)*.
3. **`24:26` `analytical` (`OAV`):** `...causing-to-hear of [the] ears.` → `...causing-to-hear of [the] ears?` *(closed the `הֲלוֹא` interrogative opened in `24:25 OAV`)*.

---

## 4. Post-Edit Verification Results

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 21..24`):**
  - `EZK 21`: `0` errors, `0` warnings
  - `EZK 22`: `0` errors, `0` warnings
  - `EZK 23`: `0` errors, `0` warnings
  - `EZK 24`: `0` errors, `0` warnings
- **`pipeline/verify_major_prophets.py EZK` (filtered to `ch 21..24`):**
  - Exactly the `4` expected notices: `[ERR] EZK 21–24: missing auditor_model` (`auditor_model: ""` preserved untouched for Pass 3).
- **Post-edit `factcheck_notes.py`:** `0` genuine frequency mismatches and `0` hapax errors across all `175` pattern-matched claims and `19` hapax claims (`4` parser pair artifacts verified exact on the second Strong’s lemma: `H4889=11/4`, `H4103=12/2`, `H1498=4/1`, `H5359=17/3`).
