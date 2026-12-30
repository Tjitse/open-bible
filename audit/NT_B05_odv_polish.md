# Luke 13–18 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/LUK/ch_13.json` through `ch_18.json` (`213` verses across 6 chapters; `1` poetry verse at `13:35`; `1` omitted/bracketed verse placeholder at `17:36`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified (212 verses edited; `17:36` untouched). Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_13.json`–`ch_18.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `0705c15f7d0d9e4c05c704f153161bac491f5ff904523148a398b526a807d0d7` |
| **After** | `0705c15f7d0d9e4c05c704f153161bac491f5ff904523148a398b526a807d0d7` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LUK 13** | 35 | 838 | 963 | **722** | −241 (−25.0%) | 1 → **0** | 7 → **0** | 2 → **0** |
| **LUK 14** | 35 | 791 | 891 | **651** | −240 (−26.9%) | 0 → **0** | 7 → **0** | 5 → **0** |
| **LUK 15** | 32 | 746 | 840 | **636** | −204 (−24.3%) | 2 → **0** | 6 → **0** | 2 → **0** |
| **LUK 16** | 31 | 753 | 878 | **626** | −252 (−28.7%) | 1 → **0** | 2 → **0** | 2 → **0** |
| **LUK 17** | 37 | 759 | 827 | **661** | −166 (−20.1%) | 7 → **1*** | 3 → **0** | 3 → **0** |
| **LUK 18** | 43 | 865 | 977 | **762** | −215 (−22.0%) | 1 → **0** | 9 → **0** | 2 → **0** |
| **TOTAL** | **213** | **4,752** | **5,376** | **4,058** | **−1,318 (−24.5%)** | **12 → 1*** | **34 → 0** | **16 → 0** |

\*The sole remaining semicolon is inside the untouched text-critical placeholder at **Luke 17:36**: `[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text; see note.]]` (`0` prose semicolons remain).

- **ODV vs. OLV shift:** From **+624 words bloated** above OLV to **−694 words tighter** than OLV.
- **Word-to-Greek ratio range (all 213 verses):** `0.75` (`15:3`, `17:32`) to `1.78` (`14:13`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Luke 13:21 (Trimming interpretive padding & em-dashes):**
  - *Before:* It is like a bit of sourdough yeast that a woman kneaded into a huge batch of flour—enough to bake bread for a hundred people—until it worked through the entire dough.’
  - *After:* It’s like yeast that a woman mixed into three large measures of flour until it worked through the whole batch.’
- **Luke 13:35 (Poetry — exact 4-line / 3-`\n` parity, dignified uncontracted cadence):**
  - *Before:* Look—your house is left to you.\nAnd I tell you plainly, you will not see me again until the day you cry out,\n“Blessed is the one who comes\nin the name of the Lord!”’
  - *After:* Look, your house is left to you.\nAnd I tell you, you will not see me until you say,\n“Blessed is the one who comes\nin the name of the Lord!”’
- **Luke 14:12 (Splitting 42-word sentence & removing em-dash):**
  - *Before:* Then Jesus spoke directly to his host: ‘When you put on a lunch or a dinner, do not invite your friends, your brothers, your relatives, or your wealthy neighbors—otherwise they will return the favor, and that will be your only reward.
  - *After:* Jesus also told his host, ‘When you give a lunch or dinner, don’t invite your friends, brothers, relatives, or rich neighbors. They’ll only invite you back and repay you.
- **Luke 14:26 (Removing interpretive gloss inside `dynamic` & em-dashes, honoring `μισεῖ`):**
  - *Before:* ‘If anyone wants to come after me and does not set me above father and mother, wife and children, brothers and sisters—even above his own life, loving them less by comparison—that person cannot be my disciple.
  - *After:* ‘If anyone comes to me and doesn’t hate his father and mother, wife and children, brothers and sisters, and even his own life, he can’t be my disciple.
- **Luke 15:7 (Cutting padding & adding natural spoken contraction):**
  - *Before:* I tell you, in just the same way heaven bursts with far greater joy over one sinner who repents and turns back to God than over ninety-nine upright people who think they need no repentance.
  - *After:* I tell you, there’ll be more joy in heaven over one sinner who repents than over ninety-nine righteous people who don’t need to repent.
- **Luke 16:7 & 16:9 (Preserving numerical fidelity `100 → 80` and trimming added glosses):**
  - *Before (16:7):* Then he asked a second debtor, “And how much do you owe?” “A thousand bushels of wheat,” the man answered. The manager told him, “Take your contract and change it to eight hundred!”
  - *After (16:7):* Next he asked another, “How much do you owe?” “A hundred measures of wheat,” he said. “Take your bill and write eighty.”
  - *Before (16:9):* Here is my lesson for you: put tainted worldly wealth to work generously to make friends among the needy, so that when money runs out for good, they will welcome you into God’s eternal home.
  - *After (16:9):* I tell you, use dishonest wealth to make friends for yourselves. When it runs out, they’ll welcome you into eternal homes.
- **Luke 17:10 (Preserving force of `ἀχρεῖοι` instead of softening to `ordinary`):**
  - *Before:* In the same way, when you have carried out every single duty assigned to you, you should say, “We are merely ordinary slaves; we have simply done what was expected of us.”’
  - *After:* In the same way, once you’ve done everything you were told, say, “We’re unworthy slaves. We’ve only done our duty.”’
- **Luke 18:13–14 (Tightening rhythm, uncontracted prayer, removing em-dashes):**
  - *Before (18:13):* Meanwhile, the tax collector stood off at a distance. He could not even bring himself to look up toward heaven; instead, he kept pounding his chest and crying, “God, have mercy on me—the sinner!”
  - *After (18:13):* The tax collector stood far off. He would not even look up to heaven, yet kept beating his chest and praying, “God, have mercy on me, the sinner!”
  - *Before (18:14):* I tell you, it was this tax collector—not the Pharisee—who walked back down to his home declared right with God. For everyone who lifts themselves up will be brought low, and everyone who humbles themselves will be lifted high.’
  - *After (18:14):* I tell you, this man went home justified rather than the other. Everyone who exalts himself will be humbled, and anyone who humbles himself will be exalted.’

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("LUK", ch, src, tr)` plus structural, typographical, quote-stack, contraction, and glossary checks across all 6 chapters:

```text
SHA256 BEFORE: 0705c15f7d0d9e4c05c704f153161bac491f5ff904523148a398b526a807d0d7
SHA256 AFTER : 0705c15f7d0d9e4c05c704f153161bac491f5ff904523148a398b526a807d0d7
SHA256 VERIFICATION: 100% IDENTICAL!
LUK 13: v=35 | OLV= 838 ODV= 722 (diff=-116) | ;= 0 —= 0 >=32w= 0 | r=[0.80(10), 1.48(35)] | errs=0 warns=0
LUK 14: v=35 | OLV= 791 ODV= 651 (diff=-140) | ;= 0 —= 0 >=32w= 0 | r=[0.76(26), 1.78(13)] | errs=0 warns=0
LUK 15: v=32 | OLV= 746 ODV= 636 (diff=-110) | ;= 0 —= 0 >=32w= 0 | r=[0.75(3), 1.46(28)]  | errs=0 warns=0
LUK 16: v=31 | OLV= 753 ODV= 626 (diff=-127) | ;= 0 —= 0 >=32w= 0 | r=[0.76(23), 1.47(16)] | errs=0 warns=0
LUK 17: v=37 | OLV= 759 ODV= 661 (diff= -98) | ;= 1 —= 0 >=32w= 0 | r=[0.75(32), 1.58(7)]  | errs=0 warns=0
LUK 18: v=43 | OLV= 865 ODV= 762 (diff=-103) | ;= 0 —= 0 >=32w= 0 | r=[0.82(28), 1.70(41)] | errs=0 warns=0
TOTAL : v=213 | OLV=4752 ODV=4058 (diff=-694) | ;= 1 —= 0 >=32w= 0 | r=[0.75 (15:3), 1.78 (14:13)] | errs=0 warns=0

LUK 13–18 quote_errs=0 | narrative_contractions=0 | glossary=39/39 PASSED | poetry_parity=1/1
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 6 chapters.
- **Text-critical bracket parity:** `17:36` retains exact `[[...]]` placeholder unchanged.
- **Poetry line counts (`\n`):** `1/1` (`13:35`: 3 `\n` breaks matching `literary`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% stack-balanced across all 6 chapters; `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks (`SYNOPTIC_ACTS_glossary.json`):** `39/39` verified intact (`kingdom of God`, `Son of Man`, `teachers of the Law`, `temple courts`, `Master`, `Teacher`, `I tell you the truth`, `Satan`, `Hades`, `hypocrites`, `moved with compassion`, `blessed`, `slave`/`slaves`, `tax collector`, `sinner`, etc.).
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions inside spoken prose dialogue; `0` contractions in narrative prose; uncontracted cadence preserved in `13:35` poetic oracle and formal prayers/commandments (`18:11`, `18:13`, `18:20`).

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Luke 13:32** | `I’ll reach my goal` | τελειοῦμαι | `be perfected / bring my work to completion` | Present passive/middle verb carrying both teleological completion (course finished) and passion-death fulfillment. |
| **Luke 14:26** | `doesn’t hate` | οὐ μισεῖ | `doesn’t love less / put far below me` | Semitic comparative idiom (cf. Gen 29:30–31; Mal 1:2–3); ODV keeps `hate` to preserve Jesus’s stark rhetorical shock without inline glossing. |
| **Luke 16:9** | `When it runs out` | ὅταν ἐκλίπῃ | `When you die / fail` (Byz. `ἐκλίπητε`) | SR-GNT/Alexandrian third-person singular refers to money failing (`ἐκλίπῃ`); Byzantine plural refers to the stewards’ deaths (`ἐκλίπητε`). |
| **Luke 16:16** | `everyone forces their way into it` | πᾶς εἰς αὐτὴν βιάζεται | `everyone is urged to enter it` | Verb `βιάζεται` may be middle (eager, forceful entry) or passive (urgently pressed/invited into the kingdom). |
| **Luke 17:19** *(cf. 18:42)* | `Your faith has saved you` | ἡ πίστις σου σέσωκέν σε | `Your faith has made you well` | Lukan `σῴζω` deliberately spans physical healing and ultimate salvation; ODV keeps `saved` for glossary cohesion. |
| **Luke 17:21** | `right among you` | ἐντὸς ὑμῶν | `within you / within your reach` | Addressed to skeptical Pharisees, `among you` (pointing to Jesus’s own presence) fits Lukan context better than inward mysticism. |
| **Luke 18:13** | `the sinner` | τῷ ἁμαρτωλῷ | `a sinner` | Unusual definite article emphasizes the tax collector’s humble self-identification as the quintessential sinner. |
| **Luke 18:14** | `rather than the other` | παρʼ ἐκεῖνον | `instead of that one` (Byz. `ἢ γὰρ ἐκεῖνος`) | Alexandrian `παρά` expresses sharp comparative reversal (`justified rather than the other`); Byzantine variant shifts the conjunction slightly. |
