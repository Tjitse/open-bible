# OT Batch M01 — `ODV` (`dynamic`) Polish Audit: Isaiah 1–16

- **Scope:** `json/ot/ISA/ch_01.json` through `ch_16.json` (`16` chapters, `329` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\ISA\ch_01.json`–`ch_16.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_16.json`:

| State | SHA-256 |
|---|---|
| **Before** | `ada3378d6d308d092b0625038c76a4188bad9ce39bd5273bd32ff0db831e71b8` |
| **After** | `ada3378d6d308d092b0625038c76a4188bad9ce39bd5273bd32ff0db831e71b8` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 31 | 720 | 808 | 665 | -7.6% | -17.7% | 14 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 1.40–2.56 | 0 / 0 |
| 2 | 22 | 493 | 536 | 445 | -9.7% | -17.0% | 9 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 3 | 26 | 518 | 567 | 434 | -16.2% | -23.5% | 9 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 1.29–2.33 | 0 / 0 |
| 4 | 6 | 173 | 186 | 156 | -9.8% | -16.1% | 2 → 0 | 3 → 0 | 2 → 0 | 0 | 0 | 1.57–2.15 | 0 / 0 |
| 5 | 30 | 812 | 893 | 672 | -17.2% | -24.7% | 15 → 0 | 2 → 0 | 7 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 6 | 13 | 336 | 354 | 280 | -16.7% | -20.9% | 3 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.12–1.93 | 0 / 0 |
| 7 | 25 | 634 | 652 | 493 | -22.2% | -24.4% | 4 → 0 | 11 → 0 | 4 → 0 | 0 | 0 | 1.00–2.15 | 0 / 0 |
| 8 | 23 | 553 | 587 | 447 | -19.2% | -23.9% | 9 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.00–2.38 | 0 / 0 |
| 9 | 20 | 511 | 540 | 407 | -20.4% | -24.6% | 12 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.10–2.50 | 0 / 0 |
| 10 | 34 | 842 | 909 | 687 | -18.4% | -24.4% | 12 → 0 | 3 → 0 | 6 → 0 | 0 | 0 | 1.00–2.43 | 0 / 0 |
| 11 | 16 | 474 | 486 | 374 | -21.1% | -23.0% | 8 → 0 | 0 → 0 | 5 → 0 | 0 | 0 | 1.12–2.14 | 0 / 0 |
| 12 | 6 | 129 | 134 | 112 | -13.2% | -16.4% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.64–2.20 | 0 / 0 |
| 13 | 22 | 509 | 565 | 420 | -17.5% | -25.7% | 8 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.11–2.33 | 0 / 0 |
| 14 | 32 | 776 | 878 | 618 | -20.4% | -29.6% | 9 → 0 | 3 → 0 | 7 → 0 | 0 | 0 | 1.08–2.18 | 0 / 0 |
| 15 | 9 | 221 | 264 | 175 | -20.8% | -33.7% | 5 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.07–1.73 | 0 / 0 |
| 16 | 14 | 353 | 409 | 294 | -16.7% | -28.1% | 10 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 1.25–1.85 | 0 / 0 |
| **TOT** | **329** | **8,054** | **8,768** | **6,679** | **-17.1%** | **-23.8%** | **133 → 0** | **48 → 0** | **52 → 0** | **0** | **0** | **1.00–2.56** | **0 / 0** |

*Note: MT chapter 9 numbering is used in the JSON files (`8:23` = EV `9:1`, `9:5–6` = EV `9:6–7`, `9:7–20` = EV `9:8–21`).*

---

## 3. Notable Before / After Samples

- **ISA 1:23** (bloat trimmed, `every single one` removed, crisp poetic cadence; 5 `\n` preserved):
  - **Before:** “Your officials are nothing but rebels,\npartners with thieves;\nevery single one of them craves bribes\nand chases after kickbacks.\nThey refuse to defend the orphan,\nand the widow’s plea never gets a hearing before them.”
  - **After:** “Your officials are rebels,\npartners with thieves.\nEveryone loves bribes\nand chases kickbacks.\nThey never defend the orphan,\nand the widow’s plea never reaches them.”

- **ISA 2:22** (filler trimmed, semicolon cleared; 2 `\n` preserved):
  - **Before:** “Stop relying on fragile human beings,\nwhose life is nothing more than a breath in their nostrils;\nwhat real worth do they have?”
  - **After:** “Stop trusting in mortals,\nwho have only a breath in their nostrils.\nWhat worth do they have?”

- **ISA 3:15** (trimmed inline padding `into the dust`, preserved Qere & locked `Sovereign Yahweh of armies`):
  - **Before:** “What right do you have to crush my people\nand grind the faces of the poor into the dust?”\ndeclares Sovereign Yahweh of armies.”
  - **After:** “What right do you have to crush my people\nand grind the faces of the poor?”\ndeclares Sovereign Yahweh of armies.”

- **ISA 6:5** (37w prophetic cry split into crisp, solemn sentences; preserved `man of unclean lips` & `Yahweh of armies`):
  - **Before:** “Then I cried out, “Woe to me! I am ruined! For I am a man with unclean lips, and I live among a people with unclean lips, yet my own eyes have seen the King, Yahweh of armies!””
  - **After:** “I cried, “Woe to me! I am ruined! I am a man of unclean lips living among a people of unclean lips. My eyes have seen the King, Yahweh of armies!””

- **ISA 7:14** (**CRITICAL MESSIANIC ANCHOR** — **`the virgin`** preserved verbatim, stiff `Therefore` smoothed; 3 `\n` preserved):
  - **Before:** “Therefore the Lord himself will give you a sign:\nLook, the virgin is pregnant\nand will give birth to a son,\nand she will name him Immanuel.”
  - **After:** “So the Lord himself will give you a sign:\nLook, the virgin is pregnant\nand will bear a son.\nShe will name him Immanuel.”

- **ISA 9:5 [EV 9:6]** (**CRITICAL MESSIANIC ANCHOR** — royal titles preserved verbatim, stiff `For ` smoothed; 5 `\n` preserved):
  - **Before:** “For a child is born to us,\na son is given to us,\nand sovereign rule will rest upon his shoulders;\nand he will be given the royal name:\nWonderful Counselor, Mighty God,\nEverlasting Father, Prince of Peace.”
  - **After:** “A child is born to us,\na son is given to us.\nDominion will rest on his shoulder.\nHis name will be called:\nWonderful Counselor, Mighty God,\nEverlasting Father, Prince of Peace.”

- **ISA 9:6 [EV 9:7]** (**CRITICAL MESSIANIC ANCHOR** — David’s throne & eternal kingdom preserved cleanly; 6 `\n` preserved):
  - **Before:** “His dominion will expand without limit,\nand his peace will know no end.\nHe will reign on David’s throne and over his kingdom,\nestablishing and sustaining it\nwith justice and righteousness\nfrom that time on and forevermore.\nThe passionate zeal of Yahweh of armies will accomplish this.”
  - **After:** “His dominion and peace will expand\nwithout end.\nHe will reign on David’s throne and over his kingdom,\nestablishing and sustaining it\nwith justice and righteousness,\nfrom now and forever.\nThe zeal of Yahweh of armies will accomplish this.”

- **ISA 10:23** (stiff `For ` trimmed, locked `Sovereign Yahweh of armies` & `complete destruction` preserved; 2 `\n` preserved):
  - **Before:** “For Sovereign Yahweh of armies will carry out\nthe complete destruction that has been decreed\nacross the entire land.”
  - **After:** “Sovereign Yahweh of armies will carry out\nthe complete destruction decreed\nacross the entire land.”

- **ISA 14:12** (taunt song preserved with majesty and tight rhythm; 3 `\n` preserved):
  - **Before:** “How you have plunged from the heavens,\nO Shining One, son of Dawn!\nYou have been chopped down to the earth,\nyou who once crushed the nations!”
  - **After:** “How you plunged from the heavens,\nO Shining One, son of Dawn!\nCut down to the earth,\nyou who crushed the nations!”

- **ISA 16:14** (restored glossary term `remnant`, trimmed padding; 3 `\n` preserved):
  - **Before:** “And now Yahweh has declared:\n“Within three exact years, counted down like the contract of a hired laborer,\nall the glory of Moab and its bustling crowds will be brought to disgrace,\nand the survivors left behind will be tiny, insignificant, and weak.””
  - **After:** “Now Yahweh speaks:\n“Within three years, like a hired laborer’s term,\nMoab’s glory and teeming crowds will turn to disgrace.\nIts remnant will be tiny, meager, and weak.””

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)` (chs 1–16):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` deficits across all 329 verses).
- **Glossary Locks (`MAJOR_PROPHETS_glossary.json`):** **PASS** — `Yahweh of armies` (`H3068+H6635`), `Sovereign Yahweh` (`H136+H3069`), `Holy One of Israel`, `Sheol`, `remnant` (restored at `16:14`), `surviving remnant`, `Branch` (`4:2`), `new shoot` (`11:1`), `worthless idol(s)`, `Woe` (`1:4`, `3:9, 11`, `5:8–22`, `10:1, 5`), `complete destruction` (`10:23`), `oracle` (`13:1`, `14:28`, `15:1`), `virgin` (`7:14`).
- **Messianic & Doctrinal Anchors:** **PASS** — `ISA 7:14` (`the virgin`), `ISA 9:5–6 [EV 9:6–7]` (`Wonderful Counselor, Mighty God, Everlasting Father, Prince of Peace`, `David’s throne`), `ISA 1:18`, `ISA 6:1–8` (`Holy, holy, holy`), `ISA 11:1–10`, `ISA 12:1–6`, `ISA 14:12–15`.
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Thus says`, `Now it came to pass`, `And it happened that`):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Contractions:** `0` (all poetry, prophetic oracles, divine speeches, visions, and solemn prose kept dignified and uncontracted).
- **Poetry `\n` Parity (278 `is_poetry: true` verses):** **278/278 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **100% balanced** (`0` imbalances).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Whitespace hygiene (double spaces / trailing / leading / around `\n`):** `0` errors.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–2.56`** (strictly inside bounds; short prose transitions `7:10` and `8:5` held at `1.00`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| ISA 1:18 | let us settle this dispute | וְנִוָּכְחָה | let us reason together | Niphal cohortative of `יָכַח` (H3198) is forensic courtroom language (`argue our case / settle accounts`); `settle this dispute` captures the lawsuit context of ch. 1. |
| ISA 5:7 | He looked for justice, yet saw bloodshed. / He sought righteousness, yet heard cries of anguish! | וַיְקַו לְמִשְׁפָּט וְהִנֵּה מִשְׂפָּח לִצְדָקָה וְהִנֵּה צְעָקָה | justice / bloodshed, righteousness / outcry | Celebrated paronomasia (`mišpāṭ` / `miśpāḥ`, `ṣĕdāqâ` / `ṣĕʿāqâ`) cannot be echoed phonetically in English without sacrificing clarity. |
| ISA 6:5 | I am ruined! | נִדְמֵיתִי | I am silenced / undone | Niphal of `דָּמָה II` (H1820, `be ruined/cut off`) also resonates aurally with `דָּמַם` (`be struck silent`). |
| ISA 7:11 | as deep as Sheol or as high as the heavens | הַעְמֵק שְׁאָלָה אוֹ הַגְבֵּהַּ לְמָעְלָה | make your request deep (pointing `שְׁאָלָה`) | Classic vocalization crux: MT `שְׁאָלָה` echoes `שְׁאוֹל` (`Sheol`), paired with `high above` as a vertical cosmic merism; alternate vocalization reads an imperative `ask!`. |
| ISA 7:14 | the virgin is pregnant | הָעַלְמָה הָרָה | the young woman is pregnant | Locked across all three tiers as `the virgin` per Charter §4.2, matching LXX `ἡ παρθένος` and Matt 1:23. |
| ISA 10:22 | Destruction is decreed, overflowing with righteousness | כִּלָּיוֹן חָרוּץ שׁוֹטֵף צְדָקָה | Annihilation is fixed, flooding in with justice | Terse prophetic syntax packs judicial certainty and irresistible divine righteousness into four Hebrew words. |
| ISA 14:12 | O Shining One, son of Dawn! | הֵילֵל בֶּן־שָׁחַר | O Day Star / Morning Star / Lucifer, son of Dawn | `הֵילֵל` (H1966) is a biblical hapax from `הָלַל` (`shine`); Vulgate `Lucifer` (`light-bearer`) later acquired Satanic resonance in Christian tradition. |
| ISA 15:9 | Dimon’s waters run red with blood | מֵי דִימוֹן מָלְאוּ דָם | Dibon’s waters run red with blood | Wordplay links Moabite city `Dibon` (v. 2) to `dām` (`blood`), shifting to `Dimon` (`blood-ville`); 1QIsaᵃ reads `Dibon`. |

---

## Note-vs.-ODV Flags

None. No `exegetical_note` across Isaiah 1–16 explicitly cites `ODV` or `dynamic`. The `ISA 7:14` note specifies that *all three tiers render הָעַלְמָה as ‘the virgin’*, which matches verbatim. All three Ketiv/Qere notes (`ISA 3:15`, `3:16`, `5:29`) specify that *the translation follows the Qere*, which remains fully consistent with the polished `ODV` text.
