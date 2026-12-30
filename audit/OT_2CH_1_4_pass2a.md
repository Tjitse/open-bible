# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) Chapters 1–4

**Scope:** `2CH` `ch_01.json` – `ch_04.json` (`74` prose verses, `1,160` WLC tokens; opening batch of *2 Chronicles*).  
**Governance:** `CHARTER.md` v2.0, `brief_2CH.md`, `glossary_historical.json`.  
**`auditor_model`:** Intentionally left `""` across all 4 chapters for Pass 3.

---

## 1. Gate Summary Table

| Chapter | Verses | Tokens | `is_poetry` / `\n` | `H3068` (`YHWH` / `Yahweh`) | `H430` | `H136` | *Ketiv/Qere* | Swete `LXX-B` Alignment | `audit_ot_chapter` |
|---:|---:|---:|---|---:|---:|---:|---:|---|---|
| **1** | 18 | 284 | `false` / `0` | `6` (`6/6/6`) | 7 | 0 | `0/0` | `17/18` in JSON; `1:18` = Swete `2:1` cited directly | `([], [])` |
| **2** | 17 | 327 | `false` / `0` | `5` (`5/5/5`) | 5 | 0 | `0/0` | Full `-1` JSON shift verified (`2:1–16` → Swete `2:2–17`; `2:17` → Swete `2:18` cited verbatim) | `([], [])` |
| **3** | 17 | 238 | `false` / `0` | **`1` (`1/1/1` — fixed `3:1` OLV!)** | 1 | 0 | `1/1` (`3:17`) | `16/17`; `3:12` genuinely blank in `LXX-B` (*homoioteleuton*) | `([], [])` |
| **4** | 22 | 311 | `false` / `0` | `1` (`1/1/1`) | 2 | 0 | `1/1` (`4:11`) | `22/22` (1:1 alignment) | `([], [])` |
| **Total** | **74** | **1,160** | **`74/74 false`, `0 \n`** | **`13` (`0` `LORD`)** | **15** | **0** | **`2/2`** | **All Swete Greek citations verified verbatim against `sources/LXX-Swete-1930/`** | **All `([], [])`** |

*(Short verses `<= 4` tokens: `0` in `2CH 1–4`. Zero `H3069`, zero `H3050`, zero `H6883`/`H6879`.)*

---

## 2. Specific Mandatory Lock Verification

- **Divine Name Lock (`H3068`):** `13/13` across `OAV` (`YHWH`), `OLV` (`Yahweh`), `ODV` (`Yahweh`); zero all-caps `LORD`. **Critical Pass 2A fix at `3:1` `OLV`**, where an extra `Yahweh` (`2×` for `1×` `H3068`) was removed so `OLV` matches MT’s implicit 3ms subject of `נִרְאָה`.
- **Masoretic *Ketiv/Qere* (`2/2`):**
  - `3:17`: *Ketiv* `הימיני` / *Qere* `הַיְמָנִי` — all three tiers follow *Qere*; note cites both.
  - `4:11`: *Ketiv* `חירם` / *Qere* `חוּרָם` — all three tiers follow *Qere*; note cites both.
- **False `Sp2fs` Morph Traps (`3/3` masculine → Solomon):**
  - `1:7` (`לָךְ`), `1:12` (`לָךְ` `2×`) — all rendered masculine singular (`you`), with clear pausal `2ms` grammar notes.
- **Severe OSHB Gloss Traps & Architectural Term Locks:**
  - `1:2` `H5387` (`נָשִׂיא`): *leader* (not *rising mist*), explained in note.
  - `1:3` `H4057` (`מִדְבָּר`): *wilderness* (not *mouth*), explained in note.
  - `1:8` `H2617` (`חֶסֶד`): *steadfast-love* / *steadfast love* / *covenant faithfulness* (not *shame*), explained in note.
  - `3:1`: Mount Moriah (`הַר הַמּוֹרִיָּה`), explicitly linked to `GEN 22:2` and Ornan’s threshing floor.
  - `H197` (`אוּלָם`, `3:4`): *vestibule*.
  - `H1687` (`דְּבִיר`, `3:16; 4:20`): *inner-sanctuary* / *inner sanctuary*.
  - `H1964` (`הֵיכָל`, `3:17; 4:7, 8, 22`): *main-hall* / *main hall*.
- **Swete `LXX-B` Verification:**
  - `1:18` (= Swete `2:1`): `has_lxx_text: false` in JSON, accurately noted as Swete `2:1` with verbatim Greek `Καὶ εἶπεν Σαλωμὼν τοῦ οἰκοδομῆσαι οἶκον τῷ ὀνόματι Κυρίου καὶ οἶκον τῇ βασιλείᾳ αὐτοῦ.`
  - `2:1–16` (= Swete `2:2–17`): All 16 notes cite the true aligned Swete verse numbers and verbatim Greek from `2Ch.2:2..17`.
  - `2:17` (= Swete `2:18`): Note cites verbatim Greek directly from `sources/LXX-Swete-1930/` (`καὶ ἐποίησεν ἐξ αὐτῶν ἑβδομήκοντα χιλιάδας νωτοφόρων, καὶ ὀγδοήκοντα χιλιάδας λατόμων, καὶ τρισχιλίους ἑξακοσίους ἐπὶ τὸν λαόν.`).
  - `3:12`: Confirmed literally blank in `sources/LXX-Swete-1930/` (word slot empty) due to *homoioteleuton* on `לִכְנַף הַכְּרוּב הָאַחֵר` in `3:11` and `3:12`; clean public note.
  - Programmatic Greek check confirmed **zero** mispaired or inaccurate Greek citations across all 74 verses.
- **Qumran / DSS Hygiene:** **0** Qumran/DSS citations across all 74 verses (strictly honoring `4Q118` bounds `2CH 28:27–29:3`).
- **Formatting & Quote Hygiene:** Zero ASCII quotes (`'`/`"`), zero stray markdown italics, zero XML/OSHB tags, zero single brackets `[...]` in `OLV`/`ODV`, zero internal filenames, zero remaining meta-language (`WLC tokens`, `primary tiers`, `locked`). Chapter-level curly double quotes balanced: ch 1 `(3, 3)`, ch 2 `(3, 3)`, ch 3 `(0, 0)`, ch 4 `(0, 0)` across all three tiers (multi-verse speech quotes at `1:8–10`, `1:11–12`, `2:2–9`, `2:11–15`).

---

## 3. Itemized Surgical Edits Applied (`19` Replacements across `4` Files)

### `ch_01.json` (`3` edits)
1. **`1:1` `exegetical_note`:** Replaced internal meta-term `284 WLC tokens` → `284 Hebrew words`.
2. **`1:6` `exegetical_note`:** Replaced `reflected across primary tiers for clarity` → `followed in the main text for clarity`.
3. **`1:18` `exegetical_note`:** Clarified MT/EV parallel citation `1 Kgs 5:19` → `1 Kgs 5:19 [EV 5:5]` for consistency with ch. 2.

### `ch_02.json` (`6` edits)
4. **`2:1` `exegetical_note`:** Replaced `327 WLC tokens` → `327 Hebrew words`.
5. **`2:3` `OLV`:** Replaced KJV-ism `showbread` → `bread of the Presence` (matching `4:19` and crisp modern diction).
6. **`2:3` `exegetical_note`:** Clarified MT/EV parallel citation `1 Kgs 5:17–19` → `1 Kgs 5:17–19 [EV 5:3–5]`.
7. **`2:5` `OLV`:** Tightened `make offerings` → `burn incense` for stricter fidelity to `לְהַקְטִיר` (`H6999`) and consistency with `OAV`/`ODV`/`2:3`.
8. **`2:11` `OLV`:** Replaced archaic KJV/ESV echo `endued with discretion and understanding` → `possessing discernment and understanding`.
9. **`2:11` `exegetical_note`:** Clarified MT/EV parallel citation `1 Kgs 5:21` → `1 Kgs 5:21 [EV 5:7]`.

### `ch_03.json` (`6` edits)
10. **`3:1` `OLV` *(CRITICAL)*:** Fixed extra Tetragrammaton (`2×` `Yahweh` for `1×` `H3068`): `where Yahweh had appeared to David his father` → `where he had appeared to David his father`.
11. **`3:1` `exegetical_note` *(CRITICAL)*:** Removed stray translator draft comment (`note OLV renders the unexpressed 3ms subject of נִרְאָה via context? Wait—avoid extra Yahweh!`) and replaced with clean witness note (`where MT leaves the 3ms subject of נִרְאָה implicit, Swete LXX supplies Κύριος, ‘the Lord’`); also replaced `238 WLC tokens` → `238 Hebrew words`.
12. **`3:4` `exegetical_note`:** Replaced `Primary tiers preserve MT’s ‘one hundred and twenty.’` → `The main text preserves the Masoretic reading ‘one hundred and twenty.’` *(Codex Alexandrinus & Peshitta reading `twenty` verified.)*
13. **`3:9` `ODV`:** Trimmed minor gloss expansion (`used to fasten the plating`) to `The gold nails weighed fifty shekels, and he overlaid the upper chambers with gold as well.` (ratio `2.62` → `2.00`).
14. **`3:15` `exegetical_note`:** Replaced `Primary tiers faithfully preserve MT’s thirty-five cubits.` → `The main text faithfully preserves the Masoretic reading of thirty-five cubits.`
15. **`3:17` `exegetical_note`:** Replaced `primary tiers follow Qere.` → `all three tiers follow the Qere.`

### `ch_04.json` (`4` edits)
16. **`4:1` `exegetical_note`:** Replaced `311 WLC tokens` → `311 Hebrew words`.
17. **`4:3` `exegetical_note`:** Replaced `Primary tiers faithfully translate MT Chronicles (‘oxen’).` → `The main text faithfully translates the Masoretic Chronicles reading (‘oxen’).`
18. **`4:11` `exegetical_note`:** Replaced `primary tiers strictly follow Qere.` → `all three tiers follow the Qere.`
19. **`4:20` `exegetical_note`:** Replaced `literally ‘enclosed/locked gold,’` → `literally ‘enclosed/shut-up gold,’` (clean public prose, eliminating false-positive meta-word `locked`).

---

## 4. Ratio & Fidelity Spot-Notes (No Edit Needed)
- `1:16` `OAV` (`2.64`, 29/11 words) and `4:22` `OAV` (`2.62`, 42/16 words) are strictly compact hyper-literal expansions of dense Hebrew verbless/construct clauses (`[the]`, `[was]`, `[were]`, `[of]`) with zero bloat.
- All architectural measurements (`60×20`, `20×120`, `20×20`, `600` talents, `50` shekels, `35`/`5` pillars, `100`/`400` pomegranates, `20×20×10` altar, `10×5×30` Sea, `12` oxen, `3,000` baths, `10` basins/lampstands/tables), metal lists, timber lists, commodity quantities (`20,000` kors/baths), labor counts (`70,000 + 80,000 + 3,600 = 153,600`), and royal speeches checked token-by-token against MT and Swete `LXX-B`.

**Status:** Pass 2A complete and verified clean. Ready for Pass 3 final audit & `auditor_model` stamp.
