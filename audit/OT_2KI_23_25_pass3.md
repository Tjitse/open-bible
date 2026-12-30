# Pass 3 Audit Report — 2 Kings (`2KI`) Chapters 23–25

**Scope:** `2KI 23:1–37`, `24:1–20`, `25:1–30` (`87` prose verses; final batch `B7` of 2 Kings / Milestone H3)  
**Files Audited & Stamped:**
- `json/ot/2KI/ch_23.json`
- `json/ot/2KI/ch_24.json`
- `json/ot/2KI/ch_25.json`

**Auditor Stamp Applied (all 3 chapters):**  
`Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`

---

## Stage 1 — Blind Back-Translation Catches (No Source / Notes Read)

Extracted ONLY English `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) strings for all `87` verses prior to inspecting `data\ot\2KI\ch_23..25.json`, `brief_2KI.md`, or `exegetical_note`.

Flags raised blindly:
1. **`23:27` `OLV`:** Modal `shall` (`‘My name shall be there.’`) — prohibited in `OLV`/`ODV`.
2. **`25:24` `OLV`:** Modal `shall` (`and it shall go well with you.`) — prohibited in `OLV`/`ODV`.
3. **`23:3` `OLV`:** Intra-chapter/book `סֵפֶר` drift (`this scroll` vs `book` in `23:2, 21, 24`).
4. **`23:23` `OLV`:** Dropped restrictive nuance (`It was in the eighteenth year` vs `OAV` `Only`).
5. **`23:29` `OAV`:** Bracketed `[against]` potentially misleading against `OLV` (`to`) and `ODV` (`to aid`).
6. **`24:12` `OLV`:** Pronoun referent ambiguity (`eighth year of his reign` — Jehoiachin vs Nebuchadnezzar).
7. **`24:17` `OLV`:** Pronoun referent ambiguity (`Mattaniah, his uncle` immediately after `the king of Babylon`).
8. **`25:3` `ODV`:** Explicit `fourth month` supplied — flagged for MT verification.
9. **`25:19` `ODV`:** Added adjective `prominent` in `sixty prominent men of the land`.
10. **`25:27` `ODV`:** Split sentence implied `on the twenty-seventh day of the twelfth month` was the day Evil-merodach became king rather than the day he released Jehoiachin.

*(Also flagged and subsequently cleared in Stage 2: `23:12` `OAV` `[MT: ran]`, `23:18` `OLV` `Let him rest` [`נוּחַ`], `23:33` `ODV` `Judah` for `land`, `24:11` `OLV` `in person`, `24:13` `ODV` `stripped`, `25:15` `ODV` `pure gold / solid silver`, `25:28` `OLV` singular `throne`, `25:29` `OLV`/`ODV` subject resolution to Jehoiachin.)*

---

## Stage 2 — Source Comparison & Locked Rule Verification

Compared all `87` verses against MT/WLC tokens, Swete LXX (`4 Kingdoms`), `brief_2KI.md` (`B7`), and `exegetical_note`:

| Check | Result |
|---|---|
| `H3068` (`YHWH` / `Yahweh`) | **Pass:** `ch 23: 19`, `ch 24: 10`, `ch 25: 4` (total `33`; zero `LORD`) |
| `H430` (`אֱלֹהִים`) | **Pass:** `ch 23: 3` (`23:16, 17, 21`), `ch 24: 0`, `ch 25: 0` |
| `K/Q` (`8` vv / `8` pairs) | **Pass:** `23:10` (`בני`/`בֶן`), `23:33` (`במלך`/`מִמְּלֹךְ`), `23:36` (`זבידה`/`זְבוּדָּה`), `24:10` (`עלה`/`עָלוּ`), `24:14` (`עשרה`/`עֲשֶׂרֶת`), `24:15` (`אולי`/`אֵילֵי`), `24:18` (`חמיטל`/`חֲמוּטַל`), `25:17` (`אמה`/`אַמּוֹת`) — all follow *Qere*, all notes cite both *Ketiv* and *Qere* |
| `23:7` | **Pass:** `קְדֵשִׁים` (*male shrine attendants*) and `בָּתִּים` (*hangings*, `OAV` `[lit. houses]`) clearly rendered and discussed in note |
| `23:10` | **Pass:** *Topheth*, *Valley of Ben-hinnom*, *Molech* (`לַמֹּלֶךְ`) |
| `23:15` | **Pass:** Anarthrous `Asherah` aligned across all tiers (`[an] Asherah` / `an Asherah` / `an Asherah pole`), contrasting definite `הָאֲשֵׁרָה` in `23:6` |
| `23:16` | **Pass:** `these words` (`אֶת־הַדְּבָרִים הָאֵלֶּה`) aligned in `OAV`/`OLV` (`these exact events` in `ODV`) |
| `23:19, 24` | **Pass:** Swete `kaige` `καί γε` explicitly noted in both verses (as well as `23:15, 27`) |
| `25:10` | **Pass:** Genuine Swete `LXX-B` omission (`has_lxx_text: false`) explained accurately via homoioteleuton (`ὁ ἀρχιμάγειρος`) from `25:9` |
| `25:19` | **Pass (after fix):** `ODV` tightened from `sixty prominent men of the land` to `sixty men from the people of the land` |
| `25:27–30` | **Pass (after fix):** *Evil-merodach* (*Amēl-Marduk*), *lifted up the head* (`נָשָׂא אֶת־רֹאשׁ`), daily allowance (`אֲרֻחַת תָּמִיד`) all the days of his life; `25:27` `ODV` date syntax fixed |
| `25:3` `ODV` | **Verified:** `fourth month` transparently documented in `exegetical_note` as drawn from parallel Jer 39:2 / 52:6 while `OAV`/`OLV` retain terse MT |
| DSS / Qumran bounds | **Pass:** `0` DSS citations anywhere in `ch 23–25` (`6Q4` terminates at `10:21`) |
| Hygiene & Clean-Room | **Pass:** `0` internal filenames, `0` raw JSON/XML/OSHB tags, `0` `"locked"` meta-language, `0` stray markdown italics, `0` straight ASCII quotes, `100%` balanced curly quotes, `0` `behold`, `0` `shall` (after fixes), `0` contractions, `0` single `[...]` in `OLV`/`ODV`, `0` doubled words |

---

## Fixes Applied (`9` Surgical Edits + `3` Stamps)

| Ref | Tier | Before | After | Reason |
|---|---|---|---|---|
| `23:3` | `OLV` | `written in this scroll.` | `written in this book.` | Consistency with `OLV` `book` for `סֵפֶר` in `22:8, 10, 11, 13, 16` and `23:2, 21, 24` (`ODV` uses `scroll`) |
| `23:23` | `OLV` | `It was in the eighteenth year of King Josiah that this Passover was observed to Yahweh in Jerusalem.` | `Only in the eighteenth year of King Josiah was this Passover observed to Yahweh in Jerusalem.` | Preserves MT restrictive `כִּי אִם` |
| `23:27` | `OLV` | `‘My name shall be there.’”` | `‘My name will be there.’”` | Hard Charter fix: zero `shall` in `OLV`/`ODV` |
| `23:29` | `OAV` | `went-up to [against] [the] king of Assyria` | `went-up to [or: against] [the] king of Assyria` | Prevents misleading readers relative to `exegetical_note` and `OLV`/`ODV` |
| `24:12` | `OLV` | `in the eighth year of his reign.` | `in the eighth year of his own reign.` | Resolves Stage 1 pronoun ambiguity (Nebuchadnezzar vs Jehoiachin) |
| `24:17` | `OLV` | `enthroned Mattaniah, his uncle, in his place` | `enthroned Mattaniah, Jehoiachin’s uncle, in his place` | Resolves Stage 1 pronoun ambiguity after `the king of Babylon` |
| `25:19` | `ODV` | `and sixty prominent men of the land found in the city.` | `and sixty men from the people of the land found in the city.` | Removes unsupported `prominent` gloss; matches MT `מֵעַם הָאָרֶץ` |
| `25:24` | `OLV` | `and it shall go well with you.”` | `and it will go well with you.”` | Hard Charter fix: zero `shall` in `OLV`/`ODV` |
| `25:27` | `ODV` | `...on the twenty-seventh day of the twelfth month, Evil-merodach became king of Babylon. In that accession year, he showed favor...` | `...on the twenty-seventh day of the twelfth month, King Evil-merodach of Babylon—in the year he took the throne—showed favor...` | Fixes chronological ambiguity linking 27 Adar to Evil-merodach's accession day rather than Jehoiachin's release |

---

## Verification Output

**Post-edit automated hygiene check (`ch 23–25`):** `0` issues across `87` verses (`ch_23: 0`, `ch_24: 0`, `ch_25: 0`).

**`python pipeline\verify_historical.py 2KI`:**
```text
=== 2KI VERIFICATION ===
Chapters: 25 | Verses: 719 | auditor_model: 25/25
Divine Name tokens: H3068=277, H3069=0 | OAV YHWH=277, OLV Yahweh=277, ODV Yahweh=277
Poetry: 8/8 | Sheol: 0/0 | Skin-disease: 9/9 | K/Q noted: 67/67 (73 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
