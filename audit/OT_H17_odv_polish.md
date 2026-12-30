# OT Batch H17 ODV Polish Audit — 1 Chronicles 10–19

- **Scope:** `dynamic` (`ODV`) field only in `json/ot/1CH/ch_10.json`–`ch_19.json` (10 chapters, 268 verses, 30 poetry verses: `12:19` [7 lines] and `16:8–36` [62 lines])
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\1CH\ch_10.json`–`ch_19.json`
- **Total Verses Edited:** 237 / 268

## Section 1: Before / After Non-`dynamic` SHA-256

Computed over all non-`dynamic` fields across `1CH` chapters 10–19 (UTF-8 canonical JSON with `sort_keys=True`, stripping only top-level `dynamic` on each verse object):

| State | SHA-256 |
|---|---|
| **Before** | `6ec776a71e492530a82bad56b9eb91a57a722b9e1fa55ab34af38402367dd24d` |
| **After** | `6ec776a71e492530a82bad56b9eb91a57a722b9e1fa55ab34af38402367dd24d` |
| **Match** | **100% IDENTICAL (`True`)** |

## Section 2: Per-Chapter Quantitative Metrics

| Ch | Verses | Poetry | OLV w | ODV before | ODV after | Δ (after−before) | Δ vs OLV | `;` (b→a) | `—` (b→a) | `≥32w` (b→a) | Ratio min–max | `Yahweh` / H3068+H3069 | `errs/warns` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 14 | 0 | 347 | 318 | 283 | −35 | −64 | 0 → 0 | 0 → 0 | 0 → 0 | 1.00–2.00 | 3 / 3 | 0 / 0 |
| 11 | 47 | 0 | 895 | 915 | 803 | −112 | −92 | 2 → 0 | 0 → 0 | 1 → 0 | 1.07–2.24 | 7 / 7 | 0 / 0 |
| 12 | 41 | 1 | 882 | 863 | 734 | −129 | −148 | 9 → 0 | 9 → 0 | 3 → 0 | 1.00–2.33 | 1 / 1 | 0 / 0 |
| 13 | 14 | 0 | 378 | 380 | 297 | −83 | −81 | 1 → 0 | 2 → 0 | 2 → 0 | 1.05–1.81 | 5 / 5 | 0 / 0 |
| 14 | 17 | 0 | 337 | 323 | 275 | −48 | −62 | 1 → 0 | 0 → 0 | 1 → 0 | 1.00–2.12 | 3 / 3 | 0 / 0 |
| 15 | 29 | 0 | 660 | 658 | 539 | −119 | −121 | 8 → 0 | 0 → 0 | 2 → 0 | 1.14–2.00 | 11 / 11 | 0 / 0 |
| 16 | 43 | 29 | 786 | 818 | 715 | −103 | −71 | 14 → 0 | 1 → 0 | 1 → 0 | 1.33–2.38 | 25 / 25 | 0 / 0 |
| 17 | 27 | 0 | 744 | 752 | 641 | −111 | −103 | 2 → 0 | 1 → 0 | 5 → 0 | 0.91–2.12 | 14 / 14 | 0 / 0 |
| 18 | 17 | 0 | 394 | 359 | 316 | −43 | −78 | 0 → 0 | 1 → 0 | 0 → 0 | 0.92–1.73 | 3 / 3 | 0 / 0 |
| 19 | 19 | 0 | 579 | 549 | 421 | −128 | −158 | 1 → 0 | 0 → 0 | 1 → 0 | 1.05–2.27 | 1 / 1 | 0 / 0 |
| **Total** | **268** | **30** | **6,002** | **5,935** | **5,024** | **−911 (−15.3%)** | **−978 (−16.3%)** | **38 → 0** | **14 → 0** | **16 → 0** | **0.91–2.38** | **73 / 73** | **0 / 0** |

*Note on `≥32w`: sentence split uses `(?<=[.!?])[’”]*\s+` so closing quotes terminate sentences cleanly.*

## Section 3: Notable Before / After Samples

- **1 Chronicles 10:13–14** (tightened Saul verdict, dropped `Therefore`, preserved all 3 `Yahweh` tokens)
  - *Before:* `Saul died because of his unfaithfulness to Yahweh: he did not keep the word of Yahweh, and he even consulted a medium for guidance / instead of seeking guidance from Yahweh. Therefore he put Saul to death and turned the kingdom over to David son of Jesse.`
  - *After:* `Saul died for his unfaithfulness to Yahweh. He did not keep Yahweh’s word, and he even consulted a medium for guidance / instead of seeking Yahweh. So he put Saul to death and turned the kingdom over to David son of Jesse.`
- **1 Chronicles 11:5** (natural dialogue contraction inside Jebusite speech)
  - *Before:* `The people of Jebus told David, “You are not getting in here!” Yet David captured the fortress of Zion, which became the City of David.`
  - *After:* `The Jebusites told David, “You’re not getting in here!” Yet David captured the stronghold of Zion, the City of David.`
- **1 Chronicles 11:19** (removed `For ` opener and filler `very`, kept solemn oath uncontracted)
  - *Before:* `He declared, “Far be it from me before my God to do such a thing! Could I drink the blood of these men at the cost of their lives? For they risked their very lives to bring it!” So he refused to drink it. Such were the exploits of the three mighty warriors.`
  - *After:* `He declared, “Far be it from me before my God to do this! Could I drink these men’s blood at the cost of their lives? They risked their lives to bring it!” So he refused to drink it. Such were the deeds of the three mighty warriors.`
- **1 Chronicles 11:23** (split 36w sentence)
  - *Before:* `He also struck down an Egyptian warrior of imposing stature, five cubits tall. The Egyptian carried a spear as thick as a weaver’s beam, but Benaiah went down against him with only a club, tore the spear out of the Egyptian’s hand, and killed him with his own spear.`
  - *After:* `He also killed an Egyptian, a tall man five cubits high. The Egyptian held a spear like a weaver’s beam. Benaiah went down with only a club, wrenched the spear from his hand, and killed him with it.`
- **1 Chronicles 12:19** (poetry oracle, exact 7-line parity, restored vivid `clothed` metaphor for `לָבְשָׁה`, removed `—`)
  - *Before:* `Then the Spirit came upon Amasai, chief of the officers, and he declared:\n“We are yours, David,\nand we stand with you, son of Jesse!\nPeace—peace to you,\nand peace to all who help you,\nfor your God helps you!”\nSo David welcomed them and made them leaders over his troops.`
  - *After:* `Then the Spirit clothed Amasai, chief of the officers, and he cried:\n“We are yours, David,\nand with you, son of Jesse!\nPeace, peace to you,\nand peace to those who help you,\nfor your God helps you!”\nSo David welcomed them and set them as troop leaders.`
- **1 Chronicles 12:20** (split 35w sentence, natural dialogue contraction `It’ll`)
  - *Before:* `Some men from Manasseh also defected to David when he marched with the Philistines to fight Saul. Yet David and his men did not help the Philistines, because the Philistine rulers conferred together and sent him away, saying, “It will cost us our heads if he defects back to his master Saul!”`
  - *After:* `Some from Manasseh also defected to David when he marched with the Philistines against Saul. Yet they did not help the Philistines. The Philistine rulers took counsel and sent him away, saying, “It’ll cost us our heads if he defects to his master Saul!”`
- **1 Chronicles 12:41** (removed both `—`, split 40w sentence)
  - *Before:* `In addition, their neighbors from as far away as Issachar, Zebulun, and Naphtali brought food on donkeys, camels, mules, and oxen—abundant supplies of flour, fig cakes, raisin clusters, wine, olive oil, cattle, and sheep—for there was great joy throughout Israel.`
  - *After:* `Neighbors from as far as Issachar, Zebulun, and Naphtali brought food on donkeys, camels, mules, and oxen. They brought flour, fig cakes, raisin clusters, wine, oil, cattle, and sheep in abundance, for joy filled Israel.`
- **1 Chronicles 13:2** (split 62w sentence, trimmed padding)
  - *Before:* `Then David addressed the entire assembly of Israel: “If this seems right to you, and if it is the will of Yahweh our God, let us send word far and wide to the rest of our fellow Israelites throughout every region of Israel, as well as to the priests and Levites in their towns and pasturelands, so that they may join us.`
  - *After:* `He told all Israel’s assembly, “If this seems good to you and is from Yahweh our God, let us send word far and wide to our brothers left across all Israel. Let us also summon the priests and Levites in their towns and pasturelands to join us.`
- **1 Chronicles 13:6** (removed both `—`, split 35w sentence)
  - *Before:* `David and all Israel went up to Baalah, also known as Kiriath-jearim in Judah, to bring up from there the ark of God—of Yahweh, who is enthroned above the cherubim—the ark called by his name.`
  - *After:* `David and all Israel went up to Baalah, that is, Kiriath-jearim in Judah. They went to bring up the ark of God, Yahweh enthroned above the cherubim, called by his Name.`
- **1 Chronicles 15:13** (preserved `ordinance` for `מִשְׁפָּט`, crisp two-sentence indictment)
  - *Before:* `Because you were not the ones carrying it the first time, Yahweh our God broke out in judgment against us, since we failed to seek him in the way he prescribed.”`
  - *After:* `Because you did not carry it the first time, Yahweh our God broke out against us. We did not seek him according to the ordinance.”`
- **1 Chronicles 16:8, 25, 34** (Psalm of Thanksgiving: exact `\n` parity, zero `;`, uncontracted, `unfailing love` aligned with `HISTORICAL_glossary.json` and `2SA 7:15`)
  - *Before (16:8):* `Give thanks to Yahweh and call on his name;\ntell all the peoples about his great deeds.`
  - *After (16:8):* `Give thanks to Yahweh and call on his name.\nMake his deeds known among the peoples.`
  - *Before (16:25):* `For Yahweh is great and most worthy of praise;\nhe is to be held in awe above all gods.`
  - *After (16:25):* `Because Yahweh is great and worthy of praise,\nhe is to be revered above all gods.`
  - *Before (16:34):* `Give thanks to Yahweh, for he is good;\nhis steadfast love endures forever.`
  - *After (16:34):* `Give thanks to Yahweh, for he is good.\nHis unfailing love endures forever.`
- **1 Chronicles 17:11–14** (Davidic covenant aligned with `2SA 7` cadence while preserving MT Chronicles exclusives)
  - *After (17:11):* `When your days end and you go to join your ancestors, I will raise up your offspring after you, one of your own sons. I will establish his kingdom.`
  - *After (17:12):* `He is the one who will build a house for me, and I will establish his throne forever.`
  - *After (17:13):* `I will be a father to him, and he will be a son to me. I will never withdraw my unfailing love from him, as I withdrew it from the one before you.`
  - *After (17:14):* `Instead, I will keep him secure in my house and my kingdom forever. His throne will stand firm forever.’”`
- **1 Chronicles 17:21** (removed `—`, split 45w sentence)
  - *Before:* `And what other nation on earth is like your people Israel—the one nation God went out to redeem as his own people, making a name for yourself through great and awesome deeds as you drove out nations before your people, whom you rescued from Egypt?`
  - *After:* `What other nation on earth compares with your people Israel? God went out to redeem them as his own. You made a name through great, awesome deeds, driving out nations before the people you redeemed from Egypt.`
- **1 Chronicles 18:8 & 18:11** (removed `enormous` and `—`)
  - *After (18:8):* `From Tibhath and Cun, Hadadezer’s cities, David took large amounts of bronze. Solomon later used it for the bronze Sea, the pillars, and the bronze vessels.`
  - *After (18:11):* `King David dedicated these to Yahweh, with the silver and gold taken from all the nations: Edom, Moab, the Ammonites, the Philistines, and Amalek.`
- **1 Chronicles 19:3 & 19:6** (removed `really` and `thoroughly`, natural dialogue contraction `Haven’t`, split 33w sentence)
  - *After (19:3):* `the Ammonite officials told Hanun, “Do you think David is honoring your father by sending comforters? Haven’t his servants come to inspect, overthrow, and spy out the land?”`
  - *After (19:6):* `When the Ammonites saw they had made themselves despised by David, Hanun and his people sent one thousand talents of silver. They hired chariots and horsemen from Aram-naharaim, Aram-maacah, and Zobah.`

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("1CH", ch, src, tr)`:** `errs=[]`, `warns=[]` on **all 10 chapters** (10–19).
- **`verify_historical.py 1CH` (full book, 29 ch, 943 vv):** `Status: PERFECT (0 errors, 0 warnings)` — `auditor_model: 29/29`, `H3068=175, H3069=0 | OAV YHWH=175, OLV Yahweh=175, ODV Yahweh=175`, `Poetry: 30/30`, `K/Q noted: 40/40 (41 pairs)`.
- **Divine Name Lock (Batch H17):** `73 / 73` exact per-verse match (`count(ODV Yahweh) == count(H3068 + H3069)`, 0 collapses). All-caps `LORD`: **0**.
- **Archaic `shall`:** **0** (`\bshall\b` = 0 across ch 10–19).
- **Contractions:** **0** in narrative prose, prayers, divine speeches, prophetic oracles, covenant formulas, and all 30 `is_poetry: true` verses (`12:19`, `16:8–36`). Only 3 natural curly-apostrophe contractions appear inside conversational human dialogue: `11:5` (`You’re`), `12:20` (`It’ll`), `19:3` (`Haven’t`).
- **Typography & Encoding:**
  - `;` = **0** | `—` = **0** | Sentences `≥32w` = **0**
  - ASCII quotes (`'`/`"`) = **0** | Single brackets `[...]` = **0** | Markdown (`*`/`_`) = **0** | Unicode NFC = **100% clean**
  - Exact curly quote balance per chapter (outer `“ ”`, nested `‘ ’`, apostrophes `’`):
    - ch 10: `“=1 ”=1 | ‘=0 ’=4`
    - ch 11: `“=5 ”=5 | ‘=1 ’=11`
    - ch 12: `“=3 ”=3 | ‘=0 ’=7`
    - ch 13: `“=2 ”=2 | ‘=0 ’=8`
    - ch 14: `“=4 ”=4 | ‘=0 ’=2`
    - ch 15: `“=2 ”=2 | ‘=0 ’=8`
    - ch 16: `“=6 ”=6 | ‘=0 ’=2`
    - ch 17: `“=5 ”=5 | ‘=3 ’=6`
    - ch 18: `“=0 ”=0 | ‘=0 ’=5`
    - ch 19: `“=4 ”=4 | ‘=0 ’=5`
- **OT Ratio Band:** Strictly **`0.91–2.38`** (well inside `[0.85, 4.20]`, 0 floor warnings).
- **Poetry Parity:** Exact `\n` line-break parity matching `literary` on all 30 `is_poetry: true` verses (`12:19`: 6 `\n` / 7 lines; `16:8–36`: 33 `\n` / 62 lines); 0 unexpected `\n` in prose.
- **Formatting:** All 10 JSON files saved UTF-8 with `json.dump(..., ensure_ascii=False, indent=2)` + trailing newline.
- **Special Checks:** `1CH 16:1` preserves `fellowship offerings` matching its `exegetical_note` quote; `1CH 16:8–36` kept majestic and uncontracted; `1CH 17:11–14` aligned with `2SA 7` while preserving Chronicles’ MT distinctives (`one of your own sons`, `my house and my kingdom`, omitted discipline clause and Saul’s name).

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 1CH 11:11 | `chief of the officers` | `רֹאשׁ הַשָּׁלִישִׁים` (Qere) | `chief of the Thirty` (Ketiv `השלושים`, LXX) | Follows Masoretic Qere (also at `12:19`); Ketiv and LXX read `Thirty`, referring to David’s elite corps. |
| 1CH 11:22 | `two lion-like champions of Moab` | `שְׁנֵי אֲרִיאֵל מוֹאָב` | `two sons of Ariel of Moab` | `אֲרִיאֵל` creates a wordplay with `הָאֲרִי` (`the lion`) in the next clause. |
| 1CH 12:15 | `The least matched a hundred, and the greatest a thousand.` | `אֶחָד לְמֵאָה הַקָּטָן וְהַגָּדוֹל לְאָלֶף` | `the least was commander over a hundred, and the greatest over a thousand` | Ambiguous terse idiom can express either heroic combat prowess or military rank. |
| 1CH 12:34 | `holding rank with undivided hearts` | `וְלַעֲדֹר בְּלֹא־לֵב וָלֵב` | `ready to help with undivided loyalty` (LXX `βοηθῆσαι`) | Late Biblical Hebrew `עָדַר` parallels `עֹדְרֵי מַעֲרָכָה` (`12:39`, `keep rank`), while LXX reads Aramaic `help`. |
| 1CH 15:22 | `chief of the Levites in music` | `שַׂר־הַלְוִיִּם בַּמַּשָּׂא` | `chief of the Levites over the carrying` (transport of the ark) | `מַשָּׂא` (`lifting`) fits either singing/music (LXX `τῶν ᾠδῶν`, supported by `15:27`) or bearing the ark (`Num 4:15`). |
| 1CH 16:3 | `a portion of meat` | `אֶשְׁפָּר` | `a date cake` | Rare noun attested only here and `2 Sam 6:19`; traditional rendering `portion of meat` competes with Semitic etymology `date cake`. |
| 1CH 17:17 | `as a man of high rank` | `כְּתוֹר הָאָדָם הַמַּעֲלָה` | `as in a vision of an exalted man` (LXX `ὡς ὅρασις ἀνθρώπου`) | Celebrated crux recasting `2 Sam 7:19` (`charter for humanity`); Chronicles reads `rank/order of high degree`. |

## Note-vs.-ODV Flags

None. (During polish, `1CH 16:1` retained `ODV ‘fellowship offerings’` to stay aligned with its `exegetical_note`; `1CH 16:34`, `16:41`, and `17:13` use `unfailing love` per `HISTORICAL_glossary.json` and `2SA 7:15`, while their notes cite the Hebrew gloss `steadfast love, covenant loyalty`.)
