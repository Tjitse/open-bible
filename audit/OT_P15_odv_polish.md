# OT Batch P15 ODV Polish Audit — Numbers 19–27

- **Scope:** `json/ot/NUM/ch_19.json` through `ch_27.json` (`dynamic` / `ODV` field only)
- **Source Hebrew:** `data\ot\NUM\ch_19.json`–`ch_27.json`
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("NUM", ch, src, tr)` (`pipeline`)
- **Formatting:** UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing newline, NFC normalized

---

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`verse`, `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter metadata) across Numbers 19–27 were hashed canonically before and after editing:

| Check | SHA-256 |
| --- | --- |
| **Before** | `9e1a41f39ec129f6cb1624be17d4abad033c2c5c6945fd7f4ff691c7a6c750d4` |
| **After** | `9e1a41f39ec129f6cb1624be17d4abad033c2c5c6945fd7f4ff691c7a6c750d4` |
| **Match** | **100% IDENTICAL (`True`)** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta | vs. OLV | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: |
| 19 | 22 | 641 | 659 | 556 | -103 | -85 | 0→0 | 1→0 | 3→0 | 1.00–2.47 |
| 20 | 29 | 704 | 720 | 605 | -115 | -99 | 0→0 | 4→0 | 1→0 | 0.92–1.90 |
| 21 | 35 | 809 | 867 | 710 | -157 | -99 | 0→0 | 2→0 | 2→0 | 1.12–2.25 |
| 22 | 41 | 1,032 | 1,130 | 829 | -301 | -203 | 2→0 | 0→0 | 1→0 | 0.91–1.89 |
| 23 | 30 | 671 | 713 | 566 | -147 | -105 | 5→0 | 2→0 | 1→0 | 0.92–2.50 |
| 24 | 25 | 561 | 618 | 496 | -122 | -65 | 9→0 | 1→0 | 3→0 | 1.00–2.80 |
| 25 | 19 | 425 | 418 | 326 | -92 | -99 | 1→0 | 1→0 | 2→0 | 1.00–2.12 |
| 26 | 65 | 1,312 | 1,241 | 967 | -274 | -345 | 45→0 | 0→0 | 1→0 | 0.94–2.36 |
| 27 | 23 | 548 | 517 | 461 | -56 | -87 | 1→0 | 2→0 | 0→0 | 1.00–2.56 |
| **Total** | **289** | **6,703** | **6,883** | **5,516** | **-1,367** | **-1,187** | **63→0** | **13→0** | **14→0** | **0.91–2.80** |

**Key editorial gains:**
- Total `ODV` dropped from **6,883** (+180 over `OLV`) to **5,516** (**-1,187** crisper than `OLV`), while staying comfortably above the `0.85` OT ratio floor (`min = 0.91`, `max = 2.80`).
- **63 → 0** semicolons (45 eliminated cleanly in the ch. 26 clan register by converting `from X, the Xite clan;` into flowing `the Xite clan from X,` clauses while keeping every ancestor, clan label, and gentilic intact).
- **13 → 0** em-dashes and **14 → 0** sentences `>= 32` words.
- Curly-apostrophe (`’`) contractions applied strictly in conversational human dialogue (and Balaam’s talking donkey, `22:30`); narrative prose, poetry, Balaam’s oracles, vows/prayers (`21:2`, `27:16–17`), divine/angelic speeches (`20:8, 12, 24, 26`; `21:8, 34`; `22:12, 20, 32–35`; `25:4, 11–13, 17–18`; `26:2, 53–56`; `27:7–14, 18–21`), legal codes (ch. 19; `27:8–11`), and census lists (ch. 26) remain dignified and uncontracted.

---

## 3. Notable Before / After Samples

- **`NUM 19:5`** (trimmed em-dash & bloat):
  - *Before:* `While Eleazar watches, the entire cow must be burned—her hide, her flesh, her blood, and even her dung.`
  - *After:* `The cow must be burned while he watches: her hide, flesh, blood, and dung.`
- **`NUM 20:12`** (split `>=32w` sentence, preserved uncontracted divine speech):
  - *Before:* `Then Yahweh said to Moses and Aaron, “Because you did not trust me enough to honor me as holy in the sight of the Israelites, you will not lead this assembly into the land I have given them.”`
  - *After:* `Yahweh said to Moses and Aaron, “You did not trust me to honor me as holy before the Israelites. So you will not bring this assembly into the land I gave them.”`
- **`NUM 21:8–9`** (bronze serpent preserved faithfully, `replica` gloss trimmed, `gazed` matches `הִבִּיט` intensification):
  - *Before (v. 8):* `Yahweh told Moses, “Make a replica of a fiery serpent and mount it on a pole. Then anyone who is bitten can look at it and live.”`
  - *After (v. 8):* `Yahweh told Moses, “Make a fiery serpent and put it on a pole. Anyone who is bitten can look at it and live.”`
  - *Before (v. 9):* `So Moses made a bronze serpent and mounted it on a pole. Whenever a serpent bit anyone, that person looked intently at the bronze serpent and lived.`
  - *After (v. 9):* `So Moses made a bronze serpent and put it on a pole. Whenever a serpent bit someone, that person gazed at the bronze serpent and lived.`
- **`NUM 22:29–30`** (crisp, lively conversational dialogue with natural curly-apostrophe contractions):
  - *Before (v. 29):* `Balaam shouted back at the donkey, “You have made a complete fool of me! If I had a sword in my hand, I would kill you right now!”`
  - *After (v. 29):* `Balaam snapped at her, “You’ve made a fool of me! If I had a sword, I’d kill you right now!”`
  - *Before (v. 30):* `The donkey answered Balaam, “Am I not your own donkey, the one you have ridden all your life up to this very day? Have I ever been in the habit of treating you like this?” “No,” he admitted.`
  - *After (v. 30):* `The donkey answered, “Aren’t I your own donkey, the one you’ve ridden your whole life? Have I ever done this to you?” “No,” he said.`
- **`NUM 24:17`** (messianic climax — exact 5 `\n` parity, dignified & uncontracted, removed `;` and `>=32w`):
  - *Before:*
    ```text
    I see him, though not right now;
    I gaze at him, though not close at hand:
    a star will stride forth from Jacob,
    and a royal scepter will rise from Israel;
    he will shatter the forehead of Moab
    and tear down all the sons of Sheth.
    ```
  - *After:*
    ```text
    I see him, though not now.
    I gaze on him, though not near.
    A star marches forth from Jacob,
    a scepter rises from Israel.
    He will shatter the forehead of Moab
    and tear down all the sons of Sheth.
    ```
- **`NUM 26:5–6`** (eliminated census semicolons cleanly across verse boundary):
  - *Before (v. 5):* `Reuben was Israel’s oldest son. The descendants of Reuben were: from Hanoch, the Hanochite clan; from Pallu, the Palluite clan;`
  - *After (v. 5):* `Reuben was Israel’s firstborn. His descendants were the Hanochite clan from Hanoch, the Palluite clan from Pallu,`
  - *Before (v. 6):* `from Hezron, the Hezronite clan; and from Carmi, the Carmite clan.`
  - *After (v. 6):* `the Hezronite clan from Hezron, and the Carmite clan from Carmi.`
- **`NUM 27:3`** (daughters of Zelophehad — removed `;`, kept uncontracted legal dignity):
  - *Before:* `“Our father died in the wilderness. He was not part of the rebellious group that banded together against Yahweh in Korah’s faction; rather, he died for his own sin, and he left no sons.`
  - *After:* `“Our father died in the wilderness. He was not in Korah’s faction that rallied against Yahweh. Instead, he died for his own sin and left no sons.`

---

## 4. Verifier & Gate Results

| Ch | `errs` | `warns` | ASCII Q | `[...]` | `*_` | `LORD` | `Yahweh` Miss | Poetry `\n` Err | `“ ”` (O/C) | `‘ ’` (O / Unbal) | NFC Bad |
| ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1/1 | 0 / 0 | 0 |
| 20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9/9 | 0 / 0 | 0 |
| 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10/10 | 0 / 0 | 0 |
| 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20/20 | 2 / 0 | 0 |
| 23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16/16 | 3 / 0 | 0 |
| 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7/7 | 1 / 0 | 0 |
| 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4/4 | 1 / 0 | 0 |
| 26 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4/4 | 0 / 0 | 0 |
| 27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5/5 | 1 / 0 | 0 |

*(Note: In `NUM 25:2`, `their gods’ sacrifices` contains a plural possessive curly apostrophe, correctly distinguished from the nested quotation `‘I am granting ... for Israel.’”` in `25:12–13`.)*

**Result:** **PASS — 9/9 chapters clean (`errs=[], warns=[]`), all preservation and style gates green.**

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| `NUM 19:2` | `a red cow without defect or blemish` | פָרָה אֲדֻמָּה תְּמִימָה אֲשֶׁר אֵין־בָּהּ מוּם | `a red heifer without defect` | Traditional English uses “heifer,” though `פָרָה` simply denotes a mature cow; “red cow” keeps `ODV` natural and plain while `OLV` keeps “red heifer.” |
| `NUM 21:8` | `Make a fiery serpent and put it on a pole.` | עֲשֵׂה לְךָ שָׂרָף וְשִׂים אֹתוֹ עַל־נֵס | `Make a venomous serpent and put it on a standard.` | `שָׂרָף` derives from “burn” (burning bite / gleaming bronze) and `נֵס` denotes a signal pole/ensign; “fiery serpent” keeps the root image linked to vv. 6, 9. |
| `NUM 23:9` | `not counted among the nations.` | וּבַגּוֹיִם לֹא יִתְחַשָּׁב | `not counting themselves among the nations.` | Hithpael `יִתְחַשָּׁב` can be reflexive (“count itself”) or passive (“be reckoned/counted”); passive matches `OLV` and classic English rhythm. |
| `NUM 23:21` | `He sees no disaster in Jacob, / no trouble in Israel.` | לֹא־הִבִּיט אָוֶן בְּיַעֲקֹב וְלֹא־רָאָה עָמָל בְּיִשְׂרָאֵל | `He sees no iniquity in Jacob, / no misery in Israel.` | `אָוֶן` spans moral iniquity and curse-induced misfortune; `ODV` follows LXX (`μόχθος`/`πόνος`) and the chapter note’s protective focus. |
| `NUM 23:23` | `No sorcery works against Jacob, / no divination against Israel.` | כִּי לֹא־נַחַשׁ בְּיַעֲקֹב וְלֹא־קֶסֶם בְּיִשְׂרָאֵל | `No sorcery is practiced in Jacob, / no divination in Israel.` | Preposition `בְּ` allows both adversative (“against,” answering Balak’s plot) and locative (“in,” contrasting pagan omens with divine revelation). |
| `NUM 24:17` | `He will shatter the forehead of Moab / and tear down all the sons of Sheth.` | וּמָחַץ פַּאֲתֵי מוֹאָב וְקַרְקַר כָּל־בְּנֵי־שֵׁת | `He will crush the borders of Moab / and shatter the skulls of all the sons of tumult.` | `פַּאֲתֵי` can be anatomical (“temples/forehead”) or geographical (“corners/borders”); SP and Jer 48:45 read `קדקד` (“skull”) instead of MT/4Q175 `קרקר` (“tear down”). |
| `NUM 27:16` | `appoint a man over the community,` | יִפְקֹד יְהוָה אֱלֹהֵי הָרוּחֹת לְכָל־בָּשָׂר אִישׁ עַל־הָעֵדָה | `appoint a leader over the community,` | Charter §4.3 preserves the explicit male idiom `אִישׁ` (“a man”) where gendered in Hebrew. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` references to `ODV` across Numbers 19–27 (`19:12`, `19:19`, `20:16`, `21:9`, `23:3/5/8/12/16/17/21/23/26`, `24:4/6/11/13/16/17`, `26:4`) were checked and align with the polished `dynamic` text.
