# Pass 2A: Fidelity & Lexical Audit — 2 Kings (`2KI`) Chapters 9–12

- **Scope:** `2KI 9:1–12:22` (`115` prose verses, `1,952` WLC tokens)
- **Sources Checked:** WLC Hebrew & morphology (`data/ot/2KI/ch_09..12.json`), Swete LXX (`B`, `sources/LXX-Swete-1930/` including direct lookup of `2Ki.11:21`), `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`, and `1KI 14:10; 16:11; 21:21` parallel formulas.
- **Status:** **19 surgical, source-verified edits applied** across `ch_09..12.json`. All hard locks verified; `auditor_model` left `""` for Pass 3 stamping.

## 1. Hard-Lock Verification Matrix

| Lock / Metric | Required | Observed | Status |
|---|---|---|---|
| Prose lock (`is_poetry: false`, `0` `\n`) | `115/115` vv | `ch 9`: 37, `ch 10`: 36, `ch 11`: 20, `ch 12`: 22 (`0` `\n`) | PASS |
| `H3068` (`YHWH` in OAV / `Yahweh` in OLV, ODV) | `44` (`10 / 9 / 11 / 14`) | Exact per-verse match: ch 9 `10` (vv. 3, 6 [2×], 7, 12, 25, 26 [3×], 36); ch 10 `9` (vv. 10 [3×], 16, 17, 23, 30, 31, 32); ch 11 `11` (vv. 3, 4 [2×], 7, 10, 13, 15, 17 [2×], 18, 19); ch 12 `14` (vv. 3, 5 [2×], 10 [2×], 11, 12 [2×], 13, 14 [2×], 15, 17, 19) | PASS |
| All-caps `LORD` / `H3069` / `H136` | `0 / 0 / 0` | `0 / 0 / 0` across all 4 chapters | PASS |
| `H430` (`אֱלֹהִים`) | `2` (`1 / 1 / 0 / 0`) | `9:6`, `10:31` | PASS |
| Masoretic *Ketiv/Qere* | `15` vv / `16` pairs | ch 9: `4/4` (`9:15, 25, 33, 37`); ch 10: `1/1` (`10:27` `למחראות`/`לְמוֹצָאוֹת`); ch 11: `8/8` (`11:1, 2, 4, 9, 10, 15, 18, 20`); ch 12: `2/3` (`12:10`, `12:12` double). All primary tiers follow *Qere*; all notes cite BOTH *Ketiv* and *Qere*. | PASS |
| `ch_12` `-1` Swete LXX shift | `MT 12:1` = `11:21`; `MT 12:2–22` = `12:1–21` | **22/22 verified** against shifted Swete Greek (`11:21` verified directly from Swete CSV: `Υἱὸς ἐτῶν ἐπτὰ Ἰωὰς ἐν τῷ βασιλεύειν`). Zero mispaired entries; zero internal jargon (`offset`, `JSON`, `has_lxx_text`, `brief_*.md`). | PASS |
| OSHB gloss traps | Override all | `9:25; 10:25 (2×)` `H7991` `שָׁלִישׁ` = *royal officer/adjutant* (`0` *sistrum*); `10:32` `H2490` `הֵחֵל` = *began* (`0` *profaned*); `11:4, 19` `H3746` `הַכָּרִי` = *Carites*; `11:12` `H5715` `הָעֵדוּת` = *testimony*; `12:4` `H1116` = *high places*; `12:10` vs `12:14` `H5592` = *threshold* vs *basins*. | PASS |
| Strict `6Q4` (`6QpapKgs`) DSS bounds | `9:1–2; 10:19–21` only | Cited only at `9:1–2` and `10:19–21` (with `10:20` lacunose caution); zero DSS citations in `ch 11–12`; zero `4Q54`/`5Q2`/`1QIsaᵃ`. | PASS |
| `2KI 9:8` harmonization | Match `1KI 14:10; 21:21` | Verbatim harmonized in OAV (`one urinating against a wall, both bond and free [restrained and released] in Israel`), OLV (`every male, both bond and free in Israel`), and ODV (`every male belonging to Ahab in Israel, whether slave or free`). | PASS |
| Typography & note hygiene | Clean | `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in OLV/ODV, `0` doubled adjacent words, `0` internal filenames or raw morph tags, balanced cross-verse curly quotes (`d_depth=0, s_depth=0` on all 12 streams; `9:37` validly nests 3 levels). | PASS |
| `auditor_model` | `""` | `""` across all 4 chapters | PASS |

## 2. Itemized Surgical Edits (`19` total)

### `ch_09.json` (`4` edits)
1. **`9:11` (`ODV`):** Restored dropped `אֲדֹנָיו`: `his fellow officers` → `his master’s officers`.
2. **`9:27` (`exegetical_note`):** Clarified that Swete LXX `καὶ ἐπάταξεν αὐτὸν` is **singular** (`and he struck him`).
3. **`9:28` (`exegetical_note`):** Added Swete LXX omission of `with his fathers` (`ἐν τῷ τάφῳ αὐτοῦ ἐν πόλει Δαυείδ`).
4. **`9:33` (`OLV`):** Aligned verb number strictly with MT 3ms `וַיִּרְמְסֶנָּה` (previously followed LXX plural `συνεπάτησαν`): `and they trampled her underfoot.` → `and he trampled her underfoot.`

### `ch_10.json` (`7` edits)
1. **`10:1` (`exegetical_note`):** Noted Swete singular `βιβλίον` (`a letter`) vs MT plural `סְפָרִים`, and MT literal `הָאֹמְנִים אַחְאָב` (`the guardians of Ahab`, with `sons` implied).
2. **`10:5` (`exegetical_note`):** Fixed reversed Greek word order citation: `(οἱ ἐπὶ τοῦ οἴκου ... ἀπέστειλαν)` → `(ἀπέστειλαν οἱ ἐπὶ τοῦ οἴκου καὶ οἱ ἐπὶ τῆς πόλεως)`.
3. **`10:8` (`exegetical_note`):** Added Swete LXX 1cs shift `Ἤνεγκα` (`I have brought`) vs MT 3cp `הֵבִיאוּ`.
4. **`10:12` (`OAV`):** Fixed lexical mismatch on `וַיָּבֹא` (`H935` `בּוֹא`): `departed` → `came` (`arose and came and went`).
5. **`10:14` (`exegetical_note`):** Noted Swete LXX also omits `וַיִּתְפְּשׂוּם חַיִּים` (`so they seized them alive`), alongside `בּוֹר` (`cistern`).
6. **`10:16` (`OLV`):** Aligned verb number strictly with MT 3mp `וַיַּרְכִּבוּ` (previously followed LXX singular `ἐπεκάθισεν`): `So he had him ride` → `So they had him ride`.
7. **`10:27` (`exegetical_note`):** Noted Swete LXX pluralizes `τὰς στήλας` and condenses the demolition of the house into singular `καὶ ἐπάταξεν αὐτὸν`.

### `ch_11.json` (`5` edits)
1. **`11:4` (`exegetical_note`):** Noted Swete LXX adds `Κυρίου` (`a covenant of the Lord`) and omits `in the house of Yahweh` after `ὥρκωσεν`.
2. **`11:8` (`exegetical_note`):** Noted Swete LXX shifts MT 2mp imperative `וִהְיוּ` (`and be`) to 3ms indicative `καὶ ἐγένετο` (`and he was`).
3. **`11:9` (`exegetical_note`):** Corrected Hebrew typo `הכחן` → `החכם` (`wise`) in note on `ὁ συνετός`, and added Swete's extra `καί` before `τοὺς εἰσπορευομένους`.
4. **`11:12` (`exegetical_note`):** Noted Swete LXX shifts all four 3mp plural coronation verbs to 3ms singular (`ἐβασίλευσεν … ἔχρισεν … ἐκράτησεν τῇ χειρὶ καὶ εἶπεν`).
5. **`11:15` (`exegetical_note`):** Added Swete LXX variant `αὐτοὺς ἔσωθεν τὸν ἀσηρώθ`.

### `ch_12.json` (`3` edits)
1. **`12:11` (`exegetical_note`, Swete `12:10`):** Noted Swete singular `ὡς εἶδεν` (`when he saw`) vs MT plural `כִּרְאוֹתָם`.
2. **`12:12` (`exegetical_note`, Swete `12:11`):** Noted Swete singular `ἔδωκεν` and `τὸ ἑτοιμασθὲν` (`prepared`) for MT `הַמְתֻכָּן` (`weighed out`).
3. **`12:14` (`exegetical_note`, Swete `12:13`):** Noted Swete also renders `מְזַמְּרוֹת` (`snuffers`) as `ἧλοι` (`nails`).

## 3. Mandatory Verification Output

```text
9 ([], []) auditor_model= ''
10 ([], []) auditor_model= ''
11 ([], []) auditor_model= ''
12 ([], []) auditor_model= ''
```
