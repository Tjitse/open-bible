# OT Batch W13 — `ODV` (`dynamic`) Polish Audit: Proverbs 11–20

- **Scope:** `json/ot/PRO/ch_11.json` through `ch_20.json` (`10` chapters, `296` verses — all `is_poetry: true`)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PRO\ch_11.json`–`ch_20.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_11.json`–`ch_20.json`:

| State | SHA-256 |
|---|---|
| **Before** | `712441b68b822229d5743ccd5325fd24d66214a4cb7b07f62afb45a7b53761a6` |
| **After** | `712441b68b822229d5743ccd5325fd24d66214a4cb7b07f62afb45a7b53761a6` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 11 | 31 | 462 | 511 | 362 | -21.6% | -29.2% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.29–2.14 | 0 / 0 |
| 12 | 28 | 412 | 456 | 317 | -23.1% | -30.5% | 0 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.20–2.50 | 0 / 0 |
| 13 | 25 | 357 | 396 | 287 | -19.6% | -27.5% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.14–2.14 | 0 / 0 |
| 14 | 35 | 546 | 592 | 425 | -22.2% | -28.2% | 0 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.12–2.33 | 0 / 0 |
| 15 | 33 | 494 | 529 | 370 | -25.1% | -30.1% | 0 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.11–2.33 | 0 / 0 |
| 16 | 33 | 501 | 562 | 415 | -17.2% | -26.2% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.00–2.29 | 0 / 0 |
| 17 | 28 | 438 | 517 | 375 | -14.4% | -27.5% | 2 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.20–2.67 | 0 / 0 |
| 18 | 24 | 351 | 409 | 292 | -16.8% | -28.6% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.00–2.50 | 0 / 0 |
| 19 | 29 | 442 | 546 | 369 | -16.5% | -32.4% | 3 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.22–2.14 | 0 / 0 |
| 20 | 30 | 453 | 554 | 373 | -17.7% | -32.7% | 5 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.12–2.50 | 0 / 0 |
| **TOT** | **296** | **4,456** | **5,072** | **3,585** | **-19.5%** | **-29.3%** | **17 → 0** | **7 → 0** | **0 → 0** | **0** | **0** | **1.00–2.67** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PRO 11:24** (semicolon eliminated, tightened from 21w to 13w while keeping rhythmic antithesis):
  - **Before:** “One person gives generously and ends up richer than before;\nanother holds back more than is right and slips into poverty.”
  - **After:** “One gives freely and grows richer.\nAnother withholds and falls into poverty.”

- **PRO 13:24** (Charter §4.2 gendered `son` preserved, wordiness cut 24w → 16w):
  - **Before:** “A parent who holds back the rod acts as if he hates his son,\nbut one who loves him disciplines him early and carefully.”
  - **After:** “Whoever withholds the rod hates his son,\nbut he who loves him disciplines him early.”

- **PRO 15:11** (em-dash removed, locked `Sheol` and `Abaddon` preserved, `Yahweh` retained):
  - **Before:** “Even Sheol and Abaddon lie bare before Yahweh—\nhow much more the inner hearts of all human beings!”
  - **After:** “Sheol and Abaddon lie bare before Yahweh.\nHow much more every human heart!”

- **PRO 16:5** (semicolon removed, bloat trimmed, `Yahweh` preserved):
  - **Before:** “Yahweh detests every person with a proud heart;\ncount on it, such a person will not escape punishment.”
  - **After:** “Yahweh detests every proud heart.\nCount on it, the proud will be punished.”

- **PRO 17:15** (em-dash replaced with crisp colon, punchy judicial maxim):
  - **Before:** “Acquitting the guilty and condemning the innocent—\nYahweh detests both of them equally.”
  - **After:** “Acquitting the guilty and condemning the innocent:\nYahweh detests both alike.”

- **PRO 18:24** (Charter §4.2 `man` and `brother` restored matching `אִישׁ`/`אָח`):
  - **Before:** “Surrounding yourself with casual friends can ruin you,\nyet a devoted friend stays nearer than kin.”
  - **After:** “A man of many companions comes to ruin,\nbut a true friend sticks closer than a brother.”

- **PRO 19:7** (rare 3-colon tricolon preserved with exact 2 `\n` breaks, `brothers` matching `אֲחֵי`, semicolon removed, Qere `belong to him` retained):
  - **Before:** “All of a poor person’s own relatives shun him,\nand his friends distance themselves even more;\nhe chases after their promises, yet hollow words are all that belong to him.”
  - **After:** “All the poor man’s brothers shun him,\nand his friends pull farther away.\nHe chases their promises, yet only words belong to him.”

- **PRO 20:9** (semicolon removed, filler `completely` trimmed, outer `“ ”` quotes balanced):
  - **Before:** “Who can honestly claim, “I have kept my heart completely pure;\nI am free from all my sin”?”
  - **After:** “Who can say, “I have kept my heart pure.\nI am free from my sin”?”

- **PRO 20:28** (exact repetition of glossary-locked `Unfailing love` matching doubled Hebrew `חֶסֶד`):
  - **Before:** “Unfailing love and faithfulness keep a king secure,\nand his throne stands firm through steadfast love.”
  - **After:** “Unfailing love and faithfulness guard a king.\nUnfailing love upholds his throne.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)` (chs 11–20):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`odv.count("Yahweh") == count(H3068+H3069)`):** **PASS — `42/42` exact match** across all 296 verses (`0` deficits, `0` unprompted insertions; `12:2` adjusted to keep exact 1-to-1 correspondence).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `thoroughly`, `truly`, `really`, `totally`, `entirely`):** `0`.
- **Contractions:** `0` (`0` across all 296 `is_poetry: true` proverbial verses).
- **Poetry `\n` Parity:** **`296/296` exact match** (`295` bicola with `1` `\n` + `PRO 19:7` tricolon with `2` `\n`; `0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **100% balanced** (`0` imbalances).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–2.67`** (strictly inside bounds; lowest ratios `1.00` at `PRO 16:12` and `PRO 18:13`, highest `2.67` at `PRO 17:25`).
- **Glossary & Charter §4.2 locks preserved:** `fear of Yahweh` (`14:26–27; 15:16, 33; 16:6; 19:23`), `Sheol` (`15:11, 24`), `Abaddon` (`15:11`), `scoffer` (`13:1; 14:6; 15:12; 19:25, 29`), `sluggard` (`13:4; 15:19; 19:24; 20:4`), `simple` (`14:15, 18; 19:25`), `unfailing love` (`14:22; 16:6; 20:28`), `father`/`mother`/`son`/`brothers`/`wife`/`man` aligned with Hebrew (`13:24; 17:6, 21; 18:24; 19:7, 14, 18, 26; 20:24`), and note-synced wording kept intact (`16:27` `speech`, `18:17` `until ... arrives`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PRO 11:3 | crookedness ruins the treacherous | סֶלֶף בּוֹגְדִים יְשָׁדֵּם | duplicity destroys them (Ketiv: `וְשָׁדַּם`) | Follows Masoretic Qere `יְשָׁדֵּם` (`destroys them`), matching `OLV`/`OAV`. |
| PRO 14:21 | kind to the humble | מְחוֹנֵן עֲנָוִים | kind to the poor (Ketiv: `עֲנִיִּים`) | Follows Qere `עֲנָוִים` (`humble`, matching `3:34; 16:19`), while LXX reflects Ketiv `πτωχούς`. |
| PRO 16:19 | live humbly with the lowly | שְׁפַל־רוּחַ אֶת־עֲנָוִים | be lowly with the poor (Ketiv: `עֲנִיִּים`) | Follows Qere `עֲנָוִים` (`humble/lowly`), pairing neatly with `שְׁפַל־רוּחַ`. |
| PRO 17:27 | a composed spirit | יְקַר־רוּחַ (Qere) | a cool spirit (Ketiv: `וְקַר־רוּחַ`) | Ketiv `וְקַר` (`cool of spirit`, H7119) vividly conveys emotional poise; Qere `יְקַר` (`precious/rare/composed`, H3368) is followed by all three primary tiers. |
| PRO 19:7 | yet only words belong to him | לוֹ הֵמָּה (Qere) | but they are not there (Ketiv: `לֹא`) | Preserves Qere `לוֹ` (`belong to him`) per apparatus note on the rare tricolon. |
| PRO 20:16 | hold him in pledge for a foreign woman | נָכְרִיָּה (Qere) | hold him in pledge for strangers (Ketiv: `נָכְרִים`) | Follows Qere `נָכְרִיָּה` (`foreign/strange woman`), linking financial folly to chs. 2, 5, 7. |
| PRO 20:20 | snuffed out in deepest darkness | בֶּאֱשׁוּן (Qere) | in the pupil/dead of darkness (Ketiv: `בְּאִישׁוֹן`) | Follows Qere; LXX echoes Ketiv (`the pupils of his eyes will see darkness`). |
| PRO 20:30 | Painful blows scour evil away | תַּמְרוּק (Qere) | a scouring/cleansing treatment (Ketiv: `תַּמְרִיק`) | Preserves `scour` aligned with Qere nominal `תַּמְרוּק` (H8562; cf. Esth 2:3). |

---

## Note-vs.-ODV Flags

None. Both `exegetical_note` entries referencing `ODV`/`dynamic` across Proverbs 11–20 remain fully consistent with the polished `ODV` text:
- `PRO 16:27` (note states `the dynamic tier renders idiomatically as ‘speech’` — `ODV` retains `his speech burns like a scorching fire`).
- `PRO 18:17` (note states `rendered idiomatically as ‘until ... arrives’ in the literary and dynamic renderings` — `ODV` retains `until his opponent arrives and cross-examines him`).
