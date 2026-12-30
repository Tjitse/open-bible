# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 5–8

**Scope:** `json/ot/EZK/ch_05.json` – `ch_08.json` (`76` verses: `50` prose, `26` poetic [`7:2–27`])
**Governance:** `CHARTER.md` (v2.0) | `data\ot\EZK\brief_EZK.md` | `data\ot\glossary_major_prophets.json` | Prior Pass 2A: `exports\audit\OT_EZK_5_8_pass2a.md`
**`auditor_model`:** Preserved untouched as `""` on all four chapters (reserved for Pass 3).

---

## 1. Quantitative Verification Summary

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Verses audited (`ch 5–8`) | `76` | `76` (`ch 5`: 17, `ch 6`: 14, `ch 7`: 27, `ch 8`: 18) | PASS |
| Prose / Poetry split & `\n` parity | `50` prose / `26` poetic (`7:2–27`) | `50` prose / `26` poetic, exact `\n` line parity across all 3 tiers | PASS |
| Divine Name (`H3068` / `H3069`) | `29/29/29` (`10` compound) | `OAV YHWH=29` (`10` `Lord YHWH`), `OLV Yahweh=29` (`10` `Lord Yahweh`), `ODV Yahweh=29` (`10` `Sovereign Yahweh`), `0` `LORD` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `9` vocative | `9/9` (`son of man` lowercase in `OAV`/`OLV`, `mortal` in `ODV`; `0` `Son of Man`) | PASS |
| Pass 2A fixes preserved | `20/20` (+ `4/4` K/Q, `7:3–9` Swete notes) | `22/22` explicit assertions passed (incl. `5:11 OLV` `withdraw from you`, `6:13 ODV` `pleasing aroma`, `7:12` note `חָזוֹן`, `8:3` note `קָנָא`, `8:18 OAV` leading `And`) | PASS |
| Glossary & leitmotif locks | `100%` | `גִּלּוּלִים` (`detestable-idols`/`detestable idols`, matching #219 & book-wide EZK), `רֵיחַ נִיחֹחַ` (`pleasing aroma`, #128), `שְׁמָמָה` (`desolation`, #228), `שִׁקּוּץ` (`detestable`, #212), `תּוֹעֵבָה` (`abomination`/`detestable`, #136), `1:27`↔`8:2` (`gleam of electrum`/`glowing amber-gold`), `4:16`↔`5:16` (`staff of bread`), `5:11/7:4/7:9/8:18/9:10` unsparing refrain | PASS |
| Charter typography & hygiene | `0` violations | `0` ASCII quotes, chapter-level balanced curly quotes (`“ ”` / `‘ ’`), `0` `[...]` in `OLV`/`ODV`, `0` banned archaicisms, `0` contractions, `0` doubled words, `0` stray `*`/`_`/`->`, `0` meta-language, `100%` NFC Greek, `0` OXIA, `0` stray `.` after `;`/`·`, word ratio `[0.85, 4.20]` | PASS |
| **Total surgical tier edits applied** | — | **`86` verse-tier edits** across **`69` verses** (`ch 5`: 24, `ch 6`: 15, `ch 7`: 28, `ch 8`: 19) | DONE |

---

## 2. Clean-Room De-Echoing & Literary Craft Summary

### `ch_05.json` (`24` tier edits across `16` verses)
- **Major de-echoing:** `5:1` (`OLV`/`ODV`), `5:2` (`OLV`/`ODV`), `5:4` (`OLV`), `5:5` (`OLV`/`ODV` — broke verbatim 14-word ESV line *“I have set her in the center of the nations, with countries all around her”*), `5:6` (`OLV`), `5:7` (`OLV`), `5:8` (`OLV`), `5:9` (`OLV`/`ODV`), `5:10` (`OLV`/`ODV`), `5:12` (`OLV`/`ODV` — broke ESV *third-part* cadence), `5:13` (`OLV`), `5:14` (`OLV`), `5:15` (`OLV`), `5:17` (`OLV` — broke *rob you of your children*, kept `pass through you` distinct from `ODV` `sweep through you`).
- **Syntax, precision & glossary fixes:** `5:6 OAV` removed awkward doubled `in` (`and my statutes—they did not walk in them`); `5:4 ODV` tightened `a few` → `some` (`מֵהֶם`); `5:10 OLV` restored MT gender symmetry `fathers`/`sons` (vs `ODV` `parents`/`children`); `5:11 ODV` swapped `detestable idols and vile practices` → `vile idols and detestable practices` (preserving glossary #136); `5:16 OLV` smoothed parallel tense bump (`when I loose ... and pile ... and break`, aligned with `4:16` `staff of bread`).
- **Pass 2A lock preserved:** `5:11 OLV` keeps exact `I myself will withdraw from you;`.

### `ch_06.json` (`15` tier edits across `12` verses)
- **Major de-echoing:** `6:3` (`OLV`), `6:4` (`OLV`), `6:5` (`OLV`), `6:6` (`OLV`), `6:7` (`OLV` — broke ESV *“The slain shall fall in your midst”* while keeping locked recognition formula), `6:8` (`OLV`), `6:9` (`OLV`), `6:10` (`OLV`), `6:11` (`OLV`), `6:12` (`OLV`), `6:13` (`OLV` `flourishing tree`), `6:14` (`OLV`).
- **MT accuracy & grammar fixes:** `6:6 ODV` restored `וְיֶאְשְׁמוּ` (`ruined and condemned` instead of `ruined and smashed`, dropped `off the earth`); `6:7 ODV` corrected `all around you` → `right among you` (`בְּתוֹכְכֶם`); `6:13 ODV` corrected `burned pleasing aroma` → `sent up a pleasing aroma` (**preserving Pass 2A & glossary #128 lock `pleasing aroma`**).

### `ch_07.json` (`28` tier edits across `23` poetic verses)
- **Major de-echoing & poetic cadence (`7:2–27`, exact `\n` parity preserved):**
  - `7:2` (`OLV`/`ODV`) broke verbatim ESV *“An end! The end has come upon the four corners of the land”* → `‘An end! The end is here— / across the four corners of the land.` (`OLV`) and `‘The end! The end has arrived / across every corner of the land.` (`ODV`).
  - `7:6` (`OLV`/`ODV`) preserved `קֵץ...הַקֵּץ` / `הֵקִיץ` paronomasia (`It has stirred awake against you!` / `It has sprung awake against you!`).
  - `7:7` (`OLV`/`ODV`), `7:10` (`OLV`/`ODV` — dropped unattested `Your` before `doom`, kept `staff`/`rod`), `7:11` (`OLV`), `7:12` (`OLV`), `7:13` (`OLV`), `7:14` (`OLV`), `7:15` (`OLV`), `7:16` (`OLV`), `7:18` (`OLV` `gird themselves in sackcloth ... baldness upon every head`).
  - `7:19` (`OLV`) broke verbatim ESV *“their silver and their gold will not be able to deliver them”* → `their silver and gold hold no power to save them / in the day of Yahweh’s wrath`, retaining `stumbling block of their iniquity`.
  - `7:20` (`OLV`), `7:21` (`OLV`), `7:22` (`OLV` `avert my face`), `7:23` (`OLV` `Make ready the chain!`), `7:24` (`OLV`/`ODV` — trimmed unattested `leaders` in `ODV`), `7:25` (`OLV`), `7:26` (`OLV`), `7:27` (`OLV` restored glossary #228 `desolation` in `put on desolation like a robe`, breaking ESV *“wrapped in despair”*).
- **Parallelism locked:** `7:3`↔`7:8` (`by your ways / and lay upon you all your abominations`), `7:4`↔`7:9` (`My eye will not spare ...`).
- **Pass 2A locks preserved:** `7:12` note (`חָזוֹן`) and all `7:3–9` Swete `Eze` transposition notes untouched.

### `ch_08.json` (`19` tier edits across `18` verses)
- **Major de-echoing:** `8:1` (`OLV` date-formula cadence & `seated before me`), `8:2` (`OLV` fixed doubled `gleaming` and aligned `gleam of electrum` with `1:27`), `8:3` (`OLV` broke whole-verse ESV echo), `8:4` (`OLV`), `8:5` (`OLV`), `8:7` (`OLV`), `8:8` (`OLV`), `8:9` (`OLV`), `8:10` (`OLV` smooth singular agreement `was every likeness ... along with all the detestable idols`), `8:11` (`OLV`), `8:12` (`OLV`), `8:14` (`OLV` restored articular `the women sat, weeping for Tammuz`), `8:16` (`OLV` `bowing eastward in homage to the sun`), `8:17` (`OLV` `thrusting the branch to their nose!` / `ODV` `raising the branch right before their nose!`), `8:18` (`OLV` broke ESV *“I will act in wrath ...”*).
- **Escalating refrain locked:** `8:6`, `8:13`, `8:15` (`OLV`) unified as `Turn again, and you will see abominations even greater` (+ `than these` in `8:15`).
- **Pass 2A locks preserved:** `8:3` note (`קָנָא H7065`, no `קָנָא II`) and `8:18 OAV` leading `And` untouched.

---

## 3. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 5..8`):**
  - `ch 05`: `([], [])` — `0` errors, `0` warnings
  - `ch 06`: `([], [])` — `0` errors, `0` warnings
  - `ch 07`: `([], [])` — `0` errors, `0` warnings
  - `ch 08`: `([], [])` — `0` errors, `0` warnings
- **`verify_major_prophets.py EZK` (filtered to `ch 5..8`):**
  - `[ERR] EZK 5: missing auditor_model` *(expected — Pass 3 stamps)*
  - `[ERR] EZK 6: missing auditor_model` *(expected — Pass 3 stamps)*
  - `[ERR] EZK 7: missing auditor_model` *(expected — Pass 3 stamps)*
  - `[ERR] EZK 8: missing auditor_model` *(expected — Pass 3 stamps)*
  - Zero other errors or warnings on `ch 5–8`.
- **Charter v2.0 & Pass 2A lock check:** `vv=76` (`prose=50`, `poetry=26`), `DN={'OAV_YHWH': 29, 'OLV_Yahweh': 29, 'ODV_Yahweh': 29}` (`cmp=10/10/10`), `ben-adam=9/9/9`, `Pass 2A assertions=22/22 PASS`, `issues=0`.
