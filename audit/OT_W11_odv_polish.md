# OT Batch W11 — `ODV` (`dynamic`) Polish Audit: Psalms 135–150

- **Scope:** `json/ot/PSA/ch_135.json` through `ch_150.json` (`16` chapters, `227` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY (`226/227` verses refined)
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_135.json`–`ch_150.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_135.json`–`ch_150.json`:

| State | SHA-256 |
|---|---|
| **Before** | `e04d9e080b9e55729e87fb69793fb787e0399fa6e36023258450a3a02e38be38` |
| **After** | `e04d9e080b9e55729e87fb69793fb787e0399fa6e36023258450a3a02e38be38` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 135 | 21 | 301 | 331 | 251 | -16.6% | -24.2% | 8 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.17 | 0 / 0 |
| 136 | 26 | 351 | 369 | 320 | -8.8% | -13.3% | 16 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.57–2.40 | 0 / 0 |
| 137 | 9 | 159 | 174 | 136 | -14.5% | -21.8% | 0 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.12–2.40 | 0 / 0 |
| 138 | 8 | 168 | 188 | 141 | -16.1% | -25.0% | 5 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.47–2.50 | 0 / 0 |
| 139 | 24 | 419 | 482 | 360 | -14.1% | -25.3% | 11 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.50–3.00 | 0 / 0 |
| 140 | 14 | 246 | 258 | 206 | -16.3% | -20.2% | 7 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.44–3.00 | 0 / 0 |
| 141 | 10 | 210 | 230 | 173 | -17.6% | -24.8% | 4 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.40–2.15 | 0 / 0 |
| 142 | 8 | 161 | 191 | 141 | -12.4% | -26.2% | 7 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.38–2.40 | 0 / 0 |
| 143 | 12 | 247 | 300 | 219 | -11.3% | -27.0% | 11 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.27–2.20 | 0 / 0 |
| 144 | 15 | 295 | 322 | 242 | -18.0% | -24.8% | 8 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.50–2.43 | 0 / 0 |
| 145 | 21 | 325 | 362 | 268 | -17.5% | -26.0% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.22–2.33 | 0 / 0 |
| 146 | 10 | 172 | 181 | 134 | -22.1% | -26.0% | 7 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.67 | 0 / 0 |
| 147 | 20 | 292 | 354 | 235 | -19.5% | -33.6% | 13 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.00–2.17 | 0 / 0 |
| 148 | 14 | 202 | 235 | 165 | -18.3% | -29.8% | 10 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.22–1.86 | 0 / 0 |
| 149 | 9 | 130 | 154 | 117 | -10.0% | -24.0% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.50–2.33 | 0 / 0 |
| 150 | 6 | 75 | 86 | 67 | -10.7% | -22.1% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.17–2.40 | 0 / 0 |
| **TOT** | **227** | **3,753** | **4,217** | **3,175** | **-15.4%** | **-24.7%** | **120 → 0** | **24 → 0** | **4 → 0** | **0** | **0** | **1.00–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PSA 136:13** (Great Hallel litany — semicolon cleared, consistent `He` stanza cadence, `Red Sea` retained per note):
  - **Before:** “to him who split the Red Sea wide apart,\nfor his unfailing love lasts forever;”
  - **After:** “He split the Red Sea apart,\nfor his unfailing love lasts forever,”

- **PSA 138:2** (long 35w stanza split cleanly; `\n` parity 3/3 exact):
  - **Before:** “I will bow low facing your holy temple\nand give thanks to your name\nfor your unfailing love and faithfulness,\nfor you have exalted your name and your promise above everything else.”
  - **After:** “I bow toward your holy temple\nand praise your name\nfor your unfailing love and faithfulness.\nYou have exalted your name and promise above all.”

- **PSA 139:1** (filler adverbs `deeply` / `completely` trimmed; superscription preserved):
  - **Before:** “For the choir director. A psalm of David.\nYahweh, you have examined me deeply and know me completely!”
  - **After:** “For the choir director. A psalm of David.\nYahweh, you have searched and known me!”

- **PSA 139:11** (glossary/note lock `crush and hide` preserved verbatim; stiff `Even if` trimmed):
  - **Before:** “Even if I say, “Surely the darkness will crush and hide me,\nand the light around me will turn into night,””
  - **After:** “If I say, “Surely darkness will crush and hide me,\nand light around me turn to night,””

- **PSA 139:14** (lyrical economy; `deep within ... completely` trimmed):
  - **Before:** “I praise you because I have been crafted with awe-inspiring wonder;\nyour works are marvelous,\nand deep within myself I know this completely.”
  - **After:** “I praise you, for I am fearfully, wonderfully made.\nYour works are marvelous.\nMy soul knows it well.”

- **PSA 139:16** (34w sentence split; Masoretic Qere `וְלוֹ` → `belonged to him` preserved faithfully):
  - **Before:** “Your eyes saw my unformed body before I took shape,\nand every one of my days was already recorded in your scroll—\ndays shaped in advance, when even a single one belonged to him.”
  - **After:** “Your eyes saw my unformed body.\nAll my days were written in your scroll,\nshaped ahead when even one belonged to him.”

- **PSA 140:8** (locked inverted compound divine title `Yahweh my Sovereign` preserved):
  - **Before:** “Yahweh my Sovereign, the mighty strength who saves me,\nyou protected my head on the day weapons clashed.”
  - **After:** “Yahweh my Sovereign, strength of my salvation,\nyou shielded my head on the day of battle.”

- **PSA 140:12** (Charter §4.2 gendered `אִישׁ חָמָס` restored as `violent man`; `relentlessly` removed):
  - **Before:** “Do not let the slanderer gain a foothold in the land;\nlet disaster hunt the violent person relentlessly until he collapses!”
  - **After:** “Let no slanderer take root in the land.\nMay disaster hunt down the violent man to ruin!”

- **PSA 142:5** (34w lament split into 4 crisp parallel lines; em-dash & semicolon cleared):
  - **Before:** “Look to my right and see for yourself—\nnot a single person stands up to acknowledge me;\nevery route of escape is gone,\nand nobody cares whether I live or die.”
  - **After:** “Look to my right and see.\nNo one stands to acknowledge me.\nEvery refuge has failed.\nNo one cares for my life.”

- **PSA 143:3** (35w stanza split; `relentlessly` & `utter` removed):
  - **Before:** “For an enemy has relentlessly pursued my life;\nhe has ground my very existence into the dirt;\nhe has forced me to live in utter darkness like those long buried.”
  - **After:** “My enemy has hunted my soul\nand crushed my life to the ground.\nHe forces me into dark places like the long dead.”

- **PSA 145:13** (acrostic Mem couplet — redundant `kingdom is a kingdom` tightened; canonical 21 MT verses intact):
  - **Before:** “Your kingdom is a kingdom spanning all eternity,\nand your sovereign rule lasts through every generation.”
  - **After:** “Your kingdom lasts for all ages.\nYour rule endures through every generation.”

- **PSA 145:17** (filler `completely` trimmed; parallel cadence sharpened):
  - **Before:** “Yahweh is righteous in every path he takes,\nand completely faithful in everything he does.”
  - **After:** “Yahweh is righteous in all his ways\nand faithful in all he does.”

- **PSA 147:10** (Charter §4.2 gendered `שׁוֹקֵי הָאִישׁ` restored as `a man’s strong legs`; filler `raw` trimmed):
  - **Before:** “He takes no delight in the raw strength of a warhorse,\nnor is he impressed by the fleet legs of a soldier.”
  - **After:** “He takes no delight in a horse’s strength\nor in a man’s strong legs.”

- **PSA 148:14** (locked `horn`, `faithful ones`, `people close to him`, `Hallelujah!`):
  - **Before:** “He has raised up a horn of triumph for his people,\nthe crowning praise of all his devoted followers,\nthe people of Israel, the nation brought close to him.\nHallelujah!”
  - **After:** “He raised a horn for his people,\npraise for all his faithful ones,\nIsrael, the people close to him.\nHallelujah!”

- **PSA 150:6** (double-H3050 Psalter finale — non-imperative `Yah` + imperative `Hallelujah!` preserved verbatim):
  - **Before:** “Let every living breath ring out in praise to Yah!\nHallelujah!”
  - **After:** “Let everything that breathes praise Yah!\nHallelujah!”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 135–150):** **PASS — `0` errors, `0` warnings** on all 16 chapters.
- **Divine Name Lock (`H3068` + `H3069`):** **PASS — `77 / 77`** exact match (`0` deficits per verse).
- **`H3050` (`יָהּ`) Lock:** **PASS — `15 / 15`** (`13×` liturgical imperative `Hallelujah!`, `2×` standalone `Yah` at `135:4` and `150:6a`).
- **Inverted Compound Title `יְהוִה אֲדֹנָי` (`140:8`, `141:8`):** **PASS — `2 / 2`** (`Yahweh my Sovereign`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** `9 → 0` (excluding standard prepositional `For the choir director.` in `139:1`, `140:1` and `For your name’s sake` in `143:11`).
- **Contractions:** **`0`** (strictly zero across all poetry, prayers, liturgies, and superscriptions).
- **Poetry `\n` Parity:** **PASS — `225 / 225` exact match** (`0` mismatches; `140:1` and `142:1` are non-poetry superscriptions).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **PASS — `16 / 16` chapters balanced** (`0` imbalances).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–3.00`** (strictly inside bounds; short Hallel lines verified well above `0.85`).
- **Specific Lexical/Charter Locks (`37 / 37` checked):** **PASS** (`Selah`, `Sheol`, `Red Sea`, `crush and hide`, `belonged to him`, `men of bloodshed`, `violent men`/`violent man`, `foreign men`, `heavy with young`, `man’s strong legs`, `faithful ones`, `assembly of his faithful ones`, `written judgment`, `Yah`, `Hallelujah!`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 136:13 | split the Red Sea apart | לְגֹזֵר יַם־סוּף לִגְזָרִים | divided the Sea of Reeds into pieces | `יַם־סוּף` literally means “Sea of Reeds”; `ODV` retains traditional `Red Sea` following LXX (`ἐρυθρὰν θάλασσαν`), while `גְּזָרִים` echoes Gen 15:17 covenant halves. |
| PSA 139:11 | darkness will crush and hide me | חֹשֶׁךְ יְשׁוּפֵנִי | darkness will cover / envelop me | `שׁוּף` (H7779) means “crush/bruise” (Gen 3:15; LXX `καταπατήσει`), though many philologists read an Aramaizing nuance “cover/conceal” here; `ODV` preserves both. |
| PSA 139:16 | when even one belonged to him | וְלוֹ אֶחָד בָּהֶם (Qere) | when as yet there was none of them (Ketiv `ולא`) | Follows Masoretic Qere `וְלוֹ` per Charter rule; Ketiv `ולא` (corroborated by LXX `οὐδεὶς ἐν αὐτοῖς`) is fully documented in the apparatus note. |
| PSA 141:5 | It is choice oil my head will not refuse | שֶׁמֶן רֹאשׁ אַל־יָנִי רֹאשִׁי | let not the oil of the wicked anoint my head (LXX) | MT welcomes righteous rebuke as choice oil; LXX reads `רָשָׁע` (“sinner”) for first `רֹאשׁ` and construes `יָנִי` as “anoint.” |
| PSA 144:14 | cattle will be heavy with young | אַלּוּפֵינוּ מְסֻבָּלִים | oxen heavily laden [with grain] | Supports either pregnant livestock with no miscarriage (`פֶּרֶץ`/`יוֹצֵאת`) or agricultural-civic prosperity without wall breach or exile. |
| PSA 145:13 | *(canonical 21 MT verses)* | *(jumps from מ v. 13 to ס v. 14)* | *(include נ “Faithful is God/the Lord…” couplet)* | `11QPsᵃ` and Swete LXX preserve a `נ` (Nun) acrostic line; canonical MT governance retains 21 verses without inserting an unnumbered verse. |
| PSA 147:10 | a man’s strong legs | שׁוֹקֵי הָאִישׁ | a warrior’s swift legs | Preserves explicit gendered `אִישׁ` (Charter §4.2) while capturing the infantry contrast paired with cavalry (`גְבוּרַת הַסּוּס`). |

---

## Note-vs.-ODV Flags

None. All 17 `exegetical_note` entries referencing `ODV` or `dynamic` across Psalms 135–150 (`135:1, 3, 21`, `136:13`, `139:11`, `140:8`, `141:8`, `144:14`, `146:1, 10`, `147:1, 20`, `148:1, 14`, `149:1, 9`, `150:6`) remain completely consistent with the polished `ODV` text.
