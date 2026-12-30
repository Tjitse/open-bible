# OT Batch W08 — `ODV` (`dynamic`) Polish Audit: Psalms 81–100

- **Scope:** `json/ot/PSA/ch_81.json` through `ch_100.json` (`20` chapters, `303` verses, `296` `is_poetry: true` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_81.json`–`ch_100.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_81.json`–`ch_100.json`:

| State | SHA-256 |
|---|---|
| **Before** | `e44798e37a14281c4671968ec1dbedaf8391f7c07e704b0fd103d89aaa7551cf` |
| **After** | `e44798e37a14281c4671968ec1dbedaf8391f7c07e704b0fd103d89aaa7551cf` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 81 | 17 | 309 | 306 | 252 | -18.4% | -17.6% | 5 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.44–2.83 | 0 / 0 |
| 82 | 8 | 127 | 136 | 112 | -11.8% | -17.6% | 4 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.44–2.33 | 0 / 0 |
| 83 | 19 | 264 | 291 | 223 | -15.5% | -23.4% | 1 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.33–2.20 | 0 / 0 |
| 84 | 13 | 240 | 261 | 205 | -14.6% | -21.5% | 6 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.33–2.50 | 0 / 0 |
| 85 | 14 | 225 | 248 | 175 | -22.2% | -29.4% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.50–2.75 | 0 / 0 |
| 86 | 17 | 299 | 336 | 264 | -11.7% | -21.4% | 8 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.38–2.40 | 0 / 0 |
| 87 | 7 | 111 | 126 | 106 | -4.5% | -15.9% | 1 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.57–2.44 | 0 / 0 |
| 88 | 19 | 321 | 354 | 281 | -12.5% | -20.6% | 9 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.69–2.60 | 0 / 0 |
| 89 | 53 | 852 | 970 | 734 | -13.8% | -24.3% | 18 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.27–2.83 | 0 / 0 |
| 90 | 17 | 321 | 349 | 265 | -17.4% | -24.1% | 4 → 0 | 2 → 0 | 1 → 0 | 0 | 0 | 1.29–3.50 | 0 / 0 |
| 91 | 16 | 295 | 312 | 253 | -14.2% | -18.9% | 5 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.50–3.14 | 0 / 0 |
| 92 | 16 | 241 | 271 | 206 | -14.5% | -24.0% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.08–2.67 | 0 / 0 |
| 93 | 5 | 93 | 103 | 79 | -15.1% | -23.3% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.33–2.11 | 0 / 0 |
| 94 | 23 | 343 | 377 | 285 | -16.9% | -24.4% | 3 → 0 | 7 → 0 | 0 → 0 | 0 | 0 | 1.14–2.22 | 0 / 0 |
| 95 | 11 | 204 | 212 | 172 | -15.7% | -18.9% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.22–2.67 | 0 / 0 |
| 96 | 13 | 214 | 238 | 192 | -10.3% | -19.3% | 9 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.30–2.43 | 0 / 0 |
| 97 | 12 | 187 | 218 | 169 | -9.6% | -22.5% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.33–2.17 | 0 / 0 |
| 98 | 9 | 176 | 185 | 144 | -18.2% | -22.2% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.57–2.67 | 0 / 0 |
| 99 | 9 | 155 | 173 | 137 | -11.6% | -20.8% | 6 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.25–2.18 | 0 / 0 |
| 100 | 5 | 85 | 90 | 73 | -14.1% | -18.9% | 3 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.43–1.89 | 0 / 0 |
| **TOT** | **303** | **5,062** | **5,556** | **4,327** | **-14.5%** | **-22.1%** | **108 → 0** | **25 → 0** | **5 → 0** | **0** | **0** | **1.08–3.50** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PSA 81:8** (32w sentence split, semicolons cleared, `Selah` preserved, smooth prepositional phrasing):
  - **Before:** “When you were in distress you cried out, and I delivered you;\nI answered you from the hidden place of thunder;\nI put you to the test at the waters of Meribah.\nSelah”
  - **After:** “In distress you called, and I rescued you.\nI answered from the thundercloud.\nI tested you at the waters of Meribah.\nSelah”

- **PSA 84:11** (35w sentence split, stiff `For ` opener and filler `one single` / `far` trimmed, exact 3-line parity preserved):
  - **Before:** “For one single day in your courtyards outweighs a thousand anywhere else;\nI would far rather stand guard at the doorway of my God’s house\nthan live in comfort among the tents of the wicked.”
  - **After:** “A single day in your courts outweighs a thousand elsewhere.\nI would rather guard my God’s doorway\nthan live in the tents of the wicked.”

- **PSA 85:11–12** (padding stripped to iconic poetic minimalism):
  - **Before:** “Unfailing love and faithfulness arrive in warm embrace;\nrighteousness and peace greet each other with a kiss.” / “Faithfulness sprouts upward out of the earth,\nand righteousness gazes down from the heavens.”
  - **After:** “Unfailing love and faithfulness meet.\nRighteousness and peace kiss.” / “Faithfulness springs from the earth.\nRighteousness looks down from heaven.”

- **PSA 86:17** (32w sentence split, bloat trimmed, exact 3-line parity):
  - **Before:** “Give me a clear sign of your goodness,\nso that those who hate me will see it and be shamed,\nfor you yourself, Yahweh, have come to my aid and comforted me!”
  - **After:** “Show me a sign of your favor.\nLet those who hate me see it and be shamed.\nYou, Yahweh, have helped and comforted me!”

- **PSA 88:17** (redundant filler intensifiers `blazing`, `relentless`, `completely` trimmed while sharpening stark lament):
  - **Before:** “Your blazing anger has swept over me;\nyour relentless terrors have crushed me completely.”
  - **After:** “Your wrath sweeps over me.\nYour terrors destroy me.”

- **PSA 89:28** (locked `Most High` restored for Hebrew `עֶלְיוֹן`, H5945; smooth genitive rhythm):
  - **Before:** “And I myself will install him as my firstborn son,\nsupreme above every king on earth.”
  - **After:** “I will make him my firstborn,\nthe Most High among the kings of the earth.”

- **PSA 90:10** (34w sentence split into crisp poetic cadences, exact 4-line parity):
  - **Before:** “Our lifespan reaches seventy years,\nor eighty if our strength endures;\nyet even the best of those years hold hard labor and sorrow,\nfor life speeds past in a moment, and we are gone.”
  - **After:** “Our years reach seventy,\nor eighty with strength.\nYet their pride is toil and sorrow.\nThey pass quickly, and we fly away.”

- **PSA 91:11–12** (aligned cleanly with `MAT 4:6` without contractions):
  - **Before:** “For he will assign his angels to protect you,\nsafeguarding you wherever your journey leads.” / “They will lift you up gently in their hands,\nso that you do not dash your foot on a rock.”
  - **After:** “He will order his angels to guard you\nin all your ways.” / “They will lift you up in their hands,\nso you will not strike your foot against a stone.”

- **PSA 93:4** (preserves exact phrase quoted in the `exegetical_note`):
  - **Before:** “Far louder than the roar of surging waters,\nmore mighty than the crashing breakers of the sea,\nYahweh stands majestic on high!”
  - **After:** “Above the thunder of many waters,\nmore majestic than the breakers of the sea,\nYahweh is majestic on high!”

- **PSA 95:7–11** (tightened to classic liturgical cadence echoing `HEB 3:7–11`, preserving `your fathers` for Hebrew `אֲבוֹתֵיכֶם`):
  - **Before (v. 9):** “where your ancestors tested my patience\nand put me on trial, even though they had witnessed what I did.”
  - **After (v. 9):** “where your fathers tested me\nand tried me, though they had seen my works.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 81–100):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`H3068 = 96`, `H3069 = 0`, `ODV Yahweh = 96`, **`0` deficits**).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Contractions:** `0` across all 303 verses (all poetry, prayers, liturgies, divine speeches, and superscriptions uncontracted).
- **Poetry `\n` Parity:** **296 / 296 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances across all 20 chapters.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.08–3.50`** (strictly inside bounds; no verse below `1.00` or above `3.50`).
- **Stiff openers:** Only `6` natural non-stiff occurrences of leading `For` remain (4 liturgical superscriptions: `81:1`, `84:1`, `85:1`, `87:1`; 1 interrogative `For what futility`: `89:48`; 1 temporal `For forty years`: `95:10`). **0** stiff `For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,` discourse openers.
- **Glossary & Charter §4.2 locks preserved:**
  - `H4899` (`מָשִׁיחַ`): standardized to **`anointed one`** at `84:10`, `89:39`, `89:52`.
  - `H1397` (`גֶּבֶר`): **`man`** preserved/restored at `88:5`, `89:49`, `94:12` (`94:13` `him`).
  - `H376` (`אִישׁ`): **`man of God`** (`90:1`), **`man`** (`92:7`).
  - `H1121` (`בֵּן`): **`sons of the Most High`** (`82:6`), **`sons of Lot`** (`83:9`), **`son of your maidservant`** (`86:16`), **`his sons`** (`89:31`).
  - `H1` (`אָב`): **`my Father`** (`89:27`), **`your fathers`** (`95:9`).
  - `H5945` (`עֶלְיוֹן`): **`Most High`** preserved in all 8 occurrences (`82:6`, `83:19`, `87:5`, `89:28`, `91:1`, `91:9`, `92:2`, `97:9`).
  - `H5542` (`Selah`): 14/14; `H7585` (`Sheol`): 3/3; `H11` (`Abaddon`): 1/1; `H7496` (`shades`): 1/1; `H3050` (`Yah`): 3/3; `H7706` (`the Almighty`): 1/1; `H4905` (`Maskil`): 2/2; `H2617` (`unfailing love`): preserved throughout; `H7293` (`Rahab`): 2/2 (`87:4`, `89:11`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 81:17 | He would feed them with the finest wheat. | וַיַּאֲכִילֵהוּ מֵחֵלֶב חִטָּה | He would feed him with the fat of wheat | MT shifts from 1st-person divine speech (`I`) to 3rd-person (`he`) with singular suffix `him` (collective Israel); `them` matches `their` in vv. 15–16. |
| PSA 82:6 | “I said, ‘You are gods, | אֲנִי אָמַרְתִּי אֱלֹהִים אַתֶּם | You are divine beings / judges | Preserves exact wording quoted in `JHN 10:34` (`You are gods`). |
| PSA 84:7 | The autumn rain covers it with blessings. | גַּם בְּרָכוֹת יַעְטֶה מוֹרֶה | the teacher wraps it in blessings | Hebrew `מוֹרֶה` can mean `early rain` (H4175) or `teacher` (H3384), and `בְּרָכוֹת` resembles `pools` (`בְּרֵכוֹת`). |
| PSA 87:5 | “This one and that one were born in her.” | אִישׁ וְאִישׁ יֻלַּד בָּהּ | “Every man was born in her” / LXX: “Mother Zion, a man will say” | Distributive idiom `אִישׁ וְאִישׁ` (`man and man`); `OAV` retains the literal gloss alongside the idiomatic sense. |
| PSA 89:28 | the Most High among the kings of the earth. | עֶלְיוֹן לְמַלְכֵי אָרֶץ | highest of the kings of the earth | `עֶלְיוֹן` (H5945) is both an adjective (`highest`) and the divine title (`Most High`); `Most High` preserves the glossary echo. |
| PSA 93:4 | more majestic than the breakers of the sea | אַדִּירִים מִשְׁבְּרֵי יָם | mighty are the breakers of the sea | Comparative reading matching `OLV` and the `PSA 93:4` `exegetical_note`; `OAV`/LXX read concessively. |
| PSA 95:9 | where your fathers tested me | אֲשֶׁר נִסּוּנִי אֲבוֹתֵיכֶם | where your ancestors tested me | `your fathers` preserves explicit gendered Hebrew `אָב` (Charter §4.2); note `HEB 3:9` `ODV` currently reads `your ancestors`. |
| PSA 97:7 | Bow down to him, all you gods! | הִשְׁתַּחֲווּ לוֹ כָּל אֱלֹהִים | Worship him, all you angels! | MT reads `אֱלֹהִים` (`gods` / divine beings); LXX and `HEB 1:6` render `angels`. |

---

## Note-vs.-ODV Flags

1. **`PSA 93:4` (`exegetical_note`) — Synced (No Mismatch):** The note cites `more majestic than the breakers of the sea as rendered in OLV/ODV`. Pre-polish `ODV` had drifted to `more mighty than the crashing breakers of the sea`; this polish restores the exact wording `more majestic than the breakers of the sea`.
2. **Cross-Testament Advisory (`PSA 95:9` vs. `HEB 3:9` `ODV`):** Not an `exegetical_note` contradiction within `PSA 81–100`, but flagged for awareness: `PSA 95:9` `ODV` uses **`your fathers`** (literal `אֲבוֹתֵיכֶם`, Charter §4.2), whereas `HEB 3:9` `ODV` reads **`your ancestors`** (`οἱ πατέρες ὑμῶν`).
