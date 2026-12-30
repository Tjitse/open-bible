# OT Batch H04 — ODV Polish Audit Report (Judges 11–21)

- **Scope:** `json/ot/JDG/ch_11.json` – `ch_21.json` (11 chapters, 298 verses, 4 poetic verses)
- **Field Modified:** Top-level `dynamic` (`ODV`) ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\JDG\ch_11.json` – `ch_21.json`
- **Verifier:** `export_bible.audit_ot_chapter("JDG", ch, src, tr)`

---

## Section 1: Before/After Non-`dynamic` SHA-256

Computed across all 11 chapter JSON files over every field **except** `verses[*].dynamic` (`json.dumps(..., ensure_ascii=False, sort_keys=True)` encoded UTF-8):

| Check | SHA-256 |
| :--- | :--- |
| **Before** | `69de2aba9677575f47a045b119857d61bc29886a0bc70c37e000f2850fee9c2a` |
| **After** | `69de2aba9677575f47a045b119857d61bc29886a0bc70c37e000f2850fee9c2a` |
| **Match** | **TRUE (100% identical — zero non-`dynamic` bytes altered)** |

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta | `;` | `—` | `>=32w` | Ratio Min–Max | Poetry `\n` | `Yahweh` | Errs | Warns |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 11 | 40 | 1,141 | 1,123 | 1,039 | -84 | 0 | 0 | 0 | 1.00–2.27 | 0 | 14/14 | 0 | 0 |
| 12 | 15 | 361 | 389 | 347 | -42 | 0 | 0 | 0 | 0.91–2.00 | 0 | 1/1 | 0 | 0 |
| 13 | 25 | 690 | 724 | 645 | -79 | 0 | 0 | 0 | 1.33–2.00 | 0 | 18/18 | 0 | 0 |
| 14 | 20 | 681 | 670 | 566 | -104 | 0 | 0 | 0 | 1.35–2.29 | 2 (exact) | 3/3 | 0 | 0 |
| 15 | 20 | 560 | 620 | 509 | -111 | 0 | 0 | 0 | 1.29–2.50 | 1 (exact) | 2/2 | 0 | 0 |
| 16 | 31 | 965 | 1,094 | 887 | -207 | 0 | 0 | 0 | 1.18–2.50 | 1 (exact) | 3/3 | 0 | 0 |
| 17 | 13 | 391 | 375 | 320 | -55 | 0 | 0 | 0 | 1.33–2.25 | 0 | 3/3 | 0 | 0 |
| 18 | 31 | 992 | 944 | 759 | -185 | 0 | 0 | 0 | 1.06–2.00 | 0 | 1/1 | 0 | 0 |
| 19 | 30 | 1,033 | 978 | 753 | -225 | 0 | 0 | 0 | 1.07–2.50 | 0 | 1/1 | 0 | 0 |
| 20 | 48 | 1,376 | 1,253 | 1,028 | -225 | 0 | 0 | 0 | 0.88–2.00 | 0 | 10/10 | 0 | 0 |
| 21 | 25 | 697 | 679 | 581 | -98 | 0 | 0 | 0 | 1.07–2.75 | 0 | 7/7 | 0 | 0 |
| **Total** | **298** | **8,887** | **8,849** | **7,434** | **-1,415 (-16.0%)** | **0** | **0** | **0** | **0.88–2.75** | **4 (exact)** | **63/63** | **0** | **0** |

*Baseline totals prior to polish:* `;` = 15 → **0**, `—` = 43 → **0**, `>=32w` = 36 → **0**. Every single chapter is now strictly tighter and crisper than `OLV` while preserving full narrative/theological fidelity and remaining comfortably inside `[0.85, 4.20]`.

---

## Section 3: Notable Before / After Samples

1. **Judges 11:2 (Jephthah’s expulsion — natural dialogue contraction & split sentence)**
   - **Before:** Gilead’s wife also bore him sons, and when they grew up, they drove Jephthah away, telling him, “You will not receive any inheritance in our father’s estate, because you are the son of another woman.”
   - **After:** Gilead’s wife also bore him sons. When they grew up, they drove Jephthah away and told him, “You won’t receive any inheritance in our father’s estate, because you’re the son of another woman.”

2. **Judges 13:5 (Angel of Yahweh oracle — uncontracted, tightened, `;` removed)**
   - **Before:** For you are going to become pregnant and give birth to a son. No razor may ever touch his head, because the boy is to be a Nazirite set apart to God from the womb; and he himself will begin to rescue Israel from the grip of the Philistines.”
   - **After:** You are going to conceive and give birth to a son. No razor may touch his head, because the boy is to be a Nazirite to God from the womb. He himself will begin to rescue Israel from the Philistines.”

3. **Judges 14:18 (Samson’s riddle retort — exact 5-`\n` poetry parity preserved)**
   - **Before:** On the seventh day, right before sundown, the men of the city gave him their answer:\n“What tastes sweeter than honey,\nand what stands fiercer than a lion?”\nSamson fired back at them:\n“If you had not plowed with my own young cow,\nyou would never have solved my riddle.”
   - **After:** On the seventh day, right before sundown, the men of the city answered him:\n“What tastes sweeter than honey,\nand what stands fiercer than a lion?”\nSamson fired back:\n“If you hadn’t plowed with my heifer,\nyou’d never have solved my riddle.”

4. **Judges 16:28 (Samson’s dying prayer — locked `Sovereign Yahweh` preserved, uncontracted)**
   - **Before:** Then Samson cried out to Yahweh: “Sovereign Yahweh, please remember me! Please give me strength just one more time, O God, so that with one final stroke I can take vengeance on the Philistines for my two eyes!”
   - **After:** Then Samson cried out to Yahweh: “Sovereign Yahweh, please remember me! Give me strength just this once, O God, for one stroke of vengeance on the Philistines for my two eyes!”

5. **Judges 17:6 & 21:25 (Judges epilogue refrain — aligned, `;` removed)**
   - **Before:** In those days Israel had no king; each person did what looked right in their own eyes.
   - **After:** In those days there was no king in Israel. Everyone did what was right in their own eyes.

6. **Judges 19:22 (Gibeah mob — vivid, unsoftened, note-aligned)**
   - **Before:** While they were relaxing and enjoying themselves, some wicked scoundrels from the city surrounded the house and began pounding violently on the door. They shouted to the old man who owned the house, “Bring out the man who came into your house so we can have sex with him!”
   - **After:** While they were relaxing, wicked scoundrels from the city surrounded the house and pounded violently on the door. They shouted to the old host, “Bring out the man who came in so we can have sex with him!”

7. **Judges 20:10 (Coalition supply levy — crisp, `—` removed, `Gibeah` preserved)**
   - **Before:** We will select ten men out of every hundred from all the tribes of Israel—a hundred out of every thousand, and a thousand out of every ten thousand—to supply food for the army, so that when the troops reach Gibeah of Benjamin, they can repay them in full for the disgraceful outrage they committed in Israel.”
   - **After:** We’ll pick ten of every hundred from all the tribes, a hundred of every thousand, and a thousand of every ten thousand to supply the army. At Gibeah of Benjamin, they’ll repay their disgraceful outrage.”

8. **Judges 21:5 (Second Mizpah oath — both `Yahweh` tokens and locked penalty clause preserved)**
   - **Before:** Then the Israelites asked, “Which of all the tribes of Israel failed to come up to the assembly before Yahweh?” For they had taken a solemn oath regarding anyone who failed to appear before Yahweh at Mizpah: “That person must surely be put to death.”
   - **After:** Then the Israelites asked, “Which of all the tribes of Israel failed to join the assembly before Yahweh?” For they had sworn a solemn oath concerning anyone who failed to come up to Yahweh at Mizpah: “That person must surely be put to death.”

---

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JDG", ch, src, tr)`:** `errs=[]`, `warns=[]` on all 11 chapters (`ch_11`–`ch_21`).
- **Non-`dynamic` SHA-256:** `69de2aba9677575f47a045b119857d61bc29886a0bc70c37e000f2850fee9c2a` (before = after).
- **Divine Name Lock (`H3068`/`H3069` → `Yahweh`):** 63/63 exact token parity; `0` occurrences of all-caps `LORD`.
- **Compound Title Lock (`H136 + H3069`):** `Sovereign Yahweh` preserved at `JDG 16:28`.
- **OT Ratio Band `[0.85, 4.20]`:** Global min `0.88` (`JDG 20`), global max `2.75` (`JDG 21`).
- **Punctuation & Hygiene:** `;` = `0`, `—` = `0`, sentences `>=32w` = `0`, straight ASCII quotes (`'`/`"`) = `0`, single brackets (`[...]`) = `0`, markdown italics (`*`/`_`) = `0`, NFC issues = `0`, double curly quote balance mismatches = `0`.
- **Poetry `\n` Parity:** 4/4 exact (`JDG 14:14` = 3, `14:18` = 5, `15:16` = 2, `16:24` = 3).
- **File Formatting:** UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing `\n` verified on all 11 files.
- **Historical Glossary Locks:** `rulers of the Philistines` (`H5633`, 7× in ch. 16), `Nazirite` (`H5139`), `completely destroy` (`H2763`, `JDG 21:11`), `wicked scoundrels` (`H1100`, `19:22`, `20:13`), `judged` (`H8199`), `ephod` (`H646`), `household idols` (`H8655`), `cast lots` (`H1486`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| JDG 11:31 | I will offer that one up as a burnt offering. | וְהַעֲלִיתִהוּ עוֹלָה | or I will offer it up as a burnt offering | Syntax permits inclusive `and` (implying human sacrifice) or disjunctive `or` (for a fitting animal). ODV retains the traditional, unsoftened `and`. |
| JDG 11:40 | to commemorate and lament | לְתַנּוֹת | to recount (the story of) | Rare root תָּנָה (elsewhere only Judg 5:11 `recount`); LXX θρηνεῖν reads `lament`. ODV intentionally holds both senses together as noted in the apparatus. |
| JDG 15:4 | three hundred foxes | שְׁלֹשׁ מֵאוֹת שׁוּעָלִים | three hundred jackals | שׁוּעָל covers both solitary red foxes and pack-roaming golden jackals (*Canis aureus*), which are more easily caught in numbers. |
| JDG 16:28 | one stroke of vengeance on the Philistines for my two eyes | נְקַם־אַחַת מִשְּׁתֵי עֵינַי | vengeance for even one of my two eyes | Ambiguous syntax: either a single decisive act of vengeance for both eyes (LXX) or grim irony implying the collapse barely pays for one eye. |
| JDG 19:2 | was unfaithful to him | וַתִּזְנֶה עָלָיו | grew angry with him (LXX B/A) | MT reads זָנָה (`commit fornication/be unfaithful`); Codex Vaticanus/Alexandrinus read ὠργίσθη (`became angry`), softening the breach. |
| JDG 20:10 | Gibeah of Benjamin | לְגֶבַע בִּנְיָמִן | Geba of Benjamin | MT spells masculine `Geba` (also v. 33) where context points to feminine `Gibeah`. ODV harmonizes with LXX to `Gibeah` for reader clarity. |
| JDG 20:33 | open clearings near Gibeah | מִמַּעֲרֵה־גָבַע | west of Gibeah | Hapax מַעֲרֶה (`bare/open ground`); LXX and Syriac reflect מַעֲרַב (`west of`). |

---

## Note-vs.-ODV Flags

None. All 17 `exegetical_note` entries referencing `ODV` / `Open Dynamic` (`11:40`, `13:5`, `13:19`, `15:5`, `15:6`, `15:17`, `16:5`, `16:28`, `18:18`, `19:12`, `19:18`, `19:22`, `20:10`, `20:23`, `21:5`, `21:11`, `21:19`) were verified directly against the final polished `ODV` text and remain fully aligned.
