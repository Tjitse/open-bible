# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 4–9 (`DEU 4–9`)

> **Corpus Scope:** `translations/ot/DEU/ch_04.json`–`ch_09.json` (6 chapters, **182 verses**, **2,807 WLC/OSHB tokens**)
> **Primary Base Text:** Masoretic Text (MT) — Westminster Leningrad Codex (WLC, Public Domain) via `openscriptures/morphhb` (CC BY 4.0)
> **Secondary Witnesses Checked:** Swete Septuagint (`LXX`, 1909–1930, Codex Vaticanus `B` base), verified Qumran DSS / phylactery / mezuzah bounds (`brief_01_11.md` §7.1), Samaritan Pentateuch (`SP`), and Egyptian Nash Papyrus (non-Qumran)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — **UNMODIFIED**), and `translations/ot/EXO/ch_20.json` (Decalogue harmonization)
> **Stamp Rule:** `auditor_model` intentionally left `""` across all 6 chapters (reserved for Pass 3!)
> **Status:** **PASS — `0 errors, 0 warnings` across all 6 chapters (`export_bible.audit_ot_chapter('DEU', ch, src, tr)` for `ch` 4–9), 3 surgical apparatus precision edits applied.**

---

## 1. Per-Chapter Quantitative Audit Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`יהוה`) | `H3069` (`יְהוִה`) | Total Tetragrammaton | `H136` (`אֲדֹנָי`) | `H430` (`אֱלֹהִים`) | `H410` (`אֵל`) | K/Q Pairs | Poetic Verses | `auditor_model` | `export_bible` Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 4`** | 49 | 813 | 29 | 0 | **29** | 0 | 25 *(22 God / 3 god[s])* | 2 | 0 | 0 | `""` | **0 err / 0 warn** |
| **`DEU 5`** | 33 | 472 | 24 | 0 | **24** | 0 | 19 *(18 God / 1 gods)* | 1 | **1** (`5:10`) | 0 | `""` | **0 err / 0 warn** |
| **`DEU 6`** | 25 | 318 | 22 | 0 | **22** | 0 | 16 *(14 God / 2 gods)* | 1 | 0 | 0 | `""` | **0 err / 0 warn** |
| **`DEU 7`** | 26 | 412 | 20 | 0 | **20** | 0 | 19 *(16 God / 3 gods)* | 2 | **1** (`7:9`) | 0 | `""` | **0 err / 0 warn** |
| **`DEU 8`** | 20 | 293 | 13 | 0 | **13** | 0 | 11 *(10 God / 1 gods)* | 0 | **1** (`8:2`) | 0 | `""` | **0 err / 0 warn** |
| **`DEU 9`** | 29 | 499 | 33 | **1** (`9:26#6`) | **34** | **1** (`9:26#5`) | 8 *(8 God / 0 god)* | 0 | 0 | 0 | `""` | **0 err / 0 warn** |
| **TOTAL** | **182** | **2,807** | **141** | **1** | **142** | **1** | **98** *(88 God / 10 god[s])* | **6** | **3** | **0** | **`""`** | **0 err / 0 warn** |

### Formatting & Clean-Room Hard Gates
- **All-caps `LORD`:** `0` across all 182 verses × 3 tiers (`546` verse-tier strings).
- **Cross-tier divine-name leak (`Yahweh` in `OAV` / `YHWH` in `OLV` or `ODV`):** `0`.
- **Single square brackets `[...]` in `OLV`/`ODV`:** `0`.
- **Straight ASCII quotes (`'`/`"`) in tiers or `exegetical_note`:** `0`.
- **Balanced curly double quotes (`“...”`):** 100% balanced per chapter and per tier (`0` unclosed quotes, `0` negative depth, `0` nested double quotes); `0` unbalanced curly double quotes in `exegetical_note`.
- **Single curly quotes in `exegetical_note`:** Spot-checked all apparent mismatches (`5:9, 5:24, 8:2, 9:1, 9:5`); all 5 were genuine trailing possessives (`5:9’s`, `leaders’`, `8’s`, `scouts’`, `nations’`). **0 real imbalances.**
- **Stray markdown `*` or `_`:** `0` across all tiers and notes.
- **`ODV` `shall` / English contractions:** `0` across all 182 verses.
- **Poetry lock:** `is_poetry: false` and `0` `\n` newlines across all 182 verses (including the *Shema* `6:4–5` and Decalogue `5:6–21`).
- **Word-ratio bounds (`0.85–4.20`):** **MIN `0.95`** (`4:42` dynamic, `21w / 22t`), **MAX `3.80`** (`6:7` analytical, `38w / 10t`). All three 2-token prohibitions (`5:17–19`) stay strictly `<= 6w` (`4w`–`6w`, ratio `2.00`–`3.00`).
- **Automated OSHB gloss-trap leak scan (`30` trap regexes):** **`0` leaks** across all 546 verse-tier strings (`chameleon`, `fillets`, `seraphim`, `Leb Qamay`, `be occupied`, `be brutish`, `full of marrow`, `pebble`, `woven`, `despair`, `melting`, `shame`, `loathsome`, `kinsman`, `forasmuch`, `fortress`, `villagers`, `smoothness`, `be fat`, `foundation`, etc.).
- **Doubled adjacent words:** `0`.

---

## 2. Divine Name, Compound Title & *Ketiv/Qere* Verification

### 2.1 Exact Tetragrammaton & Compound Lock (`DEU 9:26#5–6`)
- **`OAV`:** Exactly `142×` `YHWH` (`141× H3068` + `1× H3069` at `9:26#6`), matching per-verse source counts identically.
- **`OLV`:** Exactly `142×` `Yahweh`, matching per-verse source counts identically.
- **`ODV`:** Exactly `142×` `Yahweh` (`>=` per-verse source count on every verse).
- **`DEU 9:26#5–6` (`אֲדֹנָי יְהוִה`, `H136 + H3069`, plus standalone `H3068` at `#3`):**
  - **`OAV`:** `And I prayed to YHWH and said, “Lord YHWH, ...` (**PASS — `Lord YHWH`**, 2× `YHWH`)
  - **`OLV`:** `And I prayed to Yahweh and said, “Lord Yahweh, ...` (**PASS — `Lord Yahweh`**, 2× `Yahweh`)
  - **`ODV`:** `I prayed to Yahweh and pleaded, “Sovereign Yahweh, ...` (**PASS — `Sovereign Yahweh`**, 2× `Yahweh`)
  - **Apparatus:** Explicitly documents `H3069` pointing, final Torah occurrence (`Gen 15:2, 8; Deut 3:24; 9:26`), and Swete LXX `Κύριε βασιλεῦ τῶν θεῶν` (*Lord, King of the gods*) plus the triple Exodus expansion. **Verified verbatim against `data/ot/DEU/ch_09.json` `lxx_text`.**

### 2.2 Lowercase `god` / `gods` (`H430`) & `H410` (`אֵל`) Audit
- Lowercase `god`/`gods` rendered strictly on all `10` foreign/hypothetical `H430` tokens: `4:7` (*a god*), `4:28` (*gods*), `4:34` (*any god*), `5:7` (*other gods*), `6:14` (2×: *other gods, gods*), `7:4` (*other gods*), `7:16` (*their gods*), `7:25` (*their gods*), `8:19` (*other gods*).
- All `6×` `H410` (`אֵל`) tokens rendered `God` (`4:24, 4:31, 5:9, 6:15, 7:9, 7:21`).

### 2.3 All 3 Masoretic *Ketiv/Qere* Pairs Verified

| Ref | Source `ketiv_qere` | *Ketiv* | *Qere* (Followed) | `OAV` / `OLV` / `ODV` Rendering | Note Documents `Ketiv` + `Qere`? | Witness Support Verified |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **`5:10`** | `[{'ketiv': 'מצותו', 'qere': 'מִצְוֺתָי'}]` | `מצותו` | **`מִצְוֺתָי`** (`#6`) | `my commandments` / `my commandments` / `my commands` | **YES** | LXX `τὰ προστάγματά μου`, SP, `4Q41`, `4Q37` |
| **`7:9`** | `[{'ketiv': 'מצותו', 'qere': 'מִצְוֺתָיו'}]` | `מצותו` | **`מִצְוֺתָיו`** (`#14`) | `his commandments` / `his commandments` / `his commands` | **YES** *(edited ordinal: `3rd of 4`)* | LXX `τὰς ἐντολὰς αὐτοῦ`, SP |
| **`8:2`** | `[{'ketiv': 'מצותו', 'qere': 'מִצְוֺתָיו'}]` | `מצותו` | **`מִצְוֺתָיו`** (`#21`) | `his commandments` / `his commandments` / `his commands` | **YES** | LXX `τὰς ἐντολὰς αὐτοῦ`, SP, `4Q30`, `4Q32`, `4Q33` |

---

## 3. Decalogue Harmonization (`DEU 5:6–21` ↔ `EXO 20:2–17`)

Compared programmatically tier-by-tier against `translations/ot/EXO/ch_20.json`:

| `DEU 5` ↔ `EXO 20` | Harmonization Result | Assessment |
| :--- | :--- | :--- |
| **`5:6` ↔ `20:2`** | **EXACT MATCH (OAV/OLV/ODV)** | 100% verbatim identical MT. **PASS.** |
| **`5:7` ↔ `20:3`** | **EXACT MATCH (OAV/OLV/ODV)** | Verbatim (maqqef only). **PASS.** |
| **`5:8` ↔ `20:4`** | Intentional diff (`OAV`/`OLV`) | Preserves omitted `וְ` asyndetic apposition (`a carved image, any likeness`); note cites LXX/SP/`4Q41` restoration. **PASS.** |
| **`5:9` ↔ `20:5`** | Intentional diff (`OAV`) | `OAV` reflects prefixed `וְ` (`and upon [the] third`); `OLV`/`ODV` smoothly harmonized; note flags plene `אָבוֹת` + `וְעַל־שִׁלֵּשִׁים`. **PASS.** |
| **`5:10` ↔ `20:6`** | **EXACT MATCH (OAV/OLV/ODV)** | Follows *Qere* `מִצְוֺתָי`; K/Q thoroughly documented. **PASS.** |
| **`5:11` ↔ `20:7`** | **EXACT MATCH (OAV/OLV/ODV)** | 100% verbatim identical MT. **PASS.** |
| **`5:12` ↔ `20:8`** | Intentional diff (all 3 tiers) | `שָׁמוֹר` (*Observe*) + `as Yahweh your God commanded you`. **PASS.** |
| **`5:13` ↔ `20:9`** | **EXACT MATCH (OAV/OLV/ODV)** | 100% verbatim identical MT. **PASS.** |
| **`5:14` ↔ `20:10`** | Intentional diff (all 3 tiers) | Ox/donkey expansion + servant-rest purpose clause; note documents Swete LXX `EXO 20:11` insertion inside `5:14` (verified verbatim in `lxx_text`). **PASS.** |
| **`5:15` ↔ `20:11`** | Intentional diff (all 3 tiers) | Exodus liberation rationale; note documents `4Q41` (`4QDeutⁿ`) appended Creation rationale. **PASS.** |
| **`5:16` ↔ `20:12`** | Intentional diff (all 3 tiers) | Both additions preserved (`as Yahweh your God commanded you` + `that it may go well with you`), `Eph 6:2–3` & LXX clause reversal verified, both `Sp2fs` pausal 2ms `לָךְ` (`#15, #22`) flagged. **PASS.** |
| **`5:17` ↔ `20:13`** | **EXACT MATCH (OAV/OLV/ODV)** | 2-token `murder` (`H7523`, 4w); 3-way permutation table complete in note. **PASS.** |
| **`5:18` ↔ `20:14`** | Intentional diff (`OAV`/`OLV`) | Prefixed `וְ` (`And you shall not commit adultery.`, 6w); `ODV` `5w`. LXX `Οὐ φονεύσεις` noted. **PASS.** |
| **`5:19` ↔ `20:15`** | Intentional diff (`OAV`/`OLV`) | Prefixed `וְ` (`And you shall not steal.`, 5w); `ODV` `4w`. LXX `Οὐ κλέψεις` noted. **PASS.** |
| **`5:20` ↔ `20:16`** | Intentional diff (`OAV`/`OLV`) | Prefixed `וְ` + `עֵד שָׁוְא` (*empty [false] witness* in `OAV`, contrasted with `EXO 20:16` `שָׁקֶר` in note). **PASS.** |
| **`5:21` ↔ `20:17`** | Intentional diff (all 3 tiers) | Wife-first (`אֵשֶׁת רֵעֶךָ`), distinct 2nd verb `תִתְאַוֶּה` (*crave/desire*), `שָׂדֵהוּ` (*his field*), prefixed `וְ`, SP Gerizim 10th Commandment documented. **PASS.** |

---

## 4. Key Cruces, Master Glossary & Text-Critical Audit

- **`DEU 4`:**
  - `4:2#11` `מִמֶּנּוּ`: Correctly translated 3ms **`from it`** (overriding OSHB `Sp1cp`). **PASS.**
  - `4:19#20` `חָלַק`: Correctly rendered **`allotted`** (`OAV`/`OLV`, *assigned* in `ODV`; overriding `be smooth`). **PASS.**
  - `4:24`: **`consuming fire`** in all 3 tiers (`Heb 12:29` / LXX `πῦρ καταναλίσκον` noted). **PASS.**
  - `4:29–30`: Swete LXX clause-boundary shift (`בַּצַּר לְךָ` = `ἐν τῇ θλίψει σου` moved onto end of `4:29`) verified verbatim in `lxx_text` and accurately documented. **PASS.**
  - `4:32#12`: Sole `בָּרָא` (`H1254a`) in Deuteronomy rendered **`created`** (overriding `be fat`). **PASS.**
  - `4:34#10`: `בְּמַסֹּת` rendered **`trials`** (overriding `despair; melting`); LXX `ἐν ὁράμασιν μεγάλοις` (*visions*) and omitted `Κύριος` verified verbatim. **PASS.**
  - `4:35, 39`: Absolute monotheism (*there is no other besides him* / *there is no other*). **PASS.**
  - `4:41–43`: Refuge cities **`Bezer / Ramoth / Golan`** (`4:43#2` overrides `fortress`); `4:42` `H7523` unintentional manslayer distinction documented. **PASS.**
  - `4:48`: **`Mount Sion`** (`H7865`, Sirion/Hermon — clearly distinguished from Jerusalem’s Zion `H6726`). **PASS.**
- **`DEU 5`:**
  - `5:27#10` `וְאַתְּ`: Rendered masculine 2ms addressing Moses (`and you yourself`), defective `Pp2fs` tag explicitly documented. **PASS.**
- **`DEU 6` (*Shema* & NT Citations):**
  - `6:4–5`: Prose (`is_poetry: false`), enlarged `ע`/`ד` (*`עֵד`*), LXX/Nash preamble verified verbatim in `lxx_text`, all **4 classical syntactic readings** explicitly listed, `מְאֹדֶךָ` (*might [muchness] / might / strength*), and `Mark 12:29–30; Matt 22:37; Luke 10:27; 1 Cor 8:6` documented. **PASS.**
  - `6:13, 16`: Temptation citations (`Matt 4:7, 10; Luke 4:8, 12`) and LXX `6:13` `κολληθήσῃ` plus / `6:16` 2ms `Οὐκ ἐκπειράσεις` verified verbatim. **PASS.**
  - `6:25`: Locked `צְדָקָה` = **`righteousness`** across all 3 tiers; LXX `ἐλεημοσύνη` documented. **PASS.**
- **`DEU 7`:**
  - `7:2`: `חָרַם` inf. abs. (`devoting-to-destruction you shall devote` / `devote them to complete destruction` / `completely destroy`). **PASS.**
  - `7:6`: Locked `סְגֻלָּה` = **`treasured possession`** (`treasured-possession` in `OAV`). **PASS.**
  - `7:7–8`: `חָשַׁק` (*set-affection / set his love / set his affection*, overriding `fillets`), sole Torah noun `אַהֲבָה` (`H160`) flagged, unusual WLC shureq `וּמִשָּׁמְרוּ` verified. **PASS.**
  - `7:9`: `הָאֵל הַנֶּאֱמָן` (*the faithful God*), `חֶסֶד` overrides `shame`, K/Q documented. **PASS.**
  - `7:13`: `שְׁגַר`/`עַשְׁתְּרֹת` rendered accurately and Canaanite Astarte/Shagar demythologization documented. **PASS.**
  - `7:20`: `הַצִּרְעָה` = **`the hornet`**. **PASS.**
  - `7:25–26`: Locked `תּוֹעֵבָה` (`abomination` / `detestable thing`) and contagious `חֵרֶם` (`devoted thing` / `thing set apart for destruction`). **PASS.**
- **`DEU 8`:**
  - `8:3`: `מוֹצָא` faithfully rendered without injecting `word` in `OAV`/`OLV` (*every utterance [going-forth]* / *everything that goes forth*), bridged to `word` in `ODV`; LXX `ῥήματι` / `θεοῦ` and `Matt 4:4; Luke 4:4` documented. **PASS.**
  - `8:4`: Swete LXX sandals plus (`τὰ ὑποδήματά σου οὐ κατετρίβη ἀπὸ σοῦ`) verified verbatim in `lxx_text`. **PASS.**
  - `8:15`: `נָחָשׁ שָׂרָף` rendered *fiery serpent(s)* / *venomous serpents* (overriding `seraphim`). **PASS.**
- **`DEU 9`:**
  - `9:4–6`: Threefold anti-meritocratic `צְדָקָה` = **`righteousness`** across all 3 tiers; `9:4b` Swete LXX homoioteleuton minus verified verbatim in `lxx_text`. **PASS.**
  - `9:19`: `יָגֹרְתִּי` = *dreaded / in dread / terrified*; LXX `ἔκφοβός εἰμι` (`Heb 12:21`) verified verbatim. **PASS.**
  - `9:26`: Hard compound lock verified (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) + LXX `Κύριε βασιλεῦ τῶν θεῶν`. **PASS.**

---

## 5. Strict Anti-Lacuna Qumran Audit (`brief_01_11.md` §7.1)

- **Prohibited / lacunose manuscripts checked:** `4Q28` (`4QDeutᵃ`), `4Q29` (`4QDeutᵇ`), `4Q36` (`4QDeutⁱ`), `4Q44` (`4QDeutᑫ`), `4Q46` (`4QpaleoDeutˢ`), `2Q11` (`2QDeutᵇ`), `Mas1c` (`MasDeut`), `P.Ryl.458` (`Rahlfs 957`).
  - **Result:** **`0` citations anywhere in `ch_04.json`–`ch_09.json`.**
- **Extant biblical & phylactery/mezuzah citations cross-checked verse-by-verse against `brief_01_11.md` §7.1:**
  - `4Q30` (`4QDeutᶜ`), `4Q31` (`4QDeutᵈ`), `4Q32` (`4QDeutᵉ`), `4Q33` (`4QDeutᶠ`), `4Q34` (`4QDeutᵍ`), `4Q37` (`4QDeutʲ`), `4Q38` (`4QDeutᵏ¹`), `4Q40` (`4QDeutᵐ`), `4Q41` (`4QDeutⁿ`), `4Q42` (`4QDeutᵒ`), `4Q43` (`4QDeutᵖ`), `4Q45` (`4QpaleoDeutʳ`), `1Q4` (`1QDeutᵃ`), `1Q5` (`1QDeutᵇ`), `5Q1` (`5QDeut`), `4QPhyl A/B/C/G/H/J/M/O` (`4Q128–130, 134–135, 137, 140, 142`), `4QMez B` (`4Q150`), and Egyptian Nash Papyrus.
  - **Result:** Every positive `Extant` claim falls strictly within verified DJD bounds (the only regex flags in automated scanning were parenthetical disclaimers explicitly marking lacunae: `5:12`, `5:16` noting `4Q37` lacunose; `5:30` noting `4Q41` lacunose!).

---

## 6. Itemized Surgical Edits Applied (`3` Edits Total)

Only 3 genuine, source-verified apparatus precision edits were applied across all 6 chapters (`0` main-text translation errors found; zero unnecessary churn):

| # | Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **`DEU 5:22`** | `exegetical_note` | `Swete LXX replaces ‘cloud’ with σκότος, γνόφος, θύελλα ‘darkness, gloom, whirlwind,’ matching 4:11` | `Swete LXX replaces ‘the cloud and the thick darkness’ with σκότος, γνόφος, θύελλα ‘darkness, gloom, whirlwind,’ matching 4:11` | MT `5:22` reads `הָאֵשׁ הֶעָנָן וְהָעֲרָפֶל` (*fire, cloud, and thick darkness*), whereas Swete LXX `5:22` reads `τοῦ πυρός· σκότος, γνόφος, θύελλα` — replacing **both** `the cloud` and `the thick darkness` with the three nouns. |
| 2 | **`DEU 7:9`** | `exegetical_note` | `MASORETIC KETIV/QERE (1 of 4 in Deut 1–11):` | `MASORETIC KETIV/QERE (3rd of 4 in Deut 1–11):` | Clarifies exact ordinal position among the 4 `Deut 1–11` K/Q pairs (`2:33`, `5:10`, **`7:9`**, `8:2`). |
| 3 | **`DEU 9:22`** | `exegetical_note` | `Token #1 תַּבְעֵרָה (‘Taberah,’ H8404; Num 11:1–3) prints etymological gloss ‘burning,’ and Tokens #3–4 קִבְרֹת הַתַּאֲוָה (‘Kibroth-hattaavah,’ H6914; Num 11:34) print ‘the graves of desire’` | `Token #1 וּבְתַבְעֵרָה (‘and at Taberah,’ תַּבְעֵרָה H8404; Num 11:1–3) prints etymological gloss ‘burning,’ and Tokens #3–4 וּבְקִבְרֹת הַתַּאֲוָה (‘and at Kibroth-hattaavah,’ H6914; Num 11:34) print ‘the graves of desire’` | Matches exact WLC/OSHB surface forms (`וּבְתַבְעֵרָה` at `#1` and `וּבְקִבְרֹת הַתַּאֲוָה` at `#3–4`). |

---

## 7. Final Post-Edit Verification Summary

- **`export_bible.audit_ot_chapter('DEU', ch, src, tr)` for `ch` in `4..9`:** **`0 errors, 0 warnings`** on all 6 chapters.
- **Unmodified protected files:** `glossary_pentateuch.json`, `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/` untouched.
- **`auditor_model`:** Remains `""` across `ch_04.json`–`ch_09.json` (ready for Pass 2B / Pass 3 stamping).
