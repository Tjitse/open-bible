# Pass 2A Audit Report — Lexical, Grammatical & Text-Critical Fidelity (`GEN 1–3`, 80 Verses)

- **Scope:** Genesis 1–3 (`GEN 1`: 31 vv., `GEN 2`: 25 vv., `GEN 3`: 24 vv. — **80 verses**, **1,109 WLC/OSHB tokens**)
- **Audited Files:** `translations/ot/GEN/ch_01.json`, `translations/ot/GEN/ch_02.json`, `translations/ot/GEN/ch_03.json`
- **Reference Sources:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (55 locked Pentateuch lemmas), `data/ot/GEN/brief_01_03.md`, `data/ot/GEN/ch_{01..03}.json` (WLC/OSHB + Swete LXX), full 39-book WLC/OSHB corpus scan (`data/ot/*`), and `data/ot/lexicon_bdb.json`
- **Surgical Edits Applied:** **6** total (`ch_01.json`: **3**; `ch_02.json`: **0**; `ch_03.json`: **3**)
- **Automated Gate (`audit_ot_chapter`):** **0 errors, 0 warnings** across all 3 chapters (80/80 verses)

---

## 1. Itemized Surgical Edits Applied

| # | Ref | Tier / Field | Original Text | Corrected Text | Evidence & Rationale |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `GEN 1:9` | `exegetical_note` | `קָוָה II (H6960b, ‘be gathered, collected’, 3× OT)` | `קָוָה II (H6960b, ‘be gathered, collected’, 2× OT: here and Jer 3:17)` | Full 39-book WLC/OSHB scan confirms `H6960` Niphal (`קָוָה II`) occurs **2×** in MT (`GEN 1:9` `יִקָּווּ` and `JER 3:17` `וְנִקְוּוּ`). The brief’s `3× OT` count conflated `קָוָה II` with noun `מִקְוֶה II` (`H4723c`, 3× in Torah). |
| 2 | `GEN 1:11` | `literary` (`OLV`) | `and fruit trees upon the earth bearing fruit according to their kind, with its seed inside.` | `and fruit trees upon the earth bearing fruit according to their kind, with their seed inside.` | Fixes intra-clause English pronoun number clash (`fruit trees … their kind, with its seed` → `with their seed`). `OAV` retains Hebrew singular collective `tree[s] … its kind, whose seed [is] in it`. |
| 3 | `GEN 1:12` | `literary` (`OLV`) | `and trees bearing fruit with its seed inside, according to their kinds.` | `and trees bearing fruit with their seed inside, according to their kinds.` | Same intra-clause pronoun number clash (`trees … with its seed inside, according to their kinds` → `with their seed`). |
| 4 | `GEN 3:2` | `analytical` (`OAV`) | `“From [the] fruit of [the] trees of the garden we may eat;` | `“From [the] fruit of [the] tree[s] of the garden we may eat;` | Hebrew `עֵץ־הַגָּן` is singular collective (`tree`, not `עֲצֵי`). Aligns `OAV` bracket discipline with `GEN 1:11, 12` (`tree[s]`, `plant[s]`). |
| 5 | `GEN 3:8` | `analytical` (`OAV`) | `in [the] midst of [the] trees of the garden.` | `in [the] midst of [the] tree[s] of the garden.` | Hebrew `בְּתוֹךְ עֵץ הַגָּן` uses singular collective `עֵץ` (`tree`). Same `OAV` bracket alignment as `GEN 3:2`. |
| 6 | `GEN 3:22` | `dynamic` (`ODV`) | `takes from the tree of life as well, eats it, and lives forever—”` | `takes from the tree of life as well, eats from it, and lives forever—”` | Hebrew `וְאָכַל` has no object suffix and follows `מֵעֵץ הַחַיִּים`; `eats it` reads awkwardly as eating *the tree*, whereas `eats from it` accurately conveys partitive sense while preserving the aposiopesis em-dash. |

---

## 2. Divine Name Policy Verification (`H3068` / `H430`, `CHARTER.md` §5.1)

Every single occurrence of `H3068` (`יהוה` / `יְהֹוָה`) and `H430` (`אֱלֹהִים`) was audited token-by-token:

- **Total `H3068` in `GEN 1–3`:** **20×** (`GEN 1`: **0×**; `GEN 2`: **11×**; `GEN 3`: **9×**). **0×** `H3069`.
- **Compound `יְהוָה אֱלֹהִים` (`20/20` exact match):**
  - `GEN 2`: `2:4, 5, 7, 8, 9, 15, 16, 18, 19, 21, 22` (`11×`)
  - `GEN 3`: `3:1, 8 (2×), 9, 13, 14, 21, 22, 23` (`9×`)
  - **`OAV` (`analytical`):** **20/20** read **`YHWH God`** (zero leaked `Yahweh`).
  - **`OLV` (`literary`):** **20/20** read **`Yahweh God`** (zero leaked `YHWH`).
  - **`ODV` (`dynamic`):** **20/20** read **`Yahweh God`** (zero leaked `YHWH`).
- **Prohibited `LORD`:** **0** occurrences of all-caps `LORD` across all 3 tiers in all 80 verses.
- **Bare `אֱלֹהִים` in serpent/woman dialogue:** Verified preserved in `GEN 3:1b` (`H430`), `3:3` (`H430`), and `3:5` (`H430` 2×) — **zero** leaked `YHWH` or `Yahweh`.
- **`GEN 2:4` Apparatus Note:** Confirmed present and complete — documents consonantal `יהוה` (traditionally *Yahweh*), Masoretic *Qere Perpetuum* (`ʾădōnāy`), traditional English small-caps `LORD` convention, and Swete LXX/NT `Κύριος` (including verified exact count: Swete LXX prints `Κύριος ὁ θεός` **15×** vs. bare `ὁ θεός` **5×** at `2:5, 7, 9, 19, 21`).

---

## 3. Master Glossary Verification (All 55 Locked Pentateuch Lemmas)

Every one of the **55** Strong’s IDs in `data/ot/glossary_pentateuch.json` appearing across `GEN 1–3` was checked against the translated tiers:

- **`בָּרָא` (`H1254a`) vs. `עָשָׂה` (`H6213`) vs. `יָצַר` (`H3335`) vs. `בָּנָה` (`H1129`):** Cleanly distinguished on every occurrence (`1:1, 21, 27 [3×], 2:3, 4` = *create*; `2:7, 8, 19` = *form/shape*; `2:22` = *built* in `OAV`/`OLV`, *fashioned* in `ODV`; `עָשָׂה` = *make/do/produce*). Zero leaked OSHB homograph gloss `be fat`.
- **`רוּחַ` (`H7307`):** `1:2` (`Spirit [wind] of God` / `Spirit of God`), `3:8` (`breeze [wind] of the day` / `cool breeze of the day` / `evening breeze`).
- **`רָחַף` (`H7363b`):** `1:2` *hovering* across all 3 tiers (zero leaked `grow soft`).
- **`רָקִיעַ` (`H7549`):** `expanse` across all 7 verses (`1:6, 7, 8, 14, 15, 17, 20`).
- **`מִין` (`H4327`):** `kind` / `kinds` across all 5 verses (`1:11, 12, 21, 24, 25`).
- **`מוֹעֵד` (`H4150`):** `appointed-times` (`OAV`), `appointed times` (`OLV`), `appointed seasons` (`ODV`) in `1:14`, with liturgical calendar note referencing Lev 23 / Num 28–29.
- **`תַּנִּין` (`H8577b`):** `sea-monsters` (`OAV`), `sea creatures` (`OLV`/`ODV`) in `1:21` (zero leaked `jackal`).
- **`נֶפֶשׁ חַיָּה` (`H5315` + `H2416`):** `living being` (`2:7`, `OAV` adds `[soul]`) and `living creature(s)` (`1:20, 21, 24, 30; 2:19`). Zero occurrences of `immortal soul` or `living soul`; zero leaked `kinsfolk`.
- **`אָדָם` (`H120`/`H121`) / `אֲדָמָה` (`H127`):** Locked progression `humankind`/`humanity` (`1:26–27`), `a man`/`no one` (`2:5`), `the man` (`2:7–3:24`), shifting to `Adam` at anarthrous `לְאָדָם` (`3:17, 21` and `3:20` `ODV`). `אֲדָמָה` strictly `ground` (`soil` in `ODV`), distinct from `אֶרֶץ` (`earth`/`land`).
- **`צֶלֶם` (`H6754`) / `דְּמוּת` (`H1823`):** `image` / `likeness` in `1:26–27`.
- **`רָדָה` (`H7287a`) / `כָּבַשׁ` (`H3533`):** `have dominion` / `rule over` (`1:26, 28`; zero leaked `scrape out`) and `subdue` (`1:28`).
- **`שָׁבַת` (`H7673`) / `קָדַשׁ` (`H6942`):** `ceased [rested]` / `rested` (`2:2–3`) and `set it apart as holy` / `made it holy` / `set it apart as sacred` (`2:3`).
- **`עָבַד` (`H5647`) / `שָׁמַר` (`H8104`):** `work`/`cultivate` (`2:5, 15; 3:23`) and `keep`/`care for` (`2:15`) → `guard` (`3:24`), preserving the Levitical inclusio.
- **`עֵזֶר כְּנֶגְדּוֹ` (`H5828`):** `helper corresponding-to-him` (`OAV`), `helper corresponding to him` (`OLV`), `helper suited to him` (`ODV`) in `2:18, 20`.
- **`דָּבַק` (`H1692`) / `בָּשָׂר` (`H1320`):** `cling`/`clings` (`2:24`) and `flesh` (`2:21, 23, 24`).
- **`עָרוֹם` (`H6174`) / `עָרוּם` (`H6175`):** `naked` (`2:25`) → `shrewd [crafty]` / `crafty` / `craftiest` (`3:1`), paronomasia documented in apparatus.
- **`אֵיבָה` (`H342`) / `זֶרַע` (`H2233`) / `שׁוּף` (`H7779`):** `enmity` (`hostility` `ODV`), singular `seed`/`offspring` (zero `descendants`), and double `strike [crush] ... strike` (`OAV`) / `crush ... strike` (`OLV`/`ODV`) in `3:15`.
- **`עִצָּבוֹן` (`H6093`) / `תְּשׁוּקָה` (`H8669`) / `מָשַׁל` (`H4910`):** `painful toil` linking `3:16a` and `3:17`, `desire` (`3:16`, noting both `GEN 4:7` and MT `SNG 7:11`), and `rule` (`1:18; 3:16`).
- **`אָרַר` (`H779`) / `עָפָר` (`H6083`) / `כְּרוּב` (`H3742`) / `טוֹב` (`H2896`) / `רַע` (`H7451`):** **100%** aligned across all three tiers (`curse`/`cursed`, `dust`, `cherubim`, `good`, `evil`).
- **Minor Observation (`GEN 2:10`):** `OAV` renders `יִפָּרֵד וְהָיָה` as past `divided [parted] and became` while the note mentions habitual `‘would divide/part’`. Both are grammatically defensible in past-time excursus context; left untouched to avoid unnecessary prose churn.

---

## 4. Verbal Stems, Morphology & Syntax Audit

| Feature | Reference | Status | Notes |
| :--- | :--- | :-: | :--- |
| Anarthrous `בְּרֵאשִׁית` + finite Qatal `בָּרָא` | `1:1` | PASS | Independent main clause across all 3 tiers; construct reading documented in note. |
| Triple *vav*-disjunctive background | `1:2` | PASS | Rendered `Now the earth was…` (no false sequential `and`, no `became`). |
| First *wayyiqtol* + jussive | `1:3` | PASS | Crisp fiat + fulfillment (`Let there be light … there was light`). |
| Cardinal `יוֹם אֶחָד` | `1:5` | PASS | `day one` in **all 3 tiers**; definite article reserved for `the sixth day` (`1:31`). |
| Deliberative plural cohortative `נַעֲשֶׂה` | `1:26` | PASS | `Let us make`; three major scholarly interpretations surveyed objectively. |
| MT *lectio difficilior* `בַּיּוֹם הַשְּׁבִיעִי` | `2:2` | PASS | Follows MT *seventh day* (`By the seventh day` in `OLV`/`ODV`); LXX/SP *sixth day* noted. |
| *Toledot* chiasm & periodic clause | `2:4–7` | PASS | Reversed `earth and heavens` (`2:4b`) → background (`2:5–6`) → main apodosis (`2:7`). |
| Infinitive absolute intensification | `2:16, 17; 3:4, 16` | PASS | `eating you may eat` / `dying you shall die` / `Not dying shall you [pl.] die!` / `Multiplying I will multiply`. |
| Homonymous `מִמֶּנּוּ` (3ms vs. 1cp) | `2:17 (2×), 3:3, 3:11, 3:17` vs. `3:22` | PASS | All five 3ms occurrences rendered **`from it`** (overriding OSHB `Sp1cp`); `3:22` rendered **`of us`** (genuine 1cp). |
| Tiberian 2ms pausal `לָךְ` at *atnaḥ* | `3:18` | PASS | Addressed to Adam (`for you`, overriding OSHB `Sp2fs`). |
| Pentateuchal epicene `הִוא` | `2:12; 3:12, 20` | PASS | Accurately rendered feminine singular and explained in notes. |
| Syntactic aposiopesis `וְעַתָּה פֶּן־…` | `3:22` | PASS | Broken-off syntax preserved with em-dash across all 3 tiers (`ODV` edited from `eats it` → `eats from it`). |
| Archaic construct `חַיְתוֹ־אֶרֶץ` | `1:24` | PASS | Verified in all 5 parallel OT refs (`Ps 50:10; 79:2; 104:11, 20; Isa 56:9`). |

---

## 5. Verified DSS, Swete LXX & SP Apparatus Audit

### 5.1 Qumran Dead Sea Scrolls Bounds Check
- **Excluded manuscripts:** **`4QGenʲ` (`4Q9`)** = **0 citations**; **`4QGenʰ-para` (`4Q8b`)** = **0 citations**.
- **Extant bounds verified 100% across every cited verse:**
  - `1QGen` (`1Q1`): cited strictly within `1:18–21` and `3:11–14`.
  - `4QGenᵇ` (`4Q2`): cited strictly within `1:1–28`, `2:14–19`, and cautiously noted as a debated/fragmentary proposed join at `3:22`.
  - `4QGenᵈ` (`4Q4`): cited strictly within `1:18–27`.
  - `4QGenᵍ` (`4Q7`): cited strictly within `1:1–11`, `1:13–22`, `2:6–7`; parablepsis skip of `1:12` accurately documented.
  - `4QGenʰ¹` (`4Q8`): cited strictly within `1:8–10`; `1:9` `מקוה` variant accurately documented.
  - `4QGenʰ²` (`4Q8a`): cited strictly within `2:17–18`.
  - `4QGenᵏ` (`4Q10`): cited strictly within `1:9`, `1:13–16`, `1:26–28`, `2:1–3`, `3:1–2`; **`2:2` day-number word explicitly marked lacunose** (never cited as supporting *sixth* or *seventh*).

### 5.2 Swete LXX Verification
Every Greek quotation in `exegetical_note` across all 80 verses was checked accent-insensitively against `data/ot/GEN/ch_{01..03}.json`:
- Verified **100%** verbatim (with expected lemma-form citations such as `ἄβυσσος`, `ποιέω`, `φωστήρ`, `καταπαύω`, `ἁγιάζω`, `πλάσσω`, `πλευρά`).
- `2:4–3:23` count verified: `Κύριος ὁ θεός` (`15×`) vs. bare `ὁ θεός` (`5×`: `2:5, 7, 9, 19, 21`).
- `2:25` versification shift verified: blank in `data/ot/GEN/ch_02.json` at `2:25`, present verbatim at the opening of `3:1` in `ch_03.json`.
- `2:18` `βοηθὸν κατ᾽ αὐτόν` vs. `2:20` `βοηθὸς ὅμοιος αὐτῷ` verified verbatim.
- `3:11` `τούτου μόνου`, `3:15` masculine `αὐτός` + `τηρήσει/τηρήσεις`, `3:16` `ἡ ἀποστροφή σου`, `3:17` `ἐν τοῖς ἔργοις σου`, `3:20` `Ζωή`, `3:24` `αὐτόν` + `καὶ ἔταξεν` all verified verbatim.

### 5.3 Empirical WLC/OSHB Rare-Word Count Audit (39 OT Books)
25 numeric rarity claims across `exegetical_note`s were scanned across all 39 books in `data/ot/`. **24/25** matched exactly (`H7549` 17/9, `H4723` 3 Torah, `H8577b` 14, `H108` 2, `H6376` 1, `H916` 2, `H2313` 2, `H5828` 21/16 God, `H8639` 7, `H6763` 41/21/19, `H6174` 16/1, `H8609` 4, `H1512` 2, `H342` 5, `H7779` 4, `H2032` 3, `H6093` 3, `H8669` 3, `H1863` 2, `H2188` 1, `H2332` 2, `H3801` 29, `H3858` 2, `H6942` 1 Gen). The **1** mismatch (`H6960b` `3× OT` → **`2× OT: here and Jer 3:17`** at `GEN 1:9`) was fixed.

---

## 6. Hard Typography, Schema & Automated Gate Results

- **Single `[...]` in `OLV`/`ODV`:** **0** violations
- **Double `[[...]]` in `GEN 1–3`:** **0** (none warranted)
- **Straight ASCII quotes (`'`/`"`) in all fields:** **0** violations
- **Balanced curly quotes (double & single across all tiers and notes):** **100%** (`CH 1`: 16/16; `CH 2`: 3/3; `CH 3`: 13/13 `OAV`/`OLV`, 14/14 `ODV`)
- **Stray markdown `*italic*` in `exegetical_note`:** **0** violations
- **Exact `is_poetry: true` flags (with `\n` cola breaks across all 3 tiers):** **EXACT MATCH** — `1:27`, `2:23`, `3:14`, `3:15`, `3:16`, `3:17`, `3:18`, `3:19` (`is_poetry: false` on all other 72 verses)
- **Pipeline validator (`from export_bible import audit_ot_chapter`):**
  ```
  GEN 1: 0 errors, 0 warnings (31 verses)
  GEN 2: 0 errors, 0 warnings (25 verses)
  GEN 3: 0 errors, 0 warnings (24 verses)
  TOTAL: 0 errors, 0 warnings
  ```
