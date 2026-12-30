# Pass 2B Audit Report — Ezra (`EZR`) Chapters 1–3

> **Scope:** `EZR` 1–3 (`94` prose verses, `979` WLC tokens; `0` Aramaic verses).
> **Governance:** `CHARTER.md` v2.0 — clean-room literary polish, 3-tier register separation, commercial-translation echo scrubbing, typography & public-note hygiene, and Pass 2A lock preservation.
> **Target Files Updated:**
> - `json/ot/EZR/ch_01.json` (`11` vv, `186` tok)
> - `json/ot/EZR/ch_02.json` (`70` vv, `542` tok)
> - `json/ot/EZR/ch_03.json` (`13` vv, `251` tok)
> - **`auditor_model`:** left `""` on all three chapters (reserved for Pass 3).

---

## 1. Automated Verification Summary (`PASS` — 0 Errors)

| Check | `EZR 1` | `EZR 2` | `EZR 3` | Total / Status |
|---|:---:|:---:|:---:|:---:|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS (`0` issues)** |
| Verses / WLC tokens | `11` / `186` | `70` / `542` | `13` / `251` | **`94` / `979`** |
| `auditor_model` | `""` | `""` | `""` | **PASS (unstamped)** |
| `H3068` (`OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh`) | `6 / 6 / 6` | `1 / 1 / 1` | `11 / 11 / 11` | **`18` exact; `0` `LORD`** |
| `H430` (`God`/`gods`, exact across all 3 tiers) | `7` | `1` | `4` | **`12` exact** |
| `H426` / `H136` | `0` / `0` | `0` / `0` | `0` / `0` | **`0` / `0`** |
| `is_poetry: false` / `\n` count | `11/11` / `0` | `70/70` / `0` | `13/13` / `0` | **`94/94` prose; `0` `\n`** |
| `OLV`/`ODV` `behold`, `shall`, contractions, `[...]` | `0` | `0` | `0` | **PASS (`0` hits)** |
| Straight ASCII quotes, stray `*`/`_`, doubled words | `0` | `0` | `0` | **PASS (`0` hits)** |
| Curly-quote balance (per chapter, all 4 fields) | `1/1` (`1:2–4`) | `0/0` | `1/1` (`3:11`) | **PASS (`100%` balanced)** |
| Qumran / DSS citations & internal meta-language | `0` | `0` | `0` | **PASS (`0` hits)** |
| Short verses (`<= 4` tok) inside `[0.85, 4.20]` | — | `2:20, 22, 24, 29, 54` (`1.25–2.25`) | — | **PASS (`5/5`)** |
| Distinct tiers (`OAV ≠ OLV ≠ ODV`) | `11/11` | `70/70` | `13/13` | **PASS (`0` collisions)** |

---

## 2. Preserved Pass 2A Locks

- **Masoretic *Ketiv/Qere* (`4` vv / `5` pairs):** `2:1`, `2:46`, `2:50` (double K/Q + parallel `NEH 7:52` K/Q), and `3:3` all follow *Qere* across primary tiers and cite both *Ketiv* and *Qere* in `exegetical_note`.
- **Named Locks:**
  - `1:1` `from the mouth of Jeremiah` preserved in `OAV` & `OLV`.
  - `1:4` *sojourn* (`H1481`) preserved (`sojourning` / `sojourns`); `ODV` renders idiomatically (`lives as an exile`).
  - `1:8` *prince/leader* (`H5387`) preserved (`prince` in `OAV`/`OLV`, `leader` in `ODV`).
  - `1:9–11` vessel tally (`2,499` itemized vs. `5,400` grand total) preserved.
  - `2:39` genuine `LXX-B` (Codex Vaticanus) blank omission note preserved.
  - `2:63` *governor [Tirshatha]* (`H8660`) preserved in `OAV` and note.
  - `2:45–49, 56, 66–70; 3:1` Pass 2A `NEH 7` parallel notes preserved intact.
  - `3:5` `וְאַחֲרֵיכֵן` word-division note preserved.
  - `3:10` Swete `LXX-B` cymbals omission note preserved.
  - `3:11` inline refrain (`is_poetry: false`, `0` `\n`, `3×` `H3068`) and `H2617` **`steadfast love`** locked across **all three tiers**.
  - `3:12` **`eyes`** (`H5869`) **restored** in `OLV` (*before their eyes*) and `ODV` (*before their very eyes*) alongside `OAV` (*before their eyes*).

---

## 3. Itemized Surgical Edits (40 Edits Across 3 Chapters)

### `EZR 1` (`14` edits — `EZR-01-P1` header + `1:1–11` `OLV`/`ODV` + `1:1–2` notes)
- **Header `EZR-01-P1`:** Renamed `The Proclamation of Cyrus` → `The Edict of Cyrus` (removes ESV heading echo).
- **`1:1` (`OLV`/`ODV`/note):** Broke ESV cadence (`stirred up the spirit ... put it in writing, saying:`) → `OLV`: *roused the spirit ... set it down in writing as well:*; `ODV`: *awakened the spirit ... record it in writing as well:* (paired deliberately with `1:5` to preserve the `עוּר` + `רוּחַ` verbal link across both tiers). Polished mechanical note phrasing `Uses consistent rendering for ...` → `Hebrew מַלְכוּת (H4438) denotes ‘kingdom / reign.’`
- **`1:2` (`OLV`/`ODV`/note):** Eliminated verbatim ESV (`OLV`) and NIV (`ODV`) echoes of Cyrus’s opening declaration (`Thus declares Cyrus, king of Persia: All the kingdoms of the earth Yahweh, the God of heaven, has given to me; and he himself has commissioned me...` / `King Cyrus of Persia issues this decree: ... handed all the kingdoms of the earth over to me, and he has tasked me...`). Preserves emphatic fronted `וְהוּא` (*he himself*). Polished mechanical note phrasing to `Hebrew מַמְלָכָה (H4467) denotes ‘kingdom’ and בַּיִת (H1004) ‘house / temple.’`
- **`1:3` (`OLV`/`ODV`):** Replaced verbatim ESV (`OLV`) and close NIV (`ODV`) echoes with fresh, faithful third-person jussives (`ascend ... build the house of Yahweh` in `OLV`; `travel up ... rebuild the temple of Yahweh` in `ODV`).
- **`1:4` (`OLV`/`ODV`):** Replaced passive ESV phrasing (`be assisted by the men of his place`) with active `let the men of that place uphold him` (`OLV`, honoring `נָשָׂא`), and freshened `ODV` (`send them on their way ... over and above the freewill offering`).
- **`1:5` (`OLV`/`ODV`):** Paired `roused` (`OLV`) and `awakened` (`ODV`) with `1:1`; broke ESV clause inversion and NIV `prepared to go up` echo.
- **`1:6` (`OLV`/`ODV`):** Tightened `OLV` cadence (`strengthened their hands ... prized gifts`) and scrubbed verbatim NIV phrasing from `ODV` (`Everyone around them stepped in to help ...`).
- **`1:7` (`OLV`/`ODV`):** Restored Hebrew `הוֹצִיא` double-reversal in `OLV` (`brought forth ... brought forth`) and freshened `ODV` (`brought out ... taken from Jerusalem and stored`).
- **`1:8` (`OLV`/`ODV`):** Scrubbed ESV `in the charge of` / `counted them out` and polished `ODV` (`count them over` → `inventoried them for Sheshbazzar, the leader of Judah`).
- **`1:9–10` (`OLV`):** Freshened inventory opener (`Their tally was as follows:`) and unified `one thousand` phrasing with `silver bowls of a second grade`.
- **`1:11` (`OLV`/`ODV`):** Broke verbatim ESV (`OLV`) and close NIV (`ODV`) echoes while preserving `עָלָה` ascent resonance (`led up` in `OLV`).

### `EZR 2` (`13` edits — `2:1–2, 59, 61–70` `OLV`/`ODV`)
- **`2:1` (`OLV`/`ODV`):** Eliminated verbatim ESV (`OLV`) and close NIV (`ODV`) echoes; preserved `הַגּוֹלָה` / `הֶגְלָה` wordplay in `OLV` (`captive exile ... sent into exile`).
- **`2:2` (`ODV`):** Tightened `Here is the list of the men of the people of Israel:` → `Here is the count of the men of Israel:`.
- **`2:59, 61, 62, 63` (`OLV`/`ODV`):** Eliminated four verbatim ESV echoes in `OLV` (`The following were those who came up...`, `Also of the sons of the priests...`, `These sought their registration...`, `The governor told them that they were not to partake...`) and tightened `ODV` (`nothing turned up, so they were barred...`, removed `could ... could` repetition in `2:63`).
- **`2:64–67` (`OLV`/`ODV`):** Polished cadence and parallel inventory ellipsis (`numbered seven hundred thirty-six; their mules, two hundred forty-five; their camels, four hundred thirty-five; and their donkeys...`).
- **`2:68–70` (`OLV`/`ODV`):** Scrubbed verbatim ESV echoes in `OLV` (`to raise the house of God upon its site`, `one hundred priestly tunics` matching `כָּתְנֹת`, `settled in their towns—and all Israel in theirs`) and tightened `ODV` (`all the rest of Israel` → `all Israel` in `2:70`, preserving the twelve-tribe remnant theology).

### `EZR 3` (`13` edits — `3:1–13` `OLV`/`ODV` + `3:2` note)
- **`3:1–9` (`OLV`/`ODV` + `3:2` note):** Scrubbed verbatim ESV echoes across `OLV 3:1–9` and NIV overlaps in `ODV 3:1–3, 6, 8–9` (removed `began to` in `3:2`, eliminated `offerings ... offerings ... offering` repetition in `3:5`, fixed `together ... together with` duplication in `3:9`, preserved `2×` `Yahweh` in `3:6`). Polished mechanical note phrasing in `3:2` (`Hebrew מִזְבֵּחַ (H4196) denotes ‘altar’ and תּוֹרָה (H8451) ‘instruction / law.’`).
- **`3:10` (`OLV`/`ODV`):** Elevated foundation liturgy prose (`by the instructions of David, king of Israel` in `OLV`; eliminated `stood ready ... ready to` in `ODV`).
- **`3:11` (`OLV`/`ODV`):** Scrubbed ESV/NIV echoes while keeping `is_poetry: false`, `0` `\n`, inline curly quotes, `3×` `Yahweh`, and locking `H2617` **`steadfast love`** across all three tiers.
- **`3:12` (`OLV`/`ODV`):** Scrubbed verbatim ESV (`OLV`), restored missing **`eyes`** (`H5869`) lock in **both** `OLV` (*before their eyes*) and `ODV` (*before their very eyes*), kept `elders` / `seen` accuracy, and restored the trailing comma linking directly into `3:13`.
- **`3:13` (`OLV`/`ODV`):** Scrubbed verbatim ESV (`OLV`: *glad shouting ... raised a mighty shout, and the sound was heard from afar.*) and eliminated triple `sound` pile-up in `ODV` (*until no one could tell the joyful cheers from the weeping, because the people raised such a roar that it was heard far away.*).

---

## 4. Residual Notes for Pass 3
- Ready for **Pass 3 final sign-off and `auditor_model` stamping**.
- Double-quotes inside `exegetical_note` at `1:5` and `2:68` were intentionally retained to avoid colliding with the plural possessive `fathers’` inside nested single-quote glosses.
