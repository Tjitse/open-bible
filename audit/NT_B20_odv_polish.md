# Batch B20: 1 Timothy, 2 Timothy, Titus, and Philemon (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/{1TI,2TI,TIT,PHM}\ch_*.json` (`267` verses across 14 chapters; `4` poetry verses: `1TI 3:16`, `2TI 2:11–13`).  
**Preservation Guarantee:** **ONLY** the top-level `dynamic` field was modified on each verse object. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (all 14 chapter files, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `65b66091aae0ccb1b70ab3d1edbed81baad74dd412e98469b32ed53b41d5f414` |
| **After** | `65b66091aae0ccb1b70ab3d1edbed81baad74dd412e98469b32ed53b41d5f414` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1TI 1** | 20 | 442 | 522 | **424** | −98 (−18.8%) | 0 → **0** | 7 → **0** | 3 → **0** |
| **1TI 2** | 15 | 254 | 306 | **234** | −72 (−23.5%) | 2 → **0** | 6 → **0** | 0 → **0** |
| **1TI 3** | 16 | 303 | 351 | **277** | −74 (−21.1%) | 2 → **0** | 5 → **0** | 2 → **0** |
| **1TI 4** | 16 | 303 | 378 | **250** | −128 (−33.9%) | 3 → **0** | 3 → **0** | 4 → **0** |
| **1TI 5** | 25 | 461 | 570 | **424** | −146 (−25.6%) | 6 → **0** | 7 → **0** | 4 → **0** |
| **1TI 6** | 21 | 451 | 567 | **417** | −150 (−26.5%) | 1 → **0** | 4 → **0** | 2 → **0** |
| **2TI 1** | 18 | 406 | 491 | **355** | −136 (−27.7%) | 0 → **0** | 6 → **0** | 3 → **0** |
| **2TI 2** | 26 | 494 | 598 | **445** | −153 (−25.6%) | 6 → **0** | 6 → **0** | 3 → **0** |
| **2TI 3** | 17 | 300 | 363 | **264** | −99 (−27.3%) | 1 → **0** | 6 → **0** | 0 → **0** |
| **2TI 4** | 22 | 424 | 525 | **371** | −154 (−29.3%) | 3 → **0** | 6 → **0** | 1 → **0** |
| **TIT 1** | 16 | 324 | 397 | **301** | −96 (−24.2%) | 1 → **0** | 5 → **0** | 3 → **0** |
| **TIT 2** | 15 | 258 | 303 | **243** | −60 (−19.8%) | 2 → **0** | 6 → **0** | 0 → **0** |
| **TIT 3** | 15 | 295 | 360 | **259** | −101 (−28.1%) | 1 → **0** | 4 → **0** | 2 → **0** |
| **PHM 1** | 25 | 469 | 526 | **401** | −125 (−23.8%) | 0 → **0** | 6 → **0** | 0 → **0** |
| **TOTAL** | **267** | **5,184** | **6,257** | **4,665** | **−1,592 (−25.4%)** | **28 → 0** | **77 → 0** | **27 → 0** |

- **Book Subtotals:**
  - `1TI` (6 ch, 113 v): OLV `2,214` | ODV `2,694 → 2,026` (**−668, −24.8%**)
  - `2TI` (4 ch, 83 v): OLV `1,624` | ODV `1,977 → 1,435` (**−542, −27.4%**)
  - `TIT` (3 ch, 46 v): OLV `877` | ODV `1,060 → 803` (**−257, −24.2%**)
  - `PHM` (1 ch, 25 v): OLV `469` | ODV `526 → 401` (**−125, −23.8%**)
- **ODV vs. OLV shift:** From **+1,073 words bloated (+20.7%)** above OLV to **−519 words tighter (−10.0%)** than OLV.
- **Word-to-Greek ratio range (all 267 verses):** `0.72` (`2TI 3:10`) to `2.20` (`1TI 5:6`) — comfortably inside `[0.65, 2.85]`.
- **Byzantine-only / omitted-both verses:** None present in B20 (`byz=[]` across all 14 chapters).

---

## 3. Notable Before / After Samples

- **1 Tim 1:15–16 (Splitting 47-word sentence, removing em-dash, uncontracted saying):**
  - *Before (1:15):* Here is a thoroughly reliable saying that deserves everyone’s wholehearted welcome: ‘Christ Jesus entered the world to rescue sinners’—and I stand first in line among them.
  - *After (1:15):* Here’s a trustworthy saying everyone should welcome: ‘Christ Jesus came into the world to save sinners.’ And I’m the worst of them.
  - *Before (1:16):* Yet that is the very reason I was shown mercy—so that Jesus Christ could showcase the full extent of his patience in me, the worst of sinners, setting me up as a living prototype for everyone who would put their trust in him and receive eternal life.
  - *After (1:16):* Yet that’s why God showed me mercy. Christ Jesus wanted to display his endless patience in me, the worst sinner. That makes me a pattern for everyone who trusts him for eternal life.
- **1 Tim 3:16 (Christological hymn — exact 6 `\n` breaks preserved, dignified & uncontracted):**
  - *After:* `Undeniably, the mystery of godly devotion is great:\n‘He appeared in human flesh,\nvindicated by the Spirit.\nHe was seen by angels,\nproclaimed among the nations.\nHe was trusted throughout the world,\ntaken up in glory.’`
- **2 Tim 2:11–13 (Faithful saying hymn — restored exact `\n` parity `2, 3, 2` matching OLV, zero `;`, uncontracted):**
  - *Before:* flattened single-line prose with semicolons.
  - *After (2:11):* `Here is a trustworthy saying:\n‘If we died with him,\nwe will also live with him.`
  - *After (2:12):* `If we endure,\nwe will also reign with him.\nIf we disown him,\nhe will also disown us.`
  - *After (2:13):* `If we are faithless,\nhe remains faithful,\nfor he cannot disown himself.’`
- **2 Tim 3:16 (`θεόπνευστος` preserved verbatim, padding trimmed):**
  - *Before:* All Scripture is God-breathed and deeply useful for sound instruction, for exposing error, for setting lives straight, and for disciplined training in righteous living,
  - *After:* All Scripture is God-breathed and useful for teaching, reproof, correction, and training in right living.
- **Titus 2:13 (Granville Sharp Christology preserved verbatim):**
  - *Before:* while we eagerly look forward to the blessed hope—the glorious appearing of our great God and Savior Jesus Christ—
  - *After:* Meanwhile, we eagerly await the blessed hope: the glorious appearing of our great God and Savior Jesus Christ.
- **Philemon 15–16 (Conversational warmth, `δοῦλος` preserved twice):**
  - *Before (15–16):* Perhaps the very reason he was separated from you for a short time was so that you could have him back permanently— / no longer as a slave, but far more than a slave: a dearly loved brother. He means so much to me, and he will mean even more to you, both as a human member of your household and as a fellow believer in the Lord.
  - *After (15–16):* Maybe he was separated from you briefly so you could have him back for good, / no longer as a slave, but more than a slave: a beloved brother. He means so much to me, and even more to you, both in earthly life and in the Lord.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **1 Tim 1:4** | `God’s redemptive plan` | `οἰκονομίαν θεοῦ` | `God’s entrusted stewardship` / `God’s orderly administration` | Pauline glossary allows both divine plan and household stewardship; SR-GNT & Byzantine both read `οἰκονομίαν`. |
| **1 Tim 2:12** | `teach or exercise authority over a man` | `διδάσκειν … οὐδὲ αὐθεντεῖν ἀνδρός` | `teach in a domineering way over a man` / `assume self-appointed authority over a man` | NT hapax `αὐθεντεῖν` spans authoritative exercise vs. domineering usurpation; some read `teach … or …` as a hendiadys. |
| **1 Tim 2:15** | `saved through childbearing` | `σωθήσεται διὰ τῆς τεκνογονίας` | `saved through the Childbirth` (Messiah’s birth) / `kept safe through childbirth` | Articular `τῆς τεκνογονίας` plus the singular→plural shift (`σωθήσεται … μείνωσιν`) supports three major readings; ODV preserves Greek openness. |
| **1 Tim 3:2** | `faithful to one wife` | `μιᾶς γυναικὸς ἄνδρα` | `husband of one wife` / `a one-woman man` | Idiom clearly rules out polygamy and infidelity (cf. 3:12; Titus 1:6); interpreters debate whether it also addresses remarriage after divorce or widowhood. |
| **1 Tim 3:11** | `Likewise, the women` | `Γυναῖκας ὡσαύτως` | `deacons’ wives` / `female deacons (deaconesses)` | Anarthrous plural lacks possessive ‘their’ and parallels `Διακόνους ὡσαύτως` (v. 8); keeping `the women` preserves the exact Greek ambiguity. |
| **1 Tim 3:16** | `He appeared in human flesh` | `Ὃς ἐφανερώθη ἐν σαρκί` | `God was manifested in the flesh` (`ΘΣ`, Byz.) / `Which was manifested` (`ὅ`, Western) | SR-GNT reads masculine relative `Ὃς` (`He who`), the hardest reading and natural for a quoted hymn; Byz. reads nomen sacrum `ΘΣ` (`God`). |
| **2 Tim 1:12** | `what I’ve entrusted to him` | `τὴν παραθήκην μου` | `the gospel deposit God entrusted to me` | Possessive genitive `μου` allows either Paul’s soul/ministry committed to God or the apostolic gospel committed to Paul (cf. v. 14). |
| **2 Tim 3:16** | `All Scripture is God-breathed` | `πᾶσα γραφὴ θεόπνευστος` | `Every God-breathed Scripture is also useful` / `Every Scripture passage is God-breathed` | Without an explicit copula `ἐστίν`, parallel predicative syntax favors ‘All Scripture is God-breathed and useful’, though an attributive reading exists. |
| **Titus 2:13** | `our great God and Savior Jesus Christ` | `τοῦ μεγάλου θεοῦ καὶ σωτῆρος ἡμῶν Ἰησοῦ Χριστοῦ` | `the great God and our Savior Jesus Christ` | Under the Granville Sharp rule (single article `τοῦ` governing two singular personal non-proper nouns), both titles identify Jesus Christ; the older two-person split is grammatically disfavored. |
| **Phlm 16** | `no longer as a slave, but more than a slave` | `οὐκέτι ὡς δοῦλον, ἀλλ’ ὑπὲρ δοῦλον` | `no longer merely a bondservant` | First-century `δοῦλος` unequivocally denotes a chattel slave; retaining `slave` preserves historical realism and highlights the radical kinship of `ἀδελφὸν ἀγαπητόν`. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter(book, ch, src, tr)` plus structural, poetry, quote-balance, Bible-ese, and SHA-256 checks across all 14 chapters:

```text
1TI 01 | v=20 p= 0 | OLV= 442 ODV= 424 ( -18) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
1TI 02 | v=15 p= 0 | OLV= 254 ODV= 234 ( -20) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
1TI 03 | v=16 p= 1 | OLV= 303 ODV= 277 ( -26) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
1TI 04 | v=16 p= 0 | OLV= 303 ODV= 250 ( -53) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
1TI 05 | v=25 p= 0 | OLV= 461 ODV= 424 ( -37) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
1TI 06 | v=21 p= 0 | OLV= 451 ODV= 417 ( -34) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
2TI 01 | v=18 p= 0 | OLV= 406 ODV= 355 ( -51) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
2TI 02 | v=26 p= 3 | OLV= 494 ODV= 445 ( -49) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
2TI 03 | v=17 p= 0 | OLV= 300 ODV= 264 ( -36) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
2TI 04 | v=22 p= 0 | OLV= 424 ODV= 371 ( -53) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
TIT 01 | v=16 p= 0 | OLV= 324 ODV= 301 ( -23) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
TIT 02 | v=15 p= 0 | OLV= 258 ODV= 243 ( -15) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
TIT 03 | v=15 p= 0 | OLV= 295 ODV= 259 ( -36) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
PHM 01 | v=25 p= 0 | OLV= 469 ODV= 401 ( -68) | ;= 0 —= 0 >=32w= 0 | byz=[] | e=0 w=0 q=0
------------------------------------------------------------------------------------------
TOTAL | v=267 p=4 | OLV=5184 ODV=4665 (-519, -10.0%) | ;=0 —=0 >=32w=0 | errs=0 warns=0
RATIO RANGE: min=0.72 (2TI 3:10), max=2.20 (1TI 5:6)
NON_DYNAMIC_SHA256: 65b66091aae0ccb1b70ab3d1edbed81baad74dd412e98469b32ed53b41d5f414
ALL STRUCTURAL/TYPO CHECKS CLEAN!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 14 chapters.
- **Poetry line counts (`\n`):** `4/4` `is_poetry: true` verses match `literary` exactly (`1TI 3:16`: 6; `2TI 2:11`: 2; `2TI 2:12`: 3; `2TI 2:13`: 2 — fixing 3 baseline mismatches in `2TI 2:11–13`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across all 14 chapters; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Bible-ese & register:** Zero archaic causal `For` / `Therefore` / `Behold` / `Indeed` / `Moreover` / `lest` / `multitude` / `assemble`; ~105 restrained curly-apostrophe contractions in conversational epistolary prose; zero contractions in hymns (`1TI 3:16`, `2TI 2:11–13`), doxologies (`1TI 1:17`, `6:15–16`, `2TI 4:18`), and quotes (`1TI 4:8`, `5:18`, `2TI 2:19`, `TIT 1:12`).
- **Glossary & doctrinal locks:** All `PAULINE_glossary.json` locks verified intact (`teachers of the Law`, `overseer`, `deacons`, `elders`, `God’s holy people`, `brothers and sisters`, `confident hope`, `glorious appearing`, `vindicated by the Spirit`, `godly devotion`, `God-breathed`, `our great God and Savior Jesus Christ`, `slave` in `1TI 6:1–2`, `TIT 2:9`, `PHM 16`).
