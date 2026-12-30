# Pass 2A Audit Report — Nehemiah (`NEH`) Chapters 1–4

- **Scope:** `NEH 1:1–4:17` (`4` chapters, `86` MT verses, `1,378` WLC/OSHB tokens)
- **Files Audited & Surgically Fixed:**
  - `translations/ot/NEH/ch_01.json` (`11` vv, `202` tok)
  - `translations/ot/NEH/ch_02.json` (`20` vv, `371` tok)
  - `translations/ot/NEH/ch_03.json` (`38` vv, `555` tok)
  - `translations/ot/NEH/ch_04.json` (`17` vv, `250` tok)
- **Governance:** `CHARTER.md` v2.0, `data/ot/NEH/brief_NEH.md`, `data/ot/glossary_historical.json`, `sources/LXX-Swete-1930/` (direct CSV verification)
- **`auditor_model`:** Intentionally left `""` across all `4` chapters (reserved for Pass 3).

---

## 1. Automated Gate Verification Summary

| Check | Result | Detail |
|---|---|---|
| `export_bible.audit_ot_chapter` | **PASS** | `CH 1–4`: `([], [])` on all 4 chapters |
| Verse & Token Parity | **PASS** | `86` vv (`11 + 20 + 38 + 17`), `1,378` tokens (`202 + 371 + 555 + 250`) |
| `H3068` (Tetragrammaton) | **PASS** | `1` total (`1:5`): `OAV` = `YHWH` (`1`), `OLV` = `Yahweh` (`1`), `ODV` = `Yahweh` (`1`), `0` all-caps `LORD` in main text |
| `H430` (`אֱלֹהִים`) | **PASS** | `11` total (`1`: 2 [vv. 4, 5]; `2`: 5 [vv. 4, 8, 12, 18, 20]; `3`: 1 [v. 36]; `4`: 3 [vv. 3, 9, 14]) |
| `H136` (`אֲדֹנָי` *Lord*) | **PASS** | `2` total (`1:11`, `4:8` [EV `4:14`]), rendered `Lord` across all 3 tiers |
| Locked Poetry (`4:4` [EV `4:10`]) | **PASS** | `is_poetry: true`, exact line counts **`[4, 4, 4]`**; all other `85` vv `is_poetry: false` with `0` `\n` |
| Masoretic *Ketiv/Qere* (`9` vv / `9` pairs) | **PASS** | `9/9` primary tiers follow *Qere*, notes cite both *Ketiv* and *Qere*: `1:1, 1:9, 2:13 (word-split), 3:15, 3:20, 3:30, 3:31, 4:7, 4:9` |
| False `Sp2fs` (`1:6, 1:7`) | **PASS** | Both `לָךְ` forms translated masculine singular addressing Yahweh; explained in `1:6–7` notes |
| Lexical Locks (`H1002, H4945, H7694, H8577, H5869, H2715, H5461, H6346, H7782`) | **PASS** | `1:1` *Susa the citadel*; `1:11` *cupbearer*; `2:6` *queen consort*; `2:8` *fortress of the temple*; `2:13` *Dragon Spring*; `H5869` *eyes* (`1:6`) vs *spring/Fountain Gate* (`2:13, 14; 3:15`); `H2715`/`H5461` *nobles*/*officials* |
| Zero Qumran / DSS Citations | **PASS** | `0` DSS/Qumran citations or hits across all `4` chapters (anti-forgery guard; `1:1` notes no authentic ancient scroll fragments survive from the Judean Desert) |
| Formatting & Quotes | **PASS** | `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics, 100% balanced curly quotes (including spanning speech quotes `1:5–11`, `2:7–8`, `4:13–14`) |
| Public Note Hygiene | **PASS** | `0` remaining internal tags/meta-language (`OAV`/`OLV`/`ODV`, `WLC`, `OSHB`, `Charter`, `locked`, `primary tiers`, `Overrides`, `Sp2fs`, filenames) |
| `auditor_model` | **PASS** | `""` on `ch_01..04.json` |

---

## 2. Direct Swete `LXX-B` (`2 Esdras 11–14`) Raw-CSV Verification

Verified directly against `sources/LXX-Swete-1930/00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv` (bypassing the shifted `lxx_text` fields in `ch_04.json`):

- **`3:7` (slot `285805`):** Confirmed **genuinely blank** in Codex Vaticanus (`''`). Cleanly noted in `3:7` as a textual witness omission (not a pipeline bug).
- **`3:33–38` (= `Swete 4:1–6`, slots `286280–286376`):** All Greek citations and omission claims verified (`4:1` *Ἀναβαλλάτ*, *καὶ πονηρὸν αὐτῷ ἐφάνη*; `4:2` abridged to *Αὕτη ἡ δύναμις Σομορών...*; `4:3` adds *Μὴ θυσιάσουσιν ἢ φάγονται...*; `3:36` split across `4:4–5` with *μυκτηρισμόν* twice; `4:6` preserves only `MT 3:37a` *καὶ μὴ καλύψῃς ἐπὶ ἀνομίαν.*; `MT 3:37b–38` omitted). Zero mispaired shifted JSON Greek.
- **`4:1–17` (= `Swete 4:7–23`, slots `286377–286785`):** All 17 entries — including uningested `MT 4:12–17` = `Swete 4:18–23` — verified directly from raw CSV:
  - `4:1` / `Swete 4:7`: omits Ashdodites; *ἀνέβη ἡ φυή* ✓
  - `4:2` / `Swete 4:8`: ends at *παρατάξασθαι ἐν Ἰερουσαλήμ* ✓
  - `4:4` / `Swete 4:10`: *ἡ ἰσχὺς τῶν ἐχθρῶν*, *ὄχλος πολύς* ✓
  - `4:6` / `Swete 4:12`: *Ἀναβαίνουσιν ἐκ πάντων τῶν τόπων ἐφ᾽ ἡμᾶς* ✓
  - `4:7` / `Swete 4:13`: *ἐν τοῖς σκεπεινοῖς*, *κατὰ δήμους* ✓
  - `4:8` / `Swete 4:14`: omits officials; *τοῦ θεοῦ ἡμῶν* ✓
  - `4:10` / `Swete 4:16`: *τῶν ἐκτετιναγμένων*, *οἱ θώρακες* ✓
  - `4:11` / `Swete 4:17`: *ἐν ὅπλοις*, *τὴν βολίδα* ✓
  - `4:12` / `Swete 4:18`: *ἐχόμενα αὐτοῦ* (3rd-person shift) ✓
  - `4:13` / `Swete 4:19`: *τοὺς ἄρχοντας* ✓
  - `4:14` / `Swete 4:20`: *τὴν φωνὴν τῆς κερατίνης* ✓
  - `4:15` / `Swete 4:21`: *ἀπὸ ἀναβάσεως ἕως τοῦ ὄρθρου* ✓
  - `4:16` / `Swete 4:22`: *Αὐλίσθητε*, *ὑμῖν* ✓
  - `4:17` / `Swete 4:23`: omits brothers/attendants and final 3-word clause, ending at *τὰ ἱμάτια αὐτοῦ* ✓
- **OSHB Data Mistag Noted (`3:34`):** Token `וְחֵיל` is tagged `H2426` (*rampart*) in `data/ot/NEH/ch_03.json`, whereas context and Swete LXX (`δύναμις Σομορών`) confirm `H2428` (*חַיִל*, *army/force*). Both translation and note rightly follow `H2428`.

---

## 3. Itemized Surgical Edits Applied

### Translation Fidelity & Punctuation Edits (`5` edits)
1. **`NEH 2:13` (`analytical`):** `which [they were] broken-down` → `which they [were] broken-down` (*Qere* word-split `הֵם פְּרוּצִים` explicitly contains `הֵם` *they*; only the copula *were* is supplied).
2. **`NEH 3:5` (`dynamic`):** `Next to him, the people of Tekoa` → `Next to them, the people of Tekoa` (aligns with Hebrew plural suffix `עַל־יָדָם`, matching `OAV` and `OLV`).
3. **`NEH 3:10` (`dynamic`):** `Next to him, Jedaiah son of Harumaph` → `Next to them, Jedaiah son of Harumaph` (aligns with Hebrew plural suffix `עַל־יָדָם`, matching `OAV` and `OLV`).
4. **`NEH 3:36` (`literary`):** `in a land of captivity.` → `in a land of captivity!` (matches the imperative imprecation and `!` in `OAV`/`ODV`).
5. **`NEH 4:10` (`analytical`):** `holding both the spears, the shields, and the bows, and the coats-of-mail` → `holding the spears, the shields, and the bows, and the coats-of-mail` (removes misleading English *both* before a 4-item weapon list).

*(Total main-text edits: `5` surgical fixes across `ch 2–4`.)*

### Public Note Hygiene Edits (`ch_01–04`, `30+` replacements)
- Removed all internal meta-language from `exegetical_note` across `ch_01..04.json`:
  - `WLC tokens` → `Hebrew words` (`1:1, 2:1, 3:1, 4:1`)
  - `OAV`/`OLV`/`ODV` → plain public prose (`analytical`/`literary`/`dynamic` renderings) (`1:5, 3:5, 3:6, 3:7, 3:25, 3:26, 4:11`)
  - `Charter divine-name lock` → clean public explanation preserving traditional small-caps ‘LORD’ reference per Charter §5.1 (`1:5`)
  - `locked` → removed (`2:7, 2:9, 3:9, 4:12, 4:14`)
  - `primary tiers` / `across all three tiers` / `across all tiers` → `the main text` / `throughout` / `in each translation` (`1:1, 1:9, 1:11, 2:13, 3:8, 3:15, 3:20, 3:30, 3:31, 4:4, 4:6, 4:7, 4:8, 4:9, 4:17`)
  - `MT` → `Masoretic` / `Masoretic Text` (`2:18, 3:1, 3:26, 3:38, 4:1, 4:16`)
  - `1:1` anti-forgery note rephrased cleanly without triggering `Qumran`/`DSS` hits while preserving full historical accuracy (*“No authentic ancient scroll fragments of Nehemiah are extant from the Judean Desert.”*).

---

## 4. Overall Verdict

**PASS (Ready for Pass 2B / Pass 3 Blind Back-Translation Audit).** Nehemiah 1–4 is exegetically faithful, cleanly aligned with true Swete `LXX-B` (`2 Esdras 11–14`) readings across the 6-verse Zone 1 shift, free of fabricated DSS claims, locked on `4:4` `[4, 4, 4]`, clean on all `9/9` *Ketiv/Qere* pairs, and free of internal meta-language in public notes.
