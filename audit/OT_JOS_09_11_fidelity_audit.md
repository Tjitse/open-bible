# Pass 2A Fidelity & Lexical Audit Report — Joshua 9–11 (`JOS 9–11`)

- **Audit Scope:** `json/ot/JOS/ch_09.json`–`ch_11.json` (**93 verses**, **1,589 WLC/OSHB tokens**)
- **Base Text & Authorities:** WLC/OSHB (`data/ot/JOS/ch_09..11.json`), Swete Septuagint (`B` base), `brief_JOS.md`, `glossary_historical.json` (**183 locked entries**), and `CHARTER.md` v2.0
- **Auditor Role:** Pass 2A Fidelity & Lexical Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Automated Gate Result:** `export_bible.audit_ot_chapter('JOS', c, src_ch, tr_ch)` → **`0 errors, 0 warnings`** on **ch_09**, **ch_10**, and **ch_11**
- **Surgical Edits Applied:** **4** verified surgical edits (`ch_09.json`: 2; `ch_10.json`: 2; `ch_11.json`: 0)

---

## 1. Quantitative & Structural Verification Matrix

| Ch | Verses | Tokens | Para. Starts | `H3068` (`OAV`/`OLV`/`ODV`) | `H3069` / `H136` / `H410` | `H430` (`God`/`gods`) | All-Caps `LORD` | K/Q (`vv`/`pairs`) | Missing LXX | Poetry Lock (`OAV/OLV/ODV`) | Non-Poetry `\n` | Ratio Min–Max | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`9`** | 27 | 414 | 2 (`1, 3`) | **6** (`6/6/6`) | 0 / 0 / 0 | 5 (`5G/0g`) | **0** | 1 / **2** (`9:7`) | 0 *(**`+6` shift**)* | 0 vv | **0** | `1.43–2.67` | `""` |
| **`10`** | 43 | 766 | 9 (`1, 8, 12, 15, 28, 31, 33, 36, 38`) | **13** (`13/13/13`) | 0 / 0 / 0 | 3 (`3G/0g`) | **0** | 0 / 0 | **2** (`10:15, 43`) | **2 vv** (`10:12`: `3/3/3`; `10:13`: `4/4/4`) | **0** | `1.04–2.52` | `""` |
| **`11`** | 23 | 409 | 4 (`1, 6, 10, 21`) | **9** (`9/9/9`) | 0 / 0 / 0 | 0 | **0** | 0 / 0 | 0 | 0 vv | **0** | `1.00–3.00` | `""` |
| **TOTAL** | **93** | **1,589** | **15** | **28 (`28/28/28`)** | **0 / 0 / 0** | **8 (`8G/0g`)** | **0** | **1 / 2** | **2** | **2 vv (`91` prose)** | **0** | **`1.00–3.00`** | **`""`** |

---

## 2. Core Checklist Verification Summary

### 2.1 Divine Name Lock (`CHARTER.md` §5.1)
- **PASS:** Every single `H3068` occurrence (`ch_09`: vv. `9, 14, 18, 19, 24, 27`; `ch_10`: vv. `8, 10, 11, 12 [2×], 14 [2×], 19, 25, 30, 32, 40, 42`; `ch_11`: vv. `6, 8, 9, 12, 15 [2×], 20 [2×], 23`) renders strictly **`YHWH`** in `OAV` and **`Yahweh`** in `OLV`/`ODV` (**28/28/28**).
- **PASS:** **0** all-caps `LORD`, **0** `Yahweh` in `OAV`, **0** `YHWH` in `OLV`/`ODV`. All `8× H430` occurrences (`9:9, 18, 19, 23, 24; 10:19, 40, 42`) are properly capitalized **`God`**.

### 2.2 Poetry & Exact Line-Count Lock (`10:12–13` ONLY)
- **PASS:** `JOS 10:12` has `is_poetry: true` with exact **`3/3/3`** lines (`OAV = OLV = ODV`).
- **PASS:** `JOS 10:13` has `is_poetry: true` with exact **`4/4/4`** lines (`OAV = OLV = ODV`).
- **PASS:** All remaining **91** verses across `JOS 9–11` have `is_poetry: false` and **`0` `\n`** line breaks.

### 2.3 Key Morphology, Lexicon & OSHB Override Verification
- **`JOS 9:4` (`וַיִּצְטַיָּרוּ`, `H6737`):** Hapax Hithpael *acted as envoys / disguised themselves as envoys* accurately preserved in primary tiers; `exegetical_note` transparently documents the `ד/ר` variant `וַיִּצְטַיָּדוּ` (`H6679`, *provisioned themselves*, Swete LXX `9:10` `ἐπεσιτίσαντο`).
- **`JOS 9:12` (`2mp` suffix `אֲלֵיכֶם`):** Primary tiers render `to you [pl.]` / `to you`, accurately overriding the erroneous OSHB `Sp2ms` morphological tag on Token #10 (along with `מִבָּתֵּינוּ` `H1004` *from our houses/homes*).
- **`JOS 10:12–13` (`H1826` `דּוֹם` / `וַיִּדֹּם`):** Rendered accurately as *be-still / stand still / halt your course* and *stood-still / stood still* — **zero** trace of the corrupted OSHB auto-gloss `wail`.
- **`JOS 11:6, 9` (Anti-chariot command & execution):** Both `תְּעַקֵּר` / `עִקֵּר` (`H6131`, *hamstring/hamstrung*) and `תִּשְׂרֹף בָּאֵשׁ` / `שָׂרַף בָּאֵשׁ` (*burn/burned with fire*) match precisely across all three tiers; `11:6#16` `חֲלָלִים` (`H2491`, *slain*) overrides corrupted gloss `profaned`.
- **High-risk OSHB auto-gloss traps (`H3898` *fight*, `H5869` *eyes/sight*, `H5387` *chieftain/leader*, `H5921` *upon/against*, `H5971` *people*, `H7227` *many/great*, `H7218` *head*, `H5299` *heights*, `H7626` *tribes*, `H6062` *Anakim*, `H1661` *Gath*, `H2510` *Mount Halak*):** All audited and cleanly overridden across all 93 verses.
- **Locked Historical Glossary (`glossary_historical.json`, 183 entries):** All 32 applicable locked Strong’s entries verified across `JOS 9–11` (`H3068`, `H430`, `H6213`, `H8064`, `H776`, `H5315`, `H120`, `H2896`, `H5397`, `H8104`, `H779`, `H1285`, `H8549`, `H7621`, `H7965`, `H5387`, `H3372`, `H8085`, `H1697`, `H5159`, `H5650`, `H4196`, `H3772`, `H5712`, `H4264`, `H7626`, `H1471`, `H4428`, `H4467`, `H1368`, `H2428`, `H2763`). Note `H4397 + H3068` (`מַלְאַךְ יְהוָה`) has 0 compound occurrences in `JOS 9–11`.
- **Token-index audit:** Every `Token #N` citation in `exegetical_note` across all 93 verses verified directly against `data/ot/JOS/ch_09..11.json` (`100%` exact match).
- **Doublet check (`10:15` vs `10:43`):** Confirmed Hebrew source identity (`True`) and verbatim `OAV`/`OLV`/`ODV` consistency (`True/True/True`).

### 2.4 *Ketiv/Qere* (`9:7` Double Pair)
- **PASS:** Sole *Ketiv/Qere* verse in `JOS 9–11` (`9:7`, 2 pairs):
  1. Token #1: *Ketiv* `ויאמרו` (3mp) vs. *Qere* **`וַיֹּאמֶר`** (3ms) — primary tiers follow *Qere*.
  2. Token #11: *Ketiv* `אכרות` (plene) vs. *Qere* **`אֶכְרָת`** (defective before maqqeph) — primary tiers follow *Qere*.
  - Both pairs are explicitly documented in `9:7` `exegetical_note`, and the `ch_09` `+6` offset (`9:7` → Swete LXX `9:13`, NOT raw slot 7 which holds `8:34`) is explicitly flagged.

### 2.5 Swete LXX Shift, Missing Verses & DSS Extant Bounds
- **`ch_09` `+6` Offset:** Verified every single Greek quotation across `9:1–27` (accent-normalized check against actual aligned `lxx_text`: `9:1–2` aligned 1:1; `9:3–21` aligned to `ch_09.json` slots `9–27`; `9:22–27` properly noted as displaced past slot `27`). Zero mis-citations of shifted `9:3–8` Mount Ebal Greek!
- **Missing LXX (`10:15`, `10:43`):** Both `has_lxx_text: false` verses are explicitly documented as omitted in Swete LXX (`B`).
- **Major Proper-Name Variants:** `10:1, 3` MT `אֲדֹנִי־צֶדֶק` (*Adoni-zedek*) vs. Swete LXX `Ἀδωνιβέζεκ` (*Adoni-bezek*), `10:3, 5, 23, 34, 37` *Eglon* vs. LXX `Ὀδολλάμ` (*Adullam*), `10:33` *Horam king of Gezer* vs. LXX *Ailam king of Gaza*, and `11:22` LXX omission of *Gath* all accurately documented.
- **LXX Verification:** Accent-normalized automated check matched **100%** of quoted Greek phrases against the actual `lxx_text` (the single non-substring token `βιβρώσκω` at `9:12` is the lexical lemma for the attested participle `βεβρωμένοι` in Swete LXX `9:18`).
- **DSS Extant Bounds (`DJD XIV`):** `4QJoshᵃ` (`4Q47`) cited **exclusively** on **`10:2–5, 8–11`** (with explicit zero-fragment disclaimers on `9:1`, `10:1`, `10:6–7`, and `11:1`). **`0`** mentions of `XJosh` / MS 2713; **`0`** lacuna or out-of-bounds citations of `4QJoshᵇ` (`4Q48`).

### 2.6 Formatting, Quote Balance & Clean-Room Gate
- **ASCII quotes (`'` / `"`):** **0** across all 93 verses (`OAV`, `OLV`, `ODV`, `exegetical_note`).
- **Curly quote balance (`export_bible.check_curly_balance`):** **100% balanced** across all 4 fields (`analytical`, `literary`, `dynamic`, `exegetical_note`) in all 3 chapters (multi-verse speech boundaries at `9:9–13`, `9:19–20`, `9:22–23`, `9:24–25`, and `10:18–19` open and close cleanly).
- **Stray markdown italics (`*` / `_`) in `exegetical_note`:** **0**.
- **Single brackets `[...]` in `OLV`/`ODV`:** **0**.
- **`shall` / contractions in `ODV`:** **0**.
- **ASCII arrow (`->`) in notes:** **0** after surgical fix in `9:4`.

---

## 3. Itemized Surgical Edits Applied

| # | Ref | Field | Original | Edited | Source-Verified Rationale |
| :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | **`JOS 9:4`** | `exegetical_note` | `with expected sibilant metathesis tsade/tav -> teth` | `with expected sibilant metathesis and emphatic assimilation, tsade + tav → tsade + teth` | Replaced ASCII arrow `->` with Unicode `→` (matching `11:15`) and sharpened the Hithpael phonological description of `וַיִּצְטַיָּרוּ` (`H6737`). |
| 2 | **`JOS 9:10`** | `exegetical_note` | `Swete LXX 9:16 adds καὶ ἐν Ἐδράειν ‘and in Edrei,’ harmonizing with Deut 1:4 and Josh 12:4` | `Swete LXX 9:16 reads βασιλεῖ τῶν Ἀμορραίων ‘king of the Amorites’ for MT ‘king of Heshbon’ and adds καὶ ἐν Ἐδράειν ‘and in Edrei,’ harmonizing with Deut 1:4 and Josh 12:4` | Recorded the additional substantive divergence in Swete LXX `9:16` (`king of the Amorites` vs. MT `מֶלֶךְ חֶשְׁבּוֹן`) verified directly in `ch_09.json` slot 16. |
| 3 | **`JOS 10:12`** | `literary` (L1) | `At that time Joshua spoke to Yahweh on the day Yahweh delivered the Amorites before the sons of Israel, and he declared in the sight of Israel:` | `Then Joshua spoke to Yahweh on the day Yahweh delivered the Amorites before the sons of Israel, and he declared in the sight of Israel:` | Eliminated slight redundancy (`At that time ... on the day`) and matched `אָז` (`H227`, *Then*) cleanly; exact `3/3/3` line count preserved. |
| 4 | **`JOS 10:13`** | `dynamic` (L4) | `...and delayed going down for nearly a full day.` | `...and delayed going down for about a full day.` | Better reflects the approximative Hebrew preposition `כְּ־` in `כְּיוֹם תָּמִים` (*about a full day*, rather than implying strictly less than a full day); exact `4/4/4` line count preserved. |

*`ch_11.json` required **0** surgical edits — every token, rendering, locked glossary term, LXX comparison, and note passed inspection cleanly.*

---

## 4. Final Automated Gate Output

```text
JOS ch_09: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=6 | YHWH/Yahweh=6/6/6 | LORD=0 | poetry=[] | non_poetry_nl=[]
  word/token ratios: min=1.43, max=2.67

JOS ch_10: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=13 | YHWH/Yahweh=13/13/13 | LORD=0 | poetry=[(12, 3, 3, 3), (13, 4, 4, 4)] | non_poetry_nl=[]
  word/token ratios: min=1.04, max=2.52

JOS ch_11: 0 errors, 0 warnings | auditor_model=''
  analytical curly balance: []
  literary curly balance: []
  dynamic curly balance: []
  exegetical_note curly balance: []
  H3068=9 | YHWH/Yahweh=9/9/9 | LORD=0 | poetry=[] | non_poetry_nl=[]
  word/token ratios: min=1.00, max=3.00
```

**Status:** **Pass 2A COMPLETE — Ready for Pass 2B (Poetic/Discourse/Clean-Room) & Pass 3 (Blind Back-Translation & Sign-Off).**
