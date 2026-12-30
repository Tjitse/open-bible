# Matthew 1–7 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/MAT/ch_01.json` through `ch_07.json` (`201` verses across 7 chapters; `23` poetry verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_07.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `d42444d0ffdda681fa2bd8db319d5b0c248e986853ea68530c6e0c96aba0d0e5` |
| **After** | `d42444d0ffdda681fa2bd8db319d5b0c248e986853ea68530c6e0c96aba0d0e5` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **MAT 1** | 25 | 451 | 560 | **471** | −89 (−15.9%) | 37 → **0** | 1 → **0** | 2 → **0** |
| **MAT 2** | 23 | 584 | 620 | **540** | −80 (−12.9%) | 2 → **0** | 1 → **0** | 1 → **0** |
| **MAT 3** | 17 | 395 | 403 | **361** | −42 (−10.4%) | 2 → **0** | 2 → **0** | 0 → **0** |
| **MAT 4** | 25 | 524 | 560 | **481** | −79 (−14.1%) | 0 → **0** | 7 → **0** | 3 → **0** |
| **MAT 5** | 48 | 1,079 | 1,223 | **983** | −240 (−19.6%) | 10 → **0** | 4 → **0** | 6 → **0** |
| **MAT 6** | 34 | 805 | 856 | **701** | −155 (−18.1%) | 3 → **0** | 6 → **0** | 2 → **0** |
| **MAT 7** | 29 | 642 | 673 | **556** | −117 (−17.4%) | 5 → **0** | 5 → **0** | 2 → **0** |
| **TOTAL** | **201** | **4,480** | **4,895** | **4,093** | **−802 (−16.4%)** | **59 → 0** | **26 → 0** | **16 → 0** |

- **ODV vs. OLV shift:** From **+415 words bloated** above OLV to **−387 words tighter** than OLV.
- **Word-to-Greek ratio range (all 201 verses):** `0.75` (`5:2`, `6:21`) to `2.00` (`5:7`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Matt 1:2 (Genealogy punctuation & cadence):**
  - *Before:* Abraham became the father of Isaac; Isaac became the father of Jacob; Jacob became the father of Judah and his brothers;
  - *After:* Abraham was the father of Isaac, Isaac of Jacob, and Jacob of Judah and his brothers.
- **Matt 1:19–20 (Modernizing stiff idiom & splitting 49-word sentence):**
  - *Before (1:19):* Because her husband Joseph was an upright man who did not want to subject her to public disgrace, he made up his mind to end the marriage quietly.
  - *After (1:19):* Her husband Joseph was a righteous man and did not want to shame her publicly, so he decided to divorce her quietly.
  - *Before (1:20):* While he was still turning this over in his mind, suddenly an angel of the Lord appeared to him in a dream and said, ‘Joseph, son of David, do not be afraid to take Mary as your wife, because the child conceived within her comes from the Holy Spirit.
  - *After (1:20):* While he thought this over, an angel of the Lord suddenly appeared to him in a dream. ‘Joseph, son of David,’ the angel said, ‘don’t be afraid to take Mary as your wife. The child conceived in her is from the Holy Spirit.
- **Matt 1:25 (Natural phrasing):**
  - *Before:* yet he did not have marital relations with her until she gave birth to a son, and Joseph named him Jesus.
  - *After:* But he did not sleep with her until she gave birth to a son. Then Joseph named him Jesus.
- **Matt 5:1–3, 6, 8 (Sermon opening & Beatitudes — exact poetic lineation preserved):**
  - *Before (5:1–2):* When Jesus saw the vast crowds, he climbed up the mountainside and sat down to teach; his disciples gathered around him. / Then he broke the silence and began teaching them:
  - *After (5:1–2):* When Jesus saw the crowds, he went up on a mountainside and sat down. His disciples came to him, / and he began to teach them:
  - *Before (5:3):* ‘Deeply favored are those who know their spiritual poverty,\nfor the kingdom of heaven belongs to them.
  - *After (5:3):* ‘Blessed are those who recognize their spiritual need,\nfor the kingdom of heaven is theirs.
  - *Before (5:6):* Deeply favored are those who ache with hunger and thirst for God’s righteousness,\nfor God will completely satisfy their longing.
  - *After (5:6):* Blessed are those who hunger and thirst for righteousness,\nfor God will satisfy them.
  - *Before (5:8):* Deeply favored are those whose hearts are undivided and clean,\nfor they themselves will see God.
  - *After (5:8):* Blessed are those with pure hearts,\nfor they will see God.
- **Matt 5:22 (Splitting 53-word multi-clause sentence):**
  - *Before:* But I tell you that anyone who nurses anger against a brother or sister will answer to the court of judgment; anyone who spits out the insult, “Raca—you empty-head!” will stand accused before the high council; and anyone who curses another, “You worthless fool!” stands in danger of the fiery judgment of Gehenna.
  - *After:* But I tell you, anyone who is angry with a brother or sister will face judgment. Anyone who insults a brother or sister with “Raca!” will answer to the high council. And anyone who says, “You fool!” is in danger of the fire of Gehenna.
- **Matt 6:9–13 (Lord’s Prayer — concise, prayable, SR-GNT faithful, exact poetic line count):**
  - *After:*
    - `6:9`: So this is how you should pray:\n“Our Father in heaven,\nmay your name be kept holy.
    - `6:10`: May your kingdom come,\nmay your will be done,\non earth just as in heaven.
    - `6:11`: Give us today the bread we need.
    - `6:12`: And forgive us our debts,\njust as we have forgiven those who owe us.
    - `6:13`: And do not lead us into testing,\nbut rescue us from the evil one.”
- **Matt 6:25 & 6:32 (Removing em-dash chains, `For ` opener, and `every single` padding):**
  - *Before (6:25):* That is why I tell you: stop worrying about your life—what you will eat or drink—or about your body—what clothes you will wear. Surely life is worth far more than food, and the body far more than clothing!
  - *After (6:25):* That’s why I tell you: don’t worry about your life, what you’ll eat or drink, or about your body, what you’ll wear. Isn’t life more than food, and the body more than clothes?
  - *Before (6:32):* For pagans chase relentlessly after all these things, but your heavenly Father already knows that you need every single one of them.
  - *After (6:32):* Pagans chase after all these things, and your heavenly Father knows you need them all.
- **Matt 7:24–27 (Removing `Therefore`, em-dashes, and padded modifiers):**
  - *Before (7:24):* Therefore, everyone who hears these words of mine and actually puts them into practice is like a sensible builder who constructed his house on solid bedrock.
  - *After (7:24):* So everyone who hears these words of mine and acts on them is like a wise builder who put his house on solid rock.

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("MAT", ch, src, tr)` plus structural/typographical checks across all 7 chapters:

```text
SHA256 BEFORE: d42444d0ffdda681fa2bd8db319d5b0c248e986853ea68530c6e0c96aba0d0e5
SHA256 AFTER : d42444d0ffdda681fa2bd8db319d5b0c248e986853ea68530c6e0c96aba0d0e5
SHA256 VERIFICATION: 100% IDENTICAL!
Ch 1: ODV 471w vs OLV 451w (diff +20) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 2: ODV 540w vs OLV 584w (diff -44) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 3: ODV 361w vs OLV 395w (diff -34) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 4: ODV 481w vs OLV 524w (diff -43) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 5: ODV 983w vs OLV 1079w (diff -96) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 6: ODV 701w vs OLV 805w (diff -104) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
Ch 7: ODV 556w vs OLV 642w (diff -86) | ;=0 —=0 | >=32w=0 | audit: errs=0 warns=0
TOTAL: ODV 4093w vs OLV 4480w (diff -387) | ;=0 —=0 | >=32w=0

ALL CHECKS PASSED WITH ZERO ISSUES!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Poetry line counts (`\n`):** 23/23 `is_poetry: true` verses match `literary` line count exactly.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All `SYNOPTIC_ACTS_glossary.json` locks (`kingdom of heaven`, `Son of God`, `teachers of the Law`, `Messiah`, `I tell you the truth`, `brothers and sisters`, `temple courts`, `Gehenna`, `Satan` vs. `devil`, `hypocrites`, `tax collectors`, `righteousness`, `fulfill`, `authority`, `miracles`, etc.) verified 100% intact.
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions throughout spoken prose dialogue; zero contractions in narrative prose; reverent uncontracted cadence preserved in poetry/Lord’s Prayer.
