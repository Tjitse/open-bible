# Galatians & Ephesians — Batch B18 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/GAL/ch_01.json` through `ch_06.json` (`149` verses) and `json/nt/EPH/ch_01.json` through `ch_06.json` (`155` verses) — **`304` verses across 12 chapters** (`1` poetry verse: `EPH 5:14`; `0` Byzantine-only/omitted-both verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`GAL/ch_01–06.json` + `EPH/ch_01–06.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `ebd423b0d555d81ab3f9c1d9ceddd466d29ae8ce008c1282bd866e9e19362b5e` |
| **After** | `ebd423b0d555d81ab3f9c1d9ceddd466d29ae8ce008c1282bd866e9e19362b5e` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **GAL 1** | 24 | 498 | 590 | **445** | −145 (−24.6%) | 0 → **0** | 5 → **0** | 0 → **0** |
| **GAL 2** | 21 | 577 | 641 | **486** | −155 (−24.2%) | 1 → **0** | 14 → **0** | 6 → **0** |
| **GAL 3** | 29 | 636 | 759 | **550** | −209 (−27.5%) | 1 → **0** | 10 → **0** | 2 → **0** |
| **GAL 4** | 31 | 684 | 753 | **571** | −182 (−24.2%) | 2 → **0** | 16 → **0** | 0 → **0** |
| **GAL 5** | 26 | 484 | 583 | **409** | −174 (−29.8%) | 2 → **0** | 7 → **0** | 0 → **0** |
| **GAL 6** | 18 | 397 | 447 | **318** | −129 (−28.9%) | 3 → **0** | 7 → **0** | 2 → **0** |
| **GAL Subtotal** | **149** | **3,276** | **3,773** | **2,779** | **−994 (−26.3%)** | **9 → 0** | **59 → 0** | **10 → 0** |
| **EPH 1** | 23 | 505 | 586 | **455** | −131 (−22.4%) | 0 → **0** | 14 → **0** | 4 → **0** |
| **EPH 2** | 22 | 472 | 568 | **419** | −149 (−26.2%) | 2 → **0** | 16 → **0** | 4 → **0** |
| **EPH 3** | 21 | 407 | 475 | **348** | −127 (−26.7%) | 0 → **0** | 11 → **0** | 0 → **0** |
| **EPH 4** | 32 | 615 | 737 | **515** | −222 (−30.1%) | 3 → **0** | 17 → **0** | 4 → **0** |
| **EPH 5** | 33 | 549 | 689 | **494** | −195 (−28.3%) | 6 → **0** | 15 → **0** | 0 → **0** |
| **EPH 6** | 24 | 506 | 586 | **407** | −179 (−30.5%) | 2 → **0** | 14 → **0** | 3 → **0** |
| **EPH Subtotal** | **155** | **3,054** | **3,641** | **2,638** | **−1,003 (−27.5%)** | **13 → 0** | **87 → 0** | **15 → 0** |
| **TOTAL** | **304** | **6,330** | **7,414** | **5,417** | **−1,997 (−26.9%)** | **22 → 0** | **146 → 0** | **25 → 0** |

- **ODV vs. OLV shift:** From **+1,084 words bloated** above OLV to **−913 words tighter** than OLV (−14.4% vs. OLV).
- **Word-to-Greek token ratio range (all 304 verses):** `0.77` (`EPH 6:12`) to `2.38` (`GAL 3:3`) — strictly inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **Gal 2:16 (Splitting 47-word sentence; sharp triple contrast preserved):**
  - *Before:* Yet we know full well that no one is ever put right with God by performing the works of the Law, but only through faith in Jesus Christ. So we ourselves put our trust in Christ Jesus in order to be declared right with God on the basis of faith in Christ, and not by doing what the Law prescribes—for by works of the Law, no human being will ever be put right with God.
  - *After:* Yet we know no one is put right with God by works of the Law, only through faith in Jesus Christ. So we trusted in Christ Jesus to be put right by faith in Christ, not by works of the Law. By works of the Law, no human being will be put right.
- **Gal 3:28 (Removing padding & em-dash; preserving exact `οὐδέ / οὐδέ / καί` triad):**
  - *Before:* There is no longer any dividing line between Jew and Greek, between slave and free, or between male and female—for united with Christ Jesus, all of you are one.
  - *After:* There’s neither Jew nor Greek, neither slave nor free, nor male and female, for you’re all one in Christ Jesus.
- **Eph 1:4–5, 7, 14 (Uncontracted berakah split cleanly without diluting election, predestination, adoption, or redemption):**
  - *Before (1:4):* just as he chose us in Christ before the world’s foundation was ever laid, so that we would live set apart and spotless in his sight, grounded in love.
  - *After (1:4):* He chose us in Christ before the world’s foundation was laid, so we would be holy and blameless before him in love.
  - *Before (1:5):* He decided beforehand to adopt us as his own children through Jesus Christ and bring us to himself—doing so because it gave his willing heart deep delight—
  - *After (1:5):* He predestined us for adoption as his children through Jesus Christ, to himself, as his willing heart delighted to do.
  - *Before (1:7):* United with him, we experience liberation bought by his lifeblood—the full pardon of our offenses—measured by the boundless wealth of God’s grace,
  - *After (1:7):* In him we have redemption through his blood, the forgiveness of our trespasses, by the riches of God’s grace.
  - *Before (1:14):* who serves as the first installment guaranteeing our promised inheritance, securing the final liberation of the people God has claimed as his own—all to the praise of his radiant glory.
  - *After (1:14):* The Spirit is the guarantee of our inheritance, until the redemption of God’s own possession, to the praise of his glory.
- **Eph 2:8 (Tight, rhythmic, clean-room):**
  - *Before:* Yes, it is by grace that you have been rescued through trust—and none of this originates from yourselves; the entire rescue is God’s free gift,
  - *After:* It’s by grace you’ve been saved, through faith. This isn’t from yourselves. It’s God’s gift.
- **Eph 3:20 (Uncontracted doxology, clean-room):**
  - *Before:* Now all praise to the One who is able to do far more than anything we could ever request or even imagine, through the living power already surging within us—
  - *After:* Now to him who is able to do far beyond anything we could ask or think, by his power working in us:
- **Eph 4:12 (Concise, accurate, removing padding):**
  - *Before:* given to train and equip God’s holy people so that they carry out the work of service, building up the body of Christ,
  - *After:* He did this to prepare God’s holy people for the work of service, building up Christ’s body.
- **Eph 5:14 (Hymn — exact 3 `\n` poetic line breaks, uncontracted):**
  - *Before:* That is why this hymn calls out:\n‘Wake up, you who are asleep!\nRise up from among the dead,\nand Christ will pour his dawn upon you!’
  - *After:* That is why it says:\n‘Wake up, sleeper,\nand rise from the dead,\nand Christ will dawn upon you.’
- **Eph 5:21–22 (Precision preserved without softening):**
  - *Before (5:21):* and humbly deferring to one another in reverence for Christ.
  - *After (5:21):* Submit to one another out of reverence for Christ.
  - *Before (5:22):* Wives, yield willingly to your own husbands as part of your devotion to the Lord;
  - *After (5:22):* Wives, submit to your own husbands, as to the Lord.
- **Eph 6:12 (Splitting 41-word sentence; removing bloat):**
  - *Before:* For our struggle is not hand-to-hand against mere mortal humans; rather, we are locked in battle against unseen rulers and authorities, against the cosmic powers holding sway over this dark world, and against wicked spiritual forces operating in the heavenly realm.
  - *After:* Our battle isn’t against blood and flesh, but against cosmic rulers, authorities, world-powers of this darkness, and evil spiritual forces in the heavenly realms.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Gal 2:16** (also 2:20; 3:22) | `faith in Jesus Christ` / `faith in Christ` | `διὰ πίστεως Ἰησοῦ Χριστοῦ` / `ἐκ πίστεως Χριστοῦ` | `through the faithfulness of Jesus Christ` / `by Christ’s faithfulness` | Classic objective vs. subjective genitive debate; Greek grammar supports both readings. OAV preserves compact `faith of Jesus Christ`. |
| **Gal 3:28** | `neither Jew nor Greek, neither slave nor free, nor male and female` | `οὐκ ἔνι Ἰουδαῖος οὐδὲ Ἕλλην, οὐκ ἔνι δοῦλος οὐδὲ ἐλεύθερος, οὐκ ἔνι ἄρσεν καὶ θῆλυ` | `no Jew or Greek, no slave or free, no “male and female”` | Shift from `οὐδέ` to `καί` echoes Gen 1:27 LXX (`ἄρσεν καὶ θῆλυ`); retained literally here as `nor male and female`. |
| **Gal 4:6** | `Because you’re his children` | `Ὅτι δέ ἐστε υἱοί` | `And because you are sons` | Inclusive rendering reflects first-century legal heirship status across genders (`υἱοθεσία`, 4:5); `sons` preserves the inheritance metaphor. |
| **Eph 1:4** | `so we would be holy and blameless before him in love.` | `εἶναι ἡμᾶς ἁγίους καὶ ἀμώμους κατενώπιον αὐτοῦ ἐν ἀγάπῃ` | `In love he predestined us...` (joining `ἐν ἀγάπῃ` to `1:5` `προορίσας`) | Because early Greek manuscripts lack punctuation, `ἐν ἀγάπῃ` can modify either `before him` (v. 4) or `predestined` (v. 5). |
| **Eph 1:11** | `we were also chosen as God’s heritage` | `ἐν ᾧ καὶ ἐκληρώθημεν` | `we also received an inheritance` | Passive of `κληρόω` may mean either “claimed as God’s own portion” (echoing Deut 32:9 LXX) or “given an inheritance.” |
| **Eph 1:15** | `your faithfulness toward all God’s holy people` | `τὴν καθʼ ὑμᾶς πίστιν ἐν τῷ Κυρίῳ Ἰησοῦ, καὶ τὴν εἰς πάντας τοὺς ἁγίους` | `your love for all the saints` (with Byzantine `τὴν ἀγάπην`) | SR-GNT omits `ἀγάπην` (matching `𝔓46`, `ℵ*`, `B`, `A`); ODV follows SR-GNT rather than importing `love` from the Byzantine text. |
| **Eph 2:8** | `It’s by grace you’ve been saved, through faith. This isn’t from yourselves.` | `καὶ τοῦτο οὐκ ἐξ ὑμῶν` | `and this faith is not from yourselves` / `and this salvation is not from yourselves` | Neuter demonstrative `τοῦτο` does not agree in gender with feminine `χάρις` or `πίστις`, so it most naturally sums up the whole saving event (“being saved by grace through faith”). |
| **Eph 3:12** | `through trusting in him.` | `διὰ τῆς πίστεως αὐτοῦ` | `through his faithfulness.` | Same objective vs. subjective genitive ambiguity as `GAL 2:16`, here with single-article syntax (`τῆς πίστεως αὐτοῦ`). |
| **Eph 4:12** | `to prepare God’s holy people for the work of service, building up Christ’s body.` | `πρὸς τὸν καταρτισμὸν τῶν ἁγίων εἰς ἔργον διακονίας, εἰς οἰκοδομὴν τοῦ σώματος τοῦ Χριστοῦ` | `to equip the saints, for the work of ministry, for building up the body` (three parallel duties of gifted leaders) | Syntax allows either cascading purpose (saints do the service) or three parallel `πρός`/`εἰς` phrases describing the leaders’ mandate. |
| **Eph 5:21–22** | `Submit to one another... / Wives, submit to your own husbands, as to the Lord.` | `ὑποτασσόμενοι ἀλλήλοις ... Αἱ γυναῖκες τοῖς ἰδίοις ἀνδράσιν` | `...in reverence for Christ, wives to your own husbands` (continuous sentence supplying participle `ὑποτασσόμενοι` without finite imperative) | SR-GNT `5:22` is verbless and borrows `ὑποτασσόμενοι` from `5:21`; Byzantine adds finite imperative `ὑποτάσσεσθε`. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter(book, ch, src, tr)` plus structural, typographical, and fidelity checks across all 12 chapters:

```text
NON-DYNAMIC SHA-256 BEFORE: ebd423b0d555d81ab3f9c1d9ceddd466d29ae8ce008c1282bd866e9e19362b5e
NON-DYNAMIC SHA-256 AFTER : ebd423b0d555d81ab3f9c1d9ceddd466d29ae8ce008c1282bd866e9e19362b5e
SHA-256 VERIFICATION: 100% IDENTICAL!
GAL 1: v=24 p=0 | OLV= 498 ODV= 445 ( -53) | ;= 0 —= 0 >=32w= 0 | ratio=0.88-1.67 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
GAL 2: v=21 p=0 | OLV= 577 ODV= 486 ( -91) | ;= 0 —= 0 >=32w= 0 | ratio=0.97-1.73 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
GAL 3: v=29 p=0 | OLV= 636 ODV= 550 ( -86) | ;= 0 —= 0 >=32w= 0 | ratio=0.83-2.38 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
GAL 4: v=31 p=0 | OLV= 684 ODV= 571 (-113) | ;= 0 —= 0 >=32w= 0 | ratio=0.80-1.89 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
GAL 5: v=26 p=0 | OLV= 484 ODV= 409 ( -75) | ;= 0 —= 0 >=32w= 0 | ratio=0.81-2.25 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
GAL 6: v=18 p=0 | OLV= 397 ODV= 318 ( -79) | ;= 0 —= 0 >=32w= 0 | ratio=0.92-2.00 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 1: v=23 p=0 | OLV= 505 ODV= 455 ( -50) | ;= 0 —= 0 >=32w= 0 | ratio=0.91-1.42 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 2: v=22 p=0 | OLV= 472 ODV= 419 ( -53) | ;= 0 —= 0 >=32w= 0 | ratio=0.87-1.90 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 3: v=21 p=0 | OLV= 407 ODV= 348 ( -59) | ;= 0 —= 0 >=32w= 0 | ratio=0.85-1.59 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 4: v=32 p=0 | OLV= 615 ODV= 515 (-100) | ;= 0 —= 0 >=32w= 0 | ratio=0.80-1.55 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 5: v=33 p=1 | OLV= 549 ODV= 494 ( -55) | ;= 0 —= 0 >=32w= 0 | ratio=0.83-1.80 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
EPH 6: v=24 p=0 | OLV= 506 ODV= 407 ( -99) | ;= 0 —= 0 >=32w= 0 | ratio=0.77-1.50 | q(s=0,d=0) asc=0 br=0 md=0 nfc=0 pm=0 byz=0 | audit e=0 w=0
TOTAL: v=304 p=1 | OLV=6330 ODV=5417 (-913) | ;=0 —=0 >=32w=0 | ratio=0.77 (EPH 6:12) - 2.38 (GAL 3:3)
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 12/12 chapters.
- **Poetry line counts (`\n`):** 1/1 `is_poetry: true` verse (`EPH 5:14`) matches `literary` line count exactly (`3` newlines).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), zero double spaces/hyphens, 100% Unicode NFC clean.
- **Glossary locks (`PAULINE_glossary.json`):** Verified intact across both epistles (`brothers and sisters` 10× GAL / 1× EPH, singular `brother` at `GAL 1:19` & `EPH 6:21`, `God’s holy people`, `Abba`, `adoption as God’s/his children`, `redemption`, `predestined`, `chose`, `works of the Law`, `right standing with God / put right`, `Savior`, `Slaves`/`masters`/`Master`, `good news`, `live`).
- **Key precision checks:** `EPH 1:3–14` cleanly split without diluting election, predestination, adoption, or redemption; `EPH 1:15` faithful to SR-GNT (`faithfulness`, omitting Byzantine `ἀγάπην`); `EPH 3:18–19` preserves both `grasp` and `know`; `EPH 5:21–33` accurate without softening; `GAL 2:16`, `3:28`, and `5:19–21` (exact 15 SR-GNT vices, omitting `μοιχεία` and `φόνοι`, singular `strife`) all preserved cleanly.
- **Contractions:** Restrained, natural curly-apostrophe (`’`) contractions in conversational epistolary prose; zero contractions inside any OT quotation, `EPH 1:3–14` berakah, `EPH 3:20–21` doxology, `EPH 5:14` hymn, or closing benedictions (`GAL 6:18`, `EPH 6:23–24`).
