# Batch B23: 1 John, 2 John, 3 John, and Jude (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/{1JN,2JN,3JN,JUD}\ch_*.json` (`158` verses across 8 chapters; `3` poetry verses in `1JN 2:12–14`).  
**Preservation Guarantee:** **ONLY** the top-level `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (all 8 chapter files, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `e0adb5047883bbd026124a744e6d8a95193e15e602f500c7db961874d31ba37a` |
| **After** | `e0adb5047883bbd026124a744e6d8a95193e15e602f500c7db961874d31ba37a` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (vs. ODV Before) | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1JN 1** | 10 | 256 | 283 | **218** | −65 (−23.0%) | 0 → **0** | 4 → **0** | 3 → **0** |
| **1JN 2** | 29 | 782 | 838 | **619** | −219 (−26.1%) | 2 → **0** | 10 → **0** | 5 → **0** |
| **1JN 3** | 24 | 587 | 637 | **485** | −152 (−23.9%) | 2 → **0** | 4 → **0** | 3 → **0** |
| **1JN 4** | 21 | 526 | 591 | **444** | −147 (−24.9%) | 6 → **0** | 2 → **0** | 2 → **0** |
| **1JN 5** | 21 | 520 | 527 | **410** | −117 (−22.2%) | 3 → **0** | 8 → **0** | 3 → **0** |
| **2JN 1** | 13 | 316 | 334 | **255** | −79 (−23.7%) | 1 → **0** | 5 → **0** | 2 → **0** |
| **3JN 1** | 15 | 333 | 377 | **270** | −107 (−28.4%) | 2 → **0** | 5 → **0** | 1 → **0** |
| **JUD 1** | 25 | 605 | 729 | **513** | −216 (−29.6%) | 5 → **0** | 10 → **0** | 8 → **0** |
| **TOTAL** | **158** | **3,925** | **4,316** | **3,214** | **−1,102 (−25.5%)** | **21 → 0** | **48 → 0** | **27 → 0** |

- **ODV vs. OLV shift:** From **+391 words bloated** above OLV to **−711 words tighter** (`−18.1%`) than OLV.
- **Word-to-Greek ratio range (all 158 verses):** `0.67` (`1JN 3:4`, 10/15) to `1.87` (`1JN 2:13`, 28/15) — strictly inside `[0.65, 2.85]`.
- **Typo fixed:** `1JN 1:8` previously contained the grammatical error *“we are have no sin”*; corrected to *“If we claim we have no sin, we fool ourselves, and the truth isn’t in us.”*
- **Poetry lineation restored:** `1JN 2:12–14` (`is_poetry: true`) previously lacked `\n` line breaks in `dynamic`; restored exact line counts matching `literary` (`1`, `3`, and `7` line breaks respectively).

---

## 3. Notable Before / After Samples

- **1 John 1:1 (Removing em-dashes, bloat, and splitting 42-word sentence):**
  - *Before:* We are proclaiming what existed from the very beginning—what we have heard with our ears, seen with our own eyes, beheld up close, and touched with our own hands—all concerning the Word who is true life.
  - *After:* This Word of life existed from the beginning. We have heard him, seen him with our eyes, looked at him closely, and touched him with our hands.
- **1 John 1:8 (Typo fix + crisp cadence):**
  - *Before:* If we claim that we are have no sin in us, we are only fooling ourselves, and the truth has no place in us.
  - *After:* If we claim we have no sin, we fool ourselves, and the truth isn’t in us.
- **1 John 2:13 (Poetry `\n` restoration, dignified uncontracted cadence):**
  - *Before:* I am writing to you, fathers, because you have come to know the One who existed from the beginning. I am writing to you, young men, because you have overcome the evil one.
  - *After:* I am writing to you, fathers,\nbecause you know the One from the beginning.\nI am writing to you, young men,\nbecause you have overcome the evil one.
- **1 John 3:9 (Present-tense habitual sin precision, semicolon removed):**
  - *Before:* Anyone who has been born of God refuses to live a life of sin, because God’s own life-giving seed remains within them; they cannot persist in sinning, because they have been born of God.
  - *After:* No one born of God keeps practicing sin, because God’s seed remains in them. They can’t keep sinning, because they’ve been born of God.
- **1 John 5:20 (Solemn Christological declaration kept uncontracted, em-dash removed):**
  - *Before:* And we know that the Son of God has come and has opened our minds to truly know the One who is true and genuine—and we dwell in that True One, by dwelling in his Son, Jesus Christ. He is the true God and eternal life!
  - *After:* We know the Son of God has come and given us understanding to know the True One. We are in the True One, in his Son, Jesus Christ. He is the true God and eternal life.
- **2 John 1:13 (Removing interpretive addition *“church”*):**
  - *Before:* The children of your chosen sister church send you their warm greetings.
  - *After:* Your chosen sister’s children send their greetings.
- **3 John 1:10 (Splitting long sentence, trimming padding):**
  - *Before:* Because of this, if I come I will confront him openly about everything he is doing—slandering us with vicious, empty talk. And as if that were not enough, he refuses to welcome the traveling brothers himself, blocks anyone else who wants to welcome them, and even throws those who try out of the church!
  - *After:* So if I come, I’ll expose what he’s doing: spreading malicious nonsense against us. Worse, he won’t welcome our brothers and sisters, stops those who want to, and throws them out of the church.
- **Jude 12 (Glossary lock *“fellowship meals”*, splitting 43-word multi-clause run-on):**
  - *Before:* These people are dangerous submerged reefs lurking in your fellowship meals, dining brazenly alongside you while caring only to feed themselves. They are rainless clouds blown past by the wind, and autumn trees with not a single piece of fruit—doubly dead and torn up by the roots;
  - *After:* They’re hidden reefs at your fellowship meals, feasting fearlessly and feeding only themselves. They’re dry clouds blown past by winds, barren autumn trees, twice dead and uprooted.
- **Jude 24–25 (Doxology kept dignified, uncontracted, crisp under 32w per verse):**
  - *Before:* Now all praise to the one who has the power to keep you from stumbling and to stand you faultless and overflowing with joy right before his glorious presence— / to the one and only God our Savior, through Jesus Christ our Lord, belong all glory, majesty, power, and authority, before time ever began, right now, and throughout all eternity. Amen!
  - *After:* Now to the one who can keep you from stumbling and stand you faultless, with great joy, before his glorious presence, / to the only God our Savior, through Jesus Christ our Lord, be glory, majesty, might, and authority before every age, now, and for all ages. Amen!

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **1JN 2:2** (cf. 4:10) | `the atoning sacrifice` | `ἱλασμός` | `propitiation` / `expiation` / `atoning sacrifice that satisfies God’s righteous wrath` | Classic lexical debate: `propitiation` highlights appeasing divine wrath against sin, while `expiation` emphasizes cleansing/canceling sin’s guilt. `atoning sacrifice` holds both dimensions transparently for modern readers. |
| **1JN 3:6, 9** (cf. 5:18) | `keeps on sinning` / `keeps practicing sin` | `οὐχ ἁμαρτάνει` / `ἁμαρτίαν οὐ ποιεῖ` | `does not sin` / `does not commit sin` (literal punctual sense) | Present-tense verbs and participles (`ἁμαρτάνων`, `ποιῶν`) are widely read as iterative/habitual aspect, harmonized with `1JN 1:8–2:1`. A stricter view sees ideal/eschatological incompatibility between divine birth and sin without restricting aspect solely to habit. |
| **1JN 5:7–8** | `There are three who testify: / the Spirit, the water, and the blood, and all three agree as one.` | `Ὅτι τρεῖς εἰσιν οἱ μαρτυροῦντες: τὸ Πνεῦμα, καὶ τὸ ὕδωρ, καὶ τὸ αἷμα...` | TR/Vulgate *Comma Johanneum*: `[[in heaven: the Father, the Word, and the Holy Spirit... on earth]]` | Absent from SR-GNT, all early Greek manuscripts prior to the 14th–16th centuries, and `byzantine_text` in this corpus (`byzantine_only: false`). No `[[...]]` bracket needed in SR-GNT base text. |
| **1JN 5:16** | `a sin not leading to death` / `a sin leading to death` | `ἁμαρτία μὴ πρὸς θάνατον` / `ἁμαρτία πρὸς θάνατον` | `a sin that does not result in physical death` / `a mortal sin` / `apostasy leading to eternal death` | John does not specify whether `θάνατος` denotes covenantal/eternal spiritual death (e.g., deliberate Christological apostasy, cf. 2:19, 22) or God-imposed physical death (cf. 1 Cor 11:30). Keeping `leading to death` preserves the Greek’s deliberate restraint. |
| **1JN 5:18** | `The One born of God protects them` | `ὁ γεννηθεὶς ἐκ τοῦ Θεοῦ τηρεῖ αὐτόν` | `the one born of God keeps himself` (reflexive `αὑτόν` variant) | SR-GNT reads `αὐτόν` with aorist participle `ὁ γεννηθείς` referring to Christ, contrasted with the believer’s perfect participle `ὁ γεγεννημένος`. Some manuscripts read reflexive `αὑτόν` (“keeps himself safe”). |
| **1JN 5:20** | `We are in the True One, in his Son, Jesus Christ. He is the true God and eternal life.` | `Οὗτός ἐστιν ὁ ἀληθινὸς Θεὸς καὶ ζωὴ αἰώνιος.` | `This [Jesus Christ / the Father] is the true God and eternal life.` | Demonstrative `οὗτος` grammatically sits nearest to `Ἰησοῦ Χριστῷ`, strongly supporting Christological reference, though some commentators argue `οὗτος` reaches back to `τῷ Ἀληθινῷ` (the Father). Keeping `He` preserves the exact Greek ambiguity faithfully. |
| **2JN 1:1** (cf. v. 13) | `to the chosen lady and her children` / `Your chosen sister’s children` | `ἐκλεκτῇ κυρίᾳ` / `τῆς ἀδελφῆς σου τῆς ἐκλεκτῆς` | `to the chosen church and its members` (interpretive metaphor) | Most scholars view `chosen lady` and `chosen sister` as personifications for local congregations, though a minority reads them as actual Christian women. ODV keeps the literal metaphor without inserting `church`. |
| **JUD 5** | `Jesus saved a people from Egypt` | `Ἰησοῦς λαὸν ἐκ γῆς Αἰγύπτου σώσας` | `the Lord` (`ὁ κύριος`, Byzantine/TR) / `God` (`θεός`, some minuscules) / `Joshua` | SR-GNT follows the strong early external witness (`P72`, `A`, `B`) reading `Ἰησοῦς` (Jesus), creating a striking pre-incarnate Christological claim; Byzantine reads `ὁ κύριος` (“the Lord”). |
| **JUD 7** | `pursuing other flesh` | `ἀπελθοῦσαι ὀπίσω σαρκὸς ἑτέρας` | `strange flesh` / `unnatural sexual desire` / `angelic flesh` | Literally “having gone after other/different flesh.” In context of v. 6 (rebellious angels) and Gen 19:5 (men demanding angelic visitors), `other flesh` preserves both the human-angelic boundary-crossing nuance and broader sexual-immorality readings without over-specifying. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter(book, ch, src, tr)` plus full structural, typography, poetry, and SHA-256 checks across all 8 chapters:

```text
1JN 1: v=10 | OLV=256 | ODV=218 (vs OLV -38) | ;=0 | —=0 | >=32w=0 | q=(‘0/’0 “0/”0) | audit=(errs=0, warns=0)
1JN 2: v=29 | OLV=782 | ODV=619 (vs OLV -163) | ;=0 | —=0 | >=32w=0 | q=(‘1/’1 “0/”0) | audit=(errs=0, warns=0)
1JN 3: v=24 | OLV=587 | ODV=485 (vs OLV -102) | ;=0 | —=0 | >=32w=0 | q=(‘0/’0 “0/”0) | audit=(errs=0, warns=0)
1JN 4: v=21 | OLV=526 | ODV=444 (vs OLV -82) | ;=0 | —=0 | >=32w=0 | q=(‘1/’1 “0/”0) | audit=(errs=0, warns=0)
1JN 5: v=21 | OLV=520 | ODV=410 (vs OLV -110) | ;=0 | —=0 | >=32w=0 | q=(‘0/’0 “0/”0) | audit=(errs=0, warns=0)
2JN 1: v=13 | OLV=316 | ODV=255 (vs OLV -61) | ;=0 | —=0 | >=32w=0 | q=(‘0/’0 “0/”0) | audit=(errs=0, warns=0)
3JN 1: v=15 | OLV=333 | ODV=270 (vs OLV -63) | ;=0 | —=0 | >=32w=0 | q=(‘0/’0 “0/”0) | audit=(errs=0, warns=0)
JUD 1: v=25 | OLV=605 | ODV=513 (vs OLV -92) | ;=0 | —=0 | >=32w=0 | q=(‘3/’3 “0/”0) | audit=(errs=0, warns=0)

TOTAL: v=158 | OLV=3925 | ODV=3214 (vs OLV -711) | ;=0 | —=0 | >=32w=0 | poetry=3/3
RATIO RANGE: 0.67 [1JN 3:4 (10/15)] to 1.87 [1JN 2:13 (28/15)]
SHA256 BEFORE: e0adb5047883bbd026124a744e6d8a95193e15e602f500c7db961874d31ba37a
SHA256 AFTER : e0adb5047883bbd026124a744e6d8a95193e15e602f500c7db961874d31ba37a
SHA256 MATCH : True
ISSUES (0): []
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Poetry line counts (`\n`):** `3/3` `is_poetry: true` verses (`1JN 2:12–14`) match `literary` line count exactly.
- **Text-critical brackets:** `0` verses flagged `byzantine_only` or `omitted_both` across all 158 verses (`1JN 5:7–8` SR-GNT contains no Comma Johanneum); `0` single brackets `[...]`.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks & doctrinal precision:** All `GENERAL_glossary.json` locks (`servant`, `brother` singular for Jude vs. `brothers and sisters` inclusive for congregational `ἀδελφοί`, `the faith`, `God’s holy people`, `ungodly`/`godless`, `grace`, `angelic majesties` for `δόξας`, `slanderous judgment`, `fellowship meals` for `ἀγάπαις`, `keep`/`kept` echoes in Jude 1/6/13/21, `evil desires`, `most holy faith`, `mercy`, `eternal life`) and Johannine locks (`Word of life`, `Advocate`, `atoning sacrifice` for `ἱλασμός`, `true light`, `one and only Son`, `children of God`, present-tense habitual sin in `1JN 3:6–9` & `5:18`, `Ἰησοῦς` in `JUD 5`, `σαρκὸς ἑτέρας` in `JUD 7`) verified intact.
- **Contractions & solemn register:** Restrained curly-apostrophe (`’`) contractions applied in warm pastoral prose; `1JN 1:5`, `1JN 2:12–14` (poetry), `1JN 4:8`, `1JN 4:16`, `1JN 5:20`, `JUD 9`, `JUD 14–15` (Enoch), `JUD 18`, and `JUD 24–25` (doxology) preserved uncontracted and dignified.
