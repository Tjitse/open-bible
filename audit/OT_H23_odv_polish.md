# OT Batch H23 — `ODV` (`dynamic`) Polish Audit: Nehemiah 1–13

- **Scope:** `json/ot/NEH/ch_01.json` through `ch_13.json` (`13` chapters, `405` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\NEH\ch_01.json`–`ch_13.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_13.json`:

| State | SHA-256 |
|---|---|
| **Before** | `de53a632bf5e5769d0e074f0ae3aadfcd22e84f1842e67413b580433737945f7` |
| **After** | `de53a632bf5e5769d0e074f0ae3aadfcd22e84f1842e67413b580433737945f7` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 11 | 371 | 342 | 297 | -19.9% | -13.2% | 2 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.19–1.95 | 0 / 0 |
| 2 | 20 | 701 | 688 | 540 | -23.0% | -21.5% | 0 → 0 | 0 → 0 | 6 → 0 | 0 | 0 | 1.00–1.92 | 0 / 0 |
| 3 | 38 | 1,000 | 1,054 | 859 | -14.1% | -18.5% | 0 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 1.00–2.10 | 0 / 0 |
| 4 | 17 | 481 | 483 | 356 | -26.0% | -26.3% | 2 → 0 | 0 → 0 | 3 → 0 | 0 | 0 | 1.05–1.81 | 0 / 0 |
| 5 | 19 | 627 | 640 | 459 | -26.8% | -28.3% | 2 → 0 | 3 → 0 | 5 → 0 | 0 | 0 | 1.00–1.82 | 0 / 0 |
| 6 | 19 | 562 | 587 | 437 | -22.2% | -25.6% | 1 → 0 | 5 → 0 | 4 → 0 | 0 | 0 | 1.10–1.75 | 0 / 0 |
| 7 | 72 | 1,045 | 950 | 819 | -21.6% | -13.8% | 35 → 0 | 7 → 0 | 0 → 0 | 0 | 0 | 0.89–1.88 | 0 / 0 |
| 8 | 18 | 620 | 636 | 499 | -19.5% | -21.5% | 1 → 0 | 2 → 0 | 4 → 0 | 0 | 0 | 1.15–2.33 | 0 / 0 |
| 9 | 37 | 1,170 | 1,216 | 954 | -18.5% | -21.5% | 7 → 0 | 10 → 0 | 6 → 0 | 0 | 0 | 1.08–2.07 | 0 / 0 |
| 10 | 40 | 647 | 644 | 507 | -21.6% | -21.3% | 1 → 0 | 4 → 0 | 9 → 0 | 0 | 0 | 1.00–2.11 | 0 / 0 |
| 11 | 36 | 694 | 699 | 560 | -19.3% | -19.9% | 6 → 0 | 5 → 0 | 3 → 0 | 0 | 0 | 1.00–2.11 | 0 / 0 |
| 12 | 47 | 899 | 920 | 710 | -21.0% | -22.8% | 20 → 0 | 3 → 0 | 7 → 0 | 0 | 0 | 1.00–2.00 | 0 / 0 |
| 13 | 31 | 957 | 976 | 727 | -24.0% | -25.5% | 1 → 0 | 3 → 0 | 6 → 0 | 0 | 0 | 0.88–2.28 | 0 / 0 |
| **TOT** | **405** | **9,774** | **9,835** | **7,724** | **-21.0%** | **-21.5%** | **78 → 0** | **44 → 0** | **57 → 0** | **0** | **0** | **0.88–2.33** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **NEH 1:5** (harmonized with `exegetical_note` & `9:32` hendiadys `his covenant of unfailing love`, `Yahweh` lock preserved):
  - **Before:** I prayed, “O Yahweh, God of heaven, the great and awesome God, who keeps covenant and unfailing love toward those who love him and carry out his commands,
  - **After:** I prayed, “Yahweh, God of heaven, great and awesome God, who keeps his covenant of unfailing love with those who love him and obey his commands,

- **NEH 2:17** (conversational rallying dialogue contractions, crisp split):
  - **Before:** Then I said to them, “You can see the crisis we are facing: Jerusalem lies devastated, and its gates are burned out. Come, let us rebuild Jerusalem’s wall, and we will no longer live in shame!”
  - **After:** Then I told them, “You see the trouble we’re in. Jerusalem lies in ruins, and its gates are burned. Come, let’s rebuild Jerusalem’s wall and end our disgrace!”

- **NEH 4:4** (sole `is_poetry: true` verse in `NEH`, exact 4 lines / 3 `\n` preserved, filler `vast` trimmed, uncontracted):
  - **Before:** Meanwhile, the people of Judah said,\n“The carriers’ strength is wearing down,\nand the rubble heaps are far too vast;\nwe cannot raise this wall.”
  - **After:** Meanwhile, Judah said,\n“The carriers’ strength is failing,\nand there is far too much rubble.\nWe cannot rebuild this wall.”

- **NEH 5:13** (prophetic sign-act — `Yahweh` lock preserved, `completely` trimmed, crisp rhythm):
  - **Before:** I also shook out the fold of my robe and declared, “In the same way, may God shake out of his home and property everyone who fails to keep this promise! May that person be shaken out and left completely empty!” The entire assembly responded, “Amen!” and praised Yahweh. And the people carried out their promise.
  - **After:** I shook out the fold of my robe and said, “May God shake out every man who fails to keep this promise from his house and earnings. May he be shaken out and emptied!” The whole assembly cried, “Amen!” and praised Yahweh. And the people kept their word.

- **NEH 6:10** (em-dash removed, crisp conversational dialogue contraction):
  - **Before:** One day I went to the house of Shemaiah son of Delaiah, the son of Mehetabel, who was confined at home. He said to me, “Let us meet together in the house of God, inside the sanctuary itself, and lock the temple doors, because men are coming to assassinate you—tonight they are coming to kill you!”
  - **After:** I visited Shemaiah son of Delaiah, son of Mehetabel, who was shut in at home. He said, “Let’s meet inside God’s house, within the temple, and lock the doors. Men are coming to kill you tonight!”

- **NEH 8:7** (em-dash pair removed, explicative `Levites` sense clarified per `exegetical_note`):
  - **Before:** The Levites—Jeshua, Bani, Sherebiah, Jamin, Akkub, Shabbethai, Hodiah, Maaseiah, Kelita, Azariah, Jozabad, Hanan, and Pelaiah—instructed the people in the law while the people remained standing in their places.
  - **After:** These Levites taught the law while the people stood in place: Jeshua, Bani, Sherebiah, Jamin, Akkub, Shabbethai, Hodiah, Maaseiah, Kelita, Azariah, Jozabad, Hanan, and Pelaiah.

- **NEH 10:30** (covenant pledge — dignified and uncontracted, `Yahweh our Lord` compound locked, long sentence split):
  - **Before:** all joined together with their noble leaders and bound themselves with a solemn oath and curse to walk in the law of God given through Moses the servant of God, and to carefully obey all the commands, regulations, and decrees of Yahweh our Lord.
  - **After:** They stood with their noble brothers and took a curse and an oath. They pledged to walk in God’s law given through Moses, God’s servant, and keep all the commands, rules, and decrees of Yahweh our Lord.

- **NEH 13:25** (semicolon removed, rapid judicial verbs preserved, prohibited oath formula uncontracted per `exegetical_note`):
  - **Before:** So I rebuked them and called curses down on them; I beat some of the men and pulled out their hair. Then I made them swear an oath in the name of God: “You must not give your daughters in marriage to their sons, nor take any of their daughters as wives for your sons or for yourselves.
  - **After:** I rebuked them and called curses on them. I struck some men and pulled out their hair. I made them swear by God: “You must not give your daughters to their sons, or take their daughters for your sons or yourselves.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("NEH", ch, src, tr)` (chs 1–13):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py NEH` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`13` chapters, `405` verses, `auditor_model: 13/13`, `H3068=17, H3069=0 | OAV YHWH=17, OLV Yahweh=17, ODV Yahweh=17`, `Poetry: 1/1`, `Sheol: 0/0`, `Skin-disease: 0/0`, `K/Q noted: 22/22 (23 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` deficits across all 405 verses).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For ` conjunction, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`. (Temporal preposition `For days` in `1:4` and `For another quarter` in `9:3` retained.)
- **Filler / bloat tokens (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `exceptionally`, `widely`, `truly`, `immense`):** `0`.
- **Contractions:** `30` occurrences across `21` verses (`2:2–3, 17–19`; `3:35`; `4:5–6, 8, 13`; `5:3–5, 8–9, 11`; `6:3, 8, 10–11`; `13:21`), ALL strictly inside conversational human dialogue (`dq_depth > 0`), **0** in narrative prose, **0** in `is_poetry: true` (`4:4`), **0** in prayers (`1:5–11`; `3:36–37`; `5:19`; `6:14`; `9:5–37`; `13:14, 22, 29, 31`), **0** in legal/covenant pledges/oaths (`5:12–13`; `7:3`; `8:6–15`; `10:1–40`; `13:25–27`), and **0** in genealogies/lists.
- **List Style Parity:** `NEH 7:8–59` census entries standardized to match sibling batch `EZR 2` (capitalized clause, comma, spelled-out numbers, trailing period, zero semicolons) while keeping every verse above the `0.85` ratio floor (`0.89` minimum in ch 7).
- **Poetry `\n` Parity (`4:4`):** **1/1 exact match** (`3` newlines / `4` lines).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.88–2.33`** (strictly inside bounds on all 405 verses).
- **Special locks preserved:** `1:11` (`this man`), `1:5` & `9:32` (`keeps his covenant of unfailing love`), `3:26` (bridges smoothly from v. 25), `4:8` (`brothers, your sons and daughters, your wives`), `8:7` (explicative Levites list), `8:9` (`governor`), `8:17` (`Joshua son of Nun`), `8:18` (`Ezra`), `9:9` (`Red Sea`), `9:15` (`sworn`), `9:27` (`whenever`), `10:30` (`Yahweh our Lord`), `10:34` (`purification offerings to make atonement`), `11:5` (`descendant of Shelah`), `12:17` (MT name-slot gap left blank without inventing a name), `12:24, 36` (`David the man of God`), `12:35` (Asaphite Zechariah after priestly trumpeters), `13:25` (`You must not`), `13:27` (`Must we hear of you`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| NEH 1:5 | keeps his covenant of unfailing love | שֹׁמֵר הַבְּרִית וָחֶסֶד | keeps covenant and steadfast love | Treated as a hendiadys matching `NEH 9:32` and the `1:5` exegetical note; literal coordination preserves both terms distinctly. |
| NEH 2:6 | queen consort | הַשֵּׁגַל | queen | Rare loanword (`שֵׁגָל`, H7694, cf. Ps 45:10; Dan 5:2–3) designating the principal royal wife or consort rather than queen mother. |
| NEH 3:5 | refused to put their shoulders to their supervisors’ work | לֹא־הֵבִיאוּ צַוָּרָם בַּעֲבֹדַת אֲדֹנֵיהֶם | refused to submit to the work of their Lord / lords | Literally “did not bring their neck into the service of their masters”; `אֲדֹנֵיהֶם` may refer to Nehemiah’s supervisors or, reverentially, to God himself. |
| NEH 3:7 | towns under the jurisdiction of the governor west of the Euphrates | לְכִסֵּא פַּחַת עֵבֶר הַנָּהָר | for the official residence of the governor of Beyond-the-River | `כִּסֵּא` (“throne/seat”) denotes either administrative jurisdiction over Gibeon/Mizpah or a Jerusalem residence maintained by the Trans-Euphrates satrap. |
| NEH 5:11 | the hundredth part of the silver | וּמְאַת הַכֶּסֶף | the interest / usury on the silver | Likely 1% monthly interest (12% annually) demanded on collateralized loans; some read `מְאַת` as a textual variant for `מַשָּׁא` (“claim/debt”). |
| NEH 8:8 | giving the sense so the people understood what was read | מְפֹרָשׁ וְשׂוֹם שֶׂכֶל וַיָּבִינוּ בַּמִּקְרָא | translating paragraph by paragraph and explaining it | `מְפֹרָשׁ` (cf. Ezra 4:18) can mean either “clearly/distinctly” or “translated [into Aramaic]” for a post-exilic audience. |
| NEH 12:17 | Of Abijah, Zichri. Of Miniamin. Of Moadiah, Piltai. | לַאֲבִיָּה זִכְרִי לְמִנְיָמִין לְמוֹעַדְיָה פִּלְטָי | Of Abijah, Zichri; of Miniamin, [name lost]; of Moadiah, Piltai. | Preserves the Masoretic Text’s early scribal omission without inventing a name; verse is blank in Codex Vaticanus (Swete LXX 22:17). |
| NEH 13:27 | Must we hear of you doing this great evil | וְלָכֶם הֲנִשְׁמַע לַעֲשֹׂת אֵת כָּל־הָרָעָה הַגְּדוֹלָה הַזֹּאת | Shall we then listen to you and do all this great evil | MT points `הֲנִשְׁמַע` as Niphal 3ms perfect (“is it to be heard?”), while Swete LXX (`καὶ ὑμῶν μὴ ἀκουσόμεθα`) parses Qal 1cp imperfect (“shall we listen?”). |

---

## Note-vs.-ODV Flags

1. **Harmonized (resolved inside `dynamic`):** **`NEH 1:5`** previously read `keeps covenant and unfailing love`, whereas its `exegetical_note` described it as `rendered ‘his covenant of unfailing love’ dynamically as a hendiadys`. `ODV` is now updated to **`keeps his covenant of unfailing love`**, matching both the note and `NEH 9:32`.
2. **All other 19 `ODV`/`dynamic`-referencing notes (`3:7`, `3:26`, `4:11`, `5:13`, `8:7`, `8:9`, `8:12`, `8:17`, `8:18`, `9:9`, `9:15`, `9:22`, `9:27`, `10:30`, `11:5`, `12:17`, `12:35`, `13:25`, `13:27`):** Fully consistent with the polished `ODV` text. Zero remaining mismatches.
