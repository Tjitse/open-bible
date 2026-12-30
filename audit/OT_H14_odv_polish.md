# OT ODV Polish Audit — Batch H14: 2 Kings 1–12

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter metadata) across `2KI/ch_01.json` through `ch_12.json` were hashed canonically (UTF-8, `sort_keys=True`, excluding only `dynamic`).

- **Before SHA-256:** `c6c805880f17f224461ab77a517116d77a583defbedcc9fae89ceb12b5779206`
- **After SHA-256:** `c6c805880f17f224461ab77a517116d77a583defbedcc9fae89ceb12b5779206`
- **Match:** **100% IDENTICAL**

---

## 2. Per-Chapter Quantitative Metrics Table

| Chapter | Verses | OLV | ODV Before | ODV After | Δ vs. OLV | Δ vs. Before | `;` | `—` | `≥32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 2KI 1 | 18 | 595 | 586 | 511 | −84 | −75 | 2 → 0 | 5 → 0 | 3 → 0 | 0 | 0 | 1.12–1.80 | `errs=[], warns=[]` |
| 2KI 2 | 25 | 746 | 779 | 622 | −124 | −157 | 1 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.17–1.82 | `errs=[], warns=[]` |
| 2KI 3 | 27 | 755 | 799 | 614 | −141 | −185 | 1 → 0 | 1 → 0 | 5 → 0 | 0 | 0 | 1.00–1.80 | `errs=[], warns=[]` |
| 2KI 4 | 44 | 1,253 | 1,291 | 1,012 | −241 | −279 | 1 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.11–2.83 | `errs=[], warns=[]` |
| 2KI 5 | 27 | 932 | 963 | 707 | −225 | −256 | 2 → 0 | 0 → 0 | 7 → 0 | 0 | 0 | 1.18–2.50 | `errs=[], warns=[]` |
| 2KI 6 | 33 | 967 | 999 | 701 | −266 | −298 | 0 → 0 | 3 → 0 | 2 → 0 | 0 | 0 | 1.00–2.17 | `errs=[], warns=[]` |
| 2KI 7 | 20 | 802 | 806 | 583 | −219 | −223 | 1 → 0 | 3 → 0 | 5 → 0 | 0 | 0 | 1.07–2.33 | `errs=[], warns=[]` |
| 2KI 8 | 29 | 936 | 911 | 675 | −261 | −236 | 1 → 0 | 4 → 0 | 5 → 0 | 0 | 0 | 1.00–2.00 | `errs=[], warns=[]` |
| 2KI 9 | 37 | 1,097 | 1,158 | 832 | −265 | −326 | 1 → 0 | 1 → 0 | 4 → 0 | 0 | 0 | 1.00–2.25 | `errs=[], warns=[]` |
| 2KI 10 | 36 | 1,059 | 1,080 | 789 | −270 | −291 | 1 → 0 | 8 → 0 | 5 → 0 | 0 | 0 | 0.90–2.00 | `errs=[], warns=[]` |
| 2KI 11 | 20 | 661 | 684 | 466 | −195 | −218 | 1 → 0 | 4 → 0 | 3 → 0 | 0 | 0 | 1.00–1.92 | `errs=[], warns=[]` |
| 2KI 12 | 22 | 631 | 656 | 451 | −180 | −205 | 3 → 0 | 3 → 0 | 5 → 0 | 0 | 0 | 0.92–1.80 | `errs=[], warns=[]` |
| **Total** | **338** | **10,434** | **10,712** | **7,963** | **−2,471** | **−2,749** | **15 → 0** | **34 → 0** | **45 → 0** | **0** | **0** | **0.90–2.83** | **12/12 clean** |

*Note:* `≥32w` counts use quote-aware sentence splitting (`(?<=[.!?])[”’]*\s+`). Baseline `ODV` had 45 real sentences `≥32` words; after polish, **0** remain.

---

## 3. Notable Before / After Samples

- **2KI 1:16** (removed `;` and `—`, split 45-word sentence, kept divine oracle uncontracted):
  - *Before:* `Elijah said to the king, “Yahweh says: Because you sent messengers to consult Baal-zebub, the god of Ekron—as though there were no God in Israel whose word you could seek—you will never get down from that bed you climbed onto; you are going to die.”`
  - *After:* `Elijah told the king, “Yahweh says: You sent messengers to consult Baal-zebub, the god of Ekron, as if Israel had no God to seek. You will never get down from that bed you climbed onto. You are going to die.”`
- **2KI 2:11** (Elijah’s ascension, tightened & vivid):
  - *Before:* `As they walked along talking together, suddenly a chariot of fire and horses of fire appeared and separated the two of them, and Elijah went up into heaven in a whirlwind.`
  - *After:* `As they walked along talking, a chariot of fire with horses of fire suddenly separated them, and Elijah rose into heaven in a whirlwind.`
- **2KI 4:27** (preserved both `man of God` titles per Charter §4.2, crisp natural dialogue contraction):
  - *Before:* `When she reached the man of God on the mountain, she fell down and grasped his feet. Gehazi came over to push her away, but the man of God said, “Leave her alone! She is in deep anguish, and Yahweh has hidden the reason from me and has not revealed it to me.”`
  - *After:* `Reaching the man of God on the mountain, she grasped his feet. Gehazi moved to push her away, but the man of God said, “Leave her alone! She’s in bitter anguish. Yahweh has hidden it from me and hasn’t told me why.”`
- **2KI 5:11** (Naaman’s fury, `skin disease` lock, split 41-word sentence):
  - *Before:* `Naaman was furious and stormed off, saying, “I was sure he would come out to greet me in person, stand here calling on the name of Yahweh his God, wave his hand over the diseased area, and heal my skin disease!`
  - *After:* `Naaman stormed off in anger. “I thought he’d surely come out in person, stand here calling on Yahweh his God, wave his hand over the spot, and heal my skin disease!`
- **2KI 7:18** (split 41-word sentence, preserved `man of God`):
  - *Before:* `It happened exactly as the man of God had told the king: “By this time tomorrow in the gate of Samaria, two seahs of barley will sell for a shekel, and a seah of fine flour will sell for a shekel.”`
  - *After:* `It happened just as the man of God had told the king. “Tomorrow at Samaria’s gate, two seahs of barley will sell for a shekel, and a seah of fine flour for a shekel.”`
- **2KI 9:26** (all 3 `Yahweh` tokens preserved; replaced plural possessive `sons’` with `of Naboth and his sons` for unambiguous single-quote balance):
  - *Before:* `‘As surely as I saw the blood of Naboth and the blood of his sons yesterday,’ declares Yahweh, ‘I will pay you back right here on this very plot of ground,’ declares Yahweh. So now pick him up and throw him onto that plot, just as Yahweh declared.”`
  - *After:* `‘As surely as I saw the blood of Naboth and his sons yesterday,’ declares Yahweh, ‘I will repay you on this plot,’ declares Yahweh. Throw him onto it now, just as Yahweh declared.”`
- **2KI 10:25** (removed `—`, split 55-word sentence, taut action):
  - *Before:* `As soon as Jehu finished offering the burnt offering, he ordered the royal guards and officers, “Go in and kill them all—do not let a single one escape!” So the guards and officers cut them down with the sword, threw their bodies out, and pushed all the way into the inner shrine of Baal’s temple.`
  - *After:* `Once the burnt offering ended, Jehu ordered the guards and officers, “Go in and kill them all. Let none escape!” They cut them down, threw out the bodies, and pushed into Baal’s inner shrine.`
- **2KI 12:19** (removed both `—`, split 52-word sentence, preserved `Yahweh`):
  - *Before:* `So King Joash of Judah took all the sacred treasures dedicated by his ancestors—Jehoshaphat, Jehoram, and Ahaziah, kings of Judah—along with his own dedicated gifts and all the gold found in the treasuries of the temple of Yahweh and the royal palace, and sent them as tribute to King Hazael of Aram. As a result, Hazael withdrew from Jerusalem.`
  - *After:* `King Joash took every sacred gift dedicated by Jehoshaphat, Jehoram, and Ahaziah, his ancestors who ruled Judah. Adding his own gifts and all gold in Yahweh’s temple and palace treasuries, he sent it to Hazael, who withdrew from Jerusalem.`

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2KI", ch, src, tr)` (ch. 1–12):** `errs=[]`, `warns=[]` on **12 / 12** chapters.
- **`verify_historical.py 2KI` (whole book):**
  - `Chapters: 25 | Verses: 719 | auditor_model: 25/25`
  - `Divine Name tokens: H3068=277, H3069=0 | OAV YHWH=277, OLV Yahweh=277, ODV Yahweh=277`
  - `Poetry: 8/8 | Sheol: 0/0 | Skin-disease: 9/9 | K/Q noted: 67/67 (73 pairs)`
  - `Status: PERFECT (0 errors, 0 warnings)`
- **Per-verse `Yahweh` lock (`>= H3068 + H3069`):** **0 failures** across all 338 verses in ch. 1–12.
- **No all-caps `LORD`:** **0** occurrences.
- **Archaic `\bshall\b`:** **0** occurrences.
- **Contractions outside `“ ... ”` or in `is_poetry`:** **0** occurrences (natural curly `’` contractions used only inside conversational human dialogue; solemn oaths, divine oracles, angelic commands, and prayers kept uncontracted).
- **Formatting hygiene:** ASCII quotes `'`/`"` = **0**; single brackets `[...]` = **0**; markdown italics `*`/`_` = **0**; Unicode NFC issues = **0**; quote-balance errors = **0**; doubled-word errors = **0**.
- **OT Ratio Band `[0.85, 4.20]`:** **`0.90–2.83`** (strictly clear of both bounds; lowest is `10:36` at `0.90`, 9w/10tok).
- **Poetry `\n` parity:** All 338 verses in 2KI 1–12 are prose (`is_poetry: false`, `0` unexpected newlines).
- **Charter §4.2 & Division Glossary locks:** Preserved `man of God` (`4:25`, `4:27`, and all other occurrences), `skin disease` (`5:1, 3, 6, 7, 11, 27`; `7:3, 8`), `angel of Yahweh` (`1:3, 15`), `Yahweh of Hosts` (`3:14`), `sacred pillar` (`3:2`; `10:26, 27`), `high places` (`12:4`), `ram’s horn` (`9:13`), `covenant` (`11:4, 12, 17`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2KI 2:9 | `a double share of your spirit` | פִּי שְׁנַיִם בְּרוּחֲךָ | `the firstborn’s portion of your spirit` | Legal idiom of Deut 21:17: Elisha asks to be Elijah’s primary prophetic heir, not twice as powerful. |
| 2KI 2:23 | `some young boys` | נְעָרִים קְטַנִּים | `a gang of young men` | `נַעַר` spans children to young adults (cf. Solomon in 1 Kgs 3:7); context suggests mocking youths/young men. |
| 2KI 3:27 | `Great wrath broke out against Israel` | וַיְהִי קֶצֶף גָּדוֹל עַל יִשְׂרָאֵל | `Great fury gripped Moab against Israel` | Famous crux: whether `קֶצֶף` refers to divine wrath (Yahweh’s or Chemosh’s) or enraged Moabite resistance. |
| 2KI 5:18 | `Rimmon’s temple` | בֵּית רִמֹּן | `the house of Rimmon` | Vocalized title of Hadad, the Aramean storm god (‘Thunderer’); traditional rendering retains `Rimmon`. |
| 2KI 6:25 | `a small measure of dove’s dung` | רֹבַע הַקַּב דִּבְיוֹנִים | `a quarter-kab of carob pods` | Following the Masoretic Qere `דִּבְיוֹנִים` (euphemism for Ketiv `חרייונים`); some scholars read a cheap wild seed/pod. |
| 2KI 8:10 | `‘You will surely recover.’ Yet Yahweh has shown me he will surely die.` | לֵךְ אֱמָר לוֹ חָיֹה תִחְיֶה וְהִרְאַנִי יְהוָה כִּי מוֹת יָמוּת | `‘You will surely not recover,’ for Yahweh has shown me he will surely die.` | Follows Masoretic Qere `לוֹ` (‘to him’); homophonous Ketiv `לא` (‘not’) removes the apparent prophetic lie. |
| 2KI 9:8 | `every male belonging to Ahab` | מַשְׁתִּין בְּקִיר | `every last man of Ahab’s line` | Idiom literally reads ‘one urinating against a wall’ (preserved in OAV, euphemized cleanly in OLV/ODV). |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` references to `ODV` wording across 2 Kings 1–12 (`1:3, 4, 15`; `3:14`; `7:13`; `8:21, 23`; `9:3, 6, 7, 8, 12, 14, 25, 26, 31, 36`; `10:10, 16, 17, 23, 30, 31, 32`; `11:3, 4, 7, 10, 13, 15, 17, 18, 19`; `12:1, 3, 5, 10–15, 17, 19`) remain fully aligned with the polished `dynamic` text.
