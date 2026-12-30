# OT ODV Polish Audit — Batch H08: 1 Samuel 25–31

- **Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/1SA/ch_25.json`–`ch_31.json` (7 chapters, 161 verses, 0 poetic verses).
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Preservation:** Zero edits to `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, or chapter/verse metadata.

---

## Section 1: Before / After Non-`dynamic` SHA-256

Computed across all non-`dynamic` keys of every chapter JSON object and every verse object in `1SA ch_25.json`–`ch_31.json` (UTF-8, `sort_keys=True`, `ensure_ascii=False`):

| Check | SHA-256 |
|---|---|
| **Before** | `8f98999100a20576076fbe7ecaaba0f3f5dc58355bffc43ec49607f0960527fe` |
| **After** | `8f98999100a20576076fbe7ecaaba0f3f5dc58355bffc43ec49607f0960527fe` |
| **Match** | **PASS (100% identical)** |

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta (ODV) | vs. OLV | `;` | `—` | `>=32w` | `\bshall\b` | H3068+H3069 | `Yahweh` | Ratio Min–Max | `audit_ot_chapter` (errs/warns) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 25 | 44 | 1,299 | 1,290 | 1,071 | -219 | -228 | 0 | 0 | 0 | 0 | 12 | 12 | 0.94–2.33 | 0 / 0 |
| 26 | 25 | 787 | 809 | 648 | -161 | -139 | 0 | 0 | 0 | 0 | 16 | 16 | 1.00–1.75 | 0 / 0 |
| 27 | 12 | 371 | 361 | 286 | -75 | -85 | 0 | 0 | 0 | 0 | 0 | 0 | 1.09–1.69 | 0 / 0 |
| 28 | 25 | 738 | 737 | 589 | -148 | -149 | 0 | 0 | 0 | 0 | 11 | 11 | 1.00–1.91 | 0 / 0 |
| 29 | 11 | 404 | 390 | 297 | -93 | -107 | 0 | 0 | 0 | 0 | 1 | 1 | 1.06–1.82 | 0 / 0 |
| 30 | 31 | 799 | 837 | 643 | -194 | -156 | 0 | 0 | 0 | 0 | 4 | 4 | 0.89–1.88 | 0 / 0 |
| 31 | 13 | 318 | 336 | 276 | -60 | -42 | 0 | 0 | 0 | 0 | 0 | 0 | 0.94–2.00 | 0 / 0 |
| **Total** | **161** | **4,716** | **4,760** | **3,810** | **-950** | **-906** | **0** | **0** | **0** | **0** | **44** | **44** | **0.89–2.33** | **0 / 0** |

**Baseline punctuation & length eliminated:** `;` `4 → 0`, `—` `22 → 0`, sentences `>= 32w` `10 → 0`. Every chapter is now substantially tighter than `OLV` (-19.2% overall).

---

## Section 3: Notable Before / After Samples

- **1SA 25:11** *(split 33w sentence, conversational contractions)*
  - Before: `Why should I take my bread, my water, and the meat I have butchered for my shearers, and hand it over to men when I do not even know where they come from?”`
  - After: `Why should I take my bread, my water, and the meat I butchered for my shearers? Should I hand them to men when I don’t even know where they’re from?”`
- **1SA 25:25** *(em-dashes removed, punchy wordplay preserved)*
  - Before: `Please, my lord, pay no attention to that worthless man Nabal, for he lives right up to his name: his name is Nabal—which means Fool—and folly goes everywhere with him! As for me, your servant, I did not even see the young men you sent.`
  - After: `Please, my lord, pay no attention to that worthless man Nabal. He matches his name: Nabal means Fool, and folly goes with him! As for me, your servant, I never saw the young men you sent.`
- **1SA 25:26** *(split 42w sentence, dignified uncontracted Abigail oath)*
  - Before: `Now, my lord, by Yahweh who lives and by your own life, since Yahweh has kept you from shedding blood and avenging yourself with your own hand, may your enemies and everyone plotting harm against my lord end up just like Nabal!`
  - After: `Now, my lord, as Yahweh lives and by your own life, Yahweh has kept you from bloodguilt and from avenging yourself. May your enemies and everyone plotting harm against my lord end up like Nabal!`
- **1SA 25:29** *(split 42w sentence, em-dash removed, crisp sling imagery)*
  - Before: `Even if someone sets out to pursue you and take your life, Yahweh your God will keep my lord’s life securely bound inside the bundle of the living—and he will fling your enemies’ lives far away, straight out of a sling’s pocket!`
  - After: `Even if someone pursues you to take your life, Yahweh your God will keep my lord’s life bound in the bundle of the living. Your enemies’ lives he will fling away from a sling’s pocket!`
- **1SA 26:12** *(em-dash & filler `every single` removed, spare rhythm)*
  - Before: `So David took the spear and the water jug from beside Saul’s head, and the two of them slipped away. Not a soul saw them, knew what happened, or woke up—every single man was sound asleep, because Yahweh had caused a deep sleep to fall over the entire camp.`
  - After: `David took the spear and the water jug from beside Saul’s head, and they slipped away. No one saw, knew, or woke up. All of them slept, because Yahweh had put them in a deep sleep.`
- **1SA 28:15** *(em-dash removed, taut Endor exchange)*
  - Before: `Samuel demanded of Saul, “Why have you disrupted my rest to bring me up?” Saul replied, “I am in desperate trouble! The Philistines are fighting me, and God has left me. He will not answer me through prophets or dreams anymore. That is why I called for you—to show me what I need to do.”`
  - After: `Samuel asked Saul, “Why have you disturbed me by bringing me up?” Saul answered, “I am in great distress. The Philistines are fighting me, and God has left me. He answers me neither by prophets nor by dreams, so I called you to tell me what to do.”`
- **1SA 30:22** *(split 38w sentence, restored exact partitive `among those`, locked `worthless man`)*
  - Before: `Then all the wicked and worthless troublemakers among the men who had marched with David spoke up and protested, “Since they did not go with us, we will not share any of the plunder we recovered with them. Just let each man take his wife and children and leave!”`
  - After: `Then every wicked, worthless man among those who marched with David spoke up. “Since they didn’t come with us, we won’t share the plunder we recovered,” they said. “Let each man take his wife and children and leave!”`
- **1SA 31:4** *(vivid, unsoftened death of Saul)*
  - Before: `Saul begged his armor-bearer, “Draw your sword and run me through with it! Otherwise these uncircumcised men will come, run me through, and torture and humiliate me.” But his armor-bearer was terrified and refused to do it. So Saul took his own sword and fell on it.`
  - After: `Saul told his armor-bearer, “Draw your sword and run me through, or these uncircumcised men will come, stab me, and abuse me!” His armor-bearer refused, terrified. So Saul took his sword and fell on it.`
- **1SA 31:10** *(trimmed interpretive gloss `headless`, preserved stark `corpse`)*
  - Before: `They placed his armor as a trophy in the temple of Ashtaroth and fastened his headless body to the wall of Beth-shan.`
  - After: `They put his armor in the temple of Ashtaroth and fastened his corpse to the wall of Beth-shan.`

---

## Section 4: Verifier & Gate Results

| Gate | Result | Details |
|---|---|---|
| Non-`dynamic` SHA-256 | **PASS** | `8f989991...527fe` identical before and after |
| `export_bible.audit_ot_chapter` | **PASS** | `errs=[], warns=[]` on all 7 chapters (`1SA 25–31`) |
| `verify_historical.py 1SA` (batch scope) | **PASS** | 0 errors across book; 0 warnings in `1SA 25–31` (1 pre-existing warning outside batch at `1SA 20:28`, ratio 0.82) |
| Divine Name Lock (`Yahweh >= H3068+H3069`) | **PASS** | Per-verse exact 1:1 (`44 / 44`), `0` all-caps `LORD` |
| Archaic `\bshall\b` in ODV | **PASS** | `0` occurrences |
| Ratio Band `[0.85, 4.20]` | **PASS** | `0.89–2.33` across all 161 verses (3 low-ratio drafts at `30:28`, `30:30`, `31:2` caught & restored to Hebrew parity before final pass) |
| Quote Balance & Typography | **PASS** | Outer `“ ”` & nested `‘ ’` 100% balanced; `0` ASCII quotes (`'`/`"`), `0` single brackets, `0` markdown italics (`*`/`_`), 100% NFC clean |
| Punctuation & Sentence Length | **PASS** | `0` `;`, `0` `—`, `0` sentences `>= 32w` |
| Poetry `\n` Parity | **PASS** | `0` poetic verses in `1SA 25–31`; `0` unexpected `\n` |
| Contraction Register Gate | **PASS** | `0` contractions in narrative prose, Abigail’s formal petition (`25:24–31`), oaths (`25:34`, `26:10, 16`, `28:10`, `29:6`), Samuel’s oracle (`28:15–19`), or ephod oracle (`30:8`); natural `’` contractions strictly inside conversational human dialogue |
| Special-Care Checks | **PASS** | Abigail’s speech dignified & clear (`1SA 25`); Endor preserves lowercase `divine being` (`אֱלֹהִים`, `28:13`) and stark `with me` (`28:19`) without softening or premature glossing; Saul’s death & desecration vivid & unsoftened (`1SA 31`); `סֶרֶן` (‘rulers’) kept distinct from `שַׂר` (‘commanders’) in `1SA 29` |
| UTF-8 / Formatting | **PASS** | `json.dump(..., ensure_ascii=False, indent=2)` + trailing `\n` verified on all 7 files |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 1SA 25:6 | `Long life to you!` | כֹּה לֶחָי | `To life!` / `For the coming year!` | Terse ancient salutation; Swete LXX renders Εἰς ὥρας (‘for the coming season’), while Vulgate has *salvus sis*. |
| 1SA 25:18 | `five measures of roasted grain` | חֲמֵשׁ סְאִים קָלִי | `five seahs of roasted grain` | Preserves readability in ODV without raw Hebrew unit; note specifies ~35–40 L total. |
| 1SA 25:22 | `even one male` | מַשְׁתִּין בְּקִיר | `a single man or boy` | Blunt military idiom literally means ‘one urinating against a wall’ (preserved in OAV). |
| 1SA 28:13 | `a divine being coming up` | אֱלֹהִים רָאִיתִי עֹלִים | `gods rising` / `a spirit rising` | Lowercase plural participle `עֹלִים` signals an otherworldly departed spirit from the underworld rather than the Creator God. |
| 1SA 28:16 | `become your adversary` | וַיְהִי עָרֶךָ | `sided with your neighbor` | Follows MT `עָר` (‘adversary’); Swete LXX reflects `עִם רֵעֶךָ` (‘with your neighbor’). |
| 1SA 29:3 | `for months and years` | זֶה יָמִים אוֹ־זֶה שָׁנִים | `all these days and years` | Idiom for prolonged service (~16 months per 27:7); Swete LXX specifies ‘this second year.’ |
| 1SA 30:17 | `from twilight until the next evening` | מֵהַנֶּשֶׁף וְעַד־הָעֶרֶב לְמָחֳרָתָם | `from dawn until the next evening` | `נֶשֶׁף` covers either dusk or predawn twilight (Swete LXX reads ἀπὸ ἑωσφόρου ‘from dawn’). |
| 1SA 31:3 | `he was critically wounded by their arrows` | וַיָּחֶל מְאֹד מֵהַמּוֹרִים | `he writhed in agony because of the archers` | Reflects the overlap of `חוּל` (‘writhe’) and `חָלָה` (‘be wounded,’ LXX ἐτραυματίσθη). |

---

## Note-vs.-ODV Flags

None. All note references quoting or describing ODV wording (`25:17` `worthless scoundrel`, `25:22`/`25:34` `even one male`, `25:30` `ruler`, `28:13` lowercase `divine being`, `29:2, 6, 7` `rulers`, `30:22` `worthless man`, `30:26` final `Yahweh` in 1 Samuel) remain accurately aligned after polishing.
