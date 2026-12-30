# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel (`2SA`) 8–11

- **Scope:** `translations/ot/2SA/ch_08.json` – `ch_11.json` (`77` prose verses; `0` poetry, `0` `\n`)
- **Governance:** `CHARTER.md` v2.0
- **Auditor Stamp:** Preserved `auditor_model: ""` on all 4 files (Pass 3 stamps)
- **Total Edits:** `37` targeted field replacements across `37` edit ops (`ch_08`: 12, `ch_09`: 9, `ch_10`: 9, `ch_11`: 7)

---

## 1. Key Findings Fixed

1. **Mandatory `OLV` `behold` Removals (`2×`):**
   - `9:4` `literary`: Removed `Behold,` → `“He is there in the house of Machir son of Ammiel, at Lo-debar.”`
   - `9:6` `literary`: Removed `Behold,` → `“Here is your servant.”`
2. **Clean-Room Commercial Echoes Broken (`OLV` / `ODV`):**
   - **Chapter 8 (`12` edits):** Broke verbatim/near-verbatim ESV phrasing in `8:1` (`Afterward … taking … from the hand of`), `8:2` (`two lengths he measured for death, and one full length to spare alive`), `8:3` (`reestablish his dominion`), `8:4` (`sparing only enough` / ODV `setting aside only enough`), `8:6` & `8:14` inclusio refrain (`And Yahweh delivered David wherever he went.` / ODV `Yahweh brought David victory wherever he went.`), `8:7`, `8:8`, `8:10`, `8:13`, `8:15`. Upgraded `8:11` `dynamic` to also lock `consecrated` across all three tiers.
   - **Chapter 9 (`9` edits):** Broke verbatim ESV sentences in `9:1`, `9:3` (`stricken in both feet`), `9:13`, and refreshed `9:2`, `9:4`, `9:6`, `9:7` (dropped `shall`), `9:8`, `9:10` (dropped `shall`; preserved singular `son`/`grandson`).
   - **Chapter 10 (`9` edits):** Broke verbatim/close ESV cadences in `10:1`, `10:2`, `10:3`, `10:4`, `10:5`, `10:8`, `10:10`, `10:11` (dropped `shall`, preserved `2ms` override), `10:13`.
   - **Chapter 11 (`7` edits):** Broke landmark ESV opener in `11:2` (`Now it happened late one afternoon` → `As evening drew on,`), tightened `11:1` (`Meanwhile, David remained in Jerusalem.`), `11:4` (honored Hebrew participial simultaneity instead of ESV parenthetical), `11:9`, `11:13`, `11:21` (`then answer him`), `11:25` (`Say this to Joab … consumes one man and then another`, preserving `evil in your eyes` reversal with `11:27`).
3. **Public Note Hygiene (`2` edits):**
   - `8:4` `exegetical_note`: Replaced raw `OSHB Sp1cp` / `(tokens 3 and 18)` jargon with clean philological prose (`automated 1cp (‘from us’) morphological mis-tag on both occurrences of מִמֶּנּוּ`).
   - `10:11` `exegetical_note`: Replaced raw `token 6`, `Vqq3fs`, `token 16`, `Sp2fs` tags with clear public-facing prose while preserving the complete `2ms` morphological override and Swete LXX (B) comparison.

---

## 2. Hard Locks & Hygiene Verification

| Gate | Status | Notes |
|---|---|---|
| `export_bible.audit_ot_chapter` (`ch 8–11`) | **PASS** | `8 ([], [])`, `9 ([], [])`, `10 ([], [])`, `11 ([], [])` |
| `auditor_model == ""` | **PASS** | Unstamped on all 4 chapters |
| `H3068` (`5×`: `ch 8`: 3, `ch 9`: 0, `ch 10`: 1, `ch 11`: 1) | **PASS** | `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` `LORD` |
| `8:11` `consecrated` (`H6942`) | **PASS** | Present across all 3 tiers |
| `9:2` 1cs (`[I am] your servant`) | **PASS** | Preserved in `OAV`/`OLV` |
| `9:10` singular `grandson` (`לְבֶן־אֲדֹנֶיךָ`) | **PASS** | `2×` singular `grandson` in `ODV`, `0` `grandsons` |
| `10:11` `2ms` override | **PASS** | Preserved in `OAV` (`you [ms.]`) and `exegetical_note` |
| `11:1` `kings` in main tiers | **PASS** | Present across all 3 tiers |
| `11:2` `kaige` (`βγ`) note | **PASS** | Preserved intact |
| `11:11` `as your soul lives` (`H5315`) | **PASS** | Preserved verbatim in `OLV` (and `OAV`) |
| `11:27` `evil in the eyes of Yahweh` | **PASS** | Exact lock across all 3 tiers (`11:25`/`11:27` reversal) |
| `K/Q` (`8:3`, `10:9`, `11:24 [2×]`) | **PASS** | Follow *Qere*; `Ketiv` + `Qere` cited in `exegetical_note` |
| `is_poetry: false` & `0` `\n` | **PASS** | All `77` verses |
| `0` `behold` (`OLV`), `0` `shall` (`ODV`), `0` contractions (`OLV`/`ODV`), `0` single `[...]` (`OLV`/`ODV`) | **PASS** | Verified programmatically |
| `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled words, `0` `4Q52`, `0` internal filenames/keys | **PASS** | 100% balanced curly quotes across all 4 chapters & 3 tiers |

> *Note:* `11:11` `OLV` retains rhetorical interrogative `Shall I then go to my house…?` (natural literary English, not archaic command `shall`). `9:4–5` `Lo-debar` is a proper toponym, not archaic `lo`.
