# Luke 7–12 (`ODV` / `dynamic`) Prose Polish Audit Report

**Batch:** `NT_B04`  
**Scope:** `json/nt/LUK/ch_07.json` through `ch_12.json` (`323` verses across 6 chapters; `3` poetry verses: `11:2–4`).  
**Note on Verse Count:** SR-GNT Luke 7–12 contains `323` verses (`50 + 56 + 62 + 42 + 54 + 59`), including Luke `9:55–56` in their shorter Alexandrian forms.  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_07.json`–`ch_12.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `07a4d823aa823ac3433d305ff78e660dd4ab9bd89906952f5ec28d1af3a4ac4c` |
| **After** | `07a4d823aa823ac3433d305ff78e660dd4ab9bd89906952f5ec28d1af3a4ac4c` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta vs. Before | Delta vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LUK 7** | 50 | 1,155 | 1,267 | **1,026** | −241 (−19.0%) | −129 | 7 → **0** | 12 → **0** | 4 → **0** |
| **LUK 8** | 56 | 1,357 | 1,508 | **1,163** | −345 (−22.9%) | −194 | 10 → **0** | 8 → **0** | 4 → **0** |
| **LUK 9** | 62 | 1,377 | 1,485 | **1,183** | −302 (−20.3%) | −194 | 4 → **0** | 10 → **0** | 4 → **0** |
| **LUK 10** | 42 | 929 | 1,077 | **834** | −243 (−22.6%) | −95 | 3 → **0** | 6 → **0** | 4 → **0** |
| **LUK 11** | 54 | 1,276 | 1,348 | **1,076** | −272 (−20.2%) | −200 | 8 → **0** | 6 → **0** | 6 → **0** |
| **LUK 12** | 59 | 1,342 | 1,467 | **1,085** | −382 (−26.0%) | −257 | 5 → **0** | 20 → **0** | 4 → **0** |
| **TOTAL** | **323** | **7,436** | **8,152** | **6,367** | **−1,785 (−21.9%)** | **−1,069** | **37 → 0** | **62 → 0** | **26 → 0** |

- **ODV vs. OLV shift:** From **+716 words bloated** above OLV to **−1,069 words tighter** (−14.4%) than OLV.
- **Word-to-Greek ratio range (all 323 verses):** `0.69` (`7:4`, `11/16`) to `2.00` (`11:25`, `12/6`) — well inside `[0.65, 2.85]`.
- **Sentences `>=28` words:** Only 2 total (`7:20` at 30w; `10:27` verbatim Shema at 30w); **0** sentences `>=32` words.

---

## 3. Notable Before / After Samples

- **Luke 7:6–8 (Splitting long sentence, trimming padding, adding natural dialogue contractions):**
  - *Before (7:6):* So Jesus set out with them. When he was almost at the house, the centurion sent friends out to meet him with this message: ‘Lord, please do not put yourself to any trouble, for I do not deserve to have you step under my roof.
  - *After (7:6):* So Jesus went with them. He was not far from the house when the centurion sent friends to say, ‘Lord, don’t trouble yourself. I don’t deserve to have you under my roof.
- **Luke 7:39 (Splitting 40-word sentence & removing em-dash):**
  - *Before:* Watching all this, the Pharisee who had invited Jesus thought to himself, ‘If this man were really a prophet, he would immediately know who this woman touching him is and what kind of life she leads—she is a notorious sinner!’
  - *After:* Seeing this, the Pharisee who had invited him thought, ‘If this man were a prophet, he’d know who’s touching him and what kind of woman she is. She’s a sinner!’
- **Luke 8:10 (Splitting 46-word sentence, preserving dignified Isa 6:9 OT quote):**
  - *Before:* Jesus replied, ‘God has granted you insight into the hidden truths of the kingdom of God, whereas to outsiders these things are spoken in parables, so that “though they look, they will not truly see, and though they hear, they will not grasp what it means.”
  - *After:* He said, ‘God has given you insight into the secrets of the kingdom of God. To the rest I speak in parables, so that “seeing, they may not see, and hearing, they may not understand.”
- **Luke 9:2, 9:11, 9:44, 9:51 (Glossary & Greek accuracy tightening):**
  - `9:2`: Changed `God’s reign` → `the kingdom of God` (consistent with glossary and Luke’s usage).
  - `9:44`: Changed `be betrayed into human hands` → `be handed over into human hands` (`παραδίδοσθαι`).
  - `9:51`: Removed added `to heaven` (`τῆς ἀναλήμψεως αὐτοῦ` → `to be taken up`).
- **Luke 11:2–4 (Lord’s Prayer — exact poetic lineation parity, glossary `kingdom`, dignified uncontracted cadence):**
  - *After (`11:2`, 3 `\n`):* `Jesus told them, ‘When you pray, say:\n“Father,\nmay your name be kept holy,\nmay your kingdom come.`
  - *After (`11:3`, 1 `\n`):* `Give us each day\nthe bread we need.`
  - *After (`11:4`, 2 `\n`):* `Forgive us our sins,\nas we forgive everyone who owes us,\nand do not lead us into testing.”’`
- **Luke 12:58 (Splitting 52-word sentence & removing em-dash):**
  - *Before:* When you are walking to court with someone pressing a claim against you, make every effort along the road to reach a settlement with them—otherwise they may haul you before the judge, the judge will turn you over to the court bailiff, and the bailiff will lock you up in debtor’s prison.
  - *After:* As you go to court with your accuser, try hard along the way to settle. Otherwise they may drag you to the judge. The judge will hand you to the officer, and the officer will throw you in prison.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Luke 7:47** | her many sins have been forgiven. That’s why she’s shown great love. | `ὅτι ἠγάπησεν πολύ` | her many sins have been forgiven, because she has shown great love | Evidential vs. causal `ὅτι`. Given the moneylender parable (`7:41–43`), ODV reads `ὅτι` evidentially (love as proof of prior forgiveness), not as the meritorious cause. |
| **Luke 9:44** | be handed over into human hands | `παραδίδοσθαι εἰς χεῖρας ἀνθρώπων` | be betrayed into human hands | `παραδίδωμι` spans “hand over,” “deliver up,” and “betray.” “Handed over” captures both Judas’s betrayal and God’s sovereign surrender. |
| **Luke 10:1, 17** | seventy-two | `ἑβδομήκοντα δύο` | seventy | Early textual variant: P75, B, D, and SR-GNT read `seventy-two` (echoing the 72 nations of Gen 10 LXX), whereas 𝔐/Byzantine and ℵ A W read `seventy` (echoing Exod 24 / Num 11). |
| **Luke 10:34** | his own donkey | `τὸ ἴδιον κτῆνος` | his own mount / pack animal | `κτῆνος` denotes a beast of burden without specifying species; “donkey” conveys the vivid first-century image naturally in ODV while `OLV` keeps “mount.” |
| **Luke 11:3** | the bread we need | `τὸν ἄρτον ἡμῶν τὸν ἐπιούσιον` | our daily bread / our bread for the coming day | Rare adjective `ἐπιούσιος` may mean “for the coming day,” “necessary for existence,” or “daily.” ODV harmonizes cleanly with Matt 6:11 while `OLV` preserves “for the coming day.” |
| **Luke 11:8** | shameless persistence | `τὴν ἀναίδειαν αὐτοῦ` | shameless boldness / his desire to avoid shame | Lexically `ἀναίδεια` is “shamelessness/audacity.” Debate turns on whether it refers to the knocking neighbor’s persistent boldness or the sleeper’s concern for village honor. |
| **Luke 11:34** | healthy / bad | `ἁπλοῦς` / `πονηρός` | generous / stingy (or: sound / evil) | Semitic idiom of the “good eye” (generosity) vs. “evil eye” (envy/stinginess), alongside literal visual soundness. |
| **Luke 12:25** | add a single measure to your lifespan | `ἐπὶ τὴν ἡλικίαν αὐτοῦ προσθεῖναι πῆχυν` | add a single cubit to your height | `ἡλικία` spans “stature/height” and “lifespan,” while `πῆχυς` is literally a forearm’s length (~18 in.). Spatial metaphor applied to time (“lifespan”) suits the context of anxiety over survival. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("LUK", ch, src, tr)` plus structural, typographical, and glossary-lock checks across all 6 chapters:

```text
SHA-256 (all non-dynamic fields, LUK 7-12): 07a4d823aa823ac3433d305ff78e660dd4ab9bd89906952f5ec28d1af3a4ac4c
Ch 07: v=50 | OLV=1155 ODV=1026 (diff -129) | ;=0 —=0 | >=32w=0 | “/”=8/8 ‘/(’-ctr)=22/22 (diff=+0) | audit: errs=0 warns=0
Ch 08: v=56 | OLV=1357 ODV=1163 (diff -194) | ;=0 —=0 | >=32w=0 | “/”=1/1 ‘/(’-ctr)=22/22 (diff=+0) | audit: errs=0 warns=0
Ch 09: v=62 | OLV=1377 ODV=1183 (diff -194) | ;=0 —=0 | >=32w=0 | “/”=0/0 ‘/(’-ctr)=31/31 (diff=+0) | audit: errs=0 warns=0
Ch 10: v=42 | OLV=929 ODV=834 (diff -95) | ;=0 —=0 | >=32w=0 | “/”=6/6 ‘/(’-ctr)=17/17 (diff=+0) | audit: errs=0 warns=0
Ch 11: v=54 | OLV=1276 ODV=1076 (diff -200) | ;=0 —=0 | >=32w=0 | “/”=5/5 ‘/(’-ctr)=11/11 (diff=+0) | audit: errs=0 warns=0
Ch 12: v=59 | OLV=1342 ODV=1085 (diff -257) | ;=0 —=0 | >=32w=0 | “/”=6/6 ‘/(’-ctr)=10/10 (diff=+0) | audit: errs=0 warns=0
------------------------------------------------------------------------------------------
TOTAL: v=323 | OLV=7436 ODV=6367 (diff -1069) | ;=0 —=0 | >=32w=0 | ratio=0.69 [7:4 (11/16)] .. 2.00 [11:25 (12/6)]
CHECKS: errs=0 warns=0 | poetry=3/3 | ascii_q=0 single_br=0 md_ital=0 nfc_bad=0
TC FLAGS: []
Glossary lock mismatches: 0
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 6 chapters.
- **Poetry line counts (`\n`):** `3/3` `is_poetry: true` verses (`11:2–4`) match `literary` line count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Text-critical flags:** `0` `byzantine_only`/`omitted_both` verses in Luke 7–12; `[[...]]` unaffected.
- **Glossary locks:** `0` mismatches against `SYNOPTIC_ACTS_glossary.json` (`kingdom of God`, `Son of Man`, `Son of God`, `teachers of the Law`, `Messiah`, `Hades`, `Gehenna`, `I tell you the truth`, `brothers and sisters`, `impure spirit`, `Master` vs. `Teacher`, `hypocrites`, `tax collectors`, `sinners`, `sanctuary`, `Holy Spirit`, `Satan` vs. `devil`, `tormented by demons`).
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions in spoken dialogue; `0` non-possessive contractions in narrative prose; dignified uncontracted cadence preserved in OT quotes (`7:27`, `8:10`, `10:27`), prayers (`10:21`), Wisdom oracle (`11:49–51`), and the Lord’s Prayer (`11:2–4`).
