# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 9–12

> **Scope:** `EZK 9–12` (`86` verses: `0` poetic / `86` prose) — Literary Craft, Clean-Room De-Echoing, Prophetic Cadence, Leitmotif Consistency & Hygiene Audit across `OAV`, `OLV`, and `ODV`.
> **Charter:** `CHARTER.md` (v2.0). `auditor_model` intentionally preserved as `""` on all four chapters (reserved for Pass 3). All `8` Pass 2A `exegetical_note` edits verified 100% intact.

---

## 1. Quantitative, Lock & Hygiene Verification Matrix

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `86` vv (`11, 22, 25, 28`) | `4` ch / `86` vv (`11, 22, 25, 28`) | PASS |
| Prose / Poetry split | `86` prose / `0` poetic | `86` prose / `0` poetic | PASS |
| Newline parity (`\n`) | `0` mismatches | `0` mismatches | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch_09`–`ch_12` | PASS |
| `YHWH` / `Yahweh` (total incl. compounds) | `38/38/38` | `38/38/38` (`25` `H3068` + `13` `H3069`) | PASS |
| `H136+H3069` compounds | `13/13/13` | `13` `Lord YHWH` / `13` `Lord Yahweh` / `13` `Sovereign Yahweh` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `9/9/9` | `9` `son of man` (`OAV`/`OLV`) / `9` `mortal` (`ODV`) | PASS |
| All-caps `LORD` / ASCII quotes / `[...]` in `OLV`–`ODV` | `0` | `0` | PASS |
| Banned archaicisms (`behold`, `shall`, `thee`/`thou`, `unto`, `lo`, etc.) | `0` | `0` | PASS |
| Contractions in `OLV`/`ODV` | `0` | `0` | PASS |
| Doubled words / stray `*`/`_`/`->` / double spaces / meta-language | `0` | `0` | PASS |
| Balanced curly quotes (`DQ` & `SQ`, all 3 tiers) | `100%` balanced | `0` errors / `0` unbalanced | PASS |
| Greek NFC / bare `OXIA` / stray `.` after `;`/`·` | `0` issues | `0` issues | PASS |
| Word ratio `[0.85, 4.20]` (`token_count` base) | `0` violations | `0` violations | PASS |
| Pass 2A `exegetical_note` edits preserved | `8/8` intact | `8/8` intact (`9:1, 9:9, 10:9, 11:16, 12:2, 12:6, 12:20, 12:23`) | PASS |
| Flagged commercial echo patterns remaining | `0` | `0` | PASS |

---

## 2. Leitmotif & Glossary Consistency Cross-Check (`EZK 1`, `8`, `9–12`)

- **Chariot & wheels (`EZK 1` vs `EZK 10`):** `אוֹפַן`/`אוֹפַנִּים` = `wheel(s)` consistently; `גַּלְגַּל` = `wheelwork [whirling-wheels]` (`OAV`) / `whirling wheels` (`OLV`/`ODV`, `10:2, 6, 13`); `תַּרְשִׁישׁ` = `beryl` (`1:16; 10:9`); `סַפִּיר` = `sapphire` (`1:26; 10:1`); `כְּרוּב`/`כְּרוּבִים` = `cherub`/`cherubim`; `רָקִיעַ` = `expanse` (`OAV`/`OLV`, `dome` in `10:1 ODV` per glossary `H7549`).
- **Linen-clad scribe (`EZK 9–10`):** Unified `OLV` motif across all `6` occurrences (`9:2, 3, 11; 10:2, 6, 7`): **`robed in white linen`** and **`writing case at his hip`** (replacing ESV verbatim `clothed in linen … writing case at his waist`).
- **Refrains & key formulas:**
  - `לֹא־תָחוּס עֵינִי וְלֹא אֶחְמֹל` (`9:10` matches `8:18` verbatim in all 3 tiers);
  - `דַּרְכָּם בְּרֹאשָׁם נָתָתִּי` (`9:10; 11:21 OLV` unified: **`turn their own conduct back upon their heads`**);
  - `עָזַב יְהוָה אֶת־הָאָרֶץ וְאֵין יְהוָה רֹאֶה` (`9:9` matches `8:12` across all 3 tiers);
  - `בֵּית מְרִי` (`12:2, 3, 9, 25`): unified **`house of rebellion`** (`OAV`/`OLV`) / **`rebellious people`** (`ODV`);
  - `מוֹפֵת` (`12:6, 11`): unified **`portent`** (`OAV`/`OLV`, glossary `H4159`);
  - `לְעֵינֵיהֶם` (`7×` in `12:3–7`): unified **`before their eyes`** (`OAV`) / **`in their sight`** (`OLV`);
  - `כְּבוֹד־יְהוָה`, `וִידַעְתֶּם כִּי־אֲנִי יְהוָה`, `נְאֻם אֲדֹנָי יְהוִה`, `כֹּה אָמַר אֲדֹנָי יְהוִה`, `חֻקִּים`/`מִשְׁפָּטִים`, `תּוֹעֵבוֹת`/`שִׁקּוּצִים`, `כָּלָה`, `שְׁמָמָה`: 100% glossary-consistent.
- **Note on `11:4` (`OAV`/`OLV`):** Both tiers keep the crisp 8-token direct command (`לָכֵן הִנָּבֵא עֲלֵיהֶם הִנָּבֵא בֶּן־אָדָם`) with punctuation differentiation (`! / !` in `OAV`, `; / !` in `OLV`) rather than forcing an unnatural synonym for doubled `הִנָּבֵא`.
- **Note on `11:19`:** Preserves MT’s abrupt `3mp → 2mp` shift (`בְּקִרְבְּכֶם` = `inside you` in `OLV`, `within you` in `OAV`) noted in Pass 2A.

---

## 3. Itemized Surgical Pass 2B Edits (`51` Tier Edits Across `44` Verses: `43` `OLV`, `8` `ODV`, `0` `OAV`, `0` `exegetical_note`)

### Ezekiel 9 (`10` vv / `11` edits: `9` `OLV`, `2` `ODV`)
| Ref | Tier | Key Change (Clean-Room De-Echoing / Cadence / Consistency) |
|---|---|---|
| `9:2` | `OLV` | `clothed in linen, with a scribe’s writing case at his waist` → `robed in white linen, a scribe’s writing case strapped at his hip` (breaks ESV) |
| `9:3` | `OLV` | `clothed in linen, who had the scribe’s writing case at his waist` → `robed in white linen, who carried the scribe’s writing case at his hip` (consistency) |
| `9:4` | `OLV` | `Pass through the midst … set a mark upon the foreheads of the men who sigh and groan over all the abominations that are committed in its midst` → `Walk through the heart … trace a mark across the brows of the men who lament and groan over every abomination practiced within her` |
| `9:4` | `ODV` | `put a protective mark on the foreheads of all the people who sigh and groan in grief over every detestable thing being done inside it` → `trace a protective mark across the foreheads of everyone who grieves and cries out over every detestable thing happening there` |
| `9:5` | `ODV` | `show no pity, and show no mercy!` → `show no pity, and grant no mercy!` (eliminates repeated `show no`) |
| `9:6` | `OLV` | `Old man, young man … kill to utter destruction; yet do not touch … And begin at my sanctuary.” So they began with the elders who were before the house` → `Elder and youth … slay them to utter ruin; yet approach … Begin from my own sanctuary.” So they began with the elder men standing in front of the house` |
| `9:7` | `OLV` | `fill the courts with the slain! … in the city` → `fill the courtyards with slain bodies! … throughout the city` |
| `9:8` | `OLV` | `I fell upon my face and cried out, saying … destroy all the remnant of Israel in pouring out your fury upon Jerusalem` → `I fell facedown and cried aloud … destroy the whole remnant of Israel as you pour out your fury over Jerusalem` (matches `1:28 OLV`) |
| `9:9` | `OLV` | `is exceedingly great` → `is immense—great beyond measure` (captures doubled `בִּמְאֹד מְאֹד`) |
| `9:10` | `OLV` | `Therefore as for me … I will bring their deeds upon their own heads` → `Therefore I too—… I will turn their own conduct back upon their heads` (preserves `8:18` refrain; captures `דַּרְכָּם`) |
| `9:11` | `OLV` | `clothed in linen, with the writing case at his waist, brought back word` → `robed in white linen, the writing case at his hip, returned word` |

### Ezekiel 10 (`8` vv / `8` edits: `8` `OLV`)
| Ref | Tier | Key Change |
|---|---|---|
| `10:2` | `OLV` | `clothed in linen` → `robed in white linen` |
| `10:6` | `OLV` | `clothed in linen` → `robed in white linen` |
| `10:7` | `OLV` | `clothed in linen` → `robed in white linen` |
| `10:10` | `OLV` | `had the same likeness, as if a wheel were within a wheel` → `shared one likeness, as though one wheel were set inside another` |
| `10:11` | `OLV` | `four directions without turning as they went; for in whatever direction the head faced … without turning as they went` → `four sides without pivoting as they traveled; whichever way the front head turned … without pivoting as they traveled` |
| `10:12` | `OLV` | `And their entire bodies, their backs, their hands, and their wings, as well as the wheels, were full of eyes all around—the wheels that belonged to all four of them` → `Their entire bodies—backs, hands, wings—together with the wheels, were covered with eyes on every side, all four of their wheels alike` |
| `10:18` | `OLV` | `stood over the cherubim` → `halted above the cherubim` (harmonizes `וַיַּעֲמֹד` with `10:19`) |
| `10:22` | `OLV` | `by the river Chebar. Each one went straight forward` → `beside the river Chebar. Each one traveled straight ahead, facing forward` |

### Ezekiel 11 (`9` vv / `12` edits: `9` `OLV`, `3` `ODV`)
| Ref | Tier | Key Change |
|---|---|---|
| `11:3` | `OLV` | `The time is not near to build houses` → `Building houses is not close at hand` (retains `cauldron … meat` motif) |
| `11:7` | `OLV` | `laid in its midst, they are the meat, and this city is the cauldron; yet you yourselves will be brought out from its midst` → `laid down inside her—they are the meat, and she is the cauldron; yet you yourselves will be driven out from her midst` |
| `11:9` | `OLV` | `bring you out from its midst, give you into the hands of foreigners, and execute acts of judgment upon you` → `expel you from her midst, surrender you to foreigners, and carry out acts of judgment among you` |
| `11:13` | `OLV` | `Then I fell upon my face and cried out with a loud voice, saying … Will you make a complete end of` → `I fell facedown and cried aloud … Are you bringing a complete end upon` |
| `11:17` | `OLV` | `from the peoples and assemble you out of the countries where you have been scattered, and I will give you the land of Israel` → `from among the peoples and bring you together out of the lands where you were dispersed, and I will grant you the soil of Israel` (reflects `אַדְמַת יִשְׂרָאֵל`) |
| `11:17` | `ODV` | `bring you back from the countries where you have been scattered` → `bring you home from every country where you were scattered` |
| `11:18` | `OLV` | `When they come there, they will remove from it all its detestable things and all its abominations` → `When they arrive there, they will clear away from her every detestable thing and every abomination` |
| `11:19` | `OLV` | `And I will give them one heart, and put a new spirit within you; I will remove the heart of stone from their flesh and give them a heart of flesh` → `I will grant them one heart, and a new spirit I will place inside you; I will take the heart of stone out from their flesh and grant them a heart of flesh` |
| `11:19` | `ODV` | `put a new spirit within them; I will remove their heart of stone from their bodies and give them a tender heart of flesh` → `set a fresh spirit inside them; I will lift that heart of stone out of their bodies and replace it with a responsive heart of flesh` |
| `11:20` | `OLV` | `that they may walk in my statutes and keep my ordinances and obey them. Then they will be my people, and I will be their God` → `so that they walk in my statutes, guard my ordinances, and carry them out. They will belong to me as my people, and I will be God to them` |
| `11:20` | `ODV` | `follow my decrees, carefully obey my laws, and put them into practice. Then they will truly be my people, and I will be their God` → `follow my decrees, carefully keep my laws, and live by them. Then they will truly belong to me as my people, and I will be God for them` |
| `11:21` | `OLV` | `But as for those whose heart goes after their detestable things and their abominations, I will bring their deeds upon their own heads` → `Yet as for those whose heart trails after the core of their detestable things and abominations, I will turn their own conduct back upon their heads` (matches `9:10 OLV`, reflects double `לֵב`) |

### Ezekiel 12 (`17` vv / `20` edits: `17` `OLV`, `3` `ODV`)
| Ref | Tier | Key Change |
|---|---|---|
| `12:2` | `OLV` | `dwell in the midst of the rebellious house, who have eyes to see but do not see, and ears to hear but do not hear; for they are a rebellious house` → `live among a house of rebellion—people who possess eyes for seeing yet never see, and ears for hearing yet never hear; for a house of rebellion they are` |
| `12:2` | `ODV` | `eyes to see, yet they refuse to see; they have ears to hear, yet they refuse to hear` → `eyes meant for seeing, yet they refuse to look; they have ears meant for hearing, yet they refuse to listen` |
| `12:3` | `OLV` | `prepare for yourself an exile’s baggage, and go into exile by day … from your place … Understand … rebellious house` → `pack yourself gear for exile, and march into exile by day … relocate as an exile from your dwelling … perceive it … house of rebellion` (retains `in their sight` 2×) |
| `12:6` | `OLV` | `lift the baggage … in the dark; you will cover your face so that you cannot see … made you a sign` → `hoist it … in the dusk; cover your face so you may not see … set you as a portent` (`H4159`) |
| `12:9` | `OLV` | `that rebellious house` → `that house of rebellion` |
| `12:11` | `OLV` | `a sign for you … they will go` → `a portent for you … they will march` (`H4159`) |
| `12:13` | `OLV` | `spread my net over him, and he will be caught in my snare; and I will bring him … yet he will not see it` → `fling my net over him, and he will be trapped in my snare; I will lead him off … yet he will never lay eyes on it` |
| `12:14` | `OLV` | `all who are around him—his helpers—and all his troops … and I will unsheathe a sword` → `all who surround him—his helpers and every rank of his troops … and draw out a sword` (preserves `every wind`) |
| `12:16` | `OLV` | `spare a few of them from the sword, from famine, and from pestilence, so that they may confess all their abominations among the nations to which they go` → `leave a countable few of them spared from sword, famine, and pestilence, so that among the nations where they arrive they will recount every one of their abominations` (`אַנְשֵׁי מִסְפָּר` + `סָפַר`) |
| `12:18` | `OLV` | `eat your bread with trembling, and drink your water with shuddering and anxiety` → `eat your bread in trembling, and drink your water in quivering dread and anxiety` |
| `12:19` | `OLV` | `They will eat their bread with anxiety and drink their water in dismay, so that her land will be stripped of all that fills it because of the violence of all who dwell in it` → `Their bread they will eat in anxiety and their water they will drink in dismay, so that her land will be stripped barren of its fullness on account of the violence of everyone living within her` |
| `12:20` | `OLV` | `The inhabited cities will be laid waste, and the land will become a desolation` → `The populated cities will fall into ruin, and the land will turn into a desolation` |
| `12:22` | `OLV` | `what is this proverb that you have about the land of Israel, saying, ‘The days grow long, and every vision comes to nothing’` → `what is this proverb circulating among you across the soil of Israel: ‘The days stretch on and on, and every vision perishes’` |
| `12:22` | `ODV` | `cynical proverb … ‘The days drag on and on, and every prophetic vision comes to nothing’` → `cynical saying … ‘The days drag on, and every vision simply fails’` |
| `12:23` | `OLV` | `put an end to this proverb, and they will no longer quote it as a proverb in Israel. Instead, say to them, “The days are near, and the fulfillment of every vision!”` → `silence this proverb, and Israel will quote it no longer. Speak to them instead: “The days have arrived, and with them the reality of every vision!”` |
| `12:24` | `OLV` | `For there will no longer be any false vision or flattering divination within the house of Israel` → `For no empty vision or smooth-tongued divination will remain anywhere inside the house of Israel` |
| `12:25` | `OLV` | `For I am Yahweh; I will speak the word that I speak, and it will be performed. It will no longer be delayed; for in your own days, rebellious house, I will speak the word and perform it` → `For I, Yahweh, will speak whatever word I speak, and it will come to pass—put off no longer. For in your very own days, house of rebellion, I will speak a word and bring it about` |
| `12:25` | `ODV` | `whatever word I speak will surely come to pass … Yes … I will speak the word and carry it out` → `whatever I decree will happen … Right … I will announce the word and carry it out` |
| `12:27` | `OLV` | `The vision that he sees is for many days from now, and he prophesies of times far off` → `The vision this man sees belongs to many days ahead; he prophesies about distant ages` |
| `12:28` | `OLV` | `None of my words will be delayed any longer; the word that I speak will be performed` → `Not one of all my words will be put off any longer; the word I speak will come to pass` |

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 9–12`):**
  - `Ch  9: vv=11, poetry=0, auditor_model='', audit_result=([], [])`
  - `Ch 10: vv=22, poetry=0, auditor_model='', audit_result=([], [])`
  - `Ch 11: vv=25, poetry=0, auditor_model='', audit_result=([], [])`
  - `Ch 12: vv=28, poetry=0, auditor_model='', audit_result=([], [])`
- **`verify_major_prophets.py EZK` (filtered to `ch 9..12`):**
  - `[ERR] EZK 9: missing auditor_model`
  - `[ERR] EZK 10: missing auditor_model`
  - `[ERR] EZK 11: missing auditor_model`
  - `[ERR] EZK 12: missing auditor_model`
  - *(0 other errors; 0 warnings for EZK 9–12.)*
- **Pass 2B hygiene & de-echo re-scan:** `Issues (0)` · `Total flagged commercial echo hits remaining: 0` · `Ratio warnings: 0` · `All 8 Pass 2A locks intact: True`.
