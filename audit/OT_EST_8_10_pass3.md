# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Esther (`EST`) 8–10

**Scope:** `EST 8:1–10:3` (`3` chapters, `52` prose verses, `933` WLC tokens — **final batch of the 12 Historical Books / 249 chapters**)  
**Files Certified:**
- `json/ot/EST/ch_08.json` (`17` vv, `343` tokens)
- `json/ot/EST/ch_09.json` (`32` vv, `544` tokens)
- `json/ot/EST/ch_10.json` (`3` vv, `46` tokens)

**`auditor_model` Stamp (exact, all 3 files):**  
`"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## Stage 1 — Blind Back-Translation Summary (Pre-Source Read)

Read strictly the English `analytical` (OAV), `literary` (OLV), `dynamic` (ODV), and pericope titles of `ch_08..10.json` before opening `brief_EST.md` or any Hebrew/LXX source files.
- **Zero unintended divine names** spotted across all 3 tiers and all 8 pericope titles.
- **Poetic/prose check:** Entire batch reads as crisp, uninterrupted narrative prose with clear pacing (including the ten-sons roll call in `9:7–9`).
- **Blind flags queued for Stage 2 source interrogation:**
  1. `8:5` ODV adds *“and sent out”* (*“devised and sent out to annihilate”*) — verify against MT Hebrew.
  2. `8:7, 9:13–14, 9:25` lexical split (*“hanged on the pole”* in OAV/OLV vs. *“impaled on the pole”* in ODV, plus ODV *“publicly”* in `9:13`).
  3. `8:10` equestrian phrasing (*“royal swift-steeds, offspring of the royal-stud”*).
  4. `8:11` possible referent ambiguity of *“little-ones and women”* in OAV.
  5. `8:17` Hithpael *“declaring-themselves-Jews”* / *“professed to be Jews”* and ODV *“other nations throughout the empire”*.
  6. `9:1` referent of *“it was overturned”* in OAV.
  7. `9:10` ODV links back to `9:6` without repeating *“they killed”* — verified smooth syntax.
  8. `9:12` exclamation *“what have they done!”* and 3× `2fs` royal offer suffixes.
  9. `9:25` referent of *“she came before the king”* and idiom *“with the written-decree”*.
  10. `9:30` subject variation across tiers (*“And he sent”* OAV / *“And letters were sent”* OLV / *“Mordecai sent letters”* ODV).
  11. `10:1–3` tribute nuance (*“tribute”* / *“tribute tax”*) and *“second in rank”*.

---

## Stage 2 — Source Verification, Hard Locks & Surgical Edit

Verified every Stage 1 flag and all `EST` hard locks against `brief_EST.md`, `data/ot/EST/ch_08..10.json`, `sources/morphhb/wlc/Esth.xml`, and Swete `LXX-B`.

### Itemized Surgical Fix Applied (`1` edit)
| Ref | Field | Before | After | Source Rationale |
|---|---|---|---|---|
| **`EST 8:5`** | `dynamic` (ODV) | `...that Haman son of Hammedatha the Agagite devised and sent out to annihilate the Jews...` | `...that Haman son of Hammedatha the Agagite devised and wrote to annihilate the Jews...` | MT reads `מַחֲשֶׁבֶת הָמָן ... אֲשֶׁר כָּתַב לְאַבֵּד` (*“the scheme of Haman ... which he wrote to destroy”*); removes unprompted *“and sent out”* while preserving natural ODV flow. |

*(All other Stage 1 flags were verified source-faithful and properly documented in `exegetical_note` — e.g., `8:7, 9:13–14, 9:25` `עֵץ`/`תָּלָה` OAV/OLV literal “hanged on the pole” vs. ODV Achaemenid “impaled on the pole”; `8:11` dual syntax note on `טַף וְנָשִׁים`; `9:10` ODV cohesive syntax from `9:6–9`; `9:30` singular `וַיִּשְׁלַח` rendered personally in OAV/ODV and impersonally in OLV.)*

### Hard-Lock & Quantitative Verification Matrix
| Check | Target | Verified Result |
|---|---|---|
| **Zero Divine Names** (`\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` across `analytical`, `literary`, `dynamic`, & pericope titles) | **`0` hits** | **`0` hits** ✅ |
| **100% Prose** (`is_poetry: false`, `\n` count across all 52 verses) | `0` poetry, `0` `\n` | **`0` poetry, `0` `\n`** (`9:7–9` prose; 10 *paseq* dividers & *ariach al gabei ariach* layout noted in `exegetical_note` only) ✅ |
| **Masoretic *Ketiv/Qere* (`8/8` vv, `9/9` pairs)** | Primary = *Qere*; notes cite both | **`8/8` vv, `9/9` pairs verified:** `8:1`, `8:7`, `8:13` (`2` pairs), `9:15`, `9:18`, `9:19`, `9:27` (`וקבל`/`וְקִבְּלוּ`), `10:1` (`אחשרש`/`אֲחַשְׁוֵרוֹשׁ`) ✅ |
| **Swete `LXX-B` blanks, shift & Additions E–F** | In `exegetical_note` only; Greek verified | **`8:12` Add E** (`24` segs, `470` words), **`9:5` blank** (`has_lxx_text: false`), **`9:30–32` 1-verse shift** (`MT 9:31` = Swete `9:30`, `MT 9:32` = Swete `9:31`, `ch_09.json[32]` blank), **`10:3` Add F** (`11` segs, `233` words); `9:10` `καὶ διήρπασαν` vs. `9:15–16` `καὶ οὐδὲν διήρπασαν` verified verbatim; `9:7–9` 11 Greek names verified; all polytonic citations match `data/ot/EST/ch_08..10.json` (standard acute/grave end-of-phrase accentuation) ✅ |
| **Key Cruces** | Verified accurate | **`8:9`** (`43` `<w>`/maqaf-split words, `34` space-separated units, `193` consonantal letters in `Esth.xml`), **`8:17`** (`מִתְיַהֲדִים`), **`9:1`** (`וְנַהֲפוֹךְ הוּא`), **`9:12`** (`3×` genuine `Sp2fs` suffixes), **`9:21, 27, 29, 31 [3×], 32`** (`7×` Piel `קִיֵּם`), **`10:3`** (`second in rank` across all 3 tiers), **`עֵץ`/`תָּלָה`** Achaemenid impalement notes ✅ |
| **DSS / Qumran Citations** | **`0` hits** (no `4Q550`!) | **`0` hits** across all 52 verses & notes ✅ |
| **Typography & Note Hygiene** | Clean | `0` straight ASCII quotes, `0` stray `*`/`_`, `0` `behold`, `0` `shall`/contractions/`[...]` in OLV/ODV, `0` doubled words, `0` internal filenames/XML/meta-language (`hta` regex hit was benign substring inside `Parmashta`), balanced curly quotes (`8:5–6` & `8:7–8` multi-verse speeches balanced across chapter), all `[EV ...]` cross-refs verified against WLC (`Dan 6:9,13,16`, `1 Kgs 5:8,27`, `Zech 2:8,15`, `Ps 30:12`, `Ps 7:17`, `Neh 3:36`) ✅ |
| **`export_bible.audit_ot_chapter`** | `([], [])` on ch 8, 9, 10 | **ch 8: `([], [])` · ch 9: `([], [])` · ch 10: `([], [])`** ✅ |
| **Exact `auditor_model` Stamp** | Exact string on all 3 | **Verified `True` on `ch_08.json`, `ch_09.json`, `ch_10.json`** ✅ |

---

## Certification Verdict

**PASS — CERTIFIED (`EST 8–10`, 52/52 verses, 933/933 WLC tokens).**  
With this final batch certified, all **12 Historical Books (249 chapters)** have completed Pass 3 Two-Stage Blind Back-Translation auditing.
