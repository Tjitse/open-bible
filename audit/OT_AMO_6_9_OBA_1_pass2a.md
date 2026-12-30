# Pass 2A Fidelity Audit Report — Amos (`AMO`) 6–9 + Obadiah (`OBA`) 1

- **Scope:** `AMO 6–9` (`60` vv) + `OBA 1` (`21` vv) = **`5` chapters, `81` verses**
- **Role:** Pass 2A Fidelity Auditor (`auditor_model` intentionally left `""` across all `5` files for Pass 3)
- **Base & Secondary Witnesses Verified:** WLC Hebrew + OSHB morphology (`data/ot/`), BDB / `glossary_minor_prophets.json`, Swete Septuagint (`1909–1930`, CSV-aligned `lxx_text` in source JSONs)
- **Files Edited:** `translations/ot/AMO/ch_06.json`, `ch_07.json`, `ch_08.json`, `ch_09.json`, `translations/ot/OBA/ch_01.json` (`8` surgical edits total)

---

## 1. Automated Gate Verification (Post-Edit)

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("AMO", 6..9)` | **`([], [])`** on all `4` chapters |
| `export_bible.audit_ot_chapter("OBA", 1)` | **`([], [])`** |
| `verify_minor_prophets.verify_book("AMO")` | `0` non-auditor issues, `0` warnings; `h3068=60`, `h3069=21`, `oav_yhwh=81`, `olv_yahweh=81`, `odv_yahweh=81`, `sheol_ok=1`, `kq_ok=3/3`, `auditor_ok=5` (only `AMO 6–9: missing auditor_model`) |
| `verify_minor_prophets.verify_book("OBA")` | `0` non-auditor issues, `0` warnings; `h3068=6`, `h3069=1`, `oav_yhwh=7`, `olv_yahweh=7`, `odv_yahweh=7`, `sheol_ok=0`, `kq_ok=1/1`, `auditor_ok=0` (only `OBA 1: missing auditor_model`) |
| `auditor_model` on audited files | **`""`** on all `5` files |
| Straight ASCII quotes (`'`/`"`) | **`0`** across tiers, pericopes, and notes |
| Curly quote balance (per-chapter multi-verse speech trace) | **`100%` balanced** (`end_depth=0` across all `5` ch × `3` tiers = `15/15`) |
| `OLV`/`ODV` banned tokens (`behold`, `shall`, `LORD`, contractions, `[...]`) | **`0`** |
| `OAV` all-caps `LORD` / doubled words / stray `*`/`_` | **`0`** |
| Internal meta-language in `exegetical_note` (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`) | **`0`** |
| Unbalanced / double parentheses in `exegetical_note` | **`0`** (after fixing `AMO 6:10`) |
| Poetic line parity (`\n` count across 3 tiers) & word ratio (`0.85–4.2`) | **`100%` pass** across all `81` vv |
| Negation parity (`H3808`, `H408`, `H369`) | **`100%` pass** across all `81` vv |
| Commercial / KJV echo screen | **`0` hits** |

---

## 2. Hard Locks & Mandatory Crux Audit

| Lock / Crux | Status | Notes |
|---|---|---|
| Compound `אֲדֹנָי יְהוִה` (`H136+H3069`) — `13×` in `AMO 6–9` (`6:8; 7:1, 2, 4 [2×], 5, 6; 8:1, 3, 9, 11; 9:5, 8`) + `1×` in `OBA 1:1` | **PASS (`14/14`)** | Exact `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) parity |
| `H3068`/`H3069` total parity (`0` `LORD`) | **PASS** | `AMO 6–9` & `OBA 1`: exact token match across all 3 tiers |
| `AMO 9:2` `בִשְׁאוֹל` (`H7585`) | **PASS** | `Sheol` across all 3 tiers (`0` *hell*/*grave*) |
| K/Q `4/4`: `AMO 8:4`, `8:8`, `9:6`, `OBA 1:11` | **PASS (`4/4`)** | Primary follows *Qere* (`עֲנִיֵּי`, `וְנִשְׁקְעָה`, `מַעֲלוֹתָיו`, `שְׁעָרָיו`); notes cite both `Ketiv` and `Qere` |
| Glossary locks (`H4941` justice, `H6666` righteousness, `H7611` remnant, `H5002` declares Yahweh, `H6635` Hosts, `H3117+H3068` Day of Yahweh) | **PASS** | `100%` compliant across all 3 tiers |
| `AMO 7:7–8` (`אֲנָךְ`, `H594`, `4×` OT) | **PASS** | Preserves *plumb line* + notes Akkadian *anāku* (‘tin’) & Swete `ἀδάμας` / `τείχους ἀδαμαντίνου` |
| `AMO 7:14` (`לֹא־נָבִיא אָנֹכִי` + hapaxes `H951`, `H1103`) | **PASS** | Present-tense nominal clause + notes LXX past `Οὐκ ἤμην` + both hapaxes verified `1×` OT |
| `AMO 8:1–2` (`קַיִץ` `H7019` / `קֵץ` `H7093`) | **PASS** | Wordplay & northern diphthong contraction illuminated; Swete `ἄγγος ἰξευτοῦ` verified |
| `AMO 8:11` (`דִּבְרֵי יְהוָה`) | **PASS** | Plural MT preserved; Swete singular `λόγον Κυρίου` noted (see §4 CSV accent observation) |
| `AMO 9:11–12` (Booth of David, Swete LXX & Acts 15:16–17) | **FIXED → PASS** | Corrected graphic-shift explanation (`yod → dalet`, not `dalet ↔ resh`) and defective `אדם` |
| `OBA 1:1–9` (`JER 49:7–16`), `1:10` (`JOL 4:19`), `1:15` (`JOL 4:4, 7, 14`), `1:17–18` (`JOL 3:5; 4:8, 17`), `1:20–21` | **PASS** | All cross-refs verified verbatim against `data/ot/`; `סְפָרַד` (`H5614`, `1×`) linked to Sardis (not medieval Spain) |
| `is_paragraph_start` alignment | **PASS (`13/13`)** | All `12` MT paragraph openings in `AMO 6–9` noted accurately (`OBA 1:1` opens book) |

### Programmatic WLC Frequency Verification (`data/ot/`)
All claimed hapaxes and rare-word counts were verified directly against `data/ot/`:
- **Confirmed `1×` hapaxes:** `H6527` (`AMO 6:5`), `H5635` (`AMO 6:10`), `H951` (`AMO 7:14`), `H1103` (`AMO 7:14`), `H3531` (`AMO 9:9`), `H4710` (`OBA 1:6`), `H6993` (`OBA 1:9`), `H5614` (`OBA 1:20`), `H4797` (`AMO 6:7`; cognate `H4798` `1×` in `JER 16:5`).
- **Confirmed exact counts:** `H3446` (`יִשְׂחָק`) = `4×` (`AMO 7:9, 16; JER 33:26; PSA 105:9`); `H4219` (`מִזְרָק`) = `32×` (all `31` other occurrences are cultic/liturgical basins); `H6215` (`עֵשָׂו`) in `OBA` = `7×` (`1:6, 8, 9, 18 [2×], 19, 21`).

---

## 3. Itemized Surgical Edits Applied (`8` Edits)

| # | Ref | Field | Issue | Fix Applied |
|---:|---|---|---|---|
| 1 | `AMO 6:7` | `exegetical_note` | Conflated `מִרְזַח` (`H4797`, `1×`) with Jer 16:5 (`מַרְזֵחַ`, `H4798`, `1×`) | Clarified `H4797` occurs only here and cited `מַרְזֵחַ, H4798` in Jer 16:5 |
| 2 | `AMO 6:10` | `exegetical_note` | Stray nested double parentheses `; (Swete Septuagint ...))—` | Removed stray `(` and duplicate `)` |
| 3 | `AMO 7:1` | `exegetical_note` | Lowercase `βασιλεύς` vs Swete source JSON `Βασιλεύς` | Matched verbatim `Γὼγ ὁ Βασιλεύς` |
| 4 | `AMO 8:5` | `analytical` | Hyphenated `pass-over` risked visual echo of the festival *Passover* (`יַעֲבֹר`, `H5674`) | Tightened to `pass` |
| 5 | `AMO 9:9` | `exegetical_note` | Quoted dictionary lemma `λικμός` instead of verbatim Swete phrase | Quoted `ἐν τῷ λικμῷ` verbatim alongside lemma `λικμός` |
| 6 | `AMO 9:12` | `exegetical_note` | Text-critical error: claimed graphic shift between `dalet` and `resh` for `יִירְשׁוּ` → `יִדְרְשׁוּ` | Corrected to `yod → dalet` (`יִירְשׁוּ → יִדְרְשׁוּ`), defective `אדם` without *mater* `waw`, and unrendered `אֶת` |
| 7 | `OBA 1:11` | `dynamic` | Pronoun mismatch: `Jerusalem’s wealth ... his gates ... divide up the city` | Realigned to MT antecedent order & v. 10: `Jacob’s wealth ... his gates ... divide up Jerusalem` |
| 8 | `OBA 1:13` | `exegetical_note` | Described parallel forms in `Judg 5:26; Exod 1:10; Isa 28:3` as `2ms` (all three are `3fs` verbs tagged `3fp` in OSHB) | Clarified `archaic singular energetic/paragogic -nâ ending (here functioning as 2ms; compare the analogous 3fs forms in Judg 5:26, Exod 1:10, and Isa 28:3)` |

---

## 4. Non-Blocking Source Data Observation (Not Edited)

- **`data/ot/AMO/ch_08.json` (`AMO 8:11` `lxx_text`):** Swete CSV source prints an anomalous accent `λόγον Κύριου` (acute on upsilon instead of penult `Κυρίου`). `exegetical_note` properly retains standard Greek `λόγον Κυρίου`; source JSON was left unmodified.
- All other Swete Greek citations match source `lxx_text` verbatim (normal acute-to-grave shifts before following Greek words checked and verified: `AMO 6:1, 6:14, 7:4, 8:5; OBA 1:1, 1:9→1:10, 1:14, 1:21`).

---

**Pass 2A Verdict:** **READY FOR PASS 3** (`auditor_model` remains `""` on `AMO 6–9` and `OBA 1`).
