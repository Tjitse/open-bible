# OT Batch M12 — `ODV` (`dynamic`) Polish Audit: Ezekiel 25–36

- **Scope:** `json/ot/EZK/ch_25.json` through `ch_36.json` (`12` chapters, `314` verses, `56` `is_poetry: true` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\EZK\ch_25.json`–`ch_36.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_25.json`–`ch_36.json`:

| State | SHA-256 |
|---|---|
| **Before** | `8853c1046d656cce2861d936cd549b688017ae54811a21eac6d7b9c314a4f6a8` |
| **After** | `8853c1046d656cce2861d936cd549b688017ae54811a21eac6d7b9c314a4f6a8` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 25 | 17 | 492 | 514 | 423 | -14.0% | -17.7% | 3 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.11–2.10 | 0 / 0 |
| 26 | 21 | 642 | 661 | 571 | -11.1% | -13.6% | 1 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 1.48–2.55 | 0 / 0 |
| 27 | 36 | 793 | 853 | 702 | -11.5% | -17.7% | 16 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.14–2.50 | 0 / 0 |
| 28 | 26 | 716 | 743 | 646 | -9.8% | -13.1% | 3 → 0 | 5 → 0 | 4 → 0 | 0 | 0 | 1.12–3.29 | 0 / 0 |
| 29 | 21 | 646 | 671 | 559 | -13.5% | -16.7% | 3 → 0 | 6 → 0 | 2 → 0 | 0 | 0 | 1.14–2.20 | 0 / 0 |
| 30 | 26 | 632 | 705 | 595 | -5.9% | -15.6% | 1 → 0 | 6 → 0 | 1 → 0 | 0 | 0 | 1.33–2.33 | 0 / 0 |
| 31 | 18 | 590 | 647 | 448 | -24.1% | -30.8% | 3 → 0 | 7 → 0 | 2 → 0 | 0 | 0 | 1.20–2.67 | 0 / 0 |
| 32 | 32 | 966 | 1,071 | 861 | -10.9% | -19.6% | 7 → 0 | 15 → 0 | 14 → 0 | 0 | 0 | 1.36–2.36 | 0 / 0 |
| 33 | 33 | 1,048 | 1,057 | 807 | -23.0% | -23.7% | 7 → 0 | 7 → 0 | 10 → 0 | 0 | 0 | 0.89–2.50 | 0 / 0 |
| 34 | 31 | 889 | 915 | 701 | -21.1% | -23.4% | 4 → 0 | 7 → 0 | 3 → 0 | 0 | 0 | 0.90–2.07 | 0 / 0 |
| 35 | 15 | 390 | 391 | 311 | -20.3% | -20.5% | 2 → 0 | 3 → 0 | 3 → 0 | 0 | 0 | 1.06–2.20 | 0 / 0 |
| 36 | 38 | 1,113 | 1,140 | 890 | -20.0% | -21.9% | 4 → 0 | 4 → 0 | 9 → 0 | 0 | 0 | 1.15–2.62 | 0 / 0 |
| **TOT** | **314** | **8,917** | **9,368** | **7,514** | **-15.7%** | **-19.8%** | **54 → 0** | **67 → 0** | **55 → 0** | **0** | **0** | **0.89–3.29** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **EZK 25:3** (Ammon oracle — bloat trimmed, `house of Judah` restored, crisp cadence):
  - **Before:** “Tell the Ammonites, ‘Listen to the word of Sovereign Yahweh! This is what Sovereign Yahweh says: Because you gloated and shouted, “Aha!” when my sanctuary was desecrated, when the land of Israel was laid waste, and when the people of Judah were marched off into exile,”
  - **After:** “Tell the Ammonites, ‘Hear the word of Sovereign Yahweh. This is what Sovereign Yahweh says: You gloated, “Aha!” when my sanctuary was defiled, Israel’s land lay desolate, and the house of Judah went into exile.”

- **EZK 26:7** (Tyre siege oracle — stiff `For` removed, sentence split, `Nebuchadnezzar` kept synced to `26:7` note):
  - **Before:** ““For this is what Sovereign Yahweh says: I am bringing King Nebuchadnezzar of Babylon, king of kings, down from the north against Tyre, with horses, chariots, cavalry, and a massive army of soldiers.”
  - **After:** ““This is what Sovereign Yahweh says: I am bringing King Nebuchadnezzar of Babylon, king of kings, from the north against Tyre. He comes with horses, chariots, cavalry, and a large army.”

- **EZK 27:27** (poetry, 6 lines / 5 `\n` preserved verbatim — em-dash removed, 40w sentence split):
  - **Before:** “Your riches, your cargo, and all your merchandise,\nyour sailors and your navigators,\nyour shipwrights and your trading agents,\nall the mercenary soldiers on board,\nand the entire throng within you—\nall will plunge into the heart of the seas on the day of your shipwreck!”
  - **After:** “Your wealth, cargo, and merchandise,\nyour sailors and your pilots,\nyour caulkers and trading agents,\nand all your warriors aboard,\nwith the whole crowd inside you.\nAll will sink into the heart of the seas on the day of your ruin!”

- **EZK 28:12–13** (Tyre king lament, poetry `\n` parity exact — `Son of man` restored, `Eden, God’s own garden` and all 9 gemstones preserved, em-dashes cleared):
  - **Before (28:12):** ““Mortal, raise a funeral song for the king of Tyre\nand tell him, ‘This is what Sovereign Yahweh says:\nYou were the master pattern of excellence,\nbrimming with wisdom and dazzling in beauty.”
  - **After (28:12):** ““Son of man, raise a lament over Tyre’s king.\nTell him, ‘This is what Sovereign Yahweh says:\nYou were the seal of perfection,\nfull of wisdom and flawless in beauty.”
  - **Before (28:13):** “Once you lived in Eden—God’s own garden—\ndraped in every precious gemstone:\ncarnelian, chrysolite, and quartz,\nberyl, onyx, and jasper,\nlapis lazuli, turquoise, and emerald, all framed in gold.\nFine jewel settings and engravings were crafted for you,\nreadied on the day of your creation.”
  - **After (28:13):** “You lived in Eden, God’s own garden,\ndraped in every precious gem:\ncarnelian, chrysolite, and quartz,\nberyl, onyx, and jasper,\nlapis lazuli, turquoise, and emerald, mounted in gold.\nYour jewel settings and engravings stood ready,\nprepared on the day you were created.”

- **EZK 32:27** (underworld lament, poetry 5 lines / 4 `\n` preserved verbatim — `Sheol` locked, crisp syntax):
  - **Before:** “They do not even lie in honor with the fallen warriors of the uncircumcised,\nwho marched down into Sheol wearing their weapons of war,\nwith their swords laid beneath their heads\nand their guilt weighing upon their bones,\nbecause the terror of those mighty warriors once gripped the land of the living.”
  - **After:** “They do not lie with fallen champions of the uncircumcised,\nwho went down to Sheol with weapons of war.\nTheir swords rest beneath their heads,\ntheir guilt upon their bones,\nfor their terror once gripped the land of the living.”

- **EZK 33:11** (classic mercy oath — restored canonical phrasing *no pleasure in the death of the wicked*, `house of Israel`):
  - **Before:** “Tell them, ‘As surely as I live, declares Sovereign Yahweh, I get no joy from seeing a wicked person die. Instead, I want him to turn away from his course and live! Turn around, turn around from your evil paths! Why choose to die, people of Israel?’”
  - **After:** “Tell them, ‘As I live, declares Sovereign Yahweh, I take no pleasure in the death of the wicked, only that the wicked turn from his way and live! Turn back, turn back from your evil ways! Why die, house of Israel?’”

- **EZK 33:12** (`Son of man` restored, gendered `man` preserved, semicolon removed, `his earlier righteousness` kept explicit for note parity):
  - **Before:** “And you, mortal, say to your fellow Israelites, ‘A righteous person’s past goodness will not save him on the day he rebels, and a wicked person’s past evil will not bring him down on the day he turns away from it; nor can a righteous person rely on his earlier righteousness to live on the day he sins.”
  - **After:** “Son of man, tell your people, ‘A righteous man’s righteousness will not save him when he rebels. A wicked man’s evil will not ruin him when he turns back. Nor can a righteous man live by his earlier righteousness when he sins.”

- **EZK 34:11–16** (Good Shepherd oracle — filler & em-dashes cleared, crisp pastoral dignity):
  - **34:11 Before:** “For this is what Sovereign Yahweh says: I myself will go out searching for my sheep and personally watch over them.”
  - **34:11 After:** “This is what Sovereign Yahweh says: I myself will search for my flock and watch over them.”
  - **34:12 Before:** “Just as a shepherd watches over his flock when he stands among his scattered sheep, so I will watch over my sheep and rescue them from all the places where they were scattered on that day of dark clouds and gloom.”
  - **34:12 After:** “As a shepherd watches over his scattered sheep, so I will watch over mine. I will rescue them from every place they scattered on that day of clouds and darkness.”
  - **34:13 Before:** “I will bring them out from among the nations, gather them from every foreign country, and lead them home to their own land. I will pasture them on the mountains of Israel, beside the stream valleys, and in every settled place throughout the land.”
  - **34:13 After:** “I will bring them out from the nations, gather them from foreign lands, and lead them to their own soil. I will pasture them on Israel’s mountains, ravines, and every settled place.”
  - **34:14 Before:** “I will feed them in lush pasture, and their grazing grounds will be on the mountain heights of Israel. There they will lie down in fertile grazing land and feed in rich meadows across the mountains of Israel.”
  - **34:14 After:** “I will feed them in rich pasture, their fold resting on Israel’s mountain heights. There they will lie down in good pastureland and graze lush meadows.”
  - **34:15 Before:** “I myself will shepherd my flock, and I myself will give them a safe place to rest, declares Sovereign Yahweh.”
  - **34:15 After:** “I myself will shepherd my flock and give them rest, declares Sovereign Yahweh.”
  - **34:16 Before:** “I will go looking for the lost and bring home those that wandered off; I will bandage the injured and build up the frail. Yet the sleek and the powerful I will wipe out—I will shepherd my flock with true justice!”
  - **34:16 After:** “I will search for the lost and bring back the strays. I will bandage the injured and strengthen the frail. Yet the sleek and strong I will destroy. I will shepherd my flock with justice.”

- **EZK 36:25–27** (New Covenant cleansing & Spirit promise — restored exact doctrinal anchors *sprinkle clean water / new heart / new spirit / put my Spirit within you*, semicolons eliminated):
  - **36:25 Before:** “I will sprinkle pure water on you to make you clean; I will wash away every stain of impurity and rid you of all your detestable idols!”
  - **36:25 After:** “I will sprinkle clean water on you, and you will be clean. From all your impurities and detestable idols I will cleanse you.”
  - **36:26 Before:** “I will grant you a new heart and plant a new spirit inside you; I will take out that dead heart of stone from your body and replace it with a living heart of flesh!”
  - **36:26 After:** “I will give you a new heart and put a new spirit within you. I will remove the heart of stone from your flesh and give you a heart of flesh.”
  - **36:27 Before:** “I will place my own Spirit inside you, empowering you to live by my decrees and faithfully observe my laws!”
  - **36:27 After:** “I will put my Spirit within you and cause you to walk in my decrees, keeping and obeying my laws.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (chs 25–36):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`H3068=59, H3069=76`, sum `135`; `ODV Yahweh=135`; `0` deficits).
- **`Sovereign Yahweh` Lock (`H136+H3069`):** **PASS** (`0` deficits; `36:4` double occurrence verified).
- **Standalone `Lord` (`H136` without `H3069`):** **PASS** (`33:17, 20`).
- **`Son of man` / `son of man` Lock (singular `בֶּן־אָדָם`):** **PASS** (`0` deficits; all `Mortal` instances restored to `Son of man` / `son of man`; plural `בְּנֵי אָדָם` in `31:14` rendered `sons of humanity`).
- **`Sheol` Lock (`H7585`):** **PASS** (`5/5` exact across `31:15, 16, 17; 32:21, 27`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `tremendous`, `unmistakably`, `wholly`):** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says `):** `0`.
- **Contractions:** `0` (all prophetic oracles, divine speeches, and poetry kept dignified and uncontracted).
- **Poetry `\n` Parity (`27:3–9, 25–36`; `28:12–19`; `32:2–15, 18–32`):** **`56/56` exact match** (`0` mismatches).
- **Sequential Curly Quote Nesting & Balance (outer `“ ”`, nested `‘ ’`):** **`12/12` PERFECT** (fixed missing closing `’` at `36:2` and capitalized `36:3` opener `Prophesy`; avoided plural-possessive single-quote ambiguities in `26:11`, `32:12`, `36:6`, `36:15`).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **Trailing newline on all 12 JSON files:** `12/12` verified.
- **OT Ratio Band `[0.85, 4.20]`:** **`0.89–3.29`** (strictly inside bounds on all 314 verses).
- **Gender & Glossary Locks:** `house of Israel` / `house of Judah`, `one man` (`33:2, 24`), `each man defiles his neighbor’s wife` (`33:26`), `each man tells his brother` (`33:30`), `your fathers` (`36:28`), `worthless idols` (`30:13`), `detestable idols`, `covenant of peace` (`34:25`), `ancient enmity` (`25:15; 35:5`), `showers of blessing` (`34:26`), and `will know that I am Yahweh` refrain preserved.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| EZK 27:6 | boxwood inlaid with ivory | שֵׁן בַּת־אֲשֻׁרִים | ivory, daughter of Ashurim / cypress | Classic re-division crux reading `בַּת־אֲשֻׁרִים` as `בִּתְאַשּׁוּרִים` (“in boxwood”); LXX renders “ivory shrines, wooded houses.” |
| EZK 28:12 | seal of perfection | חוֹתֵם תָּכְנִית | signet-ring of exact proportion | MT points `חוֹתֵם` as participle (“one who seals/stamps”), while LXX `ἀποσφράγισμα` supports noun `חוֹתָם` (“seal/signet”). |
| EZK 28:14 | anointed, shielding cherub | אַתְּ־כְּרוּב מִמְשַׁח הַסּוֹכֵךְ | you were with the cherub / outstretched cherub | MT reads `אַתְּ` as masc.-functioning “you,” identifying the king with the cherub; LXX `σὺ μετὰ τοῦ χερούβ` reads preposition `אֶת־` (“with”). `מִמְשַׁח` is a hapax. |
| EZK 29:3 | I made it myself | וַאֲנִי עֲשִׂיתִנִי | I created myself | 1cs suffix `-nî` permits either ethical dative (“made it for myself,” matching v. 9) or radical self-deification (“made myself”). |
| EZK 32:27 | They do not lie with fallen champions of the uncircumcised | וְלֹא יִשְׁכְּבוּ אֶת־גִּבּוֹרִים נֹפְלִים מֵעֲרֵלִים | And they lay with the fallen mighty ones of old | LXX omits the negative `לֹא` and reflects `מֵעוֹלָם` (“from of old”), echoing Gen 6:4’s Nephilim/giants. |
| EZK 34:29 | a renowned planting | מַטָּע לְשֵׁם | a plant of peace | MT reads `לְשֵׁם` (“for a name/renown”); LXX `φυτὸν εἰρήνης` reflects `לְשָׁלוֹם` (“of peace”). |
| EZK 35:6 | Since you did not hate bloodshed | אִם־לֹא דָם שָׂנֵאתָ | Surely you hated your own blood-kin | Conditional reading adopted (`אִם־לֹא` “since ... not”); oath reading takes `דָּם` as Edom’s blood-brotherhood with Israel. |
| EZK 36:26 | a heart of flesh | לֵב בָּשָׂר | a soft / responsive heart | Preserves the canonical `בָּשָׂר` contrast with `לֵב הָאֶבֶן` (“heart of stone”), echoed directly in 2 Cor 3:3. |

---

## Note-vs.-ODV Flags

1. **EZK 26:7 vs. EZK 29:18, 19; 30:10 (`Nebuchadnezzar` vs. `Nebuchadrezzar`):** All four Hebrew source tokens (`H5019`) spell `נְבוּכַדְרֶאצַּר` (`Nebuchadrezzar`). `EZK 26:7`’s `exegetical_note` explicitly states `‘Nebuchadnezzar’ in OLV/ODV`, so `26:7` `ODV` retains **`Nebuchadnezzar`** to stay faithful to that note, while `29:18, 19; 30:10` retain **`Nebuchadrezzar`** matching their pre-existing `OLV`/`ODV` and the `29:18` note. Flagged for future whole-book standardization.
2. **EZK 33:12:** Verified **consistent** — the note states the resumptive pronoun `בָּהּ` is clarified in `OLV`/`ODV`, and polished `ODV` preserves `his earlier righteousness`.
