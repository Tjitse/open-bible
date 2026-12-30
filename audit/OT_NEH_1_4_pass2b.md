# Pass 2B Audit Report — Nehemiah (`NEH`) Chapters 1–4

**Scope:** `NEH 1–4` (`86` verses, `1,378` WLC tokens; `ch_01.json` [11 vv], `ch_02.json` [20 vv], `ch_03.json` [38 vv], `ch_04.json` [17 vv]).
**Governance:** `CHARTER.md` v2.0 | **Pass:** 2B (Literary Polish, Register Separation & Clean-Room Originality Audit).
**`auditor_model`:** Intentionally left `""` across all 4 files (reserved for Pass 3).

---

## 1. Automated Gate & Pass 2A Lock Verification

| Check | Result | Notes |
|---|---|---|
| `export_bible.audit_ot_chapter('NEH', ch, ...)` | **PASS (`([], [])` × 4)** | Ch 1, 2, 3, 4 all returned zero errors and zero warnings |
| `H3068` (`YHWH` / `Yahweh`, `0` `LORD`) | **PASS (`1 / 0 / 0 / 0`)** | `1:5` (`YHWH` OAV; `Yahweh` OLV/ODV); zero all-caps `LORD` |
| `H430` (`God`) | **PASS (`2 / 5 / 1 / 3`)** | Ch 1 shows `3` `God` tokens in OAV (`2× H430` at 1:4–5 + `1× H410` at 1:5) |
| `H136` (`Lord`) | **PASS (`2×`: `1:11, 4:8`)** | Rendered *Lord* across all 3 tiers |
| Poetry lock (`4:4` [EV `4:10`]) | **PASS (`[4, 4, 4]` lines)** | `is_poetry: true`; all other `85` vv `is_poetry: false`, `0` `\n` |
| Masoretic *Ketiv/Qere* (`9/9`) | **PASS** | `1:1, 9; 2:13 [word-split]; 3:15, 20, 30, 31; 4:7, 9` follow *Qere*; both cited |
| `OLV` bans (`behold`, `shall`, contractions, `[...]`) | **PASS (`0` after fixes)** | Fixed **`2:8` `shall` → `will`** and **`2:17` `behold` → `see`** |
| `ODV` bans (`shall`, contractions, `[...]`) | **PASS (`0`)** | Zero violations across all 86 verses |
| Curly quotes & balance | **PASS (`100%`)** | Zero straight ASCII quotes; chapter-level `dq` balance `0` across all 3 tiers & notes (`sq` balance `0` excluding 6 plural possessives: `ancestors’` 2×, `goldsmiths’` 2×, `perfumers’` 1×, `carriers’` 1×) |
| Hygiene (XML, `*`/`_`, doubled words, whitespace, meta) | **PASS (`0`)** | Zero stray markdown, raw XML, doubled words, double/edge spaces, or internal meta-language |
| DSS / Qumran bounds | **PASS (`0` citations)** | Zero Qumran/DSS witnesses cited (`1:1` notes no extant Judean Desert fragments) |
| Pass 2A phrase & apparatus locks | **PASS** | `1:1` *Susa the citadel*; `1:6–7` masculine `2ms`; `1:11` *cupbearer*; `2:6` *queen consort*; `2:8` *fortress…temple*; `2:13` *Dragon Spring*; `3:5, 10` ODV *Next to them*; `3:7` `LXX-B` blank note; `ch 3–4` 6-verse Swete shift notes; `3:36` OLV `!`; `4:10` OAV (no `both`); `H5869` (*eyes* vs *spring/Fountain Gate*); `H2715`/`H5461` (*nobles/officials*) |

---

## 2. Itemized Surgical Edits Applied (`33` tier edits across `31` verses: `5` OLV + `28` ODV)

### Chapter 1 (`6` ODV clean-room edits)
- **`1:5` ODV:** `keeps his covenant of unfailing love with those who love him and obey his commands` → `keeps covenant and unfailing love toward those who love him and carry out his commands` (removes NIV verbatim echo; preserves `בְּרִית וָחֶסֶד` coordination).
- **`1:6` ODV:** `please let your ear be attentive and your eyes be open to hear…both I and my father’s household have sinned.` → `please listen with an attentive ear and open eyes to…my father’s house and I have both sinned.` (freshens phrasing against NIV echo while retaining `ear` and `eyes` / `H5869`).
- **`1:7` ODV:** `We have acted most corruptly against you. We have failed to keep the commands, decrees, and regulations that you gave to your servant Moses.` → `We have deeply wronged you; we have failed to keep the commands, statutes, and rulings that you charged to your servant Moses.` (lowers stiff `OLV`-register *acted most corruptly*; removes NIV/NLT triad echo).
- **`1:9` ODV:** `if you return to me and faithfully obey my commands…exiled people…farthest horizon under heaven…bring them back to the place I have chosen as a dwelling for my name.` → `if you turn back to me, keep my commands, and put them into practice…exiles…farthest ends of the sky…bring them back to the place I have chosen for my name to dwell.` (removes two verbatim NIV echoes).
- **`1:10` ODV:** `whom you redeemed by your mighty power and your strong hand.` → `whom you redeemed by your immense power and strong hand.` (removes generic NIV/ESV echo).
- **`1:11` ODV:** `let your ear be attentive…prayer of all your servants…Grant your servant success today by giving him favor in the presence of this man.” Now at that time` → `listen closely…prayers of your servants…Make your servant’s mission succeed today, and move this man to show him compassion.” At that time,` (removes verbatim NIV echo and unattested *all*; preserves `Lord` `H136` and *cupbearer*).

### Chapter 2 (`4` OLV fixes/polishes + `10` ODV clean-room edits = `14` tier edits / `12` verses)
- **`2:1` ODV:** `I had never been sad in his presence before,` → `I had never appeared downcast in his presence before,` (freshens against NIV/ESV echo).
- **`2:2` ODV:** `Why do you look so sad when you are not ill? This can be nothing other than sadness of heart.” At that I was filled with great fear,` → `Why is your face so downcast when you are not sick? This can only be grief of heart.” A surge of terror swept over me,` (removes NIV echo; adds contemporary vividness).
- **`2:3` ODV:** `Why should I not look sad when the city where my ancestors are buried lies in ruins, and its gates have been consumed by fire?` → `Why would I not look downcast when the city holding my ancestors’ tombs lies devastated, and its gates have been gutted by fire?` (removes NIV/ESV echo; vivid verbs).
- **`2:5` ODV:** `if your servant has found favor with you…where my ancestors are buried, so that I may rebuild it.` → `if you are pleased with your servant…holding my ancestors’ tombs, so that I can rebuild it.` (removes NIV echo; natural ODV `can`).
- **`2:7` OLV:** `let royal letters be given to me` → `let official letters be given to me` (avoids adding *royal* unattested in MT `אִגְּרוֹת`).
- **`2:8` OLV *(Mandatory Fix)*:** `that I shall occupy.”` → `that I will occupy.”` (eliminates banned `shall`).
- **`2:8` ODV:** `because the gracious hand of my God was upon me.` → `because the good hand of my God was guiding me.` (removes verbatim NIV *gracious hand*; restores `H2896` *good* consistency with 2:10, 18).
- **`2:10` OLV:** `it was grievously displeasing to them` → `it deeply vexed them` (tightens clunky phrasing; sharper literary cadence).
- **`2:12` ODV:** `what my God had put in my heart to do for Jerusalem,` → `what my God was prompting me to do for Jerusalem,` (removes verbatim NIV echo; reflects Hebrew participle `נֹתֵן`).
- **`2:17` OLV *(Mandatory Fix)*:** `“You behold the distress in which we stand—` → `“You see the distress in which we stand—` (eliminates banned `behold`).
- **`2:17` ODV:** `“You see the terrible condition we are in—Jerusalem lies in ruins, and its gates have been burned with fire. Come, let us rebuild the wall of Jerusalem so that we will no longer be a disgrace!”` → `“You can see the crisis we are facing: Jerusalem lies devastated, and its gates are burned out. Come, let us rebuild Jerusalem’s wall, and we will no longer live in shame!”` (removes NIV echo; crisp contemporary call to action).
- **`2:18` ODV:** `how the gracious hand of my God had been upon me…They replied, “Let us start rebuilding right away!” So they resolved firmly to begin this good work.` → `how the good hand of my God had been guiding me…They answered, “Let us stand up and rebuild!” So they braced themselves for the good work ahead.` (removes NIV echoes; restores `H2896` *good*).
- **`2:19` ODV:** `they mocked and ridiculed us, saying, “What is this that you are doing? Are you rebelling against the king?”` → `they jeered at us with contempt and said, “What do you think you are doing? Is this a rebellion against the king?”` (removes verbatim NIV echo).
- **`2:20` ODV:** `will give us success!` → `will make us succeed!` (crisp original phrasing; preserves emphatic `himself`).

### Chapter 3 (`7` ODV clean-room edits)
- **`3:5` ODV:** `although their nobles refused to put their shoulders to the work under their supervisors.` → `even though their nobles refused to bend their necks to the labor under their supervisors.` (removes verbatim NIV idiom; restores concrete Hebrew `צַוָּאר` *neck*; preserves *Next to them*).
- **`3:12` ODV:** `with the help of his daughters.` → `alongside his daughters.` (removes NIV echo).
- **`3:34` ODV:** `Speaking in front of his associates…he scoffed, “What do these feeble Jews think they are doing? Will they really rebuild the wall for themselves?…Will they finish the whole job in a single day? Can they bring these charred stones back to life out of heaps of rubble?”` → `Speaking before his colleagues…he sneered, “What are these pathetic Jews trying to do? Will they really fortify it on their own?…Do they expect to finish in a single day? Can they revive burned stones from piles of rubble?”` (sharper rhetorical bite; removes NIV patterning).
- **`3:35` ODV:** `standing beside him…“Even what they are building—if even a fox climbed up on it, it would knock down their wall of stones!”` → `standing at his side…“Even what they are putting up—a single fox climbing on it would bring their stone wall tumbling down!”` (fixes doubled *Even…even*).
- **`3:36` ODV:** `Hear us, our God, for we are treated with contempt! Turn their insults back on their own heads, and hand them over as plunder in a land of captivity!` → `Listen, our God, for we are met with sheer contempt! Send their mockery back onto their own heads, and deliver them up as plunder in a land of captivity!` (removes NIV verbatim echoes; OLV `!` untouched).
- **`3:37` ODV:** `Do not cover over their guilt or blot out their sin from your sight, because they have provoked you to anger right in front of the builders.` → `Do not overlook their wrongdoing, and do not erase their sin from your presence, because they have provoked you to anger right before the builders.` (removes NIV echo).
- **`3:38` ODV:** `So we kept rebuilding the wall until the entire circuit was joined together up to half its height, because the people worked with all their heart.` → `So we kept building until the entire wall was joined together at half its height, for the people threw their whole heart into the work.` (removes verbatim NIV *worked with all their heart*).

### Chapter 4 (`1` OLV polish + `5` ODV clean-room edits; `4:4` stays `[4, 4, 4]`)
- **`4:4` ODV *(Poetry Lock Preserved — 4 lines)*:**
  - Removed verbatim NIV echo (*“The strength of the laborers is giving out, / and there is so much rubble / that we cannot rebuild the wall.”*).
  - Revised to crisp rhythmic 4-line lament:
    > Meanwhile, the people of Judah said,
    > “The carriers’ strength is wearing down,
    > and the rubble heaps are far too vast;
    > we cannot raise this wall.”
- **`4:5` ODV:** `“Before they know it or see us coming, we will slip right into their midst, strike them down, and put a halt to the work.”` → `“They will never notice or spot us until we are right among them, cutting them down and bringing the work to a halt.”` (removes verbatim NIV *Before they know it or see us*).
- **`4:7` OLV:** `in the lowest recesses behind the wall,` → `in the lowest spaces behind the wall,` (more accurate for `לַמָּקוֹם` than *recesses*).
- **`4:8` ODV:** `“Do not be afraid of them! Remember the Lord, who is great and awesome,` → `“Do not let them fill you with fear! Fix your minds on the Lord, who is great and awesome,` (removes NIV echo while preserving `H136` *Lord* and `1:5` *great and awesome* echo).
- **`4:10` ODV:** `stood ready holding spears,` → `stood ready with spears,` (eliminates awkward back-to-back participles; OAV untouched with zero *both*).
- **`4:13` ODV:** `“The work is vast and spread out, and we are widely separated from one another along the wall.` → `“This project is huge and sprawling, and our crews are scattered far apart along the wall.` (removes NIV echo; vivid contemporary voice).

---

## 3. Conclusion

`NEH 1–4` (`86` verses, `1,378` WLC tokens) **PASSES Pass 2B** cleanly with `audit_ot_chapter` returning `([], [])` on all four chapters, zero register violations, zero commercial translation echoes on high-visibility prayers/speeches/poetry, `100%` balanced curly typography, `0` DSS citations, all Pass 2A locks intact, and `auditor_model: ""` preserved for Pass 3.
