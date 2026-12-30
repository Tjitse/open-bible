# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 10–14

- **Scope:** `JOB 10–14` (`117` verses, `880` WLC/OSHB tokens; `2` prose intros, `115` poetic verses)
- **Governance:** `CHARTER.md` v2.0, `brief_JOB.md`, `glossary_wisdom.json`
- **Status:** **PASS — 14 surgical edits applied; `auditor_model: ""` preserved for Pass 3**
- **Primary Witnesses Checked:** MT/WLC (`data/ot/JOB/ch_10..14.json`), OSHB morph/gloss, BDB, Swete `LXX-B` (`lxx_text`), verified Qumran DSS bounds (`4Q100`, `4Q101`), full WLC corpus frequency checks (`data/ot/`)

---

## 1. Hard Locks & Automated Gate Summary

| Gate | Requirement | Result |
|---|---|---|
| Verse / token count | `117` vv, `880` tokens | Verified (`ch 10`: 22/169, `ch 11`: 20/148, `ch 12`: 25/183, `ch 13`: 28/203, `ch 14`: 22/177) |
| Prose vs. poetry | Prose `11:1, 12:1` (`0` `\n`, ratio ≥ 0.85); poetry `115` vv (exact `\n` parity, ratio ≤ 4.20) | **PASS** (0 mismatches, 0 parity errors, 0 ratio violations) |
| `H3068` (Tetragrammaton) | Sole poetic `H3068` at **`JOB 12:9`** → `YHWH` / `Yahweh` / `Yahweh`; `0` `LORD` | **PASS** (`h3068=1`, `oav_yhwh=1`, `olv_yahweh=1`, `odv_yahweh=1`, `h3069=0`, `h3050=0`, `0` `LORD`) |
| `H7585` (`שְׁאוֹל`) | **`JOB 11:8`** and **`14:13`** → **`Sheol`** across all 3 tiers | **PASS** (`sheol_ok=2`, zero *hell*/*grave*) |
| *Ketiv/Qere* | `3` vv / `4` pairs: `10:20` (double), `13:15`, `14:5` | **PASS** (`kq_ok=3`, `kq_pairs=4`; primary tiers follow *Qere*, notes cite both *Ketiv* & *Qere*) |
| `JOB 10:21–22` Swete `LXX-B` merger | Merged in Swete `10:21`, blank `lxx_text` at `10:22` | **PASS** (merger quote in `10:22` verified verbatim in `10:21` Swete `LXX-B`) |
| Qumran DSS bounds | `4Q100` (`13:4; 14:4–6`); `4Q101` (`13:18–20, 23–27; 14:13–18`) | **PASS** (zero out-of-bounds citations across all `117` vv) |
| False `Sp2fs` pausal tags | `10:4, 13; 11:5; 12:7; 13:24; 14:3, 5` (all 2ms) | **PASS** (all 7 correctly translated as 2ms and noted) |
| Verbatim Swete Greek quotes | Exact match against `data/ot/JOB/ch_10..14.json` | **PASS** (`0` mismatches after 8 surgical fixes) |
| Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in literary/dynamic, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | **PASS** (`0` issues) |
| `export_bible.audit_ot_chapter` | `([], [])` for `ch 10–14` | **PASS** — `([], [])` on all 5 chapters |
| `verify_wisdom.verify_range` | `0` warnings, `0` non-auditor issues, `auditor_model == ""` | **PASS** — `warnings: []`, `issues` = only 5 expected `missing auditor_model` |

---

## 2. Itemized Surgical Edits Applied (`14` Total)

| # | Ref | Field | Original | Corrected | Reason / Source Basis |
|---:|---|---|---|---|---|
| 1 | `JOB 10:12` | `exegetical_note` | `ἡ ἐπισκοπή σου` | `ἡ δὲ ἐπισκοπή σου` | Exact verbatim Swete `LXX-B` (`lxx_text`) |
| 2 | `JOB 10:20` | `exegetical_note` | `ἔασόν με ἀναπαύσασθαι μικρόν` | `ἔασόν με ἀναπαύσασθαι μικρὸν` | Exact verbatim Swete `LXX-B` grave accent (`lxx_text`) |
| 3 | `JOB 10:22` | `exegetical_note` | `piling up five distinct terms` | `piling up four distinct terms` | Factual count fix (`עֵיפָתָה`, `אֹפֶל`, `צַלְמָוֶת`, `סְדָרִים` = 4 terms in v. 22; `חֹשֶׁךְ` is in v. 21) |
| 4 | `JOB 11:8` | `exegetical_note` | `Swete LXX ᾅδης, ‘Hades’` | `Swete LXX ἐν ᾅδου, ‘in Hades’` | Exact verbatim Swete `LXX-B` (`βαθύτερα δὲ τῶν ἐν ᾅδου`) |
| 5 | `JOB 11:20` | `dynamic` | `vanish before them,` | `vanish from them,` | Tighter fidelity to Hebrew `מִנְהֶם` (`from them`) |
| 6 | `JOB 12:19` | `exegetical_note` | `δυνάστας γῆς` | `δυνάστας δὲ γῆς` | Exact verbatim Swete `LXX-B` (`lxx_text`) |
| 7 | `JOB 12:21` | `exegetical_note` | `hapax מְזִיחַ (‘belt, sash, girdle,’ H4206)` | `the rare noun מְזִיחַ (‘belt, sash, girdle,’ H4206, unique in this spelling; cf. מֵזַח in Ps 109:19; Isa 23:10)` | **False hapax fix:** WLC corpus scan shows `H4206` occurs **3×** (`JOB 12:21`; `PSA 109:19`; `ISA 23:10`) |
| 8 | `JOB 13:12` | `exegetical_note` | `τὸ σῶμα πήλινον` | `τὸ δὲ σῶμα πήλινον` | Exact verbatim Swete `LXX-B` (`lxx_text`) |
| 9 | `JOB 13:17` | `exegetical_note` | `from חָוָה ‘declare,’ cf. 15:17; 32:6` | `from the cognate verb חָוָה H2331, ‘declare,’ cf. 15:17; 32:6` | Disambiguates hapax noun `אַחְוָה` (`H262`, 1×) from cognate verb `חָוָה` (`H2331`, 6×) |
| 10 | `JOB 13:20` | `literary` | `Only grant me these two things,` | `Only do not inflict two things on me,` | Preserves negative polarity of Hebrew jussive `אַל־תַּעַשׂ` (`do not do`) rather than flipping to positive |
| 11 | `JOB 14:3` | `exegetical_note` | `(עִמָּךְ, pausal 2ms addressing God, not feminine)?` | `(עִמָּךְ, pausal 2ms addressing God, not feminine).` | Trailing punctuation typo fix (`?` → `.`) |
| 12 | `JOB 14:8` | `exegetical_note` | `ἐν πέτρᾳ` | `ἐν δὲ πέτρᾳ` | Exact verbatim Swete `LXX-B` (`lxx_text`) |
| 13 | `JOB 14:9` | `exegetical_note` | `θερισμόν` | `θερισμὸν` | Exact verbatim Swete `LXX-B` grave accent (`lxx_text`) |
| 14 | `JOB 14:13` | `exegetical_note` | `Swete LXX ᾅδης, ‘Hades’` | `Swete LXX ἐν ᾅδῃ, ‘in Hades’` | Exact verbatim Swete `LXX-B` (`εἰ γὰρ ὄφελον ἐν ᾅδῃ με ἐφύλαξας`) |

---

## 3. Programmatic WLC Corpus Frequency & Cross-Reference Verifications

All other frequency, hapax, and verbatim-parallel claims across `JOB 10–14` checked out accurately against `data/ot/`:
- **Hapaxes (`1×` in WLC):** `H1385` (`גְּבִנָה`, `10:10`), `H5468` (`סֶדֶר`, `10:22`), `H4646` (`מַפָּח`, `11:20`), `H6248` (`עַשְׁתּוּת`, `12:5`), `H987` (`בַּטֻּחוֹת`, `12:6`), `H262` (`אַחְוָה`, `13:17`), `H7202` (`רָאֶה`, `10:15`).
- **`2×` in WLC:** `H480` (`אַלְלַי`: `JOB 10:15; MIC 7:1`), `H5465` (`סַד`: `JOB 13:27; 33:11`).
- **`3×` in WLC:** `H6365` (`פִּיד`: `JOB 30:24; 31:29; PRO 24:22`), `H6991` (`קָטַל`: `JOB 13:15; 24:14; PSA 139:19`), `H8630` (`תָּקַף`: `JOB 14:20; 15:24; ECC 4:12`), **`H4206` (`מָזִיחַ`/`מֵזַח`: `JOB 12:21; PSA 109:19; ISA 23:10` — fixed in edit #7)**.
- **Divine names in `JOB 14`:** `0` occurrences confirmed.
- **Verbatim Hebrew parallels:** `JOB 12:9b` = `ISA 41:20b` (`כִּי יַד־יְהוָה עָשְׂתָה זֹּאת`); `JOB 12:21a` = `PSA 107:40a` (plene/defective `שׁוֹפֵךְ`/`שֹׁפֵךְ`); `JOB 12:24b` = `PSA 107:40b` (`וַיַּתְעֵם בְּתֹהוּ לֹא־דָרֶךְ`); `JOB 12:3b` = `JOB 13:2b` (`לֹא־נֹפֵל אָנֹכִי מִכֶּם`); `JOB 13:27a–b` echoed at `JOB 33:11`.

---

## 4. Final Verification Commands Output

- `export_bible.audit_ot_chapter("JOB", ch, src, tr)`:
  - `JOB 10`: `([], [])` | `auditor_model=""`
  - `JOB 11`: `([], [])` | `auditor_model=""`
  - `JOB 12`: `([], [])` | `auditor_model=""`
  - `JOB 13`: `([], [])` | `auditor_model=""`
  - `JOB 14`: `([], [])` | `auditor_model=""`
- `verify_wisdom.verify_range("JOB", range(10, 15))`:
  - `verses: 117`, `poetry: 115`, `h3068: 1`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 1`, `olv_yahweh: 1`, `odv_yahweh: 1`, `sheol_ok: 2`, `kq_ok: 3`, `kq_pairs: 4`, `kq_total: 3`, `warnings: []`
  - `issues`: exclusively the 5 expected `missing auditor_model` entries (left empty for Pass 3).
- Verbatim Swete Greek & hygiene re-check: `Greek mismatches: 0 | Hygiene issues: 0`.
