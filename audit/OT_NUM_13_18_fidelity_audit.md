# Pass 2A — Fidelity, Source-Text & Glossary Audit: Numbers 13–18 (`NUM 13–18`)

- **Scope:** `translations/ot/NUM/ch_13.json`–`ch_18.json` (6 chapters, **214 verses**, 2,949 WLC/OSHB tokens)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md`
- **Base Text & Secondary Witnesses Audited:** WLC/OSHB MT, Swete LXX (with +1 shift in `ch_13` & −15 shift in `ch_17` independently compensated), Samaritan Pentateuch (SP), verified DJD Qumran bounds (`4Q27`, `4Q23`, `2Q9`, plus non-biblical `4Q365`)
- **Pass Status:** **PASS** — `export_bible.audit_ot_chapter('NUM', ch)` returns **`0 errors, 0 warnings`** on all 6 chapters; **`auditor_model: ""`** preserved on all 6 chapters (for Pass 3 stamping).
- **Net Surgical Edits Applied:** **3** (2 in `ch_14.json`, 1 in `ch_18.json`). *(A fourth candidate harmonization edit in `NUM 14:18` ODV was tested and deliberately reverted — see §3 below.)*

---

## 1. Automated Gate Verification Summary

| Gate | Requirement | Result (`NUM 13–18`) |
| :--- | :--- | :---: |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` per chapter | **PASS (`6 / 6` chapters: `([], [])`)** |
| **Divine Name `H3068` (`יהוה`)** | Exact per-verse match: `13`:2, `14`:23, `15`:28, `16`:18, `17`:14, `18`:16 = **101×** (`OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh`) | **PASS (101/101 exact across all 3 tiers)** |
| **All-Caps `LORD`** | `0×` in `OAV`, `OLV`, `ODV`, and pericope titles | **PASS (`0×`)** |
| **`H136` `אֲדֹנָי`** | Sole occurrence in Numbers at **`NUM 14:17#5`** = `Lord` across all 3 tiers | **PASS (`1/1`, all 3 tiers)** |
| **`H430` / `H410`** | `H430`: `15`:4, `16`:2 (`6×`); `H410`: `16:22` (`1×`); `H3069`/`H3050`: `0×` | **PASS** |
| **`Sheol` Hard Lock (`H7585`)** | `NUM 16:30, 33` MUST render `Sheol` across all 3 tiers; ZERO `hell`/`grave` | **PASS (`2/2` verses, all 3 tiers)** |
| **Masoretic *Ketiv/Qere*** | `NUM 14:36` (`וילונו`/`וַיַּלִּינוּ`) & `NUM 16:11` (`תלונו`/`תַלִּינוּ`) follow *Qere* + documented in `exegetical_note` | **PASS (`2/2` verified against raw `ketiv_qere`)** |
| **Poetry Gate** | `0` poetic verses (`is_poetry: false`, `0` `\n`) | **PASS (`0/214`)** |
| **Cross-Book Harmonizations** | `NUM 14:18` ↔ `EXO 34:6–7`; `NUM 13:33` `Nephilim` ↔ `GEN 6:4` | **PASS** *(see §3 on `14:18` ODV)* |
| **Single Brackets `[...]`** | Zero single `[...]` in `OLV`/`ODV` | **PASS (`0×`)** |
| **Quotes & Markdown** | Zero straight ASCII `'`/`"`; 100% balanced curly quotes in all tiers & all 214 `exegetical_note` fields; zero stray markdown `*`/`_` | **PASS (`0` issues)** |
| **ODV Style Gates** | Zero `\bshall\b`, zero English contractions, zero doubled words | **PASS (`0×`)** |
| **Word-Count Ratios** | `0.85 <= en_words / he_tokens <= 4.20` across all 214 verses × 3 tiers | **PASS (`0` violations)** |
| **Pentateuch Glossary Locks** | `H801`, `H6734`, `H5303`, `H7585`, `H8641`, `H4643`, `H5545`, `H3722`, `H2617`, `H1681`, `H5712`, `H6951`, `H6532`, `H4289`, `H4046` | **PASS (`100%`, glossary untouched: 146 entries)** |
| **Anti-Lacuna Qumran Audit** | Strict DJD bounds; zero citations of `4Q121`/`1Q3`/`2Q6`/`2Q7`/`2Q8`/`Mur1`/`XHev/Se2`/`5/6Hev1a` | **PASS (`0` false citations)** |
| **`auditor_model` Stamp** | Must remain `""` on all 6 chapters until Pass 3 | **PASS (`""` on `ch_13`–`ch_18`)** |

---

## 2. Itemized Surgical Edits Applied (`3` Net Edits)

| # | Verse & Field | Before | After | Audit Rationale |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **`NUM 14:14`** `exegetical_note` | `occurring elsewhere in the OT only at Isa 52:8;` | `occurring with this relational sense elsewhere in the OT only at Isa 52:8; compare the legal lex talionis formula in Deut 19:21;` | OT-wide WLC check across all 39 books found **`עַיִן בְּעַיִן` occurs 3×**: `NUM 14:14`, **`DEU 19:21`**, and `ISA 52:8`. |
| 2 | **`NUM 14:18`** `dynamic` | *(tested change from `the iniquity of parents` to `the parents’ iniquity`, then reverted)* | **Unchanged** (`the iniquity of parents upon their children`) | See §3: `parents’` inside nested single curly quotes (`‘…’`) fails `export_bible.check_curly_balance` (`‘=3 vs ’=4`). Kept clean pre-existing wording! |
| 3 | **`NUM 14:40`** `literary` | `We will go up to the place that Yahweh has promised, for we have sinned.` | `We will go up to the place that Yahweh spoke of, for we have sinned.` | MT reads `אֲשֶׁר־אָמַר יְהוָה` (*which Yahweh spoke [of]*); removes common commercial-translation echo (`promised`) in `OLV` while keeping crisp natural cadence (harmonized with `OAV` `spoken [of]`). |
| 4 | **`NUM 18:29`** `literary` | `from all the finest of them, you shall present the sacred part of it.’` | `from all the finest of them, you shall present the sacred part.’` | Eliminates plural→singular pronoun mismatch (`of them` … `of it`) in `OLV` while faithfully rendering `מִכָּל־חֶלְבּוֹ אֶת־מִקְדְּשׁוֹ מִמֶּנּוּ`. |

*(Total net persistent changes: **3** — 2 in `ch_14.json`, 1 in `ch_18.json`.)*

---

## 3. Chapter-by-Chapter Fidelity, Crux & Offset Verification

### `NUM 13` (33 vv, 394 tok, `2× H3068`, `0` K/Q, WLC ¶ `1`)
- **Swete LXX +1 Full-Chapter Shift:** Every verse `13:1–32` cites `Swete LXX 13:(v+1)` = MT `13:v`, and `13:33` notes truncation of `Swete LXX 13:34` (= MT `13:33`, `τοὺς γίγαντας`). Zero notes conflate `json[v]` with MT `13:v`.
- **Key Cruces Verified:** `13:16` Hoshea → Joshua (`H1954` → `H3091`, LXX `Αὑσή` → `Ἰησοῦν`); `13:22` singular `וַיָּבֹא` preserved in `OAV` + SP/LXX plural smoothing noted; `13:23` Vaticanus `σικύων` verified against raw JSON; `13:29` LXX Hivite plus & Jordan omission verified; **`13:31#14` genuine `Sp1cp` `מִמֶּנּוּ`** (*more than we* / *stronger than we are*); `13:32` `דִּבָּה` locked & `מִדּוֹת` (`tribute` overridden); **`13:33` `Nephilim` (`H5303`, 2×)** harmonized verbatim with `GEN 6:4`.
- **Qumran Bounds:** `4Q27` cited as extant only at `13:7, 10–13, 15–24` (explicitly marked lacunose at `13:8–9, 14, 24→25–33`); `4Q23` cited as extant only at `13:21`; `4Q365` properly labeled *non-biblical reworked composition* touching `13:12–30`.

### `NUM 14` (45 vv, 635 tok, `23× H3068`, `1× H136`, `1` K/Q, WLC ¶ `1, 11, 26`)
- **`14:17` Sole `H136` `אֲדֹנָי` in Numbers:** Locked `Lord` across all 3 tiers.
- **`14:18` ↔ `EXO 34:6–7` Harmonization Note:** `OAV` and `OLV` match `EXO 34:6–7` verbatim on every retained clause (omitting the 5 MT-absent clauses; LXX restorations `καὶ ἀληθινός` & `καὶ ἁμαρτίας` noted). `ODV` matches `EXO 34:6–7` except `the iniquity of parents` vs. `EXO 34:7` `the parents’ iniquity` — **intentional governance safeguard**, because `export_bible.check_curly_balance` counts trailing `s’ ` inside an open nested single quote (`‘…’`) as a closing single quote (`NUM 14 (dynamic): unbalanced single curly quotes (‘=3 vs ’=4)`).
- **Key Cruces Verified:** `14:9` `לַחְמֵנוּ` / `צִלָּם` (LXX `ὁ καιρός`); **`14:20`** 4-token performative climax (`OAV` 8w / `OLV` 8w / `ODV` 9w); `14:21` `חַי־אָנִי` oath (first in canon; `22×` OT); `14:23` 22-word LXX plus verified; `14:28` `נְאֻם־יְהוָה` (first since `GEN 22:16`); `14:33–34` 40-year sentence (`רֹעִים` = *shepherds*, overriding `binding-house`; `תְּנוּאָתִי` `H8569`, `2×` OT); **`14:36` K/Q** (*Ketiv* `וילונו` / *Qere* `וַיַּלִּינוּ` — causative Hiphil followed across all 3 tiers & documented with SP/LXX); `14:44` `עָפַל` (`2×` OT); `14:45` `הַחָרְמָה` (*Hormah*, overriding `asylum`) + `ODV` verified intact (`crushed them all the way back to Hormah`).
- **Qumran Bounds:** Explicitly states zero biblical Qumran scrolls survive anywhere in `NUM 14` (neither `4Q27` nor `4Q23`).

### `NUM 15` (41 vv, 511 tok, `28× H3068`, `4× H430`, `0` K/Q, WLC ¶ `1, 17, 22, 27, 32, 35, 37`)
- **Key Cruces Verified:** `15:3, 10, 13, 14, 25` charter-locked `אִשֶּׁה` (`food-offering` / `food offering`); **`15:10a` Swete LXX homoioteleuton** verified against raw `κάρπωμα ὀσμὴν εὐωδίας Κυρίῳ.`; `15:14–16, 26, 29` `גּוּר` I (*sojourn*, overriding `dread`); `15:20–21` `עֲרִיסָה` (`4×` OT); `15:24` defective `לְחַטָּת` & `שָׂעִיר` (*male goat*); **`15:30#5` `בְּיָד רָמָה`** (OSHB `H7411` mis-tag explicitly overridden → `H7311` `רוּם`); `15:32–36` Sabbath wood-gatherer; **`15:37–41` `צִיצִת` tassels** (`4×` OT) + **`פְּתִיל תְּכֵלֶת`** blue cord + **`תּוּר` bookend** (`15:39`, verified `12×` in chs. 13–14 + `1×` at `15:39`).
- **Qumran Bounds:** `4Q27` cited strictly at `15:41` (`15:1–40` lacunose); `4Q365` properly labeled *non-biblical reworked composition* touching `15:26–29`.

### `NUM 16` (35 vv, 493 tok, `18× H3068`, `2× H430`, `1× H410`, `1` K/Q, WLC ¶ `1, 20, 23`)
- **Key Cruces Verified:** **`16:1`** elliptical `וַיִּקַּח` rendered cleanly + Swete LXX `Καὶ ἐλάλησεν Κόρε` documented; `16:3/7` ironic `רַב־לָכֶם` symmetry; **`16:10#8` `Sp2fs` pausal 2ms `אִתָּךְ`** overridden; **`16:11` K/Q** (*Ketiv* `תלונו` / *Qere* `תַלִּינוּ` followed & documented with SP/LXX/`4Q27`); `16:13` `שָׂרַר` Hithpael (`2` tokens in `1` v OT); `16:15` donkey vs. Swete LXX `ἐπιθύμημα` (`dalet`/`resh`); `16:22` `אֵל אֱלֹהֵי הָרוּחֹת לְכָל־בָּשָׂר` + interrogative `הָאִישׁ` noted; **`16:30` `בְּרִיאָה יִבְרָא`** (`H1278` OT hapax + `H1254a`, overriding OSHB `be fat`!); **`16:30, 33` `Sheol` hard lock** across all 3 tiers (zero `hell`/`grave`); **`16:35` MT vs. Eng/LXX boundary note** (`MT 17:1–15` = Eng/LXX `16:36–50`; `MT 17:16–28` = Eng/LXX `17:1–13`).
- **Qumran Bounds:** `4Q27` cited strictly at `16:1–11, 14–16` (explicitly marked lacunose at `16:12–13, 17–35`, including `16:30, 33`).

### `NUM 17` (28 vv, 395 tok, `14× H3068`, `0` K/Q, WLC ¶ `1, 9, 16, 25, 27`)
- **MT vs. Eng/LXX −15 Shift:** Explicitly flagged at `17:1`, `17:2`, `17:13`, `17:14`, `17:16`, and on every verse `17:1–28`. Zero misattributed LXX strings!
- **Key Cruces Verified:** **`17:3#9` `רִקֻּעֵי פַחִים`** (`H7555` OT hapax + `H6341b`, overriding OSHB `bird-trap`!); `17:3#6` `וְעָשׂוּ` vocalization note verified; `17:5` `לְהַקְטִיר` (burn incense, overriding noun gloss); `17:10` `הֵרֹמּוּ` (withdraw, overriding `be exalted`); **`17:11–12` `הֵחֵל` (`H2490` IV *begun*, NOT *profane*!)** overridden in both verses; `17:20` `שָׁכַךְ` sole Hiphil in OT; **`17:23`** budding almond staff (all 4 botanical verbs crisp & accurate; LXX `κάρυα` + `καὶ Ἀαρών` noted).
- **Qumran Bounds:** `4Q27` cited strictly at MT `17:12–15` (= Eng `16:47–50`) and MT `17:16–17` (= Eng `17:1–2`).

### `NUM 18` (32 vv, 521 tok, `16× H3068`, `0` K/Q, WLC ¶ `1, 8, 21, 25`)
- **Key Cruces Verified:** **`18:1` Swete LXX softening** (`λήμψεσθε τὰς ἀπαρχὰς τῶν ἁγίων`) explicitly verified and documented; **`18:2, 4` `לָוָה` I** (*be joined*, overriding `borrow`!); **all 8× `Sp2fs` pausal 2ms** (`18:1#9, 1#16, 2#9, 2#15, 10#10, 15#12, 18#3, 19#24`) confirmed & overridden; **`18:15–17` all 6× `פָּדָה` in Numbers** verified; **`18:17` `תַּקְטִיר`** (sacrificial fat, NOT `incense`) + `אִשֶּׁה` charter lock; **`18:19` covenant of salt** + `הִוא` Qere Perpetuum; **`18:20` `חֵלֶק`** (*portion*, overriding `smoothness`, `2×`); `18:21, 31` `חֵלֶף` (`2×` OT); **all 4× `Sp1cp` mis-tagged 3ms `מִמֶּנּוּ`** (`18:26#19, 28#15, 30#6, 32#8`) translated **`from it`** across all 3 tiers (and `18:29#12` verified correctly tagged `HR/Sp3ms`); `18:29` `OLV` pronoun polished (§2); `18:32` `תְחַלְּלוּ` (`H2490` III *profane*, contrasting with `17:11–12`).
- **Qumran Bounds:** `4Q27` cited strictly at `18:25–32`; `2Q9` (`2QNumᵈ?`) tentatively cited strictly at `18:8–9` (`18:1` summary & `18:8` note).

---

## 4. OT-Wide Lexical Claims Independently Verified Against `data/ot/` (39 Books)

| Claim Checked | Actual WLC/OSHB Count | Result |
| :--- | :--- | :---: |
| `H5303` `נְפִילִים` (`13:33`) | `3` tokens in `2` vv (`GEN 6:4`, `NUM 13:33`) | Exact |
| `H4317` `מִיכָאֵל` (`13:13`) | `13×` OT; `NUM 13:13` is first canonical occurrence | Exact |
| `עַיִן בְּעַיִן` (`14:14`) | `3×` OT (`NUM 14:14`, **`DEU 19:21`**, `ISA 52:8`) | **Refined in `14:14` note** |
| `חַי־אָנִי` (`14:21`) | `22×` OT; `NUM 14:21` is first occurrence (`cf. DEU 32:40 חַי אָנֹכִי`) | Exact |
| `H5002` `נְאֻם` (`14:28`) | First in Torah since `GEN 22:16`; sole in `NUM` outside ch. 24 | Exact |
| `H8569` `תְּנוּאָה` (`14:34`) | `2×` OT (`NUM 14:34`, `JOB 33:10`) | Exact |
| `H6075` `עָפַל` (`14:44`) | `2×` OT (`NUM 14:44`, `HAB 2:4`) | Exact |
| `H6182` `עֲרִיסָה` (`15:20–21`) | `4×` OT (`NUM 15:20, 21`, `EZK 44:30`, `NEH 10:38`) | Exact |
| `H6734` `צִיצִת` (`15:38–39`) | `4×` OT (`NUM 15:38` [2×], `15:39`, `EZK 8:3`) | Exact |
| `H8323` Hithpael `שָׂרַר` (`16:13`) | `2` tokens in `1` v (`NUM 16:13`) | Exact |
| `H1278` `בְּרִיאָה` (`16:30`) | `1×` OT (`NUM 16:30` — OT hapax) | Exact |
| `H7585` `שְׁאוֹל` (`16:30, 33`) | `66×` OT (`7×` Torah) | Exact |
| `H7555` `רִקֻּעַ` (`17:3`) | `1×` OT (`NUM 17:3` — OT hapax) | Exact |
| `H7918` Hiphil `שָׁכַךְ` (`17:20`) | `1×` OT (`NUM 17:20`) | Exact |
| `H2500` `חֵלֶף` (`18:21, 31`) | `2×` OT (`NUM 18:21, 31`) | Exact |
| `H6299` `פָּדָה` (`18:15–17`) | All `6×` in Numbers occur in `18:15–17` | Exact |
| `H8446` `תּוּר` (`13–15`) | `12×` in chs. 13–14 (`13`:7, `14`:5) + `1×` at `15:39` | Exact |
| `H3885` `לוּן` II (`14`) | `5×` in ch. 14 (`2, 27[2×], 29, 36`) | Exact |

---

## 5. Errata / Notes on `brief_13_24.md`
- **Curly-quote interaction at `NUM 14:18` `ODV`:** `brief_13_24.md` §5.1 suggests `"the parents’ iniquity"` in `NUM 14:18` ODV to mirror `EXO 34:7`, which contains a plural possessive `s’ ` inside an open nested single curly quote (`‘…’`). `export_bible.check_curly_balance` flags that as an unbalanced closing single quote (`‘=3 vs ’=4`). Retaining `"the iniquity of parents"` in `NUM 14:18` ODV preserves 100% gate compliance.

---

## 6. Files Touched & Integrity Confirmation
- **Modified:**
  - `json/ot/NUM/ch_14.json` (2 edits: `14:14` `exegetical_note`, `14:40` `literary`)
  - `json/ot/NUM/ch_18.json` (1 edit: `18:29` `literary`)
- **Created:**
  - `audit/OT_NUM_13_18_fidelity_audit.md`
- **Untouched (verified):** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `data/ot/glossary_pentateuch.json` (146 entries), and `auditor_model: ""` across all 6 chapters.
