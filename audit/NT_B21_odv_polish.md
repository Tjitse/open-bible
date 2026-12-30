# Hebrews 1–13 (`ODV` / `dynamic`) Prose Polish Audit Report

**Batch:** `NT_B21`  
**Scope:** `json/nt/HEB/ch_01.json` through `ch_13.json` (`303` verses across 13 chapters; `14` poetry verses; `0` `byzantine_only`/`omitted_both` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_13.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `ecef65cb030bae940368b669bca85a04fbac21fcfbb98fddc2c009c5a46f331e` |
| **After** | `ecef65cb030bae940368b669bca85a04fbac21fcfbb98fddc2c009c5a46f331e` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses (Poetry) | OLV Words | ODV Before | ODV After | Delta (ODV) | ODV vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **HEB 1** | 14 (9) | 338 | 346 | **313** | −33 (−9.5%) | −25 | 5 → **0** | 0 → **0** | 0 → **0** |
| **HEB 2** | 18 (0) | 460 | 483 | **410** | −73 (−15.1%) | −50 | 2 → **0** | 8 → **0** | 5 → **0** |
| **HEB 3** | 19 (5) | 383 | 395 | **326** | −69 (−17.5%) | −57 | 1 → **0** | 1 → **0** | 0 → **0** |
| **HEB 4** | 16 (0) | 400 | 440 | **366** | −74 (−16.8%) | −34 | 5 → **0** | 5 → **0** | 5 → **0** |
| **HEB 5** | 14 (0) | 327 | 350 | **267** | −83 (−23.7%) | −60 | 2 → **0** | 4 → **0** | 1 → **0** |
| **HEB 6** | 20 (0) | 429 | 471 | **374** | −97 (−20.6%) | −55 | 1 → **0** | 8 → **0** | 4 → **0** |
| **HEB 7** | 28 (0) | 626 | 694 | **520** | −174 (−25.1%) | −106 | 0 → **0** | 15 → **0** | 5 → **0** |
| **HEB 8** | 13 (0) | 390 | 408 | **337** | −71 (−17.4%) | −53 | 1 → **0** | 3 → **0** | 4 → **0** |
| **HEB 9** | 28 (0) | 696 | 748 | **617** | −131 (−17.5%) | −79 | 2 → **0** | 13 → **0** | 5 → **0** |
| **HEB 10** | 39 (0) | 785 | 873 | **686** | −187 (−21.4%) | −99 | 5 → **0** | 12 → **0** | 2 → **0** |
| **HEB 11** | 40 (0) | 933 | 1,031 | **744** | −287 (−27.8%) | −189 | 5 → **0** | 14 → **0** | 4 → **0** |
| **HEB 12** | 29 (0) | 692 | 780 | **591** | −189 (−24.2%) | −101 | 6 → **0** | 11 → **0** | 4 → **0** |
| **HEB 13** | 25 (0) | 511 | 602 | **435** | −167 (−27.7%) | −76 | 3 → **0** | 8 → **0** | 2 → **0** |
| **TOTAL** | **303 (14)** | **6,970** | **7,621** | **5,986** | **−1,635 (−21.5%)** | **−984** | **38 → 0** | **102 → 0** | **41 → 0** |

- **ODV vs. OLV shift:** From **+651 words bloated** above OLV to **−984 words tighter** than OLV (every single chapter strictly shorter than OLV).
- **Word-to-Greek ratio range (all 303 verses):** **`0.75`** (`3:9`, `6:7`, `10:15`) to **`2.11`** (`11:1`) — well inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Heb 1:1–4 (Elevated uncontracted periodic opening — bloat trimmed, Christology razor-sharp):**
  - *Before (1:3):* The Son shines out as the radiance of God’s glory and bears the exact imprint of God’s very being, carrying the entire universe forward by his mighty word. After accomplishing purification for sins, he took his royal seat at the right hand of the Majesty in the highest heaven,
  - *After (1:3):* He is the radiance of God’s glory and the exact imprint of his very being, sustaining all things by his powerful word. After making purification for sins, he sat down at the right hand of the Majesty on high,
- **Heb 1:5 (Poetry lineation restored & semicolon removed):**
  - *Before:* For did God ever say to any angel, ‘You are my Son; today I have fathered you’? Or again, ‘I will be his Father, and he will be my Son’?
  - *After:* Did God ever say to any angel,\n‘You are my Son,\ntoday I have fathered you’?\nOr again,\n‘I will be a Father to him,\nand he will be a Son to me’?
- **Heb 2:9–10 (Removing em-dashes, splitting long sentences, keeping `χάριτι θεοῦ` & `ἀρχηγός`):**
  - *Before (2:9):* What we do see, however, is Jesus—who for a brief time was made lower than the angels—now crowned with glory and honor because he suffered death, so that by God’s grace he might taste death on behalf of every single person.
  - *After (2:9):* What we do see is Jesus, who was made lower than the angels for a little while. Now he is crowned with glory and honor because he suffered death, so that by God’s grace he might taste death for everyone.
- **Heb 4:12–13 (Cutting `;` and splitting 42-word sentence; keeping `λόγος` word/account link):**
  - *Before (4:12):* For God’s word is alive and at work, sharper than any two-edged blade; it cuts right through to the boundary between soul and spirit, between joints and marrow, laying open and judging the hidden thoughts and motives of the heart.
  - *After (4:12):* God’s word is alive and active, sharper than any two-edged sword. It pierces right to the divide between soul and spirit, joints and marrow, judging the thoughts and motives of the heart.
- **Heb 6:4–6 (Sharp, unsoftened warning passage — `—` removed):**
  - *Before (6:6):* and then fall away completely—it is impossible to renew them to repentance, while they crucify God’s Son anew and expose him to public shame.
  - *After (6:6):* If they then fall away completely, it is impossible to renew them to repentance. They keep crucifying the Son of God anew and exposing him to public shame.
- **Heb 10:31 (Restoring concrete biblical metaphor):**
  - *Before:* It is a terrifying thing to fall under the judgment of the living God.
  - *After:* It is a terrifying thing to fall into the hands of the living God.
- **Heb 12:1–2 (Dignified, uncontracted climax):**
  - *Before (12:1):* Since we have such a vast throng of faithful witnesses encircling us, let us strip off every burden and the sin that wraps around us so readily, and run with perseverance the demanding course laid out ahead of us,
  - *After (12:1):* Surrounded by so vast a cloud of witnesses, let us throw off every burden and the sin that clings so closely, and run with perseverance the race set before us.
- **Heb 13:20–21 (Dignified, uncontracted benediction — em-dashes removed):**
  - *Before (13:20–21):* Now may the God of peace—who brought our Lord Jesus, the great Shepherd of the sheep, back up from the dead by the blood of the eternal covenant— / equip you with every good thing you need to carry out his will, and work within us whatever pleases him through Jesus Christ—to whom belongs all glory forever and ever! Amen.
  - *After (13:20–21):* Now may the God of peace, who brought up from the dead our Lord Jesus, the great Shepherd of the sheep, by the blood of the eternal covenant, / equip you with every good thing to do his will, working in us what pleases him through Jesus Christ. To him be glory forever and ever. Amen.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **1:3** | exact imprint of his very being | χαρακτὴρ τῆς ὑποστάσεως αὐτοῦ | exact stamp of his nature / essence | NT hapax `χαρακτήρ` evokes a coin die or wax seal; `ὑπόστασις` bridges 1:3 (‘being’), 3:14 (‘confidence’), and 11:1 (‘reality and guarantee’). |
| **1:5** | today I have fathered you | ἐγὼ σήμερον γεγέννηκά σε | today I have begotten you / become your Father | Quoting Ps 2:7 LXX; `fathered` stays concrete and modern while avoiding the archaic `begotten` or interpretive `become your Father`. |
| **2:9** | by God’s grace | χάριτι Θεοῦ | apart from God (`χωρὶς θεοῦ`) | SR-GNT and earliest majuscules/papyri (𝔓⁴⁶, א, A, B, C, D) strongly support `χάριτι Θεοῦ`; minority variant `χωρὶς θεοῦ` appears in 0243, 1739*, Origen. |
| **4:12–13** | word … give an account | λόγος … πρὸς ὃν ἡμῖν ὁ λόγος | message … to whom we are accountable | Deliberate paronomasia on `λόγος` linking God’s living spoken word (v. 12) with the final reckoning owed to him (v. 13). |
| **6:4–6** | fall away completely … they keep crucifying | παραπεσόντας … ἀνασταυροῦντας | commit apostasy … since they crucify | Concessive/temporal participle reading allows ‘as long as they keep crucifying’ (implying ongoing rejection rather than mere past failure); NT hapax `παραπίπτω` renders LXX *māʿal* (‘covenant treachery’). |
| **9:15–17** | covenant (v. 15) / will (vv. 16–17) | διαθήκη | covenant / ratified treaty throughout | Classic Hellenistic legal pivot: vv. 16–17 invoke testamentary law (‘last will and testament’), though some scholars argue even here `διαθήκη` retains covenantal oath-ratification imagery (death of the sacrificial victim). |
| **11:1** | reality and guarantee … proof | ὑπόστασις … ἔλεγχος | assurance … conviction / title deed … evidence | Objective sense (‘underlying reality / title-deed guarantee’) vs. subjective sense (‘firm assurance / confidence’); ODV captures both halves of the Greek semantic range. |
| **11:17** | one and only son | τὸν μονογενῆ | unique, irreplaceable son | Compounded from `μόνος` + `γένος` (‘kind/stock’), not `γεννάω` (‘beget’); Isaac was not Abraham’s sole biological child (cf. Ishmael), proving `μονογενής` denotes unique covenant standing. |
| **12:2** | pioneer and perfecter of faith | τὸν τῆς πίστεως ἀρχηγὸν καὶ τελειωτήν | champion and finisher / founder and completer | `ἀρχηγός` (‘trailblazer/founder/champion’, cf. 2:10) paired with NT hapax `τελειωτής` (‘one who brings to the goal’); note `our` is absent in Greek, keeping faith objective/exemplary. |
| **12:28** | hold fast to thankfulness | ἔχωμεν χάριν | hold on to grace / receive grace | Classic Greek idiom `χάριν ἔχειν` usually means ‘be grateful / show thankfulness’, though a few commentators echo Hebrews’s theological use of `χάρις` (‘grace’). |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("HEB", ch, src, tr)` plus full structural, typographic, contraction, Bible-ese, and glossary checks across all 13 chapters:

```text
SHA256 (all non-dynamic fields): ecef65cb030bae940368b669bca85a04fbac21fcfbb98fddc2c009c5a46f331e
Ch  1 | 14v ( 9p) | OLV  338 ODV  313 (diff  -25) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  2 | 18v ( 0p) | OLV  460 ODV  410 (diff  -50) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  3 | 19v ( 5p) | OLV  383 ODV  326 (diff  -57) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  4 | 16v ( 0p) | OLV  400 ODV  366 (diff  -34) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  5 | 14v ( 0p) | OLV  327 ODV  267 (diff  -60) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  6 | 20v ( 0p) | OLV  429 ODV  374 (diff  -55) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  7 | 28v ( 0p) | OLV  626 ODV  520 (diff -106) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  8 | 13v ( 0p) | OLV  390 ODV  337 (diff  -53) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch  9 | 28v ( 0p) | OLV  696 ODV  617 (diff  -79) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch 10 | 39v ( 0p) | OLV  785 ODV  686 (diff  -99) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch 11 | 40v ( 0p) | OLV  933 ODV  744 (diff -189) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch 12 | 29v ( 0p) | OLV  692 ODV  591 (diff -101) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
Ch 13 | 25v ( 0p) | OLV  511 ODV  435 (diff  -76) | ;= 0 —= 0 >=32w= 0 | q(0,0) asc=0 md=0 sb=0 nl=0 nfc=True | audit e=0 w=0
TOTAL | 303v (14p) | OLV 6970 ODV 5986 (diff -984) | ;=0 —=0 >=32w=0 | ratio 0.75 (3:9) .. 2.11 (11:1)
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 13 chapters.
- **Poetry line counts (`\n`):** **14/14** `is_poetry: true` verses (`1:5–13`, `3:7–11`) restored to match `literary` line count exactly (`0` mismatches).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Contractions:** Light natural curly-apostrophe (`’`) contractions only in exhortation prose; **0** contractions in OT quotations, poetry (`1:5–13`, `3:7–11`), `1:1–4`, `4:14–16`, `7:25–28`, `10:12–14`, `12:1–2`, and the `13:20–21` benediction.
- **Glossary locks:** All `HEB_glossary.json` anchors verified 100% intact across all 13 chapters (`0` missing terms across 50+ targeted checks).
