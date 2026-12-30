# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 1–5

- **Scope:** `JOB 1:1–5:27` (`109` verses, `1,112` WLC/OSHB tokens; `ch_01.json`–`ch_05.json`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Base & Secondary Witnesses Verified:** WLC/OSHB (`sources/morphhb/wlc/*.xml`), BDB/Strong’s, Swete `LXX-B` (`data/ot/JOB/ch_01..05.json`), *DJD VI* (`4Q157` bounds)
- **Model Metadata:** `translator_model` preserved (`"Gemini Neon (XHigh)"`); **`auditor_model` left `""`** for Pass 3 across all 5 chapters.
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`([], [])`** for chapters 1, 2, 3, 4, and 5.

---

## 1. Hard-Lock Verification Matrix

| Check | Expected | Verified | Status |
|---|---|---|:---:|
| Verse / token totals | `109` vv / `1,112` tok | `22/345` + `13/209` + `26/204` + `21/149` + `27/205` = `109` vv / `1,112` tok | PASS |
| Prose vs. poetry | Prose `1:1–2:13` (incl. `1:21`), `3:1–2`, `4:1` (`38` vv, `0` `\n`); Poetry `3:3–26`, `4:2–21`, `5:1–27` (`71` vv, 3-tier line parity, `≥2` lines) | `38` prose / `71` poetry, exact 3-tier line-count parity, `0` `\n` in prose | PASS |
| `H3068` (`יְהוָה`) | `18×` (`10` ch. 1, `8` ch. 2, `0` ch. 3–5); `YHWH` in OAV, `Yahweh` in OLV/ODV, `0` `LORD` | Exact `18/18` per-verse match; `0` `LORD` | PASS |
| `H433` (`אֱלוֹהַּ`) | `5×` (`3:4, 23; 4:9, 17; 5:17`) | Verified `5×` (WLC OT total: `60`, Job: `41` [68.3%]) | PASS |
| `H7706` (`שַׁדַּי`) | `1×` (`5:17`) | Verified `1×` (WLC OT total: `48`, Job: `31`) | PASS |
| `H410` (`אֵל`) / `H430` (`אֱלֹהִים`) | `H410`: `1×` (`5:8`); `H430`: `12×` (`11` ch. 1–2 + `5:8`) | Verified (`H410` `56×` in Job; `H430` `5:8` paired) | PASS |
| `H7854` (`הַשָּׂטָן`) | `14×` (`1:6–2:7`, `7` ch. 1 + `7` ch. 2) | Verified `14×`, definite-article office title noted | PASS |
| Masoretic *Ketiv/Qere* | `5/5` (`1:4, 1:10, 1:21, 2:7, 5:18`) | All `5/5` follow *Qere* in primary tiers; notes cite both *Ketiv* and *Qere* | PASS |
| `בָּרַךְ` euphemism | `1:5, 11; 2:5, 9` (`bless [curse]` OAV; `curse` OLV/ODV) | Verified `4/4` euphemisms + genuine `bless` at `1:10, 21` | PASS |
| `2:9 [1]–[5]` LXX expansion | Notes-only, never inserted into primary tiers | Verified notes-only; word counts corrected (see §2) | PASS |
| `3:8` *Leviathan* | Transliterated `Leviathan` across all 3 tiers | Verified | PASS |
| `Sp2fs` false pausal mis-tags | `6×` (`1:15, 16, 17, 19; 5:23, 27`) | All `6×` correctly rendered 2ms addressing Job and noted | PASS |
| `4Q157` (`4QtgJob`) extant bounds | `3:5–9; 4:16–5:4` only | Verified (`0` Hebrew DSS cited for chs. 1–5) | PASS |
| Swete `LXX-B` quoted Greek | 100% verbatim against `data/ot/JOB/ch_01..05.json` | **`0` mismatches, `0` accent/case diffs** after §2 edits | PASS |
| Hygiene & formatting | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in OLV/ODV, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, `word_ratio` ∈ `[0.85, 4.20]` | Verified clean across all `109` vv, `3` tiers, and `exegetical_note`s (chapter-level quote depth strictly balanced, max depth `1`) | PASS |

*(Note: 3 flagged single-quote counts in `1:4`, `2:13`, and `4:7` notes are legitimate plural possessives: `siblings’`, `friends’`, `friends’`. All multi-verse double-quote traces — `1:9–11`, `1:14–15`, `1:18–19`, `2:4–5`, `4:17–21` — balance cleanly within each chapter.)*

---

## 2. Itemized Surgical Edits Applied (`17` Fixes Across `ch_01.json`–`ch_05.json`)

### Substantive Fidelity, Factual & Literary Fixes (`6`)
1. **`JOB 2:9` (`exegetical_note`):** Corrected two inaccurate word counts — MT wife’s speech has **`six`** spoken Hebrew words (not `seven`; `9` tokens in whole verse), and Swete `LXX-B` `2:9 [1]–[5]` contains **`80`** Greek words (`11+24+9+28+8`, within a `93`-word verse), not `98`.
2. **`JOB 2:10` (`exegetical_note`):** Corrected overbroad claim that `תְּדַבֵּרִי` is the *“sole genuine second-person feminine singular verbal form in the Book of Job.”* WLC `Job.xml` also contains genuine 2fs jussive `תְּכַסִּי` at **`16:18`** (addressing feminine `אֶרֶץ`, *earth*) and Ketiv `שבי` at **`6:29`**. Refined to *“sole genuine second-person feminine singular verbal form addressed to a human speaker in the Book of Job (cf. `תְּכַסִּי` in 16:18 addressing feminine `אֶרֶץ`, ‘earth,’ and Ketiv `שבי` in 6:29).”*
3. **`JOB 2:12` (`dynamic`):** Fixed negation softening on `וְלֹא הִכִּירֻהוּ` (`“could hardly recognize him”` → **`“did not recognize him”`**).
4. **`JOB 3:17` (`literary`):** Replaced verbatim KJV echo *“cease from troubling”* with **`“cease from turmoil,”`**, matching `H7267` `רֹגֶז` and strengthening the *Leitwort* tie to `3:26` (*“yet turmoil comes!”*).
5. **`JOB 3:18` (`exegetical_note`):** Tempered unsupported graphic-misreading claim (*“misread `אֲסִירִים` as `עוֹלָמִים`”*) to accurately state *“renders `אֲסִירִים` as `οἱ αἰώνιοι` (‘the eternal ones / those of old,’ either paraphrasing the long-imprisoned dead or reflecting a variant linked to `עוֹלָם`) and `φορολόγου` (‘tax-collector’).”*
6. **`JOB 5:7` (`exegetical_note`):** Fixed misquoted Swete Greek phrase (`νεοσσοὶ γυπός` → verbatim **`νεοσσοὶ δὲ γυπὸς`**).

### Apparatus Precision & Verbatim Swete Alignment (`11`)
7. **`JOB 1:5` (`exegetical_note`):** Added brief clarification on `בָנַי` (*‘my sons,’* H1121, understood inclusively of all ten children who feasted together, cf. vv. 4, 13, 18–19).
8. **`JOB 1:6` (`exegetical_note`):** Aligned `ὁ κύριος` → **`τοῦ κυρίου`** (matching Swete `1:6` `ἐνώπιον τοῦ κυρίου`).
9. **`JOB 1:9` (`exegetical_note`):** Aligned `δωρεάν` → **`δωρεὰν`**.
10. **`JOB 1:17` (`exegetical_note`):** Aligned `οἱ ἱππεῖς` → **`Οἱ ἱππεῖς`**.
11. **`JOB 1:22` (`exegetical_note`):** Aligned `ἥμαρτεν Ἰώβ` → **`ἥμαρτεν Ἰὼβ`**.
12. **`JOB 2:13` (`exegetical_note`):** Aligned `τὴν πληγήν` → **`τὴν πληγὴν`**.
13. **`JOB 3:19` (`exegetical_note`):** Aligned `δεδοικώς` → **`δεδοικὼς`**.
14. **`JOB 4:16` (`exegetical_note`):** Aligned `οὐκ ἦν μορφή` → **`οὐκ ἦν μορφὴ`**.
15. **`JOB 5:1` (`exegetical_note`):** Added English versification: `Ps 89:6, 8` → **`Ps 89:6, 8 [Eng. 89:5, 7]`**.
16. **`JOB 5:16` (`exegetical_note`):** Tightened *“echoed verbatim in Ps 107:42!”* → **`“echoed nearly verbatim in Ps 107:42!”`** (`Ps 107:42` reads `וְכָל־עַוְלָה` vs. `Job 5:16` `וְעֹלָתָה`).
17. **`JOB 5:20` (`exegetical_note`):** Aligned `ῥύσεται` → **`ῥύσεταί`** (enclitic acute before `σε`).

---

## 3. Programmatically Verified Note Claims (WLC XML Corpus-Wide)

- **Hapaxes (`OT=1`):** `גָּרַד` (`H1623`, `2:8`), `נְהָרָה` (`H5105`, `3:4`), `כִּמְרִיר` (`H3650`, `3:5`), `נָתַע` (`H5421`, `4:10`), `תָּהֳלָה` (`H8417`, `4:18`), `עֹרֶם` (`H6193`, `5:13`).
- **Rare distributions:** `תֻּמָּה` (`H8538`, `5×` OT: Job `2:3, 9; 27:5; 31:6`, Prov `11:3`), `גַּלְמוּד` (`H1565`, `4×` OT: Job `3:7; 15:34; 30:3`, Isa `49:21`), `שֵׁמֶץ` (`H8102`, `2×` OT: Job `4:12; 26:14`), `צַמִּים` (`H6782`, `2×` OT: Job `5:5; 18:9`), `כָּפָן` (`H3720`, `2×` OT: Job `5:22; 30:3`), `כֶּלַח` (`H3624`, `2×` OT: Job `5:26; 30:2`), `תּוּשִׁיָּה` (`H8454`, `12×` OT: `6×` Job, `4×` Prov, Isa `28:29`, Mic `6:9`).
- **Job-level counts:** `גָּוַע` (`H1478`, `8×`), `עָמָל` (`H5999`, `8×`), `יֶשַׁע` (`H3468`, `2×`: `5:4, 11`), `אַשְׁרֵי` (`H835`, `1×`: `5:17`), `H433` (`41×` in Job / `60` OT in WLC), `H7706` (`31×` / `48`), `H410` (`56×` / `245`), `H3068` (`32×` / `6,521`).
- **Cross-references:** `JOB 41:10 [Eng. 41:18]` contains `עַפְעַפֵּי־שָׁחַר` (`H6079+H7837`); `JOB 42:11` K/Q `אחיתיו`/`אַחְיוֹתָיו` matches `1:4`; `JOB 15:15` confirms `קְדֹשָׁיו`.

---

## 4. Upstream Brief Errata Flagged (Not Edited Here)
- **`brief_JOB.md` §2.D:** lists `JOB 2:9 [1]–[5]` as `98` Greek words (actual: `80` words inside `[1]–[5]`, `84` spoken Greek words, `93` words in full `LXX-B` verse `2:9`).
- **`brief_JOB.md` §1:** lists `H433` OT denominator as `59` (WLC/OSHB XML tags `60` total; Job count `41` is exact).
- **`brief_JOB.md` §1 per-chapter table vs. `JOB 5:8`:** `5:8` contains **both** `H410` (`אֵל`) and `H430` (`אֱלֹהִים`); source counts are exact (`H410=1, H430=1` in ch. 5).

---

## 5. Final Sign-Off
All five chapters (`JOB 1–5`) pass `export_bible.audit_ot_chapter` with **`([], [])`**, maintain `auditor_model == ""`, satisfy every Charter v2.0 hard lock, and achieve 100% verbatim Swete `LXX-B` Greek fidelity. Ready for **Pass 3**.
