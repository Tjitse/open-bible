# Pass 2A Fidelity & Lexical Audit Report — 2 Kings (`2KI`) Chapters 5–8

- **Scope:** `json/ot/2KI/ch_05.json` – `ch_08.json` (`109` prose verses, `1,940` WLC tokens)
- **Sources Cross-Checked:** WLC/OSHB (`data/ot/2KI/ch_05..08.json`, `sources/morphhb/wlc/2Kgs.xml`), Swete LXX (`4 Kingdoms`, Codex Vaticanus `[B]`, *kaige* recension), `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`, `CHARTER.md` v2.0, plus parallel `2CH 21:5, 7, 9, 20`, `2KI 9:29`, `1KI 19:15; 22:36, 48`, `EXO 22:13–14`
- **Status:** `auditor_model` intentionally left `""` for Pass 3 stamping.

---

## 1. Hard-Lock Verification Summary

| Lock | Required | Verified (`ch 5–8`) | Status |
|---|---|---|---|
| **Verses / Prose Lock** | `109` vv, `is_poetry: false`, `0` `\n` | `ch 5: 27`, `ch 6: 33`, `ch 7: 20`, `ch 8: 29` = `109` vv; `0` poetry, `0` `\n` | PASS |
| **Divine Name (`H3068`)** | `27` (`5:7`, `6:8`, `7:5`, `8:7`); `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD` | Exact per-verse match across all 3 tiers (`27/27`), `0` `LORD` | PASS |
| **`H3069`** | `0` | `0` across all 4 chapters | PASS |
| **Standalone `H136` (`7:6`)** | `1` (`7:6` `אֲדֹנָי` → `Lord` across all 3 tiers) | `1/1` (`Lord` in `OAV`/`OLV`/`ODV`) | PASS |
| **`tzaraat` (`H6883`/`H6879`)** | `8` vv / `9` tok (`5:1, 3, 6, 7, 11, 27 [2×]; 7:3, 8`); `0` `leprosy|leper|lepers|leprous` | `8` vv / `9` tok strictly `skin disease` across all 3 tiers; **`0` matches** for `leprosy|leper|lepers|leprous` | PASS |
| ***Ketiv/Qere* (`12/12`)** | `5:9, 12, 18 [kĕtîb wĕlōʾ qĕrê], 25; 6:10, 25 [full חרייונים / דִּבְיוֹנִים]; 7:12, 13, 15; 8:1, 10 [לא/לוֹ], 17` | All `12/12` follow Qere in primary tiers and document both Ketiv & Qere in `exegetical_note` (including full `חרייונים` at `6:25` and `נא`/empty at `5:18`) | PASS |
| **OSHB Traps** | `6:7` false `Sp2fs` (pausal `2ms`); `6:27–29; 8:1` genuine `2fs`; `7:2, 17, 19` `H7991` = *royal officer*; `5:13` genuine adverbial `אַף` (`H637`) | All verified and faithfully translated; raw tags (`Sp2fs`, `Sp3mp`) scrubbed from public notes | PASS |
| **Strict `6Q4` (`6QpapKgs`) DSS Bounds** | `5:26; 6:32; 7:8–10, 20; 8:1–5` ONLY (zero `4Q54`/`5Q2`) | Verified across all 4 chapters (chapter overviews in `5:1, 6:1, 7:1, 8:1` cite only those exact bounds; `0` `4Q54`/`5Q2`) | PASS |
| **Typography & Note Hygiene** | `0` ASCII quotes, balanced curly quotes, `0` `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` doubled words, `0` internal filenames/raw tags | `0` issues remaining across all 4 files | PASS |

---

## 2. Itemized Surgical Edits Applied (`21` Edits Across `19` Verses)

### Chapter 5 (`ch_05.json` — `7` verses edited)
1. **`5:4` (`dynamic`):** `"reported every word that the girl from Israel had spoken."` → `"reported what the girl from Israel had said."` *(Removes unattested `"every word"` exaggeration of `כָּזֹאת וְכָזֹאת`.)*
2. **`5:5` (`dynamic`, `exegetical_note`):** `"ten sets of festive clothing."` → `"ten sets of clothing."` *(Removes unattested `"festive"`.)* Clarified Swete note: `"adding πρὸς Ναιμάν"` → `"introducing the king’s speech with πρὸς Ναιμάν ‘to Naaman’"`.
3. **`5:8` (`dynamic`):** `"that there is a true prophet in Israel."` → `"that there is a prophet in Israel."` *(Removes unattested `"true"`.)*
4. **`5:14` (`dynamic`):** `"Instantly his flesh was restored like the skin of a young child, and he was completely clean."` → `"His flesh was restored like the flesh of a young child, and he was clean."` *(Removes unattested `"Instantly"`/`"completely"` and aligns second `בָּשָׂר` with locked `flesh`.)*
5. **`5:20` (`exegetical_note`):** `"prophetic perfect with oath particle כִּי־אִם־רַצְתִּי"` → `"asseverative perfect with oath particle כִּי־אִם־רַצְתִּי"` *(Fixes grammatical category.)*
6. **`5:24` (`dynamic`):** `"When they reached the hill,"` → `"When he reached the hill,"` *(Matches MT singular `וַיָּבֹא` rather than Swete plural `ἦλθον`.)*
7. **`5:27` (`exegetical_note`):** `"Double HARD LOCK on H6883 ... and H6879 ...: strictly rendered"` → `"Two key terms — H6883 ... and H6879 ... — strictly rendered"` *(Scrubs internal all-caps phrasing.)*

### Chapter 6 (`ch_06.json` — `8` verses edited)
1. **`6:1` (`exegetical_note`):** `"vs 1 false pausal 2ms tag (v. 7)"` → `"vs 1 pausal 2ms form (v. 7)"` *(Scrubs internal tag phrasing.)*
2. **`6:5` (`exegetical_note`):** `"into debt-bondage (Exod 22:14–15; compare 2 Kgs 4:1)"` → `"into debt (Exod 22:14–15 [MT 22:13–14]) or even debt-bondage (compare 2 Kgs 4:1)"` *(Exod 22:14–15 mandates restitution, not bondage directly.)*
3. **`6:7` (`exegetical_note`):** `"MORPHOLOGICAL OVERRIDE:"` → `"Grammatical note:"` *(Aligns with public style of `ch_04.json`.)*
4. **`6:10` (`literary`):** `"sent scouts to the place"` → `"sent men to the place"` *(Conservative formal equivalence for elliptical `וַיִּשְׁלַח`.)*
5. **`6:16` (`exegetical_note`):** `"(H853 + Sp3mp)"` → `"(H853 with third-person masculine plural suffix)"` *(Removes raw OSHB tag `Sp3mp`.)*
6. **`6:27` (`exegetical_note`):** `"Both Sp2fs suffixes"` → `"Both second-person feminine singular suffixes"` *(Removes raw OSHB tag `Sp2fs`.)*
7. **`6:28` (`exegetical_note`):** `"Both Sp2fs tokens"` → `"Both second-person feminine singular forms"` *(Removes raw OSHB tag `Sp2fs`.)*
8. **`6:32` (`dynamic`):** `"with the elders of Israel."` → `"with the elders."` *(Removes unattested `"of Israel"`.)*

### Chapter 7 (`ch_07.json` — `3` verses edited)
1. **`7:3` (`exegetical_note`):** `"HARD LOCK on H6879"` → `"Key lexical lock on H6879"` *(Scrubs internal all-caps phrasing.)*
2. **`7:4` (`exegetical_note`):** `"Contrast the contrasting Hiphil/Piel pair יְחַיֻּנוּ (‘if they keep us alive’) vs יְמִיתֻנוּ (‘if they put us to death’)."` → `"Note the contrasting Piel/Hiphil pair יְחַיֻּנוּ (‘if they keep us alive’) vs יְמִיתֻנוּ (‘if they put us to death’)."` *(Fixes doubled root AND reversed verb stems: `יְחַיֻּנוּ` is `HVpi3mp/Sp1cp` Piel; `יְמִיתֻנוּ` is `HVhi3mp/Sp1cp` Hiphil.)*
3. **`7:8` (`exegetical_note`):** `"HARD LOCK on H6879"` → `"Key lexical lock on H6879"`; `"Rapid chain of fourteen wayyiqtol verbs"` → `"Rapid chain of twelve wayyiqtol verbs"` *(Verified exact count: `12` `wayyiqtol` verbs in WLC/morphhb.)*

### Chapter 8 (`ch_08.json` — `1` verse edited)
1. **`8:17` (`exegetical_note`):** `"reads τεσσεράκοντα ἔτη (‘forty years’!) instead of MT’s eight years (matching parallel 2 Chr 21:5, 20)."` → `"reads τεσσεράκοντα ἔτη (‘forty years’!) instead of MT’s eight years (whereas parallel 2 Chr 21:5, 20 agrees with MT in both Hebrew and Greek at eight years; forty was Jehoram’s age at death)."` *(Fixes major factual reversal verified against `data/ot/2CH/ch_21.json`.)*

---

## 3. Mandatory Verification Output

```text
5 ([], [])
6 ([], [])
7 ([], [])
8 ([], [])
```

Post-edit automated sweep:
```text
CH 5: vv=27 auditor_model='' H3068=7 H3069=0 H136=0 tz=6vv/7tok KQ=4 lepro=0 issues=[]
CH 6: vv=33 auditor_model='' H3068=8 H3069=0 H136=0 tz=0vv/0tok KQ=2 lepro=0 issues=[]
CH 7: vv=20 auditor_model='' H3068=5 H3069=0 H136=1 tz=2vv/2tok KQ=3 lepro=0 issues=[]
CH 8: vv=29 auditor_model='' H3068=7 H3069=0 H136=0 tz=0vv/0tok KQ=3 lepro=0 issues=[]
TOTAL: vv=109 H3068=27 H3069=0 H136=1 tz=8vv/9tok KQ=12 lepro=0
```
