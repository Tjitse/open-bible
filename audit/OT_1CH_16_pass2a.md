# Pass 2A Audit Report — 1 Chronicles 16 (`1CH 16`)

- **Audit Pass:** Pass 2A (Exegetical Fidelity, Apparatus & Clean-Room Hygiene)
- **Target File:** `json/ot/1CH/ch_16.json`
- **Source File:** `data\ot\1CH\ch_16.json` (`43` verses, `409` WLC tokens, `0/0` Ketiv/Qere)
- **Governance:** `CHARTER.md` v2.0, `data/ot/1CH/brief_1CH.md` (§4 Section B), `data/ot/glossary_historical.json`
- **Status:** **PASS — 15 surgical edits applied; `auditor_model` left `""` for Pass 3**

---

## 1. Quantitative & Lock Verification Summary

| Gate | Required | Verified | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter('1CH', 16, ...)` | `([], [])` | `([], [])` | PASS |
| Verses / WLC Tokens | `43` vv / `409` tok | `43` vv / `409` tok | PASS |
| `H3068` (`יְהוָה`) | `25` (`YHWH` OAV / `Yahweh` OLV, ODV; `0` `LORD`) | `25` / `25` / `25` (`0` `LORD`) | PASS |
| `H430` (`אֱלֹהִים`) / `H136` / `H3050` / `H3069` | `10` / `0` / `0` / `0` | `10` / `0` / `0` / `0` | PASS |
| Masoretic Ketiv/Qere | `0/0` | `0/0` | PASS |
| WLC Paragraph Starts | `[1, 5, 8, 23, 37]` (`5`) | All 5 documented in notes | PASS |
| Locked Poetry (`16:8–36`) | `29` vv, `62` lines exact (`26×2 + 2×3 + 1×4`) in all 3 tiers | OAV `62`, OLV `62`, ODV `62` (`{2: 26, 3: 2, 4: 1}`) | PASS |
| Prose Framing (`16:1–7, 37–43` incl. `16:41`) | `14` vv, `is_poetry: false`, `0` `\n` | `14` vv, `false`, `0` `\n` | PASS |
| Brackets (`OLV`/`ODV`) & ASCII Quotes | `0` single `[...]`; `0` ASCII quotes; balanced curly quotes | `0` / `0` / balanced (2 valid possessives `patriarchs’`, `Moses’`) | PASS |
| Stray Markdown Italics / DSS Citations | `0` `*` or `_` in notes; `0` `1CH` DSS citations | `0` / `0` | PASS |
| Public Note Hygiene | `0` `"locked"`, `"primary tiers"`, `"Overrides"`, internal filenames/XML/OSHB tags | `0` remaining after cleanup | PASS |
| `auditor_model` | Unstamped (`""`) for Pass 3 | `""` | PASS |

---

## 2. Swete `LXX-B` (`1Ch 16`) & Cross-Reference Verification

- **Swete CSV Parity:** `0` mismatches between `data/ot/1CH/ch_16.json` and `sources/LXX-Swete-1930/00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv` across all `43` verse slots.
- **`16:24` Genuine `LXX-B` Omission:** Swete slot `242420` (`242420–242421`) is literally empty (`""`). The `exegetical_note` clearly explains the Codex Vaticanus omission and eye-skip hypothesis (refined to clarify `αὐτοῦ` stands at the end of v. 23 and in the parallel Greek of v. 24, cf. Ps 95:3 LXX).
- **Greek Citations in Notes:** All `65` Greek citation segments verified against Swete `1Ch 16` (`0` textual errors; intentional comparisons `πατριαί` in v. 28 and `αὐτοῦ` in v. 24 verified).
- **Cross-References & Rare Lexical Counts Checked Directly:**
  - `H2304` (`חֶדְוָה`, v. 27): verified `2×` in Hebrew OT (`1CH 16:27`, `NEH 8:10`).
  - `H829` (`אֶשְׁפָּר`, v. 3): verified `2×` in OT (`1CH 16:3`, `2SA 6:19`).
  - All `1CH` / `2CH` / `EZR` / `NEH` / `PSA 96, 105, 106` / `2SA 6` parallel readings verified verbatim against source JSONs.
  - All Strong’s citations in `exegetical_note` verified against verse tokens (cross-verse/homograph contrasts: `H3068/H3069/H3050/H136` overview in v. 1, `H7782` in v. 6, `H639` in v. 30, `H3050` in v. 36).

---

## 3. Chronicler vs. Psalter Variant & Lexical Trap Matrix

| Verse | Hebrew / Check | Verified Rendering (`OAV` / `OLV` / `ODV`) | Status |
|---|---|---|---|
| `16:5` | `נְבָלִים` (`H5035`, NOT *skin-bottle*) | `harps` / `harps` / `harps` (paired with `lyres`) | PASS |
| `16:11` | `דִּרְשׁוּ` (`H1875`) | `Seek` / `Seek` / `Seek` | PASS |
| `16:13` | `זֶרַע יִשְׂרָאֵל` (NOT *Abraham*) | `Israel` / `Israel` / `Israel` | PASS |
| `16:15` | Impv. `זִכְרוּ` (NOT *He remembers*) | `Remember` / `Remember` / `Remember` | PASS |
| `16:19` | `2mp` `בִּהְיוֹתְכֶם` (NOT *they were*) | `when you were` in all 3 tiers | PASS (fixed `OLV` echo!) |
| `16:25–26` | Plural `אֱלֹהִים` + `אֱלִילִים` | plural `gods`; `worthless-idols` / `worthless idols` | PASS |
| `16:27` | `חֶדְוָה בִּמְקֹמוֹ` (NOT *beauty in sanctuary*) | `joy ... in his place` / `joy ... in his place` / `joy ... dwelling place` | PASS |
| `16:29` | `לְפָנָיו` (NOT *courts*), `3` lines | `before him` / `before him` / `into his presence` | PASS |
| `16:30` | `אַף` (`H637` emphatic, NOT *anger*) | `indeed` / `indeed` / `surely` | PASS |
| `16:31` | `וְיֹאמְרוּ` (`3mp` jussive) | `let them say` / `let them say` / `let them proclaim` | PASS (fixed `OLV` verb order!) |
| `16:34, 41` | `חֶסֶד` (`H2617`, NOT *shame*) | `steadfast-love` / `steadfast love` / `unfailing love` | PASS |
| `16:35` | `אֱלֹהֵי יִשְׁעֵנוּ` + `וְהַצִּילֵנוּ`, `4` lines | `God of our salvation` + `deliver us` (`who saves us` + `rescue us` ODV) | PASS |
| `16:36` | `וְהַלֵּל לַיהוָה` (NOT *Hallelujah*), `3` lines | `and praised YHWH` / `Yahweh` + note on spoken acclamation reading | PASS |

---

## 4. Itemized Surgical Edits Applied (`15` Replacements)

### A. Clean-Room Originality & Hebrew Fidelity (`OLV`, `2` edits)
1. **`16:19` (`OLV`):** Changed `of little account, and sojourners in it,` → `very few, and sojourners in it,` — removes commercial translation phrasing echo (`ESV`/`NRSV`) and aligns more directly with Hebrew `כִּמְעַט` (*very few / scarce*).
2. **`16:31` (`OLV`):** Changed `Let the heavens be glad, and let the earth rejoice;` → `Let the heavens rejoice, and let the earth be glad;` — restores exact Hebrew verb order (`יִשְׂמְחוּ` *rejoice* / `וְתָגֵל` *be glad*) across all three tiers and removes `ESV` inversion.

### B. Apparatus Precision Polish (`exegetical_note`, `4` edits)
3. **`16:24` (`note`):** Clarified eye-skip phrasing to `(αὐτοῦ at the close of v. 23 and in the parallel Greek of v. 24, cf. Ps 95:3 LXX)` and removed `locked`.
4. **`16:25` (`note`):** Noted Swete `LXX-B` omits conjunction `וְ` before `φοβερός` as in Ps 96:4.
5. **`16:28` (`note`):** Clarified that dative `πατρί` stands in apposition to `τῷ κυρίῳ` (`δότε τῷ κυρίῳ πατρὶ τῶν ἐθνῶν`).
6. **`16:36` (`note`):** Added concise transparency note for the alternative spoken-acclamation syntax of `וְהַלֵּל לַיהוָה` (*“Amen, and praise to Yahweh!”*) alongside the infinitive-absolute narrative reading (*“and praised Yahweh”*).

### C. Public Note Hygiene (`exegetical_note`, `9` edits + `v. 24` above = `10` vv cleaned)
7. **`16:1`:** Expanded first `WLC` to `Westminster Leningrad Codex (WLC)`; changed `Locked sacrificial nouns:` → `Key sacrificial terms:`.
8. **`16:2`:** Changed `Locked בָּרַךְ` → `The covenant verb בָּרַךְ`.
9. **`16:13`:** Changed `Primary tiers follow` → `This translation follows`.
10. **`16:15`:** Changed `Locked בְּרִית` → `The noun בְּרִית`.
11. **`16:19`:** Changed `Primary tiers faithfully preserve` → `This translation faithfully preserves`.
12. **`16:20`:** Changed `Locked מַמְלָכָה` → `The noun מַמְלָכָה`.
13. **`16:22`:** Changed `Locked מָשִׁיחַ` → `The titles מָשִׁיחַ`.
14. **`16:27`:** Changed `Primary tiers preserve` → `This translation preserves`.
15. **`16:41`:** Changed `Locked חֶסֶד I` → `The noun חֶסֶד I`.

---

## 5. Final Verification Note

All automated gates and custom lock checks were re-run after editing:
- `export_bible.audit_ot_chapter('1CH', 16, src, tr)` → **`([], [])`**
- Locked poetry `16:8–36`: **`29` vv, `62` lines exact in `OAV`, `OLV`, and `ODV`** (`26×2 + 2×3 + 1×4`)
- Prose framing `16:1–7, 37–43`: **`14` vv, `is_poetry: false`, `0` `\n`**
- `H3068`: **`25/25/25`** (`0` `LORD`), `H430`: **`10`**, `H136/H3050/H3069`: **`0`**, `K/Q`: **`0/0`**
- `auditor_model`: **`""`** (ready for Pass 3!)
