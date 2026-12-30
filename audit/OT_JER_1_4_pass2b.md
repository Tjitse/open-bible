# Pass 2B Audit Report — Jeremiah (`JER`) Chapters 1–4

- **Scope:** `json/ot/JER/ch_01.json` – `ch_04.json` (`4` chapters, `112` verses, `1,610` WLC/OSHB tokens)
- **Pass:** 2B — Literary Craft, Clean-Room De-Echoing, Poetic Parallelism & Hygiene Audit
- **Charter:** `CHARTER.md` (v2.0) | Brief: `data\ot\JER\brief_JER.md` | Glossary: `data\ot\glossary_major_prophets.json`
- **Prior Pass Preserved:** All `9` Pass 2A `exegetical_note` fixes (`OT_JER_1_4_pass2a.md`) verified **100% intact verbatim**; `auditor_model` preserved as `""` on all `4` chapters (reserved for Pass 3).
- **Files Modified:** Only `ch_01.json`–`ch_04.json` and this report.

---

## 1. Summary Metrics (Before → After Pass 2B)

| Metric | Before | After | Status |
|---|---:|---:|---|
| Surgical edits applied | — | **`95`** (`5` `OAV`, `65` `OLV`, `25` `ODV`, `0` `exegetical_note`) | **PASS** |
| Familiar commercial-echo hits (checked list) | `138` | `45` *(all remaining = concordant `OAV` literalism, glossary locks, proper titles, or `1:8/19` inclusio)* | **PASS** |
| High-tier-similarity vv (`OAV~OLV > 0.88` or `OLV~ODV > 0.86`) | `26` | `8` *(exclusively brief formulas/headings: `1:2–4, 1:11, 2:1, 2:4, 2:25, 4:17`)* | **PASS** |
| Divine names (`OAV` YHWH / `OLV` Yahweh / `ODV` Yahweh) | `59 / 59 / 59` | **`59 / 59 / 59`** (`55× H3068` + `4× H3069`, `0` all-caps `LORD`) | **PASS** |
| `H136+H3069` compounds (`1:6, 2:19, 2:22, 4:10`) | `4/4` locked | **`4/4` locked** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | **PASS** |
| Poetry verses / `\n` parity | `86` / exact | **`86` / exact** (exact match to `brief_JER.md` §3) | **PASS** |
| Typography & hygiene errors (quotes, brackets, archaisms, contractions, doubled words, `*`/`_`/`->`, meta, NFC, bare OXIA, stray `.` after `;`/`·`) | `0` | **`0`** | **PASS** |
| Pass 2A fixes intact (`1:13, 2:15, 3:6, 3:17, 3:22, 4:11, 4:12, 4:21, 4:28`) | `9/9` | **`9/9`** | **PASS** |
| `auditor_model` | `4/4 ""` | **`4/4 ""`** | **PASS** |

---

## 2. Highlights & Leitmotif Alignment

- **De-echoed landmark Jeremiah lines without losing MT precision or glossary locks:**
  - `1:5`: Restored `בֶּטֶן` (*belly*) vs. `רֶחֶם` (*womb*) parallelism (`OAV`/`OLV`), keeping `H3335` *form* lock and `H6942` *set you apart as holy* (`OLV`), breaking ESV/NIV/NASB/KJV echoes across all 3 tiers.
  - `1:10`: Broke ESV/NRSV six-verb cadence (`OLV`: *to uproot and pull down, to ruin and topple, to build and to plant*; `ODV`: *to root out and demolish, to destroy and overthrow, to build up and plant*), preserving `H1129` *build* and concordant `OAV`.
  - `1:17`: Restored the Hebrew root pun `תֵּחַת`/`אֲחִתְּךָ` in `OLV` (*Do not break before them, / lest I break you in their sight.*).
  - `1:8` & `1:19`: Synchronized the inclusio (`OLV`: *rescue you*; `ODV`: *deliver you*) while breaking `1:9`’s `OLV~ODV=0.97` overlap (retaining `mouth` vs. Isa 6:7 `lips`).
  - `2:13`: Reworked the broken-cisterns crux (`OLV`: *the wellspring of living water, / to carve out cisterns for themselves— / cracked cisterns unable to hold water*; `ODV`: *fractured pits that cannot keep water inside*).
  - `2:19, 2:21, 2:22`: De-echoed *evil and bitter*, *degenerate shoots of a wild vine*, and *stain of your iniquity*, preserving `Lord Yahweh of hosts` / `Sovereign Yahweh of armies` (`2:19`) and `Lord Yahweh` (`2:22`).
  - `2:20, 3:6, 3:13`: Harmonized `עֵץ רַעֲנָן` in `OLV` as *under every leafy green tree* (replacing NIV/ESV *spreading green tree*).
  - `3:14` & `3:22`: Paired `שׁוּבוּ בָנִים שׁוֹבָבִים` consistently in `OLV` (*Return, O wayward children*).
  - `3:15`: Broke verbatim *shepherds after my own heart* (`OLV`: *shepherds true to my heart, who will tend you with knowledge and wise insight*; `ODV`: *shepherds devoted to my heart, who will guide and nourish you with knowledge and sound wisdom*), retaining `H7462` *shepherds*.
  - `4:3–4`: De-echoed *fallow ground* and *circumcise your hearts* while keeping `H4135` *circumcise* and `H6190` *foreskins of your heart* explicit (matching MT singular `לְבַבְכֶם` in `OLV`).
  - `4:23–26`: Preserved **glossary #10 lock** (`OLV`: *formless and void*; `ODV`: *formless and empty*; `OAV`: *formlessness and emptiness*) and unified the 4-fold `OLV` anaphora (*I gazed … I gazed … I gazed … I gazed*).
  - `4:27–31`: Preserved **glossary #227/#229 locks** (*desolation*, *complete end*) and `שׁוּב` (*turn back*), sharpened `4:28` tense fidelity, `4:30` cosmetic imagery, and `4:31` climactic birth-agony cadence.
- **Leitmotif & Glossary Tightening:**
  - Harmonized `OAV` `מְשׁוּבָה יִשְׂרָאֵל` across all `4` occurrences (`3:6, 3:8, 3:11, 3:12`) as **`Turning-Back [Faithless] Israel`** (linking directly to `שׁוּב` and `turnings-back` in `2:19, 3:22`).
  - Tightened `OAV` `3:11` (`צִדְּקָה נַפְשָׁהּ`) to *has justified herself [shown herself more-righteous]* (cutting `OAV~OLV` similarity from `0.98`!).
  - Aligned `3:20` `OLV`/`ODV` to *treacherous wife* (locking `בָּגַד` back to *Treacherous Judah* in `3:7–11`).
  - Differentiated `H8047` `שַׁמָּה` in `ODV` (`2:15` *ruin*; `4:7` *scene of horror*) from `H8077` `שְׁמָמָה` (`4:27` *wasteland*), matching glossary #227–228.

---

## 3. Itemized Edits Applied (`95` Total)

- **`ch_01.json` (`21` edits):** `1:1` (`OLV`), `1:2` (`OLV`), `1:5` (`OAV`/`OLV`/`ODV`), `1:6` (`OLV`/`ODV`), `1:8` (`OLV`/`ODV`), `1:9` (`OLV`/`ODV`), `1:10` (`OLV`/`ODV`), `1:12` (`OLV`/`ODV`), `1:14` (`OLV`), `1:17` (`OLV`), `1:18` (`OLV`/`ODV`), `1:19` (`OLV`/`ODV`).
- **`ch_02.json` (`24` edits):** `2:2` (`OLV`), `2:3` (`OLV`/`ODV`), `2:4` (`OLV`/`ODV`), `2:6` (`OLV`), `2:13` (`OLV`/`ODV`), `2:15` (`ODV`), `2:18` (`OLV`/`ODV`), `2:19` (`OLV`/`ODV`), `2:20` (`OLV`), `2:21` (`OLV`), `2:22` (`OLV`/`ODV`), `2:26` (`OLV`), `2:27` (`OLV`), `2:28` (`OLV`), `2:32` (`OLV`), `2:34` (`OLV`/`ODV`), `2:37` (`OLV`).
- **`ch_03.json` (`25` edits):** `3:1` (`OLV`), `3:2` (`OLV`), `3:3` (`OLV`), `3:6` (`OAV`/`OLV`), `3:8` (`OAV`), `3:10` (`ODV`), `3:11` (`OAV`/`OLV`), `3:12` (`OAV`), `3:13` (`OLV`), `3:14` (`OLV`), `3:15` (`OLV`/`ODV`), `3:16` (`OLV`), `3:17` (`OLV`/`ODV`), `3:18` (`ODV`), `3:19` (`OLV`), `3:20` (`OLV`/`ODV`), `3:22` (`OLV`/`ODV`), `3:25` (`OLV`/`ODV`).
- **`ch_04.json` (`25` edits):** `4:2` (`OLV`), `4:3` (`OLV`/`ODV`), `4:4` (`OLV`/`ODV`), `4:6` (`OLV`), `4:7` (`OLV`/`ODV`), `4:8` (`OLV`), `4:10` (`OLV`), `4:11` (`OLV`), `4:13` (`OLV`), `4:14` (`OLV`), `4:15` (`OLV`), `4:19` (`OLV`), `4:20` (`OLV`), `4:22` (`OLV`), `4:23` (`OLV`), `4:24` (`OLV`), `4:25` (`OLV`), `4:26` (`OLV`), `4:27` (`OLV`), `4:28` (`OLV`), `4:30` (`OLV`), `4:31` (`OLV`).

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 1..4`):**
  - `CH 1: vv=19 | errs=0 | warns=0 | auditor_model=''`
  - `CH 2: vv=37 | errs=0 | warns=0 | auditor_model=''`
  - `CH 3: vv=25 | errs=0 | warns=0 | auditor_model=''`
  - `CH 4: vv=31 | errs=0 | warns=0 | auditor_model=''`
- **`verify_major_prophets.py JER` filtered to `ch 1..4`:**
  - `[ERR] JER 1: missing auditor_model`
  - `[ERR] JER 2: missing auditor_model`
  - `[ERR] JER 3: missing auditor_model`
  - `[ERR] JER 4: missing auditor_model`
  - `0` other errors, `0` warnings, `0` info flags.
- **Note on quote balance:** All `4` chapters show net `0` double-quote and single-quote balance across all tiers (`CH 2:18 OLV` `Euphrates’` is a sibilant possessive apostrophe, not an unmatched quote).
- **Greek NFC & punctuation:** `0` non-NFC sequences, `0` bare OXIA code points, `0` stray `.` after `;`/`·`.
- **Pass 2A preservation:** All `9/9` Pass 2A `exegetical_note` edits verified present verbatim.
