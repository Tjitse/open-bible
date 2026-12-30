# Wave E3 Pass 2A — Philological & Text-Critical Fidelity Audit Report: Exodus 35–40 (`EXO 35–40`)

- **Scope:** Exodus 35–40 (6 chapters, **214 verses**, **642 tier renderings** + **214 `exegetical_note` entries** — final Exodus audit batch)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/EXO/brief_28_40.md`, `data/ot/glossary_pentateuch.json` (146 locked entries)
- **Source Witnesses Verified:** Westminster Leningrad Codex / OSHB (`data/ot/EXO/ch_35.json`–`ch_40.json`), Swete Septuagint (1909–1930), `translations/ot/EXO/ch_28.json` (`28:17–20` gemstone cross-check & `28:36–42` garment cross-check), live WLC OT/Torah occurrence counts across `data/ot/`
- **Auditor Model Field:** Left empty (`""`) per protocol (to be populated after Pass 3)
- **Final Gate Status:** **`0 errors, 0 warnings`** across all 6 chapters (`export_bible.audit_ot_chapter`)

---

## 1. Machine-Verified Governance Summary

| Chapter | Verses | `H3068` (Src / Exp) | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | `is_poetry` | K/Q Pairs | `auditor_model` | Gate Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 35`** | 35 | `12 / 12` | 12 | 12 | 12 | 0 | 0 | `""` | **0 err / 0 warn** |
| **`EXO 36`** | 38 | `4 / 4` | 4 | 4 | 4 | 0 | 0 | `""` | **0 err / 0 warn** |
| **`EXO 37`** | 29 | `0 / 0` | 0 | 0 | 0 | 0 | **1** (`37:8`) | `""` | **0 err / 0 warn** |
| **`EXO 38`** | 31 | `1 / 1` | 1 | 1 | 1 | 0 | 0 | `""` | **0 err / 0 warn** |
| **`EXO 39`** | 43 | `11 / 11` | 11 | 11 | 11 | 0 | **2** (`39:4, 33`) | `""` | **0 err / 0 warn** |
| **`EXO 40`** | 38 | `14 / 14` | 14 | 14 | 14 | 0 | 0 | `""` | **0 err / 0 warn** |
| **TOTAL** | **214** | **`42 / 42`** | **42** | **42** | **42** | **0** | **3** | `""` | **0 err / 0 warn** |

### Hard Gate Results
- **Divine Names (`CHARTER.md` §5.1):** Exact 1:1 parity on all **`42× H3068`** (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`); **`0`** `LORD`, **`0`** `Jehovah`, **`0`** `YHWH` in `OLV`/`ODV`, **`0`** `Yahweh` in `OAV`. `EXO 37` verified at `0×`. `EXO 40:38` closes Exodus at the canonical **397th `H3068`**.
- **Poetry:** **`0 / 214`** verses flagged (`is_poetry: false` across all 214 verses).
- **Formatting & Clean-Room Gates:** **`0`** single square brackets `[...]` in `OLV`/`ODV`; **`0`** straight ASCII quotes (`'`/`"`) in tiers or `exegetical_note`; **100% balanced** curly double quotes (`“...”`); **`0`** stray markdown `*...*`/`_`; **`0`** `\bshall\b` in `ODV`; **`0`** contractions in `ODV`; **`0`** doubled adjacent words; **`0`** deprecated terms (`candlestick`, `breastplate`, `mercy seat`, `badger`, `tabernacle of the congregation`, `heave offering`, `alabaster`; `laver` appears strictly inside `OAV` bracketed gloss `basin [laver]` matching `30:18`).
- **Word-Ratio Gate (`0.85–4.2`):** **`0`** warnings across all 214 verses (642 tier renderings).

---

## 2. Ketiv / Qere Verification (3 / 3 Verified)

| Ref | *Ketiv* (Written) | *Qere* (Read — Base) | Tier Alignment | Swete LXX Witness Cited | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **`37:8`** | `קצוותו` | `קְצוֹתָיו` (*its two ends*) | Follows *Qere* across OAV/OLV/ODV (`at its two ends` / `at both ends`) | `LXX 38:7` (explicitly warns against `LXX 37:8`) | **PASS** |
| **`39:4`** | `קצוותו` | `קְצוֹתָיו` (*its two edges*) | Follows *Qere* across OAV/OLV/ODV (`at its two edges` / `to its two upper edges`) | `LXX 36:11` (explicitly warns against `LXX 39:4`) | **PASS** |
| **`39:33`** | `בריחו` | `בְּרִיחָיו` (*its crossbars*) | Follows *Qere* plural across OAV/OLV/ODV (`its crossbars`) | `LXX 39:14` (`τοὺς μοχλοὺς αὐτῆς`) | **PASS** |

---

## 3. Swete LXX Rearrangement, Cruces & Greek Quote Audit

- **Automated Multi-Word Greek Quote Audit:** **79 / 79** multi-word Greek quotations inside `exegetical_note` verified against actual `data/ot/EXO/ch_35.json`–`ch_40.json` `lxx_text` entries (**`0` mismatches**).
- **Mandatory Structural Cruces Verified:**
  - **`35:8–19`:** Compression/reordering and omissions of oil/incense (`35:8`), incense altar (`35:15a`), bronze basin (`35:16b`), and tent pegs (`35:18`) accurately mapped (`LXX 35:8` = `MT 35:9`, re-syncing at `35:20`).
  - **`36:8–38` ↔ `LXX 36:8–38` (= `MT 39:1–30a`):** Priestly garments relocation documented; `36:10–34` ~25-verse omission documented; `36:35–38` mapped to `LXX 37:3–6` (including `LXX 37:5` cherubim on outer entrance screen!).
  - **`37:1–24` ↔ `LXX 38:1–17`, `37:25–28` Incense Altar Omitted, `37:29` ↔ `LXX 38:25`:** All offsets verified; total omission of Golden Incense Altar fabrication in `LXX 36–39` accurately documented.
  - **`38:1–7` ↔ `LXX 38:22–24`:** Korah’s bronze censers anachronism (`ἐκ τῶν πυρείων τῶν χαλκῶν ... μετὰ τῆς Κόρε συναγωγῆς`, premature harmonization to Num 16:38–39 [MT 17:3–4]) verified verbatim at `LXX 38:22`.
  - **`38:8` ↔ `LXX 38:26–27`:** Fasting women (`τῶν νηστευσασῶν αἳ ἐνήστευσαν`) and relocated basin-washing clause verified verbatim.
  - **`38:24/29` Numeric Variants:** Gold `MT 29t 730s` vs. `LXX 39:1` **`29t 720s`**; Silver both `100t 1,775s` (arithmetic proof `603,550 × 0.5 = 301,775s = 100t + 1,775s` verified exact); Bronze `MT 70t 2,400s` vs. `LXX 39:7` **`70t 1,500s`**. *Minor range refinement applied at `38:1` & `38:24`: tightened `LXX 39:1–11` → `LXX 39:1–10` (since `LXX 39:11` is the obedience clause and `39:12–13` are leftover-material notes).*
  - **Additional Verified LXX Errors:** `38:11` (`LXX 37:9` duplicate south clause), `38:15` (`LXX 37:13` `150` cubits instead of `15`), `38:27` (`LXX 39:4` `κεφαλίδων` + duplicate `100`), `38:28` (`LXX 39:6` `κατεχρύσωσεν` overlaid with gold instead of silver), `39:24` (`LXX 36:32` adds `βύσσου κεκλωσμένης`), `39:28` (`LXX 36:36` reverses caps/turban), `40:15` (`LXX 40:13` `ἀλείψεις`), `40:18` (`LXX 40:16` omits `קְרָשָׁיו`), `40:20` (`LXX 40:18` omits atonement cover).
  - **`40:7, 11, 30–32` Bronze Basin Omissions:** Accurately documented across `40:7, 11, 30–32` with `4Q17` (`40:7–27`) confirming MT.
  - **`40:34–38` Cloud Climax ↔ `LXX 40:28–32`:** Fully preserved and documented verbatim, including `LXX 40:29` **`ἐπεσκίαζεν ἐπ᾽ αὐτὴν ἡ νεφέλη`** (*overshadowed*, Luke 1:35 / Transfiguration bridge) and `σκηνή` + `δόξα` / `שָׁכַן` + `מִשְׁכָּן` + `כָּבוֹד` (`John 1:14` bridge).

---

## 4. 12 Gemstones (`28:17–20` vs. `39:10–13`), Sanctuary Locks, OSHB Traps & Qumran Bounds

- **12 Gemstones (`39:10–13` vs. `28:17–20`):** **12 / 12 identical** across all three tiers (`OAV` / `OLV` / `ODV`):
  - Row 1: `carnelian [sardius]`, `chrysolite [topaz]`, `emerald [beryl]`
  - Row 2: `turquoise [carbuncle]`, `lapis lazuli [sapphire]`, `quartz [hard-gem]`
  - Row 3: `jacinth [ligure]`, `agate`, `amethyst`
  - Row 4: `beryl [chrysolite]`, `onyx`, `jasper` (`OAV` faithfully mirrors MT `39:13` omitting `וְ` before `שֹׁהַם`, vs. `28:20` `וְשֹׁהַם`).
- **Sanctuary Vocabulary Harmonization (`EXO 25–31` ↔ `35–40`):** Verified identical locks across `תַּחַשׁ` (`H8476`, `tahash-skins [fine-leather]` / `fine leather`), `בִּגְדֵי הַשְּׂרָד` (`H8278`, `finely-woven garments`), `כַּפֹּרֶת` (`H3727`, `atonement cover`), `פָּרֹכֶת` (`H6532`, `curtain [inner-veil]`), `מָסָךְ` (`H4539`, `screen`), `מִצְנֶפֶת` (`H4701`, `turban`), `מִגְבָּעוֹת` (`H4021`, `caps`), `צִיץ` (`H6731`, `shining-plate [rosette]` / `plate` / `medallion`), `כִּיּוֹר` (`H3595`, `basin [laver]` / `basin`), `כֵּן` (`H3653`, `stand`), `מְנוֹרָה` (`H4501`, `lampstand`), `אֹהֶל מוֹעֵד` (`tent of meeting`), `תְּרוּמָה` (`H8641`, `contribution`), `תְּנוּפָה` (`H8573`, `wave offering` / `elevation offering`).
- **OSHB Gloss & Mis-Tag Traps:** Verified properly overridden everywhere:
  - `H8336` `שֵׁשׁ` (*fine linen*, never *alabaster* / cardinal *six*)
  - `H905b` `בַּדִּים` (*carrying poles*, never *separation/alone*; true `H905a` `לְבָד` preserved at `36:16`)
  - `H352a` `אַיִל` (*ram[s]*, never *leader/chief*)
  - `H6341b` `פַּחֵי` (`39:3`, *thin hammered plates / gold leaf*, never *bird-trap*)
  - `H4480` 3ms `מִמֶּנּוּ` mis-tagged `HR/Sp1cp` (`37:25#14`, `38:2#6`, `39:5#5`, `40:31#2`) — **4 / 4** translated as 3ms (*of one piece with it* / *from it*)!
- **Qumran Scroll Bounds (Strict Anti-Lacuna Audit):** **`0`** out-of-bounds positive citations. Verified exact extant boundaries enforced at `36:1`, `36:9–10` (`4Q21`), `36:34–37` (`4Q11`), `36:3–4?/33–34?` (`2Q3`), `37:16` (`4Q22` breaks off — `37:17–40:38` explicitly flagged non-extant!), `38:18–22` (`4Q17`), `39:3–24` (`4Q17`), `40:7–27` (`4Q17`), `40:15–16` (`4Q11`). Mentions of excluded scrolls (`4Q13`, `4Q14`, etc.) strictly occur in explicit non-extance disclaimers.
- **Live WLC Strong’s / Phrase Count Spot-Audit:** Verified `H8278` (4× OT/Torah), `H4299` (hapax, 1× OT), `H2901` (2× OT), `H2799` (4× OT), `H3558` (2× OT), `H3749` (2× OT), `H7947` (2× OT), `H4742` (2× OT), `H1235` (2× OT), `H7405` (2× OT), `H2118` (2× OT), `H8473` (2× OT), `H1383` (2× OT), `H8333` (7× OT, 3× Torah), `H8331` (hapax, 1× OT), `H6901` Hiphil (2× OT), `H6341` Torah (2×), `H4385` (9× OT, 4× Torah), `H4759` (11× OT, 3× Torah; concrete *mirror* only at `38:8`), `H5071` (26× OT, 13× Torah; first at `35:29`), `H4340` (9× OT, 6× Torah), `H6472` (7× OT/Torah), `פָּרֹכֶת הַמָּסָךְ` (4× OT/Torah), `מִשְׁכַּן הָעֵדֻת/וּת` (5× OT/Torah).

---

## 5. Itemized Surgical Edits Applied (`7` Apparatus Edits, `0` Main-Text Edits)

Zero unrequested prose rewrites were made; all **642 main-text tier lines** passed philological, lexical, K/Q, Divine Name, gemstone, sanctuary-lock, and clean-room originality checks cleanly. Seven genuine apparatus precision fixes were applied directly to `exegetical_note` fields:

| # | File | Verse | Field | Defect Found (Live WLC / Swete LXX) | Surgical Edit Applied |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `ch_35.json` | **`35:12`** | `exegetical_note` | Ambiguous phrase count: `occurring 3× in Exod 35:12; 39:34; 40:21 and Num 4:5` (4 refs listed, live WLC = **4× total**). | → `occurring 3× in Exodus (35:12; 39:34; 40:21) plus Num 4:5 (4× total in the OT)` |
| 2 | `ch_35.json` | **`35:18`** | `exegetical_note` | Missing live OT/Torah counts and Prophets/Writings refs for `מֵיתָר` (`H4340`). | → Added `9× OT, 6× Torah;` and `; Isa 54:2; Jer 10:20; Ps 21:13` |
| 3 | `ch_38.json` | **`38:1`** | `exegetical_note` | Swete LXX range `MT 38:24–31 ↔ LXX 39:1–11` over-extended by 1 verse (`LXX 39:11` is the obedience refrain). | → `MT 38:24–31 ↔ LXX 39:1–10 (followed by obedience refrain 39:11 and leftover-material notes 39:12–13)!` |
| 4 | `ch_38.json` | **`38:21`** | `exegetical_note` | Incomplete occurrence note for `מִשְׁכַּן הָעֵדֻת` (omitted `Num 1:53` bis defective + plene; live WLC = **5× OT/Torah**). | → `first occurrence in Scripture; 5× OT/Torah: here and Num 1:50, 53 bis [defective and plene], 10:11` |
| 5 | `ch_38.json` | **`38:24`** | `exegetical_note` | Swete LXX metal inventory range cited `LXX 39:1–11` instead of `LXX 39:1–10`. | → `LXX 39:1–10 (followed by 39:11–13 obedience and leftover-material notes)` |
| 6 | `ch_39.json` | **`39:1`** | `exegetical_note` | Grouped `vv. 32, 42, 43` without noting exact Hebrew wording shifts (`vv. 32, 42` use `כְּכֹל אֲשֶׁר`; `v. 43` omits `אֶת־מֹשֶׁה`). | → `and ten times across the chapter (vv. 32, 42 shifting to כְּכֹל אֲשֶׁר ‘according to all that,’ and v. 43 omitting אֶת־מֹשֶׁה).` |
| 7 | `ch_39.json` | **`39:25`** | `exegetical_note` | Missing live WLC count for `פַּעֲמֹן` (`H6472`, **7× OT/Torah**). | → `פַעֲמֹנֵי H6472, 7× OT/Torah: Exod 28:33, 34 bis; 39:25 bis, 26 bis` |

**Edit Count by Chapter / Field:** `ch_35.json`: 2 (`exegetical_note`) · `ch_36.json`: 0 · `ch_37.json`: 0 · `ch_38.json`: 3 (`exegetical_note`) · `ch_39.json`: 2 (`exegetical_note`) · `ch_40.json`: 0 · **Total: 7 surgical edits.**

---

## 6. Post-Edit Gate Confirmation

Re-ran `export_bible.audit_ot_chapter` across `EXO 35–40` after all edits:
- `EXO 35`: 35 vv, `auditor_model=''`, **0 errors, 0 warnings**
- `EXO 36`: 38 vv, `auditor_model=''`, **0 errors, 0 warnings**
- `EXO 37`: 29 vv, `auditor_model=''`, **0 errors, 0 warnings**
- `EXO 38`: 31 vv, `auditor_model=''`, **0 errors, 0 warnings**
- `EXO 39`: 43 vv, `auditor_model=''`, **0 errors, 0 warnings**
- `EXO 40`: 38 vv, `auditor_model=''`, **0 errors, 0 warnings**
- **Combined:** **214 / 214 verses PASS — `0 errors, 0 warnings`.** Ready for Pass 2B / Pass 3.
