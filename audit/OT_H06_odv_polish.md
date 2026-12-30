# OT Batch H06 ODV Polish Audit — 1 Samuel 9–17

- **Scope:** `json/ot/1SA/ch_09.json` – `ch_17.json` (9 chapters, 285 verses, `dynamic` field ONLY)
- **Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\1SA\ch_09.json` – `ch_17.json`
- **Total verses updated:** `276 / 285`

---

## 1. Before / After Non-`dynamic` SHA-256 Verification

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were stripped of `dynamic` and hashed with SHA-256 (`json.dumps(..., ensure_ascii=False, sort_keys=True)`).

| Scope | SHA-256 | Match |
|---|---|---|
| **Batch Before (1SA 9–17)** | `84d536384004f89bfe486dd29b5f1bcec6ec7d699782d9fa59d7ef9919d2a596` | — |
| **Batch After (1SA 9–17)** | `84d536384004f89bfe486dd29b5f1bcec6ec7d699782d9fa59d7ef9919d2a596` | **IDENTICAL (`True`)** |

Per-chapter non-`dynamic` SHA-256 prefixes (unchanged before and after):
`ch_09`: `c289d20c97e1` · `ch_10`: `85c00f979eb7` · `ch_11`: `93e0c6b766b2` · `ch_12`: `a65de5dc43c5` · `ch_13`: `eceb729f21d5` · `ch_14`: `206ba1295b57` · `ch_15`: `3ecf85331cad` · `ch_16`: `fe78ca6c57e3` · `ch_17`: `6e8818cba0ba`.

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta (vs. Pre) | Delta (vs. OLV) | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | Audit E/W |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 9 | 27 | 874 | 918 | 758 | −160 | −116 | 0 | 0 | 0 | 0 | 0 | 1.09–2.12 | 0 / 0 |
| 10 | 27 | 768 | 771 | 649 | −122 | −119 | 0 | 0 | 0 | 0 | 0 | 1.06–2.75 | 0 / 0 |
| 11 | 15 | 436 | 458 | 362 | −96 | −74 | 0 | 0 | 0 | 0 | 0 | 1.07–2.00 | 0 / 0 |
| 12 | 25 | 707 | 745 | 641 | −104 | −66 | 0 | 0 | 0 | 0 | 0 | 1.14–2.00 | 0 / 0 |
| 13 | 23 | 645 | 641 | 523 | −118 | −122 | 0 | 0 | 0 | 0 | 0 | 1.12–2.60 | 0 / 0 |
| 14 | 52 | 1,515 | 1,472 | 1,154 | −318 | −361 | 0 | 0 | 0 | 0 | 0 | 1.00–2.14 | 0 / 0 |
| 15 | 35 | 903 | 917 | 765 | −152 | −138 | 0 | 0 | 0 | 0 | 0 | 1.05–2.27 | 0 / 0 |
| 16 | 23 | 651 | 655 | 549 | −106 | −102 | 0 | 0 | 0 | 0 | 0 | 1.17–1.94 | 0 / 0 |
| 17 | 58 | 1,615 | 1,588 | 1,267 | −321 | −348 | 0 | 0 | 0 | 0 | 0 | 0.90–2.91 | 0 / 0 |
| **Total** | **285** | **8,114** | **8,165** | **6,668** | **−1,497 (−18.3%)** | **−1,446 (−17.8%)** | **0** | **0** | **0** | **0** | **0** | **0.90–2.91** | **0 / 0** |

*Baseline totals prior to polish:* `; = 14`, `— = 22`, `>=32w = 19` (including sentence-split check across double-closing quotes), `ODV − OLV = +51 (+0.6%)`. All reduced to `0`, with `ODV` now `1,446` words tighter than `OLV` while maintaining full Hebrew fidelity and glossary locks.

---

## 3. Notable Before / After Samples

- **1SA 9:27** *(em-dash split into crisp narrative beat)*
  - Before: As they walked down to the edge of town, Samuel said to Saul, “Tell your servant to go on ahead of us”—and the servant went ahead—“but you stop here for a moment so I can declare God’s message to you.”
  - After: As they reached the edge of town, Samuel told Saul, “Have your servant go on ahead of us.” So the servant went ahead. “Now stop here for a moment, and I will declare God’s message to you.”
- **1SA 11:7** *(44w/36w sentence split cleanly; `Yahweh` retained)*
  - Before: He took a pair of oxen, cut them into pieces, and sent the pieces by messengers throughout the entire territory of Israel with this warning: “This is what will happen to the oxen of anyone who does not march out behind Saul and Samuel!” The dread of Yahweh fell over the people, and they rallied together as one.
  - After: He took a pair of oxen, cut them up, and sent the pieces across Israel by messengers. They carried this warning: “This will happen to the oxen of anyone who refuses to march behind Saul and Samuel!” The dread of Yahweh fell on the people, and they rallied as one.
- **1SA 12:14** *(41w sentence split; all `3× Yahweh` preserved)*
  - Before: If you revere Yahweh and serve him, obey his voice, and do not rebel against Yahweh’s command, and if both you and the king who rules over you remain faithful to Yahweh your God, then all will go well for you.
  - After: Revere Yahweh and serve him. Obey his voice and do not rebel against Yahweh’s command. If both you and your king stay faithful to Yahweh your God, all will go well.
- **1SA 13:14** *(special-care wording *man after his own heart*; `3× Yahweh` & locked `ruler` preserved)*
  - Before: Now, however, your royal line will not endure. Yahweh has already sought out a man whose heart matches his own, and Yahweh has chosen him to lead his people as ruler, because you failed to obey the command Yahweh gave you.”
  - After: Now your royal line will not endure. Yahweh has sought out a man after his own heart, and Yahweh has appointed him ruler over his people, because you failed to obey Yahweh’s command.”
- **1SA 14:6** *(em-dash removed; natural dialogue contraction; `2× Yahweh` preserved)*
  - Before: Jonathan said to his young armor-bearer, “Come on, let us cross over to the outpost of these uncircumcised Philistines. Perhaps Yahweh will act on our behalf, for nothing can stop Yahweh from bringing victory—whether with many soldiers or with only a few.”
  - After: Jonathan told his armor-bearer, “Come on, let’s cross over to those uncircumcised men. Maybe Yahweh will act for us. Nothing can stop Yahweh from saving, whether by many or by few.”
- **1SA 15:22–23** *(poetry `\n` parity 5+4 lines; zero contractions; *to obey is better than sacrifice*)*
  - Before (`15:22`):
    Then Samuel replied:
    “Do burnt offerings and sacrifices truly please Yahweh
    as much as heeding Yahweh’s own voice?
    Know this: heeding him counts for more than sacrifice,
    and paying close heed outweighs the choice fat of rams.
  - After (`15:22`):
    Then Samuel replied:
    “Does Yahweh delight in burnt offerings and sacrifices
    as much as in obeying Yahweh’s voice?
    To obey is better than sacrifice,
    and to heed is better than the fat of rams.
  - Before (`15:23`):
    Defiance is as grave as the sin of divination,
    and willful arrogance rivals wickedness and household gods.
    Since you have cast aside Yahweh’s word,
    he has cast you aside as king.”
  - After (`15:23`):
    Rebellion is like the sin of divination,
    and arrogance is like wickedness and household gods.
    Because you have rejected Yahweh’s word,
    he has rejected you as king.”
- **1SA 16:7** *(special-care wording *Yahweh looks at the heart*; colon smoothed; `2× Yahweh` preserved)*
  - Before: But Yahweh told Samuel, “Pay no attention to his handsome face or his towering build, because I have rejected him. I do not judge the way people do: human beings see only what meets their eyes, while Yahweh looks deep into the heart.”
  - After: But Yahweh told Samuel, “Do not look at his appearance or his towering height, because I have rejected him. I do not judge the way people do. People look at outward appearance, but Yahweh looks at the heart.”
- **1SA 17:45–46** *(David & Goliath: crisp, vivid, dignified; `Yahweh of Hosts` locked; zero `>=32w`)*
  - Before (`17:45`): David answered the Philistine, “You march out against me carrying sword, spear, and bronze javelin, but I step forward to face you in the name of Yahweh of Hosts, the God of Israel’s arrayed armies, whom you have insulted.
  - After (`17:45`): David answered, “You come at me with sword, spear, and bronze javelin. I come at you in the name of Yahweh of Hosts, the God of Israel’s armies, whom you have insulted.
  - Before (`17:46`): Today Yahweh will hand you over to me. I will strike you down and sever your head, and today I will leave the corpses of the Philistine forces for the birds of the sky and the wild animals of the earth to devour. Then the entire world will realize that Israel truly has a God,
  - After (`17:46`): Today Yahweh will hand you over to me. I will strike you down and cut off your head. Today I will leave the Philistine corpses for the birds of the sky and the wild animals of the earth. Then the whole world will know Israel has a God.

---

## 4. Verifier & Gate Results

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("1SA", ch, src, tr)` (ch. 9–17) | **PASS** — `errs=[]`, `warns=[]` on all 9 chapters |
| `verify_historical.py 1SA` (whole-book check, 31 ch / 811 v) | **PASS** — `PERFECT (0 errors, 0 warnings)`, `ODV Yahweh=320 / H3068=320` |
| Per-verse `Yahweh >= count(H3068 + H3069)` | **PASS** — `0` shortfalls across all 285 verses |
| Archaic `shall` (`\bshall\b`) | **PASS** — `0` |
| All-caps `LORD` | **PASS** — `0` |
| Contractions outside `“ ... ”` dialogue or inside `is_poetry: true` | **PASS** — `0` (natural curly-`’` contractions confined to conversational human dialogue; formal oaths, covenant addresses, divine speeches, and poetry remain uncontracted) |
| Poetry `\n` parity (`1SA 15:22`, `15:23`) & prose newlines | **PASS** — exact parity (`5`, `4`); `0` unexpected prose newlines |
| Curly quote balance (outer `“ ”` / nested `‘ ’`) | **PASS** — `0` double-quote balance errors; nested single quotes balanced across every chapter (`0/0, 3/3, 2/2, 2/2, 1/1, 4/4, 2/2, 1/1, 0/0`) |
| Straight ASCII quotes (`'`/`"`) | **PASS** — `0` |
| Single brackets (`[...]`) | **PASS** — `0` |
| Markdown italics (`*`/`_`) | **PASS** — `0` |
| Doubled words | **PASS** — `0` |
| Unicode NFC clean | **PASS** — `0` violations |
| OT Ratio Band `[0.85, 4.20]` | **PASS** — `0.90–2.91` |
| Glossary locks (`H2763` `completely destroy`, `H5057` `ruler`, `H8002` `fellowship offerings`, `H4899` `anointed one`, `H6635` `Yahweh of Hosts`, `H1116` `high place`, `H646` `ephod`, `16:14` `troubling spirit from Yahweh`) | **PASS** |
| Non-`dynamic` SHA-256 unchanged | **PASS** — `84d536384004f89bfe486dd29b5f1bcec6ec7d699782d9fa59d7ef9919d2a596` |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 1SA 13:1 | Saul was one year old when he became king, and he ruled over Israel for two years. | בֶּן שָׁנָה שָׁאוּל בְּמָלְכוֹ וּשְׁתֵּי שָׁנִים מָלַךְ עַל יִשְׂרָאֵל | Saul was [thirty] years old when he became king, and he ruled over Israel for [forty-]two years. | Famous damaged numeral crux; MT is preserved transparently without supplying unattested numbers (LXX [B] omits v. 1). |
| 1SA 13:21 | …two-thirds of a shekel of silver to sharpen plowshares and mattocks, and one-third of a shekel to sharpen axes or reset an ox-goad. | וְהָיְתָה הַפְּצִירָה פִים לַמַּחֲרֵשֹׁת וְלָאֵתִים וְלִשְׁלֹשׁ קִלְּשׁוֹן וּלְהַקַּרְדֻּמִּים וּלְהַצִּיב הַדָּרְבָן | The fee was a pim for plowshares and mattocks, and for three-pronged pitchforks, axes, and resetting ox-goads. | Hapax `קִלְּשׁוֹן` may mean a three-pronged fork (OAV) or repointed “a third [of a shekel] for sharpening” (OLV/ODV). |
| 1SA 14:41 | “Give a true verdict!” | הָבָה תָמִים | “Give Thummim!” (or LXX: “Why have you not answered your servant today?… give Urim… give Thummim”) | Terse MT `תָמִים` (“perfect/true”) is widely taken to preserve a shortened form of the Urim and Thummim inquiry. |
| 1SA 15:32 | Agag came up in high spirits, thinking, “Surely the threat of a bitter death has passed!” | וַיֵּלֶךְ אֵלָיו אֲגַג מַעֲדַנֹּת וַיֹּאמֶר אֲגָג אָכֵן סָר מַר הַמָּוֶת | Agag came up trembling, saying, “Is death really so bitter?” (or “in chains”) | Rare `מַעֲדַנֹּת` has three classical readings: cheerfully/delicately (from `עֵדֶן`), trembling (LXX `τρέμων`), or fettered (metathesis). |
| 1SA 16:14 | …and a troubling spirit from Yahweh tormented him. | וּבִעֲתַתּוּ רוּחַ רָעָה מֵאֵת יְהוָה | …and a harmful/distressing spirit from Yahweh terrified him. | `רָעָה` denotes an injurious or afflicting spirit sent under divine sovereignty, not moral evil in God. |
| 1SA 17:4 | He stood six cubits and a span tall. | גָּבְהוֹ שֵׁשׁ אַמּוֹת וָזָרֶת | He stood four cubits and a span tall. | 4QSamᵃ (and LXX [B] / Josephus) preserve the shorter measurement (~6 ft 9 in) versus MT’s six cubits and a span (~9 ft 9 in). |
| 1SA 17:29 | “What have I done now? Can’t I even ask a question?” | מֶה עָשִׂיתִי עָתָּה הֲלוֹא דָּבָר הוּא | “What have I done now? Is there not a real cause at stake?” | Idiomatic `דָּבָר` spans both “word/question” (context vv. 27, 30–31) and “matter/cause” (preserved in OAV’s bracketed `[matter]`). |

---

## Note-vs.-ODV Flags

None. All 39 `exegetical_note` entries mentioning `ODV` or `dynamic` remain fully aligned with the polished `dynamic` text (notably `13:14` `a man after his own heart` aligns with the note’s literal gloss and `ruler`, `15:3` keeps `completely destroy`, `16:14` keeps `troubling spirit from Yahweh`, and `17:45`/`15:2` keep `Yahweh of Hosts`).
