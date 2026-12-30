# OT Batch H10 ODV Polish Audit — 2 Samuel 13–24

- **Scope:** `json/ot/2SA/ch_13.json` – `ch_24.json` (12 chapters, 400 verses, `dynamic` field ONLY)
- **Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2SA\ch_13.json` – `ch_24.json`
- **Total verses updated:** `385 / 400`

---

## 1. Before / After Non-`dynamic` SHA-256 Verification

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were stripped of `dynamic` and hashed with SHA-256 (`json.dumps(..., ensure_ascii=False, sort_keys=True)`).

| Scope | SHA-256 | Match |
|---|---|---|
| **Batch Before (2SA 13–24)** | `a3d32135f6df88db35bd556f608052afff8a2b6269026e75f20f2732ce469c6a` | — |
| **Batch After (2SA 13–24)** | `a3d32135f6df88db35bd556f608052afff8a2b6269026e75f20f2732ce469c6a` | **IDENTICAL (`True`)** |

Per-chapter non-`dynamic` SHA-256 prefixes (unchanged before and after):
`ch_13`: `d6f2420e9886` · `ch_14`: `d286e337d304` · `ch_15`: `cbf112a770aa` · `ch_16`: `73c3a6f2ab81` · `ch_17`: `2f9e3e9aac8a` · `ch_18`: `e32a5eef1713` · `ch_19`: `75e7b04a0408` · `ch_20`: `78b27cc62e6b` · `ch_21`: `0e3e7a83a8af` · `ch_22`: `6d7d854f70c4` · `ch_23`: `cab73c5d1a96` · `ch_24`: `48a3eb3cb7f9`.

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Verses | Updated | OLV Words | ODV Before | ODV After | Delta (vs. Pre) | Delta (vs. OLV) | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | Audit E/W |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 13 | 39 | 39 | 1,109 | 1,095 | 927 | −168 | −182 | 0 | 0 | 0 | 0 | 0 | 0.85–2.00 | 0 / 0 |
| 14 | 33 | 33 | 1,085 | 1,068 | 858 | −210 | −227 | 0 | 0 | 0 | 0 | 0 | 1.06–1.94 | 0 / 0 |
| 15 | 37 | 37 | 1,039 | 1,051 | 831 | −220 | −208 | 0 | 0 | 0 | 0 | 0 | 1.00–2.00 | 0 / 0 |
| 16 | 23 | 23 | 672 | 686 | 548 | −138 | −124 | 0 | 0 | 0 | 0 | 0 | 1.15–1.86 | 0 / 0 |
| 17 | 29 | 27 | 870 | 851 | 663 | −188 | −207 | 0 | 0 | 0 | 0 | 0 | 0.86–1.67 | 0 / 0 |
| 18 | 32 | 32 | 973 | 1,035 | 775 | −260 | −198 | 0 | 0 | 0 | 0 | 0 | 0.91–2.14 | 0 / 0 |
| 19 | 44 | 44 | 1,402 | 1,444 | 1,082 | −362 | −320 | 0 | 0 | 0 | 0 | 0 | 0.97–2.17 | 0 / 0 |
| 20 | 26 | 26 | 781 | 815 | 590 | −225 | −191 | 0 | 0 | 0 | 0 | 0 | 1.00–1.93 | 0 / 0 |
| 21 | 22 | 22 | 735 | 722 | 547 | −175 | −188 | 0 | 0 | 0 | 0 | 0 | 1.05–1.80 | 0 / 0 |
| 22 | 51 | 51 | 886 | 914 | 796 | −118 | −90 | 0 | 0 | 0 | 0 | 0 | 1.19–3.43 | 0 / 0 |
| 23 | 39 | 26 | 806 | 820 | 689 | −131 | −117 | 0 | 0 | 0 | 0 | 0 | 1.11–2.18 | 0 / 0 |
| 24 | 25 | 25 | 814 | 802 | 603 | −199 | −211 | 0 | 0 | 0 | 0 | 0 | 0.89–1.80 | 0 / 0 |
| **Total** | **400** | **385** | **11,172** | **11,303** | **8,909** | **−2,394 (−21.2%)** | **−2,263 (−20.3%)** | **0** | **0** | **0** | **0** | **0** | **0.85–3.43** | **0 / 0** |

*Baseline totals prior to polish:* `; = 44`, `— = 46`, `>=32w = 33`, `ODV − OLV = +131 (+1.2%)`, ratio `1.00–3.57`. All structural punctuation and long sentences were driven to `0`, and `ODV` is now `2,263` words tighter than `OLV` while staying strictly within the `[0.85, 4.20]` ratio band.

---

## 3. Notable Before / After Samples

- **2SA 13:15** *(em-dash split into crisp narrative beats)*
  - Before: `Immediately afterward, Amnon was filled with intense hatred toward her—in fact, his hatred for her was even stronger than his earlier love had been. Amnon snapped at her, “Get up and get out!”`
  - After: `Then Amnon hated her fiercely. In fact, his hatred for her surpassed the love he had felt for her. He snapped at her, “Get up and get out!”`
- **2SA 14:19** *(long sentence & em-dash trimmed cleanly)*
  - Before: `The king asked, “Is Joab behind all of this?” The woman replied, “As surely as you live, my lord the king, no one can evade anything my lord the king says—not to the right or to the left. Yes, your servant Joab directed me, and he put every one of these words into your servant’s mouth.`
  - After: `The king asked, “Is Joab behind all this?” She answered, “As you live, my lord the king, no one can turn right or left from anything my lord the king has said. Yes, your servant Joab ordered me. He put all these words in my mouth.`
- **2SA 17:14** *(both `Yahweh` tokens & theological hinge preserved)*
  - Before: `Absalom and all the men of Israel agreed, “The advice of Hushai the Arkite is better than Ahithophel’s.” For Yahweh had determined to thwart Ahithophel’s sound counsel so that Yahweh could bring ruin upon Absalom.`
  - After: `Absalom and all the men of Israel said, “Hushai the Arkite’s advice is better than Ahithophel’s.” For Yahweh had determined to thwart Ahithophel’s good counsel, so Yahweh could bring ruin on Absalom.`
- **2SA 19:1** *(tightened grief lament with natural dialogue contraction)*
  - Before: `The king was shattered with grief. He climbed up to the room above the gate and wept, crying out as he walked, “Oh, my son Absalom! My son, my son Absalom! If only I had died in your place! Oh, Absalom, my son, my son!”`
  - After: `The king was crushed with grief. He climbed to the room above the gate and wept, crying as he walked, “My son Absalom! My son, my son Absalom! If only I’d died instead of you, Absalom, my son, my son!”`
- **2SA 20:19** *(wise woman of Abel; `mother in Israel`, `inheritance of Yahweh` preserved)*
  - Before: `We are among the peaceful and faithful people in Israel, yet you are trying to destroy a city that is a mother in Israel! Why would you swallow up the inheritance of Yahweh?”`
  - After: `We’re among the peaceable and faithful in Israel, yet you want to destroy a city that’s a mother in Israel! Why swallow up the inheritance of Yahweh?”`
- **2SA 22:5** *(David’s Song — exact `\n` parity, semicolon removed, MT `breakers/waves` distinguished from `PSA 18:5` `ropes/cords`, `torrents of destruction` retained)*
  - Before:
    `The crashing waves of death engulfed me;`
    `raging torrents of destruction filled me with terror.`
  - After:
    `The crashing waves of death closed around me.`
    `Torrents of destruction struck me with dread.`
- **2SA 23:5** *(David’s Last Words — exact 4-line parity, dignified & uncontracted)*
  - Before:
    `Does my dynasty not stand just like this before God?`
    `For he has established an everlasting covenant for me,`
    `arranged in every detail and securely guarded.`
    `Will he not bring to full bloom all my deliverance and every desire?`
  - After:
    `Does my house not stand this way with God?`
    `He has made an everlasting covenant with me,`
    `ordered in full and securely kept.`
    `Will he not make all my deliverance and every desire flourish?`
- **2SA 24:1** *(exact MT divine agency retained; no Chronicles harmonization)*
  - Before: `Once again the anger of Yahweh burned against Israel, and he moved David against them, saying, “Go and take a census of Israel and Judah.”`
  - After: `Once again Yahweh’s anger burned against Israel, and he moved David against them, saying, “Go, count Israel and Judah.”`
- **2SA 24:24** *(costly worship formula; uncontracted royal declaration)*
  - Before: `But the king answered Araunah, “No, I insist on buying it from you at full price. I will not present burnt offerings to Yahweh my God at no cost to myself.” So David purchased the threshing floor and the oxen for fifty shekels of silver.`
  - After: `The king told Araunah, “No, I insist on buying it at full price. I will not offer Yahweh my God burnt offerings that cost me nothing.” So David bought the threshing floor and oxen for fifty shekels of silver.`

---

## 4. Verifier & Gate Results

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("2SA", ch, src, tr)` (ch. 13–24) | **PASS** — `errs=[]`, `warns=[]` on all 12 chapters |
| `verify_historical.py 2SA` (whole-book check, 24 ch / 695 v) | **PASS** — `PERFECT (0 errors, 0 warnings)`, `ODV Yahweh=153 / H3068+H3069=153`, `Poetry: 68/68`, `Sheol: 1/1`, `Skin-disease: 1/1`, `K/Q noted: 78/78 (89 pairs)` |
| Per-verse `Yahweh >= count(H3068 + H3069)` (ch. 13–24) | **PASS** — `72 / 72` tokens matched per verse (`0` shortfalls) |
| Archaic `\bshall\b` in `ODV` | **PASS** — `0` |
| Contractions in narrative prose or `is_poetry: true` | **PASS** — `0` (natural `’` contractions strictly inside `“ ... ”` human dialogue; prayers, oaths, and covenant formulas uncontracted) |
| Poetry `\n` parity (`2SA 22:2–51`, `2SA 23:1–7`) | **PASS** — `100%` exact line count parity matching `literary` |
| Cross-alignment check: `2SA 22:1–51` vs `PSA 18` | **PASS** — shared diction harmonized while preserving genuine MT divergences (`22:5` waves vs. cords, `22:8` heavens vs. mountains, `22:11` appeared vs. soared, `22:16` 3rd-person Yahweh vs. 2nd-person, `22:29` lamp/illuminates, `22:43` crushed and trampled, `22:49` man of violence, `22:51` tower of deliverance) |
| Curly quotes (`“ ”` outer, `‘ ’` nested) / ASCII quotes / single brackets / markdown italics / NFC | **PASS** — `100%` balanced, `0` ASCII quotes, `0` single brackets, `0` markdown italics, `100%` Unicode NFC clean |
| Sentence length `>=32w` (strict & quote-aware) | **PASS** — `0` |
| Semicolons `;` / Em-dashes `—` | **PASS** — `0` / `0` |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2SA 15:7 | `At the end of forty years` | מִקֵּץ אַרְבָּעִים שָׁנָה | `At the end of four years` | MT reads forty years; LXX(L)/Syriac/Josephus read four years, fitting Absalom’s revolt timeline. |
| 2SA 16:12 | `see my distress` | יִרְאֶה יְהוָה בְּעֵינִי | `look on my guilt` / `look on my tearful eye` | Ketiv `בעוני` (`my iniquity` or defective `my affliction`); Qere `בְּעֵינִי` (`my eye`). |
| 2SA 20:18 | `Just ask at Abel` | שָׁאֹל יְשָׁאֲלוּ בְּאָבֵל | `Ask in Abel and in Dan` | LXX expands the proverb with `and in Dan`, referencing two northern centers of counsel. |
| 2SA 21:19 | `Elhanan son of Jaare-oregim of Bethlehem killed Goliath the Gittite` | וַיַּךְ אֶלְחָנָן בֶּן־יַעְרֵי אֹרְגִים בֵּית הַלַּחְמִי אֵת גָּלְיָת הַגִּתִּי | `killed the brother of Goliath the Gittite` | Follows MT faithfully; parallel 1 Chr 20:5 specifies `Lahmi, the brother of Goliath`. |
| 2SA 22:5 | `The crashing waves of death closed around me.` | כִּי אֲפָפֻנִי מִשְׁבְּרֵי־מָוֶת | `The breakers of death encompassed me` | Distinct from `PSA 18:5` (`חֶבְלֵי־מָוֶת`, `cords of death`). |
| 2SA 23:5 | `Does my house not stand this way with God?` | כִּי־לֹא־כֵן בֵּיתִי עִם־אֵל | `Indeed, is not my house right with God?` | Rhetorical question reflecting David’s confidence in the enduring covenant. |
| 2SA 24:23 | `All this, Your Majesty, Araunah gives to the king.` | הַכֹּל נָתַן אֲרַוְנָה הַמֶּלֶךְ לַמֶּלֶךְ | `Araunah the king gives all this to the king.` | Treats first `הַמֶּלֶךְ` as vocative; alternative takes it as appositional title for Jebusite ruler. |

---

## Note-vs.-ODV Flags

- **2SA 16:7** — The `exegetical_note` states `OLV/ODV ‘worthless man’`, whereas both `OLV` and `ODV` (pre- and post-polish) render `worthless scoundrel` for אִישׁ הַבְּלִיָּעַל (H1100). Pre-existing mismatch; `exegetical_note` left untouched per preservation lock.
