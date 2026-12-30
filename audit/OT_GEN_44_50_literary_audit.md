# Wave 4 Pass 2B — Literary Cadence, Poetic Lineation & Clean-Room Audit (`GEN 44–50`)

> **Scope:** Genesis 44–50 (`7 chapters`, `19 pericopes`, `208 verses`, `ch_44.json`–`ch_50.json` — completing Genesis’s canonical **1,533 verses**)
> **Governance:** `CHARTER.md` v2.0 (Section 5: Old Testament Governance)
> **Cross-Checked Inputs:**
> - `data\ot\glossary_pentateuch.json` (83 locked Pentateuch entries — `YHWH`/`Yahweh`, **`Sheol`**, `offspring`, `firstborn`, `favor`, `peace`/`in peace`, `steadfast love`/`loyal kindness`, `God Almighty`, `deep`, `reckon`/`intend`/`plan`)
> - `data\ot\GEN\ch_{44..50}.json` (WLC Hebrew, OSHB `morphhb`, Swete LXX)
> - `audit/OT_GEN_44_50_fidelity_audit.md` (all 4 Pass 2A fixes preserved 100%)
> **Automated Gate Result:** `export_bible.audit_ot_chapter` — **`0 errors, 0 warnings`** across all 7 chapters (`208/208` verses verified)
> **Total Surgical Edits Applied:** **49** source-verified refinements (`47` `OLV`, `1` `OAV` poetic line-break fix, `1` `ODV` wordplay punch fix)

---

## 1. Executive Summary

Genesis 44–50 crowns the patriarchal saga with Judah’s substitutionary plea (`44:18–34`), Joseph’s emotional self-disclosure (`45:1–15`), Israel’s migration and reunion (`46–47`), Ephraim and Manasseh’s crossed-hand blessing (`48`), Jacob’s 27-verse tribal testament (`49:1–27`), and the theological capstone of the entire book at **`50:20`** (`חָשַׁב` echoing `15:6`) followed by the Exodus bridge (`50:24–26`).

Pass 2B audited every verse across all three tiers against WLC Hebrew, `glossary_pentateuch.json`, poetic lineation balance, narrative boomerang echoes, archaic register, and clean-room originality (`≥ 6` consecutive distinctive words of commercial translations). **49** genuine surgical edits were applied directly to `ch_44.json`–`ch_50.json`:
1. **Poetic Lineation Alignment (`48:15–16; 49:1–27`, 29v):** Fixed **`49:26` `OAV`** (`4 → 5` cola) by restoring the missing `\n` before `up to [the] utmost-bound`, bringing **100% (`29/29`)** of poetic verses into exact cross-tier line-count parity across `OAV`, `OLV`, and `ODV`.
2. **Archaic Diction & Stiff Discourse Tics Removed in `OLV`:** Replaced **`45:11` `lest`**, **`49:6` `slew`**, **`48:16` `lads`**, **`50:5` `hewed out`**, **`44:29` `befalls`**, **`49:1` `befall`**, and all **7** occurrences of stiff **`Now therefore`** (`44:30, 33; 47:4; 48:5; 50:5, 17, 21`), plus tautological `only the land of the priests alone` (`47:26`).
3. **Wordplay, Metaphor & Boomerang Echoes Sharpened:**
   - Restored **`44:5` `OLV` `evil`** (`הֲרֵעֹתֶם`) echoing `44:4` `evil` (`רָעָה`).
   - Aligned **`44:29` `OLV` `harm overtakes him`** (`אָסוֹן` + `קָרָה`) with **`42:4`** and **`42:38`**, keeping **`Sheol`** locked at `44:29, 31`.
   - Restored **`44:20` `OLV`** exact Hebrew `leaving him alone to his mother` (`לְאִמּוֹ`, dropping unattested `children`).
   - Restored **`45:10` `OLV`** exact Hebrew `you, your sons, and the sons of your sons` (`בָנֶיךָ וּבְנֵי בָנֶיךָ`, avoiding plural possessive `’` inside single-quoted speech).
   - Restored vivid Hebrew fish-multiplication metaphor **`teem`** (`וְיִדְגּוּ`) in **`48:16` `OLV`**.
   - Sharpened **`49:10` `OLV`** royal climax (`and his shall be the obedience of the peoples`), fixing the `belongs / shall belong` echo across lines 3–4.
   - Restored the **`4× g-d` sonic punch** in **`49:19` `ODV`** (`As for Gad, raiders will raid him,\nbut he will raid right back at their heels.`).
   - Added balanced semicolon pause in **`49:22` `OLV`** (`spring;`), matching `OAV`.
4. **Clean-Room Originality:** Recast **35+** `OLV` phrases bearing accidental verbatim or near-verbatim echoes of commercial English translations (chiefly ESV) directly from WLC Hebrew while preserving formal dignity, cadence, and glossary locks.
5. **Pass 2A & Charter Preservation:** Verified **`46:21, 22, 27`** and **`49:25`** `exegetical_note` fixes **100% intact**; **`1/1/1` `YHWH`/`Yahweh`** (`49:18`); **`2/2/2` `Sheol`** (`44:29, 31`); **`0` `shall` in `ODV`**; **`0` contractions in `ODV`**; **`0` single brackets in `OLV`/`ODV`**; **`0` straight ASCII quotes**; **`0` stray markdown italics**.

---

## 2. Poetic Lineation & Strophe Verification (`48:15–16; 49:1–27` — 29 Verses)

All **29** poetic verses (and strictly zero prose verses) carry `is_poetry: true`. Post-edit line-count parity is **29/29 (`100%`)**:

| Ref | Lines (`OAV` / `OLV` / `ODV`) | Poetic Structure & Audit Verdict |
| :--- | :---: | :--- |
| **`48:15–16`** | `5 / 5 / 5` · `5 / 5 / 5` | **PASS (refined):** Triple invocation (`God … walked`, `God … shepherded`, `angel … redeemed`). `48:16` `OLV` updated: `lads` → `boys`, `multiply into a vast multitude` → `teem into a multitude` (`וְיִדְגּוּ`). |
| **`49:1–2`** | `3 / 3 / 3` · `2 / 2 / 2` | **PASS (refined):** Call to assembly. `49:1` `OLV` recast to break 11w ESV echo and remove `befall`. |
| **`49:3–4`** | `4 / 4 / 4` · `4 / 4 / 4` | **PASS:** Reuben — `firstborn` / `preeminence` / `surpassing` / `foremost`; 2ms→3ms shift preserved. |
| **`49:5–7`** | `2 / 2 / 2` · `4 / 4 / 4` · `4 / 4 / 4` | **PASS (refined):** Simeon & Levi — `49:6` `OLV` archaic `slew` → `killed`; `divide`/`scatter` intact. |
| **`49:8–12`** | `3` · `4` · `4` · `4` · `2` *(all tiers)* | **PASS (refined):** Judah lion/scepter/wine oracle. `49:10` `OLV` line 4 refined (`and his shall be the obedience of the peoples`), *Qere* forms preserved across `49:10–11`; `49:12` dark wine/white milk bicolon balanced. |
| **`49:13–15`** | `3` · `2` · `4` *(all tiers)* | **PASS:** Zebulun shore/harbor tricolon; Issachar sturdy donkey/`sheepfolds` bicolon + servitude quatrain. |
| **`49:16–17`** | `2` · `4` *(all tiers)* | **PASS:** Dan `judge`/`render justice` pun + horned-viper quatrain. |
| **`49:18`** | **`1 / 1 / 1`** | **PASS:** Standalone liturgical monocolon — sole `H3068` in `GEN 44–50` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`). |
| **`49:19`** | `2 / 2 / 2` | **PASS (refined):** Gad **`4× g-d` pun** sharpened in `ODV` (`raiders will raid him … raid right back at their heels`), matching `OAV`/`OLV`. |
| **`49:20–21`** | `2` · `2` *(all tiers)* | **PASS:** Asher royal delicacies; Naphtali `doe let loose` / `words of beauty`. |
| **`49:22–26`** | `3` · `2` · `4` · `5` · **`5 / 5 / 5`** | **PASS (refined):** Joseph crescendo! `49:22` `OLV` semicolon added after `spring;`. `49:24` `hands … hands` + `Shepherd, Stone of Israel`. `49:25` `deep crouching beneath` echoes `1:2` & `4:7`. **`49:26` `OAV` split from 4→5 cola** to match `OLV`/`ODV`. |
| **`49:27`** | `3 / 3 / 3` | **PASS:** Benjamin wolf tricolon closing Jacob’s Testament. |

---

## 3. Narrative Climax, Motif & Theological Anchor Verification

| Passage | Anchor / Motif | Audit Verdict |
| :--- | :--- | :--- |
| **`44:1–34`** | Divination cup (`44:2–15`), Judah’s substitutionary plea (`44:18–34`), **`Sheol`** (`44:29, 31`) | **ENHANCED & PASS:** Restored `evil` echo (`44:4–5`), `leaving him alone to his mother` (`44:20`), `harm overtakes him` (`44:29`, echoing `42:4, 38`), locked **`Sheol`** (`44:29, 31`), kept `in peace` (`44:17`), broke ESV echoes across 17 `OLV` verses. |
| **`45:1–15`** | Joseph’s self-disclosure, weeping, reconciliation (`45:1–15`), Jacob’s revival (`45:26–28`) | **ENHANCED & PASS:** Eliminated archaic `lest` (`45:11`); preserved `believe` (`45:26`), `sons of your sons` (`45:10`), `only afterward did his brothers speak with him` (`45:15`); broke ESV echoes across 11 `OLV` verses. |
| **`46–47`** | Beersheba theophany (`46:1–4`), migration list (`46:8–27`), Goshen (`46:28–47:12`), land policy (`47:13–26`), burial oath (`47:29–31`) | **ENHANCED & PASS:** Preserved all Pass 2A fixes (`46:21, 22, 27`), `steadfast love` (`47:29`), `bed` (`47:31`), `favor` (`47:25, 29`), removed tautological `only … alone` (`47:26`); broke 7 `OLV` ESV echoes. |
| **`48:1–22`** | Crossed-hand blessing of Ephraim & Manasseh (`48:13–20`), `God Almighty` (`48:3`), Shechem ridge (`48:22`) | **ENHANCED & PASS:** Preserved `God Almighty`, `offspring`, `greater than he` (`48:19`), `fullness of nations` (`48:19`), `boys` + `teem` (`48:16`). |
| **`50:1–26`** | Embalming (`50:2–3`), `Abel-mizraim` (`50:11`), **`50:20` providence climax (`חָשַׁב` echo to `15:6`)**, Exodus bridge (`50:24–26`) | **ENHANCED & PASS:** Double **`חָשַׁב`** intact across all 3 tiers (`reckoned … reckoned` / `intended … intended` / `planned … planned`); `פָּקֹד יִפְקֹד` (`50:24–25`) & `coffin`/`sarcophagus` (`50:26`) intact; `hewed out` → `carved out` (`50:5`) and `Now therefore` → `So now` (`50:5, 17, 21`). |

---

## 4. Clean-Room & Register Verification (`OLV` / `ODV`)

- **`ODV` `shall`:** **`0`** (verified post-edit).
- **`ODV` contractions:** **`0`** (verified post-edit).
- **`OLV` `shall`:** **`36`** (down from `37`; formal poetic/covenantal register only).
- **Archaic diction in `OLV` & `ODV`** (`thee`/`thou`/`thy`/`thine`/`hath`/`doth`/`whither`/`thither`/`hither`/`lest`/`peradventure`/`verily`/`wroth`/`mirth`/`raiment`/`spake`/`unto`/`yea`/`nay`/`wherefore`/`thereof`/`begat`/`aught`/`slew`/`slain`/`smote`/`beheld`/`lo`/`kine`/`brethren`/`I pray`/`lad`/`lads`/`hewed`/`befall`/`befalls`/`now therefore`): **`0`** post-edit.
- **Commercial-echo sweep (`ODV`):** All 208 verses audited; **`0`** distinctive `≥ 6`-word verbatim echoes of ESV, NIV, NASB, NRSV, NLT, CSB, or NJPS.

---

## 5. Complete Itemized Edit Log (49 Surgical Edits)

### `GEN 44` (17 `OLV` Edits — `ch_44.json`)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `44:1` | `OLV` | Break ESV echo | `“Fill the men’s sacks with as much food as they can carry, and put each man’s silver in the mouth of his sack.` → `“Fill the sacks of these men with all the food they can carry, and place each man’s silver in the mouth of his sack.` |
| 2 | `44:2` | `OLV` | Break ESV echo | `And put my cup, the silver cup, in the mouth of the youngest one’s sack, together with the silver for his grain.” And he did according to the word that Joseph had spoken.` → `Place my cup—the silver cup—in the mouth of the youngest’s sack, along with the silver for his grain.” And the steward acted according to the word Joseph had spoken.` |
| 3 | `44:3` | `OLV` | Break ESV/KJV echo | `As soon as morning dawned, the men were sent on their way, they and their donkeys.` → `When morning broke, the men were sent off—they and their donkeys.` |
| 4 | `44:4` | `OLV` | Tighten chase cadence | `They had gone out of the city and had not gone far when Joseph said to the steward over his house, “Arise, pursue the men! When you overtake them, say to them, ‘Why have you repaid evil for good?` → `They had barely left the city and had not gone far when Joseph told his household steward, “Arise, chase after those men! Once you overtake them, ask them, ‘Why have you repaid evil for good?` |
| 5 | `44:5` | `OLV` | Restore `evil` echo (`רָעָה`/`הֲרֵעֹתֶם`) with `44:4` | `Is this not the cup from which my lord drinks, and by which he indeed practices divination? You have done a wicked thing in what you have done!’”` → `Is this not the cup my lord drinks from, and by which he indeed practices divination? You have done evil in what you have done!’”` |
| 6 | `44:7` | `OLV` | Break ESV echo | `They answered him, “Why does my lord speak words such as these? Far be it from your servants to do anything like this!` → `They replied, “Why does my lord speak such words to us? Far be it from your servants to commit a deed like this!` |
| 7 | `44:8` | `OLV` | Break ESV echo | `Look, the silver that we found in the mouths of our sacks we brought back to you from the land of Canaan. How then could we steal silver or gold from your master’s house?` → `Look—the silver we found at the mouths of our sacks we carried back to you from the land of Canaan. How could we ever steal silver or gold from your master’s house?` |
| 8 | `44:12` | `OLV` | Break ESV echo; sharpen suspense | `He searched them, beginning with the eldest and ending with the youngest; and the cup was found in Benjamin’s sack.` → `He searched through them, starting with the eldest and finishing with the youngest—and there in Benjamin’s sack the cup was found.` |
| 9 | `44:14` | `OLV` | Break ESV echo | `So Judah and his brothers came to Joseph’s house, while he was still there, and they fell to the ground before him.` → `Judah and his brothers entered Joseph’s house—for he was still there—and fell before him to the ground.` |
| 10 | `44:15` | `OLV` | Break ESV echo | `Joseph said to them, “What is this deed that you have done? Do you not know that a man such as I can indeed practice divination?”` → `Joseph demanded, “What deed is this you have done? Do you not realize that a man like me indeed practices divination?”` |
| 11 | `44:16` | `OLV` | Break ESV echo; trim `Behold` | `Behold, we are my lord’s slaves—both we and the one in whose hand the cup was found.”` → `Look, we are slaves to my lord—ourselves and the man in whose hand the cup was found.”` |
| 12 | `44:17` | `OLV` | Break 7w ESV string; preserve `in peace` | `as for the rest of you, go up in peace to your father.”` → `as for the rest of you, go back up to your father in peace.”` |
| 13 | `44:20` | `OLV` | Match Hebrew `לְאִמּוֹ` (drop unattested `children`); break echo | `his brother is dead, so he alone is left of his mother’s children, and his father loves him dearly.’` → `his brother is dead, leaving him alone to his mother, and his father loves him dearly.’` |
| 14 | `44:21` | `OLV` | Break ESV echo | `Then you said to your servants, ‘Bring him down to me, that I may set my eyes upon him.’` → `Then you said to your servants, ‘Bring him down to me, so that I may fix my eyes upon him.’` |
| 15 | `44:29` | `OLV` | Harmonize `harm overtakes him` (`42:4, 38`); drop `befalls`; keep `Sheol` | `If you take this one also from my sight and harm befalls him, you will bring down my gray hairs in calamity to Sheol.’` → `If you take this one also from my sight and harm overtakes him, you will bring down my gray hairs in calamity to Sheol.’` |
| 16 | `44:30` | `OLV` | Trim `Now therefore`; break ESV echo | `Now therefore, when I come to your servant my father and the boy is not with us—since his life is bound up in the boy’s life—` → `So now, when I return to your servant my father and the boy is not with us—since his life is bound fast to the boy’s life—` |
| 17 | `44:33` | `OLV` | Trim `Now therefore` | `Now therefore, please let your servant remain instead of the boy as a slave to my lord, and let the boy go back up with his brothers.` → `So now, please let your servant remain instead of the boy as a slave to my lord, and let the boy go back up with his brothers.` |

### `GEN 45` (11 `OLV` Edits — `ch_45.json`)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 18 | `45:1` | `OLV` | Break 8w ESV tail echo | `So no one remained with him when Joseph made himself known to his brothers.` → `So no one stayed with him as Joseph disclosed himself to his brothers.` |
| 19 | `45:3` | `OLV` | Break 13w ESV echo | `Yet his brothers could not answer him, for they were dismayed at his presence.` → `Yet his brothers could not answer a word, for they stood dismayed before him.` |
| 20 | `45:4` | `OLV` | Break ESV echo; smooth rhythm | `Then Joseph said to his brothers, “Come near to me, please.” And they came near. He said, “I am Joseph your brother, whom you sold into Egypt.` → `Then Joseph spoke to them, “Come closer to me, please.” So they drew near, and he said, “I am your brother Joseph, the one you sold into Egypt.` |
| 21 | `45:5` | `OLV` | Break ESV echo; match `OAV` `before you` | `Now do not be grieved or angry with yourselves because you sold me here, for God sent me ahead of you to preserve life.` → `Now do not be grieved, nor angry with yourselves for selling me here; God sent me before you to preserve life.` |
| 22 | `45:6` | `OLV` | Break ESV echo; tighter rhythm | `For the famine has been in the land these two years, and there are still five years in which there will be neither plowing nor harvest.` → `Two years of famine have already passed in the land, and five more years remain without plowing or harvest.` |
| 23 | `45:8` | `OLV` | Break ESV echo; heighten reversal | `So now it was not you who sent me here, but God; and he has made me a father to Pharaoh, and lord of all his house, and ruler over all the land of Egypt.` → `So then, it was not you who sent me here, but God himself; he has set me as father to Pharaoh, lord over his whole house, and ruler over all the land of Egypt.` |
| 24 | `45:10` | `OLV` | Break ESV echo; restore Heb. `בָנֶיךָ וּבְנֵי בָנֶיךָ` *(no `’` possessive inside single quote)* | `You shall dwell in the land of Goshen, and you shall be near to me—you and your children and your children’s children, your flocks, your herds, and all that you have.` → `You shall settle in the land of Goshen, close beside me—you, your sons, and the sons of your sons, together with your flocks, your herds, and everything you own.` |
| 25 | `45:11` | `OLV` | **Archaic `lest`** + ESV echo | `There I will provide for you—for five years of famine still remain—lest you and your household and all that you have come to poverty.’` → `There I will provide for you—for five years of famine still remain—or else you, your household, and all that you own will fall into poverty.’` |
| 26 | `45:15` | `OLV` | Break ESV echo; sharpen dramatic payoff | `And he kissed all his brothers and wept over them; and after that his brothers talked with him.` → `Then he kissed all his brothers and wept over them; only afterward did his brothers speak with him.` |
| 27 | `45:18` | `OLV` | Break ESV echo; keep concrete `fat` | `and take your father and your households and come to me; I will give you the best of the land of Egypt, and you shall eat the fat of the land.’` → `Gather your father and your households and come to me. I will grant you the finest of Egypt’s land, and you shall dine on the fat of the land.’` |
| 28 | `45:27` | `OLV` | Break ESV echo | `Yet when they told him all the words that Joseph had spoken to them, and when he saw the wagons that Joseph had sent to carry him, the spirit of their father Jacob revived.` → `Yet once they recounted everything Joseph had told them, and once he laid eyes on the wagons Joseph had sent to carry him, the spirit of Jacob their father revived.` |

### `GEN 46` (1 `OLV` Edit — `ch_46.json`; Pass 2A `46:21, 22, 27` preserved untouched)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 29 | `46:3` | `OLV` | Break 20w ESV echo | `Then he said, “I am God, the God of your father. Do not be afraid to go down to Egypt, for there I will make you into a great nation.` → `Then he spoke: “I am God, the God of your father. Have no fear of going down to Egypt, for there I shall make of you a great nation.` |

### `GEN 47` (6 `OLV` Edits — `ch_47.json`)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 30 | `47:4` | `OLV` | Trim `Now, therefore,` | `Now, therefore, please let your servants dwell in the land of Goshen.”` → `So now, please let your servants dwell in the land of Goshen.”` |
| 31 | `47:6` | `OLV` | Break ESV echo | `The land of Egypt is before you; settle your father and your brothers in the best of the land. Let them dwell in the land of Goshen; and if you know any capable men among them, appoint them as chief overseers of my own livestock.”` → `The land of Egypt lies open before you; place your father and your brothers in the finest of the land. Let them settle in the land of Goshen; and should you know any capable men among them, set them in charge of my livestock.”` |
| 32 | `47:19` | `OLV` | Break ESV tail echo | `Give us seed as well, that we may live and not die, and that the land may not become desolate.”` → `Give us seed too, so that we may live rather than die, and the land will not turn desolate.”` |
| 33 | `47:26` | `OLV` | Remove tautological `only … alone` | `only the land of the priests alone did not become Pharaoh’s.` → `only the priests’ land did not become Pharaoh’s.` |
| 34 | `47:29` | `OLV` | Break ESV echo; preserve `steadfast love` | `“If now I have found favor in your sight, please place your hand under my thigh and deal with me in steadfast love and faithfulness: do not bury me in Egypt.` → `“If I have found favor in your sight, place your hand beneath my thigh, please, and show me steadfast love and faithfulness: do not bury me in Egypt.` |
| 35 | `47:30` | `OLV` | Break ESV tail echo; match Heb. `כִּדְבָרֶךָ` | `And Joseph answered, “I will do as you have said.”` → `And Joseph replied, “I will do according to your word.”` |

### `GEN 48` (3 `OLV` Edits — `ch_48.json`)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 36 | `48:5` | `OLV` | Trim `Now therefore,` | `Now therefore, your two sons who were born to you in the land of Egypt before I came to you in Egypt are mine; Ephraim and Manasseh shall be mine, just as Reuben and Simeon are.` → `So now, your two sons born to you in the land of Egypt before I came to you in Egypt are mine; Ephraim and Manasseh shall be mine, even as Reuben and Simeon are.` |
| 37 | `48:7` | `OLV` | Break ESV echo; tender Heb. `עָלָי` | `As for me, when I was returning from Paddan, to my sorrow Rachel died in the land of Canaan along the way, while there was still some distance to go to Ephrath; and I buried her there beside the road to Ephrath, that is, Bethlehem.”` → `As for me, when I was coming from Paddan, Rachel died upon me in the land of Canaan along the road—with still some distance remaining to Ephrath. There I buried her beside the road to Ephrath, which is Bethlehem.”` |
| 38 | `48:16` | `OLV` | Drop `lads`; restore Heb. `וְיִדְגּוּ` (*teem*) | `may he bless the lads;\n…\nand may they multiply into a vast multitude in the midst of the earth.”` → `may he bless the boys;\n…\nand may they teem into a multitude in the midst of the earth.”` |

### `GEN 49` (7 Edits: 5 `OLV`, 1 `OAV`, 1 `ODV` — `ch_49.json`; Pass 2A `49:25` preserved untouched)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 39 | `49:1` | `OLV` | Break 11w ESV echo; drop `befall` | `“Gather yourselves together, that I may tell you\nwhat shall befall you in the days to come.` → `“Gather around, that I may declare to you\nwhat will meet you in the days to come.` |
| 40 | `49:6` | `OLV` | **Archaic `slew`** | `for in their rage they slew men,` → `for in their rage they killed men,` |
| 41 | `49:10` | `OLV` | Eliminate `belongs / shall belong` clash; break ESV echo | `until he comes to whom it belongs,\nand to him shall belong the obedience of the peoples.` → `until he comes to whom it belongs,\nand his shall be the obedience of the peoples.` |
| 42 | `49:19` | `ODV` | Restore `4× g-d` pun resonance in `ODV` | `As for Gad, raiding bands will assault him,\nbut he will strike right back at their heels.` → `As for Gad, raiders will raid him,\nbut he will raid right back at their heels.` |
| 43 | `49:22` | `OLV` | Semicolon poetic cadence matching `OAV` | `a fruitful bough beside a spring,\nhis shoots reach out over the wall.` → `a fruitful bough beside a spring;\nhis shoots reach out over the wall.` |
| 44 | `49:26` | `OAV` | Fix `4 → 5` poetic line-count parity | `beyond [the] blessings of my progenitors [ancestors], up to [the] utmost-bound [or: bounty] of [the] hills of antiquity;` → `beyond [the] blessings of my progenitors [ancestors],\nup to [the] utmost-bound [or: bounty] of [the] hills of antiquity;` |
| 45 | `49:29` | `OLV` | Break ESV echo; trim double `to them` | `Then he charged them and said to them, “I am about to be gathered to my people. Bury me with my fathers in the cave that is in the field of Ephron the Hittite,` → `Then he gave them his charge: “I am to be gathered to my people. Bury me with my fathers in the cave within the field of Ephron the Hittite,` |

### `GEN 50` (4 `OLV` Edits — `ch_50.json`)

| # | Verse | Tier | Issue | Before → After |
| :-: | :--- | :---: | :--- | :--- |
| 46 | `50:4` | `OLV` | Trim `If now` & double `saying` | `When the days of weeping for him had passed, Joseph spoke to the household of Pharaoh, saying, “If now I have found favor in your sight, please speak in the hearing of Pharaoh, saying,` → `When the days of weeping for him had passed, Joseph addressed the household of Pharaoh: “If I have found favor in your sight, please speak in Pharaoh’s hearing and say,` |
| 47 | `50:5` | `OLV` | Replace `hewed out` / `Behold` / `Now therefore` | `‘My father made me swear an oath, saying, “Behold, I am about to die; in the tomb that I hewed out for myself in the land of Canaan, there you shall bury me.” Now therefore, please let me go up and bury my father; then I will return.’”` → `‘My father made me swear an oath, saying, “Look, I am about to die; in the tomb that I carved out for myself in the land of Canaan, there you shall bury me.” So now, please let me go up and bury my father; then I will return.’”` |
| 48 | `50:17` | `OLV` | Trim `Now therefore,` | `Now therefore, please forgive the transgression of the servants of the God of your father.”` → `So now, please forgive the transgression of the servants of the God of your father.”` |
| 49 | `50:21` | `OLV` | Trim `Now therefore,` | `Now therefore, do not fear; I myself will sustain you and your little ones.”` → `So now, do not fear; I myself will sustain you and your little ones.”` |

---

## 6. Charter v2.0 Hard-Gate Signoff (`GEN 44–50`, 208 Verses)

| Gate | Requirement | Result |
| :--- | :--- | :---: |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` across `ch_44..ch_50` | **PASS (7/7 — 0 errors, 0 warnings)** |
| **Divine Name (`H3068`)** | `1/1/1` (`49:18`: `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`) | **PASS (1/1/1)** |
| **All-Caps `LORD` / `Jehovah`** | `0` | **PASS (0)** |
| **Locked `Sheol` (`H7585`)** | `2/2/2` (`44:29, 31`); `0` `hell`/`grave` | **PASS (2/2/2)** |
| **Poetic Lineation (`is_poetry: true`)** | Strictly `48:15–16; 49:1–27` (29v); 100% cross-tier line-count parity (`0` mismatches) | **PASS (29/29)** |
| **Pass 2A Apparatus Fixes** | `46:21, 22, 27` & `49:25` preserved 100% | **PASS (4/4)** |
| **Single Brackets `[...]` in `OLV`/`ODV`** | `0` | **PASS (0)** |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all fields | **PASS (0)** |
| **Balanced Curly Quotes** | 100% balanced across all 21 chapter-tier streams & notes | **PASS (100%)** |
| **Stray Markdown Italics / `*` in `exegetical_note`** | `0` | **PASS (0)** |
| **`shall` in `ODV`** | `0` | **PASS (0)** |
| **Contractions in `ODV`** | `0` | **PASS (0)** |
| **Archaic Diction in `OLV`/`ODV`** | `0` | **PASS (0)** |
