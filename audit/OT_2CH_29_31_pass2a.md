# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) 29–31

- **Scope:** `json/ot/2CH/ch_29.json`, `ch_30.json`, `ch_31.json` (`84` prose verses, `1,305` WLC tokens)
- **Governance:** `CHARTER.md` v2.0, `brief_2CH.md`, `glossary_historical.json`
- **Status:** **PASS — 24 surgical edits applied (`0` remaining defects)**; `auditor_model` intentionally left `""` for Pass 3.

---

## 1. Automated Gate Verification (Post-Edit)

| Gate | Target / Lock | Observed | Result |
|---|---|---|---|
| `export_bible.audit_ot_chapter` (`ch 29, 30, 31`) | `([], [])` on all 3 | `([], [])`, `([], [])`, `([], [])` | **PASS** |
| Verses / WLC tokens | `84` vv (`36 + 27 + 21`), `1,305` tok (`540 + 433 + 332`) | `84` vv, `1,305` tok | **PASS** |
| `H3068` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`) | `29=27, 30=19, 31=11` (`57` total; `0` `LORD`) | `29=27, 30=19, 31=11` (`57` total; `0` `LORD`) | **PASS** |
| `H430` / `H136` / `H3069` / `H3050` | `H430`: `29=5, 30=11, 31=6`; others `0` | Exact match (`0` `H136`/`H3069`/`H3050`) | **PASS** |
| Prose & Lineation | `84/84` `is_poetry: false`, `0` `\n` | `84/84` `is_poetry: false`, `0` `\n` | **PASS** |
| Swete `LXX-B` (`2Ch`) CSV parity & note citations | `84/84` aligned; `0` mis-cited Greek | `0` CSV mismatches; `0` Greek citation mismatches | **PASS** |
| Ketiv/Qere coverage (`6` vv / `6` pairs) | Primary text follows *Qere*; notes cite both | `6/6` verified (`29:8, 13, 14, 28; 31:12, 13`) | **PASS** |
| Qumran / DSS Bound (`4Q118` / `4QChr`, *DJD XVI*) | Extant **only** at `29:1–3`; `0` outside | Cited only at `29:1, 2, 3`; **`0` outside `29:1–3`** | **PASS** |
| Quotes, brackets, markdown & meta-language | `0` ASCII, balanced curly, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` internal meta | **`0` errors** across all 84 vv | **PASS** |
| `auditor_model` field | Leave `""` for Pass 3 | `""` on `ch_29`, `ch_30`, `ch_31` | **PASS** |

---

## 2. Verified Key Locks & Special WLC Notes

- **Masoretic *Ketiv/Qere* (`6` vv / `6` pairs):**
  - `29:8` (`לזועה` / `לְזַעֲוָה`), `29:13` (`ויעואל` / `וִיעִיאֵל`), `29:14` (`יחואל` / `יְחִיאֵל`), `29:28` (`מחצצרים` / `מַחְצְרִים`, Yathir reading), `31:12` (`כונניהו` / `כָּנַנְיָהוּ`, Yathir reading), `31:13` (`כונניהו` / `כָּנַנְיָהוּ`). All follow *Qere* in main tiers and cite both forms in `exegetical_note`.
- **Lexical Traps:**
  - `29:23` `H8163` (`שְׂעִירֵי`): literal **`male goats`** in all 3 tiers (`0` *goat-demons* / *satyrs*).
  - `29:21, 22, 32` `H352` (`אַיִל`): **`rams`** in all 3 tiers (`0` *leaders*).
  - `29:25` `H5035` (`נֵבֶל`): **`harps`** in all 3 tiers (`0` *skin-bottle*).
- **Special WLC XML Notes:**
  - `30:3` (`exegesis` + `n="c"`): Clean public prose explaining the divided word `לְמַ דַּי` (confirmed true Hebrew *hapax legomenon*; the only other consonantal `למדי` hits in WLC are Aramaic `Dan 5:28; 6:16` and `Jer 13:23` `לִמֻּדֵי`) and the minor accent reading on `נֶאֶסְפוּ`.
  - `31:1` (`n="p"`): Clean public prose noting the minor punctuation variation on `יִשְׂרָאֵל`.
  - `29:28` & `31:12` (`n="y"`): Tightened wording to distinguish the consonantal Yathir spelling in Codex Leningradensis from its adoption as a *Qere* alongside Dothan and BHS.
- **`4Q118` (`4QChr`, *DJD XVI*):** Properly bounded strictly to `29:1–3` (concluding `2CH 28:27–29:3`); zero Qumran/DSS references anywhere in `29:4–31:21`.

---

## 3. Itemized Surgical Edits Applied (`24` Edits)

### `ch_29.json` (`11` edits)
1. **`29:8` (`exegetical_note`):** Removed meta-language `primary tiers follow Qere.` → `the main text follows the Qere.`
2. **`29:12` (`exegetical_note`):** Tightened `LXX-B` genealogy note (`and conflating Joah and Eden` → `omitting the first Joah, and turning ‘son of Joah’ into οὗτοι υἱοὶ Ἰωαχά`, matching Swete verbatim).
3. **`29:13` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`
4. **`29:14` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`
5. **`29:17` (`literary`):** Recast ESV-adjacent cadence while keeping the exact 8+8-day Nisan 1–16 timetable.
6. **`29:19` (`literary`):** Recast ESV-adjacent wording (`Moreover, all the vessels that King Ahaz discarded... we have restored and consecrated, and behold...` → `And all the vessels that King Ahaz cast aside... we have readied and consecrated; look, they stand...`).
7. **`29:28` (`literary` + `exegetical_note`):** Broke verbatim ESV-echo (`The whole assembly worshiped, and the singers sang, and the trumpeters sounded; all this continued until the burnt offering was finished.` → `All the assembly bowed in worship while the singers sang and the trumpets sounded, continuing together until the burnt offering came to its close.`); tightened `n="y"` Yathir phrasing and removed `primary tiers`.
8. **`29:29` (`literary`):** Restored exact `כָּרַע` nuance (`bowed down` → `knelt down`).
9. **`29:33` (`literary`):** Fixed `צֹאן` (`H6629`) narrowing (`three thousand sheep.` → `three thousand sheep and goats.`).
10. **`29:35` (`literary`):** Recast ESV-adjacent phrasing while keeping `fat portions`, `peace offerings`, and `libations`.
11. **`29:36` (`literary`):** Recast ESV-adjacent phrasing (`for the thing came about suddenly` → `for the entire renewal had unfolded so swiftly`).

### `ch_30.json` (`9` edits)
12. **`30:5` (`exegetical_note`):** `primary tiers preserve` → `the main translation preserves`.
13. **`30:8` (`literary`):** Recast ESV-adjacent phrasing while preserving `stiffen your necks` (`אַל־תַּקְשׁוּ עָרְפְּכֶם`) and `turn back` (`וְיָשֹׁב`).
14. **`30:10` (`literary`):** Recast `laughed them to scorn` → `jeered at them` (`מַשְׂחִיקִים`).
15. **`30:18` (`literary`):** Recast distinctive ESV echo `otherwise than as prescribed` → `contrary to what was written` (`בְּלֹא כַכָּתוּב`).
16. **`30:19` (`literary`):** Recast distinctive ESV echo `even though not according to the sanctuary’s rules of cleanness` → `though he lacks the purification required of the sanctuary`.
17. **`30:22` (`literary`):** Recast ESV-adjacent wording, preserving the literal Hebrew idiom `spoke to the heart of` (`דִּבֶּר עַל־לֵב`).
18. **`30:24` (`literary`):** Fixed `צֹאן` (`H6629`) narrowing (`seven thousand sheep` / `ten thousand sheep` → `sheep and goats` both times).
19. **`30:26` (`literary`):** Restored literal `יְמֵי` (`time of Solomon` → `days of Solomon`) and tightened clause rhythm.
20. **`30:27` (`literary`):** Recast ESV-adjacent `his holy habitation in heaven` → `his holy dwelling place in the heavens` (preserving plural `שָׁמָיִם`).

### `ch_31.json` (`4` edits)
21. **`31:1` (`literary`):** Recast `until they had made an end of them all` → `until nothing of them remained` (`עַד־לְכַלֵּה`).
22. **`31:12` (`exegetical_note`):** Tightened `n="y"` Yathir phrasing and removed `primary tiers`.
23. **`31:13` (`exegetical_note`):** `primary tiers follow Qere.` → `the main text follows the Qere.`
24. **`31:16` (`literary`):** Recast ESV-adjacent phrasing for crisp, original rhythm while retaining `three years old and upward`, `daily allotment`, `service`, `watch`, and `division`.

---

## 4. Files Modified / Created
- `json/ot/2CH/ch_29.json`
- `json/ot/2CH/ch_30.json`
- `json/ot/2CH/ch_31.json`
- `audit/OT_2CH_29_31_pass2a.md`
