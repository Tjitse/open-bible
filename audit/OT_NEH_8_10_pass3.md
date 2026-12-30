# Pass 3 Two-Stage Blind Back-Translation Audit — Nehemiah (`NEH`) 8–10

- **Scope:** `NEH 8` (`18` vv, `357` WLC tokens), `NEH 9` (`37` vv, `656` WLC tokens), `NEH 10` (`40` vv, `341` WLC tokens) — **`95` prose verses, `1,354` WLC tokens** (Batch `B3`).
- **Governance:** `CHARTER.md` v2.0; clean-room verification against MT/WLC (`data/ot/NEH/ch_08..10.json`), `brief_NEH.md`, `data/ot/glossary_historical.json`, and raw Swete `LXX-B` (`sources/LXX-Swete-1930/`).
- **Auditor Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_08.json`, `ch_09.json`, and `ch_10.json`.
- **Final Gate:** `export_bible.audit_ot_chapter` → `NEH 8: ([], [])`, `NEH 9: ([], [])`, `NEH 10: ([], [])`.

---

## Stage 1 — Blind Back-Translation Summary (Pre-Source Inspection)

Read strictly from English `analytical`, `literary`, and `dynamic` strings only (no source Hebrew, Swete LXX, or `exegetical_note` consulted during Stage 1):

1. **Ezra’s Torah Reading & Sukkot (`8:1–18`):** Smooth, faithful narrative arc from the Tishri 1 Water Gate assembly (`8:1–3`), elevated platform and 13 attendants (`8:4`, 6 right / 7 left), opening blessing and double “Amen, Amen” (`8:5–6`), 13 named Levites instructing (`8:7`), clear exposition and congregational understanding (`8:8`), Nehemiah/Ezra/Levites comforting the weeping crowd (`8:9–12`), Tishri 2 discovery of the seventh-month festival (`8:13–15`), and nationwide shelter-building climaxing in the eighth-day solemn assembly (`8:16–18`). Zero `LORD`, zero `behold`, zero `shall`/contractions/single `[...]` in `OLV`/`ODV`, zero straight ASCII quotes.
2. **Levitical Penitential Prayer (`9:1–37`):** Continuous liturgical prose opening quote in `9:5` (`“Arise...`) cleanly balanced by closing quote in `9:37` (`...great distress.”`), with nested single quotes in `9:18` (`‘This is your God...’`). Narrative sequence faithfully tracks creation (`9:6`), Abram/Abraham (`9:7–8`), Exodus/Red Sea (`9:9–12`), Sinai (`9:13–14`), wilderness mercy and golden calf (`9:15–21`), conquest (`9:22–25`), Judges-era rebellion and prophetic warnings (`9:26–31`), present plea and vindication of God’s justice (`9:32–35`), and the stark vassalage climax (`9:36–37`). One blind-back-translation flag surfaced at **`9:28` (`OLV`)**, where `“Again and again they turned and cried to you... many times.”` doubled iterative nuance.
3. **Sealed Covenant Signatories & Vows (`10:1–40`):** Clean binding-agreement intro (`10:1`), 84 signatories (`10:2–28`: 2 civil, 21 priests, 17 Levites, 44 lay heads), community adhesion under oath/curse (`10:29–30`), and concrete stipulations: intermarriage (`10:31`), Sabbath trade and sabbatical-year release (`10:32`), one-third shekel annual temple levy (`10:33–34`), wood offering (`10:35`), firstfruits and firstborn (`10:36–37`), coarse meal/contributions/tithes (`10:38–39`), and final vow not to forsake/neglect the house of God (`10:40`). All 22 short three-name verses read crisply.

---

## Stage 2 — Source Comparison, Locks & Apparatus Verification

| Gate / Lock | Verified Result | Status |
|---|---|---|
| `H3068` (`YHWH` / `Yahweh`) | `ch 8`: `6/6/6` (`vv. 1, 6 [2×], 9, 10, 14`); `ch 9`: `6/6/6` (`vv. 3 [2×], 4, 5, 6, 7`); `ch 10`: `3/3/3` (`vv. 30, 35, 36`). **`0` all-caps `LORD`.** | PASS |
| `H430` (`אֱלֹהִים`) | `ch 8`: `5` (`6, 8, 9, 16, 18`); `ch 9`: `7` (`3 [2×], 4, 5, 7, 18, 32`); `ch 10`: `12` (`29, 30 [2×], 33, 34, 35 [2×], 37 [2×], 38, 39, 40`). | PASS |
| `H136` (`אֲדֹנָי`) | `8:10` (`לַאֲדֹנֵינוּ` → *our Lord* across all 3 tiers); `10:30` (`יְהוָה אֲדֹנֵינוּ` → *YHWH our Lord* [`OAV`] / *Yahweh our Lord* [`OLV`/`ODV`]). `ch 9`: `0`. | PASS |
| Poetry / Newline Lock | `95/95` strictly `is_poetry: false`; `0` `\n` across all tiers (incl. `9:5–37`). | PASS |
| Masoretic *Ketiv/Qere* (`3/3`) | `9:6` (`את` / **`אַתָּה`**), `9:17` (`וחסד` / **`חֶסֶד`** Yathir), `10:20` (`נובי` / **`נֵיבָי`**). All 3 primary tiers follow *Qere*; all 3 notes cite both `Ketiv` and `Qere`. | PASS |
| Crux & Lexical Locks | `8:8` **`מְפֹרָשׁ`** (*clearly [distinctly]* / *clearly, explaining its meaning* + note on Aramaic *Targum* nuance); `8:10` *joy of Yahweh is your stronghold*; `8:14–17` `ODV` *temporary shelters / shelters*; `9:17` *slow to anger* & *abounding in steadfast love* (`OLV`) / *overflowing with unfailing love* (`ODV`); `9:18` `אַף כִּי` (*Even when*); `9:26` pausal `בָּךְ` rendered masculine `2ms` (`against you`); `9:28` `וַיִּרְדּוּ` (`H7287`, *rule over*, avoiding OSHB *scrape out* trap). | PASS |
| Zone 3 Swete `LXX-B` Shift | Directly verified against `sources/LXX-Swete-1930/`. `10:1` correctly maps to `EV 9:38` / `Swete 2 Esdras 19:38` (`καὶ ἐν πᾶσι τούτοις...`); `10:2–40` carry exact `20:(n−1)` references; `10:12` correctly documents the genuine `LXX-B` omission at empty `Swete 20:11`. All Greek citations match `LXX-B` (differences limited to citation-form acute vs. contextual grave accents). | PASS |
| Short Verses (`<= 4` tok) | All `22` three-token verses (`10:3–8, 12–14, 16–28`) sit strictly inside `[1.00, 1.33]` (within `[0.85, 4.20]`). | PASS |
| Qumran / DSS Anti-Forgery | **`0` DSS/Qumran/4Q/Schøyen citations** across all 95 notes and pericopes. | PASS |
| Public Note Hygiene & Quotes | `0` internal filenames, raw XML/OSHB tags, `Sp2fs`/`HTa`, meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`), straight ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, or doubled words. Chapter-level curly quotes 100% balanced (`ch 8`: `5/5`, `ch 9`: `1/1` with `1/1` nested single quote, `ch 10`: `0/0`). | PASS |

### Spot-Checked Source Details
- `9:5` `וּמְרוֹמַם` verified `Polal-PassPtc-msa` (`H7311`); `9:14` `הוֹדַעַתָ` verified with *patach* (`U+05B7`) under *ayin* and lenited *tav*; `9:17` `אֱלוֹהַּ` (`H433`), `סְלִיחוֹת` (`H5547`), `בְּמִרְיָם` (`H4805`); `9:27` `וַיָּצֵרוּ` (`H3334`); `10:2–28` signatory arithmetic verified `2 + 21 + 17 + 44 = 84`; every Strong’s `H`-number cited in all 95 `exegetical_note` entries occurs in its verse’s WLC tokens (`0` mismatches).
- Chapter overview counts in `8:1`, `9:1`, and `10:1` (`tokens`, `is_paragraph_start`, `H3068`, `H430`, `H136`, `K/Q`) verified exact.

---

## Surgical Edits Applied

1. **`NEH 9:28` (`literary`):** Tightened `“Again and again they turned and cried to you; you heard from heaven and rescued them in your compassion many times.”` → `“Then they turned back and cried to you; you heard from heaven and rescued them in your compassion many times.”` Eliminates redundant doubling of `רַבּוֹת עִתִּים` (*many times*) and faithfully reflects sequential `וַיָּשׁוּבוּ וַיִּזְעָקוּךָ`.
2. **`NEH 9:34` (`exegetical_note`):** Refined `(omitting the prophets, who had faithfully delivered God’s warnings!).` → `(omitting ‘our prophets,’ who had faithfully delivered God’s warnings, and ‘all your people’).` Makes the contrast with the six-tier roster of `9:32` completely exact.
3. **Auditor Stamps (`ch_08.json`, `ch_09.json`, `ch_10.json`):** Updated `auditor_model` to `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`.

*No files outside `translations/ot/NEH/ch_08..10.json` and this report were modified.*
