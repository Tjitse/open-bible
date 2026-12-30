# Pass 2B Literary, Register & Clean-Room Audit Report — 1 Samuel 13–16 (`1SA 13–16`)

- **Scope:** 4 chapters (`ch_13.json` – `ch_16.json`), **133 verses**, **2,102 WLC/OSHB Hebrew tokens**
- **Governance:** `CHARTER.md` v2.0 • `data/ot/1SA/brief_1SA.md` • `data/ot/glossary_historical.json` (183 locked entries)
- **Status:** **PASS — 0 errors, 0 warnings** (`export_bible.audit_ot_chapter` across all 4 chapters; **30 tier edits across 27 verses**; **all 7 Pass 2A surgical fixes preserved verbatim**)
- **`auditor_model`:** Intentionally left `""` on all 4 chapters (reserved for Pass 3).

---

## 1. Quantitative Verification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`MT`/`OAV`/`OLV`/`ODV`) | `LORD` | K/Q (vv/pairs) | Poetry vv / Lines | Ratios `[min, max]` | Quotes / `[...]` / MD / `ODV` Clean | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---|
| **13** | 23 | 355 | **`6 / 6 / 6 / 6`** | `0` | `2 / 2` (`8, 19`) | `0` | `[1.42, 3.50]` | `OK` | `0 err / 0 warn` | `""` |
| **14** | 52 | 845 | **`13 / 13 / 13 / 13`** | `0` | `2 / 3` (`27, 32 [2×]`) | `0` | `[1.09, 2.67]` | `OK` | `0 err / 0 warn` | `""` |
| **15** | 35 | 529 | **`28 / 28 / 28 / 28`** | `0` | `1 / 1` (`16`) | **`2` vv / `9` lines** (`15:22`: `5/5/5`; `15:23`: `4/4/4`) | `[1.12, 2.57]` | `OK` | `0 err / 0 warn` | `""` |
| **16** | 23 | 373 | **`16 / 16 / 16 / 16`** | `0` | `0 / 0` | `0` | `[1.31, 2.36]` | `OK` | `0 err / 0 warn` | `""` |
| **Total** | **133** | **2,102** | **`63 / 63 / 63 / 63`** | **`0`** | **`5 / 6`** | **`2` vv / `9` lines** | **`[1.09, 3.50]`** | **100% PASS** | **`0 err / 0 warn`** | **`""`** |

### Additional Hard-Lock Verification Summary
- **`15:2` Divine Title Lock:** `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`) — **Verified.**
- **`13:1` Regnal Crux:** Transparent MT without invented tens-digits — **Verified.**
- **Poetry & Line-Count Parity Lock:** `15:22` = **`is_poetry: true`, `5/5/5`**; `15:23` = **`is_poetry: true`, `4/4/4`**; `15:33` and all other **`131`** verses strictly **`is_poetry: false`** with **`0` `\n`** — **Verified.**
- **Pass 2A Surgical Fixes Preserved (`7/7`):** `13:21` (`dynamic` + `exegetical_note`), `14:30` (`analytical`), `15:18` (`exegetical_note`), `15:20` (`exegetical_note`), `15:23` (`analytical` L4), `15:32` (`exegetical_note`), `16:18` (`analytical`) — **100% preserved verbatim.**
- **Masoretic *Ketiv/Qere* (`5` vv / `6` pairs):** `13:8` (`וייחל`/`וַיּוֹחֶל`), `13:19` (`אמר`/`אָמְרוּ`), `14:27` (`ותראנה`/`וַתָּאֹרְנָה`), `14:32` (`ויעש`/`וַיַּעַט` & `שלל`/`הַשָּׁלָל`), `15:16` (`ויאמרו`/`וַיֹּאמֶר`) — **All verified.**
- **Clean-Room & Register Gates:** `0` straight ASCII quotes; 100% balanced curly quotes (`export_bible.check_curly_balance`); `0` stray `*`/`_` in `exegetical_note`; `0` single `[...]` in `OLV`/`ODV`; `0` `shall` or contractions in `ODV`; `0` archaic pronouns/verb endings (`thou`/`thee`/`thy`/`ye`/`unto`/`hath`/`doth`/`saith`/`spake`) in `OLV`/`ODV`.
- **Note on Remaining `OLV` `behold` / `shall`:** All 3 narrative `behold` instances in `ch 14` (`14:16, 20, 26`) and `16:11, 18` were tightened to crisp literary prose; `15:12` (`behold` inside Saul’s reported speech) was retained as natural reported emphasis. First-person/solemn-oath `shall` in `OLV` (`14:10, 37, 39, 45; 15:33; 16:3`) is dignified formal-equivalence register (`0` occurrences in `ODV`).

---

## 2. Spotlighted Passage Clean-Room Verification

| Ref | Watchpoint | Audit Outcome |
|---|---|---|
| **`13:13–14`** | *a man after his own heart* & ESV/NIV/NASB/NRSV echoes | **Edited (`OLV` 13:13; `OLV` + `ODV` 13:14).** Replaced cliché and verbatim echoes with *“a man aligned with his own heart”* (`OLV`) and *“a man whose heart matches his own”* (`ODV`), keeping `ruler` (`H5057`), `sought out` (`H1245`), and `3× Yahweh`. |
| **`14:6`** | *nothing can hinder Yahweh from saving by many or by few* | **Edited (`OLV`).** Replaced 11-word NIV/ESV echo with *“for no barrier holds Yahweh back from delivering—whether by many or by few.”* `ODV` verified clean-room original. |
| **`15:22–23`** | Samuel’s poetic oracle (`5+4` cola lock) | **Edited (`OLV` 15:22 & 15:23) — `5/5/5` & `4/4/4` preserved exactly!** Removed 8-word verbatim echo *“For rebellion is like the sin of divination”* in `15:23` `OLV` (`→` *“For rebellion is itself the sin of divination”*); tightened `15:22` `OLV` L2–L5 for stronger lyric rhythm (*“heeding outweighs sacrifice”* / *“close attention surpasses the fat of rams”*). `ODV` verified vivid and echo-free. `OAV` 15:23 L4 (Pass 2A #5) preserved verbatim. |
| **`15:29`** | *Glory of Israel* & NIV echo | **Edited (`OLV`).** Replaced *“will not lie or change his mind, for he is not a human being that he should change his mind”* with *“will neither deal falsely nor relent, for he is no mortal who should relent”*, echoing `OAV` (`relent`) and preserving double `נָחַם`. `ODV` (*“Splendor of Israel”*) verified clean-room original. |
| **`16:7`** | *outward appearance / looks on the heart* | **Polished (`OLV`).** Replaced minor 5-word overlap *“the height of his stature”* with *“his towering stature”*. Both `OLV` (*“human beings see what is before the eyes, but Yahweh sees into the heart”*) and `ODV` (*“human beings see only what meets their eyes, while Yahweh looks deep into the heart”*) are fully clean-room original. |

---

## 3. Itemized Literary, Register & Clean-Room Edits Applied (`27` Verses / `30` Tier Edits)

### Chapter 13 (`3` verses / `4` tier edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 1 | `13:13` | `OLV` | Break 7-word ESV/NASB/CSB echo (*established your kingdom over Israel forever*); faithful to `הֵכִין`. | *“would have established your kingdom over Israel forever.”* → *“would have made your kingdom firm over Israel forever.”* |
| 2 | `13:14` | `OLV` | Break triple echo (*a man after his own heart*, *appointed him ruler over his people*, *because you have not kept what Yahweh commanded you*). | *“Yahweh has sought out for himself a man after his own heart, and Yahweh has appointed him ruler over his people, because you have not kept what Yahweh commanded you.”* → *“Yahweh has sought out for himself a man aligned with his own heart, and Yahweh has named him ruler over his people, because you failed to keep the command Yahweh gave you.”* |
| 3 | `13:14` | `ODV` | Break 6-word cliché (*a man after his own heart*) and echo (*appointed him to be ruler over his people*). | *“Yahweh has already sought out a man after his own heart, and Yahweh has appointed him to be ruler over his people, because you did not obey what Yahweh commanded you.”* → *“Yahweh has already sought out a man whose heart matches his own, and Yahweh has chosen him to lead his people as ruler, because you refused to obey the command Yahweh gave you.”* |
| 4 | `13:22` | `OLV` | Break near-verbatim ESV echo (*neither sword nor spear was to be found in the hand of any of the…*). | *“neither sword nor spear was to be found in the hand of any of the troops who were with Saul and Jonathan”* → *“not a sword or spear could be found in the hand of any of the troops with Saul and Jonathan”* |

### Chapter 14 (`8` verses / `9` tier edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 5 | `14:6` | `OLV` | Break 11-word NIV/ESV echo (*nothing can hinder Yahweh from saving by many or by few*). | *“Perhaps Yahweh will act for us, for nothing can hinder Yahweh from saving by many or by few.”* → *“Perhaps Yahweh will work on our behalf, for no barrier holds Yahweh back from delivering—whether by many or by few.”* |
| 6 | `14:16` | `OLV` | Tighten stale narrative *behold* for brisker battle cadence. | *“looked out, and behold, the Philistine horde was melting away”* → *“looked out and saw the Philistine horde melting away”* |
| 7 | `14:20` | `OLV` | Tighten narrative *behold* & break 8-word ESV echo (*and behold, every Philistine’s sword was against his fellow*). | *“rushed into the battle; and behold, every Philistine’s sword was turned against his own comrade, in utter confusion.”* → *“charged into the fight; there, every Philistine had turned his sword against his own comrade amid total confusion.”* |
| 8 | `14:24` | `OLV` | Break 7-word NKJV echo (*before I have taken vengeance on my enemies*); crisp Niphal `נָקַם מִן`. | *“before evening, until I have taken vengeance on my enemies.”* → *“before evening and before I exact vengeance from my enemies.”* |
| 9 | `14:24` | `ODV` | Break 7-word NKJV echo (*before I have taken vengeance on my enemies*). | *“before I have taken vengeance on my enemies!”* → *“before I have gotten revenge on my enemies!”* |
| 10 | `14:26` | `OLV` | Tighten stale narrative *behold* and refresh diction. | *“entered the forest, behold, honey was dripping freely;”* → *“entered the forest, honey was flowing freely;”* |
| 11 | `14:37` | `OLV` | Break 14-word verbatim ESV echo across the entire oracle question and silence clause. | *“So Saul inquired of God, “Shall I go down after the Philistines? Will you give them into the hand of Israel?” But God did not answer him that day.”* → *“So Saul consulted God: “Shall I march down in pursuit of the Philistines? Will you deliver them into Israel’s hand?” Yet God gave him no reply that day.”* |
| 12 | `14:44` | `OLV` | Break 9-word ESV/NRSV/NKJV echo (*May God do so to me and more also*) and remove unattested MT *to me* (only Swete `B` adds `μοι`). | *“May God do so to me and more also, if you do not surely die, Jonathan!”* → *“May God do thus and add still more, if you do not surely die, Jonathan!”* |
| 13 | `14:45` | `OLV` | Break 13-word ESV/NRSV echo (*not one hair of his head shall fall to the ground, for he has worked with God*). | *“But the troops said to Saul, “Shall Jonathan die, who has accomplished this great deliverance in Israel? Far from it! As Yahweh lives, not one hair of his head shall fall to the ground, for he has worked with God today!””* → *“But the troops replied to Saul, “Must Jonathan die—he who won this great deliverance for Israel? Never! As Yahweh lives, not a single hair of his head shall drop to the earth, for he has labored alongside God this day!””* |

### Chapter 15 (`11` verses / `12` tier edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 14 | `15:1` | `OLV` | Fix stiff *“It was me whom”* & tighten closing phrase. | *“It was me whom Yahweh sent to anoint you king over his people, over Israel; now therefore listen to the voice of the words of Yahweh.”* → *“I am the one whom Yahweh sent to anoint you king over his people, over Israel; now, then, listen to the voice of Yahweh’s words.”* |
| 15 | `15:11` | `OLV` | Break 13-word ESV echo; match `דְּבָרַי` (*my words*) and `15:35` inclusio. | *“I regret that I have made Saul king, for he has turned back from following me and has not carried out my commands.”* → *“I regret having set Saul as king, for he has turned away from following me and has not fulfilled my words.”* |
| 16 | `15:14` | `OLV` | Break ESV/NRSV echo (*What then is this bleating of sheep in my ears and the lowing of cattle that I hear?*). | *“What then is this bleating of sheep in my ears and the lowing of cattle that I hear?”* → *“Then what is this bleating of sheep reaching my ears, and this lowing of cattle that I hear?”* |
| 17 | `15:19` | `OLV` | Break ESV echo & restore exact `בְּעֵינֵי` (*in Yahweh’s eyes*). | *“Why then did you not obey the voice of Yahweh, but instead swooped down on the plunder and did what was evil in the sight of Yahweh?”* → *“Why then did you refuse to heed Yahweh’s voice, swooping instead upon the plunder to do what is evil in Yahweh’s eyes?”* |
| 18 | `15:22` | `OLV` | Sharpen poetic rhythm and remove slightly awkward *“take such pleasure… as”* (`5` lines locked!). | L2: *“take such pleasure”* → *“find as much pleasure”*; L3: *“the voice of Yahweh”* → *“Yahweh’s voice”*; L4–5: *“Look: to heed is better than sacrifice, / and attentive listening surpasses the fat of rams.”* → *“Hear this: heeding outweighs sacrifice, / and close attention surpasses the fat of rams.”* |
| 19 | `15:23` | `OLV` | Break 8-word verbatim NIV/CSB echo (*For rebellion is like the sin of divination*) and reflect equative MT syntax without `כְּ` (`4` lines locked!). | L1–2: *“For rebellion is like the sin of divination, / and stubborn arrogance like wickedness and household idols.”* → *“For rebellion is itself the sin of divination, / and stubborn arrogance mirrors iniquity and household idols.”* |
| 20 | `15:26` | `OLV` | Break 16-word ESV/NASB/NKJV echo & harmonize verb (`spurned`) with `15:23` `OLV`. | *“But Samuel said to Saul, “I will not return with you; for you have rejected the word of Yahweh, and Yahweh has rejected you from being king over Israel.””* → *“But Samuel answered Saul, “I will not go back with you; since you have spurned the word of Yahweh, Yahweh has spurned you from ruling as king over Israel.””* |
| 21 | `15:26` | `ODV` | Break NIV echo & harmonize verb (`cast aside`) with `15:23` `ODV`. | *“You have rejected Yahweh’s word, and Yahweh has rejected you as king over Israel.”* → *“Because you cast aside Yahweh’s word, Yahweh has cast you aside as king over Israel.”* |
| 22 | `15:28` | `OLV` | Break 22-word verbatim ESV echo. | *“Yahweh has torn the kingdom of Israel from you this day and has given it to a neighbor of yours who is better than you.”* → *“Yahweh has ripped the kingdom of Israel away from you today and handed it to a neighbor better than you.”* |
| 23 | `15:29` | `OLV` | Break 10-word NIV echo (*will not lie or change his mind, for he is not a human being that he should change his mind*); match `OAV` *relent*. | *“Moreover, the Glory of Israel will not lie or change his mind, for he is not a human being that he should change his mind.”* → *“Furthermore, the Glory of Israel will neither deal falsely nor relent, for he is no mortal who should relent.”* |
| 24 | `15:33` | `OLV` | Break 12-word ESV/NRSV/NASB echo while keeping `שָׁכַל` wordplay and `is_poetry: false` (`0` `\n`). | *“As your sword has made women childless, so shall your mother be childless among women.”* → *“Just as your sword has left women bereaved, so your mother shall be bereaved among women.”* |
| 25 | `15:35` | `OLV` | Break 18-word ESV/NRSV/NASB echo and harmonize with `15:11` `OLV`. | *“Samuel never saw Saul again until the day of his death, for Samuel mourned over Saul. And Yahweh regretted that he had made Saul king over Israel.”* → *“Samuel never saw Saul again to the day of his death, for Samuel mourned for Saul. And Yahweh regretted having set Saul as king over Israel.”* |

### Chapter 16 (`5` verses / `5` tier edits)

| # | Ref | Tier | Rationale | Before → After |
|---:|---|---|---|---|
| 26 | `16:1` | `OLV` | Break 14-word ESV clause overlap (*Fill your horn with oil and go; I will send you to Jesse the Bethlehemite…*). | *“seeing that I have rejected him from reigning over Israel? Fill your horn with oil and go; I will send you to Jesse the Bethlehemite, for I have chosen for myself a king among his sons.”* → *“now that I have cast him off from reigning over Israel? Fill your horn with oil and go on your way; I am sending you to Jesse the Bethlehemite, for I have selected a king for myself from among his sons.”* |
| 27 | `16:7` | `OLV` | Remove minor 5-word overlap (*the height of his stature*). | *“or the height of his stature”* → *“or his towering stature”* |
| 28 | `16:11` | `OLV` | Remove stale narrative *behold*. | *“There still remains the youngest, and behold, he is tending the sheep.”* → *“There still remains the youngest, and he is tending the sheep.”* |
| 29 | `16:18` | `OLV` | Break 9-word verbatim ESV echo (*Behold, I have seen a son of Jesse the Bethlehemite*); refine `נְבוֹן דָּבָר` (*discerning in speech*). | *““Behold, I have seen a son of Jesse the Bethlehemite who is skilled in playing, a man of valor, a warrior, prudent in speech, a man of fine presence, and Yahweh is with him.””* → *““I have seen a son of Jesse the Bethlehemite—one skilled at playing, a man of valor, a warrior, discerning in speech, of fine presence, and Yahweh is with him.””* |
| 30 | `16:22` | `OLV` | Break 11-word verbatim ESV/NRSV echo (*Let David remain in my service, for he has found favor in my sight.*). | *“Let David remain in my service, for he has found favor in my sight.”* → *“Let David stay in attendance before me, for he has won favor in my eyes.”* |

---

## 4. Final Sign-Off

All 4 files (`ch_13.json` – `ch_16.json`) pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**, exact **`H3068 = 63/63/63`** (`6, 13, 28, 16`; `0` `LORD`), exact **`15:22 = 5/5/5`** & **`15:23 = 4/4/4`** poetic line parity (`131` other verses strictly prose with `0` `\n`), **all `7` Pass 2A surgical fixes preserved verbatim**, **all `5` *Ketiv/Qere* verses (`6` pairs) intact**, clean-room originality across every pericope and spotlighted passage, balanced curly quotes, zero ASCII quotes, zero stray markdown, zero single brackets in `OLV`/`ODV`, zero `shall`/contractions in `ODV`, ratios in **`[1.09, 3.50]`**, and **`auditor_model: ""`**. Ready for Pass 3 final verification & stamping.
