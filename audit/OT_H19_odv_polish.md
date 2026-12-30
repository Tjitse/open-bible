# OT Batch H19 — `ODV` (`dynamic`) Polish Audit: 2 Chronicles 1–12

- **Scope:** `json/ot/2CH/ch_01.json` through `ch_12.json` (`12` chapters, `259` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2CH\ch_01.json`–`ch_12.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_12.json`:

| State | SHA-256 |
|---|---|
| **Before** | `7346fd1a450809864bcdf270a18b0f441d072c8b86310898c5c109fdb737df43` |
| **After** | `7346fd1a450809864bcdf270a18b0f441d072c8b86310898c5c109fdb737df43` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 18 | 480 | 497 | 428 | -10.8% | -13.9% | 2 → 0 | 5 → 0 | 5 → 0 | 0 | 0 | 1.06–2.00 | 0 / 0 |
| 2 | 17 | 554 | 586 | 504 | -9.0% | -14.0% | 0 → 0 | 1 → 0 | 6 → 0 | 0 | 0 | 1.23–2.44 | 0 / 0 |
| 3 | 17 | 428 | 443 | 365 | -14.7% | -17.6% | 1 → 0 | 1 → 0 | 3 → 0 | 0 | 0 | 1.24–2.33 | 0 / 0 |
| 4 | 22 | 513 | 540 | 408 | -20.5% | -24.4% | 4 → 0 | 3 → 0 | 2 → 0 | 0 | 0 | 0.91–1.92 | 0 / 0 |
| 5 | 14 | 444 | 431 | 338 | -23.9% | -21.6% | 3 → 0 | 4 → 0 | 6 → 0 | 0 | 0 | 1.14–1.64 | 0 / 0 |
| 6 | 42 | 1,338 | 1,250 | 1,035 | -22.6% | -17.2% | 4 → 0 | 17 → 0 | 13 → 0 | 0 | 0 | 0.96–2.00 | 0 / 0 |
| 7 | 22 | 693 | 694 | 558 | -19.5% | -19.6% | 1 → 0 | 3 → 0 | 7 → 0 | 0 | 0 | 0.93–1.89 | 0 / 0 |
| 8 | 18 | 492 | 461 | 352 | -28.5% | -23.6% | 1 → 0 | 7 → 0 | 4 → 0 | 0 | 0 | 0.92–1.80 | 0 / 0 |
| 9 | 31 | 847 | 842 | 668 | -21.1% | -20.7% | 1 → 0 | 1 → 0 | 3 → 0 | 0 | 0 | 0.93–1.68 | 0 / 0 |
| 10 | 19 | 529 | 502 | 399 | -24.6% | -20.5% | 1 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 0.94–1.65 | 0 / 0 |
| 11 | 23 | 457 | 466 | 383 | -16.2% | -17.8% | 0 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 0.88–2.00 | 0 / 0 |
| 12 | 16 | 452 | 454 | 358 | -20.8% | -21.1% | 0 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 0.89–2.67 | 0 / 0 |
| **TOT** | **259** | **7,227** | **7,166** | **5,796** | **-19.8%** | **-19.1%** | **18 → 0** | **48 → 0** | **55 → 0** | **0** | **0** | **0.88–2.67** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **2CH 1:11** (44w em-dash-heavy divine speech split into crisp, dignified sentences; uncontracted):
  - **Before:** “God said to Solomon, “Because this was truly what you wanted in your heart—not wealth, property, or prestige, nor the death of your enemies, nor even a long life, but wisdom and knowledge to govern my people, whom I have placed under your rule—”
  - **After:** “God replied to Solomon, “Because this was in your heart, you did not ask for wealth, possessions, or honor. You did not ask for your enemies’ death or a long life. Instead, you asked for wisdom and knowledge to govern my people, over whom I made you king.”

- **2CH 2:3** (63w run-on sentence broken into five crisp liturgical sentences; all 2 `Yahweh` tokens preserved):
  - **Before:** “I am now preparing to build a temple for the name of Yahweh my God and dedicate it to him—a place for burning fragrant incense before him, for setting out the continual bread of the Presence, and for offering burnt offerings every morning and evening, as well as on the Sabbaths, the new moon festivals, and the appointed feasts of Yahweh our God. This is a permanent obligation for Israel.”
  - **After:** “I am preparing to build a temple for the name of Yahweh my God and dedicate it to him. Fragrant incense will burn before him there. The bread of the Presence will be set out continually. Morning and evening burnt offerings will be offered, along with those for Sabbaths, New Moons, and the appointed feasts of Yahweh our God. This is a lasting decree for Israel.”

- **2CH 4:22** (39w semicolon list tightened; `inner sanctuary` / `main hall` architectural parity kept):
  - **Before:** “the wick trimmers, sprinkling bowls, incense ladles, and firepans of pure gold; and as for the Temple doorways, both the inner doors leading into the Most Holy Place and the doors of the main hall were overlaid with gold.”
  - **After:** “and the snuffers, sprinkling bowls, dishes, and firepans of pure gold. The temple’s inner doors to the Most Holy Place and the main hall doors were also gold.”

- **2CH 5:13** (33w liturgical climax tightened; semicolon, em-dash, and stiff `For ` removed; all 3 `Yahweh` occurrences retained):
  - **Before:** “the trumpeters and singers performed as one, sending up a single melody of praise and thanksgiving to Yahweh. As their music swelled with trumpets, cymbals, and every instrument of song in praise to Yahweh—“For he is good; his unfailing love endures forever”—the temple, the temple of Yahweh, filled with a cloud,”
  - **After:** “The trumpeters and singers sounded as one, praising and thanking Yahweh. As music rose with trumpets, cymbals, and song to praise Yahweh, “He is good. His unfailing love endures forever,” a cloud filled Yahweh’s temple.”

- **2CH 6:16** (54w prayer sentence split; gendered Hebrew `אִישׁ` → `a man` and `בָנֶיךָ` → `your sons` restored per Charter §4.2):
  - **Before:** “Now, Yahweh, God of Israel, continue to keep the promise you gave your servant, my father David, when you said, ‘You will never lack a descendant sitting before me on the throne of Israel, provided your descendants watch how they live and walk according to my law, just as you have walked before me.’”
  - **After:** “Now, Yahweh, God of Israel, keep your promise to your servant, my father David. You said, ‘You will never lack a man sitting before me on Israel’s throne. Only let your sons guard their way, walking in my law as you walked before me.’”

- **2CH 6:41** (locked poetry, 4 lines / 3 `\n` preserved verbatim; uncontracted liturgical cadence):
  - **Before:** “Now rise up, Yahweh God, and enter your place of rest,\nyou together with your mighty ark.\nDress your priests, Yahweh God, in salvation,\nand fill your loyal people with joy over your goodness.”
  - **After:** “Now arise, Yahweh God, to your resting place,\nyou and the ark of your might.\nClothe your priests, Yahweh God, with salvation,\nand let your faithful ones rejoice in goodness.”

- **2CH 7:14** (dignified divine covenant promise split crisply without disturbing conditional syntax):
  - **Before:** “if my people who bear my name humble themselves, pray, seek my face, and turn back from their wicked ways, then I will listen from heaven, forgive their sin, and heal their land.”
  - **After:** “if my people who bear my name humble themselves and pray, if they seek my face and turn from their wicked ways, then I will hear from heaven. I will forgive their sin and heal their land.”

- **2CH 9:4** (43w sentence split cleanly; filler `utterly` trimmed):
  - **Before:** “the fare served at his table, the seating of his officials, the poised service and livery of his attendants, his cupbearers and their garments, and the grand walkway by which he went up to the temple of Yahweh, she was left utterly breathless.”
  - **After:** “his table’s food, his officials’ seating, and the service and dress of his attendants, she marveled. Seeing his cupbearers, their attire, and his stairway up to Yahweh’s temple took her breath away.”

- **2CH 10:11** (conversational human dialogue with natural curly-apostrophe `’` contractions):
  - **Before:** “My father loaded you down with a heavy yoke, and I will make your yoke even heavier. My father beat you with whips, and I will flog you with scorpions!’””
  - **After:** “My father laid a heavy yoke on you, and I’ll make it heavier. My father beat you with whips, and I’ll whip you with scorpions!’””

- **2CH 11:4** (explicit gendered `אֲחֵיכֶם` → `your brothers` and `אִישׁ` → `Every man` restored per Charter §4.2; divine oracle uncontracted):
  - **Before:** “‘This is what Yahweh says: Do not march out or fight against your own relatives. Every one of you must return home, because this turn of events has come from me.’” So they obeyed the words of Yahweh and called off their march against Jeroboam.”
  - **After:** “‘This is what Yahweh says: Do not go up or fight against your brothers. Every man must return home, because this has come from me.’” They obeyed Yahweh’s words and turned back from marching against Jeroboam.”

- **2CH 12:12** (filler `Indeed,` opener and `complete` trimmed):
  - **Before:** “Because Rehoboam humbled himself, Yahweh turned his anger away from him and withheld complete destruction. Indeed, there were still good things in Judah.”
  - **After:** “Because he humbled himself, Yahweh turned his anger from him and withheld total ruin. Good things still remained in Judah.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2CH", ch, src, tr)` (chs 1–12):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py 2CH` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`36` chapters, `822` verses, `auditor_model: 36/36`, `H3068=384, H3069=0 | OAV YHWH=384, OLV Yahweh=384, ODV Yahweh=386`, `Poetry: 5/5`, `Skin-disease: 4/4`, `K/Q noted: 38/38 (38 pairs)`). Informational note: `[INFO] YAHWEH_EXPLICIT 2CH 3:1 odv: 2 vs 1 tokens` (implicit 3ms subject of `נִרְאָה` rendered explicitly as `Yahweh`, matching Swete LXX `Κύριος` cited in `2CH 3:1`’s note).
- **Divine Name Lock (`odv.count("Yahweh") >= count(H3068+H3069)`):** **PASS** (0 deficits across all 259 verses).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`, `Furthermore,`):** `0`.
- **Remaining filler words checked (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `enormous`, `immense`, `extraordinary`, `extraordinarily`, `massive`, etc.):** `0`.
- **Contractions:** `5` verses (`9:6` `didn’t`; `10:4` `we’ll`; `10:7` `you’re`, `they’ll`; `10:11` `I’ll`, `I’ll`; `10:14` `I’ll`, `I’ll`), ALL strictly inside nested conversational human dialogue (`“ ... ”`, `dq_depth > 0`), **0** in narrative prose, **0** in `is_poetry: true` verses, **0** in prayers, liturgies, genealogies/lists, legal codes, covenant formulas, or divine speeches.
- **Poetry `\n` Parity (`6:1–2, 41–42`; `10:16`):** **5/5 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.88–2.67`** (strictly inside bounds on every verse; short city-list verses `11:6–9` and `9:13` preserved above `0.85`).
- **Glossary & Charter §4.2 locks verified:** `high place(s)` (`1:3`, `1:13`, `11:15`), `inner sanctuary` (`3:16`, `4:20`, `5:7`, `5:9`), `main hall` (`4:22`), `anointed one` (`6:42`), `seer` (`9:29`, `12:15`), `prince` (`11:22`), `man of God` (`8:14`, `11:2`), `a man` / `your sons` (`6:16`, `7:18`), `your men` (`9:7`), `every man of Israel` (`10:16`), `your brothers` (`11:4`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2CH 1:5 | went there to seek him | וַיִּדְרְשֵׁהוּ | resorted to it (the altar) | 3ms suffix on `דָּרַשׁ` can point either to Yahweh (ODV, matching `exegetical_note`) or to the bronze altar (Swete LXX neuter `αὐτό`, OAV/OLV). |
| 2CH 1:13 | from the tent of meeting at the high place of Gibeon | לַבָּמָה אֲשֶׁר בְּגִבְעוֹן ... מִלִּפְנֵי אֹהֶל מוֹעֵד | to the high place at Gibeon | Follows ablative `לְ` / Swete LXX `ἐκ` (`מֵהַבָּמָה`); documented in the verse’s note. |
| 2CH 3:16 | in the style of the inner sanctuary | בַּדְּבִיר | in the inner sanctuary / as a collar | Elliptical reading matches `exegetical_note` and 1 Kgs 6:21; some scholars propose metathesis from `רָבִיד` (`collar`). |
| 2CH 6:30 | Repay each person according to his ways | וְנָתַתָּה לָאִישׁ כְּכָל דְּרָכָיו | Repay each man according to his ways | Preserves generic sense of `לָאִישׁ` alongside masculine singular `his ways` and `his heart`. |
| 2CH 9:7 | How blessed your men are! | אַשְׁרֵי אֲנָשֶׁיךָ | How blessed your wives are! | MT reads `אֲנָשֶׁיךָ` (`your men`), whereas Swete LXX and Syriac reflect `נָשֶׁיךָ` (`your wives`). |
| 2CH 10:10 | thicker than my father’s waist | מִמָּתְנֵי אָבִי | thicker than my father’s loins / thighs | `מָתְנַיִם` literally denotes `loins/waist`, often read as a boastful euphemism contrasting `little finger` with greater anatomy. |
| 2CH 10:11 | whip you with scorpions | אֶתְכֶם ... בָּעֲקְרַבִּים | scourge you with barbed whips | `עַקְרָב` (`scorpion`) denotes a spiked or knotted scourge here, contrasting with standard leather whips (`שּׁוֹטִים`). |
| 2CH 11:15 | the goat-idols | וְלַשְּׂעִירִים | the goat-demons / satyrs | `שָׂעִיר` (`hairy one`) denotes either goat-shaped fertility deities or demonic beings (cf. Lev 17:7; Isa 13:21). |
| 2CH 12:15 | by genealogies | לְהִתְיַחֵשׂ | with genealogical records / according to lineage | Hithpael infinitive of `יָחַשׂ`, distinctive Chronicler archival notation attached to Iddo’s records. |

---

## Note-vs.-ODV Flags

None. All 4 substantive `exegetical_note` entries describing `ODV`/`dynamic` renderings (`1:5` `seek him`, `1:13` `from`, `2:2` supplied apodosis `Deal with me as you dealt with my father David`, `3:16` `in the style of the inner sanctuary`) remain faithful to the polished `ODV` text. (In `2CH 3:1`, ODV now names the implicit 3ms subject of `נִרְאָה` explicitly as `Yahweh`, consistent with Swete LXX `Κύριος` mentioned in the note and reported as `[INFO]` by `verify_historical.py`.)
