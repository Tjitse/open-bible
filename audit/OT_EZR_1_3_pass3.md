# Pass 3 Audit Report — Ezra (`EZR`) Chapters 1–3 (`B1`)

- **Scope:** `EZR 1–3` (`94` prose verses, `979` WLC tokens; `ch_01.json` [11 vv / 186 tok], `ch_02.json` [70 vv / 542 tok], `ch_03.json` [13 vv / 251 tok])
- **Auditor Stamp (`auditor_model`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final Verification:** `export_bible.audit_ot_chapter` → `EZR 1`: `([], [])` | `EZR 2`: `([], [])` | `EZR 3`: `([], [])`

---

## Stage 1 — Blind Back-Translation Summary (English Only, Pre-Source)

All `94` verses across `OAV`, `OLV`, and `ODV` were extracted without inspecting `data/ot/EZR/`, `brief_EZR.md`, or `exegetical_note`:

1. **Cyrus’s Edict & Temple Vessels (`EZR 1:1–11`):**
   - Clear narrative arc from Jeremiah’s fulfillment (`1:1`), royal commission (`1:2–4`), community response (`1:5–6`), and vessel restitution to Sheshbazzar (`1:7–8`).
   - Blind flags raised for Stage 2: `1:4` (`ODV` *lives as an exile* / *send them on their way* vs. `OLV` *sojourns* / *uphold*), `1:6` (`ODV` *silver goods* flattening `vessels of silver`), and `1:9–11` arithmetic discrepancy (`30 + 1,000 + 29 + 30 + 410 + 1,000 = 2,499` itemized vs. `5,400` total).
2. **Returnee Clans, Personnel & Tallies (`EZR 2:1–70`):**
   - Consistent roster formatting across lay clans/towns (`2:3–35`), priests (`2:36–39`), Levites/singers/gatekeepers (`2:40–42`), Nethinim (`2:43–54`), Solomon’s servants (`2:55–58`), unverified families (`2:59–63`), grand totals (`2:64–67`), offerings (`2:68–69`), and resettlement (`2:70`).
   - Blind flags raised for Stage 2: `2:30` (*Magbish* rendered *people of* in `ODV` between town entries and *other Elam*/*Harim*), `2:62` (`ODV` omitting the cultic impurity nuance *as unclean/defiled*), and `2:64` grand total (`42,360`) vs. itemized roster.
3. **Altar, Festivals & Temple Foundation (`EZR 3:1–13`):**
   - Smooth flow from seventh-month assembly (`3:1`), altar & Feast of Booths (`3:2–6`), cedar timber contract (`3:7`), second-year construction oversight (`3:8–9`), foundation liturgy & inline refrain (`3:10–11`), and mingled weeping/shouting (`3:12–13`).
   - Blind flags raised for Stage 2: `3:3` (`ODV` concessive *Even though they dreaded* vs. `OAV`/`OLV` causal *for dread*), `3:8` (`ODV` omitting *their brothers/kinsmen* before *the priests and Levites*), and `3:10` (`OLV` passive *were stationed* vs. `OAV` active *they stationed*).

---

## Stage 2 — Source Comparison, Locks & Hygiene Verification

| Check | Result | Detail |
|---|---|---|
| **`H3068` (Tetragrammaton)** | **PASS** | `6 / 1 / 11` exact per-verse parity (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`) |
| **`H430` / `H426` / `H136`** | **PASS** | `H430`: `7 / 1 / 4`; `H426 = 0`; `H136 = 0`; `H3069 = 0`; `H3050 = 0` |
| **Prose / Poetry Lock** | **PASS** | `94 / 94` `is_poetry: false`, `0` `\n` (incl. `3:11` inline liturgical refrain) |
| **Masoretic *Ketiv/Qere* (`4` vv / `5` pairs)** | **PASS** | `2:1`, `2:46`, `2:50` (double), `3:3` — all 3 tiers follow *Qere*; all notes cite both *Ketiv* and *Qere* verbatim |
| **Swete `LXX-B` & Key Locks** | **PASS** | `2:39` genuine `LXX-B` blank noted; `1:4` *sojourn*; `1:8` *prince/leader*; `1:9–11` tally (`2,499` vs. `5,400`); `2:63` `OAV` *the governor [Tirshatha]* / `OLV`/`ODV` *the governor* (note explains *Tirshatha*); `3:5` `וְאַחֲרֵיכֵן` word-division note; `3:10` Swete cymbals omission; `3:11` `H2617` *steadfast love*; `3:12` `H5869` *eyes* |
| **Arithmetic & Cross-Refs** | **PASS** | Verified via Python: lay `24,144`, priests `4,289`, itemized `29,818` (diff `12,542` from `42,360`), full caravan `49,897`; `NEH 7:48` (`שַׁלְמָי`), `NEH 7:52` K/Q (`נפושסים`/`נְפִישְׁסִים`), and `NEH 7:69–71` (`41,000` darics, `4,200` minas, `597` tunics, `50` basins) verified directly against `data/ot/NEH/ch_07.json` |
| **Masoretic Paragraphing** | **PASS** | `is_paragraph_start`: `ch 1` = `4` (`1, 7, 10, 11`), `ch 2` = `45`, `ch 3` = `6` (`1, 2, 8, 9, 10, 12`) — exact match with overview notes |
| **Short Verses (`<= 4` tok)** | **PASS** | `2:20, 22, 24, 29` (`4` tok: `7/5/5` wds, `1.75/1.25/1.25`), `2:54` (`4` tok: `8/9/9` wds, `2.00/2.25/2.25`) — all inside `[0.85, 4.20]` |
| **Qumran / DSS Bounds** | **PASS** | **`0`** Qumran/DSS citations across `EZR 1–3` |
| **Quotes & Public-Note Hygiene** | **PASS** | `0` straight ASCII quotes; balanced curly quotes (`ch 1`: `1/1` across `1:2–4`; `ch 2`: `0/0`; `ch 3`: `1/1`); `0` stray `*`/`_`, `0` doubled words, `0` `behold`, `0` `shall`/contractions/single `[...]` in `OLV`/`ODV`; `0` internal filenames, raw XML/OSHB tags, or meta-language (`3:7` *charter* verified as historical *imperial timber charter*) |

*Non-blocking Stage 1 flags retained without churn:* `1:4` `ODV` (*lives as an exile / send them on their way*), `2:30` `ODV` (*people of Magbish*), `3:3` `ODV` concessive *Even though they dreaded* (both causal and concessive readings transparently explained in `3:3` note), and `3:10` `OLV` passive *were stationed* (indefinite-subject active explained in `3:10` note).

---

## Surgical Edits Applied (`3` Total)

1. **`translations/ot/EZR/ch_01.json` (`1:6`, `dynamic`):**
   - `silver goods` → **`silver vessels`**
   - *Reason:* Preserves the exact lexical echo of Hebrew `כְּלֵי־כֶסֶף` linking `1:6` directly into the temple vessels (`כְּלֵי בֵית־יְהוָה`) of `1:7`.
2. **`translations/ot/EZR/ch_02.json` (`2:62`, `dynamic`):**
   - `so they were barred from serving as priests.` → **`so they were declared unclean and barred from serving as priests.`**
   - *Reason:* Restores the explicit cultic-disqualification force of Pual `וַיְגֹאֲלוּ` (`גָּאַל II`, `H1351`), preparing `2:63`’s ban on most holy offerings.
3. **`translations/ot/EZR/ch_03.json` (`3:8`, `dynamic`):**
   - `the rest of the priests and Levites,` → **`the rest of their relatives—the priests and Levites—`**
   - *Reason:* Restores omitted `אֲחֵיהֶם` (*their brothers/relatives*) and preserves accurate apposition with Davidic Zerubbabel and high priest Jeshua.

---

## Final Audit Status

All `3` files stamped with the exact `auditor_model` string and cleared by `export_bible.audit_ot_chapter` (`([], [])` on `EZR 1`, `EZR 2`, and `EZR 3`). No files outside `translations/ot/EZR/ch_01..03.json` and this report were modified.
