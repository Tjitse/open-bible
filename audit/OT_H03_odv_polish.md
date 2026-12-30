# OT Batch H03 — ODV Polish Audit Report (`Judges 1–10`)

- **Files Edited:** `json/ot/JDG/ch_01.json` – `ch_10.json` (**`dynamic` field ONLY**)
- **Source Hebrew:** `data\ot\JDG\ch_01.json` – `ch_10.json`
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("JDG", ch, src, tr)` (`pipeline\export_bible.py`)

---

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` keys (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, chapter metadata) across Judges 1–10 were hashed deterministically before and after editing.

- **Before SHA-256:** `0bf1de7c055702accf9f6eb13671d3d9b18bea92e2e0fff9ccc2e431662d19ad`
- **After SHA-256:**  `0bf1de7c055702accf9f6eb13671d3d9b18bea92e2e0fff9ccc2e431662d19ad`
- **Status:** **IDENTICAL (100% preserved)**

---

## 2. Per-Chapter Quantitative Metrics

| Ch | VV | OLV w | ODV Before | ODV After | Δ (A−B) | Δ (A−OLV) | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max | Poetry `\n` | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|:---:|
| 01 | 36 | 925 | 829 | 731 | −98 | −194 | 0→0 | 2→0 | 4→0 | 0.91–2.00 | — | `errs=[], warns=[]` |
| 02 | 23 | 623 | 640 | 518 | −122 | −105 | 2→0 | 7→0 | 5→0 | 1.04–2.00 | — | `errs=[], warns=[]` |
| 03 | 31 | 788 | 752 | 631 | −121 | −157 | 5→0 | 3→0 | 2→0 | 0.86–2.38 | — | `errs=[], warns=[]` |
| 04 | 24 | 685 | 687 | 543 | −144 | −142 | 4→0 | 5→0 | 6→0 | 0.91–1.82 | — | `errs=[], warns=[]` |
| 05 | 31 | 712 | 778 | 636 | −142 | −76 | 7→0 | 11→0 | 3→0 | 1.30–2.29 | 30/30 | `errs=[], warns=[]` |
| 06 | 40 | 1,144 | 1,201 | 936 | −265 | −208 | 3→0 | 8→0 | 6→0 | 0.89–1.80 | — | `errs=[], warns=[]` |
| 07 | 25 | 852 | 876 | 640 | −236 | −212 | 2→0 | 0→0 | 5→0 | 0.92–1.80 | — | `errs=[], warns=[]` |
| 08 | 35 | 860 | 910 | 721 | −189 | −139 | 2→0 | 9→0 | 6→0 | 1.05–2.17 | — | `errs=[], warns=[]` |
| 09 | 57 | 1,520 | 1,531 | 1,101 | −430 | −419 | 0→0 | 5→0 | 9→0 | 1.00–1.86 | — | `errs=[], warns=[]` |
| 10 | 18 | 443 | 380 | 315 | −65 | −128 | 0→0 | 4→0 | 0→0 | 0.86–2.00 | — | `errs=[], warns=[]` |
| **TOT** | **320** | **8,552** | **8,584** | **6,772** | **−1,812** | **−1,780** | **25→0** | **54→0** | **46→0** | **0.86–2.38** | **30/30** | **10/10 CLEAN** |

- Net tightening: **−21.1%** vs. ODV before (`8,584 → 6,772`), **−20.8%** vs. OLV (`8,552 → 6,772`).
- Every verse ratio lies strictly inside `[0.85, 4.20]` (`0.86–2.38`).

---

## 3. Notable Before / After Samples

- **JDG 1:3** (38w → 32w; preserved `allotted territory` glossary/note lock):
  - *Before:* Judah then proposed to his brother tribe Simeon, “Come up with me into my allotted territory so we can fight the Canaanites together, and I will go with you into your territory in return.” So Simeon joined him.
  - *After:* Judah said to his brother tribe Simeon, “Come with me into my allotted territory, and let us fight the Canaanites. Then I will go with you into yours.” So Simeon joined him.
- **JDG 2:18** (43w → 34w; split run-on, cut `deep` padding):
  - *Before:* Whenever Yahweh raised up judges for them, Yahweh stayed with the judge and rescued them from the power of their enemies for as long as that judge lived, because Yahweh felt deep compassion at their groaning under those who oppressed and crushed them.
  - *After:* Whenever Yahweh raised up a judge for them, Yahweh stayed with that judge and saved them from their enemies as long as the judge lived. He took pity on their groaning under their oppressors.
- **JDG 3:25** (36w → 30w; removed `utterly`, `—`):
  - *Before:* They waited until they became utterly embarrassed, yet he still did not open the doors of the upper room. Finally they fetched the key and opened them—and there lay their master, sprawled dead on the floor!
  - *After:* They waited until they grew embarrassed, yet he still did not open the doors. Finally they took the key and unlocked them. There lay their master dead on the floor!
- **JDG 4:8** (24w → 15w; natural dialogue contractions):
  - *Before:* Barak replied to her, “If you come with me, I will go; but if you refuse to come with me, I will not go.”
  - *After:* Barak told her, “If you go with me, I’ll go. If you don’t, I won’t.”
- **JDG 5:7** (22w → 18w; Song of Deborah poetry, uncontracted, exact 2 `\n`):
  - *Before:* `The rural villages of Israel stood deserted—completely emptied—\nuntil I, Deborah, rose up,\nuntil I stepped forward as a mother in Israel.`
  - *After:* `Israel’s villages stood abandoned, deserted,\nuntil I, Deborah, rose up,\nuntil I arose as a mother in Israel.`
- **JDG 5:30** (43w → 35w; poetry, exact 4 `\n`, fixed plural possessive `’` quote balance, rhetorical `?`):
  - *Before:* `‘Surely they are busy gathering and dividing the plunder—\na captive woman or two for every fighting man,\nbrightly dyed robes as plunder for Sisera,\nplunder of dyed and embroidered garments,\na finely dyed, doubly embroidered scarf for the necks of the captives?’`
  - *After:* `‘Are they not finding and dividing the spoil?\nA captive woman or two for every warrior,\ndyed robes of plunder for Sisera,\ndyed robes richly embroidered,\ndoubly embroidered cloth for the necks of the captives?’`
- **JDG 6:13** (58w → 37w; crisp conversational complaint, kept `Yahweh is` uncontracted):
  - *Before:* Gideon replied to him, “Excuse me, sir, if Yahweh is truly with us, why has all this happened to us? Where are all the wonderful deeds our ancestors told us about when they said, ‘Did Yahweh not bring us up out of Egypt?’ Instead, Yahweh has now abandoned us and handed us over to the grip of Midian.”
  - *After:* Gideon replied, “Excuse me, sir. If Yahweh is really with us, why has all this happened? Where are the wonders our ancestors described, saying, ‘Didn’t Yahweh bring us out of Egypt?’ Now he’s abandoned us to Midian.”
- **JDG 6:22** (27w → 22w; preserved `Sovereign Yahweh` compound H136+H3069 lock):
  - *Before:* When Gideon realized that it was the angel of Yahweh, he cried out, “Oh no, Sovereign Yahweh! I have seen the angel of Yahweh face to face!”
  - *After:* Realizing it was the angel of Yahweh, Gideon cried, “Alas, Sovereign Yahweh! I have seen the angel of Yahweh face to face!”
- **JDG 7:24** (58w → 30w; cut duplication cleanly):
  - *Before:* Gideon also sent messengers throughout the hill country of Ephraim with this call: “Come down to intercept the Midianites and capture the streams and river crossings ahead of them as far as Beth-barah, along with the Jordan itself.” So all the men of Ephraim mobilized and captured the waterways as far as Beth-barah, together with the Jordan crossings.
  - *After:* Gideon sent messengers through Ephraim’s hill country: “Come down and intercept Midian. Seize the waterways ahead of them to Beth-barah and the Jordan!” So Ephraim mobilized and captured those crossings.
- **JDG 8:15** (43w → 33w; split `34w` nested quote sentence, dropped `—`):
  - *Before:* Then Gideon arrived at Succoth and confronted the men of the city: “Here are Zebah and Zalmunna—the very ones you mocked me about when you said, ‘Do you already have Zebah and Zalmunna in your grasp, that we should feed your exhausted men?’”
  - *After:* Gideon went to the men of Succoth and said, “Here are Zebah and Zalmunna. You mocked me over them, asking, ‘Are they already in your hands, that we should feed your exhausted men?’”
- **JDG 9:15** (33w → 26w; Jotham's fable, vivid & uncontracted):
  - *Before:* The thornbush answered the trees, ‘If you are genuinely anointing me as your king, come shelter beneath my shadow. If not, may fire roar out from the thornbush and burn up Lebanon’s cedars!’
  - *After:* The thornbush answered, ‘If you truly anoint me as king, shelter beneath my shade. If not, may fire burst from the thornbush and burn Lebanon’s cedars!’
- **JDG 9:48** (48w → 33w; kept `an axe` note alignment, removed `—`):
  - *Before:* So Abimelech led all his troops up Mount Zalmon. Taking an axe in his hand, he cut down a branch from the trees, hoisted it onto his shoulder, and shouted to the men with him, “You saw what I just did—hurry up and do the exact same thing!”
  - *After:* So Abimelech climbed Mount Zalmon with all his troops. Taking an axe, he cut a branch, hoisted it on his shoulder, and shouted, “You saw what I did. Hurry and do the same!”
- **JDG 10:16** (21w → 20w; preserved compassionate anthropopathism noted in apparatus):
  - *Before:* So they banished the foreign gods from their community and worshiped Yahweh, and he could no longer endure watching Israel suffer.
  - *After:* So they put away the foreign gods and served Yahweh, and he could no longer bear to see Israel suffer.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JDG", ch, src, tr)`:** `errs=[], warns=[]` on all 10 chapters (0 errors, 0 warnings).
- **Divine Name Lock (Charter §5.1):** **111× `H3068` + 1× `H3069` (`JDG 6:22`)** verified against source tokens (`strong` field); **0** missing `Yahweh`, **0** all-caps `LORD`. Compound `אֲדֹנָי יְהוִה` at `JDG 6:22` preserved as `Sovereign Yahweh`.
- **OT Ratio Band `[0.85, 4.20]`:** **0** violations (range `0.86–2.38`).
- **Poetry Parity:** **`JDG 5:2–31`** — **30/30** verses match `literary` `\n` count exactly; uncontracted throughout. **`JDG 9:8–15`** — not flagged `is_poetry: true`; zero `\n`, dignified uncontracted fable style.
- **Quotes & Typography:**
  - Outer double curly quotes `“ ”`: **91/91 balanced** across all 10 chapters (`Ch 01: 8/8`, `02: 2/2`, `03: 5/5`, `04: 11/11`, `05: 1/1`, `06: 21/21`, `07: 11/11`, `08: 16/16`, `09: 12/12`, `10: 4/4`).
  - Nested single curly quotes `‘ ’`: **100% balanced** across all 10 chapters (resolved `JDG 5:22, 5:30` plural possessives so no parser collision).
  - Straight ASCII quotes (`'` / `"`): **0**.
  - Single brackets (`[...]`): **0**.
  - Markdown italics (`*` / `_`): **0**.
  - Unicode NFC failures: **0**.
- **Punctuation & Sentence Length:** `;` = **0**, `—` = **0**, sentences `>=32w` = **0**.
- **Contractions Audit:** Used strictly inside conversational human dialogue (`1:14, 15, 24; 3:24; 4:8, 18, 19, 22; 6:13, 31; 8:1, 2, 5, 7, 9; 9:2, 3, 28, 29, 36, 38`). Zero contractions in narrative prose, `JDG 5`, `JDG 9:8–15`, `JDG 9:16–20` curse, prayers (`6:36–39; 10:15`), divine speeches/oracles (`2:1–3; 4:6–7; 6:8–10, 14, 16, 23, 25–26; 7:2–10; 10:11–14`), or oaths (`8:19`).
- **Glossary / Filler Lock:** Only intentional `completely` retained at `JDG 1:17` (`completely destroyed`, `חָרַם` H2763, locked in `HISTORICAL_glossary.json` and explicitly cited in `JDG 1:17` note). Harmonized `JDG 10:6` from `Ashtoreths` to `Ashtaroth` to match `JDG 2:13` and `OLV`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| JDG 3:15 | a left-handed Benjaminite | אִישׁ אִטֵּר יַד־יְמִינוֹ | a man restricted in his right hand / ambidextrous | LXX (B) renders ἀμφοτεροδέξιον (‘ambidextrous’); ‘left-handed’ captures the ironic Benjaminite (‘son of the right hand’) pun. |
| JDG 4:11 | Moses’s brother-in-law | חֹתֵן מֹשֶׁה | Moses’s father-in-law | Semantic range of חֹתֵן (H2859) covers male in-laws; ‘brother-in-law’ harmonizes with Num 10:29 while OAV/OLV retain ‘father-in-law’. |
| JDG 5:2 | loosed their hair for battle | בִּפְרֹעַ פְּרָעוֹת | took the lead / stood ready as leaders | Cognate Arabic *faraʿa* supports ‘led’ (reflected in OSHB glosses and v. 9 echo), while Hebrew פָּרַע I evokes warriors’ unbound hair. |
| JDG 5:5 | shook before Yahweh, the One of Sinai | נָזְלוּ ... זֶה סִינַי | flowed/melted before Yahweh, even Sinai | MT vocalizes נָזְלוּ as ‘flowed/melted’ (נָזַל); consonantal Niphal of זָלַל yields ‘shook/quaked’ (matching LXX ἐσαλεύθησαν). |
| JDG 5:30 | A captive woman or two … necks of the captives | רַחַם רַחֲמָתַיִם … לְצַוְּארֵי שָׁלָל | a womb, two wombs … necks of the plunderer | Raw martial synecdoche preserved literally in OAV/OLV; emending שָׁלָל to שֹׁלֵל yields ‘necks of the plunderer’ (cf. LXX singular ‘his neck’). |
| JDG 6:25 | your father’s bull, that is, the second bull, seven years old | פַּר־הַשּׁוֹר אֲשֶׁר לְאָבִיךָ וּפַר הַשֵּׁנִי שֶׁבַע שָׁנִים | your father’s young bull and a second bull, seven years old | Waw may be copulative (two bulls, literal OAV/OLV) or epexegetical (one seven-year-old bull, matching vv. 26, 28 and 7 years of oppression). |
| JDG 8:24 | an earring from your plunder | נֶזֶם שְׁלָלוֹ | a nose ring from your plunder | נֶזֶם (H5141) denotes either a nose ring or an earring; Bedouin/Ishmaelite parallel leaves both historically plausible. |
| JDG 10:16 | could no longer bear to see Israel suffer | וַתִּקְצַר נַפְשׁוֹ בַּעֲמַל יִשְׂרָאֵל | grew impatient with Israel’s misery | Idiom ‘his soul grew short’ carries deliberate tension between exasperation (cf. Judg 16:16) and anguished compassion. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` references citing `ODV` wording across Judges 1–10 (including `1:1`, `1:3`, `1:17`, `1:34`, `2:1`, `2:6`, `2:22`, `3:3`, `3:5`, `3:15`, `3:24`, `3:27`, `4:3`, `4:11`, `4:12`, `5:2`, `5:5`, `5:30`, `6:3`, `6:22`, `6:24`, `6:25`, `6:31`, `6:32`, `9:48`, and `10:16`) remain aligned with the polished `dynamic` text.
