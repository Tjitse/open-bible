# OT Batch P04 ODV Polish Audit — Genesis 31–40

**Scope:** `dynamic` (`ODV`) field only in `json/ot/GEN/ch_31.json` through `ch_40.json` (10 chapters, 322 verses).  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Source Hebrew:** `data\ot\GEN\ch_31.json`–`ch_40.json`  
**Verifier:** `export_bible.audit_ot_chapter("GEN", ch, src, tr)`

---

## Section 1: Before/After Non-`dynamic` SHA-256

Hash computed over all non-`dynamic` fields across `ch_31.json`–`ch_40.json` (canonical JSON with `ensure_ascii=False, sort_keys=True`):

| Stage | SHA-256 |
| --- | --- |
| **Before** | `ed0965c1529bb98d411e6ff4cb0480cfb149ab670272e52dd2bbefba920ac131` |
| **After** | `ed0965c1529bb98d411e6ff4cb0480cfb149ab670272e52dd2bbefba920ac131` |
| **Match** | **100% identical** (`PASS`) |

Formatting preserved as UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing newline. No `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, or metadata field was modified.

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV w | ODV before | ODV after | Delta (after−before) | Delta (after−OLV) | `;` (b→a) | `—` (b→a) | `>=32w` (b→a) | Ratio min–max (after) | `errs` / `warns` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: |
| 31 | 54 | 1,347 | 1,415 | 1,196 | −219 | −151 | 3 → 0 | 13 → 0 | 7 → 0 | 1.00–2.44 | 0 / 0 |
| 32 | 33 | 791 | 784 | 683 | −101 | −108 | 1 → 0 | 5 → 0 | 1 → 0 | 1.17–2.00 | 0 / 0 |
| 33 | 20 | 493 | 494 | 398 | −96 | −95 | 0 → 0 | 1 → 0 | 0 → 0 | 1.10–2.40 | 0 / 0 |
| 34 | 31 | 766 | 709 | 599 | −110 | −167 | 4 → 0 | 7 → 0 | 1 → 0 | 0.93–2.20 | 0 / 0 |
| 35 | 29 | 607 | 612 | 551 | −61 | −56 | 1 → 0 | 10 → 0 | 0 → 0 | 1.00–2.14 | 0 / 0 |
| 36 | 43 | 803 | 764 | 664 | −100 | −139 | 7 → 0 | 6 → 0 | 1 → 0 | 0.88–2.29 | 0 / 0 |
| 37 | 36 | 874 | 944 | 763 | −181 | −111 | 0 → 0 | 5 → 0 | 1 → 0 | 1.12–2.25 | 0 / 0 |
| 38 | 30 | 753 | 802 | 669 | −133 | −84 | 0 → 0 | 1 → 0 | 0 → 0 | 1.08–2.50 | 0 / 0 |
| 39 | 23 | 608 | 577 | 481 | −96 | −127 | 1 → 0 | 4 → 0 | 0 → 0 | 1.00–1.91 | 0 / 0 |
| 40 | 23 | 534 | 540 | 444 | −96 | −90 | 1 → 0 | 7 → 0 | 4 → 0 | 1.10–2.00 | 0 / 0 |
| **Total** | **322** | **7,576** | **7,641** | **6,448** | **−1,193** | **−1,128** | **18 → 0** | **59 → 0** | **15 → 0** | **0.88–2.50** | **0 / 0** |

*All 10 chapters are leaner than `OLV`, with longest sentence across the entire batch = 27 words (`GEN 31:18`, `31:42`).*

---

## Section 3: Notable Before / After Samples

- **GEN 31:5** (removed `;`, trimmed padding, split 36w sentence, natural dialogue contraction)
  - Before: *He told them, “I can see from the look on your father’s face that he no longer feels the same toward me as he once did; yet the God of my father has been with me.*
  - After: *He told them, “I can see from your father’s face that he doesn’t feel the same toward me anymore. Still, the God of my father has been with me.*
- **GEN 31:29** (removed `;` and `—`, split long clause, preserved uncontracted divine warning inside single quotes)
  - Before: *I have the power right now to harm all of you; but last night the God of your father warned me, ‘Watch yourself—do not say anything to Jacob, either good or bad.’*
  - After: *I have the power to harm you. Yet last night the God of your father warned me, ‘Watch yourself. Do not say anything to Jacob, either good or bad.’*
- **GEN 31:42** (removed 2 `—`, trimmed bloat while retaining *Fear of Isaac* and dignified covenant rhetoric)
  - Before: *If the God of my father—the God of Abraham and the Fear of Isaac—had not been on my side, you would surely have sent me away empty-handed right now. But God saw my hardship and the exhausting labor of my hands, and last night he rendered his verdict.”*
  - After: *If the God of my father, the God of Abraham and the Fear of Isaac, had not stood with me, you would have sent me away empty-handed. But God saw my hardship and labor, and last night he passed judgment.”*
- **GEN 32:10** (prayer kept strictly uncontracted; removed 2 `—`, split 32w sentence, restored Hebrew *father Abraham* and *do good to you*)
  - Before: *Then Jacob prayed, “God of my grandfather Abraham and God of my father Isaac—Yahweh, who told me, ‘Go back to your homeland and your relatives, and I will make you prosper’—*
  - After: *Then Jacob prayed, “God of my father Abraham and God of my father Isaac, Yahweh. You told me, ‘Return to your land and your relatives, and I will do good to you.’*
- **GEN 32:29** (Peniel kept faithful, dignified, uncontracted)
  - Before: *Then the man said, “Your name will no longer be Jacob, but Israel, because you have struggled with God and with people and have prevailed.”*
  - After: *Then he said, “Your name will no longer be Jacob, but Israel, because you have struggled with God and with people and have prevailed.”*
- **GEN 34:30** (removed `;` and `—`, tightened phrasing, crisp conversational contractions)
  - Before: *Then Jacob rebuked Simeon and Levi: “You have brought ruin on me! You have made me despised among the people who live in this land—the Canaanites and the Perizzites. Our numbers are small; if they unite against me and attack, both I and my entire household will be wiped out.”*
  - After: *Then Jacob rebuked Simeon and Levi: “You’ve brought ruin on me! You’ve made me despised among the Canaanites and Perizzites living in this land. Our numbers are small. If they unite and attack me, I and my household will be destroyed.”*
- **GEN 35:11** (divine promise kept uncontracted; removed 2 `—`, preserved locked *God Almighty* and *Be fruitful and multiply*)
  - Before: *God continued, “I am God Almighty. Be fruitful and increase in number! A nation—indeed, an assembly of nations—will descend from you, and kings will come from your own lineage.*
  - After: *God continued, “I am God Almighty. Be fruitful and multiply! A nation, even an assembly of nations, will come from you, and kings will come from your own line.*
- **GEN 36:6** (genealogy/migration kept uncontracted; split 41w sentence into two crisp sentences)
  - Before: *Then Esau gathered his wives, his sons, his daughters, and everyone in his household, along with his livestock, all his other animals, and all the wealth he had acquired in Canaan, and moved to another land, away from his brother Jacob.*
  - After: *Then Esau took his wives, sons, daughters, and everyone in his household. With his livestock, other animals, and all the property he acquired in Canaan, he moved to another land away from his brother Jacob.*
- **GEN 37:23** (removed 2 `—`, preserved Hebrew repetition *his tunic, the ornate robe* keeping ratio 1.12)
  - Before: *So as soon as Joseph reached his brothers, they stripped off his tunic—the ornate robe he was wearing—*
  - After: *As soon as Joseph reached his brothers, they stripped off his tunic, the ornate robe he was wearing.*
- **GEN 38:26** (faithful, unsoftened rendering of Judah’s confession and restraint)
  - Before: *Judah recognized them at once and declared, “She is more in the right than I am, because I failed to give her to my son Shelah.” And he never had intimate relations with her again.*
  - After: *Judah recognized them and confessed, “She’s more in the right than I am, because I didn’t give her to my son Shelah.” And he never slept with her again.*
- **GEN 39:8** (removed `;` and `—`, natural dialogue contractions while keeping Joseph’s theological refusal in v. 9 dignified)
  - Before: *But Joseph refused. He told his master’s wife, “Look—because I am here, my master does not worry about anything in this household; he has entrusted everything he owns to my care.*
  - After: *But he refused and told her, “Look, with me here, my master doesn’t worry about anything in this house. He’s put everything he owns in my care.*
- **GEN 40:13** (split 38w sentence, trimmed padding, natural contraction in spoken interpretation)
  - Before: *Within three days, Pharaoh will lift up your head in pardon and reinstate you to your post, and you will again place Pharaoh’s cup into his hand just as you used to do when you were his cupbearer.*
  - After: *In three days, Pharaoh will lift your head and restore you to your post. You’ll again place Pharaoh’s cup in his hand, just as before.*

---

## Section 4: Verifier & Gate Results

| Gate | Result |
| --- | --- |
| Non-`dynamic` SHA-256 identical | **PASS** (`ed0965c1529bb98d411e6ff4cb0480cfb149ab670272e52dd2bbefba920ac131`) |
| `export_bible.audit_ot_chapter` (`errs` / `warns`) | **PASS** (`0` errs, `0` warns across all 10 chapters) |
| OT Ratio Band `[0.85, 4.20]` | **PASS** (`0.88–2.50`) |
| Semicolons (`;`) | **PASS** (`0`) |
| Em-dashes (`—`) | **PASS** (`0`) |
| Sentences `>= 32` words | **PASS** (`0`; max 27w) |
| Poetry `\n` parity | **PASS** (`0` mismatches; no `is_poetry: true` verses in batch) |
| Curly quotes `“ ”` / `‘ ’` balanced & nested | **PASS** (10/10 chapters clean) |
| Straight ASCII quotes (`'` / `"`) | **PASS** (`0`) |
| Single brackets (`[...]`) | **PASS** (`0`) |
| Markdown italics (`*` / `_`) | **PASS** (`0`) |
| Unicode NFC clean | **PASS** (`0` issues) |
| Divine Name Lock (`H3068` / `H3069` → `Yahweh`) | **PASS** (`0` violations) |
| All-caps `LORD` | **PASS** (`0`) |
| Register discipline (contractions in human dialogue only; uncontracted narrative, prayers, divine speeches, genealogies) | **PASS** (verified by regex audit) |

*Special-care passages verified:* **GEN 32:22–32** (Peniel), **GEN 35:10–12** (Bethel covenant renewal), **GEN 36** (Edomite genealogy & kings), and **GEN 38** (Judah & Tamar) all preserved faithfully without softening.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| GEN 31:42 | the Fear of Isaac | פַּחַד יִצְחָק | the Kinsman of Isaac / the Awesome One of Isaac | Traditional divine epithet (`פַּחַד`, “dread/fear”) is retained; W. F. Albright’s cognate proposal “Kinsman” remains disputed. |
| GEN 32:29 | you have struggled with God and with people | שָׂרִיתָ עִם־אֱלֹהִים וְעִם־אֲנָשִׁים | you have striven with divine and human beings | Narrative etymology plays on rare root `שָׂרָה`, while grammatical form *Yiśrā-ʾēl* can read “God strives/rules.” |
| GEN 32:33 | the sciatic sinew on the hip socket | גִּיד הַנָּשֶׁה אֲשֶׁר עַל־כַּף הַיָּרֵךְ | the tendon of the thigh socket / nerve that shrank | Rare noun `נָשֶׁה` is linked to sciatic nerve/tendon tradition; exact anatomical identification varies. |
| GEN 36:2 | granddaughter of Zibeon the Hivite | בַּת־צִבְעוֹן הַחִוִּי | daughter of Zibeon the Hivite | MT reads `בַּת` twice (cf. 36:14, 24–25 where Anah is Zibeon’s son); ODV harmonizes transparently as “granddaughter.” |
| GEN 36:24 | found the hot springs in the wilderness | מָצָא אֶת־הַיֵּמִם בַּמִּדְבָּר | found the mules / found the waters | Hapax `הַיֵּמִם` is famously uncertain (Vulgate “hot springs,” KJV “mules,” Syriac “waters”). |
| GEN 37:3 | an ornate, long-sleeved robe | כְּתֹנֶת פַּסִּים | a tunic of many colors / a royal robe with long sleeves | Phrase recurs only in 2 Sam 13:18–19; LXX ποικίλον favored “multicolored,” while modern lexica favor “ornate / full-length (to palms/ankles).” |
| GEN 38:26 | She’s more in the right than I am | צָדְקָה מִמֶּנִּי | She is more righteous than I | Comparative forensic `צָדַק מִן` acknowledges legal/covenant vindication (cf. 1 Sam 24:18; LXX “has been justified rather than I”). |
| GEN 40:19 | hang you on a stake | וְתָלָה אוֹתְךָ עַל־עֵץ | impale you on a tree / pole | In Egyptian penal context, post-execution display on a wooden pole/tree is more likely than modern gallows hanging. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` references to `ODV` across Genesis 31–40 (including `31:3`, `31:21`, `31:49`, `32:6`, `32:10`, `32:11`, `32:14`, `32:21`, `33:11`, `33:18`, `35:12`, `35:14`, `35:20`, `37:3`, `38:7`, `38:10`, `39:1–5`, `39:9`, `39:21`, `39:23`) remain fully aligned with the polished `dynamic` text.
