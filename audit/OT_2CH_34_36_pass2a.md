# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) 34–36

- **Batch:** Final batch of `2 Chronicles` & Milestone H4 (`83` prose verses, `1,410` WLC tokens)
- **Audited Files (unstamped — `auditor_model: ""` preserved for Pass 3):**
  - `json/ot/2CH/ch_34.json` (`33` vv, `613` tok)
  - `json/ot/2CH/ch_35.json` (`27` vv, `431` tok)
  - `json/ot/2CH/ch_36.json` (`23` vv, `366` tok)
- **Governance:** `CHARTER.md` v2.0, `data/ot/2CH/brief_2CH.md`, `data/ot/glossary_historical.json`, WLC `sources/morphhb/wlc/2Chr.xml`, Swete `LXX-B` (`2 Paralipomena`).
- **Result:** **PASS** — `20` surgical edits applied (`10` in ch. 34, `6` in ch. 35, `4` in ch. 36); `audit_ot_chapter` returns `([], [])` on all 3 chapters; `0` remaining defects.

---

## 1. Quantitative & Lock Verification Matrix

| Gate | Ch. 34 | Ch. 35 | Ch. 36 | Total / Status |
|---|---:|---:|---:|---|
| Verses (MT = EV = Swete) | `33` | `27` | `23` | **`83/83`** |
| WLC Tokens | `613` | `431` | `366` | **`1,410`** |
| `is_paragraph_start` vv | `7` (`1,8,22,23,24,27,29`) | `5` (`1,7,8,19,25`) | `7` (`1,5,9,11,20,22,23`) | **`19`** (verified vs data) |
| `H3068` (`YHWH` / `Yahweh` / `LORD`) | `22/22/22` (`0` LORD) | `9/9/9` (`0` LORD) | `16/16/16` (`0` LORD) | **`47/47/47` PASS** |
| `H430` (`God` / `gods`) | `11` | `5` | `10` | **`26` PASS** |
| `H136` | `0` | `0` | `0` | **`0` PASS** |
| Prose lock (`is_poetry: false`, `0` `\n`) | `33/33` | `27/27` | `23/23` | **`83/83` PASS** (incl. `36:23`) |
| *Ketiv/Qere* pairs (both cited in notes) | `5/5` | `2/2` | `1/1` | **`8/8` PASS** |
| Qumran / DSS citations | `0` | `0` | `0` | **`0` PASS** |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | `0` | **`0` PASS** |
| ASCII quotes (`'`/`"`) | `0` | `0` | `0` | **`0` PASS** |
| Balanced curly quotes (incl. multi-verse speech) | OK (`34:16–17`, `23–28`) | OK (`35:3–6`) | OK | **PASS** |
| Stray markdown italics / XML / internal meta | `0` | `0` | `0` | **`0` PASS** |
| `auditor_model` left `""` | `""` | `""` | `""` | **PASS** |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |

*(Also confirmed: `34:1`, `35:1`, `36:1` chapter-overview `H3068` and `H430` verse lists & `[2×]`/`[3×]` counts match source tokens 100%.)*

---

## 2. Complete *Ketiv/Qere* Verification (`8/8` Pairs)

| Ref | *Ketiv* (Cited in Note) | *Qere* (Main Text & Note) | Audit Note |
|---|---|---|---|
| `34:5` | `מזבחותים` | `מִזְבְּחוֹתָם` | PASS — note cleaned of `primary tiers` meta-language |
| **`34:6`** | **`בהר בתיהם`** | **`בְּחַרְבֹתֵיהֶם`** | **PASS** — full two-word WLC *Ketiv* verified against `2Chr.xml` (`<catchWord>ב/הר בתי/הם</catchWord>`), NOT JSON-truncated `בתיהם`; note cleaned of `WLC`/`primary tiers` |
| **`34:9`** | **`וישבי`** | **`וַיָּשֻׁבוּ`** | **PASS** — substantive K/Q accurately cites `וישבי` (cf. Swete `οἰκούντων ἐν Ἰερουσαλήμ`); `OLV`/`ODV` surgically tightened to intransitive *returned* |
| `34:22` | `תוקהת` | `תָּקְהַת` | PASS — note cleaned of `primary tiers` |
| `34:25` | `ויקטירו` | `וַיְקַטְּרוּ` | PASS — Yathir Qere (`n="y"` in `2Chr.xml`); plural *other gods* verified |
| `35:3` | `המבונים` | `הַמְּבִינִים` | PASS — note cleaned of `primary tiers` |
| `35:9` | `וכונניהו` | `וְכָנַנְיָהוּ` | PASS — note cleaned of `primary tiers` |
| `36:17` | `כשדיים` | `כַּשְׂדִּים` | PASS — note cleaned of `primary tiers` |

---

## 3. Morph Traps, Swete Expansions, Anomalous Forms & Cruces Verified

- **`34:4, 7` (`H2553` `חַמָּן`):** Rendered `incense-altars` / `incense altars` across all 3 tiers; note records Palmyrene/Nabataean epigraphy, older *sun-pillars* gloss, and Swete `τὰ ὑψηλὰ`.
- **`34:25` (`H430` plural):** Rendered `other gods` across all 3 tiers; note explains Yathir K/Q and `נָתַךְ` thread with `34:21`.
- **`34:26` mid-verse *samekh*:** Verified in `2Chr.xml` (`<seg type="x-samekh">ס</seg>` before `כֹּה־אָמַר`).
- **`35:4` (`וְהָכִונוּ`) & `36:14` (`לִמְעָול־מַעַל`):** Verified anomalous Leningrad Codex spellings (`n="n"` + `n="q"` in `2Chr.xml`); cleanly explained in notes without confusing them with JSON K/Q pairs; `35:15` (`לְשַׁעַר וָשָׁעַר`, `n="1"`) likewise verified.
- **`35:19` (`[1]–[4]`), `36:2` (`[1]–[3]`), `36:4` (`[1]`), `36:5` (`[1]–[4]`), `36:8`:** All Swete `LXX-B` Kings-harmonizing expansions verified verbatim against `sources/LXX-Swete-1930/` / `data/ot/2CH/ch_35..36.json` (incl. `Ἀβειτὰλ`, `Δαβλαθὰ`, `Ζεχωρὰ`, `ᾧ ἐξέχεεν Ἰωακείμ`, `καὶ οὐκ ἠθέλησεν Κύριος ἐξολεθρεῦσαι αὐτούς`, `ἐν γανοζαὴ`, `Ἰεχονίας`).
- **`35:20` Swete accent note:** Swete data CSV prints acute `ἐπί` in `ἐπί τὸν βασιλέα Ἀσσυρίων`; note retains standard grave `ἐπὶ` before non-enclitic `τὸν` (words verified verbatim).
- **`35:21` (false `Sp2fs` `וָלָךְ`):** Correctly rendered masculine (`you` / Josiah) across all 3 tiers; note explains pausal 2ms suffix without leaking raw `Sp2fs` tag.
- **`36:9` (Jehoiachin’s age):** Rendered **`eight`** across all 3 tiers (matching MT & Swete `Ὀκτὼ ἐτῶν`), with `18` (`2 Kgs 24:8`) and `3 months and 10 days` vs `3 months` clearly noted.
- **`36:17` Swete note:** Verified `καὶ οὐκ ἐφείσατο τοῦ Σεδεκίου` verbatim.
- **`36:22–23` (Cyrus Edict):** Verified 1:1 against `EZR 1:1–3` (`בְּפִי יִרְמְיָהוּ` vs `מִפִּי יִרְמְיָה`; `יְהוָה אֱלֹהָיו עִמּוֹ` vs `יְהִי אֱלֹהָיו עִמּוֹ`). All 3 tiers end on `וְיָעַל` (`and let him go-up!` / `and let him go up!`), prose (`is_poetry: false`, `0` `\n`), with Swete `36:22` (`Ἔτους πρώτου βασιλέως Περσῶν` / `κύρου`) and `36:23` (`ἔσται ὁ θεός αὐτοῦ μετ᾽ αὐτοῦ, καὶ ἀναβήτω`) verified verbatim.

---

## 4. Itemized Surgical Edits Applied (`20` Edits)

### `ch_34.json` (`10` edits)
1. **`34:1` (`exegetical_note`):** `613 WLC tokens` → `613 Hebrew words` (remove internal meta-jargon).
2. **`34:2` (`exegetical_note`):** `(יְהוָה: YHWH in OAV, Yahweh in OLV/ODV)` → `(יְהוָה)` (remove internal tier labels).
3. **`34:5` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.
4. **`34:6` (`exegetical_note`):** `full WLC Ketiv reads two words` → `full Leningrad Codex Ketiv reads two words`; `primary tiers follow Qere` → `the main text follows the Qere` (retains full `בהר בתיהם` / `בְּחַרְבֹתֵיהֶם`).
5. **`34:9` (`literary`):** `and had brought back to Jerusalem.` → `; and they returned to Jerusalem.` (fidelity to intransitive Qal `וַיָּשֻׁבוּ` rather than transitive Hiphil).
6. **`34:9` (`dynamic`):** `and had brought it back to Jerusalem.` → `before returning to Jerusalem with it.` (preserves intransitive *returned* cleanly).
7. **`34:9` (`exegetical_note`):** `Primary tiers follow the Masoretic Qere.` → `The main text follows the Masoretic Qere.`
8. **`34:10` (`analytical`):** `appointed over [the] house of YHWH` → `appointed in [the] house of YHWH` (matches preposition `בְּ` in `בְּבֵית יְהוָה`).
9. **`34:22` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`
10. **`34:25` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`

### `ch_35.json` (`6` edits)
11. **`35:1` (`exegetical_note`):** `431 WLC tokens` → `431 Hebrew words`.
12. **`35:3` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.
13. **`35:4` (`exegetical_note`):** `retained directly in WLC` → `retained directly in the Leningrad Codex`.
14. **`35:8` (`exegetical_note`):** `locked נָגִיד H5057` → `נָגִיד H5057` (remove internal `locked` meta-language).
15. **`35:9` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`
16. **`35:25` (`dynamic`):** `in the Book of Laments.` → `in the Laments.` (strictly faithful to `עַל־הַקִּינוֹת`; avoids conflation with canonical Lamentations).

### `ch_36.json` (`4` edits)
17. **`36:1` (`exegetical_note`):** `366 WLC tokens` → `366 Hebrew words`.
18. **`36:9` (`exegetical_note`):** `all primary tiers translate the Masoretic Text faithfully as ‘eight.’` → `the main translation renders the Masoretic Text faithfully as ‘eight.’`
19. **`36:14` (`literary`):** `all the chief priests and the people` → `all the leading priests and the people` (accurate rendering of `שָׂרֵי הַכֹּהֲנִים`, avoiding NT `ἀρχιερεῖς` conflation).
20. **`36:17` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`

---

## 5. Readiness
`2CH 34–36` is **clean, verified, and ready for Pass 3 (final Back-Translation & Sign-Off)** to complete **2 Chronicles and Milestone H4**.
