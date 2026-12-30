# Pass 2A Audit Report — Ezekiel (`EZK`) 29–32

- **Scope:** `EZK` chapters 29–32 (`97` verses, `1,479` WLC/OSHB tokens; `29` poetic [`32:2–15, 18–32`], `68` prose)
- **Files Audited:** `translations/ot/EZK/ch_29.json` – `ch_32.json`
- **Status:** **PASS — 5 surgical apparatus precision edits applied (`ch_29.json` clean, 0 tier text errors)**
- **`auditor_model`:** Preserved as `""` on all 4 chapters (per Pass 2A protocol; stamped only in Pass 3)

---

## 1. Hard Locks & Corpus Verification Summary

| Lock / Metric | Required | Verified | Status |
|---|---|---|---|
| Verses / WLC Tokens | `97` vv / `1,479` tok | `29`: `21v/344t`; `30`: `26v/342t`; `31`: `18v/311t`; `32`: `32v/482t` (`1,479` total) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `18` (`29`:5, `30`:9, `31`:1, `32`:3) | `18/18` (`0` all-caps `LORD`) | PASS |
| `H3069` / `H136` (`אֲדֹנָי יְהוִה`) | `21` (`29`:6, `30`:5, `31`:3, `32`:7) | `21/21` (`OAV` `Lord YHWH`, `OLV` `Lord Yahweh`, `ODV` `Sovereign Yahweh`) | PASS |
| Total Tetragrammaton Slots | `39/39/39` | `39/39/39` across `OAV`/`OLV`/`ODV` | PASS |
| `H7585` (`שְׁאוֹל` / `Sheol`) | `5/5` (`31:15, 16, 17; 32:21, 27`) | `5/5` (`15/15` tier slots locked to `Sheol`) | PASS |
| `בֶּן־אָדָם` vs. `בְּנֵי אָדָם` | `7×` sg vocative + `1×` pl (`31:14`) | `7×` sg (`29:2, 18; 30:2, 21; 31:2; 32:2, 18`; `OAV`/`OLV` `Son of man`, `ODV` `Mortal` per glossary) + `1×` pl `31:14` (`בְּנֵי אָדָם`, `HNcmpc`) | PASS |
| Masoretic *Ketiv/Qere* | `6/6` (`29:4, 7; 30:16; 31:5; 32:31, 32`) | `6/6` Qere followed in primary tiers; both K and Q recorded verbatim in `exegetical_note` | PASS |
| Poetry / Prose & `\n` Parity | `29` poetic (`32:2–15, 18–32`) / `68` prose | `29` / `68`; 100% `\n` parity across `OAV`/`OLV`/`ODV` | PASS |
| Masoretic Markings (`petuchah`/`setumah`/`paseq`/`n=`) | Exact match to `Ezek.xml` | 100% exact (`petuchah`: `29:12, 16, 21; 30:5, 19; 32:16, 32`; `setumah`: `29:7, 18, 20; 30:9, 12, 21, 26; 31:9, 14, 18; 32:10`; `paseq`: `29:3, 12; 30:22; 32:24`; `n="c"`: `31:18, 32:30`; `n="q"`: `31:18, 32:32`) | PASS |
| Typography & Register | `0` ASCII quotes, `0` `[...]` in `OLV`/`ODV`, `0` markdown, `0` `shall`/`behold`/contractions | `0` violations; word ratio `[1.29, 3.00]` | PASS |

---

## 2. Source-Verified Apparatus & Cross-Reference Checks

- **BDB Roman-Numeral Homonyms (`sources/HebrewLexicon/BrownDriverBriggs.xml`):** **`55/55` verified exact (`0` mismatches)** against `entry/@mod` and `LexicalIndex.xml` (including key homographs: `29:3` `עָשָׂה I`, `29:5` `מִדְבָּר II`, `29:10` `חֹרֶב II`, `29:12` `חָרֵב II`, `29:15` `רָדָה I`, `29:19` `שָׁלַל II`, `30:5` `עֵרֶב I`, `30:9` `צִי I`, `30:16` `צַר III`, `31:3` `צָלַל III`, `31:8` `עָמַם II`, `31:9` `עֵדֶן III`, `31:11` `אַיִל III`, `31:14` `אַיִל IV`, `31:16` `טוֹב II`, `31:18` `כָּבוֹד II`, `32:2` `קִינָה II`, `32:3` `חֵרֶם II`, `32:21` `אֵל II`, `32:26` `חָלַל I`, `32:30` `נָסִיךְ II`).
- **OT Frequency Claims & Citation Lists (`sources/morphhb/wlc/*.xml`, Qere-based, zero K/Q double counting):**
  - All automated Strong’s/OT/EZK frequency claims verified exact, including Qere-inclusive counts: `30:13` `H457` (`אֱלִיל`) = **`20× OT / 1× EZK`**; `31:11` `H352c` (`אַיִל III`) = **`4× OT / 2× EZK`** (incl. `2 Kgs 24:15` Qere `אֵילֵי`); `32:14` `H8257` (`שָׁקַע`) = **`6× OT / 1× EZK`** (incl. `Amos 8:8` Qere `וְנִשְׁקְעָה`); `30:17` `H6364` (`פִּי־בֶסֶת`) = **`1×` place-name occurrence** (`2` maqqef-split XML tokens); `32:25` = **`26` WLC tokens** (excl. K/Q duplication).
  - **`43` explicit verse-list citations (`145` refs) verified — `0` mismatches.**
  - Quoted Hebrew parallels verified verbatim: `Ps 132:17`, `Joel 1:15`, `Isa 14:15`, `Gen 6:4`.
- **Swete LXX (`sources/LXX-Swete-1930/`, book code `Eze`):**
  - Every cited Greek reading verified against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, including **`32:19` genuine `LXX-B` empty slot** (content relocated to `Eze.32:21`: `τίνος κρείττων εἶ; καὶ κατάβηθι καὶ κοιμήθητι μετὰ ἀπεριτμήτων`) and **`32:27` `ἀπὸ αἰῶνος`** vs. MT `מֵעֲרֵלִים`.
- **NT Citations (`sources/SR/SR.tsv`):**
  - Verified exact: `Luke 1:69`, `Matt 13:32`, `Mark 4:32`, `Luke 13:19`, `Matt 24:29`, `Mark 13:24`, `Rev 6:12–13; 8:12`, `Rev 19:17–18`.
- **Historical Notes:** Verified Josephus *Against Apion* `1.156` (13-year siege of Tyre) and Neo-Babylonian tablet `BM 33041` (Nebuchadnezzar’s 37th-year campaign against Pharaoh Amasis, 568/567 BCE).
- **Cruces Spot-Checked:** `29:3` (`הַתַּנִּים` `H8577b`, `עֲשִׂיתִנִי`), `29:17–21` (date chronology vs. `29:1`, `40:1`), `30:17–18` (`אָוֶן`/`אֹן`, `פִּי־בֶסֶת`, `חָשַׂךְ` tagged `H2821`), `31:14` (plural `בְּנֵי אָדָם`, `אֵלֵיהֶם` `H352d`), `32:2` (`כַּתַּנִּים` `H8565`, `נַהֲרוֹתָם` `3mp`), `32:27` (`וְלֹא`, `נֹפְלִים`, `מֵעֲרֵלִים`/`ἀπὸ αἰῶνος`, `עֲוֺנֹתָם` `3fs` verb `וַתְּהִי` vs. LXX plural).

---

## 3. Itemized Surgical Edits Applied (`5` Edits, `exegetical_note` Only)

1. **`ch_30.json` — `EZK 30:5`:** Added exact Swete `Eze.30:5` divergences omitted from the note: `Πέρσαι καὶ Κρῆτες` (‘Persians and Cretans’) for MT `כּוּשׁ וּפוּט` (Cush and Put), omission of `אֶרֶץ` (‘land’) in `τῶν υἱῶν τῆς διαθήκης μου`, and addition of `ἐν αὐτῇ` (‘in her’).
2. **`ch_31.json` — `EZK 31:3`:** Noted that Swete `Eze.31:3` omits `חֹרֶשׁ מֵצַל` (‘shading woodland/canopy’).
3. **`ch_31.json` — `EZK 31:8`:** Replaced vague `"omitted/altered in Swete LXX"` with exact Swete `Eze.31:8` readings: `καὶ κυπάρισσοι τοιαῦται` (without negation `לֹא`) and exact tree mappings (`אֲרָזִים` → `κυπάρισσοι`, `בְּרוֹשִׁים` → `πίτυες`, `עַרְמֹנִים` → `ἐλάται`).
4. **`ch_32.json` — `EZK 32:5`:** Noted that Swete `Eze.32:5` (`καὶ ἐνπλήσω ἀπὸ τοῦ αἵματός σου`) also omits `הַגֵּאָיוֹת` (‘the valleys’).
5. **`ch_32.json` — `EZK 32:27`:** Tightened `"agree verbatim on"` to `"agree lexically on"`, explicitly noting MT’s `3fs` verb `וַתְּהִי` beside plural `עֲוֺנֹתָם` versus Swete `Eze.32:27` plural `καὶ ἐγενήθησαν`.

*(No edits were required in `ch_29.json` or in any `analytical`, `literary`, or `dynamic` verse text.)*

---

## 4. Post-Edit Verification Output

- **`pipeline/verify_major_prophets.py EZK` (filtered to `EZK 29–32`):**
  - `0` errors and `0` warnings except the **4 expected** `missing auditor_model` notices (`EZK 29`, `EZK 30`, `EZK 31`, `EZK 32`).
- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `ch_29`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_30`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_31`: `auditor_model=''` | `errs=[]` | `warns=[]`
  - `ch_32`: `auditor_model=''` | `errs=[]` | `warns=[]`
