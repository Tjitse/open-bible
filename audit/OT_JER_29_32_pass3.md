# Pass 3 Audit Report — Jeremiah (`JER`) 29–32

- **Scope:** `json/ot/JER/ch_29.json` – `ch_32.json` (`4` chapters, `140` verses, `2,247` WLC tokens)
- **Pass Focus:** Two-Stage Blind Back-Translation Auditing, Final Fidelity & Hygiene Verification, and Final Certification Stamp
- **Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`, prior Pass 2A (`OT_JER_29_32_pass2a.md`), and Pass 2B (`OT_JER_29_32_pass2b.md`) reports
- **`auditor_model` Stamp (all `4/4` chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Strict Blind English-Only Read (`140` Verses)

All `140` verses (`420` rendered English strings across `OAV`, `OLV`, `ODV`) were printed and read in strict isolation **prior to opening** any Hebrew/Greek source file, `Jer.xml`, Swete CSV, `brief_JER.md`, `glossary_major_prophets.json`, or prior Pass 2A/2B audit reports.

### Key Blind Flags Logged (Triage Summary)
| Ref | Tier(s) | Blind Reading Snag | Stage 2 Disposition |
|---|---|---|---|
| **`30:8`** | `ODV` | Mid-sentence pronoun jump (`your neck ... your chains; ... force them into slavery`) before `30:9` (`Instead, they will serve...`) | **EDITED (`ODV`)** — smoothed to `their necks ... their chains; ... force them` (mirrors `LXX Jer.37:8` & `30:9`; `OAV`/`OLV` stay locked to MT `3ms`/`2ms`/`2ms`/`3ms`, preserving Pass 2A `OLV` edit!) |
| **`31:18`** | `ODV` | **Direct contradiction** between `OLV` (`never broken to the yoke`) and `ODV` (`broken to the yoke`) | **EDITED (`ODV`)** — **dropped negation `לֹא`!** Repaired to `untrained for the yoke` (`MT כְּעֵגֶל לֹא לֻמָּד`) |
| **`31:22`** | `OLV` | Tense mismatch: `OLV` present `surrounds` vs. `OAV`/`ODV` future (`will encompass` / `will shelter and protect`) | **EDITED (`OLV`)** — restored Polel imperfect future `a woman will surround a man` (`MT תְּסוֹבֵב`) |
| **`31:36`** | `ODV` | Dropped duration phrase (`all the days` / `for all time`) present in `OAV`/`OLV` | **EDITED (`ODV`)** — restored `כָּל־הַיָּמִים` via `stop being a nation in my sight forever!` (zero ESV/NIV echo) |
| **`32:20`** | `OLV` | Borderline KJV-era archaism `wrought` (`You wrought signs and wonders...`) | **EDITED (`OLV`)** — replaced with crisp MT-exact `You set signs and wonders...` (`MT שַׂמְתָּ`) |
| `29:2` | `OLV` | `had departed` sounds softer than `ODV` `had been deported` | Verified clean — exact to MT `צֵאת` (`going out`) |
| `29:8` | `OLV`/`ODV` | `encourage them to dream` supplies `them` | Verified clean — accurate causative sense of Hiphil `מַחְלְמִים` |
| `29:11` | `OAV`/`OLV`/`ODV` | Check `a future and a hope` echo & exilic horizon | Verified clean — preserves MT hendiadys `אַחֲרִית וְתִקְוָה`; surrounding clauses de-echoed in Pass 2B; note anchors corporate exilic address |
| `29:19` | All | Abrupt shift `they did not listen ... yet you did not listen` | Verified clean — mirrors exact MT shift (`שָׁמְעוּ` → `שְׁמַעְתֶּם`), noted in `exegetical_note` |
| `29:21` | All | `Nebuchadrezzar` vs. `Nebuchadnezzar` (`29:1, 3`) | Verified clean — mirrors exact MT orthography (`נְבוּכַדְרֶאצַּר` vs. `נְבוּכַדְנֶאצַּר`), noted |
| `29:26` | `OAV` | Plural `officers [overseer]` for singular priest | Verified clean — mirrors MT plural `פְּקִדִים` (`H6496`), noted |
| `29:28` | `OAV` | Telegraphic `Long [is] it!` | Verified clean — exact literal MT `אֲרֻכָּה הִיא` |
| `30:3` | All | Double attribution (`declaration of YHWH ... says YHWH`) | Verified clean — exact MT (`נְאֻם־יְהוָה ... אָמַר יְהוָה`) |
| `30:7` | All | `Alas! So great is that day ... season of anguish` | Verified clean — crisp, solemn, faithful to `הוֹי / גָּדוֹל / עֵת־צָרָה` |
| `30:18` | `OLV` | `citadel will sit upon its ordained ground` | Verified clean — vivid rendering of MT `יֵשֵׁב`, breaks commercial echo |
| `31:2` | `OAV` | `going to give-rest-to him, Israel!` | Verified clean — literal MT infinitive-abs. + inf.-const. syntax |
| `31:3` | All | `to me` (`OAV`) / `to him` (`OLV`) / `to them` (`ODV`) | Verified clean — intentional MT `לִי` vs. `LXX Jer.38:3` `αὐτῷ` smoothing, documented in `exegetical_note` |
| `31:12` | `OAV` | `not again languish anymore` | Verified clean — mirrors literal MT `לֹא־יוֹסִיפוּ לְדַאֲבָה עוֹד` |
| `31:15` | All | Rachel lament (`she will not accept comfort ... for they are gone`) | Verified clean — faithful, poetic, zero KJV/ESV echo; `Matt 2:18` `SR-GNT` verified |
| `31:25` | All | Past (`OAV`) / present (`OLV`) / future (`ODV`) | Verified clean — prophetic perfects `הִרְוֵיתִי ... מִלֵּאתִי` |
| `31:31–34` | All | **New Covenant** elevation, `law`/`instruction`, `31:34` `one ... another` | Verified clean — elevated prose (`is_poetry: false`), `new covenant` locked, Pass 2A `31:34` note intact |
| `31:35–37` | All | Cosmic oath (`fixed-ordinances`, `only if ... would I`) | Verified clean (with `31:36 ODV` edit above); `LXX Jer.38:35–37` reordering accurate |
| `32:5` | All | Space in `’ ”` nested closing quotation | Verified project convention (`60×` across `JER 21–32+`); left untouched |
| `32:12` | `OAV` | `my uncle’s-son` vs. `son of my uncle` (`32:8–9`) | Verified clean — MT writes abbreviated `דֹּדִי`, documented in note |
| `32:17, 25` | All | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Verified clean — exact `H136+H3069` Charter lock |
| `32:36` | `OLV`/`ODV` | `It is being handed over` vs. `OAV` `has been given` | Verified clean — captures ongoing siege prophetic-perfect perspective (`cf. 32:24–25`) |
| `32:38–41` | All | Bilateral covenant, `one heart and one way`, `everlasting covenant`, Shema-reversal love | Verified clean — crisp, unambiguous, zero echoes; Pass 2A `32:41` note intact |

---

## 2. Stage 2 — Itemized Surgical Edits Applied (`5` Edits across `3` Files)

| # | File / Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_30.json` (`JER 30:8`) | `dynamic` | `I will smash the yoke from your neck and tear off your chains; foreigners will no longer force them into slavery.` | `I will smash the yoke from their necks and tear off their chains; foreigners will no longer force them into slavery.` | Resolves jarring mid-sentence `your → them` jump before `30:9` (`they/their`); aligns with `Swete LXX Jer.37:8` (`3mp`). `OAV`/`OLV` remain locked to MT (`30:8 OLV` Pass 2A edit intact). |
| 2 | `ch_31.json` (`JER 31:18`) | `dynamic` | `like a stubborn calf broken to the yoke.` | `like a stubborn calf untrained for the yoke.` | **MT `כְּעֵגֶל לֹא לֻמָּד`:** restores dropped negation `לֹא` (`not trained`). Eliminates contradiction with `OAV`/`OLV`. |
| 3 | `ch_31.json` (`JER 31:22`) | `literary` | `a woman surrounds a man.` | `a woman will surround a man.` | **MT `תְּסוֹבֵב` (Polel imperfect `HVmi3fs`):** restores prophetic future tense matching `OAV`/`ODV` while preserving Pass 2B’s crisp lexical choice. |
| 4 | `ch_31.json` (`JER 31:36`) | `dynamic` | `would the descendants of Israel ever cease to be a nation in my sight!”` | `would the descendants of Israel stop being a nation in my sight forever!”` | **MT `כָּל־הַיָּמִים`:** restores omitted duration phrase (`all the days` / `forever`) without echoing ESV/NIV `cease from being a nation before me forever`. |
| 5 | `ch_32.json` (`JER 32:20`) | `literary` | `You wrought signs and wonders in Egypt’s land—` | `You set signs and wonders in Egypt’s land—` | Removes KJV-era archaism `wrought` (flagged in both Stage 1 blind read and automated archaism sweep); `set` matches **MT `שַׂמְתָּ` (`שׂוּם`)** directly. |

*(`ch_29.json` required `0` textual edits — `100%` clean on blind read and source check.)*

---

## 3. Pass 2A Locks, Quantitative Parity & Typography Audit

| Metric | Verified Result | Status |
|---|---|---|
| Chapters / Verses | `4` ch / `140` vv (`29`: `32`, `30`: `24`, `31`: `40`, `32`: `44`) | Exact |
| Poetry / Prose | `42` poetry / `98` prose (`29`: `0/32`, `30`: `18/6`, `31`: `24/16`, `32`: `0/44`) | Exact |
| `\n` line-break parity | `140 / 140` vv exact across `OAV`/`OLV`/`ODV` | Exact |
| Divine Name (`H3068` + `H3069`) | `94 / 94 / 94` (`YHWH` / `Yahweh` / `Yahweh`), `0` all-caps `LORD` | Exact |
| `H136+H3069` compounds (`32:17, 25`) | `2 / 2 / 2` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | Exact |
| `H6635` (`צְבָאוֹת`) | `11 / 11 / 11` (`of hosts` / `of hosts` / `of armies`) | Exact |
| Ketiv/Qere documented | `11 / 11` (`29:14, 18, 23; 31:21, 38, 39, 40; 32:1, 4, 23, 35`) | Exact |
| Pass 2A surgical edits intact | **`4 / 4` confirmed:** `30:8 OLV` (`break his yoke from off your neck`), `31:34 NOTE` (`v. 12 SR-GNT: Ὅτι ἵλεως`), `32:23 NOTE` (`קָרָא II H7122, by-form of קָרָה H7136`), `32:41 NOTE` (`טוֹב I H2895`) | Exact |
| Typography & hygiene | `0` ASCII quotes, `100%` balanced curly double & single quotes (excluding possessives), `0` `[...]` / contractions / banned archaicisms in `OLV`/`ODV`, `0` doubled words, `0` double spaces, `0` stray `*`/`_`/`->`, `0` non-NFC, `0` bare OXIA, `0` `leprosy`/`leper` terms, `0` identical tier pairs | Clean |

---

## 4. Final Certification Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (`ch 29..32`):**
  - `ch_29: ([], []) | stamp_ok=True | vv=32`
  - `ch_30: ([], []) | stamp_ok=True | vv=24`
  - `ch_31: ([], []) | stamp_ok=True | vv=40`
  - `ch_32: ([], []) | stamp_ok=True | vv=44`
- **`verify_major_prophets.verify_book("JER")` filtered to `ch 29..32`:**
  - `issues: 0 -> []`
  - `warnings: 0 -> []`
  - `info: 0 -> []`
- **Certification Stamp Verified (`4/4` files):**
  - `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

**Status: `JER 29–32` CERTIFIED COMPLETE — 0 errors, 0 warnings, 0 info flags.**
