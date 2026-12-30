# Pass 3 Two-Stage Blind Back-Translation Audit Report — 2 Chronicles 32–33 (`2CH`, Batch B9)

- **Target Files Audited & Stamped:**
  - `json/ot/2CH/ch_32.json` (`33` prose verses, `549` WLC tokens)
  - `json/ot/2CH/ch_33.json` (`25` prose verses, `380` WLC tokens)
- **Totals:** `58` prose verses, `929` WLC tokens (`58/58` `is_poetry: false`, `0` `\n`)
- **Auditor Stamp Applied (`auditor_model`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated Gate (`export_bible.audit_ot_chapter`):**
  - `2CH 32`: `([], [])` — **PASS**
  - `2CH 33`: `([], [])` — **PASS**
- **Status:** **PASSED & STAMPED** (`4` genuine, source-verified surgical edits applied to `ch_32.json`; `0` defects requiring edits in `ch_33.json`).

---

## Stage 1 — Blind Back-Translation Findings (English Only; No Hebrew/LXX/Notes Read)

Prior to inspecting `data\ot\2CH\ch_32..33.json`, `brief_2CH.md`, or `exegetical_note`, ONLY `analytical`, `literary`, and `dynamic` were extracted and back-translated across the four key sections:

1. **Hezekiah’s Speech (`32:7–8`):**
   - `OLV`: *Be strong and courageous! Do not fear or be crushed in spirit before the king of Assyria and the whole throng with him, for one greater stands with us than with him. With him is an arm of flesh, yet Yahweh our God is with us to aid us and to fight our battles.* People *rested their trust on* Hezekiah’s words.
   - `ODV`: *Stay strong and take courage! Do not panic or lose heart over the king of Assyria and the massive army he has brought—the one on our side is far greater than everything on his. Only human strength backs him, but Yahweh our God stands with us to help us and fight our battles.* People *drew fresh courage from* Hezekiah’s words.
   - *Blind flag:* **`32:8` `ODV`** shifted *leaned/relied upon* to *drew fresh courage from* (flagged for Stage 2 check).
2. **Sennacherib’s Taunts (`32:10–15`):**
   - `OLV`/`ODV` faithfully carry the rhetorical questions, high places/altars centralization jab (`32:12`), plural *gods of the nations* (`32:13–14`), and climactic *how much less* inference (`32:15`).
   - *Blind flag:* **`32:15` `OLV`** rendered *no god ... could deliver* (past-leaning modal) alongside `OAV` *is able to deliver* (present/gnomic). Flagged for Hebrew tense check.
3. **Tunnel, Illness, Pride, & Death (`32:24–33`):**
   - `OLV`/`ODV` accurately capture Hezekiah’s near-fatal illness and sign (`32:24`), ingratitude and pride (`32:25`), humbling (`32:26`), wealth/storehouses (`32:27–29`), Gihon waterworks (`32:30`), Babylonian envoys (`32:31`), sources (`32:32`), and honored burial (`32:33`).
   - *Blind flags:* **`32:31` `ODV`** used *reveal* where `OAV`/`OLV` had *to know*; **`32:32` `ODV`** inserted *and* (*Vision ... and in the Book*) where `OAV`/`OLV` nested the Vision inside the Book.
4. **Manasseh’s Exile, Repentance, Restoration, & Amon (`ch 33`):**
   - Apostasy catalogue (`33:1–9`), Assyrian capture with hooks and bronze fetters to Babylon (`33:11`), deep humbling and restoration (`33:12–13`), outer wall west of Gihon / Fish Gate / Ophel (`33:14`), purge & rebuilt altar (`33:15–16`), residual high places (`33:17`), prayer & Chronicles of the Seers (`33:18–19`), burial (`33:20`), and Amon’s two-year relapse, assassination, and Josiah’s accession (`33:21–25`) all back-translated cleanly with accurate referents and zero narrative gaps.
   - *Blind flags checked in Stage 2:* `33:6` *appointed* (`OAV`) vs. *consulted* (`OLV`/`ODV`); `33:8` 2mp *your fathers* inside quote; `33:14` `ODV` *Kidron Valley* clarification.

---

## Stage 2 — Source Comparison & Quantitative Verification

### 1. Locked Counts & Apparatus Checks
| Check | `2CH 32` | `2CH 33` | Status |
|---|---|---|---|
| Verses / WLC tokens | `33` / `549` | `25` / `380` | **PASS** |
| `is_poetry: false` / `\n` count | `33/33` / `0` | `25/25` / `0` | **PASS** |
| `is_paragraph_start` verses | `1, 9, 20, 21, 24` (`5`) | `1, 10, 21` (`3`) | **PASS** (matches overview notes) |
| `H3068` (`YHWH` `OAV` / `Yahweh` `OLV`,`ODV`) | `9/9` (`vv. 8, 11, 16, 17, 21, 22, 23, 24, 26`) | `19/19` (`vv. 2[2×], 4[2×], 5, 6, 9–13, 15[2×], 16[2×], 17, 18, 22, 23`) | **PASS** (`0` `LORD`) |
| `H430` (`God` / plural *gods*) | `15/15` (plural *gods* in `32:13–19`) | `10/10` | **PASS** |
| `H136` (`ʾădōnāy`) | `0` | `0` | **PASS** |
| Swete `LXX-B` coverage | `33/33` | `25/25` | **PASS** |
| Masoretic *Ketiv/Qere* (`Qere` in tiers, both cited in note) | `32:21` (`ומיציאו` / `וּמִיצִיאֵי`) | `33:16` (`ויכן` / `וַיִּבֶן`) | **PASS** (`2/2`) |
| `x-paseq` notes verified vs `2Chr.xml` | `32:22, 32:31` (`2/2`) | `33:8, 33:14` (`2/2`) | **PASS** |
| Hapax citations verified across WLC | `H3329` (`32:21`), `H220` (`32:28`) | `H5865` (`33:7`) | **PASS** |
| Qumran / DSS citations | `0` | `0` | **PASS** (`0` extant `2CH` MSS outside `28:27–29:3`) |

### 2. Required Lexical & Crux Locks
- **`32:15` genuine `HTa` `אַף` (`H637`):** Confirmed in `2Chr.xml` (`morph="HTa"`, `lemma="637"`) — rendered *how much less* across all tiers; `HVhi3mp` `יַצִּילוּ` accurately noted.
- **`32:32` `חֲסָדָיו` (`H2617`):** `OAV` *deeds-of-steadfast-love*, `OLV` *devout deeds*, `ODV` *faithful deeds*.
- **`33:6` `אוֹב` / `יִדְּעֹנִי`:** `OAV` *medium[s] and necromancer[s]*, `OLV` *mediums and necromancers*, `ODV` *mediums and spiritists*; note cites Swete `ἐνγαστριμύθους` accurately.
- **`33:11` `בַּחֹחִים` (`H2336`):** Assyrian *hooks* across all tiers (note rejects *thorns* and cites Swete `ἐν δεσμοῖς`).
- **`33:12–13` `כָּנַע` / `עָתַר`:** *humbled himself* (`33:12`, `33:19`, `33:23`) and tolerative Niphal *let-himself-be-entreated / yielded / was moved* (`33:13`).
- **`33:19` `דִּבְרֵי חוֹזָי`:** `OAV` *Records of Hozai [the seers]*, `OLV` *Chronicles of the Seers*, `ODV` *records of the seers*.

### 3. Public Hygiene & Punctuation Audit
- Straight ASCII quotes (`"` / `'`): **`0`** across all tiers, pericopes, and notes.
- Curly quote balance (including multi-verse speeches `32:7–8`, `32:10–15`, `33:7–8` and nested `‘...’` in `32:11–12`): **`100%` balanced** (`ch 32`: `4/4` double, `2/2` single; `ch 33`: `2/2` double, `0/0` single).
- Stray markdown `*` / `_`: **`0`**.
- `behold` / `shall` / contractions / single `[...]` in `OLV`/`ODV`: **`0`**.
- All-caps `LORD`, doubled words, `leprosy`/`leper`, Qumran/DSS references, internal filenames, raw XML/OSHB tags, meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`): **`0`**.

---

## Itemized Surgical Edits Applied

| Ref | Tier | Before | After | Source Basis |
|---|---|---|---|---|
| **`2CH 32:8`** | `ODV` | *The people **drew fresh courage from** the words of King Hezekiah of Judah.* | *The people **relied firmly on** the words of King Hezekiah of Judah.* | Restores core Hebrew Niphal `וַיִּסָּמְכוּ` (`H5564`, *leaned/relied upon*) rather than weakening it to emotional encouragement alone. |
| **`2CH 32:15`** | `OLV` | *for no god of any nation or kingdom **could** deliver his people...* | *for no god of any nation or kingdom **can** deliver his people...* | Preserves Hebrew Qal imperfect `HVqi3ms` `יוּכַל` (*is able to / can*) against past-tense assimilation to `32:13–14` (`יָכְלוּ` / `יָכוֹל`). |
| **`2CH 32:31`** | `ODV` | *God withdrew from him to test him and **reveal** everything that was in his heart.* | *God withdrew from him to test him and **find out** everything that was in his heart.* | Aligns with Hebrew infinitive `לָדַעַת` (*to know*, cf. Deut 8:2; Swete `εἰδέναι`) instead of shifting verbal direction to *reveal*. |
| **`2CH 32:32`** | `ODV` | *...in the Vision of the prophet Isaiah son of Amoz **and in** the Book of the Kings of Judah and Israel.* | *...in the Vision of the prophet Isaiah son of Amoz **within** the Book of the Kings of Judah and Israel.* | Follows MT (`עַל־סֵפֶר`, no conjunction `וְ`) and aligns with `32:32`’s own note rather than inadvertently importing Swete’s inserted `καὶ`. |

*(No edits required in `2CH 33`; `33:6` `OLV` *consulted*, `33:14` `ODV` *Kidron Valley*, and `33:15` `ODV` *pagan altars* were verified as accurate contextual/geographic renderings consistent with the notes.)*

---

## Final Verification
- Both `ch_32.json` and `ch_33.json` were re-validated after editing via `export_bible.audit_ot_chapter`:
  - `2CH 32`: `([], [])` — `auditor_model` verified.
  - `2CH 33`: `([], [])` — `auditor_model` verified.
- No files outside `translations\ot\2CH\ch_32.json`, `translations\ot\2CH\ch_33.json`, and this report were modified.
