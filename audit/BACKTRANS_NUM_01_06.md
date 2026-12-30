# Wave N1 Pass 3 — Two-Stage Blind Back-Translation Audit: Numbers 1–6

- **Corpus / Scope:** Numbers 1–6 (`NUM 01–06`, **6 chapters, 246 verses, 3,018 WLC tokens**)
- **Protocol:** Strict Two-Stage Blind Back-Translation (`Stage 1`: English-only `OLV`/`ODV` without Hebrew, `OAV`, or apparatus; `Stage 2`: unblinded comparison against WLC/OSHB source JSON, `OAV`, `exegetical_note`, `brief_01_12.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, Pass 2A fidelity audit, and Pass 2B literary audit)
- **Prior Passes Preserved:**
  - `exports/audit/OT_NUM_01_06_fidelity_audit.md` — all **7/7** Pass 2A `exegetical_note` fixes verified intact (`1:52`, `3:1, 39, 40, 43, 49`, `4:14`)
  - `exports/audit/OT_NUM_01_06_literary_audit.md` — all **44/44** Pass 2B edits verified intact (`NUM 2` `OAV` `[are]` fix, `6:24–26` Aaronic Blessing clean-room & `שׂוּם` polish, `ODV` `and said:`, archaism cleanup)
- **Translator Model (preserved):** `Gemini Neon (XHigh)`
- **`auditor_model` Stamped (`ch_01.json`–`ch_06.json`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Automated Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`ch_01`–`ch_06`)
- **Surgical Edits Applied:** **10 edits total** (`0 OAV`, `8 OLV`, `2 ODV`, `0 exegetical_note`)

---

## 1. Edit Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | Summary of Surgical Improvements |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NUM 01`** | 54 | 0 | 0 | 0 | 0 | **0** | Clean; all Stage 1 formula/pronoun flags reflect authentic MT micro-variations |
| **`NUM 02`** | 34 | 0 | 7 | 0 | 0 | **7** | `OLV` `of it,` → `under him,` (`2:6, 8, 11`, `3ms` `וּפְקֻדָיו` suffix); `OLV` `were` → `are` (`2:9, 16, 24, 31`, verbless clauses in future command speech matching Pass 2B `OAV [are]`) |
| **`NUM 03`** | 51 | 0 | 1 | 0 | 0 | **1** | `OLV` `whom he ordained` → `who were ordained` (`3:3`, eliminates false antecedent pointing to Aaron) |
| **`NUM 04`** | 49 | 0 | 0 | 1 | 0 | **1** | `ODV` `Assign to each man by name the specific items he is responsible for carrying.` → `Assign by name each specific item they are responsible for carrying.` (`4:32`, restores item-by-item `בְּשֵׁמֹת` focus) |
| **`NUM 05`** | 31 | 0 | 0 | 0 | 0 | **0** | Clean; `5:7` shift, `5:24–27` *Wiederaufnahme*, `5:21–22` anatomy, and `5:31 ODV` `, if guilty,` verified faithful |
| **`NUM 06`** | 27 | 0 | 0 | 1 | 0 | **1** | `ODV` `grain offerings` → `grain offering` (`6:15`, matches sg. `וּמִנְחָתָם`, `OAV`/`OLV`, and `6:17 ODV`) |
| **TOTAL** | **246** | **0** | **8** | **2** | **0** | **10** | **`0 errors, 0 warnings` across `ch_01..06`** |

---

## 2. Stage 1 Blind Reading Impressions (English-Only — Pre-Unblinding)

Reading strictly `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 246 verses flagged the following English-only questions by pericope:

1. **Census & Levitical Exemption (`NUM 1:1–54`):**
   - `1:5`: `OLV` `assist you` (vs. `1:4` `with you`).
   - `1:14`: `Deuel` (later `2:14` `Reuel` — glaring English-only name discrepancy needing verification).
   - `1:18–19`: Shift from plural `they assembled` → `The people registered` (`1:18`) → abrupt singular `So he listed them` (`1:19`, resolved in `ODV` as `So Moses counted them`).
   - `1:20–43`: `1:20` & `1:22` include `head by head, every male` whereas `1:24–42` omit them; `1:20` opens `The descendants of Reuben` vs. `Of the descendants of...` (`1:22–42`); `1:22` uniquely adds `those of them who were listed`; `1:32` includes `of Joseph, namely, of...`.
   - `1:51`: `OLV` `any outsider` (could sound like “foreigner” vs. `ODV` `Any unauthorized person`).
2. **Camp Order & Marching Triad (`NUM 2:1–34`):**
   - `2:2`: `ODV` adds `at a respectful distance` (check `מִנֶּגֶד`).
   - `2:6, 8, 11`: **`OLV` pronoun drift!** `those listed of it` (`2:6, 8, 11`) vs. `those listed of them` (`2:4, 13, 15, 19, 21, 23, 26, 28, 30`).
   - `2:9, 16, 24, 31`: **`OLV` tense jar!** Past-tense `were` inside future command speech (`They shall set out first/second/third/last`).
   - `2:14`: `Reuel` vs. `1:14` `Deuel`.
   - `2:20`: `And next to him` omits `those camping` present in `2:5, 12, 27`.
3. **Aaron, Levites & Firstborn Redemption (`NUM 3:1–51`):**
   - `3:1`: `generations of Aaron and Moses`, yet only Aaron’s sons follow (`3:2–4`).
   - `3:3`: **Pronoun confusion in `OLV`:** `whom he ordained to serve as priests` — no prior noun for `he` except Aaron (immediately preceding)!
   - `3:7`: `ODV` `guard duties` vs. `OLV` `perform duties`.
   - `3:9`: `OLV` `given to him` (singular) after `Aaron and his sons`.
   - `3:25`: `OLV` `tabernacle, the tent with its covering` vs. `ODV` `curtains of the tabernacle, the outer tent`.
   - `3:28 / 3:39`: Blind arithmetic check: `7,500 + 8,600 + 6,200 = 22,300` vs. total `22,000` (`22,273 - 22,000 = 273`).
4. **Levitical Transport & Census Ages 30–50 (`NUM 4:1–49`):**
   - `4:7`: `OLV` `ladles` vs. `ODV` `incense dishes` (check Pentateuch consistency).
   - `4:8`: Pronoun shift `over them` (items) → `cover it` (table).
   - `4:18`: Unusual phrasing `tribe of the clans of the Kohathites`.
   - `4:32`: `ODV` `Assign to each man by name` vs. `OLV` `assign by name the items`.
   - `4:41`: Omits `through Moses` present in `4:37, 45`.
   - Blind arithmetic check: `2,750 + 2,630 + 3,200 = 8,580` (`4:48`) — exact!
5. **Camp Purity, Restitution & *Sotah* Ordeal (`NUM 5:1–31`):**
   - `5:6`: `ODV` adds `against another person`.
   - `5:7`: `OLV` plural `they... they` shifts to singular `He... his... him`.
   - `5:8`: `OLV` `the man` shifts referent from offender (`5:7`) to wronged victim before `for him` shifts back to offender.
   - `5:10`: Slightly terse `OLV` `Each person’s sacred donations shall be his own` (`ODV` glosses `until presented`).
   - `5:21–22, 27`: `OLV` `thigh` vs. `ODV` `womb` for anatomical term paired with `abdomen`.
   - `5:24–26`: Apparent double drinking (`5:24` `make the woman drink`, `5:26` `afterward he shall make the woman drink`).
   - `5:31`: `ODV` adds `, if guilty,`.
   - Quotes in `5:19–22` balanced cleanly (`‘...’`, `‘...’`, `‘Amen, Amen.’`).
6. **Nazirite Vow & Aaronic Blessing (`NUM 6:1–27`):**
   - `6:2–3`: `OLV` `themselves` (`6:2`) shifts to `he... himself... his` (`6:3–12`).
   - `6:7`: `God` instead of `Yahweh` (`H430`).
   - `6:15`: `ODV` plural `grain offerings` vs. `OLV` singular `grain offering` (and `6:17 ODV` singular).
   - `6:23–27`: Triple-nested quotes (`“... ‘... “...”’ ...”`) balanced and dignified.
   - `6:24–26`: Aaronic Blessing flows with clean `2/2/2` rhythm, zero commercial echoes; `ODV` `smile on you` / `show his grace to you` / `look on you with favor` / `grant you his peace` warm and idiomatic.

---

## 3. Stage 2 Unblinded Resolution & Itemized Surgical Edits

### 3.1 Applied Surgical Edits (10 Total)

1. **`NUM 2:6` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Defect:** `those listed of it,` obscured MT’s `3ms` leader suffix on `וּפְקֻדָיו` (`his mustered ones`, referring to Nethanel) and looked like an erratic typo beside `of them` (`2:4, 13–30`).
   - **Change:** `those listed of it,` → **`those listed under him,`** (exact `12w` count; ratio `1.71`).

2. **`NUM 2:8` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Defect:** Same `3ms` `וּפְקֻדָיו` suffix mismatch (Eliab).
   - **Change:** `those listed of it,` → **`those listed under him,`** (`12w`; ratio `1.71`).

3. **`NUM 2:11` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Defect:** Same `3ms` `וּפְקֻדָיו` suffix mismatch (Elizur).
   - **Change:** `those listed of it,` → **`those listed under him,`** (`12w`; ratio `1.71`).

4. **`NUM 2:9` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Defect:** Past-tense supplied copula `were` inside Yahweh’s present/future command speech (`2:2–31`), clashing with `They shall set out first.` and with Pass 2B’s `OAV [are]` / `ODV is`.
   - **Change:** `by their divisions, were one hundred eighty-six thousand` → **`by their divisions, are one hundred eighty-six thousand`**.

5. **`NUM 2:16` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Change:** `by their divisions, were one hundred fifty-one thousand` → **`by their divisions, are one hundred fifty-one thousand`**.

6. **`NUM 2:24` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Change:** `by their divisions, were one hundred eight thousand` → **`by their divisions, are one hundred eight thousand`**.

7. **`NUM 2:31` (`OLV`, `translations/ot/NUM/ch_02.json`)**
   - **Change:** `in the camp of Dan were one hundred fifty-seven thousand` → **`in the camp of Dan are one hundred fifty-seven thousand`** *(narrator summary `2:32 OLV` rightly retains `were`)*.

8. **`NUM 3:3` (`OLV`, `translations/ot/NUM/ch_03.json`)**
   - **Defect:** `whom he ordained to serve as priests.` caused Stage 1 blind antecedent confusion pointing falsely to Aaron (nearest singular noun in `3:2–3`), whereas MT’s `אֲשֶׁר־מִלֵּא יָדָם` is impersonal/implies Moses (cf. `Exod 29:9; Lev 8:33`; `3:3` `exegetical_note` already glosses `or impersonal passive ‘who were ordained’`).
   - **Change:** `whom he ordained to serve as priests.` → **`who were ordained to serve as priests.`** (`OAV` preserves literal `whose hand he filled`).

9. **`NUM 4:32` (`ODV`, `translations/ot/NUM/ch_04.json`)**
   - **Defect:** `Assign to each man by name the specific items he is responsible for carrying.` redirected Hebrew `וּבְשֵׁמֹת תִּפְקְדוּ אֶת־כְּלֵי מִשְׁמֶרֶת מַשָּׂאָם` from an item-by-item accountability roster (as reflected in `OAV` `[item by item]`, `OLV` `assign by name the items`, and `4:32` `exegetical_note`) to naming each carrier.
   - **Change:** `Assign to each man by name the specific items he is responsible for carrying.` → **`Assign by name each specific item they are responsible for carrying.`**.

10. **`NUM 6:15` (`ODV`, `translations/ot/NUM/ch_06.json`)**
    - **Defect:** Pluralized `grain offerings` against Hebrew singular `וּמִנְחָתָם` (contrast plural `וְנִסְכֵּיהֶם`), diverging from `6:15 OAV/OLV` and `6:17 ODV` (`the accompanying grain offering and drink offering`).
    - **Change:** `the accompanying grain offerings and drink offerings.` → **`the accompanying grain offering and drink offerings.`**.

### 3.2 Stage 1 Flags Verified Faithful & Intentionally Preserved

- **`1:14 Deuel` / `2:14 Reuel`:** Exact MT dalet/resh split preserved and documented at both verses.
- **`1:18–19`:** `וַיִּתְיַלְדוּ` (hapax Hithpael) and `וַיִּפְקְדֵם` (`3ms` Moses) faithfully rendered.
- **`1:20, 22, 24–42`:** Exact MT formula variations preserved (`וַיִּהְיוּ`, `פְּקֻדָיו`, omission of `לְגֻלְגְּלֹתָם` & `כָּל־זָכָר` from `1:24` onward, `1:42` missing `לְ`).
- **`1:51; 3:10, 38` (`זָר`):** Locked `outsider` (`OLV`) / `unauthorized person` (`ODV`).
- **`2:2` (`ODV` `at a respectful distance`):** Captures `מִנֶּגֶד` holiness buffer naturally.
- **`2:20` (`וְעָלָיו`):** Faithful omission of `הַחֹנִים` vs. `2:5, 12, 27`.
- **`3:1, 9, 25, 28, 39`:** Final Torah `toledot`; `נְתוּנִם נְתוּנִם ... לוֹ` (`3ms` Aaron); `מִשְׁכָּן` inner curtains clarified in `ODV`; `22,300` vs. `22,000` crux and `וְׄאַׄהֲׄרֹׄןׄ` *puncta extraordinaria* documented accurately.
- **`4:7` (`ladles` / `incense dishes`) & `4:14`:** 100% verbatim match with `EXO 25:29; 37:16; 27:3; 38:3`.
- **`4:41`:** Intentionally omits `through Moses` per MT (vs. `4:37, 45` and Swete LXX harmonization).
- **`5:6–8, 10, 21–22, 24–27, 31`:** `5:6 ODV` interpersonal context, `5:7` MT plural→singular shift, `5:8` formal-equivalent `לָאִישׁ` (clarified in `ODV`), `5:10` casus pendens, `5:21–22` anatomical fidelity (`thigh`/`abdomen` in `OLV`, `womb`/`abdomen` in `ODV`), `5:24–26` *Wiederaufnahme*, and `5:31 ODV` `, if guilty,` safeguard all verified accurate.
- **`6:2–3` (`OLV`):** `either a man or a woman ... themselves` retains natural gender parity matching `6:2` `exegetical_note` (`OAV` keeps `he/himself`; `ODV` stays consistently `they/their`).
- **`6:24–26` (Aaronic Blessing):** Preserved untouched — `is_poetry: true`, exact `2/2/2` cola parity, `and establish peace for you` (`שׂוּם`), `KH1`/`KH2` & `H2603` notes intact, zero commercial echoes.

---

## 4. Final Hard Locks & Automated Gate Verification

- **`export_bible.audit_ot_chapter` (`ch_01..06`):** **`0 errors, 0 warnings`** on every chapter.
- **Divine names:** `H3068` = **`58` exact** (`NUM 1`: `4`, `NUM 2`: `3`, `NUM 3`: `16`, `NUM 4`: `8`, `NUM 5`: `12`, `NUM 6`: `15`; `OAV` = `58 YHWH`, `OLV` = `58 Yahweh`, `ODV` = `58 Yahweh`); **`0`** `LORD`/`Jehovah`; **`1× H430`** (`6:7#11` `his God`).
- **Poetry lock:** Strictly `6:24–26` (`3` vv) `is_poetry: true`, exact **`2/2/2`** line parity across all three tiers; `243` prose vv with zero `\n`.
- **Pass 2A & 2B locks preserved:** All **7/7** Pass 2A `exegetical_note` fixes (`1:52`, `3:1, 39, 40, 43, 49`, `4:14`), `1:16` K/Q note, `5:2#9` `skin disease` (`0` `leper`/`leprosy`/`leprous`), `1:14 Deuel` vs. `2:14 Reuel`, `4:18` sole `שֵׁבֶט` (`H7626`), `NUM 2` `OAV` `[are]` (16×), and `6:26 OLV` `and establish peace for you`.
- **Formatting & register gates:** `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `100%` balanced curly double & nested single quotes across all 6 chapters (`0` unclosed single quotes in `exegetical_note`); `0` stray markdown `*`/`_`; `0` `shall` or contractions in `ODV`; `0` doubled words; `0` archaisms in `OLV`/`ODV`.
- **Word ratios (738 tier-verse strings):** min **`0.91`** (`1:54 ODV`, `10/11`), max **`3.17`** (`4:24 OAV`, `19/6`) — all inside `[0.85, 4.2]`.
- **`auditor_model`:** Stamped on `ch_01.json`–`ch_06.json` as `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`.
- **Scope discipline:** Zero changes outside `translations/ot/NUM/ch_01..06.json` and `exports/audit/BACKTRANS_NUM_01_06.md`.
