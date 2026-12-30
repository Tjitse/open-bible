# Pass 3 Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B23: Chapters 120–134

> **Collection:** All `15` *Songs of Ascents* (`PSA 120–134`, `101` poetic verses, `810` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`  
> **File Scope:** `translations/ot/PSA/ch_120.json` – `ch_134.json` (in-place surgical edits + final Pass 3 `"auditor_model"` stamp on all `15` files)  
> **Prior Passes Verified:** Pass 2A (`24/24` edits preserved verbatim) & Pass 2B (`88` ops / `82` cells; all `15` superscriptions harmonized per tier)  
> **Final Stamp Applied (`15/15` files):** `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Executive Summary & Edit Count

- **Stage 1 (Strict Blind English-Only Read):** Extracted **only** `OAV`, `OLV`, and `ODV` English verse text (`101` verses, `303` tier-verse units) to scratch file without viewing Hebrew, `strong`, `morph`, `lxx_text`, or `exegetical_note`, and read all `980` lines in full.
- **Stage 2 (Source Check vs. WLC/OSHB & Direct Swete LXX CSV `PSA 120–134 → Swete 119–133`):** Checked all Stage 1 blind flags against MT/WLC (`data/ot/PSA/ch_120..134.json`), direct Swete LXX CSV (`sources/LXX-Swete-1930/{00-Swete_versification,01-Swete_word_with_punctuations}.csv`), and locked parallel `translations/ot/2CH/ch_06.json` (`2CH 6:41–42`).
- **Total Surgical Text Edits Applied:** **`3` edits** across `3` chapters (`ch_122`, `ch_128`, `ch_130`):
  - **`OAV` (`analytical`):** **`0`** edits
  - **`OLV` (`literary`):** **`2`** edits (`122:9` clean-room de-echo; `130:7` preposition collocation fix)
  - **`ODV` (`dynamic`):** **`1`** edit (`128:5` refrain harmonization with `134:3`)
  - **`exegetical_note`:** **`0`** edits (`100%` untouched)
- **Final `"auditor_model"` Stamps:** **`15/15`** files (`ch_120.json`–`ch_134.json`).
- **Final Verifier Status:**
  - `verify_wisdom.verify_range("PSA", range(120, 135))`: **`0` issues, `0` warnings, `0` info, `auditor_ok: 15`**.
  - `export_bible.audit_ot_chapter`: **`([], [])` on `15/15` chapters**.

### Per-Chapter × Per-Tier Edit Matrix

| Chapter | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Text Edits | `auditor_model` Stamped |
|---|---:|---:|---:|---:|---:|---|
| `PSA 120` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 121` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 122` | `0` | `1` | `0` | `0` | **`1`** | YES |
| `PSA 123` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 124` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 125` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 126` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 127` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 128` | `0` | `0` | `1` | `0` | **`1`** | YES |
| `PSA 129` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 130` | `0` | `1` | `0` | `0` | **`1`** | YES |
| `PSA 131` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 132` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 133` | `0` | `0` | `0` | `0` | `0` | YES |
| `PSA 134` | `0` | `0` | `0` | `0` | `0` | YES |
| **Total** | **`0`** | **`2`** | **`1`** | **`0`** | **`3`** | **`15/15`** |

---

## 2. Exact Itemized Before / After Surgical Edits (`3` Edits)

| # | Ref | Tier | Category | Before | After | Source / Reason |
|---:|---|---|---|---|---|---|
| 1 | `122:9` | `OLV` | `de_echo` | `I will seek your good.` | `I will seek what is good for you.` | De-echo verbatim ESV/NIV/NASB/CSB “I will seek your good”; preserves Piel cohortative `אֲבַקְשָׁה טוֹב לָךְ` (genuine `2fs` Lady Jerusalem), stays distinct from `OAV` (`I will seek good for you.`) and `ODV` (`I will earnestly seek your welfare.`). |
| 2 | `128:5` | `ODV` | `refrain` | `May Yahweh pour out his blessing on you from Zion,` | `May Yahweh pour out his blessing upon you from Zion,` | Exact refrain harmonization with identical Hebrew `יְבָרֶכְךָ יְהוָה מִצִּיּוֹן` in `PSA 134:3` `ODV` (`May Yahweh pour out his blessing upon you from Zion,`); matches `OAV` and `OLV` verbatim parity. |
| 3 | `130:7` | `OLV` | `polish` | `for with Yahweh belongs steadfast love,` | `for with Yahweh abides steadfast love,` | Fix unidiomatic English preposition collocation (`with ... belongs`). `abides` preserves Hebrew `עִם` (“with”), harmonizes seamlessly with `resides` (`130:4`) and `abounds` (`130:7` L3), and avoids ESV/NIV echo (“there is steadfast love”). |

---

## 3. Stage 1 Blind Flags & Stage 2 Source Verdicts

All items flagged during the blind English-only read were checked against MT/WLC Hebrew, morphology, and direct Swete LXX CSV (`Swete 119–133`). Aside from the `3` surgical edits above, every remaining flag resolved cleanly as faithful, intentional, and idiomatic:

| Ref | Tier | Stage 1 Blind Flag | Stage 2 Source Check (MT / Swete LXX) | Verdict |
|---|---|---|---|---|
| `120:2` | `OAV`/`OLV` | Sg. `lip` vs. pl. `lips` | MT collective sg. `שְׂפַת־שֶׁקֶר`; Swete `119:2` pl. `χειλέων ἀδίκων` | **NO EDIT** (faithful per tier) |
| `120:5–6` | `OLV`/`ODV` | Qatal `I have sojourned` vs. `I sojourn`; sg. `hater` vs. pl. `those who hate`; `had its dwelling` | MT `גַּרְתִּי` (`qatal`), `שָׁכְנָה־לָּהּ` (`qatal` + ethical dative), collective sg. `שׂוֹנֵא שָׁלוֹם`; Swete `119:6` pl. `τῶν μισούντων` | **NO EDIT** (accurate & well-differentiated) |
| `120:7` | `OLV` | Possible echo of KJV/ESV “I am for peace ... they are for war” | MT `אֲנִי־שָׁלוֹם ... הֵמָּה לַמִּלְחָמָה`; `OLV` adds `all` on both cola + `yet when` | **NO EDIT** (crisp, differentiated) |
| `121:3–4` | All | Mood switch `May he not` → `he will not` | MT `121:3` `אַל` + jussives (`יִתֵּן`, `יָנוּם`) → `121:4` categorical `לֹא` + indicatives (`יָנוּם`, `יִישָׁן`) | **NO EDIT** (exact mood contrast) |
| `122:6` | `OLV` | `Ask` vs. `Pray`; `dwell secure` | MT `שַׁאֲלוּ שְׁלוֹם` (literally *ask for the peace*), `יִשְׁלָיוּ` (`שָׁלָה`, be at ease/secure); already de-echoed in P2B | **NO EDIT** |
| `122:7` | `OAV`/`OLV` | Sg. `rampart` vs. pl. `ramparts` | MT sg. `בְּחֵילֵךְ` (`BDB חֵל`, *plene* `חֵיל`); collective plural idiomatic in `OLV`/`ODV` | **NO EDIT** |
| `122:8` | `OAV`/`OLV` | Potential echo of “Peace be within you!” | MT terse `שָׁלוֹם בָּךְ` (2 words); `OAV` retains `[be]` and `please` | **NO EDIT** |
| `122:9` | `OLV` | Verbatim ESV/NIV/NASB/CSB echo `I will seek your good.` | MT `אֲבַקְשָׁה טוֹב לָךְ` (`2fs` Jerusalem) | **FIXED → `I will seek what is good for you.`** |
| `123:2` | All | Pl. `servants`/`masters` vs. sg. `maidservant`/`mistress` | MT `עֲבָדִים ... אֲדוֹנֵיהֶם` vs. `שִׁפְחָה ... גְּבִרְתָּהּ`; sg. `יַד` (Swete pl. `χεῖρας`) | **NO EDIT** (exact MT number) |
| `123:4` | `ODV` | `Our spirits are utterly exhausted` vs. `sated` | MT `רַבַּת שָׂבְעָה־לָּהּ נַפְשֵׁנוּ`; `OAV`/`OLV` hold literal *sated* / *far more than its fill*; `ODV` conveys cumulative dynamic weariness; WLC `n="q"` `לִגְאֵיוֹנִים` verified | **NO EDIT** (no churn needed) |
| `124:7` | `OLV`/`ODV` | Potential echo of “snare is broken, and we have escaped”; sg. `trapper’s net` vs. pl. `fowlers` | MT `מִפַּח יוֹקְשִׁים הַפַּח נִשְׁבָּר וַאֲנַחְנוּ נִמְלָטְנוּ`; `OLV` uses `slipped away` / `snare is shattered` (differentiated); `ODV` dynamic | **NO EDIT** |
| `125:4` | `OLV` | Potential echo of ESV/NASB; `in heart` vs. `in their hearts` | MT `וְלִישָׁרִים בְּלִבּוֹתָם` (Swete `124:4` sg. `τῇ καρδίᾳ`); `OAV` retains `in their hearts!`, `OLV` breaks verbatim echo | **NO EDIT** |
| `126:2` | `OLV` | `declared to one another` vs. `among the nations` | MT `יֹאמְרוּ בַגּוֹיִם`; idiomatic literary rendering of international talk | **NO EDIT** |
| `126:6` | `OAV`/`OLV` | `trail [pouch] of seed` / `measure of seed` | MT `מֶשֶׁךְ־הַזָּרַע` (`H4901`, `BDB מֶשֶׁךְ I`); transparent in `OAV` & noted | **NO EDIT** |
| `127:1` | `OLV` | Opening `Unless Yahweh builds a house` echo check | Cola 2 & 4 fully original (`exhaust themselves to no avail`, `sentinel keeps vigil to no avail`) | **NO EDIT** |
| `127:2` | `ODV` | Sg. `יְדִידוֹ` vs. `those he loves` | MT collective sg. `לִידִידוֹ`; Swete `126:2` pl. `τοῖς ἀγαπητοῖς αὐτοῦ`; `OAV`/`OLV` keep sg. | **NO EDIT** |
| `127:5` | All | Antecedent of `They` in L2 | MT `3mp` `לֹא־יֵבֹשׁוּ ... יְדַבְּרוּ` (father + sons; Swete sg. `οὐ καταισχυνθήσεται`) | **NO EDIT** |
| `128:5` | `ODV` | Refrain drift `on you` vs. `134:3` `upon you` | Identical MT `יְבָרֶכְךָ יְהוָה מִצִּיּוֹן` in `128:5` & `134:3` | **FIXED → `upon you`** |
| `129:6` | `OAV` | `before one pulls [it] up, withers—` | MT `שֶׁקַּדְמַת שָׁלַף יָבֵשׁ`; matches Swete `πρὸ τοῦ ἐκσπασθῆναι ἐξηράνθη` | **NO EDIT** |
| `129:8` | `OLV`/`ODV` | Echo check on harvest blessing | Already de-echoed in P2B (`come upon you` / `Yahweh’s name` / `give you our blessing`) | **NO EDIT** |
| `130:4` | `OLV`/`ODV` | `For` (`OAV`) vs. `Yet` (`OLV`/`ODV`) | MT `כִּי` (adversative/explanatory pivot after v. 3); `OAV` literal, `OLV`/`ODV` idiomatic | **NO EDIT** |
| `130:7` | `OLV` | Awkward collocation `for with Yahweh belongs steadfast love,` | MT `כִּי־עִם־יְהוָה הַחֶסֶד` (paired with `עִמּוֹ` in L3 and `עִמְּךָ` in `130:4`) | **FIXED → `for with Yahweh abides steadfast love,`** |
| `132:6` | All | Pronoun `it` vs. `the ark` | MT `3fs` suffixes `שְׁמַעֲנוּהָ` / `מְצָאנוּהָ` (ark named in `v. 8`); `OAV`/`OLV` keep `it`, `ODV` clarifies `the ark` | **NO EDIT** |
| `132:7` | `OAV`/`OLV` | Pl. `dwelling-places` vs. sg. `dwelling place` | MT pl. `לְמִשְׁכְּנוֹתָיו` (poetic plural of majesty, cf. `132:5` `OAV` `[lit. dwellings]`) | **NO EDIT** |
| `133:2–3` | `ODV` | `trickling down` vs. `falling` | MT `יֹרֵד` (3×); `OAV` `running-down`/`runs-down`, `OLV` `flowing down`/`descending`, `ODV` natural variation | **NO EDIT** |
| `134:1–3` | All | `by nights` (pl.) vs. `throughout the night`; `2mp` → `2ms` | MT `בַּלֵּילוֹת` (pl.), `134:1–2` `2mp` → `134:3` `2ms` `יְבָרֶכְךָ` (singular priestly blessing!) | **NO EDIT** |

---

## 4. Hard Locks, Cross-Corpus Continuity & Hygiene Certification

| Hard Lock / Check | Expected | Verified Result | Status |
|---|---|---|---|
| Prose / Poetry split | `prose=0, poetry=101` | **`prose=0, poetry=101`** (all `15` Cat B `v.1` headings poetic) | PASS |
| All `15` Cat B `v.1` superscriptions | Harmonized per tier; `121:1` `לְ` distinct; `122/124/131/133` *of David*; `127` *of Solomon* | Verified `15/15`, zero collisions | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `51 / 51 / 51`, `0` all-caps `LORD` | **`51 / 51 / 51`**, `0` `LORD` | PASS |
| `H3069` | `0` | **`0`** | PASS |
| `H3050` (`Yah`) | `2` (`122:4, 130:3`) | **`2`** (`122:4, 130:3`) | PASS |
| Masoretic `K/Q` | `2/2` (`126:4, 129:3`) + `123:4` `n="q"` | **`2/2`**, `123:4` `n="q"` intact | PASS |
| False `Sp2fs` (`120:3, 128:2, 132:11–12`) | Kept `2ms` | Verified `4/4` `2ms` | PASS |
| Genuine `2fs` (`122:2, 6–9` [6×]) | Kept `2fs` (Jerusalem) | Verified `6/6` `2fs` | PASS |
| `132:11–12` `OAV` lock | `upon [a] throne for you` | **Intact verbatim** in both `132:11` and `132:12` | PASS |
| `132:8–10` ↔ `2CH 6:41–42` | Accurate parallels & real MT variants honored | Verified directly against `translations/ot/2CH/ch_06.json` | PASS |
| Pass 2A preservation | `24/24` verbatim | **`24/24` verbatim** (`0` regressions) | PASS |
| Refrain parity (`121:2/124:8/134:3`; `121:8/125:2/131:3`; `125:5/128:6`; `128:5/134:3`; `130:7/131:3`; `124:1–2`; `129:1–2`) | Exact per tier | **100% exact** (incl. `128:5/134:3` `ODV` fix!) | PASS |
| Vocative `O` / `shall` / `unto` / `lest` / archaisms | `0` | **`0`** | PASS |
| `ODV` contractions (possessives OK) | `0` | **`0`** | PASS |
| Tier collisions (full & line-level) | `0` | **`0`** | PASS |
| Straight ASCII quotes (`'` / `"`) | `0` | **`0`** | PASS |
| Balanced curly quotes (`“`/`”`, `‘`/`’`) | `100%` | `OAV 11/11`, `OLV 11/11`, `ODV 11/11`; `NOTE` balanced (`133:2` has plural possessive `pilgrims’` + quoted `‘ascents’`) | PASS |
| `[...]` brackets in `OLV` / `ODV` | `0` | **`0`** | PASS |
| Markdown `*` / `_` (`OAV`/`OLV`/`ODV`/`NOTE`) | `0` | **`0`** | PASS |
| Doubled words | `0` | **`0`** | PASS |
| Unicode NFC | `100%` | **`100%`** | PASS |
| Line parity (`OAV` = `OLV` = `ODV`) | `101/101` | **`101/101`** | PASS |
| `"auditor_model"` final stamp | `15/15` | **`15/15`** (`Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`) | PASS |

---

## 5. Final Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(120, 135))`
```python
{'book': 'PSA', 'chapters': 15, 'verses': 101,
 'issues': [], 'warnings': [], 'info': [],
 'h3068': 51, 'h3069': 0, 'h3050': 2,
 'oav_yhwh': 51, 'olv_yahweh': 51, 'odv_yahweh': 51,
 'poetry': 101, 'sheol_ok': 0,
 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2,
 'auditor_ok': 15}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch = 120..134`)
```text
ch_120: ([], [])  ch_121: ([], [])  ch_122: ([], [])  ch_123: ([], [])  ch_124: ([], [])
ch_125: ([], [])  ch_126: ([], [])  ch_127: ([], [])  ch_128: ([], [])  ch_129: ([], [])
ch_130: ([], [])  ch_131: ([], [])  ch_132: ([], [])  ch_133: ([], [])  ch_134: ([], [])
Clean chapters: 15/15
```
