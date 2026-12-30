# Pass 2A Exegetical Fidelity & Apparatus Audit — Nehemiah (`NEH`) 11–13

> **Batch:** Final batch of Nehemiah (`ch 11–13`, `114` prose verses, `1,322` WLC tokens)
> **Status:** **PASS — 0 failures** (`export_bible.audit_ot_chapter` returns `([], [])` on all 3 chapters; `auditor_model` left `""` for Pass 3)
> **Charter:** `CHARTER.md` v2.0

---

## 1. Automated & Lock Verification Summary

| Check | `ch 11` | `ch 12` | `ch 13` | Total / Status |
|---|---:|---:|---:|---|
| Verses (MT) | `36` | `47` | `31` | **`114` (PASS)** |
| WLC Tokens | `378` | `471` | `473` | **`1,322` (PASS)** |
| `audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | `""` | **Unstamped for Pass 3** |
| `H3068` / `H136` / `YHWH` / `Yahweh` / `LORD` | `0 / 0 / 0 / 0 / 0` | `0 / 0 / 0 / 0 / 0` | `0 / 0 / 0 / 0 / 0` | **PASS (`0`)** |
| `H430` (`אֱלֹהִים`) | `3` (vv. 11, 16, 22) | `6` (vv. 24, 36, 40, 43, 45, 46) | `16` (vv. 1, 2, 4, 7, 9, 11, 14 [2×], 18, 22, 25, 26 [2×], 27, 29, 31) | **`25` (PASS)** |
| `is_poetry: false` / `\n` | `36/36`, `0` | `47/47`, `0` | `31/31`, `0` | **`114/114`, `0` `\n` (PASS)** |
| Masoretic *Ketiv/Qere* (vv / pairs) | `1 / 1` | `4 / 4` | `1 / 2` (double Yathir) | **`6` vv / `7` pairs (PASS)** |
| Swete `LXX-B` blanks (`2 Esdras 21–23`) | `9` | `14` | `0` | **`23/23` (PASS)** |
| Short vv (`<=4` tok) in `[0.85, 4.20]` | `7` (`1.00–3.67`) | `15` (`1.00–1.75`) | `0` | **`22/22` (PASS)** |
| Greek spans vs Swete `lxx_text` | `0` letter errors | `0` letter errors | `0` letter errors | **PASS** *(accent-only citation acutes)* |
| Qumran / DSS / forgery citations | `0` | `0` | `0` | **PASS (`0`)** |
| Public note meta-language leaks | `0` *(after fixes)* | `0` *(after fixes)* | `0` *(after fixes)* | **PASS (`0`)** |
| ASCII quotes / single `[...]` in OLV/ODV | `0 / 0` | `0 / 0` | `0 / 0` | **PASS (`0`)** |

*Note on `13:17–18` and `13:25–27` curly quotes:* Both use standard English multi-verse direct-quotation punctuation (opening `“` at speech onset, closing `”` at speech conclusion), matching the approved convention throughout `NEH 1–10` (`1:5–11`, `2:7–8`, `4:13–14`, `5:4–5`, `6:6–7`, `9:5–37`). Single curly quotes are 100% balanced across all `114` verses and notes.

---

## 2. Specific Mandatory Audit Items Verified

- **Masoretic *Ketiv/Qere* (`6/6` vv / `7` pairs — all primary tiers follow *Qere*, notes cite both):**
  - `11:17` (`ידיתון` / `יְדוּתוּן` — *Jeduthun*)
  - `12:9` (`וענו` / `וְעֻנִּי` — *Unni*; `LXX-B` blank; `εἰς τὰς ἐφημερίας` verified at end of Swete `12:8`)
  - `12:14` (`למלוכי` / `לִמְלִיכוּ` — *Melicu*)
  - `12:16` (`לעדיא` / `לְעִדּוֹא` — *Iddo*; `LXX-B` blank)
  - `12:46` (`ראש` / `רָאשֵׁי` — *chiefs/directors*)
  - `13:23` (double Yathir K/Q): `אשדודיות` / `אַשְׁדֳּדִיּוֹת` (*Ashdodite*) and `עמוניות` / `עַמֳּנִיּוֹת` (*Ammonite*)
  - Confirmed `Neh.xml` `12:39` `n="k"` is an L-vs-BHS consonantal note, not a *Ketiv/Qere*.
- **Swete `LXX-B` blanks (`23/23` explicitly noted):**
  - `ch 11` (`9`): `11:16, 20, 21, 28, 29, 32, 33, 34, 35`.
  - `ch 12` (`14`): `12:4, 5, 6, 9, 15, 16, 17, 18, 19, 20, 21, 38, 40, 41`.
  - `ch 13` (`0`): `31/31` aligned.
- **Lexical traps & theological refrains:**
  - `12:27` `H5035` `נְבָלִים` = *harps* across all three tiers (zero *skin-bottle/jar*; `נֶבֶל II` vs `I` explained in note).
  - `12:37` `H5869` `שַׁעַר הָעַיִן` = *Gate of the Spring [Fountain Gate]* / *Fountain Gate*.
  - `13:14, 22, 29, 31`: all four *Remember me/them, O my God!* refrains preserved faithfully.
  - `13:24`: *Ashdodite* / *language of Ashdod* and *Judahite* / *language of Judah*.
  - Zero occurrences of `leprosy`/`leper`/`leprous`, `Sheol`, or `scrape out`.
  - `13:18` `מוֹסִיפִים` rightly rendered as `יָסַף` (*adding*), catching the automated OSHB tag `H935` (`בּוֹא`).
- **Greek citation verification:** All `16` Greek spans checked against Swete `lxx_text` (including `12:9`'s reference to `12:8` `εἰς τὰς ἐφημερίας`); `0` spelling or letter discrepancies (differences are strictly standard citation-form acute vs. contextual barytone grave accents).

---

## 3. Itemized Surgical Edits Applied (`21` edits across `3` files)

### `json/ot/NEH/ch_11.json` (`6` edits)
1. **`11:1` (`exegetical_note`):** `378 WLC tokens` → `378 Hebrew words`.
2. **`11:5` (`literary`):** `of the Shilonite.` → `son of the Shilonite.` (matches `בֶּן־הַשִּׁלֹנִי` and preceding six `son of` links).
3. **`11:5` (`exegetical_note`):** Removed internal acronyms `OAV`, `OLV`, `ODV` → `literal and literary renderings … while a more dynamic rendering`.
4. **`11:9` (`exegetical_note`):** `primary tiers follow` → `the main text follows`.
5. **`11:14` (`exegetical_note`):** `retained in primary tiers` → `retained in the main text`.
6. **`11:17` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.

### `json/ot/NEH/ch_12.json` (`10` edits)
1. **`12:1` (`exegetical_note`):** `471 WLC tokens` → `471 Hebrew words`.
2. **`12:9` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.
3. **`12:14` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.
4. **`12:16` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.
5. **`12:17` (`exegetical_note`):** Removed `OAV`, `OLV`, `ODV` → `The analytical rendering … while the literary and dynamic renderings`.
6. **`12:24` (`exegetical_note`):** `Davidic charter:` → `Davidic mandate:`.
7. **`12:24` (`exegetical_note`):** `primary tiers faithfully follow MT.` → `the main text faithfully follows the Masoretic Text.`
8. **`12:31` (`exegetical_note`):** `while primary tiers honor MT).` → `while the main text follows the Masoretic Text).`
9. **`12:35` (`exegetical_note`):** `(as reflected in ODV)` → `(as reflected in the dynamic rendering)`.
10. **`12:46` (`exegetical_note`):** `primary tiers follow Qere` → `the main text follows the Qere`.

### `json/ot/NEH/ch_13.json` (`5` edits)
1. **`13:1` (`exegetical_note`):** `473 WLC tokens` → `473 Hebrew words`.
2. **`13:5` (`exegetical_note`):** Expanded `מִצְוַת הַלְוִיִּם` citation to include `וְהַמְשֹׁרְרִים וְהַשֹּׁעֲרִים` (`the Levites, the singers, and the gatekeepers`) matching MT and all three tiers.
3. **`13:23` (`exegetical_note`):** `primary tiers follow Qere in both pairs` → `the main text follows the Qere in both pairs`.
4. **`13:25` (`exegetical_note`):** Removed `OAV`, `OLV`, `ODV` → `the analytical rendering … while the literary and dynamic renderings`.
5. **`13:27` (`exegetical_note`):** Removed `OAV`, `OLV`, `ODV` → `the analytical and literary renderings` / `the dynamic rendering`.

---

## 4. Handoff

All `114` verses of `NEH 11–13` passed Pass 2A exegetical fidelity, textual-witness, lexical-trap, short-verse, anti-forgery, and public-note-hygiene gates with **`0` failures**. `auditor_model` remains `""` on `ch_11.json`, `ch_12.json`, and `ch_13.json`, ready for Pass 2B / Pass 3.
