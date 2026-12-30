# OT Batch H15 — `ODV` (`dynamic`) Polish Audit: 2 Kings 13–25

- **Scope:** `json/ot/2KI/ch_13.json` through `ch_25.json` (`13` chapters, `381` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2KI\ch_13.json`–`ch_25.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_13.json`–`ch_25.json`:

| State | SHA-256 |
|---|---|
| **Before** | `af7394e16b75704e70579f65e51f377728f12261125ea2f34271519491803bf8` |
| **After** | `af7394e16b75704e70579f65e51f377728f12261125ea2f34271519491803bf8` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 13 | 25 | 710 | 718 | 636 | -10.4% | -11.4% | 2 → 0 | 0 → 0 | 4 → 0 | 0 | 0 | 1.11–2.00 | 0 / 0 |
| 14 | 29 | 808 | 823 | 704 | -12.9% | -14.5% | 3 → 0 | 1 → 0 | 6 → 0 | 0 | 0 | 1.16–2.00 | 0 / 0 |
| 15 | 38 | 992 | 1,003 | 856 | -13.7% | -14.7% | 1 → 0 | 0 → 0 | 2 → 0 | 0 | 0 | 0.94–1.78 | 0 / 0 |
| 16 | 20 | 620 | 607 | 501 | -19.2% | -17.5% | 0 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.00–2.11 | 0 / 0 |
| 17 | 41 | 1,145 | 1,180 | 918 | -19.8% | -22.2% | 2 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 0.97–1.69 | 0 / 0 |
| 18 | 37 | 1,084 | 1,130 | 907 | -16.3% | -19.7% | 4 → 0 | 12 → 0 | 5 → 0 | 0 | 0 | 1.00–1.92 | 0 / 0 |
| 19 | 37 | 1,023 | 1,096 | 890 | -13.0% | -18.8% | 5 → 0 | 6 → 0 | 7 → 0 | 0 | 0 | 1.11–2.57 | 0 / 0 |
| 20 | 21 | 599 | 610 | 506 | -15.5% | -17.0% | 1 → 0 | 8 → 0 | 5 → 0 | 0 | 0 | 1.00–1.75 | 0 / 0 |
| 21 | 26 | 679 | 702 | 579 | -14.7% | -17.5% | 0 → 0 | 7 → 0 | 5 → 0 | 0 | 0 | 1.17–2.22 | 0 / 0 |
| 22 | 20 | 603 | 628 | 505 | -16.3% | -19.6% | 0 → 0 | 9 → 0 | 4 → 0 | 0 | 0 | 0.94–1.77 | 0 / 0 |
| 23 | 37 | 1,338 | 1,358 | 1,038 | -22.4% | -23.6% | 0 → 0 | 5 → 0 | 14 → 0 | 0 | 0 | 0.94–2.24 | 0 / 0 |
| 24 | 20 | 545 | 517 | 434 | -20.4% | -16.1% | 0 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.00–1.95 | 0 / 0 |
| 25 | 30 | 886 | 864 | 730 | -17.6% | -15.5% | 0 → 0 | 4 → 0 | 8 → 0 | 0 | 0 | 1.09–3.29 | 0 / 0 |
| **TOT** | **381** | **11,032** | **11,236** | **9,204** | **-16.6%** | **-18.1%** | **18 → 0** | **57 → 0** | **66 → 0** | **0** | **0** | **0.94–3.29** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **2KI 14:6** (54w legal quote split & tightened while preserving gendered `his own sin`):
  - **Before:** “Yet he did not execute the children of the assassins, in obedience to what is written in the Book of the Law of Moses, where Yahweh commanded, “Parents must not be put to death for their children, nor children for their parents; rather, each person must be put to death for his own sin.””
  - **After:** “Yet he did not execute the assassins’ children. He obeyed the Book of the Law of Moses, where Yahweh commanded, “Parents must not be put to death for their children, nor children for their parents. Each person must die for his own sin.””

- **2KI 14:10** (natural conversational human dialogue contraction, dignified tone):
  - **Before:** “You have indeed defeated Edom, and your heart has grown proud. Enjoy your glory and stay at home! Why ask for trouble that will bring downfall to you and to Judah along with you?”
  - **After:** “You’ve defeated Edom, and your heart has grown proud. Enjoy your glory and stay home! Why stir up trouble that will ruin both you and Judah?”

- **2KI 17:15** (fall of Samaria indictment — bloat trimmed, stiff em-dash/padding cleared):
  - **Before:** “They rejected his decrees, the covenant he had made with their ancestors, and the solemn warnings he gave them. They chased after worthless idols and became worthless themselves, imitating the surrounding nations even though Yahweh had forbidden them to follow their ways.”
  - **After:** “They rejected his decrees, the covenant made with their ancestors, and his solemn warnings. Chasing worthless idols, they became worthless themselves, imitating the surrounding nations Yahweh forbade them to follow.”

- **2KI 18:27** (Rabshakeh’s taunt — crisp rhythm, em-dash removed, clinical Qere equivalents retained):
  - **Before:** “But the Rabshakeh retorted, “Did my master send me to deliver this message only to your master and to you, and not to the men sitting on that wall—men who, right alongside you, will soon be forced to eat their own excrement and drink their own urine?””
  - **After:** “The Rabshakeh retorted, “Did my master send me to deliver this message only to your master and you? Wasn’t it to the men sitting on that wall? Alongside you, they’ll soon eat their own excrement and drink their own urine!””

- **2KI 19:23** (locked poetry, 5 lines / 4 `\n` preserved verbatim, filler `vast` trimmed):
  - **Before:** “Through your messengers you have insulted the Lord, boasting,\n‘With my vast fleet of chariots I have climbed to the highest mountain peaks,\nto the remotest reaches of Lebanon.\nI will cut down its tallest cedars and its finest cypress trees;\nI will push into its remotest lodge, into its lush forest.”
  - **After:** “Through your messengers you mocked the Lord, boasting,\n‘With my many chariots I climbed the mountain heights,\nthe remotest slopes of Lebanon.\nI will cut down its tallest cedars and finest cypresses.\nI will reach its farthest lodge, its lush forest.”

- **2KI 23:12** (Josiah’s reforms — `both courtyards` and `dust` aligned with Hebrew `בִּשְׁתֵּי חַצְרוֹת` and `עֲפָרָם`):
  - **Before:** “The king tore down the rooftop altars above the upper chamber of Ahaz that the kings of Judah had built, along with the altars Manasseh had erected in the two courtyards of the temple of Yahweh. He smashed them to pieces on the spot and threw their rubble into the Kidron Valley.”
  - **After:** “He tore down the rooftop altars above Ahaz’s upper chamber, built by Judah’s kings, and Manasseh’s altars in both courtyards of Yahweh’s temple. He smashed them on the spot and threw their dust into the Kidron Valley.”

- **2KI 25:27** (final amnesty epilogue — em-dash removed, `lifted up Jehoiachin’s head` idiom retained):
  - **Before:** “In the thirty-seventh year of the exile of King Jehoiachin of Judah, on the twenty-seventh day of the twelfth month, King Evil-merodach of Babylon—in the year he took the throne—showed favor to King Jehoiachin of Judah, lifting up his head and releasing him from prison.”
  - **After:** “In the thirty-seventh year of King Jehoiachin’s exile, on the twenty-seventh day of the twelfth month, Evil-merodach became king of Babylon. In his accession year, he lifted up Jehoiachin’s head and released him from prison.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2KI", ch, src, tr)` (chs 13–25):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py 2KI` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`25` chapters, `719` verses, `auditor_model: 25/25`, `H3068=277, H3069=0 | OAV YHWH=277, OLV Yahweh=277, ODV Yahweh=277`, `Poetry: 8/8`, `Skin-disease: 9/9`, `K/Q noted: 67/67 (73 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (0 deficits across all 381 verses).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** `0`.
- **Contractions:** `13` verses (`14:8, 10`; `17:26`; `18:22–23, 26–27, 29–32`; `20:10, 15`), ALL strictly inside conversational human dialogue (`“ ... ”`), **0** in narrative prose, **0** in `is_poetry: true` verses, **0** in prayers, legal codes, covenant formulas, or divine oracles.
- **Poetry `\n` Parity (`19:21–28`):** **8/8 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.94–3.29`** (strictly inside bounds; `20:13` brought from transient `0.80` to `>= 1.00`).
- **Special locks preserved:** `15:5` (`afflicted with a skin disease`), `19:21` (`virgin daughter Zion`), `13:19` / `23:16–17` (`man of God`), `14:6` (`his own sin`), `18:27` (`excrement` / `urine`), `25:3` (`fourth month`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2KI 13:4 | pleaded with Yahweh for mercy | וַיְחַל ... אֶת־פְּנֵי יְהוָה | sought Yahweh’s favor | Piel idiom literally “softened/stroked the face of Yahweh”; `pleaded ... for mercy` captures urgent supplication in modern English. |
| 2KI 14:26 | saw how bitterly Israel was suffering | רָאָה יְהוָה אֶת־עֳנִי יִשְׂרָאֵל מֹרֶה מְאֹד | saw Israel’s severe rebellion / affliction | MT points `מֹרֶה` as `rebellious` (H4784), while context and LXX (`πικρὰν σφόδρα`) support `bitter` (H4751). |
| 2KI 15:5 | afflicted with a skin disease | מְצֹרָע | ritually defiled by a skin condition | Locked per Historical Glossary against anachronistic `leprosy` (`צָרַע`, H6879; Lev 13–14). |
| 2KI 18:27 | eat their own excrement and drink their own urine | לֶאֱכֹל אֶת־צוֹאָתָם וְלִשְׁתּוֹת אֶת־מימֵי רַגְלֵיהֶם | eat their own filth and drink the water of their feet | Double euphemistic Ketiv/Qere; ODV uses crisp modern clinical terms matching Qere intent. |
| 2KI 20:18 | serve as eunuchs | יִהְיוּ סָרִיסִים | serve as palace officials | `סָרִיס` (H5631) spans both court officials and castrated attendants; `eunuchs` sharpens the dynastic threat (cf. Dan 1:3–7). |
| 2KI 23:12 | smashed them on the spot | וַיָּרָץ מִשָּׁם | pulled them down from there / ran from there | MT vocalizes `רוּץ` (`run`), whereas context and parallel versions favor `רָצַץ` (`crush/smash`). |
| 2KI 25:27 | lifted up Jehoiachin’s head | נָשָׂא ... אֶת־רֹאשׁ יְהוֹיָכִין | showed favor to Jehoiachin | Preserves the distinctive amnesty idiom echoing Gen 40:13, 20. |

---

## Note-vs.-ODV Flags

None. All 20 `exegetical_note` entries referencing `ODV` or `dynamic` across 2 Kings 13–25 (`13:9` standardized `Jehoash`, `13:25` explicit `Hazael`, `14:1` northern `Jehoash son of Jehoahaz` vs. Judah’s `Joash`, `14:26` `bitterly`, `15:5` locked `afflicted with a skin disease`, `18:27` `excrement`/`urine`, `25:3` explicit `fourth month`, and `23:12` `dust`) remain consistent with the polished `ODV` text.
