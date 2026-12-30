# OT Batch W04 — `ODV` (`dynamic`) Polish Audit: Psalms 1–20

- **Scope:** `json/ot/PSA/ch_01.json` through `ch_20.json` (`20` chapters, `263` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PSA\ch_01.json`–`ch_20.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_20.json`:

| State | SHA-256 |
|---|---|
| **Before** | `c819f26bb816614d155c62be84eabd169a6609a7aac8f183999ac08b5ad5eacd` |
| **After** | `c819f26bb816614d155c62be84eabd169a6609a7aac8f183999ac08b5ad5eacd` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 119 | 127 | 98 | -17.6% | -22.8% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.24–2.00 | 0 / 0 |
| 2 | 12 | 198 | 210 | 171 | -13.6% | -18.6% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.33–2.50 | 0 / 0 |
| 3 | 9 | 132 | 133 | 119 | -9.8% | -10.5% | 4 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.25–2.00 | 0 / 0 |
| 4 | 9 | 157 | 185 | 139 | -11.5% | -24.9% | 3 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.17–2.75 | 0 / 0 |
| 5 | 13 | 237 | 269 | 214 | -9.7% | -20.4% | 13 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.44–2.33 | 0 / 0 |
| 6 | 11 | 164 | 186 | 150 | -8.5% | -19.4% | 8 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.10–2.33 | 0 / 0 |
| 7 | 18 | 303 | 340 | 259 | -14.5% | -23.8% | 5 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.10–2.50 | 0 / 0 |
| 8 | 10 | 175 | 177 | 156 | -10.9% | -11.9% | 1 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.50–2.67 | 0 / 0 |
| 9 | 21 | 329 | 355 | 291 | -11.6% | -18.0% | 14 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.44–2.60 | 0 / 0 |
| 10 | 18 | 306 | 345 | 251 | -18.0% | -27.2% | 14 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.20–1.89 | 0 / 0 |
| 11 | 7 | 136 | 137 | 115 | -15.4% | -16.1% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.36–2.00 | 0 / 0 |
| 12 | 9 | 151 | 154 | 134 | -11.3% | -13.0% | 5 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.30–2.20 | 0 / 0 |
| 13 | 6 | 111 | 121 | 101 | -9.0% | -16.5% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.36–2.67 | 0 / 0 |
| 14 | 7 | 137 | 146 | 114 | -16.8% | -21.9% | 3 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.33–2.00 | 0 / 0 |
| 15 | 5 | 103 | 119 | 94 | -8.7% | -21.0% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.46–2.29 | 0 / 0 |
| 16 | 11 | 179 | 212 | 170 | -5.0% | -19.8% | 9 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.38–2.14 | 0 / 0 |
| 17 | 15 | 296 | 341 | 254 | -14.2% | -25.5% | 9 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.62–2.83 | 0 / 0 |
| 18 | 51 | 905 | 939 | 734 | -18.9% | -21.8% | 17 → 0 | 4 → 0 | 2 → 0 | 0 | 0 | 1.12–2.57 | 0 / 0 |
| 19 | 15 | 272 | 313 | 220 | -19.1% | -29.7% | 6 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.67 | 0 / 0 |
| 20 | 10 | 173 | 176 | 137 | -20.8% | -22.2% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.67–2.67 | 0 / 0 |
| **TOT** | **263** | **4,583** | **4,985** | **3,921** | **-14.4%** | **-21.3%** | **129 → 0** | **13 → 0** | **2 → 0** | **0** | **0** | **1.10–2.83** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PSA 1:1** (tightened opening beatitude, 4 lines / 3 `\n` preserved, trailing semicolon cleared):
  - **Before:** `How fortunate is the one\nwho refuses advice from the wicked,\ndoes not linger where sinners tread,\nand never joins the company of mockers;`
  - **After:** `How fortunate is the one\nwho rejects wicked advice,\nshuns the path of sinners,\nand avoids the seat of mockers.`

- **PSA 2:7** (Charter §4.3 anchor preserved verbatim — `have begotten you`, matching `ACT 13:33`, `HEB 1:5`, `HEB 5:5`; redundant `myself` & semicolon removed):
  - **Before:** `I will announce the royal decree:\nYahweh declared to me,\n“You are my son; today I myself have begotten you.`
  - **After:** `I will announce the decree.\nYahweh told me,\n“You are my son. Today I have begotten you.`

- **PSA 6:4** (aposiopesis smoothed without em-dash, padding trimmed):
  - **Before:** `My entire soul is overwhelmed with dread;\nand you, Yahweh—how much longer?`
  - **After:** `My whole soul trembles in dread.\nAnd you, Yahweh, how long?`

- **PSA 8:5–6** (MT-faithful `son of man` and `lower than God` restored, tight rhythmic cadence):
  - **Before (8:5):** `what are mere mortals that you keep them in mind,\nor human beings that you watch over them?`
  - **After (8:5):** `what is a mortal that you keep him in mind,\nor a son of man that you care for him?`
  - **Before (8:6):** `Yet you made them only slightly less than God,\nand placed honor and glory upon them as a crown.`
  - **After (8:6):** `Yet you made him a little lower than God\nand crowned him with glory and honor.`

- **PSA 10:14** (3 lines / 2 `\n` parity preserved, bloat trimmed, semicolon removed):
  - **Before:** `Yet you truly see it; you observe all trouble and sorrow, and you take matters into your own hands.\nThe helpless entrust themselves to you;\nyou have always been the defender of the fatherless.`
  - **After:** `Yet you see trouble and grief, and take them in hand.\nThe helpless entrust themselves to you.\nYou help the fatherless.`

- **PSA 16:10** (stiff `For ` removed, `Sheol`, `faithful one`, and `the Pit` locked per glossary):
  - **Before:** `For you will never surrender my life to Sheol;\nyou will not let your devoted one endure the Pit.`
  - **After:** `You will not abandon my life to Sheol,\nor let your faithful one see the Pit.`

- **PSA 18:1** (32-word superscription clause split cleanly while retaining all 3 `Yahweh` tokens, `servant`, and `hand of Saul`):
  - **Before:** `For the choir director. By Yahweh’s servant David, who sang the words of this song to Yahweh on the day Yahweh rescued him from the grip of all his enemies and from the hand of Saul.`
  - **After:** `For the choir director. Of Yahweh’s servant David. He sang this song to Yahweh on the day Yahweh rescued him from all his enemies and from the hand of Saul.`

- **PSA 18:26 & 18:49** (Charter §4.2 gendered Hebrew idioms restored: `גְּבַר` → `blameless man`; singular `אִישׁ חָמָס` → `a violent man`):
  - **Before (18:26):** `To the loyal you show yourself loyal,\nand to the blameless person you show yourself blameless.`
  - **After (18:26):** `To the loyal you show loyalty.\nTo the blameless man you show yourself blameless.`
  - **Before (18:49):** `who rescues me from my enemies.\nIndeed, you lift me high above those who rise against me,\nand you save me from violent men.`
  - **After (18:49):** `who rescues me from my enemies.\nYes, you lift me above my foes\nand save me from a violent man.`

- **PSA 18:47** (locked `בָּרוּךְ` → `Blessed be my Rock!`, em-dash cleared):
  - **Before:** `Yahweh is alive! Praise be to my Rock!\nMay the God who saves me be exalted—`
  - **After:** `Yahweh lives! Blessed be my Rock!\nMay the God who saves me be exalted:`

- **PSA 19:8 & 19:15** (filler `completely` trimmed, crisp parallel cadence, `my Rock and my Redeemer` preserved):
  - **Before (19:8):** `The instruction of Yahweh is complete and whole, reviving the soul;\nthe testimony of Yahweh is completely reliable, giving wisdom to the inexperienced.`
  - **After (19:8):** `Yahweh’s instruction is whole, reviving the soul.\nYahweh’s testimony is faithful, making the simple wise.`
  - **Before (19:15):** `May the words of my mouth and the quiet thoughts of my heart\nbe completely pleasing in your sight,\nYahweh, my Rock and my Redeemer.`
  - **After (19:15):** `May my mouth’s words\nand my heart’s quiet thoughts please you,\nYahweh, my Rock and my Redeemer.`

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (chs 1–20):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_wisdom.py PSA` (whole-book read-only check):** **0 errors in Psalms 1–20.** (The only 2 errors in the 150-chapter book lie outside this batch at `PSA 27:4` [`YAHWEH_LOW`] and `PSA 32:6` [`POETRY_PARITY`], untouched per scope lock.)
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` deficits across all 263 verses).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For ` outside locked superscription formula `For the choir director`, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Sentences `>= 32` words:** `2 → 0` (baseline `18:1` [32w] and `18:3` [32w] both shortened cleanly).
- **Semicolons (`;`):** `129 → 0`.
- **Em-dashes (`—`):** `13 → 0`.
- **Contractions:** `0` across all 263 verses (0 in poetry, prayers, liturgies, divine speeches, and superscriptions).
- **Poetry `\n` Parity:** **`251 / 251` exact match** (`0` mismatches).
- **OT Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **PASS** (`0` imbalances across all 20 chapters).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.10–2.83`** (strictly inside bounds on every verse).
- **Charter §4.3 & Glossary Locks Verified:**
  - `PSA 2:7` verbatim **`have begotten you`** (exact match to `ACT 13:33`, `HEB 1:5`, `HEB 5:5`).
  - `Sheol` (`6:6, 9:18, 16:10, 18:6`), `Selah` (`3:3, 5, 9; 4:3, 5; 7:6; 9:17 [Higgaion. Selah], 21; 20:4`), `anointed one` (`2:2, 18:51, 20:7`), `steadfast love` (`5:8, 6:5, 13:6, 17:7, 18:51`), `the Pit` (`16:10`), `Blessed be my Rock` (`18:47`), `blameless man` (`18:26`), `violent man` (`18:49`), `son of man` (`8:5`), `lower than God` (`8:6`), `my Rock and my Redeemer` (`19:15`), `For the choir director` (all 12 `לַמְנַצֵּחַ` headings).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PSA 2:9 | You will break them with an iron scepter | תְּרֹעֵם בְּשֵׁבֶט בַּרְזֶל כִּכְלִי יוֹצֵר תְּנַפְּצֵם | You will shepherd/rule them with an iron rod | MT points `תרעם` from `רָעַע II` (`break`), matching `נָפַץ` (`shatter`); LXX reads `רָעָה` (`shepherd`, `ποιμανεῖς`), echoed in Rev 2:27; 19:15. |
| PSA 2:12 | Kiss the son | נַשְּׁקוּ בַר פֶּן יֶאֱנַף וְתֹאבְדוּ דֶרֶךְ כִּי יִבְעַר כִּמְעַט אַפּוֹ אַשְׁרֵי כָּל חוֹסֵי בוֹ | Kiss purely / Lay hold of instruction | Aramaic `בַּר` (`son`) links back to `בְּנִי` in v. 7; competing construals read Hebrew `בַּר II` (`purely`) or LXX `δράξασθε παιδείας` (`take hold of discipline`). |
| PSA 4:5 | Tremble in awe, and do not sin | רִגְזוּ וְאַל תֶּחֱטָאוּ אִמְרוּ בִלְבַבְכֶם עַל מִשְׁכַּבְכֶם וְדֹמּוּ סֶלָה | Be angry, and do not sin | Hebrew `רָגַז` denotes trembling agitation or reverent awe; LXX `ὀργίζεσθε` (`be angry`) is cited verbatim in Eph 4:26. |
| PSA 7:5 | or robbed a foe without cause | אִם גָּמַלְתִּי שׁוֹלְמִי רָע וָאֲחַלְּצָה צוֹרְרִי רֵיקָם | when I rescued my foe without cause | Piel `חָלַץ I` can mean `strip/plunder` (continuing the oath) or standard `deliver/rescue` (parenthetical concession recalling David sparing Saul). |
| PSA 8:6 | a little lower than God | וַתְּחַסְּרֵהוּ מְּעַט מֵאֱלֹהִים וְכָבוֹד וְהָדָר תְּעַטְּרֵהוּ | a little lower than the angels / for a little while lower than the angels | MT `מֵאֱלֹהִים` evokes `imago Dei` (Gen 1:26–27); LXX `παρ᾽ ἀγγέλους` is quoted in Heb 2:7–9. |
| PSA 16:10 | or let your faithful one see the Pit | כִּי לֹא תַעֲזֹב נַפְשִׁי לִשְׁאוֹל לֹא תִתֵּן חֲסִידְךָ לִרְאוֹת שָׁחַת | or let your Holy One see decay | MT `שַׁחַת` (`Pit`) parallels `Sheol`; LXX reads root `שָׁחַת` (`διαφθοράν`, `decay/corruption`), cited in Acts 2:27, 31 and 13:35. |
| PSA 19:5 | Yet their measuring line stretches over the earth | בְּכָל הָאָרֶץ יָצָא קַוָּם וּבִקְצֵה תֵבֵל מִלֵּיהֶם לַשֶּׁמֶשׁ שָׂם אֹהֶל בָּהֶם | Yet their voice goes out through all the earth | MT `קַוָּם` (`measuring line`, H6957) contrasts with LXX `ὁ φθόγγος αὐτῶν` (`their sound/voice`), quoted in Rom 10:18. |
| PSA 20:10 | Save us, Yahweh! May the King answer us when we call! | יְהוָה הוֹשִׁיעָה הַמֶּלֶךְ יַעֲנֵנוּ בְיוֹם קָרְאֵנוּ | Yahweh, save the king! Answer us on the day we call! | Follows MT athnach under `הוֹשִׁיעָה`, making `הַמֶּלֶךְ` the subject (`Yahweh` as King); LXX makes `the king` the object of `save`. |

---

## Note-vs.-ODV Flags

None. `0` `exegetical_note` entries mention `ODV` or `dynamic` directly, and all `30` `exegetical_note` references to `primary tiers` across Psalms 1–20 (`4:5, 9; 5:9; 6:4; 7:5; 8:2, 6; 9:13, 19, 21; 10:2, 5, 10, 12; 11:1, 5, 6, 7; 12:6; 14:3; 16:2; 17:3, 7, 11 [2×], 13, 14; 18:51; 19:14; 20:10`) remain fully consistent with the polished `ODV` text.
