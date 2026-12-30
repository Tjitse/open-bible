# OT Batch H09 — ODV (`dynamic`) Editorial Polish Audit: 2 Samuel 1–12

- **Scope:** `json/ot/2SA/ch_01.json` through `ch_12.json` (12 chapters, 295 verses)
- **Field Modified:** Top-level `dynamic` (`ODV`) only; all other fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) untouched.
- **Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2SA\ch_01.json`–`ch_12.json`
- **Encoding & Formatting:** UTF-8 (`json.dump(..., ensure_ascii=False, indent=2)` + trailing newline), Unicode NFC clean.

## Section 1: Before/After Non-`dynamic` SHA-256

Computed across all 12 chapters (`ch_01.json`–`ch_12.json`) over all JSON data with every verse’s `dynamic` field removed (`json.dumps(d_copy, ensure_ascii=False, sort_keys=True).encode('utf-8')`):

| State | SHA-256 |
|---|---|
| **Before** | `152747442391821149112a28c913bea791070836a955546e1f2110eb2ba05098` |
| **After** | `152747442391821149112a28c913bea791070836a955546e1f2110eb2ba05098` |
| **Match** | **IDENTICAL (`True`)** |

## Section 2: Per-Chapter Quantitative Metrics

| Ch | VV | OLV | ODV Before | ODV After | Delta (vs. Before) | Delta (vs. OLV) | `;` | `—` | `>=32w` (q-aware) | `shall` | Ratio Min–Max | Audit Errs | Audit Warns |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 27 | 673 | 670 | 551 | -119 | -122 | 0 | 0 | 0 | 0 | 1.00–2.17 | 0 | 0 |
| 2 | 32 | 860 | 839 | 670 | -169 | -190 | 0 | 0 | 0 | 0 | 0.91–1.73 | 0 | 0 |
| 3 | 39 | 1131 | 1130 | 881 | -249 | -250 | 0 | 0 | 0 | 0 | 0.90–1.80 | 0 | 0 |
| 4 | 12 | 425 | 396 | 316 | -80 | -109 | 0 | 0 | 0 | 0 | 1.08–1.68 | 0 | 0 |
| 5 | 25 | 585 | 600 | 497 | -103 | -88 | 0 | 0 | 0* | 0 | 1.00–2.40 | 0 | 0 |
| 6 | 23 | 646 | 630 | 521 | -109 | -125 | 0 | 0 | 0* | 0 | 1.07–2.17 | 0 | 0 |
| 7 | 29 | 835 | 848 | 691 | -157 | -144 | 0 | 0 | 0 | 0 | 0.91–2.30 | 0 | 0 |
| 8 | 18 | 402 | 390 | 341 | -49 | -61 | 0 | 0 | 0 | 0 | 0.93–1.67 | 0 | 0 |
| 9 | 13 | 377 | 372 | 299 | -73 | -78 | 0 | 0 | 0 | 0 | 1.06–1.60 | 0 | 0 |
| 10 | 19 | 558 | 552 | 420 | -132 | -138 | 0 | 0 | 0 | 0 | 1.00–2.27 | 0 | 0 |
| 11 | 27 | 772 | 777 | 608 | -169 | -164 | 0 | 0 | 0 | 0 | 0.93–2.00 | 0 | 0 |
| 12 | 31 | 919 | 978 | 754 | -224 | -165 | 0 | 0 | 0 | 0 | 1.00–1.88 | 0 | 0 |
| **Total** | **295** | **8183** | **8182** | **6549** | **-1633 (-20.0%)** | **-1634 (-20.0%)** | **0** | **0** | **0** | **0** | **0.90–2.40** | **0** | **0** |

- **Baseline punctuation & length before polish:** `;` = `11`, `—` = `34`, naive `>=32w` = `33`, `shall` = `0`, ratio `1.00–2.65`.
- *Note on `>=32w`:* Under a quote-aware sentence splitter (`(?:(?<=[.!?])|(?<=[.!?][”’]))\s+`), **0** sentences across all 12 chapters reach 32 words. Under a naive splitter that ignores closing `”`/`’` after `.` or `,`, two verses (`5:8` and `6:12`) appear as single spans of 37w each, but each consists of two clear sentences (19w + 18w).

## Section 3: Notable Before / After Samples

- **2SA 1:21 (Song of the Bow, `is_poetry: true`, 3 lines preserved):**
  - *Before:* `Mountains of Gilboa, may no dew or rain ever touch you, nor any fields bring forth grain for sacred offerings,` / `for on your slopes the shield of mighty warriors was cast aside in disgrace—` / `even Saul’s own shield, not anointed with oil.`
  - *After:* `Mountains of Gilboa, may no dew or rain touch you, nor fields yield sacred offerings.` / `For there the shield of mighty warriors lay defiled,` / `Saul’s shield, unanointed with oil.`
- **2SA 1:23 (Song of the Bow, `is_poetry: true`, 4 lines preserved, `;` and `—` eliminated):**
  - *Before:* `Saul and Jonathan—so dearly loved, so gracious—` / `in life they stood together, and even death could not part them;` / `they moved more swiftly than eagles,` / `and their strength surpassed the lion’s.`
  - *After:* `Saul and Jonathan, beloved and gracious,` / `united in life, and in death unparted.` / `They were swifter than eagles,` / `and stronger than lions.`
- **2SA 3:13 (conversational dialogue contraction, `—` removed, tightened):**
  - *Before:* `David answered, “Very well, I will make a covenant with you—but on one condition: you will not appear in my presence unless you bring Saul’s daughter Michal with you when you come to see me.”`
  - *After:* `David replied, “Very well, I’ll make a covenant with you. One condition, though: you won’t see my face unless you bring Saul’s daughter Michal with you.”`
- **2SA 3:34 (Abner’s lament, `is_poetry: true`, 4 lines preserved, `;` eliminated, uncontracted):**
  - *Before:* `Your hands were never tied,` / `nor were your feet chained in bronze shackles;` / `instead, you fell like a victim before treacherous men.”` / `At that, all the people broke into weeping for him all over again.`
  - *After:* `Your hands were never bound,` / `nor your feet chained in bronze shackles.` / `You fell like a victim before wicked men.”` / `Then all the people wept for him again.`
- **2SA 7:12–16 (Davidic Covenant, uncontracted, `—` and `;` removed, glossary locks intact):**
  - *Before (7:12):* `When the span of your life reaches its close and you rest beside your ancestors, I will raise up your own offspring to succeed you—a son born of your own body—and I will firmly establish his kingdom.`
  - *After (7:12):* `When your days end and you rest with your ancestors, I will raise up your offspring after you, born of your own body. I will establish his kingdom.`
  - *Before (7:16):* `Your house and your kingdom will endure securely before you forever; your throne will stand unshaken forever.’”`
  - *After (7:16):* `Your house and your kingdom will endure before you forever. Your throne will stand firm forever.’”`
- **2SA 7:23 (David’s prayer, uncontracted, 54w single span split into 3 clear sentences):**
  - *Before:* `And what other nation on earth compares with your people Israel—the one nation whom God went forth to redeem as his very own people, making his name renowned and performing great and awesome wonders for you and your land, before your people whom you redeemed for yourself from Egypt—from foreign nations and their gods?`
  - *After:* `What other nation on earth compares with your people Israel? God went out to redeem them as his own people and make his name great. He did awesome deeds for your land, before your people redeemed from Egypt, from nations and their gods.`
- **2SA 10:6 (long sentence split, `—` eliminated):**
  - *Before:* `Realizing that they had made themselves utterly detestable to David, the Ammonites sent out and hired Aramean mercenaries from Beth-rehob and Zobah—twenty thousand foot soldiers—along with the king of Maacah with a thousand men, and twelve thousand men from Tob.`
  - *After:* `Realizing they had become detestable to David, the Ammonites hired Aramean mercenaries from Beth-rehob and Zobah. They recruited twenty thousand foot soldiers, the king of Maacah with a thousand men, and twelve thousand men from Tob.`
- **2SA 12:13 (Nathan’s confrontation, `;` removed, punchy & unsoftened):**
  - *Before:* `Then David confessed to Nathan, “I have sinned against Yahweh.” Nathan replied to David, “Yahweh has already taken away your sin; you will not die.`
  - *After:* `Then David said to Nathan, “I have sinned against Yahweh.” Nathan answered, “Yahweh has taken away your sin. You will not die.`

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2SA", ch, src, tr)`:** **0 errors, 0 warnings** across all 12 chapters (`ch_01.json`–`ch_12.json`).
- **`verify_historical.verify_book("2SA")` (filtered to ch. 1–12):** **0 errors, 0 warnings**.
- **Divine Name Lock (Charter §5.1):** Every verse in ch. 1–12 satisfies `count(\bYahweh\b) >= count(H3068 + H3069)`. **0** occurrences of all-caps `LORD`.
- **Compound Title Lock (`H136 + H3069`):** All 7 occurrences across `7:18, 19 (2×), 20, 22, 28, 29` preserve **`Sovereign Yahweh`**.
- **Skin-Disease Lock (`H6879`):** `3:29` preserves **`skin disease`**; **0** occurrences of `leprosy`/`leper`/`lepers`/`leprous` across all 12 chapters.
- **Archaic `shall` Gate:** **0** occurrences of `\bshall\b`.
- **Contractions Policy:** **0** contractions in narrative prose, **0** in `is_poetry: true` (`1:19–27`, `3:33–34`), **0** in Yahweh’s oracles (`7:5–16`, `12:7–12`), **0** in David’s prayer (`7:18–29`), and **0** in solemn oaths (`2:27`, `3:9`, `3:35`, `4:9`, `11:11`, `12:5`). Curly-apostrophe (`’`) contractions appear exclusively inside conversational human dialogue (`1:3, 8–10, 13–14`; `2:26`; `3:8, 12–13, 17, 21, 24–25, 38`; `4:8`; `5:6`; `9:3, 7–9`; `10:3, 11`; `11:3, 5, 10, 12, 20–21, 25`; `12:18, 23, 28`).
- **Poetry `\n` Parity:** 100% exact match (`oav == olv == odv`) on all 11 poetic verses (`1:19–27` = `2,4,3,3,4,3,2,3,2` lines; `3:33–34` = `2,4` lines); `0` unexpected `\n` in prose verses.
- **Typography & Integrity:** Outer `“ ”` balanced = PASS; nested `‘ ’` balanced = PASS; ASCII quotes (`'`/`"`) = `0`; single brackets `[...]` = `0`; markdown (`*`/`_`) = `0`; doubled words = `0`; Unicode NFC clean = `100%`; OT ratio band = `0.90–2.40` (strictly within `[0.85, 4.20]`).

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2SA 1:18 | `the Song of the Bow` | `קָשֶׁת` (H7198) | `archery` / `the use of the bow` | MT omits “Song”; older tradition reads instruction in archery, while most interpreters read `קָשֶׁת` as the elegy’s catchword title (linking to 1:22). |
| 2SA 2:27 | `my men would not have stopped chasing their brothers until morning` | `כִּי אָז מֵהַבֹּקֶר נַעֲלָה הָעָם` | `the troops would have gone home peacefully from this very morning` | Counterfactual ambiguity depends on whether Joab refers to Abner’s truce plea (v. 26) or his morning challenge (v. 14). |
| 2SA 3:29 | `holding a spindle` | `מַחֲזִיק בַּפֶּלֶךְ` (H6418) | `leaning on a crutch / staff` | Swete LXX (B) renders `κρατῶν σκυτάλης` (“holding a staff/crutch”), contrasting with MT’s ANE curse reducing warriors to domestic spindle work. |
| 2SA 6:7 | `for his irreverent act` | `עַל־הַשַּׁל` (H7944) | `for his error / indiscretion` | Hapax legomenon cognate with Aramaic `שָׁלוּ` (“negligence, fault”); omitted in Swete LXX (B) and glossed in 1 Chr 13:10 as reaching out to touch the ark. |
| 2SA 7:19 | `Is this how you deal with humanity, Sovereign Yahweh?` | `וְזֹאת תּוֹרַת הָאָדָם` (H8452) | `And this is a charter for humanity!` | Famous crux reading `תּוֹרַת` either as an astonished rhetorical question on divine condescension or as a universal royal/messianic charter (cf. 1 Chr 17:17). |
| 2SA 8:18 | `served as priests` | `כֹּהֲנִים` (H3548) | `served as chief officials / courtiers` | MT states David’s non-Levitical sons were `priests`; glossary locks `priests`, while 1 Chr 18:17 harmonizes to “chief officials at the king’s side” and LXX reads `αὐλάρχαι`. |
| 2SA 12:14 | `given the enemies of Yahweh cause to show contempt` | `נִאֵץ נִאַצְתָּ אֶת־אֹיְבֵי יְהוָה` (H5006) | `utterly spurned Yahweh` *(understanding “enemies of” as euphemism)* | Classic Tiqqun-Soferim-type scribal euphemism preserved in MT and Swete LXX (B); ODV follows the factitive sense documented in the note. |
| 2SA 12:31 | `set them to labor with saws, iron picks, and iron axes, and at the brick kilns` | `וַיָּשֶׂם בַּמְּגֵרָה ... בַּמַּלְבֵּן` (H4404 Qere) | `sawed them with saws ...` *(following 1 Chr 20:3)* | 2 Sam reads `שִׂים` (“set to work,” corvée labor) with Qere `מַלְבֵּן` (“brickworks/brick-kiln”), contrasting with the one-letter shift `וַיָּשַׂר` (“sawed”) in 1 Chr 20:3. |

## Note-vs.-ODV Flags

None. Every `exegetical_note` across 2SA 1–12 that quotes or characterizes `ODV` wording matches our polished text (`2:27`, `3:18`, `4:12`, `6:4`, `6:17`, `7:15`, `7:18`, `7:19`, `12:14`).
