# Pass 2A Exegetical Fidelity & Apparatus Audit — Esther (`EST`) 8–10

- **Scope:** `EST` chapters `8–10` (`52` prose verses, `933` WLC tokens — **final Pass 2A batch of all 249 Historical chapters**)
- **Target Files Audited & Surgically Edited:**
  - `translations/ot/EST/ch_08.json` (`17` vv, `343` tok; `auditor_model: ""` preserved)
  - `translations/ot/EST/ch_09.json` (`32` vv, `544` tok; `auditor_model: ""` preserved)
  - `translations/ot/EST/ch_10.json` (`3` vv, `46` tok; `auditor_model: ""` preserved)
- **Status:** **PASS** — `13` surgical edits (`15` phrase replacements) applied across `13` verses (`1` factual consonantal letter count fix + `14` public-note hygiene cleanups); `0` defects remaining in translation tiers or apparatus.

---

## 1. Mandatory Gate Verification Summary

| Gate | Requirement | Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` on `EST 8, 9, 10` | **PASS** — `ch_08: ([], [])`, `ch_09: ([], [])`, `ch_10: ([], [])` |
| Divine-name zero lock | `0` hits of `\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` across `OAV`/`OLV`/`ODV` (`52` vv) | **PASS** — `0` hits (strict & loose theological-term regex scans) |
| Prose lock | `52/52` `is_poetry: false`, `0` `\n` (incl. `9:7–9` ten sons) | **PASS** — `0` poetry flags, `0` newlines |
| Masoretic *Ketiv/Qere* | `8` vv / `9` pairs; main tiers follow *Qere*, notes cite both | **PASS** — `8/8` vv (`9/9` pairs) verified against `Esth.xml`: `8:1`, `8:7`, `8:13` (double), `9:15`, `9:18`, `9:19`, `9:27`, `10:1` |
| Swete `LXX-B` (`Est`) | `9:5` blank, `9:30–32` 1-verse shift, Add E (`8:12`) & Add F (`10:3`) notes-only | **PASS** — all verified verbatim (see §3) |
| Canonical Qumran / DSS | `0` citations (`0` canonical Esther MSS; never cite `4Q550`) | **PASS** — `0` Qumran / DSS / `4Q550` mentions |
| Public note hygiene | `0` internal filenames, raw XML/OSHB tags, meta-language, ASCII quotes, unbalanced quotes, stray markdown | **PASS** — `0` hits remaining after surgical cleanup |
| `auditor_model` stamp | Leave `""` for Pass 3 | **PASS** — `""` across `ch_08`, `ch_09`, `ch_10` |

---

## 2. Itemized Surgical Edits Applied (`13` Edits / `15` Phrase Replacements across `13` Verses)

### A. Factual Textual Precision Fix (`1` Edit)
1. **`EST 8:9` (`ch_08.json`):** `exegetical_note` corrected from `"At 43 Hebrew words (192 consonantal letters), Esther 8:9 is the longest verse in the entire Masoretic Hebrew Bible."` → `"At 43 maqaf-separated Hebrew words (193 consonantal letters in the Leningrad Codex), Esther 8:9 is the longest verse in the Masoretic Hebrew Bible."`
   - *Verification:* Counted directly in both `sources/morphhb/wlc/Esth.xml` (`43` `<w>` tokens, `193` consonantal Hebrew letters) and across all OT `data/ot/` JSONs (`max tokens = 43` at `EST 8:9`; `max consonantal letters = 193` at `EST 8:9`; `max whitespace-separated words = 35` at `2KI 1:6` vs. `34` in `EST 8:9`).

### B. Public-Note Meta-Language Hygiene Cleanups (`14` Phrase Replacements across `12` Verses)
Removed internal pipeline terminology (`WLC tokens`, `in WLC`, `primary tiers`, `Primary translation tiers`) from public-facing `exegetical_note` fields:
- **`EST 8:1` (`2` edits):** `"343 WLC tokens"` → `"343 Hebrew words"`; `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 8:7` (`1` edit):** `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 8:12` (`1` edit):** `"Primary translation tiers strictly preserve"` → `"This translation strictly preserves"`.
- **`EST 8:13` (`1` edit):** `"primary tiers follow the Qere in both cases"` → `"this translation follows the Qere in both cases"`.
- **`EST 9:1` (`1` edit):** `"544 WLC tokens"` → `"544 Hebrew words"`.
- **`EST 9:8` (`1` edit):** `"in WLC"` → `"in the Masoretic Text"`.
- **`EST 9:9` (`1` edit):** `"in WLC"` → `"in the Masoretic Text"`.
- **`EST 9:15` (`1` edit):** `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 9:18` (`1` edit):** `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 9:19` (`1` edit):** `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 9:27` (`1` edit):** `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.
- **`EST 10:1` (`2` edits):** `"46 WLC tokens"` → `"46 Hebrew words"`; `"primary tiers follow the Qere"` → `"this translation follows the Qere"`.

---

## 3. Verified Textual, Apparatus & Lexical Locks

### Masoretic *Ketiv/Qere* (`8` vv / `9` pairs — verified against `Esth.xml`)
- **`8:1`:** K `היהודיים` / Q `הַיְּהוּדִים` — followed & noted.
- **`8:7`:** K `ביהודיים` / Q `בַּיְּהוּדִים` — followed & noted.
- **`8:13` (double):** (1) K `היהודיים` / Q `הַיְּהוּדִים`; (2) K `עתודים` / Q `עֲתִידִים` — both followed & noted.
- **`9:15`:** K `היהודיים` / Q `הַיְּהוּדִים` — followed & noted.
- **`9:18`:** K `והיהודיים` / Q `וְהַיְּהוּדִים` — followed & noted.
- **`9:19`:** K `הפרוזים` / Q `הַפְּרָזִים` — followed & noted.
- **`9:27`:** K `וקבל` (sg.) / Q `וְקִבְּלוּ` (pl.) — followed & noted with parallel to collective sg. `9:23`.
- **`10:1`:** K `אחשרש` (unique defective spelling) / Q `אֲחַשְׁוֵרוֹשׁ` — followed & noted.

### Swete `LXX-B` (`Est`) Alignment, Blanks & Additions E–F
- **`8:12` — Add E (`[1]–[24]`, `470` Greek words):** Notes-only; zero leakage into main tiers. Greek citations verified verbatim in Swete `Est` (`Μακεδών` / `Μακεδὼν` seg. 10, `Μακεδόνας` seg. 14, `υἱοὺς τοῦ ὑψίστου μεγίστου ζῶντος θεοῦ` seg. 16, `ὁ πάντα δυναστεύων θεός` / `θεὸς` seg. 21).
- **`9:5`:** Genuinely blank in Swete `LXX-B` (`has_lxx_text: false`); cleanly noted.
- **`9:30–32` 1-verse shift:** `LXX-B` omits `MT 9:30`. Notes accurately map `MT 9:31` → Swete `Est 9:30` (`καὶ Μαρδοχαῖος καὶ Ἐσθὴρ ἡ βασίλισσα ἔστησαν ἑαυτοῖς...`) and `MT 9:32` → Swete `Est 9:31` (`καὶ Ἐσθὴρ λόγῳ ἔστησεν εἰς τὸν αἰῶνα, καὶ ἐγράφη εἰς μνημόσυνον.`). Zero mispaired notes.
- **`10:3` — Add F (`[1]–[11]`, `233` Greek words):** Notes-only; zero leakage into main tiers. Dream interpretation (`Παρὰ τοῦ θεοῦ ἐγένετο ταῦτα`) and Lysimachus colophon (`ἐπιστολὴν τῶν Φρουραί`, `114` or `78 BCE`) verified verbatim.
- Other cited Greek checked against Swete `Est` (`8:1–17`, `9:1–29`, `10:1–3`): verified accurate (minor sentence-internal grave vs. citation acute accents reflect standard Greek orthography).

### Cruces, Morphology, Special Markings & Lexical Fidelity
- **`8:17` `מִתְיַהֲדִים` (`H3054` hapax):** *were declaring-themselves-Jews* / *declared themselves Jews* / *professed to be Jews* — accurate.
- **`9:1` `וְנַהֲפוֹךְ הוּא`:** *yet it was overturned* / *yet the opposite happened* / *yet the tables were completely turned* — accurate.
- **`9:7–9`:** `10` `x-paseq` dividers verified in `Esth.xml` (`3` in `9:7`, `3` in `9:8`, `4` in `9:9`); kept strictly prose (`is_poetry: false`, `0` `\n`), with *ariach al gabei ariach* column layout noted strictly as scribal tradition.
- **`9:7, 9, 29` enlarged/diminutive letters:** Noted strictly as traditional *Megillat Esther* reception history (explicitly marked as not encoded in Leningrad Codex).
- **`9:12` `2fs`:** All `3` genuine `2fs` tokens (`שְּׁאֵלָתֵךְ`, `לָךְ`, `בַּקָּשָׁתֵךְ`) verified in source morphology.
- **`8:7; 9:13–14, 25` `עֵץ`/`תָּלָה`:** Consistently rendered *pole* / *hanged* or *impaled*, with Achaemenid impalement context in notes.
- **`9:24–32` *Pur/Purim* & Piel `קִיֵּם` (`7×`):** All `7` occurrences verified (`9:21, 27, 29, 31 [3×], 32`).
- **`10:3` `מִשְׁנֶה לַמֶּלֶךְ אֲחַשְׁוֵרוֹשׁ`:** *second in rank to King Ahasuerus* across all three tiers.
- **Paragraph starts (`is_paragraph_start`):** Verified `ch_08: [1, 3, 7, 15]`, `ch_09: [1, 5, 12, 20, 29]`, `ch_10: [1]`.
- **Chapter-level curly quote balance:** Verified `ch_08` (`2/2`, `2/2`, `3/3`), `ch_09` (`2/2`, `2/2`, `2/2`), `ch_10` (`0/0`, `0/0`, `0/0`).

No files outside `translations/ot/EST/ch_08..10.json` and this report were modified. Ready for Pass 3 audit.
