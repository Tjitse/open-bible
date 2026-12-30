# Pass 2A Fidelity & Apparatus Audit — Jeremiah (`JER`) Chapters 45–48

- **Scope:** `JER 45–48` (`4` chapters, `87` verses — Baruch colophon + Oracles Against the Nations: Egypt, Philistia, Moab)
- **Files Audited:**
  - `json/ot/JER/ch_45.json` (`5` vv — `0` edits)
  - `json/ot/JER/ch_46.json` (`28` vv — `1` surgical edit)
  - `json/ot/JER/ch_47.json` (`7` vv — `0` edits)
  - `json/ot/JER/ch_48.json` (`47` vv — `4` surgical edits)
- **Governance:** `CHARTER.md` v2.0 & `data/ot/JER/brief_JER.md` & `data/ot/glossary_major_prophets.json`
- **`auditor_model` Status:** Kept `""` on all `4` chapters per Pass 2A protocol.
- **Total Surgical Edits Applied:** **`5`** (`1` in `ODV`, `4` in `exegetical_note`).

---

## 1. Quantitative & Lock Verification Summary

| Check | Expected / Source Truth | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `87` vv (`5 + 28 + 7 + 47`) | `4` ch / `87` vv | PASS |
| `H3068` (`33`) + `H3069` (`2`, `46:10` ×2) | **`35 / 35 / 35`** (`YHWH` / `Yahweh` / `Yahweh`) | **`35 / 35 / 35`** | PASS |
| All-caps `LORD` / `Lord GOD` | `0 / 0` | `0 / 0` | PASS |
| `H136 + H3069` (`46:10` ×2) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` (glossary lock) | Exact match on both occurrences | PASS |
| `H6635` (`צְבָאוֹת`) parity | **`6 / 6 / 6`** (`46:10` ×2, `46:18`, `46:25`, `48:1`, `48:15`) | **`6 / 6 / 6`** (`of hosts` / `of hosts` / `of armies`) | PASS |
| Masoretic *Ketiv/Qere* | **`9` vv / `11` pairs** (`46:11`; `48:4, 5, 7×2, 18, 20×2, 21, 27, 44`) | `9/9` vv, `11/11` pairs follow *Qere* in main tiers & cite both K & Q verbatim in `exegetical_note` | PASS |
| WLC `x-paseq` | `6` (`45:4`, `46:16`, `46:28`, `47:2`, `48:20`, `48:27`) | `6/6` noted accurately | PASS |
| WLC special notes (`k`, `c`, `exegesis`) | `48:5` (`k`), `48:30` (`c`), `48:32` (`c`), `48:44` (`exegesis`: `הניס`) | `4/4` noted accurately | PASS |
| Masoretic *petuchah* / *setumah* | `44:30` (`s`), `45:1` (`s`), `45:3` (`s`), `45:5` (`s`), `46:12` (`p`), `46:19` (`s`), `46:26` (`s`), `46:27` (`s`), `46:28` (`s`), `47:1` (`s`), `47:5` (`s`), `47:7` (`s`), `48:11` (`s`), `48:39` (`s`), `48:47` (`s`) | `100%` verified against `Jer.xml` | PASS |
| Prose / Poetry Parity (`brief_JER.md`) | `45`: `0` poetry; `46`: `3–12, 14–28` (`25`); `47`: `2–7` (`6`); `48`: `1–47` (`47`) | Exact match; `l_oav == l_olv == l_odv >= 2` on all `78` poetic vv, `1` line on all `9` prose vv | PASS |
| `word_ratio` (`[0.85, 4.20]`) | All `87 × 3 = 261` tier strings in range | `0` violations | PASS |
| Curly Quote Balance (chapter-level) | `45`: `“2/2 ‘2/2`; `46`: `“7/7 ‘0/0`; `47`: `“3/3 ‘0/0`; `48`: `“3/3 ‘5/5` | `100%` balanced across all tiers & notes (`0` ASCII quotes) | PASS |
| Hygiene Gates | `0` single `[...]` in `OLV`/`ODV`, `0` `shall`/`behold`/contractions in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` double spaces, `100%` NFC, `0` bare OXIA | `0` violations across all `87` vv | PASS |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on `ch. 45–48` | `errs=[], warns=[]` on all `4` ch | PASS |
| `verify_major_prophets.py JER` (`45–48`) | Only expected `missing auditor_model` | Only `JER 45–48: missing auditor_model` (`0` other errors/warnings) | PASS |

---

## 2. Source-Verified Apparatus Checks

### A. Swete LXX (`LXX-B`, `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`)
- **MT↔Swete OAN mapping verified directly from CSV:**
  - `MT 45:1–5` → `Jer.51:31–35` (`5` vv; `51:34` omits `וְאֶת־כָּל־הָאָרֶץ הִיא`).
  - `MT 46:1` → absent (`Jer.26:1` holds Elam superscription = `MT 49:34`); `MT 46:2–28` → `Jer.26:2–28` (`26:26` empty slot confirmed!).
  - `MT 47:1–7` → `Jer.29:1–7` (`7` vv).
  - `MT 48:1–44` → `Jer.31:1–44` (`48:40b, 41b` absent; `MT 48:45–47` completely absent in `LXX-B`!).
- **All `85` Greek quotations** in `exegetical_note` checked programmatically against extracted Swete CSV text: `100%` match Codex Vaticanus wording and orthography (including `46:15` `ὁ Ἆπις`, `46:17` `Σαὼν Ἑσβεὶ Ἑμωήδ`, `46:19` `καὶ κληθήσεται Οὐαί`, `46:22` `ἐν ἄμμῳ`, `46:25` `τὸν Ἀμμὼν τὸν υἱὸν αὐτῆς`, `47:5` `οἱ κατάλοιποι Ἐνακείμ`, `48:18` `ἐν ὑγρασίᾳ`, `48:26` `ἐν χειρὶ αὐτοῦ`, `48:33` `αἵδε`, `48:41` `Ἀκκαρών`).
- **NFC & Greek punctuation:** `100%` NFC normalized; `0` bare OXIA accents (`U+1F71..1F7D`, `U+1FBB`, etc.). The `2` occurrences of `U+1FBD` (`᾽` in `46:20` `ἐπ᾽` and `48:13` `ἐπ᾽`) come verbatim from Swete `01-Swete_word_with_punctuations.csv`.

### B. BDB Homonym Verification (`sources/HebrewLexicon/BrownDriverBriggs.xml`)
- Verified **every** `BDB ... I / II / III` Roman-numeral homonym citation across `JER 45–48` against `mod=` attributes in `BrownDriverBriggs.xml` (`צִנָּה III`, `פָּרָשׁ II`, `מָרַק I`, `חַת II`, `סוּג I`, `הָלַל II`, `צַר III`, `זֶבַח I`, `תְּעָלָה II`, `רָבָה I`, `כַּרְמֶל I/II`, `נָחָשׁ I`, `חָטַב I`, `יַעַר I/II`, `אָמוֹן I/II`, `נַחַל I/II`, `אִי I`, `כַּפְתֹּר II`, `דָּמָה II`, `רָגַע I/II/III`, `דָּמַם I/II`, `נְבוֹ I/II`, `מִשְׂגָּב I/II`, `חֶשְׁבּוֹן II`, `שֹׁד I`, `שֶׁבֶר I`, `צָעִיר I`, `עֲרוֹעֵר I/II`, `צִיץ I/II/III`, `רְמִיָּה I/II`, `שֶׁמֶר II`, `נֵבֶל I/II`, `נָפַץ I`, `טֶבַח I`, `מָהַר I`, `בָּצְרָה II`, `סֶלַע I`, `יוֹנָה I`, `בַּד III`, `כֵּן I`, `הָגָה I`, `גִּיל I/II`, `גְּדוּד II`, `רְחוֹב I`, `פַּחַד I`, `פַּח I/II`, `כֹּחַ I/II`).
- **`1` minor precision edit applied** at **`48:31`** (`קִיר II H7025, קִיר־חֶרֶשׂ`, matching `BrownDriverBriggs.xml` `s.bm.ag`).
- Confirmed `46:24`, `48:1`, `48:20` `הֹבִישׁ`/`הֹבִישָׁה` are indeed tagged `lemma="3001"` (`HVhp3fs`/`HVhp3ms`) in `Jer.xml`.

### C. WLC 39-File Frequency & Hapax Check (`sources/morphhb/wlc/*.xml`)
- Scanned all `39` biblical WLC XML files (`VerseMap.xml` excluded; `<rdg type="x-qere">` and `<note>` skipped to prevent K/Q double counting) against all `140` Strong’s frequency/hapax claims in `JER 45–48`.
- Confirmed `H6549` (`פַּרְעֹה נְכוֹ`) = `10` tokens = `5` compound occurrences (`2 Kgs 23:29, 33, 34, 35; Jer 46:2`); `H3304`, `H1015`, `H1014` each = `2` WLC tokens = `1` compound hapax; `H1008` in `Jer.48.13` = `2` tokens = `1` occurrence; `H7622` = `12×` in `JER`.
- **`2` K/Q-counting clarifications applied:** `46:4` (`H4838` `מָרַק`, noting *Ketiv* `תמריק` in `Prov 20:30` vs. *Qere* `תַּמְרוּק` `H8562`) and `48:28` (`H3123` `יוֹנָה`, noting *Ketiv* `יונים` in `2 Kgs 6:25` vs. *Qere* `דִּבְיוֹנִים` `H1686`).

### D. NT & DSS Checks
- **`Matt 9:23` (`48:36`):** Verified against `sources/SR/SR.tsv` (`40009023`: `τοὺς αὐλητὰς`, “the flute players”). PASS.
- **DSS extant bounds:** Zero Qumran/DSS fragment citations appear in `JER 45–48` (`3` regex hits were geographical references to the “Dead Sea”). PASS.

---

## 3. Itemized Surgical Edits Applied (`5` Total)

| # | Ref | Field | Before | After | Source Rationale |
|---:|---|---|---|---|---|
| 1 | **`46:4`** | `exegetical_note` | `H4838, 3× OT [Lev 6:21; here; 2 Chr 4:16]!` | `H4838, 3× OT read text [Lev 6:21; here; 2 Chr 4:16; plus Ketiv תמריק in Prov 20:30]!` | WLC `Prov.xml` `Prov.20.30` carries `<w type="x-ketiv" lemma="4838">תמריק</w>` (*Qere* `תַּמְרוּק`, `H8562`). |
| 2 | **`48:22`** | `exegetical_note` | `named as bt dltmn on the Mesha Stele` | `named as bt dbltn on the Mesha Stele` | Typo correction: Mesha Stele line 30 reads `wbt dbltn` (`בת דבלתן`), not `dltmn` (confirmed `48:23` `bt bʿlmʿn` is exact). |
| 3 | **`48:28`** | `exegetical_note` | `H3123, 32× OT, sole occurrence in Jeremiah!` | `H3123, 32× OT read text [plus Ketiv יונים in 2 Kgs 6:25], sole occurrence in Jeremiah!` | WLC `2Kgs.xml` `2Kgs.6.25` carries `<w type="x-ketiv" lemma="3123">יונים</w>` (*Qere* `דִּבְיוֹנִים`, `H1686`). |
| 4 | **`48:31`** | `exegetical_note` | `BDB קִיר חֶרֶשׂ II H7025` | `BDB קִיר II H7025, קִיר־חֶרֶשׂ` | `BrownDriverBriggs.xml` (`s.bm.ag`) places `mod="II"` on headword `קִיר` (Moabite city names), listing `קִיר־חֶרֶשׂ` beneath it. |
| 5 | **`48:45`** | `dynamic` (`ODV`) | `and a raging flame from the house of Sihon!` | `and a raging flame from the midst of Sihon!` | MT/WLC `Jer.48.45` reads `מִבֵּין סִיחוֹן` (`m/996 HR/R`, *from between / from the midst of Sihon*), NOT `מִבֵּית` (*house*). Matches `OAV`/`OLV` and `exegetical_note`. |

---

## 4. Pass 2B Consistency Notes (No Edit Forced in Pass 2A)

- **`45:5` `שָׁלָל` (`H7998`, “your own life as …”):**
  - `JER 21:9`: `OAV` `war-booty` / `OLV` `prize of war` / `ODV` `prize of war`
  - `JER 38:2`: `OAV` `war-booty` / `OLV` `plunder` / `ODV` `plunder`
  - `JER 39:18`: `OAV` `war-booty` / `OLV` `plunder` / `ODV` `plunder`
  - `JER 45:5`: `OAV` `war-booty` / `OLV` `prize of war` / `ODV` `prize of war`
  - **Recommendation for Pass 2B:** Standardize `OLV`/`ODV` across all four instances (`21:9, 38:2, 39:18, 45:5`) to a single recurring phrase (`prize of war` fits the Baruch/Ebed-melech preservation motif vividly; `OAV` is already locked at `war-booty` 4/4).
- **`46:15` `נִסְחַף אַבִּירֶיךָ`:** `OAV` preserves singular verbs (`your mighty-one [mighty-ones] ... He did not stand ... thrust him down!`), while `OLV`/`ODV` smooth to plural (`mighty ones / champions`). Clear and well-explained in `exegetical_note`.
- **`46:2`–`46:26` `נְבוּכַדְרֶאצַּר`:** `OAV` faithfully retains `-re-` (`Nebuchadrezzar`), while `OLV`/`ODV` use familiar `Nebuchadnezzar`. Consistent and transparent.
