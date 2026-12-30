# Acts 22–28 (`ODV` / `dynamic`) Prose Polish Audit Report (Batch B13)

**Scope:** `json/nt/ACT/ch_22.json` through `ch_28.json` (`226` verses across 7 chapters; `2` poetry verses; `2` bracketed text-critical verses).  
**Preservation Guarantee:** **ONLY** the top-level `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_22.json`–`ch_28.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `a6fd56b248e65be64c925003a37f57f3c2199c8e2e11e641234b9fdb8e229509` |
| **After** | `a6fd56b248e65be64c925003a37f57f3c2199c8e2e11e641234b9fdb8e229509` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (vs. Before) | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT 22** | 30 | 744 | 756 | **630** | −126 (−16.7%) | −114 | 1 → **0** | 6 → **0** | 2 → **0** |
| **ACT 23** | 35 | 889 | 922 | **754** | −168 (−18.2%) | −135 | 1 → **0** | 2 → **0** | 4 → **0** |
| **ACT 24** | 27 | 625 | 674 | **527** | −147 (−21.8%) | −98 | 1 → **0\*** | 8 → **0** | 1 → **0** |
| **ACT 25** | 27 | 726 | 753 | **566** | −187 (−24.8%) | −160 | 0 → **0** | 5 → **0** | 1 → **0** |
| **ACT 26** | 32 | 800 | 819 | **654** | −165 (−20.1%) | −146 | 0 → **0** | 6 → **0** | 4 → **0** |
| **ACT 27** | 44 | 1,008 | 1,067 | **814** | −253 (−23.7%) | −194 | 3 → **0** | 9 → **0** | 4 → **0** |
| **ACT 28** | 31 | 791 | 818 | **655** | −163 (−19.9%) | −136 | 3 → **0** | 4 → **0** | 1 → **0** |
| **TOTAL** | **226** | **5,583** | **5,809** | **4,600** | **−1,209 (−20.8%)** | **−983** | **9 → 0\*** | **40 → 0** | **17 → 0** |

*\*Note on `;` in ACT 24:* `0` semicolons remain in translated prose; `1` verbatim semicolon remains inside the bracketed editorial marker at `ACT 24:7` (`[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text; see note.]]`).

- **ODV vs. OLV shift:** From **+226 words bloated** above OLV to **−983 words tighter** than OLV (every single chapter tighter than OLV by `98` to `194` words).
- **Word-to-Greek ratio range (all 224 Greek-tokenized verses):** `0.78` (`23:13`) to `1.83` (`27:13`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Acts 22:1, 3 (Cutting em-dash padding & breaking multi-clause speech):**
  - *Before (22:1):* ‘Fellow Israelites—brothers and fathers—please hear my defense before you now.’
  - *After (22:1):* ‘Brothers and fathers, listen to my defense before you now.’
  - *Before (22:3):* ‘I am a Jew, born in Tarsus of Cilicia, yet raised right here in this city. Trained at the feet of Gamaliel in the strict observance of our ancestral Law, I was just as passionately zealous for God as every one of you is today.’
  - *After (22:3):* ‘I am a Jew, born in Tarsus of Cilicia, but raised right here in this city. I was trained at the feet of Gamaliel in the strict observance of our ancestral Law. I was zealous for God, just as all of you are today.
- **Acts 22:30 (Splitting 41w sentence, removing `assemble`):**
  - *Before:* The next day, determined to get to the bottom of the Jewish accusations against Paul, the commander had him unchained and ordered the leading priests and the entire high council to assemble. Then he brought Paul down and placed him before them.
  - *After:* The next day, wanting to know why the Jews were accusing him, the commander unchained Paul. He ordered the leading priests and the whole high council to meet, then brought Paul down and placed him before them.
- **Acts 23:1, 6 (Removing over-interpretive padding & unifying `high council`):**
  - *Before (23:1):* Paul looked straight at the high council and declared, ‘Brothers, I have lived out my covenant duty before God with a completely clear conscience right up to this very day.’
  - *After (23:1):* Paul looked straight at the high council and said, ‘Brothers, I’ve lived before God with a clear conscience right up to today.’
  - *Before (23:6):* Realizing that half the council were Sadducees and the other half Pharisees, Paul shouted out before the Sanhedrin, ‘Brothers, I am a Pharisee, born of a family of Pharisees! I am standing trial here because of our hope in the resurrection of the dead!’
  - *After (23:6):* Knowing some of them were Sadducees and others Pharisees, Paul shouted in the high council, ‘Brothers, I’m a Pharisee, a son of Pharisees! I’m on trial because of the hope of the resurrection of the dead!’
- **Acts 24:14–15 (Eliminating four em-dashes while keeping `the Way`, `the Law`, `the Prophets`):**
  - *Before (24:14):* However, I do freely admit this to you: I worship the God of our ancestors as a follower of the Way—which they label a sect—believing everything laid down in the Law and written in the Prophets.
  - *After (24:14):* I do confess this to you: I worship the God of our ancestors according to the Way, which they call a sect. I believe everything in the Law and written in the Prophets.
- **Acts 26:16–18 (Splitting 43w sentence & keeping divine declaration dignified):**
  - *Before (26:18):* to open their eyes so that they turn from darkness into light and from Satan’s dominion back to God—so that they may receive forgiveness of sins and a rightful share among all who are made holy through faith in me.”
  - *After (26:18):* to open their eyes, so they turn from darkness to light and from Satan’s authority to God. Then they will receive forgiveness of sins and a place among those made holy by faith in me.”
- **Acts 27:20–21 (Tightening storm narrative & removing semicolon):**
  - *Before (27:20):* For many days neither the sun nor a single star appeared, while the fierce storm raged on without letup, until at last every last shred of hope that we would survive slipped away.
  - *After (27:20):* For days neither sun nor stars appeared, and the fierce storm raged on. At last all hope of survival slipped away.
- **Acts 28:26–27 (Restoring exact poetry `\n` parity: `28:27` fixed from 6 → 7 `\n`, removing `;` and `—`, preserving singular `heart`):**
  - *After (28:26):*
    ```text
    saying:
    “Go to this people and tell them:
    You will listen and listen, yet never understand.
    You will look and look, yet never see.
    ```
  - *After (28:27):*
    ```text
    This people’s heart has grown dull,
    their ears can barely hear,
    and they have shut their eyes.
    Otherwise they might see with their eyes,
    hear with their ears,
    understand with their heart,
    and turn back,
    and I would heal them.”
    ```

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **ACT 22:2; 26:14** | `Aramaic` | τῇ Ἑβραΐδι διαλέκτῳ | `the Hebrew language` | Literally ‘Hebrew dialect’; many NT scholars understand Luke to mean first-century Judean Aramaic, the vernacular of Jerusalem. OLV retains literal ‘Hebrew language’. |
| **ACT 23:1** | `lived before God` | πεπολίτευμαι τῷ Θεῷ | `lived as a citizen before God` / `conducted my life before God` | Verb πολιτεύομαι literally evokes civic/covenantal citizenship (cf. Phil 1:27). Trimmed prior interpretive padding ‘covenant duty’ while preserving faithful sense. |
| **ACT 23:23** | `spearmen` | δεξιολάβους | `light-armed troops` / `javelin throwers` / `bowmen` | Rare NT hapax (literally ‘right-hand-takers’ or ‘flank-holders’); military scholars debate whether these were spearmen, javelin throwers, or archers. |
| **ACT 26:28** | `Do you think you can persuade me so quickly to become a Christian?` | Ἐν ὀλίγῳ με πείθεις Χριστιανὸν ποιῆσαι; | `In so short a time would you persuade me to play the Christian?` / `You almost persuade me...` | Agrippa’s tone may be ironic banter or amused dismissal; Ἐν ὀλίγῳ (‘in a little [time/effort]’) contrasts with Paul’s reply ‘short time or long’ (26:29). |
| **ACT 27:14** | `the Northeaster` | Εὐρακύλων | `Euroclydon` (Byzantine variant) | Earliest MSS (ℵ A B*) read hybrid Latin-Greek Εὐρακύλων (‘east-northeast wind’, from Εὖρος + aquilo); later Byzantine MSS read Εὐροκλύδων (‘storm-wave’). |
| **ACT 27:27** | `the central Mediterranean` | τῷ Ἀδρίᾳ | `the Adriatic Sea` | In first-century maritime usage, ‘Adria’ spanned the broader central Mediterranean between Crete, Malta, Sicily, and Italy, not merely the modern Adriatic gulf. |
| **ACT 28:2** | `the local people` | οἱ βάρβαροι | `the native people` / `non-Greek speakers` | Classical Greek βάρβαροι denoted people whose native tongue was not Greek (likely Punic on Malta), without modern English’s pejorative ‘barbarian’. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("ACT", ch, src, tr)` plus structural, typographical, quote-nesting, glossary, and NFC checks across all 7 chapters:

```text
SHA256 BEFORE: a6fd56b248e65be64c925003a37f57f3c2199c8e2e11e641234b9fdb8e229509
SHA256 AFTER : a6fd56b248e65be64c925003a37f57f3c2199c8e2e11e641234b9fdb8e229509
MATCH        : True

Ch 22 | vs=30 | OLV= 744 | ODV= 630 (vs OLV -114) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0
Ch 23 | vs=35 | OLV= 889 | ODV= 754 (vs OLV -135) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0
Ch 24 | vs=27 | OLV= 625 | ODV= 527 (vs OLV  -98) | ;=0 (raw 1) | em=0 | >=32w=0 | errs=0 warns=0
Ch 25 | vs=27 | OLV= 726 | ODV= 566 (vs OLV -160) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0
Ch 26 | vs=32 | OLV= 800 | ODV= 654 (vs OLV -146) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0
Ch 27 | vs=44 | OLV=1008 | ODV= 814 (vs OLV -194) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0
Ch 28 | vs=31 | OLV= 791 | ODV= 655 (vs OLV -136) | ;=0 (raw 0) | em=0 | >=32w=0 | errs=0 warns=0

TOTAL | vs=226 | OLV=5583 | ODV=4600 (vs OLV -983) | ;=0 (raw 1) | em=0 | >=32w=0
RATIO RANGE: 0.78 (23:13) to 1.83 (27:13)

ALL CHECKS PASSED WITH ZERO ISSUES!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Byzantine / omitted-verse bracket locks:** `ACT 24:7` and `ACT 28:29` both preserve `[[...]]` intact.
- **Poetry line counts (`\n`):** `2/2` `is_poetry: true` verses match `literary` exactly (`28:26` = `3` `\n`; `28:27` = `7` `\n`, restored from `6`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced and properly nested across every chapter (including multi-verse speeches `22:3–21`, `23:26–30`, `24:2–8`, `24:10–21`, `25:15–21`, `26:2–23`, `27:21–26`, and `28:25–28`). Zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All `SYNOPTIC_ACTS_glossary.json` locks (`kingdom of God`, `the Way`, `teachers of the Law`, `high priest` vs. `leading priests`, `high council`, `temple courts`, `Holy Spirit`, `Messiah`/`Christ`, `witness`, `Satan`, `authority`, `righteousness`, `repent`/`repentance`, `salvation`, `brothers` vs. `brothers and sisters`, `people` vs. `Gentiles`/`nation`, `the Law`, `heart`, `heal`, `boldness`, `Pharisee`/`Sadducee`, `synagogue`) verified 100% intact.
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions in spoken dialogue; `0` contractions in narrative prose; dignified uncontracted cadence preserved in divine declarations (`22:8`, `26:15–18`, `27:24`) and OT quotes/poetry (`23:5`, `28:26–27`).
