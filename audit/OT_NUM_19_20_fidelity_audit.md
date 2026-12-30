# Pass 2A Fidelity, Source-Text & Glossary Audit — Numbers 19–20 (`NUM 19–20`)

- **Scope:** `translations/ot/NUM/ch_19.json` (22 verses, 346 WLC tokens) and `translations/ot/NUM/ch_20.json` (29 verses, 418 WLC tokens) — **51 verses, 764 WLC tokens**
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md` (§§2–7)
- **Primary Base Text:** Westminster Leningrad Codex (WLC / `openscriptures/morphhb`, CC BY 4.0)
- **Secondary Witnesses:** Swete LXX (Codex Vaticanus base, 1909–1930, 100% 1:1 aligned across both chapters: 22/22 & 29/29), Samaritan Pentateuch (SP), verified Judaean Desert manuscripts (`4QNumᵇ` [`4Q27`], `5/6HevNumᵃ` [`5/6Hev1a`])
- **`auditor_model` Status:** Left strictly empty (`""`) pending Pass 3 final stamp
- **Total Surgical Edits Applied:** **5 edits** (`ch_19.json`: 2 exegetical-note precision edits; `ch_20.json`: 2 `OLV` fidelity/clean-room edits + 1 factual citation correction)
- **Automated Gate Status:** `export_bible.audit_ot_chapter('NUM', 19)` → **0 errors, 0 warnings**; `export_bible.audit_ot_chapter('NUM', 20)` → **0 errors, 0 warnings**

---

## 1. Quantitative & Governance Compliance Matrix

| Check | `NUM 19` | `NUM 20` | Target / Gate | Status |
| :--- | :---: | :---: | :--- | :---: |
| Verses (src / tr) | 22 / 22 | 29 / 29 | Exact 1:1 | PASS |
| WLC Tokens | 346 | 418 | Match `brief_13_24.md` §1 | PASS |
| `H3068` (`יהוה`) exact map | **4×** (`vv. 1, 2, 13, 20`) | **10×** (`vv. 3, 4, 6, 7, 9, 12, 13, 16, 23, 27`) | `OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh` | PASS |
| `H3069` / `H3050` / `H136` / `H430` / `H410` | 0 / 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 / 0 | Zero | PASS |
| All-caps `LORD` in main tiers | 0 | 0 | Zero | PASS |
| Poetic verses / `\n` breaks | 0 / 0 | 0 / 0 | `is_poetry: false`, zero `\n` | PASS |
| Masoretic *Ketiv/Qere* pairs | 0 | 0 | Match `brief_13_24.md` §1 | PASS |
| *Qere Perpetuum* `הִוא` (3fs) | 3 (`19:9#20, 13#16, 20#8`) | 0 | Properly noted | PASS |
| `Sp2fs` / `Sp1cp` mis-tags | 0 | 0 (`10` genuine `Sp1cp` tokens verified) | Zero mis-translations | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | Zero | PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | Zero | PASS |
| Curly double quote balance (`“ ”`) | `OAV 1/1`, `OLV 1/1`, `ODV 1/1` (depth=0) | `OAV 9/9`, `OLV 9/9`, `ODV 9/9` (depth=0) | 100% balanced | PASS |
| Curly single quote balance in notes | 0 unclosed `‘` (125 `‘`, 139 `’` incl. apostrophes) | 0 unclosed `‘` (155 `‘`, 196 `’` incl. apostrophes) | 0 unclosed `‘` | PASS |
| Stray markdown `*` / `_` / HTML / backticks | 0 | 0 | Zero | PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | Zero | PASS |
| Doubled adjacent words | 0 | 0 | Zero | PASS |
| `NUM 20:7` 5-token speech intro | — | `OAV` 6w, `OLV` 5w, `ODV` 5w | `>= 5` words | PASS |
| English/Hebrew word ratio range (`0.85–4.2`) | `OAV 1.29–2.91` (avg `2.14x`)<br>`OLV 1.14–2.71` (avg `1.97x`)<br>`ODV 1.00–2.65` (avg `1.90x`) | `OAV 1.20–2.60` (avg `1.93x`)<br>`OLV 1.00–2.30` (avg `1.78x`)<br>`ODV 1.00–2.40` (avg `1.73x`) | Strictly `0.85–4.2` | PASS |
| `auditor_model` | `""` | `""` | Leave blank until Pass 3 | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `0 errors, 0 warnings` | PASS |

---

## 2. Key Cruces, Glossary Locks & Cross-Book Consistency Audit

### Numbers 19 — Red Heifer & Corpse Impurity
- **`פָּרָה אֲדֻמָּה` (`19:2`):** `red heifer [cow]` (`OAV`), `red heifer` (`OLV`), `red cow` (`ODV`); `תְּמִימָה` (`H8549`) = `unblemished [complete]` / `without defect`. `Heb 9:13–14` typology explicitly documented at `19:2` and `σποδὸς δαμάλεως` at `19:9`. **PASS.**
- **`זֹאת חֻקַּת הַתּוֹרָה` (`19:2`):** Locked `H2708` + `H8451` (`statute of the law`). **PASS.**
- **`נָזָה` (`H5137`, `19:4, 18, 19, 21`):** All 4× override OSHB homograph `spring; leap` and render `sprinkle` / `sprinkling`. **PASS.**
- **Red-Heifer Paradox (`19:7, 8, 10, 21`):** Explicitly tracks evening-length impurity on priest, burner, gatherer, and sprinkler/toucher; `19:7–8` (`bathe his body` in `OLV`/`ODV`) matches `LEV 16:26, 28` verbatim. **PASS.**
- **`מֵי נִדָּה` (`H4325 + H5079`, 5× at `19:9, 13, 20, 21` bis):** Rendered `water of impurity [cleansing-from-impurity]` (`OAV`), `water for impurity` (`OLV`), `water of cleansing` (`ODV`) — zero occurrences of *impure water*. `NUM 31:23` cross-reference verified against `data/ot/NUM/ch_31.json`. **PASS.**
- **`חַטָּאת הִוא` (`19:9, 17`):** Rendered `sin-offering [purification-offering]` (`OAV`), `purification offering` (`OLV`/`ODV`). **PASS.**
- **`צָמִיד פָּתִיל` (`19:15`, `H6781b`):** Overrides OSHB `bracelet` (`H6781a`) → `bound cover [fastened lid]` (`OAV`), `cover fastened down` (`OLV`), `lid tied tightly` (`ODV`). **PASS.**
- **`מַיִם חַיִּים` (`19:17`, `H2416`):** Overrides OSHB `kinsfolk` → `living [running] water` (`OAV`), `running water` (`OLV`), `fresh running water` (`ODV`), matching `LEV 14:5, 50–52`. **PASS.**
- **`חַלַל־חֶרֶב` / `בֶחָלָל` (`19:16, 18`, `H2491a`):** Overrides OSHB `profaned` (`H2491b`). **PASS.**
- **Privative `חָטָא` (`H2398`, `19:12, 13, 19, 20`):** Overrides Qal `sin` → `purify himself` / `purify him`. **PASS.**
- **`19:19` Swete LXX Contradiction:** MT `וְטָהֵר בָּעָרֶב` (*clean at evening*) faithfully translated across all 3 tiers, while `exegetical_note` accurately documents Swete LXX `καὶ ἀκάθαρτος ἔσται ἕως ἑσπέρας` (*unclean until evening*). **PASS.**
- **Cross-book triad (`19:6`):** `cedarwood, hyssop, and scarlet yarn` matches `LEV 14:4, 6`. **PASS.**

### Numbers 20 — Year 40, Meribah, Edom & Aaron’s Death
- **Miriam’s death & Year 40 jump (`20:1`):** Accurate chronology linked to `NUM 33:38` (Year 40, Month 5, Day 1). **PASS.**
- **Meribah (`20:1–13`):** All 5× `סֶלַע` (`H5553`: `8#12, 8#20, 10#8, 10#15, 11#7`) distinguished from `EXO 17:6` `צוּר` (`H6697`); `20:7` 5-token speech intro kept `>= 5w` (`ODV`: `Then Yahweh spoke to Moses:`, 5w); `20:12` locks `אָמַן` (`H539`) and `קָדַשׁ` (`H6942`); `20:13` captures `מֵי מְרִיבָה` / `רָבוּ` wordplay, `אֵת` (`H854` `with`), and the `4Q27`/SP `Deut 3:24–28` expansion after v. 13. **PASS** (with 2 `OLV` edits logged below).
- **Edom & King’s Highway (`20:14–21`):** `דֶּרֶךְ הַמֶּלֶךְ` (*King’s Highway*) locked across tiers; `20:15` `מִצְרַיְמָה`/`בְּמִצְרַיִם` (`H4714`) vs. `מִצְרַיִם` (`H4713`) accurately noted; `20:19` Swete LXX `Παρὰ τὸ ὄρος` verified twice. **PASS** (with 1 factual note edit at `20:14` logged below).
- **Aaron’s investiture & death on Mt. Hor (`20:22–29`):** `עַמָּיו` (`20:24, 26`) kinship idiom (*his people* / *his ancestors*) matches `GEN 25:8`; `20:26` abbreviated `יֵאָסֵף` faithfully preserved literally in `OAV` and unpacked transparently in `OLV`/`ODV`; `20:28` `בְּרֹאשׁ` overrides `Rôsh`; `20:29` `בֵּית` overrides `between`, and `גָוַע` inclusio with `20:3` accurately highlighted. **PASS.**

---

## 3. Strict Anti-Lacuna Qumran / Judaean Desert Verification

Verified against `brief_13_24.md` §6.1:
- **`NUM 19`:**
  - `4QNumᵇ` (`4Q27`): cited as extant **ONLY** at `19:1–6` (`vv. 1, 2, 3, 4, 5, 6`). **PASS.**
  - `5/6HevNumᵃ` (`5/6Hev1a`): cited as extant **ONLY** at `19:2–4` (`vv. 1, 2, 3, 4`; `v. 5` explicitly notes it is lacunose from v. 5 onward). **PASS.**
  - Lacunose scrolls (`4Q23`, `4Q121`, `1Q3`, `2Q6–2Q9`, `Mur1`): mentioned **only** in the `19:1` lacuna disclaimer — zero false citations. **PASS.**
- **`NUM 20`:**
  - `5/6HevNumᵃ` (`5/6Hev1a`): cited as extant **ONLY** at `20:6–8` (`vv. 1, 6, 7, 8`; `v. 9` explicitly notes lacuna). **PASS.**
  - `4QNumᵇ` (`4Q27`): cited as extant **ONLY** at `20:12–13, 16–17, 19–29` (`vv. 9, 14, 18` explicitly mark lacunae; `20:13` cites the `Deut 3:24–28` expansion). **PASS.**
  - Lacunose scrolls (`4Q23`, `4Q121`, `1Q3`, `2Q6–2Q9`, `Mur1`): mentioned **only** in the `20:1` lacuna disclaimer — zero false citations. **PASS.**

---

## 4. Itemized Surgical Edits Applied (5 Total)

| # | Ref | Field | Before | After | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `NUM 19:10` | `exegetical_note` | `‘dread; be afraid; stand in awe,’ which applies only at Num 22:3!` | `‘dread; be afraid; stand in awe,’ which within Num 13–24 applies only at Num 22:3!` | Factual precision: `H1481c` (`גּוּר` III) also occurs outside `NUM 13–24` (e.g., `Deut 1:17; 18:22; 32:27`). |
| 2 | `NUM 19:12` | `exegetical_note` | `(reflected in Swete LXX inserting καί before καθαρὸς ἔσται, followed for clarity in OLV/ODV)` | `(reflected in Swete LXX inserting καί before καθαρὸς ἔσται and adding καὶ τῇ ἡμέρᾳ τῇ ἑβδόμῃ in the conditional clause, followed for clarity in OLV/ODV)` | Exact Swete LXX alignment explaining why `OLV`/`ODV` read `on the third day and on the seventh day` in both clauses. |
| 3 | `NUM 20:12` | `literary` | `…to uphold me as holy in the eyes of the people of Israel, therefore you shall not bring this assembly into the land that I have given them.”` | `…to treat me as holy in the sight of the people of Israel, therefore you shall not lead this assembly into the land that I have given them.”` | Removes near-verbatim 19-word ESV phrasing echo and aligns `לְהַקְדִּישֵׁנִי` (`H6942`) with `brief_13_24.md` §5.6 (*treat me as holy*). |
| 4 | `NUM 20:13` | `literary` | `…and through them he showed himself holy.` | `…and he showed himself holy among them.` | Removes verbatim ESV echo and aligns directly with MT `בָּם` / Swete LXX `ἐν αὐτοῖς` and `OAV`/`ODV` (`among them`). |
| 5 | `NUM 20:14` | `exegetical_note` | `Rare noun הַתְּלָאָה (‘hardship / travail,’ H8513, 4× OT: Exod 18:8; Num 20:14; Neh 9:32; Mal 1:13; Swete LXX μόχθον)` | `Rare noun הַתְּלָאָה (‘hardship / travail,’ H8513, 4× OT: Exod 18:8; Num 20:14; Lam 3:5; Neh 9:32; cf. contracted מַתְּלָאָה H4972 in Mal 1:13; Swete LXX μόχθον)` | Source-verified WLC/OSHB correction: `H8513` occurs in `LAM 3:5` (not `MAL 1:13`, which is contracted `מַתְּלָאָה` `H4972`). |

---

## 5. Pass 2A Verdict

**PASS — Ready for Pass 2B (Poetic/Prose Cadence & Clean-Room Originality Review).** Zero unresolved textual, lexical, formatting, glossary, or anti-lacuna issues remain in `NUM 19–20`.
