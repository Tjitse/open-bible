# Pass 2A Fidelity Audit — Isaiah (`ISA`) Chapters 50–55 (`B11`)

> **Governance:** Audited under `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, and `data/ot/glossary_major_prophets.json`. Clean-room primary sources: **WLC/OSHB XML** (`sources/morphhb/wlc/Isa.xml` + full 39-book WLC corpus), **BDB (1906)** (`sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml`), **Swete LXX (1909–1930)** (`sources/LXX-Swete-1930/00-Swete_versification.csv`, `01-Swete_word_with_punctuations.csv`), and **SR-GNT** (`sources/SR/SR.tsv`).
>
> **Scope:** `6` chapters (`ch_50.json`–`ch_55.json`), **`91` verses**, **`1,284` WLC/OSHB tokens** (including **Third Servant Song `50:4–9`** and **Fourth / Suffering Servant Song `52:13–53:12`**).
>
> **Status:** Complete — **`15` surgical source-verified edits** applied directly across all `6` JSON files (`auditor_model: ""` intentionally preserved for Pass 3).

---

## 1. Quantitative Ground-Truth Verification

| Chapter | Verses | Tokens | `H3068` | `H3069` | `H3050` | `H7585` | `H430` | `H136` | Divine Names (`OAV`/`OLV`/`ODV`) | K/Q (`v/p`) | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---|
| `50` | `11` | `176` | `3` | `4` (`50:4, 5, 7, 9`) | `0` | `0` | `1` | `4` | `7/7/7` (`YHWH` / `Yahweh`) | `0/0` | `""` |
| `51` | `23` | `334` | `11` | `0` | `0` | `0` | `3` | `0` | `11/11/11` | `0/0` | `""` |
| `52` | `15` | `202` | `8` | `1` (`52:4`) | `0` | `0` | `3` | `1` | `9/9/9` | `2/3` (`52:2; 52:5×2`) | `""` |
| `53` | `12` | `166` | `4` | `0` | `0` | `0` | `1` | `0` | `4/4/4` | `0/0` | `""` |
| `54` | `17` | `221` | `8` | `0` | `0` | `0` | `2` | `0` | `8/8/8` | `1/1` (`54:16`) | `""` |
| `55` | `13` | `185` | `5` | `0` | `0` | `0` | `2` | `0` | `5/5/5` | `1/1` (`55:13`) | `""` |
| **Total** | **`91`** | **`1,284`** | **`39`** | **`5`** | **`0`** | **`0`** | **`12`** | **`5`** | **`44/44/44`** | **`4/5`** | **All `""`** |

- **Compound Divine Titles Verified against `Isa.xml`:**
  - `H136+H3069` (`אֲדֹנָי יְהוִה`): `50:4` (plene `יְהֹוִ֗ה`), `50:5`, `50:7`, `50:9`, `52:4` — locked `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`).
  - `H3068+H6635` (`יְהוָה צְבָאוֹת`): `51:15`, `54:5` — locked `YHWH of hosts` / `Yahweh of hosts` / `Yahweh of armies`.
  - `H6918+H3478` (`קְדוֹשׁ יִשְׂרָאֵל`): `54:5`, `55:5` — locked `Holy One of Israel` across all three tiers (`OAV` hyphenated `Holy-One of Israel`).
  - All-caps `LORD` in main tiers: **`0`**.
- **Masoretic *Ketiv/Qere* (`4` vv / `5` pairs — verified against `Isa.xml`):**
  - `52:2`: `Ketiv` `התפתחו` (`HVtv2mp`) / `Qere` `הִֽתְפַּתְּחִי` (`HVtv2fs`) — `Qere` followed, both noted.
  - `52:5` (pair 1): `Ketiv` `מי־ל/י` (`HTi` + `HR/Sp1cs`; note `data/ot/ISA/ch_52.json` abbreviates `Ketiv` token as `לי`, accurately flagged in note!) / `Qere` `מַה־לִּי` — `Qere` followed, both noted.
  - `52:5` (pair 2): `Ketiv` `משל/ו` (`HVqrmsc/Sp3ms`) / `Qere` `מֹשְׁלָיו` (`HVqrmpc/Sp3ms`) — `Qere` followed, both noted.
  - `54:16`: `Ketiv` `הן` (`HTj`) / `Qere` `הִנֵּה` (`HTm`) — `Qere` followed, both noted.
  - `55:13`: `Ketiv` `תחת` (`HR`) / `Qere` `וְתַחַת` (`HC/R`) — `Qere` followed, both noted.

---

## 2. Swete LXX CSV & `SR.tsv` Audit

Every Greek quotation across `ISA 50–55` `exegetical_note` fields was extracted and programmatically verified against `01-Swete_word_with_punctuations.csv` and `sources/SR/SR.tsv`:

- **Bare OXIA codepoints (`U+1F71..U+1F7D` odd, `U+1FBB`, etc.):** **`0`**.
- **Stray `.` after `;`/`·`:** **`0`**.
- **All `SR.tsv` NT quotes checked verbatim:** `Rom 2:24, 8:33–34, 10:15, 10:16, 15:21`; `John 6:45, 12:38`; `Matt 5:31, 8:17, 26:67, 27:30`; `Mark 14:65`; `Luke 3:6, 9:51, 22:37`; `Acts 8:32, 8:33, 13:34`; `1 Pet 1:18, 2:22, 2:23, 2:24, 2:25`; `2 Cor 6:17, 9:10`; `Gal 4:27`; `Heb 9:28`; `Rev 1:5, 3:14, 6:12, 21:6, 21:27, 22:17`.
- **Two Greek-citation fixes applied:**
  1. `52:11`: Reordered Swete LXX quotation from `(ἐξέλθατε ἐκ μέσου αὐτῆς, ἀφορίσθητε... καὶ ἀκαθάρτου μὴ ἅψησθε)` to exact Swete clause order: `(ἀπόστητε ἀπόστητε, ἐξέλθατε ἐκεῖθεν καὶ ἀκαθάρτου μὴ ἅψησθε, ἐξέλθατε ἐκ μέσου αὐτῆς, ἀφορίσθητε)`.
  2. `55:3`: Qualified `"verbatim in Acts 13:34"` → `"nearly verbatim in Acts 13:34 (spelling Δαυὶδ and adding Δώσω ὑμῖν)"` to accurately reflect Swete `Δαυεὶδ` vs. SR `Δαυὶδ`.

---

## 3. OT Frequencies, Hapax, BDB Homonyms & `1QIsaᵃ`/`1QIsaᵇ` Verification

All numeric OT claims and BDB/OSHB sub-letters were checked against all 39 `sources/morphhb/wlc/*.xml` files, `LexicalIndex.xml`, and `BrownDriverBriggs.xml`:

- **Verified Accurate:**
  - `H6940` `קַדְרוּת` (`50:3`): `1×` OT (hapax).
  - `H5790` `עוּת` (`50:4`): `1×` OT (hapax).
  - `H4620` `מַעֲצֵבָה` (`50:11`): `1×` OT (hapax).
  - `H8283` `שָׂרָה` (`51:2`): `38×` OT (`Gen: 37`, `Isa: 1`) — sole OT mention outside Genesis.
  - `H4718b` `מַקֶּבֶת` (`51:1`): *excavation/hollow* (`Isa 51:1`), distinct from `H4718a` *hammer* (`Judg 4:21`).
  - `H7280b` `רָגַע II` (`51:4`, BDB `t.av.aa` *rest/establish*) vs. `H7280a` `רָגַע I` (`51:15`, BDB `t.au.aa` *disturb/stir up*).
  - `H5580` `סָס` (`51:8`): `1×` OT (hapax).
  - `H6907` `קֻבַּעַת` (`51:17, 22`): `2×` OT (only `51:17` and `51:22`).
  - `H8653` `תַּרְעֵלָה` (`51:17, 22`): `3×` OT (`Isa 51:17, 22; Ps 60:5`).
  - `H8241` `שֶׁצֶף` (`54:8`): `1×` OT (hapax).
  - `H3539` `כַּדְכֹד` (`54:12`): `2×` OT (`Isa 54:12; Ezek 27:16`).
  - `H688` `אֶקְדָּח` (`54:12`): `1×` OT (hapax).
  - `H5285` `נַעֲצוּץ` (`55:13`): `2×` OT (`Isa 7:19; 55:13`).
  - `H5636` `סִרְפַּד` (`55:13`): `1×` OT (hapax).
  - `52:14` `1QIsaᵃ`: Correctly notes `משחתי` (*I anointed*) per `brief_ISA.md` §5.6.
  - **`53:11` MT & DSS**: Primary tiers preserve MT `יִרְאֶה יִשְׂבָּע` **without inserting *light***; `exegetical_note` cites `1QIsaᵃ`, `1QIsaᵇ`, and Swete LXX (`δεῖξαι αὐτῷ φῶς`) for `יִרְאֶה אוֹר` strictly per `brief_ISA.md` §5.6.
  - `53:9` `בְּמֹתָיו`: Plural preserved in `OAV` (`in his deaths`), idiomatic singular in `OLV`/`ODV`, BDB `בָּמָה` / intensive plural documented.
- **Errors Caught & Fixed (`7` BDB/OSHB sub-tag or frequency errors!):**
  - `50:6` `H1460b` → `H1460a` (`גֵּו` *back*, BDB `c.ba.ac`, `Isa.xml` `1460 a`).
  - `50:11` `H2131b` → `H2131a` (`זִיקוֹת` *firebrands/sparks*, BDB `g.cc.af`, `Isa.xml` `2131 a`).
  - `51:6` `מָלַח II ... H4414b` (vs. `I ‘salt’`) → `מָלַח I ... H4414a` (vs. `II ‘salt’`, BDB `m.ca.aa` vs. `m.cb.ac`).
  - `51:23` `H1460b` → `H1460a` (`גֵּו` *back*, BDB `c.ba.ac`, `Isa.xml` `1460 a`).
  - `52:14` `H4893` → `H4893a` (clarifying BDB `מִשְׁחַת` `v.cq.ad` attested only here, while OSHB shares base `H4893` with `H4893b` `מָשְׁחָת` in `Lev 22:25`).
  - `52:15` `"all other eighteen OT Hiphil occurrences"` → **`"all other nineteen OT Hiphil occurrences"`** (verified across WLC/OSHB: `24×` total `H5137` = **`20` Hiphil** [`Isa 52:15` + `19` others: Exod 29:21; Lev 4:6, 17; 5:9; 8:11, 30; 14:7, 16, 27, 51; 16:14×2, 15, 19; Num 8:7; 19:4, 18, 19, 21] + **`4` Qal** [`Lev 6:20×2; 2 Kgs 9:33; Isa 63:3`]).
  - `53:12` `חָלַק II H2505b` → **`חָלַק I H2505a`** (`divide, apportion`, BDB `h.da.aa`, `Isa.xml` `2505 a`; `H2505b` / `h.db.aa` is *be smooth*).
  - `54:12` `H8121b` → **`H8121`** (`שֶׁמֶשׁ`, single BDB/OSHB entry `v.ei.ab`, sub-sense *pinnacle/battlement*).
  - `54:15` `גּוּר III ... H1481c` → **`גּוּר II ... H1481b`** (`stir up strife`, BDB `c.bg.aa`, `Isa.xml` `1481 b`; `גּוּר III` / `H1481c` is *dread*).

---

## 4. Complete Itemized Edit Log (`15` Surgical Edits)

| # | File | Verse | Field | Change Applied | Rationale |
|---:|---|---:|---|---|---|
| 1 | `ch_50.json` | `50:6` | `exegetical_note` | `H1460b` → `H1460a` | Verified `Isa.xml` `1460 a` & BDB `c.ba.ac` (*back*). |
| 2 | `ch_50.json` | `50:11` | `exegetical_note` | `H2131b` → `H2131a` | Verified `Isa.xml` `2131 a` & BDB `g.cc.af` (*firebrands/sparks*). |
| 3 | `ch_51.json` | `51:6` | `exegetical_note` | `מָלַח II ... H4414b, distinct from מָלַח I ‘salt’` → `מָלַח I ... H4414a, distinct from מָלַח II ‘salt’` | Verified `Isa.xml` `4414 a` & BDB `m.ca.aa` vs. `m.cb.ac`. |
| 4 | `ch_51.json` | `51:23` | `exegetical_note` | `H1460b` → `H1460a` | Verified `Isa.xml` `1460 a` & BDB `c.ba.ac` (*back*). |
| 5 | `ch_52.json` | `52:11` | `exegetical_note` | Reordered Swete LXX quote to exact `ἀπόστητε ἀπόστητε, ἐξέλθατε ἐκεῖθεν καὶ ἀκαθάρτου μὴ ἅψησθε, ἐξέλθατε ἐκ μέσου αὐτῆς, ἀφορίσθητε` | Exact Swete clause order in `01-Swete_word_with_punctuations.csv`. |
| 6 | `ch_52.json` | `52:14` | `exegetical_note` | `H4893` → `H4893a, attested only here in BDB; OSHB shares base H4893 with ritual-corruption מָשְׁחָת H4893b in Lev 22:25` | Disambiguates BDB hapax `מִשְׁחַת` (`v.cq.ad`) from shared base `H4893` in `Lev 22:25`. |
| 7 | `ch_52.json` | `52:15` | `exegetical_note` | `eighteen OT Hiphil occurrences` → `nineteen OT Hiphil occurrences` | Verified WLC/OSHB exact count (`20` Hiphil + `4` Qal = `24×` `H5137`). |
| 8 | `ch_53.json` | `53:3` | `exegetical_note` | Added morphological ambiguity note on `מִמֶּנּוּ` (`3ms` *from him* vs. `1cp` *from us*, tagged `Sp1cp` in OSHB) | Transparent OSHB morph alignment in the Suffering Servant Song. |
| 9 | `ch_53.json` | `53:8` | `exegetical_note` | `למוּת` → `למות` | Cleaned mixed unpointed/pointed Hebrew Vorlage citation. |
| 10 | `ch_53.json` | `53:12` | `literary` | `on behalf of the rebels.` → `on behalf of the transgressors.` | Preserves exact lexical echo of repeated `פֹּשְׁעִים` inside `53:12`. |
| 11 | `ch_53.json` | `53:12` | `exegetical_note` | `חָלַק II H2505b` → `חָלַק I H2505a` | Verified `Isa.xml` `2505 a` & BDB `h.da.aa` (*apportion/divide*). |
| 12 | `ch_54.json` | `54:12` | `exegetical_note` | `H8121b` → `H8121` (`BDB sub-sense ‘pinnacle/battlement’`) | No `b` homograph exists in OSHB or BDB (`v.ei.ab`). |
| 13 | `ch_54.json` | `54:15` | `exegetical_note` | `גּוּר III ... H1481c` → `גּוּר II ... H1481b` | Verified `Isa.xml` `1481 b` & BDB `c.bg.aa` (*stir up strife*). |
| 14 | `ch_55.json` | `55:3` | `exegetical_note` | `verbatim in Acts 13:34` → `nearly verbatim in Acts 13:34 (spelling Δαυὶδ and adding Δώσω ὑμῖν)` | Exact alignment between Swete `Δαυεὶδ` and SR `Δαυὶδ`. |
| 15 | `ch_55.json` | `55:5` | `exegetical_note` | `glorified her` → `glorified you`; clarified `pausal 2ms suffix` (tagged `2fs` in OSHB) | Matches 2ms `תֵדַע`/`אֱלֹהֶיךָ` and flags OSHB homograph tag accurately. |

---

## 5. Hard-Lock & Final Gate Verification

- **Poetic Structure:** `91/91` verses `is_poetry: true`, `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV`.
- **Typography & Banned Patterns:** `0` ASCII quotes, balanced curly quotes (multi-verse speech continuations `50:1–3`, `51:22–23`, `52:4–6`), `0` `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` bare OXIA, `0` stray `.` after `;`/`·`. All word ratios within `[0.85, 4.20]`.
- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch 50: ([], [])`
  - `ch 51: ([], [])`
  - `ch 52: ([], [])`
  - `ch 53: ([], [])`
  - `ch 54: ([], [])`
  - `ch 55: ([], [])`
- **`verify_major_prophets.py ISA` (filtered `ISA 50–55`):** `0` warnings and `0` non-auditor errors — only the `6` expected `missing auditor_model` notices (`auditor_model: ""` preserved for Pass 3).
