# Pass 2A Fidelity Audit Report — Habakkuk (`HAB`) 1–3 & Zephaniah (`ZEP`) 1–3

- **Scope:** `HAB 1–3` (`56` vv, `671` WLC tokens) + `ZEP 1–3` (`53` vv, `767` WLC tokens) — **`6` chapters · `109` verses · `1,438` WLC tokens**
- **Pass:** Pass 2A Fidelity Audit (word-by-word MT + OSHB morph + BDB + K/Q + Swete LXX CSV + SR-GNT + frequency/hapax + DSS checks)
- **Sources Verified:**
  - `sources/morphhb/wlc/Hab.xml`, `Zeph.xml` (and all 39 WLC XML files for OT-wide frequency/hapax checks)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml` (Roman-numeral homonym audit)
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`108` matched Swete verses; `ZEP 2:15` → `Zep.3:1`, `ZEP 3:1–2` → `Zep.3:2`)
  - `sources/SR/SR.tsv` (`Acts 13:41`, `Rom 1:17`, `Gal 3:11`, `Heb 10:37–38`)
  - `data/ot/glossary_minor_prophets.json` (`200` entries), `data/ot/HAB/brief_HAB.md`, `data/ot/ZEP/brief_ZEP.md`
  - External verification for Qumran `1QpHab` columns/lines and `Mur 88` (`MurXII`) extent of Habakkuk 3
- **`auditor_model` Policy:** Left strictly `""` on all `6` chapters (reserved for Pass 3).

---

## 1. Summary of Quantitative Ground Truth & Hard Locks

| Book | Ch | Verses | `H3068` | `H3069` | `H3050` | `H136` | `H430` | `H7585` | `OAV` YHWH | `OLV` Yahweh | `ODV` Yahweh | K/Q (vv/p) | Poetry vv | Prose vv | `auditor_model` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|
| `HAB` | 3 | 56 | 12 | 1 | 0 | 1 | 3 | 1 | 13 | 13 | 13 | 1/1 | 54 | 2 (`1:1, 3:1`) | `""` |
| `ZEP` | 3 | 53 | 33 | 1 | 0 | 1 | 5 | 0 | 34 | 34 | 34 | 2/2 | 52 | 1 (`1:1`) | `""` |
| **Total** | **6** | **109** | **45** | **2** | **0** | **2** | **8** | **1** | **47** | **47** | **47** | **3/3** | **106** | **3** | `""` |

- **Zero all-caps `LORD`**, zero ASCII quotes (`"` / `'`), 100% balanced curly quotes (`“ ”`), balanced parentheses & brackets, zero `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, zero doubled words, zero stray `*`/`_`, zero meta-language, exact `\n` poetry line parity across all `109/109` verses.
- **Divine-name compounds verified:**
  - `HAB 2:13`: `יְהוָה צְבָאוֹת` (`1×` in HAB) → `YHWH of hosts` / `Yahweh of Hosts` / `Yahweh of Hosts`
  - `HAB 3:19`: inverted `יְהוִהּ אֲדֹנָי` (`H3069+H136`, WLC mappiq/dagesh `U+05BC` on final `ה`) — confirmed **1 of 5** inverted OT occurrences (`Hab 3:19; Ps 68:21; 109:21; 140:8; 141:8`) → `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`
  - `ZEP 1:7`: `אֲדֹנָי יְהוִה` (`H136+H3069`, sole `H3069` in ZEP) → `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`
  - `ZEP 2:9–10`: `יְהוָה צְבָאוֹת` (`2×` in ZEP) → `YHWH of hosts` / `Yahweh of Hosts` / `Yahweh of Hosts`
- **Glossary locks verified:** `H4853` (`oracle` / `oracle [burden]` at `HAB 1:1`), `H530` (`by his faithfulness` in ALL 3 tiers at `HAB 2:4`), `H7585` (`Sheol` at `HAB 2:5`), `H5542` (`Selah` at `HAB 3:3, 9, 13`), `H7692` (`Shigionoth` at `HAB 3:1`), `H4941` (`4×` HAB, `4×` ZEP), `H7611` (`3×` ZEP: `2:7, 9; 3:13`), `H7725` + `H7622` (`restore their/your fortunes` at `ZEP 2:7, 3:20`).

---

## 2. Ketiv/Qere Registry Verification (`3/3` Pairs Verified Verbatim)

| Ref | WLC *Ketiv* | WLC *Qere* | Primary Text | `exegetical_note` Status |
|---|---|---|---|---|
| `HAB 3:14` | `פרזו` (sg) | `פְּרָזָיו` (pl, `H6518`) | *Qere* (`his warriors`) | Verbatim & accurate |
| `ZEP 2:7` | `שבותם` | `שְׁבִיתָם` (`H7622`) | *Qere* (`restore their fortunes`) | Verbatim & accurate |
| `ZEP 2:9` | `גוי` | `גּוֹיִי` (`H1471` + 1cs) | *Qere* (`my nation`) | Verbatim & accurate |

---

## 3. Swete LXX CSV & SR-GNT Verification

All Greek quotations across all `109` `exegetical_note` fields were programmatically verified against `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` (and NT parallels against `sources/SR/SR.tsv`). Key spot-checks:
- **`HAB 1:5`:** Swete `ἴδετε, οἱ καταφρονηταί, ...` and NT `Acts 13:41` (`SR.tsv`) verified.
- **`HAB 2:4`:** Swete `ἐὰν ὑποστείληται, οὐκ εὐδοκεῖ ἡ ψυχή μου ἐν αὐτῷ· ὁ δὲ δίκαιος ἐκ πίστεώς μου ζήσεται.` verified. NT parallels `Rom 1:17`, `Gal 3:11` (`Ὁ δὲ δίκαιος ἐκ πίστεως ζήσεται`), and `Heb 10:37–38` (`SR.tsv`: reversed couplet with `Ὁ δὲ δίκαιός μου ἐκ πίστεως ζήσεται`) verified — **sharpened in `HAB 2:4` note**.
- **`HAB 3:2`:** Swete `ἐν μέσῳ δύο ζῴων γνωσθήσῃ` verified.
- **`HAB 3:3, 9, 13`:** Swete `διάψαλμα` (`3×`) verified.
- **`HAB 3:16–19`:** Swete `ἐφυλαξάμην`, `εἰς λαὸν παροικίας μου`, `ἀπὸ βρώσεως`, `ἐγὼ δὲ ἐν τῷ κυρίῳ ἀγαλλιάσομαι, χαρήσομαι ἐπὶ τῷ θεῷ τῷ σωτῆρί μου`, and `τοῦ νικῆσαι ἐν τῇ ᾠδῇ αὐτοῦ` all verified verbatim.
- **`ZEP 1:2–3`:** Swete `Ἐκλείψει ἐκλιπέτω` and `καὶ ἀσθενήσουσιν οἱ ἀσεβεῖς` verified verbatim.
- **`ZEP 2:3`:** Swete `ἀποκρίνεσθε αὐτά` verified verbatim.
- **`ZEP 2:15` → Swete `Zep.3:1`:** Verified verbatim (`Αὕτη ἡ πόλις ἡ φαυλίστρια ... πᾶς ὁ διαπορευόμενος δι᾽ αὐτῆς συριεῖ καὶ κινήσει τὰς χεῖρας αὐτοῦ.`). Note that `data/ot/ZEP/ch_02.json` has `lxx_text` blank at `2:15` (documented in brief & `ZEP 2:15` `exegetical_note`).
- **`ZEP 3:1–2` → Swete `Zep.3:2`:** Verified verbatim (`ὢ ἡ ἐπιφανὴς, καὶ ἀπολελυτρωμένη πόλις, ἡ περιστερά· οὐκ εἰσήκουσεν φωνῆς, οὐκ ἐδέξατο παιδίαν...`).
- **`ZEP 3:9`:** Swete `εἰς γενεὰν αὐτῆς` and `ὑπὸ ζυγὸν ἕνα` verified verbatim.
- **`ZEP 3:17`:** Swete `καὶ καινιεῖ σε ἐν τῇ ἀγαπήσει αὐτοῦ` verified verbatim.
- **`ZEP 3:19–20`:** Swete `καὶ καταισχυνθήσονται` opens `Zep.3:20` (confirmed verbatim); `τὴν αἰχμαλωσίαν ὑμῶν` in `Zep.3:20` confirmed verbatim.
- **Note on non-error Greek citations:** `HAB 1:1` `τὸ λῆμμα` vs Swete opening-cap `ΤΟ λῆμμα`; `ZEP 1:1` nominative citation form `Σοφονίας` vs acc. `Σοφονίαν` in text; `ZEP 1:4` explanatory gloss `αἰσχύνη` (‘shame’). All accurate.

---

## 4. Programmatic Frequency, Hapax, BDB Homonym & DSS Checks

All numeric/exclusivity claims were verified across all 39 WLC XML files + BDB `BrownDriverBriggs.xml`:
- `HAB 1:1` (`הַנָּבִיא` in Twelve superscriptions): `3×` (`Hab 1:1; Hag 1:1; Zech 1:1`) — **confirmed**.
- `HAB 1:2` (`חָמָס` `H2555` in HAB 1–2): `6×` (`1:2, 3, 9; 2:8, 17, 17`) — **confirmed**.
- `HAB` hapax legomena: `H6127` (`מְעֻקָּל`, `1:4`), `H4041` (`מְגַמָּה`, `1:9`), `H5671` (`עַבְטִיט`, `2:6`), `H3714` (`כָּפִיס`, `2:11`), `H4589` (`מְעוֹרֵיהֶם`, `2:15`), `H7022` (`קִיקָלוֹן`, `2:16`), `H2253` (`חֶבְיוֹן`, `3:4`), `H5783` (`עוּר` III, `3:9`), `H6518` (`פְּרָזָיו`, `3:14` K/Q = 1 verse), `H5951` (`עֲלִיצֻתָם`, `3:14`), `H7517` (`רְפָתִים`, `3:17`) — **all confirmed `1×` OT**.
- `HAB 3:1` (`H7692` `שִׁגְיֹנוֹת`/`שִׁגָּיוֹן`): `2×` OT (`Hab 3:1; Ps 7:1`) — **confirmed**.
- `HAB 3:3` (`H5542` `סֶלָה`): `74×` OT (`71×` Psalms + `3×` Habakkuk) — **confirmed**.
- `HAB 3:19` (inverted `H3069+H136`): `5×` OT (`Hab 3:19; Ps 68:21; 109:21; 140:8; 141:8`) — **confirmed**.
- `ZEP 1:2` (`H5002` `נְאֻם` in ZEP): `5×` (`1:2, 3, 10; 2:9; 3:8`) — **confirmed**.
- `ZEP 1:3` (`H4384` `מַכְשֵׁלָה`): `2×` (`Isa 3:6; Zeph 1:3`) — **confirmed**.
- `ZEP 1:4` (`H3649` `כָּמָר`): `3×` (`2 Kgs 23:5; Hos 10:5; Zeph 1:4`) — **confirmed**.
- `ZEP 1:11` (`H5187` `נְטִיל`): `1×` — **confirmed**.
- `ZEP 1:14` (`H6873` `צָרַח`): `2×` (`Isa 42:13; Zeph 1:14`) — **confirmed**.
- `ZEP 1:17` (`H3894` `לָחוּם`): `2×` (`Job 20:23; Zeph 1:17`) — **confirmed**.
- `ZEP 2:7` (`H6485` `פָּקַד` in ch. 1): `3×` (`1:8, 9, 12`) — **confirmed**.
- `ZEP 2:9` (`H4476` `מִמְשַׁק` = `1×`; `H4379` `מִכְרֶה` = `1×`; `H2738` `חָרוּל` = `3×`: `Job 30:7; Prov 24:31; Zeph 2:9`) — **clarified in JSON!**
- `ZEP 2:14` (`H731` `אַרְזָה`): `1×` — **confirmed**.
- `ZEP 3:6` (`H6658b` `צָדָה` II Niphal): `1×` — **confirmed**.
- `ZEP 3:8` pangram: `27/27` Unicode Hebrew letters (all 22 consonants + 5 final forms) — **confirmed**.
- `ZEP 3:17` Leningrad spelling: `בְּקִרְבֵּך` lacks final sheva (`U+05DA` bare) — **confirmed in WLC `Zeph.xml`**.
- **WLC/OSHB morph quirks documented (translations already correct):**
  - `HAB 1:7`: `מִמֶּנּוּ` tagged `HR/Sp1cp` (correctly rendered 3ms `from himself`).
  - `HAB 2:18`: first `יֹצְרוֹ` tagged `3336` instead of verb `3335` (note correctly distinguishes `H3335`/`H3336`).
  - `ZEP 2:5`: `וְהַאֲבַדְתִּיךְ` tagged `Sp3fs` instead of `Sp2fs` (correctly rendered 2fs `you`).
  - `ZEP 3:19`: `עֹשֶׂה אֶת` tagged `H853` (`HTo`, matching `Ezek 22:14` `עֹשֶׂה אוֹתָךְ`).
- **DSS checks:** `1QpHab` column/line refs (`II, 1–3; IV, 9–10; VI, 3–5; VI, 8; VIII, 1–3; VIII, 3; XI, 3; XI, 9; XII, 1`) and `Mur 88` (`MurXII`, all 19/19 vv of `Hab 3`) verified.

---

## 5. Itemized Surgical Edits Applied (`12` Replacements Across `4` Files)

| # | Ref | Field | Issue / Category | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | `HAB 2:4` | `literary` | Lexical precision (`נֶפֶשׁ` vs `רוּחַ`) | `his spirit is puffed up` | `his soul is puffed up` | WLC `נַפְשׁוֹ` (`H5315`), matches `OAV` & `2:5` |
| 2 | `HAB 2:4` | `exegetical_note` | NT parallel precision | `while Hebrews 10:38 adapts the fuller Septuagint couplet to exhort perseverance.` | `while Hebrews 10:38 reverses the two clauses of the Septuagint couplet and shifts the possessive pronoun (ὁ δὲ δίκαιός μου ἐκ πίστεως ζήσεται, ‘my righteous one will live by faith’) to exhort perseverance.` | `sources/SR/SR.tsv` `Heb 10:38` |
| 3 | `HAB 2:8` | `dynamic` | Noun/suffix number fidelity | `on its cities and on everyone who lives in them.”` | `on the city and on everyone who lives in it.”` | WLC sg `קִרְיָה` + `בָהּ` |
| 4 | `HAB 2:11` | `exegetical_note` | Hebrew vocalization typo | `כָפִיס` (missing dagesh) | `כָּפִיס` | WLC `וְ/כָפִ֖יס` / lexical `כָּפִיס` (`H3714`) |
| 5 | `HAB 2:15` | `exegetical_note` | Missing Strong’s + DSS variant nuance | `חֵמָה (‘wrath / venom / fiery poison’)` … `reads מועדיהם (‘their festivals’) by metathesis` | `חֵמָה (‘wrath / venom / fiery poison,’ H2534)` … `reads מועדיהם (‘their festivals’) by resh/daleth interchange and metathesis (alongside חמתו ‘his wrath’)` | BDB `H2534`; `1QpHab XI, 3` |
| 6 | `HAB 2:17` | `dynamic` | Noun/suffix number fidelity (refrain) | `on its cities and on everyone who lives in them.` | `on the city and on everyone who lives in it.` | WLC sg `קִרְיָה` + `בָהּ` (matches `2:8`) |
| 7 | `HAB 3:6` | `exegetical_note` | **BDB homonym error** | `from נָתַר II, H5425` | `from נָתַר I, H5425a` | BDB `n.gl.aa` (`H5425a` = *spring/start up*; `II`/`H5425b` = *loosen*) |
| 8 | `HAB 3:17` | `exegetical_note` | Exact MT form vs lemma | `from the מִכְלָאָה ‘fold,’ H4356;` | `from the מִכְלָה (lemma מִכְלָאָה), ‘fold,’ H4356;` | WLC `מִ/מִּכְלָה` (`H4356`) |
| 9 | `HAB 3:19` | `exegetical_note` | Parallel verb accuracy | `(2 Sam 22:34; Ps 18:34 [EV 18:33]):` | `(2 Sam 22:34; Ps 18:34 [EV 18:33], though shifting ‘makes me stand’ [יַעֲמִידֵנִי] to ‘causes me to tread’ [יַדְרִכֵנִי]):` | WLC `2Sam 22:34`, `Ps 18:34`, `Hab 3:19` |
| 10 | `ZEP 2:9` | `exegetical_note` | Hapax precision | `two rare hapax legomena—מִמְשַׁק חָרוּל (... H4476 + H2738) and מִכְרֵה־מֶלַח (... H4379 + H4417)` | `two rare phrases built on hapax legomena—מִמְשַׁק חָרוּל (... מִמְשַׁק H4476 is a hapax, paired with חָרוּל H2738, 3× OT: Job 30:7; Prov 24:31; Zeph 2:9) and מִכְרֵה־מֶלַח (... מִכְרֶה H4379 is a hapax, paired with מֶלַח H4417)` | WLC full-OT scan |
| 11 | `ZEP 3:19` | `literary` | Locative idiom fidelity | `and I will turn their shame into praise and renown across all the earth.` | `and I will make them praised and renowned in every land of their shame.` | WLC `בְּכָל־הָאָרֶץ בָּשְׁתָּם` |
| 12 | `ZEP 3:19` | `exegetical_note` | OSHB morph note precision | `cf. Ezek 22:14` | `cf. Ezek 22:14 עֹשֶׂה אוֹתָךְ; tagged H853 in OSHB` | WLC `Zeph 3:19` & `Ezek 22:14` |

*(No edits required in `HAB ch_01.json` or `ZEP ch_01.json` — both passed word-by-word MT/OSHB/BDB/Swete verification cleanly.)*

---

## 6. Post-Edit Verification Results

- **`export_bible.audit_ot_chapter`:**
  - `HAB 1: ([], [])`
  - `HAB 2: ([], [])`
  - `HAB 3: ([], [])`
  - `ZEP 1: ([], [])`
  - `ZEP 2: ([], [])`
  - `ZEP 3: ([], [])`
- **`verify_minor_prophets.verify_book("HAB")`:** `0` warnings, `0` non-auditor issues (only expected `['HAB 1: missing auditor_model', 'HAB 2: missing auditor_model', 'HAB 3: missing auditor_model']`).
- **`verify_minor_prophets.verify_book("ZEP")`:** `0` warnings, `0` non-auditor issues (only expected `['ZEP 1: missing auditor_model', 'ZEP 2: missing auditor_model', 'ZEP 3: missing auditor_model']`).
- **Typography, quote balance, parenthesis/bracket balance, prose/poetry flags, line-count parity:** `100%` pass (`109/109` vv).
- **Status:** Ready for Pass 2B (Poetic Cadence / Originality) & Pass 3 (final `auditor_model` stamp).
