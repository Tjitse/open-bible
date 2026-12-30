# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 1–4 (`B1`)

- **Scope:** `2CH 1–4` (`74` prose verses, `1,160` WLC tokens; Pass 2A & 2B previously cleared)
- **Method:** Strict Two-Stage Blind Back-Translation Audit (Stage 1 English-only back-translation prior to reading any Hebrew/LXX/notes/brief; Stage 2 comparison against MT/WLC, Swete `LXX-B`, `brief_2CH.md`, and `CHARTER.md` v2.0)
- **Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_01.json`–`ch_04.json`
- **Automated Gate Result:** `export_bible.audit_ot_chapter` returned **`([], [])`** on all 4 chapters (`ch 1, 2, 3, 4`).

---

## 1. Stage 1 — Blind Back-Translation Summary (English Only)

Extracted and read solely the `analytical`, `literary`, and `dynamic` English strings for all `74` verses before inspecting any source JSON, `exegetical_note`, or brief:

- **Solomon’s Gibeon dialogue (`1:7–12`):** All second-person pronouns read consistently masculine singular referring to Solomon across `OAV`/`OLV`/`ODV`. No gender leakage.
- **Huram’s correspondence (`ch 2`):** Elliptical opening (`2:2`) bridges smoothly into `2:3`; epistolary verbs, third-person courtly deference (`my lord`, `2:14`), and labor totals (`70,000 + 80,000 + 3,600 = 153,600` in `2:1, 16–17`) and provisions (`20,000` kors wheat/barley, `20,000` baths wine/oil) are internally consistent.
- **Architectural measurements & furnishings (`ch 3–4`):** Temple foundation (`60 × 20`), vestibule (`20 × 120`), Most Holy Place (`20 × 20`, `600` talents fine gold), gold nails (`50` shekels), cherubim wingspan (`4 × 5 = 20`), veil, twin pillars (`35` cubits + `5`-cubit capitals; Jachin south / Boaz north), bronze altar (`20 × 20 × 10`), bronze Sea (`10` dia. × `5` high × `30` circ., `12` oxen, `3,000` baths), `10` basins/lampstands/tables (`5` south / `5` north), `100` tossing/sprinkling bowls, `400` pomegranates (`2` rows on `2` latticeworks) all round-trip cleanly.
- **Items flagged blindly for Stage 2 source check:** `1:5` (`it` vs `him` on `sought`), `1:13` (`from [lit. to]`), `1:17` (ambiguous second `they` / dropped `by their hand` in `ODV`), `2:2` (`do the same for me` expansion in `OLV`), `2:5` (`and offer sacrifices` addition in `ODV`), `2:12` vs `4:16` (`my` vs `his` master-father), `2:15` (`may` modal softening in `OLV`), `3:1` (implicit subject of `appeared`), `3:15` (`bronze` in `ODV`), `3:16` (`in the style of` in `ODV`), `4:12` (`bowls and capitals` hendiadys in `ODV`), `4:14` (`wheeled bronze` in `ODV`), `4:19` (`incense` / `consecrated` in `ODV`), `4:22` (`overlaid with gold` in `ODV`).

---

## 2. Stage 2 — Quantitative, Text-Critical & Lock Verification

| Check | Target / Lock | Verified Result |
|---|---|---|
| Verse count & prose lock | `18 / 17 / 17 / 22` (`74` vv), `is_poetry: false`, `0` `\n` | **PASS** (`74/74` `false`, `0` `\n`) |
| `H3068` (`יְהוָה`) | `6 / 5 / 1 / 1` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD`, `3:1` = `1×`) | **PASS** (`6/6/6, 5/5/5, 1/1/1, 1/1/1`) |
| `H430` (`אֱלֹהִים`) / `H136` (`אֲדֹנָי`) | `7 / 5 / 1 / 2` and `0 / 0 / 0 / 0` | **PASS** |
| *Ketiv/Qere* (`2/2`) | `3:17` (`הימיני` / `הַיְמָנִי`), `4:11` (`חירם` / `חוּרָם`) | **PASS** (all 3 tiers follow *Qere*; both cited in notes) |
| False `Sp2fs` (`3/3`) | `1:7.11`, `1:12.4`, `1:12.9` (`לָךְ` → masc. sg.) | **PASS** (all rendered ms; explained in notes) |
| Swete `LXX-B` shifts & omission | `1:18` → Swete `2:1`; `2:1–16` → `2:2–17`; `2:17` → raw `Swete 2:18`; `3:12` blank (*homoioteleuton*) | **PASS** (all Greek quotes verified verbatim; `Swete 2:18` matched to `sources/LXX-Swete-1930/`) |
| Required lexical/theological locks | `3:1` Mount Moriah; `1:2` *leader*; `1:3` *wilderness*; `1:8` *steadfast love*; `2:3` & `4:19` *bread of the Presence*; `2:5` *burn incense*; `H197` *vestibule*, `H1687` *inner sanctuary*, `H1964` *main hall* | **PASS** |
| `Huram-abi` literal glosses | `2:12` `לְחוּרָם אָבִי` (`my master-father`), `4:16` `חוּרָם אָבִיו` (`his master-father`) | **PASS** |
| Qumran / DSS citations | **`0`** allowed outside `28:27–29:3` | **PASS** (`0` hits) |
| Public note & tier hygiene | Zero ASCII quotes, balanced curly quotes (chapter-level `3/3` in `ch 1`, `3/3` in `ch 2`, `0/0` in `ch 3–4`; all `exegetical_note` `‘…’` pairs balanced), zero stray `*`/`_`, zero `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, zero doubled words, zero raw OSHB morph tags/XML/internal filenames/meta-language | **PASS** |

*Note on Stage 1 flags cleared without edit:* `1:5` (`it` vs `him` validly reflects `וַיִּדְרְשֵׁהוּ` suffix ambiguity, noted in `exegetical_note`); `1:13` (`לַבָּמָה` ablative vs `מֵהַבָּמָה`, noted); `2:2` (elliptical protasis resolved cleanly in `OLV`/`ODV`, preserved in `OAV`); `3:1` (implicit 3ms subject of `נִרְאָה` preserves exact `1×` `H3068` lock); `3:15, 3:16, 4:12, 4:14, 4:19, 4:22` (`ODV` architectural/liturgical clarifications are contextual and documented in apparatus notes).

---

## 3. Surgical Edits Applied (`3` Edits)

| Ref | Tier | Before | After | Reason (Source-Verified) |
|---|---|---|---|---|
| `1:17` | `ODV` | `…and in the same way, they exported them to all the kings of the Hittites and the kings of Aram.` | `…and in the same way, these royal traders exported them to all the kings of the Hittites and the kings of Aram.` | Resolves ambiguous `they` caught in Stage 1 and restores MT `בְּיָדָם` (*by their hand / through them*, referring to `סֹחֲרֵי הַמֶּלֶךְ` in `1:16`). |
| `2:5` | `ODV` | `…except as a place to burn incense and offer sacrifices in his presence?` | `…except as a place to burn incense in his presence?` | Removes unwarranted expansion `and offer sacrifices` beyond MT `כִּי אִם־לְהַקְטִיר לְפָנָיו` (Swete `τοῦ θυμιᾷν κατέναντι αὐτοῦ`), aligning tightly with the `burn incense` lock. |
| `2:15` | `OLV` | `…from there you may carry it up to Jerusalem.”` | `…from there you will carry it up to Jerusalem.”` | Tightens modal precision for MT `וְאַתָּה תַּעֲלֶה` (Swete `καὶ σὺ ἄξεις`), conveying future division of labor rather than permission (`may`), without introducing `shall`. |

---

## 4. Final Verification

- `ch_01.json`: `audit_ot_chapter('2CH', 1, ...)` → `([], [])` | `auditor_model` stamped | `H3068` = `6/6/6`
- `ch_02.json`: `audit_ot_chapter('2CH', 2, ...)` → `([], [])` | `auditor_model` stamped | `H3068` = `5/5/5`
- `ch_03.json`: `audit_ot_chapter('2CH', 3, ...)` → `([], [])` | `auditor_model` stamped | `H3068` = `1/1/1`
- `ch_04.json`: `audit_ot_chapter('2CH', 4, ...)` → `([], [])` | `auditor_model` stamped | `H3068` = `1/1/1`

**Verdict:** `2CH 1–4` (`B1`) **PASSED** Pass 3 Two-Stage Blind Back-Translation Audit and is stamped and cleared for export.
