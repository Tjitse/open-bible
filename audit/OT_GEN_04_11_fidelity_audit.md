# Wave 1 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit: Genesis 4–11 (`GEN 4–11`)

- **Corpus Audited:** `json/ot/GEN/ch_04.json` – `ch_11.json` (8 chapters, 20 pericopes, **219 verses**)
- **Primary Source Base:** Westminster Leningrad Codex (WLC) / Open Scriptures Hebrew Bible (`data/ot/GEN/ch_04.json` – `ch_11.json`, 2,683 tokens)
- **Secondary Witnesses Verified:** Henry Barclay Swete Septuagint (`LXX`, Codex Alexandrinus base in `data/ot/GEN/ch_04.json` – `ch_11.json`), Samaritan Pentateuch (`SP`), and verified Qumran Dead Sea Scrolls (`4QGenᵇ` / `4Q2`, `6QpaleoGen` / `6Q1`, plus non-biblical commentary `4Q252`)
- **Governance:** `CHARTER.md` v2.0 (Section 5: Old Testament Governance), `data/ot/glossary_pentateuch.json` (83 locked entries), and `data/ot/GEN/brief_04_11.md`
- **Final Automated Audit Status:** **`PASS` — 8/8 chapters, `0 errors, 0 warnings`** via `pipeline/export_bible.py:audit_ot_chapter`
- **Surgical Edits Applied:** **10 targeted replacements** across 2 files (`ch_06.json`: 2 `exegetical_note` precision fixes; `ch_11.json`: 8 `OLV` formal-equivalence/harmonization fixes)

---

## 1. Executive Summary

Genesis 4–11 exhibits remarkably high lexical, morphological, chronological, and text-critical fidelity across all 219 verses and 3 tiers (`OAV`, `OLV`, `ODV`). Every single hard gate passed on first check:
- **Divine Name (`H3068`):** **30/30** exact (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **0** all-caps `LORD`).
- **22 OSHB Homograph Gloss Overrides:** **22/22** accurately overridden across all tiers.
- **7 Pausal 2ms `Sp2fs` Mis-Tags:** **7/7** accurately rendered masculine singular and explicitly flagged in `exegetical_note`.
- **Poetic Lineation:** `is_poetry: true` with explicit `\n` cola breaks strictly on the 7 locked verses (`4:23–24, 8:22, 9:6, 9:25–27`).
- **Formatting & Clean-Room Gates:** 0 single `[...]` in `OLV`/`ODV`, 0 straight ASCII quotes, 100% balanced curly quotes (both verse-level notes and chapter-level discourse nesting), 0 stray markdown `*italic*` spans in `exegetical_note`, 0 `shall` in `ODV`.
- **Verified Qumran DSS Bounds:** Zero fabricated or lacunose scroll citations anywhere in `GEN 4–11`; `GEN 7–11` accurately state that zero biblical Qumran Genesis scrolls survive.

Only **three distinct, source-verified issues** (10 total surgical edits) required correction:
1. **`GEN 6:3` (`exegetical_note`):** Imprecise generalization implying all five `H3068` occurrences in Genesis 6 expand to `Κύριος ὁ θεός` in Swete LXX.
2. **`GEN 6:8` (`exegetical_note`):** Nominative `Κύριος ὁ θεός` quoted instead of actual Swete LXX genitive `Κυρίου τοῦ θεοῦ`.
3. **`GEN 11:11, 13, 15, 17, 19, 21, 23, 25` (`OLV`):** Unmarked addition `other` in *“and he fathered other sons and daughters”* (WLC reads `וַיּוֹלֶד בָּנִים וּבָנוֹת` with no `אֲחֵרִים`), inconsistent with `GEN 5` `OLV` (*“and he fathered sons and daughters”*).

---

## 2. Divine Name Audit (`H3068` = `30×` Exact)

| Chapter | WLC `H3068` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | All-Caps `LORD` | Exact Verses |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`GEN 4`** | 10 | 10 | 10 | 10 | 0 | `4:1, 3, 4, 6, 9, 13, 15` (bis), `16, 26` |
| **`GEN 5`** | 1 | 1 | 1 | 1 | 0 | `5:29` |
| **`GEN 6`** | 5 | 5 | 5 | 5 | 0 | `6:3, 5, 6, 7, 8` |
| **`GEN 7`** | 3 | 3 | 3 | 3 | 0 | `7:1, 5, 16` |
| **`GEN 8`** | 3 | 3 | 3 | 3 | 0 | `8:20, 21` (bis) |
| **`GEN 9`** | 1 | 1 | 1 | 1 | 0 | `9:26` |
| **`GEN 10`** | 2 | 2 | 2 | 2 | 0 | `10:9` (bis) |
| **`GEN 11`** | 5 | 5 | 5 | 5 | 0 | `11:5, 6, 8, 9` (bis) |
| **TOTAL** | **30** | **30** | **30** | **30** | **0** | **`H3069` / `H136`: `0×` in `GEN 4–11`** |

- Swete LXX divine-name notes across all `H3068` verses were cross-checked directly against `lxx_text`; the two minor precision errors found at `6:3` and `6:8` were surgically fixed (see §7).

---

## 3. Glossary Locks & Cross-Chapter Harmonization

| Strong’s | Lemma | Occurrences (`GEN 4–11`) | Tier Audit Result |
| :--- | :--- | :---: | :--- |
| `H1285` | `בְּרִית` (*covenant*) | 8 verses (`6:18; 9:9–17`) | **PASS** — locked *covenant* across all 3 tiers |
| `H2580` | `חֵן` (*favor*) | 1 verse (`6:8`) | **PASS** — *favor [grace]* / *favor* / *favor* |
| `H6662` | `צַדִּיק` (*righteous*) | 2 verses (`6:9; 7:1`) | **PASS** — locked *righteous* across all 3 tiers |
| `H8549` | `תָּמִים` (*blameless*) | 1 verse (`6:9`) | **PASS** — locked *blameless* across all 3 tiers |
| `H2555` | `חָמָס` (*violence*) | 2 verses (`6:11, 13`) | **PASS** — locked *violence* across all 3 tiers |
| `H3999` | `מַבּוּל` (*flood*) | 11 verses (`6:17–11:10`) | **PASS** — locked *flood* across all 3 tiers |
| `H8392` | `תֵּבָה` (*ark*) | 23 verses (`6:14–9:18`) | **PASS** — locked *ark* across all 3 tiers |
| `H3722` | `כָּפַר` (*coat with pitch*) | 1 verse (`6:14` sole Qal) | **PASS** — *coat-with-pitch* / *cover with pitch* / *coat … with pitch* |
| `H5930` | `עֹלָה` (*burnt offering*) | 1 verse (`8:20`) | **PASS** — locked *burnt offering(s)* across all 3 tiers |
| `H4503` | `מִנְחָה` (*offering*) | 3 verses (`4:3–5`) | **PASS** — locked *offering* for both Cain and Abel (0 anachronistic *grain offering*) |
| `H1062` | `בְּכֹרָה` (*firstlings*) | 1 verse (`4:4` pl.) | **PASS** — *firstlings* (`OAV`) / *firstborn* (`OLV`/`ODV`) |
| `H1060` | `בְּכוֹר` (*firstborn*) | 1 verse (`10:15`) | **PASS** — locked *firstborn* |
| `H8669` | `תְּשׁוּקָה` (*desire*) | 1 verse (`4:7`) | **PASS** — echoes `3:16` (*desire* across all 3 tiers) |
| `H4910` | `מָשַׁל` (*rule*) | 1 verse (`4:7`) | **PASS** — echoes `3:16` (*rule over it* across all 3 tiers) |
| `H6093` | `עִצָּבוֹן` (*painful toil*) | 1 verse (`5:29`) | **PASS** — exact echo of `3:16–17` (*painful toil* across all 3 tiers) |
| `H5315` | `נֶפֶשׁ` (*life / living creature*) | 6 verses / 7 tokens (`9:4–16`) | **PASS** — *life* / *lifeblood* (`9:4–5`), *living creature* (`9:10–16`), 0 *immortal soul* |
| `H7307` | `רוּחַ` (*Spirit / breath / wind*) | 5 verses (`6:3–8:1`) | **PASS** — *Spirit* (`6:3`), *breath of life* (`6:17; 7:15`), *breath of the spirit of life* (`7:22`), *wind* (`8:1`) |
| `H6754` | `צֶלֶם` (*image*) | 2 verses (`5:3; 9:6`) | **PASS** — locked *image* across all 3 tiers |
| `H1823` | `דְּמוּת` (*likeness*) | 2 verses (`5:1, 3`) | **PASS** — locked *likeness* across all 3 tiers |
| `H1320` | `בָּשָׂר` (*flesh*) | 14 verses / 15 tokens | **PASS** — locked *flesh* (`8:17` `ODV` uses dynamic *of all kinds*, `OAV`/`OLV` keep *all flesh*) |
| `H1254` | `בָּרָא` (*create*) | 3 verses / 4 tokens (`5:1–2; 6:7`) | **PASS** — locked *create* across all 3 tiers, kept distinct from `H6213` *make* |
| `H6213` | `עָשָׂה` (*make / do*) | 16 verses / 20 tokens | **PASS** — preserved cleanly distinct from `H1254` |
| `H779` | `אָרַר` (*curse*) | 3 verses (`4:11; 5:29; 9:25`) | **PASS** — locked *cursed* across all 3 tiers |
| `H7673` | `שָׁבַת` (*cease*) | 1 verse (`8:22`) | **PASS** — locked *cease* across all 3 tiers |
| `H5397` | `נְשָׁמָה` (*breath*) | 1 verse (`7:22`) | **PASS** — locked *breath* across all 3 tiers |
| `H5731` | `עֵדֶן` (*Eden*) | 1 verse (`4:16`) | **PASS** — locked *Eden* |
| `H120`/`H121` | `אָדָם` (*humankind / Adam*) | 16v (`H120`) + 5v (`H121`) | **PASS** — proper name *Adam* shifts at `4:25; 5:1, 3–5` |
| `H127` | `אֲדָמָה` (*ground / soil*) | 18 verses (`4:2–9:20`) | **PASS** — **18/18** kept distinct from `H776` `אֶרֶץ` (*earth / land*) |

### *Toledot* (`H8435`) Formula Harmonization vs. `GEN 2:4`
- **`GEN 2:4` Anchor:** `OAV` *These [are] the generations [account] of…* | `OLV` *These are the generations of…* | `ODV` *This is the account of…*
- **`5:1`:** `OAV` *This [is] the book [written-record] of the generations of Adam.* | `OLV` *This is the book of the generations of Adam.* | `ODV` *This is the written account of the generations of Adam.* (**PASS**)
- **`6:9`:** `OAV` *These [are] [the] generations [account] of Noah…* | `OLV` *These are the generations of Noah.* | `ODV` *This is the account of Noah’s family line.* (**PASS**)
- **`10:1`:** `OAV` *And these [are the] generations of [the] sons of Noah…* | `OLV` *Now these are the generations of the sons of Noah…* | `ODV` *This is the account of the family line of Noah’s sons…* (**PASS**)
- **`11:10`:** `OAV` *These [are the] generations of Shem…* | `OLV` *These are the generations of Shem.* | `ODV` *This is the account of the family line of Shem.* (**PASS**)
- **`11:27`:** `OAV` *And these [are the] generations of Terah…* | `OLV` *Now these are the generations of Terah.* | `ODV` *This is the account of the family line of Terah.* (**PASS**)
- *(Closing colophon `10:32` `לְתוֹלְדֹתָם`: `OAV` *genealogies [generations]*, `OLV` *genealogies*, `ODV` *family lines* — contextually sound.)*

---

## 4. Homographs, Morphology, Text-Critical Cruxes & Chronology

### 4.1 All 22 Flagged OSHB Homograph Gloss Overwrites
Verified programmatically **token-by-token** across all 219 verses and 3 tiers:
`H520` (*cubit*, 5×), `H1004` (*inside/household*, 2×), `H1062` (*firstlings*, 1×), `H1101` (*confuse*, 2×), `H1254` (*create*, 4×), `H2416` (*living/wild/life*, 20×), `H2490` (*begin*, 5×), `H2563` (*mortar*, 1×), `H3581` (*strength/yield*, 1×), `H3667` (*Canaan*, 8×), `H3722` (*coat with pitch*, 1×), `H3835` (*make bricks*, 1×), `H4229` (*wipe out*, 4×), `H5869` (*eyes*, 1×), `H5971` (*people*, 1×), `H6049` (*bring clouds*, 1×), `H6087` (*be grieved*, 1×), `H6672` (*roof/skylight*, 1×), `H6965` (*rise up / establish*, 5×), `H7218` (*top/summit*, 2×), `H7227` (*great*, 2×), `H7462` (*keeper/shepherd*, 1×). **Result: 22/22 overridden cleanly; 0 leaked bad glosses.**

### 4.2 All 7 Pausal 2ms `Sp2fs` Mis-Tags
`4:6` (`לָךְ`), `4:12` (`לָךְ`), `6:18` bis (`אִתָּךְ`), `6:19` (`אִתָּךְ`), `8:16` (`אִתָּךְ`), `8:17` (`אִתָּךְ`). **Result: 7/7 rendered masculine singular and documented explicitly in `exegetical_note`.**

### 4.3 Major Text-Critical & Literary Cruxes
- **`GEN 4:8` (MT Abrupt Silence):** All 3 tiers follow MT faithfully without inserting *“Let us go out to the field”*; `exegetical_note` documents SP (`נלכה השדה`), Swete LXX (`Διέλθωμεν εἰς τὸ πεδίον`), Peshitta, Vulgate, *pisqah beʾemṣaʿ pasuq*, and `4QGenᵇ`’s fragmentary edge density honestly without overstating unbroken ink. **PASS.**
- **`GEN 5:3–31` & `11:10–26, 32` Chronology:** All MT numbers verified digit-for-digit against WLC (`AM 1656` Creation→Flood; `292` Flood→Terah 70; Terah `205`), Swete LXX (`2,262` / `1,072` including second Kainan `Καινάμ` in `10:24` and `Καινάν` in `11:12–13`; Terah `205`; Methuselah Codex A `187+782=969`), and SP (`1,307` / `942`; Terah `145`). **PASS** (after removing unmarked `other` in `11:11–25` `OLV`; see §7).
- **`GEN 5:32` → `6:1` Swete LXX Versification Shift:** Both `5:32` and `6:1` notes explicitly document that Swete (following Codex Alexandrinus) places MT `5:32` verbatim at the opening of `6:1` rather than omitting it. **PASS.**
- **`GEN 8:17` Sole *Ketiv/Qere* (`הוצא` / `הַיְצֵא`):** Follows *Qere* (*bring out*) per Charter §5.2; `exegetical_note` explains both forms cleanly. **PASS.**
- **`GEN 9:6` Lifeblood & Image Chiasm:** `is_poetry: true`, 3 balanced cola preserving the mirror-image 6-word Hebrew chiasm (`שֹׁפֵךְ דַּם הָאָדָם / בָּאָדָם דָּמוֹ יִשָּׁפֵךְ`) and grounding *image of God*. **PASS.**
- **`GEN 9:25–27` Noahic Oracles (`יַפְתְּ` / `יֶפֶת`):** `is_poetry: true`, exact lineation, `H3068` locked in `9:26`, `yapt`/`Yepet` wordplay and both grammatical subjects of `וְיִשְׁכֹּן` documented; anti-racist clarification that the curse targets *Canaan* strictly (never Ham or Africa). **PASS.**
- **`GEN 11:7, 9` (`בָּלַל` / `בָּבֶל` & `נִלְבְּנָה` / `נָבְלָה`):** Overrides `H1101b` *provender*, documents the anagram `nilbĕnâ` → `nābĕlâ`, Akkadian *Bāb-ili* satire, and Swete LXX `Σύγχυσις` (*Confusion*). **PASS.**
- **Prohibited Interpretive Substitutions Check:** Zero occurrences of *rainbow* in `OAV`/`OLV`, *giant(s)*, *angel(s)*, *Satan*, *hell*, *grain offering*, *Sethite(s)*, *Let us go out to the field*, *did not return* (at `8:7`), or *Kainan* in main translation tiers. **PASS.**

---

## 5. Verified Dead Sea Scrolls Bounds & Swete LXX Greek Verification

### 5.1 Qumran Scroll Citations (`GEN 4–11`)
- **Biblical Scroll `4QGenᵇ` (`4Q2`):** Cited strictly at `4:2`, `4:8` (with honest edge-lacuna warning), `4:11`, and `5:13` (explicitly stating **no chronological numerals survive**). **PASS.**
- **Biblical Scroll `6QpaleoGen` (`6Q1`):** Cited strictly across `6:13–21` (with `6:22` noting it ends at `6:21`). **PASS.**
- **Non-Biblical Commentary `4Q252` (*4QCommentary on Genesis A*):** Explicitly distinguished from biblical Genesis manuscripts at `6:3`, `7:11`, `8:14`, and `9:25`. **PASS.**
- **`GEN 7–11` Lacuna Integrity:** `7:1`, `7:11`, `8:1`, `8:14`, `9:1`, `9:25`, `10:1`, `11:1` explicitly note **zero** biblical Qumran scrolls survive. **Zero** citations of `1QGen`, `4QGenᵈ`, `4QGenᵍ`, `4QGenʰ`, `4QGenᵏ`, `4QGen-Exodᵃ`, `4QGenᶜ/ᵉ/ᶠ/ʲ/ⁿ`, `4QpaleoGenᵐ`, or `8QGen`. **PASS.**

### 5.2 Swete LXX Greek Phrase Audit
**331 Greek phrases** quoted across `GEN 4–11` `exegetical_note` fields were verified programmatically against `data/ot/GEN/ch_04.json` – `ch_11.json` (`lxx_text`, handling `5:32` → `6:1` versification shift):
- Exact/normalized match or legitimate cross-verse/lemma/slip citation (`4:3` citing `δῶρον` in `4:4`; `6:2` citing `οἱ υἱοὶ τοῦ θεοῦ` in `6:4`; `6:6` noting omitted `Κύριος`; `8:2` noting transcriptional slip `ἐπεκαλύφθησαν` behind `ἀπεκαλύφθησαν`; `11:4` `πρὸ τοῦ ⸂⸆⸃ διασπαρῆναι`; `11:10` citing `καὶ ἀπέθανεν` appended in `11:11–25`): **329/331** verified accurate.
- **2 genuine mismatches found and corrected** at `GEN 6:3` and `GEN 6:8` (see §7).

---

## 6. Hard Gates & Structural Verification

| Gate | Requirement | Result |
| :--- | :--- | :---: |
| Verse Count | 219/219 (`26+32+22+24+22+29+32+32`) | **PASS (219/219)** |
| Pericope Map | 20 pericopes matching `brief_04_11.md` | **PASS (20/20)** |
| `is_poetry: true` | Strictly `4:23–24, 8:22, 9:6, 9:25–27` (7v) with `\n` | **PASS (7/7 exact)** |
| Single `[...]` in `OLV`/`ODV` | 0 | **PASS (0)** |
| Straight ASCII Quotes (`'`/`"`) | 0 across all 4 fields | **PASS (0)** |
| Curly Quote Balance (`“ ”` / `‘ ’`) | 100% balanced across chapters & notes | **PASS (100%)** |
| Stray Markdown `*italic*` in notes | 0 | **PASS (0)** |
| `shall` in `ODV` | 0 | **PASS (0)** |
| Hygiene (double spaces, CR, TODO) | 0 | **PASS (0)** |

---

## 7. Itemized Surgical Edits Applied

| # | File | Verse & Field | Before | After | Source Rationale |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `translations/ot/GEN/ch_06.json` | **`6:3`** `exegetical_note` | `expanded to Κύριος ὁ θεός in Swete LXX` | `expanded here to Κύριος ὁ θεός in Swete LXX` | Swete LXX reads `Κύριος ὁ θεός` at `6:3, 5`, omits `Κύριος` (`ὁ θεὸς`) at `6:6`, reads bare `ὁ θεός` at `6:7`, and uses genitive `Κυρίου τοῦ θεοῦ` at `6:8`. |
| 2 | `translations/ot/GEN/ch_06.json` | **`6:8`** `exegetical_note` | `(Swete LXX Κύριος ὁ θεός)` | `(Swete LXX Κυρίου τοῦ θεοῦ)` | Actual Swete LXX (`data/ot/GEN/ch_06.json`) reads genitive `Νῶε δὲ εὗρεν χάριν ἐναντίον Κυρίου τοῦ θεοῦ`. |
| 3–10 | `translations/ot/GEN/ch_11.json` | **`11:11, 13, 15, 17, 19, 21, 23, 25`** `literary` (`OLV`) | `and he fathered other sons and daughters.` | `and he fathered sons and daughters.` | WLC reads `וַיּוֹלֶד בָּנִים וּבָנוֹת` without `אֲחֵרִים` (*other*); aligns `OLV` formally with MT and harmonizes directly with `GEN 5:4–30` `OLV` (`other` retained in idiomatic `ODV`). |

---

## 8. Post-Edit Automated Verification (`audit_ot_chapter`)

```text
GEN 4: 0 errors, 0 warnings
GEN 5: 0 errors, 0 warnings
GEN 6: 0 errors, 0 warnings
GEN 7: 0 errors, 0 warnings
GEN 8: 0 errors, 0 warnings
GEN 9: 0 errors, 0 warnings
GEN 10: 0 errors, 0 warnings
GEN 11: 0 errors, 0 warnings
```

**Audit Disposition:** **CLEARED for Wave 1 Pass 2B (Poetic Cadence, Blind Back-Translation & Clean-Room Originality Audit).**
