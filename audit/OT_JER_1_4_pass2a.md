# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 1–4

- **Scope:** `json/ot/JER/ch_01.json` – `ch_04.json` (`4` chapters, `112` verses, `1,610` WLC/OSHB tokens)
- **Pass:** 2A — Exegetical, Morphological, Lexical & Apparatus Fidelity Audit
- **Charter:** `CHARTER.md` (v2.0) | Brief: `data\ot\JER\brief_JER.md` | Glossary: `data\ot\glossary_major_prophets.json`
- **Primary Sources Checked Directly:**
  - `sources\morphhb\wlc\Jer.xml` (plus full OT WLC XML corpus for frequency/hapax/cross-ref verification)
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.1:1`–`Jer.4:31`, `111` rows; `Jer.2:37` merged into `Jer.2:36`)
  - `data\ot\JER\ch_01.json` – `ch_04.json`
  - NT citation check: **0 NT citations** appear in `JER 1–4` `exegetical_note` fields (no `SR.tsv` citation check required).
- **`auditor_model`:** Preserved as `""` on all 4 chapters (untouched for Pass 3).

---

## 1. Quantitative Verification Summary (`JER 1–4`)

| Chapter | Verses | Tokens | Poetry | `H3068` | `H3069` | `H136` | `H430` | `OAV` YHWH | `OLV` Yahweh | `ODV` Yahweh | K/Q (v/p) | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | 19 | 266 | 7 | 12 | 1 (`1:6`) | 1 | 1 | 13 | 13 | 13 | 1/1 | `""` |
| `2` | 37 | 512 | 36 | 15 | 2 (`2:19, 2:22`) | 2 | 6 | 17 | 17 | 17 | 7/7 | `""` |
| `3` | 25 | 410 | 14 | 19 | 0 | 0 | 6 | 19 | 19 | 19 | 5/6 | `""` |
| `4` | 31 | 422 | 29 | 9 | 1 (`4:10`) | 1 | 0 | 10 | 10 | 10 | 3/4 | `""` |
| **Total** | **112** | **1,610** | **86** | **55** | **4** | **4** | **13** | **59** | **59** | **59** | **16v/18p** | **4/4 `""`** |

---

## 2. Programmatic & Line-by-Line Checklist Results

1. **Divine Name & Glossary Locks (`OAV`/`OLV`/`ODV`):** **PASS (0 errors).**
   - `59/59/59` Tetragrammaton count exact (`55× H3068` + `4× H3069`), zero all-caps `LORD`.
   - All `4× H136+H3069` compounds (`1:6, 2:19, 2:22, 4:10`) locked as `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`). Note `1:6` verified in `Jer.xml` to preserve the holem (`יְהֹוִ֔ה`), unlike `2:19, 2:22, 4:10` (`יְהוִה`).
   - All occurrences of `יְהוָה צְבָאוֹת` / `אֲדֹנָי יְהוִה צְבָאוֹת` (`2:19`), `נְאֻם־יְהוָה`, `נְאֻם אֲדֹנָי יְהוִה`, `כֹּה אָמַר יְהוָה`, `H8251`, `H8047`, `H8077`, `H3617`, `H8414`/`H922`, `H7725` comply with `glossary_major_prophets.json`.
   - Zero single `[...]` brackets, zero `behold`/`shall`/contractions in `OLV`/`ODV`; zero ASCII straight quotes or stray markdown `*`/`_` anywhere in tiers or notes; 100% balanced curly quotes and `\n` line parity.

2. **Masoretic *Ketiv/Qere* (`16v/18p`):** **PASS (16/16 verses, 18/18 pairs exact vs. `Jer.xml`).**
   - Verified `1:5`, `2:15`, `2:16`, `2:20`, `2:24`, `2:25`, `2:27`, `2:33`, `3:2`, `3:4`, `3:5` (Yathir `n="y"`), `3:7`, `3:19` (`2p`), `4:5`, `4:19` (`2p`), `4:30`: primary tiers follow **Qere**, and `exegetical_note` records both **Ketiv** and **Qere** accurately.

3. **WLC Hebrew / OSHB Morphology / BDB Homonyms:** **PASS with 2 surgical notes refined.**
   - Checked all `75` non-`a` homonym lemmas (`b`/`c`/`d`) in `Jer.xml` 1–4 and all Strong’s numbers cited inside `exegetical_note`. No BDB Roman-numeral homonym swaps, misparsed stems, or dropped/added negations or core tokens in main tiers (`OAV`/`OLV`/`ODV`).
   - Confirmed `4:31` `כְּחוֹלָה` (`k/2470 a`, `חָלָה` in OSHB, correctly noted as `חוּל` H2342 in note), `1:16` / `4:12` `אוֹתָם` (tagged `853` in WLC), `1:19` / `2:28` / `3:22` pausal `לָךְ` (masc. sg. sense), `4:24` `הִתְקַלְקָלוּ` (`HVfp3cp` Hithpalpel — unique stem occurrence of `H7043` across OT), and `3:6` `וַתִּזְנִי־שָׁם` (refined in note below).
   - Verified `H2009` vs `H2005` (`הִנְנִי`/`הִנְנוּ` in `1:15, 2:35, 3:22`) and `NEG-DIFF` hits (`2:13, 4:19` = `"cannot"`).

4. **Factual, Hapax & Corpus-Frequency Claims (verified against full WLC XML corpus):** **PASS.**
   - Confirmed true hapax legomena (`OT = 1×`): `2:2` `H3623` (`כְּלוּלֹתָיִךְ`), `2:19` `H6345` (`פַחְדָּתִי`), `2:22` `H3799` (`נִכְתָּם`), `2:23` `H8308` (`מְשָׂרֶכֶת`), `2:31` `H3991` (`מַאְפֵּלְיָה`), `4:31` `H3306` (`תִּתְיַפֵּחַ`).
   - Confirmed restricted OT distributions: `2:32` `H7196` (`2×`: Isa 3:20, Jer 2:32), `3:12` `H2623` (`חָסִיד` applied directly to God only in Jer 3:12 & Ps 145:17), `4:23` `H922` (`3×`: Gen 1:2, Isa 34:11, Jer 4:23), `4:24` `H7043` Hithpalpel (`1×`: Jer 4:24; only Pilpel elsewhere in Eccl 10:10 & Ezek 21:26), `4:29` `H3710` (`2×`: Job 30:6, Jer 4:29), `2:28` / `11:13` verbatim match (`כִּי מִסְפַּר עָרֶיךָ הָיוּ אֱלֹהֶיךָ יְהוּדָה`).
   - Confirmed all `14×` `H3069` occurrences in `Jer.xml` (`1:6, 2:19, 2:22, 4:10` are `#1–#4`).
   - Confirmed external `[EV]`-shifted citations (`Exod 22:1 [EV 22:2]`, `Deut 29:18 [EV 29:19]`, `Hos 2:2 [EV 1:11]`, `Hos 14:5 [EV 14:4]`, `Jer 9:23 [EV 9:24]`, `Jonah 2:6 [EV 2:5]`).

5. **Direct Swete LXX CSV Check (`Jer.1:1`–`4:31`):** **PASS with 1 completion edit (`4:28`).**
   - After NFC normalization, `data/ot/JER/ch_01..04.json` `lxx_text` matches Swete CSV `01-Swete_word_with_punctuations.csv` verbatim on all `111/111` extant rows (`Jer.2:37` absent as separate row, correctly documented as merged into `Jer.2:36`).
   - Every Greek quotation and variant description across `1:1–4:31` verified directly against Swete CSV (`1:1, 1:4–12, 1:13–19, 2:1–3, 2:5–7, 2:10–13, 2:15–20, 2:21–25, 2:27–37, 3:1–4, 3:6–10, 3:13–14, 3:16–24, 4:1–2, 4:4–5, 4:7–8, 4:10–11, 4:15–17, 4:19, 4:21–26, 4:27–31`).

6. **Masoretic Paragraph Breaks (`x-pe`/`x-samekh`) & `x-paseq` Check (`Jer.xml`):** **1 factual error fixed (`4:21`) + 1 omission filled (`1:13`).**

---

## 3. Itemized Surgical Edits Applied (`9` Edits in `exegetical_note` — `0` Main-Tier Text Changes Needed)

| # | File | Ref | Issue Found | Exact Edit Applied |
|---:|---|---|---|---|
| 1 | `ch_01.json` | `1:13` | Omitted Masoretic `paseq` (`<seg type="x-paseq">׀</seg>` after `דְבַר־יְהוָה`), unlike all other `paseq` verses in ch. 1–4. | Appended `A Masoretic paseq stands after דְבַר־יְהוָה.` |
| 2 | `ch_02.json` | `2:15` | Cited `(cf. 4:7; 5:6)` for `כְפִרִים` (`H3715`), though `4:7` and `5:6` use `אַרְיֵה` (`H738`), while `H3715` recurs in `25:38; 51:38`. | Clarified to `(cf. 25:38; 51:38, and parallel אַרְיֵה ‘lion’ imagery in 4:7; 5:6)`. |
| 3 | `ch_03.json` | `3:6` | Imprecisely stated `וַתִּזְנִי־שָׁם` “preserves an unusual third-person feminine singular form”. | Clarified to `uses a morphological second-person feminine singular form (so tagged in OSHB) with third-person feminine singular sense (‘and she played the prostitute there’, matching preceding הִיא)`. |
| 4 | `ch_03.json` | `3:17` | Missing EV offset pointer on `Jer 9:13` (`MT 9:13 = EV 9:14`). | Updated `Jer 7:24; 9:13; 11:8` → `Jer 7:24; 9:13 [EV 9:14]; 11:8`. |
| 5 | `ch_03.json` | `3:22` | Inaccurate orthographic label: `אֶרְפָּה` described as “spelled defectively without final aleph”. | Corrected to `substitutes final he for aleph (by III-He analogy) for אֶרְפָּא`. |
| 6 | `ch_04.json` | `4:11` | Missing EV offset pointers on `8:23` and `9:6`. | Updated `8:11, 19, 21–23; 9:6; 14:17` → `8:11, 19, 21–23 [EV 9:1]; 9:6 [EV 9:7]; 14:17`. |
| 7 | `ch_04.json` | `4:12` | Overstated `echoes 1:16 verbatim` (`4:12` has `אֲדַבֵּר מִשְׁפָּטִים אוֹתָם` vs. `1:16` `וְדִבַּרְתִּי מִשְׁפָּטַי אוֹתָם`). | Tightened to `echoes 1:16 nearly verbatim (using imperfect אֲדַבֵּר and unsuffixed מִשְׁפָּטִים in place of 1:16’s weqatal וְדִבַּרְתִּי and suffixed מִשְׁפָּטַי ‘my judgments’)`. |
| 8 | `ch_04.json` | `4:21` | **FACTUAL ERROR:** Stated `Masoretic petuchah` after v. 21; `Jer.xml` has `<seg type="x-samekh">ס</seg>` (**setumah**). | Corrected `Masoretic petuchah` → `Masoretic setumah`. |
| 9 | `ch_04.json` | `4:28` | Incomplete Swete `Jer.4:28` quote dropped trailing `ἀπ᾽ αὐτῆς`. | Completed to `ἐλάλησα καὶ οὐ μετανοήσω, ὥρμησα καὶ οὐκ ἀποστρέψω ἀπ᾽ αὐτῆς (‘I have spoken and will not repent, I have rushed forth and will not turn away from it’)`. |

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 1..4`):**
  - `CH 1`: `vv=19 | errs=0 | warns=0 | auditor_model=''`
  - `CH 2`: `vv=37 | errs=0 | warns=0 | auditor_model=''`
  - `CH 3`: `vv=25 | errs=0 | warns=0 | auditor_model=''`
  - `CH 4`: `vv=31 | errs=0 | warns=0 | auditor_model=''`
- **`verify_major_prophets.py JER` filtered to `ch 1..4`:**
  - `4` errors — **exclusively** the 4 expected `missing auditor_model` notices (`JER 1`–`JER 4`).
  - `0` warnings, `0` info flags, `0` other errors.
- **Typography, poetry flags, `\n` line parity & edited-verse spot-checks:** **100% PASS.**
