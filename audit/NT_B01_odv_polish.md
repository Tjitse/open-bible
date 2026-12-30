# Batch B01: Mark 1–8 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/MRK/ch_01.json` through `ch_08.json` (`323` verses present in SR-GNT/file set across 8 chapters: `322` SR-GNT verses + `1` Byzantine-only verse [`MRK 7:16`]; `3` poetry verses [`1:2`, `1:3`, `4:12`]).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged, and original UTF-8 / CRLF / trailing-newline formatting was preserved.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_08.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `9e6d1f2dcedd06d7b77e237f2738e1b1d6ec58f01458e159c5aedebb058235ad` |
| **After** | `9e6d1f2dcedd06d7b77e237f2738e1b1d6ec58f01458e159c5aedebb058235ad` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **MRK 1** | 45 | 896 | 950 | **789** | −161 (−16.9%) | 1 → **0** | 4 → **0** | 0 → **0** |
| **MRK 2** | 28 | 666 | 713 | **573** | −140 (−19.6%) | 1 → **0** | 6 → **0** | 4 → **0** |
| **MRK 3** | 35 | 644 | 736 | **573** | −163 (−22.1%) | 2 → **0** | 6 → **0** | 0 → **0** |
| **MRK 4** | 41 | 864 | 939 | **728** | −211 (−22.5%) | 3 → **0** | 6 → **0** | 3 → **0** |
| **MRK 5** | 43 | 896 | 924 | **755** | −169 (−18.3%) | 3 → **0** | 11 → **0** | 2 → **0** |
| **MRK 6** | 56 | 1,237 | 1,266 | **1,022** | −244 (−19.3%) | 0 → **0** | 12 → **0** | 0 → **0** |
| **MRK 7** | 37 | 754 | 808 | **615** | −193 (−23.9%) | 4 → **0** | 8 → **0** | 2 → **0** |
| **MRK 8** | 38 | 800 | 833 | **677** | −156 (−18.7%) | 3 → **0** | 3 → **0** | 2 → **0** |
| **TOTAL** | **323** | **6,757** | **7,169** | **5,732** | **−1,437 (−20.0%)** | **17 → 0** | **56 → 0** | **13 → 0** |

- **ODV vs. OLV shift:** From **+412 words bloated** above OLV to **−1,025 words tighter** than OLV (tighter on every single chapter).
- **Word-to-Greek ratio range (all 322 SR-GNT verses):** `0.67` (`4:31`) to `2.40` (`3:30`) — strictly inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Mark 1:1 (Removing padding & restoring compound-name glossary lock `Jesus Christ`):**
  - *Before:* This marks the opening of the good news concerning Jesus the Messiah, Son of God.
  - *After:* The beginning of the good news about Jesus Christ, Son of God.
- **Mark 1:3 (Poetry lineation preserved, semicolon removed, faithful to `τὰς τρίβους αὐτοῦ`):**
  - *Before:* ‘A voice shouts out in the wilderness:\n“Clear the road for the Lord’s arrival;\nstraighten every path before him!”’
  - *After:* ‘A voice shouts in the wilderness:\n“Prepare the road for the Lord,\nmake his paths straight.”’
- **Mark 1:15 (Tighter cadence, locked `kingdom of God` & `fulfilled`):**
  - *Before:* He declared, ‘The appointed time is now fulfilled, and God’s reign is right at hand! Turn back to God in repentance and put your trust in this good news.’
  - *After:* He said, ‘The appointed time is fulfilled, and the kingdom of God is near. Repent and believe the good news.’
- **Mark 1:22 & 1:25 (Reverent modern tone without slang or em-dash):**
  - *Before (1:22):* The listeners were blown away by his teaching, because he spoke with real, firsthand authority—not like the teachers of the Law.
  - *After (1:22):* The people were amazed at his teaching. He taught them as one with real authority, not like the teachers of the Law.
  - *Before (1:25):* Jesus sternly commanded the spirit, ‘Shut your mouth and come out of him!’
  - *After (1:25):* Jesus rebuked it: ‘Be quiet, and come out of him!’
- **Mark 2:24 & 2:28 (Greek accuracy without added `Law`, removing `Therefore,`):**
  - *Before (2:24):* The Pharisees challenged him, ‘Look at what your disciples are doing! Why are they breaking the Law on the Sabbath?’
  - *After (2:24):* The Pharisees said to him, ‘Look, why are they doing what isn’t allowed on the Sabbath?’
  - *Before (2:28):* Therefore, the Son of Man is Lord even over the Sabbath.’
  - *After (2:28):* So the Son of Man is Lord even of the Sabbath.’
- **Mark 4:12 (Exact 3-newline poetry parity preserved, zero em-dash):**
  - *Before:* so that, as Scripture warns:\n“They may look and look, yet never truly see;\nthey may listen and listen, yet never truly grasp it—\notherwise they might turn back to God and receive forgiveness.”’
  - *After:* so that\n“they may look and look, yet never see,\nand listen and listen, yet never understand,\nor else they might turn back and be forgiven.”’
- **Mark 5:8 & 5:36 (Smoothing `For ` opener and dialogue contractions):**
  - *Before (5:8):* He shouted this because Jesus had already been commanding him, ‘Come out of that man, you impure spirit!’
  - *After (5:8):* Jesus had been telling him, ‘Come out of this man, you impure spirit!’
  - *Before (5:36):* Ignoring what they had just reported, Jesus told the synagogue leader, ‘Don’t give in to fear—just keep trusting.’
  - *After (5:36):* Ignoring what they said, Jesus told the synagogue leader, ‘Don’t be afraid. Just keep believing.’
- **Mark 7:16 (Byzantine-only bracket lock preserved):**
  - *After:* `[[‘Anyone with ears to hear should listen.’]]`
- **Mark 8:38 (Splitting 34-word sentence cleanly):**
  - *Before:* If anyone is ashamed of me and my message in this unfaithful and sinful generation, the Son of Man will also be ashamed of them when he returns in his Father’s glory accompanied by the holy angels.’
  - *After:* Suppose someone’s ashamed of me and my words in this adulterous, sinful generation. When the Son of Man comes in his Father’s glory with the holy angels, he’ll be ashamed of them too.’

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **MRK 1:1** | `Jesus Christ, Son of God.` | `Ἰησοῦ Χριστοῦ, Υἱοῦ Θεοῦ` | Omit `Son of God` (or render `a Son of God`) | Famous text-critical variant: `Υἱοῦ Θεοῦ` is supported by B D W and SR-GNT (articular in A 𝔐), omitted in `ℵ* Θ 28` (possibly via homoioteleuton). |
| **MRK 1:41** | `Filled with deep compassion` | `σπλαγχνισθείς` | `Moved with anger` (`ὀργισθείς`) | Classic Western variant in Codex Bezae (D) and Old Latin; SR-GNT and `ℵ A B C 𝔐` read `σπλαγχνισθείς`, locked by the glossary. |
| **MRK 2:26** | `During the time of Abiathar the high priest` | `ἐπὶ Ἀβιαθὰρ ἀρχιερέως` | `In the passage about Abiathar the high priest` | 1 Sam 21 names Ahimelech (Abiathar’s father) as priest; temporal `during the time of` is the most direct grammar, though `in the section about` is a well-known interpretive option. |
| **MRK 4:12** | `so that … or else they might turn back and be forgiven` | `ἵνα … μήποτε ἐπιστρέψωσιν καὶ ἀφεθῇ αὐτοῖς` | `with the result that …` (ecbatic) | Translates the LXX sense of Isa 6:9–10. Telic `so that` preserves the Greek subjunctive `ἵνα`, whereas some read an ecbatic result or underlying Aramaic relative `d-`. |
| **MRK 5:36** | `Ignoring what they said` | `παρακούσας τὸν λόγον λαλούμενον` | `Overhearing what they said` | Lexical crux: `παρακούω` means either `pay no attention to / ignore` (classical & LXX) or `overhear incidentally` (preferred by several lexicons here; Byzantine reads `ἀκούσας`). |
| **MRK 6:3** | `the carpenter` | `ὁ τέκτων` | `the builder / craftsman / stonemason` | `τέκτων` covers woodworkers, joiners, masons, and general builders; `carpenter` follows traditional Synoptic convention while `craftsman` reflects the broader trade. |
| **MRK 7:3** | `ceremonially washing their hands` | `πυγμῇ νίψωνται τὰς χεῖρας` | `washing their hands up to the wrist / thoroughly` | Literally `with a fist` (exact handwashing gesture debated). Codex Sinaiticus (`ℵ`) reads `πυκνά` (`often / diligently`). |
| **MRK 7:19** | `(By saying this, Jesus declared all foods clean.)` | `Καθαρίζων πάντα τὰ βρώματα` | `which cleanses all foods` (Byzantine neuter `καθαρίζον`) | In SR-GNT (`ℵ A B`), masculine participle `καθαρίζων` refers back to Jesus (`λέγει` in v. 18) as Mark’s editorial aside; the Byzantine neuter describes bodily digestion. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("MRK", ch, src, tr)` plus structural, typographical, contraction, and glossary-lock checks across all 8 chapters:

```text
SHA256 BEFORE: 9e6d1f2dcedd06d7b77e237f2738e1b1d6ec58f01458e159c5aedebb058235ad
SHA256 AFTER : 9e6d1f2dcedd06d7b77e237f2738e1b1d6ec58f01458e159c5aedebb058235ad
SHA256 VERIFICATION: 100% IDENTICAL!

MRK 1: v=45 | OLV= 896 | ODV  950 ->  789 (-161, -16.9%, vs OLV -107) | ; 1->0 | — 4->0 | >=32w 0->0 | audit errs=0 warns=0
MRK 2: v=28 | OLV= 666 | ODV  713 ->  573 (-140, -19.6%, vs OLV  -93) | ; 1->0 | — 6->0 | >=32w 4->0 | audit errs=0 warns=0
MRK 3: v=35 | OLV= 644 | ODV  736 ->  573 (-163, -22.1%, vs OLV  -71) | ; 2->0 | — 6->0 | >=32w 0->0 | audit errs=0 warns=0
MRK 4: v=41 | OLV= 864 | ODV  939 ->  728 (-211, -22.5%, vs OLV -136) | ; 3->0 | — 6->0 | >=32w 3->0 | audit errs=0 warns=0
MRK 5: v=43 | OLV= 896 | ODV  924 ->  755 (-169, -18.3%, vs OLV -141) | ; 3->0 | — 11->0 | >=32w 2->0 | audit errs=0 warns=0
MRK 6: v=56 | OLV=1237 | ODV 1266 -> 1022 (-244, -19.3%, vs OLV -215) | ; 0->0 | — 12->0 | >=32w 0->0 | audit errs=0 warns=0
MRK 7: v=37 | OLV= 754 | ODV  808 ->  615 (-193, -23.9%, vs OLV -139) | ; 4->0 | — 8->0 | >=32w 2->0 | audit errs=0 warns=0
MRK 8: v=38 | OLV= 800 | ODV  833 ->  677 (-156, -18.7%, vs OLV -123) | ; 3->0 | — 3->0 | >=32w 2->0 | audit errs=0 warns=0
TOTAL: v=323 | OLV=6757 | ODV 7169 -> 5732 (-1437, -20.0%, vs OLV -1025) | ; 17->0 | — 56->0 | >=32w 13->0
Word/token ratio range: 0.67 (4:31) to 2.40 (3:30)
Poetry checked: 3 | Byzantine-only checked: 1
Glossary locks checked: 54 checked, 0 issues.

ALL CHECKS PASSED WITH ZERO ISSUES!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Poetry line counts (`\n`):** `3/3` `is_poetry: true` verses (`1:2`, `1:3`, `4:12`) match `literary` line count exactly.
- **Byzantine-only bracket lock:** `MRK 7:16` preserves `[[...]]` intact.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** `54/54` key `SYNOPTIC_ACTS_glossary.json` locks verified (`kingdom of God`, `Son of Man`, `Son of God`, `teachers of the Law`, `impure spirit`, `Holy Spirit`, `Satan`, `I tell you the truth`, `brothers and sisters` at `3:34`, `Jesus Christ` / `Messiah`, `apostles`, `tax collectors and sinners`, `Sabbath`, `parable`, `hypocrites`, `deep compassion`, `authority`, `miraculous sign`, `leading priests`, `plainly`, `cross`, `follow`, `good news`, `repent`, `fulfilled`, `proclaim`). Zero occurrences of forbidden terms (`kingdom of heaven`, `devil`, `hell`, `publican`, `scribe`).
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions throughout spoken prose dialogue; zero contractions in narrative prose; reverent uncontracted cadence preserved in poetry and OT citations (`1:2`, `1:3`, `4:12`, `7:6–7`, `7:10`, `8:18`).
