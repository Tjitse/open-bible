# Wave L1 Pass 2A — Philological & Text-Critical Fidelity Audit: Leviticus 1–8 (`LEV 1–8`)

- **Scope:** Leviticus chapters 1–8 (`208` verses, `3,126` WLC/OSHB tokens)
- **Target Files Audited:** `translations/ot/LEV/ch_01.json`–`ch_08.json`
- **Source & Governance Cross-Checks:**
  - `data/ot/LEV/brief_01_15.md`
  - `data/ot/LEV/ch_01.json`–`ch_08.json` (WLC/OSHB + Swete LXX)
  - `data/ot/glossary_pentateuch.json` (146 locked entries)
  - `CHARTER.md` v2.0 (§5 Old Testament Governance)
  - `translations/ot/EXO/ch_28.json`, `ch_29.json`, `ch_40.json` (priestly vesting/ordination harmonization)
  - Live WLC/OSHB OT & Torah Strong’s counts across `data/ot/*`
- **`auditor_model` Status:** Left empty (`""`) across all 8 chapters per Pass 2A instructions (pending Pass 3 sign-off).
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 8 chapters (`ch_01`–`ch_08`).
- **Total Surgical Edits Applied:** **9 edits across 7 chapters** (`ch_01`: 1, `ch_02`: 0, `ch_03`: 1, `ch_04`: 1, `ch_05`: 1, `ch_06`: 2, `ch_07`: 1, `ch_08`: 2) — **1 `literary` edit**, **8 `exegetical_note` edits**.

---

## 1. Gate & Hard-Lock Verification Matrix

| Audit Criterion | Expected (`CHARTER.md` / `brief_01_15.md` / WLC) | Observed (`ch_01`–`ch_08`) | Status |
| :--- | :--- | :--- | :---: |
| **Verse Count** | `17 + 16 + 17 + 35 + 26 + 23 + 38 + 36 = 208` | `208` (exact 1:1 with source) | PASS |
| **`H3068` (`יהוה`) Parity** | `9 + 11 + 10 + 17 + 12 + 10 + 17 + 16 = 102×` | `OAV`: `102× YHWH`; `OLV`: `102× Yahweh`; `ODV`: `102× Yahweh` | PASS |
| **Forbidden `LORD` / `Jehovah`** | `0` across all tiers | `0` | PASS |
| **`H430` (`אֱלֹהִים`)** | `2×` (`2:13`, `4:22`) | `2×` (`God`), OSHB *rulers/judges/angels* overridden | PASS |
| **Masoretic *Ketiv/Qere* Pairs** | `0` in `LEV 1–8` (2 in `LEV 9–15` at `9:22`, `11:21`) | `0` | PASS |
| **Poetry Lock (`is_poetry: false`)** | `0` poetic verses across all 208 vv; `0` `\n` line breaks | `0` poetic verses; `0` `\n` | PASS |
| **Chapter/Verse Offsets (Swete LXX)** | `ch_05` `5:20–26` = `LXX 6:1–7`; `ch_06` `+7` (`6:1–16` = `LXX 6:8–23`, `6:17–23` = `LXX 6:24–30`); `ch_07` `+10` (`7:1–10` = `LXX 6:31–40`, `7:11–38` = `LXX 7:1–28`) | Verified verbatim against raw `lxx_text` in `data/ot/LEV/ch_05–07.json`; `0` misaligned citations | PASS |
| **`Sp1cp`→`3ms` `מִמֶּנּוּ` Mis-tags** | `14×` in `LEV 1–8` (`2:11#16; 3:14#2; 4:8#7, 19#5; 5:2#21, 3#12, 4#16; 6:8#2; 7:3#5, 14#2, 15#10, 16#14, 18#20; 8:11#2`) | All `14/14` translated as `3ms` and documented in `exegetical_note` | PASS |
| **`Sp2fs`→`2ms` Mis-tags** | `0` in `LEV 1–8` (both occur in `10:9, 14`) | `0` | PASS |
| ***Qere Perpetuum* `הִוא`** | `10×` in `LEV 1–8` (`2:6#8, 15#8; 5:12#17; 6:2#10, 10#10, 18#20, 22#8; 7:20#13, 21#23, 27#9`) + `1×` plene `הִיא` (`5:11#30`) | All `10/10` + `1` token indices exact; translated 3fs | PASS |
| **Five Offerings Locks** | `עֹלָה` (`H5930`), `מִנְחָה` (`H4503`), `שֶׁלֶם`/`זֶבַח שְׁלָמִים` (`H8002`), `חַטָּאת` (`H2403`), `אָשָׁם` (`H817`) | 100% locked across all tiers; `5:6–7` `אֲשָׁמוֹ` properly distinguished as *penalty* (`5:7 OLV` tightened in edit #4) | PASS |
| **`אִשֶּׁה` (`H801`) & `רֵיחַ נִיחֹחַ`** | `food offering` (`OLV`/`ODV`) / `food-offering` (`OAV`); `soothing aroma` (`OAV`) / `pleasing aroma` (`OLV`/`ODV`) | 100% locked; `0` archaic *offering made by fire* / *sweet savor* | PASS |
| **`הַכֹּהֵן הַמָּשִׁיחַ` (`H4899`)** | `4:3, 5, 16; 6:15` (all `4×` in Torah) | 100% locked *anointed priest*; `LXX 4:3` `ὁ ἀρχιερεὺς ὁ κεχρισμένος` & `4:5/16/6:22` `ὁ ἱερεὺς ὁ χριστός` verified | PASS |
| **`6:5` `H1197` (`וּבִעֵר`)** | Override OSHB *be brutish; be stupid* → *burn / kindle* | Properly rendered *burn* across all tiers and documented | PASS |
| **OSHB Gloss-Claim Accuracy** | Every quoted OSHB gloss matches raw `data/ot/LEV/*.json` | `0` mismatches post-edit (`6:19` fixed in edit #6) | PASS |
| **DSS / Masada / En-Gedi Bounds** | Strict DJD extant bounds; **`LEV 6` total DSS lacuna** | All positive citations strictly within bounds; `LEV 6` explicitly notes total lacuna with `0` DSS citations | PASS |
| **`LEV 8` ↔ `EXO 28–29` Harmonization** | Tunic, sash, robe, ephod, waistband, breastpiece, Urim & Thummim, turban, golden plate/holy crown, caps, basin/stand, ordination rites | All nouns, verbs, and locked terms aligned identically (`8:2, 7` note phrasing tightened) | PASS |
| **Quotes, Brackets, Markdown, `ODV` Rules** | `0` straight ASCII quotes, 100% balanced curly quotes, `0` `[...]` in `OLV`/`ODV`, `0` stray `*...*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` word-ratio warnings | All gates passed cleanly (`0 errors, 0 warnings`) | PASS |

---

## 2. Per-Chapter Divine Name & Edit Summary

| Chapter | Verses | `H3068` (`יהוה`) Verses | `H430` | `Sp1cp`→`3ms` | `הִוא` QP | Extant DSS/Masada/EGLev | Edits Applied |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| **`ch_01`** | 17 | `9` (`1, 2, 3, 5, 9, 11, 13, 14, 17`) | 0 | 0 | 0 | `4Q25` (`1:1–7`), `4Q24` (`1:11–17`), `4Q17` (`1:13–15, 17`), `EGLev` (`1:1–9`) | **1** (`exegetical_note`) |
| **`ch_02`** | 16 | `11` (`1, 2, 3, 8, 9, 10, 11×2, 12, 14, 16`) | 1 (`13`) | 1 (`11#16`) | 2 (`6, 15`) | `4Q17` (`2:1`), `4Q24` (`2:1–3, 5–16`), `EGLev` (`2:1–11`) | **0** |
| **`ch_03`** | 17 | `10` (`1, 3, 5, 6, 7, 9, 11, 12, 14, 16`) | 0 | 1 (`14#2`) | 0 | `4Q24` (`3:1, 8–14`), `4Q26a` (`3:2–8`), `4Q25` (`3:16–17`) | **1** (`exegetical_note`) |
| **`ch_04`** | 35 | `17` (`1, 2, 3, 4×2, 6, 7, 13, 15×2, 17, 18, 22, 24, 27, 31, 35`) | 1 (`22`) | 2 (`8#7, 19#5`) | 0 | `4Q25` (`4:1–6, 12–14, 23–28`), `Mas1a` (`4:3–9`), `11Q1` (`4:23–26`) | **1** (`exegetical_note`) |
| **`ch_05`** | 26 | `12` (`6, 7, 12, 14, 15×2, 17, 19, 20, 21, 25, 26`) | 0 | 3 (`2#21, 3#12, 4#16`) | 1 (`12`) + plene `הִיא` (`11`) | `4Q25` (`5:12–13`) | **1** (`literary`) |
| **`ch_06`** | 23 | `10` (`1, 7, 8, 11, 12, 13, 14, 15, 17, 18`) | 0 | 1 (`8#2`) | 4 (`2, 10, 18, 22`) | **NONE (total DSS lacuna)** | **2** (`exegetical_note`) |
| **`ch_07`** | 38 | `17` (`5, 11, 14, 20, 21, 22, 25, 28, 29×2, 30×2, 35×2, 36, 38×2`) | 0 | 5 (`3#5, 14#2, 15#10, 16#14, 18#20`) | 3 (`20, 21, 27`) | `4Q26b` (`7:19–26`) | **1** (`exegetical_note`) |
| **`ch_08`** | 36 | `16` (`1, 4, 5, 9, 13, 17, 21×2, 26, 27, 28, 29×2, 34, 35, 36`) | 0 | 1 (`11#2`) | 0 | `6Q2` (`8:12–13`), `4Q25` (`8:26–28`), `Mas1b` (`8:31, 33–34`) | **2** (`exegetical_note`) |
| **TOTAL** | **208** | **`102`** | **2** | **14** | **10** (+1 `הִיא`) | — | **9** |

---

## 3. Itemized Surgical Edits Applied

1. **`LEV 1:17` (`exegetical_note`) — Lexical Precision**
   - **Before:** `as the wealthy worshiper’s bull (v. 9) and ram/goat (v. 13):`
   - **After:** `as the wealthy worshiper’s bull (v. 9) and sheep/goat (v. 13):`
   - **Rationale:** `LEV 1:10` specifies `הַכְּשָׂבִים` (*sheep/lambs*, `H3775`) or `הָעִזִּים` (*goats*, `H5795`), never `אַיִל` (*ram*, `H352` — `0×` in `LEV 1–4`).

2. **`LEV 3:11` (`exegetical_note`) — Greek `κάρπωμα` / Charter `אִשֶּׁה` Alignment**
   - **Before:** `κάρπωμα Κυρίῳ (‘a pleasing aroma, a burnt offering to the Lord’).`
   - **After:** `κάρπωμα Κυρίῳ (‘a pleasing aroma, an offering to the Lord’).`
   - **Rationale:** Glossing Greek `κάρπωμα` as *a burnt offering* conflates it with `ὁλοκαύτωμα` (`עֹלָה`) and contradicts the Charter lock for `אִשֶּׁה` (*food offering*, never forcing "burnt/fire").

3. **`LEV 4:12` (`exegetical_note`) — Live WLC Occurrence Count (`H8211`)**
   - **Before:** `specifically the OT hapax שֶׁפֶךְ הַדֶּשֶׁן (שֶׁפֶךְ H8211 ‘pouring-out place’ + דֶּשֶׁן H1880 ‘fatty altar ashes,’ cf. 6:4 [Eng 6:11]).`
   - **After:** `specifically שֶׁפֶךְ הַדֶּשֶׁן (שֶׁפֶךְ H8211 ‘pouring-out place,’ 2× OT—both right here in 4:12—+ דֶּשֶׁן H1880 ‘fatty altar ashes,’ cf. 6:4 [Eng 6:11]).`
   - **Rationale:** Live WLC/OSHB count confirms `H8211` (`שֶׁפֶךְ`) occurs **`2×` in the OT** (tokens `#12` and `#20`, both in `LEV 4:12`), so calling it a bare hapax is imprecise.

4. **`LEV 5:7` (`literary`) — Intra-Chapter Consistency for `אֲשָׁמוֹ` (`H817`)**
   - **Before:** `then he shall bring to Yahweh as his penalty for the sin he has committed two turtledoves or two young pigeons,`
   - **After:** `then he shall bring to Yahweh as his penalty for guilt, for the sin he has committed, two turtledoves or two young pigeons,`
   - **Rationale:** Harmonizes `OLV 5:7` with `OLV 5:6` (*his penalty for guilt ... for the sin he has committed*) and the Pass 0 brief lock for `אֶת־אֲשָׁמוֹ ... לְחַטָּאת`.

5. **`LEV 6:8` (`exegetical_note`) — Greek `κάρπωμα` Gloss Alignment**
   - **Before:** `ἐπὶ τὸ θυσιαστήριον κάρπωμα ‘on the altar as a burnt offering’`
   - **After:** `ἐπὶ τὸ θυσιαστήριον κάρπωμα ‘on the altar as an offering’`
   - **Rationale:** Same `κάρπωμα` precision fix as `LEV 3:11`, keeping `ὁλοκαύτωμα` distinct from `κάρπωμα` in apparatus glosses.

6. **`LEV 6:19` (`exegetical_note`) — Exact OSHB Gloss Quotation (`H2691`)**
   - **Before:** `prints erroneous homograph H2691b gloss ‘settled abode; village.’`
   - **After:** `prints erroneous homograph H2691b gloss ‘settled abode; settlement; village.’`
   - **Rationale:** Matches the verbatim raw `gloss` field for `6:19#8 בַּחֲצַר` (`settled abode; settlement; village`) in `data/ot/LEV/ch_06.json`.

7. **`LEV 7:34` (`exegetical_note`) — Exact Cross-Reference Precision (`EXO 29:27–28`)**
   - **Before:** `Harmonized verbatim with Exod 29:27–28, grounding the priests’ livelihood`
   - **After:** `Harmonized in its core cultic terminology with Exod 29:27–28, grounding the priests’ livelihood`
   - **Rationale:** `EXO 29:27–28` uses 2ms/3rd-person command syntax, whereas `LEV 7:34` uses 1cs (*I have taken ... I have given*); only the locked cultic nouns/phrases match verbatim.

8. **`LEV 8:2` (`exegetical_note`) — Exact Cross-Reference Precision (`EXO 29:1–3`)**
   - **Before:** `Harmonized verbatim with Exod 29:1–3, 7, 14: six definite articles`
   - **After:** `Harmonized with Exod 29:1–3, 7, 14: six definite articles`
   - **Rationale:** `LEV 8:2` expands and rearranges `EXO 29:1`’s list (*Aaron and his sons ... garments ... anointing oil*) rather than reproducing it verbatim.

9. **`LEV 8:7` (`exegetical_note`) — Exact Cross-Reference Precision (`EXO 28:4, 8 & 29:5`)**
   - **Before:** `THREE OSHB CORRECTIONS & VERBATIM HARMONIZATION WITH EXOD 28:4, 8 & 29:5:`
   - **After:** `THREE OSHB CORRECTIONS & LEXICAL HARMONIZATION WITH EXOD 28:4, 8 & 29:5:`
   - **Rationale:** All six garment nouns match `EXO 28–29` verbatim, while vesting order runs inside-out (contrasting with `EXO 28:4`’s outside-in order).

---

## 4. Spot-Checked Live WLC OT & Torah Strong’s Counts

All counts verified directly against `data/ot/*` (5-book Torah + full 39-book OT):

- `H3068` (`יהוה`): `6,521` OT / `1,815` Torah (`LEV`: `311`, `LEV 1–15`: `149`, `LEV 1–8`: `102`)
- `H430` (`אֱלֹהִים`): `2,599` OT / `812` Torah (`LEV`: `53`, `LEV 1–15`: `4`, `LEV 1–8`: `2`)
- `H7133` (`קָרְבָּן`): `82` OT / `78` Torah (`LEV`: `40`, `NUM`: `38`) — first at `LEV 1:2`
- `H5930` (`עֹלָה`): `288` OT / `148` Torah (`LEV`: `62`, `LEV 1–15`: `53`)
- `H4503` (`מִנְחָה`): `211` OT / `113` Torah (`LEV`: `36`, `LEV 1–15`: `32`)
- `H8002` (`שֶׁלֶם`): `87` OT / `54` Torah (`LEV`: `30`, `LEV 1–15`: `26`)
- `H2403` (`חַטָּאת`): `294` OT / `142` Torah (`LEV`: `82`, `LEV 1–15`: `61`)
- `H817` (`אָשָׁם`): `46` OT / `33` Torah (`LEV`: `27`, `LEV 1–15`: `24`)
- `H801` (`אִשֶּׁה`): `65` OT / `63` Torah (`LEV`: `42`, `LEV 1–15`: `28`)
- `H234` (`אַזְכָּרָה`): `7` OT / `7` Torah (`LEV 2:2, 9, 16; 5:12; 6:8; 24:7; NUM 5:26`)
- `H6309` (`פֶּדֶר`): `3` OT (`LEV 1:8, 12; 8:20`)
- `H4454` (`מָלַק`): `2` OT (`LEV 1:15; 5:8`)
- `H4680` (`מָצָה`): `7` OT / `2` Torah (`LEV 1:15; 5:9`)
- `H4760` (`מֻרְאָה`): `1` OT (`LEV 1:16`)
- `H5133` (`נוֹצָה`): `4` OT / `1` Torah (`LEV 1:16`)
- `H7061` (`קָמַץ`): `3` OT (`LEV 2:2; 5:12; NUM 5:26`)
- `H4227` (`מַחֲבַת`): `5` OT / `3` Torah (`LEV 2:5; 6:14; 7:9`)
- `H6626` (`פָּתַת`): `1` OT (`LEV 2:6`)
- `H4802` (`מַרְחֶשֶׁת`): `2` OT (`LEV 2:7; 7:9`)
- `H1643` (`גֶּרֶשׂ`): `2` OT (`LEV 2:14, 16`)
- `H451` (`אַלְיָה`): `5` OT (`EXO 29:22; LEV 3:9; 7:3; 8:25; 9:19`)
- `H6096` (`עָצֶה`): `1` OT (`LEV 3:9`)
- `H8211` (`שֶׁפֶךְ`): `2` OT (`LEV 4:12` bis — updated in edit #3)
- `H4899` (`מָשִׁיחַ`): `39` OT / `4` Torah (`LEV 4:3, 5, 16; 6:15`)
- `H981` (`בָּטָא`): `4` OT / `2` Torah (`LEV 5:4` bis)
- `H3776` (`כִּשְׂבָּה`): `1` OT (`LEV 5:6`)
- `H5997` (`עָמִית`): `12` OT / `11` Torah (`LEV` 11×; `ZEC 13:7`)
- `H8667` (`תְּשׂוּמֶת`): `1` OT (`LEV 5:21`)
- `H4169` (`מוֹקְדָה`): `1` OT (`LEV 6:2`)
- `H1197` (`בָּעַר`): `94` OT / `26` Torah (`LEV`: `1` at `6:5`)
- `H7246` (`רָבַךְ`): `3` OT / `2` Torah (`LEV 6:14; 7:12; 1CH 23:29`)
- `H8601` (`תֻּפִין`): `1` OT (`LEV 6:14`)
- `H4838` (`מָרַק`): `3` OT / `1` Torah (`LEV 6:21`)
- `H7857` (`שָׁטַף`): `31` OT / `3` Torah (`LEV 6:21; 15:11–12`)
- `H6292` (`פִּגּוּל`): `4` OT / `2` Torah (`LEV 7:18; 19:7; ISA 65:4; EZK 4:14`)
- `H8263` (`שֶׁקֶץ`): `11` OT / `9` Torah (`LEV 7:21; 11:10–42`)
- `H8441` (`תּוֹעֵבָה`): `117` OT / `27` Torah (`LEV 1–15`: `0`)
- `H8451` (`תּוֹרָה`): `219` OT / `56` Torah (`LEV 1–15`: `15`)
- `H640` (`אָפַד`): `2` OT (`EXO 29:5; LEV 8:7`)
- `H4021` (`מִגְבָּעָה`): `4` OT (`EXO 28:40; 29:9; 39:28; LEV 8:13`)
- `H352` (`אַיִל`): `185` OT / `117` Torah (`LEV 8`: `9×`)
- `H1285` (`בְּרִית`): `284` OT / `82` Torah (`LEV 1–15`: `1` at `2:13`)
- `H5545` (`סָלַח`): `47` OT / `20` Torah (`LEV 1–15`: `9`, `LEV 4–5`: `9`)
- `H3722` (`כָּפַר`): `103` OT / `79` Torah (`LEV`: `49`, `LEV 1–15`: `29`)
