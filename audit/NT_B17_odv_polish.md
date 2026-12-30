# Batch B17: 2 Corinthians 1–13 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/2CO/ch_01.json` through `ch_13.json` (`257` verses across 13 chapters; `0` poetry verses; `1` `byzantine_only` versification-alignment verse: `13:14`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_13.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `758ddf259db1e15f32d44eec6f478e7665c78a838943988d022dd6950c8a5b0f` |
| **After** | `758ddf259db1e15f32d44eec6f478e7665c78a838943988d022dd6950c8a5b0f` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | ODV vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2CO 1** | 24 | 632 | 761 | **493** | −268 (−35.2%) | −139 | 2 → **0** | 16 → **0** | 6 → **0** |
| **2CO 2** | 17 | 391 | 445 | **314** | −131 (−29.4%) | −77 | 5 → **0** | 8 → **0** | 1 → **0** |
| **2CO 3** | 18 | 398 | 467 | **335** | −132 (−28.3%) | −63 | 4 → **0** | 10 → **0** | 4 → **0** |
| **2CO 4** | 18 | 411 | 504 | **336** | −168 (−33.3%) | −75 | 6 → **0** | 6 → **0** | 4 → **0** |
| **2CO 5** | 21 | 491 | 578 | **397** | −181 (−31.3%) | −94 | 4 → **0** | 5 → **0** | 5 → **0** |
| **2CO 6** | 18 | 370 | 432 | **304** | −128 (−29.6%) | −66 | 7 → **0** | 8 → **0** | 0 → **0** |
| **2CO 7** | 16 | 428 | 507 | **325** | −182 (−35.9%) | −103 | 2 → **0** | 7 → **0** | 2 → **0** |
| **2CO 8** | 24 | 575 | 635 | **430** | −205 (−32.3%) | −145 | 2 → **0** | 10 → **0** | 6 → **0** |
| **2CO 9** | 15 | 393 | 473 | **300** | −173 (−36.6%) | −93 | 1 → **0** | 8 → **0** | 9 → **0** |
| **2CO 10** | 18 | 434 | 511 | **349** | −162 (−31.7%) | −85 | 3 → **0** | 6 → **0** | 5 → **0** |
| **2CO 11** | 33 | 753 | 838 | **567** | −271 (−32.3%) | −186 | 6 → **0** | 10 → **0** | 3 → **0** |
| **2CO 12** | 21 | 600 | 694 | **464** | −230 (−33.1%) | −136 | 4 → **0** | 13 → **0** | 4 → **0** |
| **2CO 13** | 14 | 347 | 422 | **293** | −129 (−30.6%) | −54 | 3 → **0** | 5 → **0** | 3 → **0** |
| **TOTAL** | **257** | **6,223** | **7,267** | **4,907** | **−2,360 (−32.5%)** | **−1,316** | **49 → 0** | **112 → 0** | **52 → 0** |

- **ODV vs. OLV shift:** From **+1,044 words bloated** above OLV to **−1,316 words tighter** than OLV, negative in every single chapter (Ch 1–13).
- **Word-to-Greek ratio range (all 257 verses):** `0.78` (`5:14`, `14/18`) to `2.00` (`11:25`, `22/11`) — well inside `[0.65, 2.85]`.
- **Byzantine-only bracket lock:** `2CO 13:14` (`byzantine_only: true`, `token_count: 0`) preserves `[[ ... ]]` and liturgical closing `Amen.` intact:
  `[[May the grace of the Lord Jesus Christ, the love of God, and the fellowship of the Holy Spirit be with all of you. Amen.]]`

---

## 3. Notable Before / After Samples

- **2 Cor 1:1 (Cutting padding & removing em-dash):**
  - *Before:* From Paul, commissioned by God’s will as an apostle of Christ Jesus, along with our brother Timothy—to God’s church in Corinth, and to all of God’s holy people across the entire province of Achaia:
  - *After:* From Paul, an apostle of Christ Jesus by God’s will, and our brother Timothy, to God’s church in Corinth and all God’s holy people across Achaia:
- **2 Cor 1:8 (Breaking em-dash chain & tightening):**
  - *Before:* Brothers and sisters, we want you to know about the crushing crisis we went through in the province of Asia. The weight pressing down on us was utterly overwhelming—far beyond our capacity to bear—until we gave up hope of even staying alive.
  - *After:* Brothers and sisters, we want you to know about the trouble we faced in Asia. The burden crushed us far beyond our strength, so we despaired even of living.
- **2 Cor 2:17 (Cutting amplified doublet & adding natural contraction):**
  - *Before:* Unlike so many others, we do not hawk God’s word for profit or water it down to make a sale. No—we speak in union with Christ, with utter sincerity, sent by God and standing directly under God’s gaze.
  - *After:* Unlike so many others, we don’t peddle God’s word for profit. We speak sincerely, as sent by God, before God, united with Christ.
- **2 Cor 3:18 (Preserving Spirit/glory climax, removing `;` and `—`):**
  - *Before:* And all of us—with no veil covering our faces—behold the Lord’s glory as in a mirror, and are continually being transformed into his very likeness, advancing from glory into an ever-deeper glory; and this comes from the Lord, who is the Spirit.
  - *After:* We all, with unveiled faces, behold the Lord’s glory as in a mirror. We are being transformed into his image from glory to glory, just as from the Lord, the Spirit.
- **2 Cor 4:17 (Removing `For ` opener & trailing em-dash):**
  - *Before:* For our brief, light hardships right now are forging for us an eternal, immeasurable weight of glory that outweighs them beyond all imagination—
  - *After:* Our brief, light trouble produces for us an eternal weight of glory beyond all measure.
- **2 Cor 5:19 & 5:21 (Preserving reconciliation & imputation undiluted):**
  - *Before (5:19):* namely, that in Christ God was reconciling the entire world to himself, no longer holding people’s sins against them, and committing to us this message of reconciliation.
  - *After (5:19):* In Christ, God was reconciling the world to himself, not counting people’s sins against them, and placing the message of reconciliation in us.
  - *Before (5:21):* For our sake, God made the one who had never known sin to become sin itself, so that united with him we might become the very righteousness of God.
  - *After (5:21):* For our sake, God made the one who knew no sin to be sin, so that united with him we might become the righteousness of God.
- **2 Cor 6:16 (Crisp prose & uncontracted OT citation):**
  - *Before:* What kind of pact can God’s temple make with idols? None at all—for we ourselves are the living God’s temple! As God promised long ago: ‘I will make my home among them and walk in their midst; I will be their God, and they will be my very own people.’
  - *After:* What pact can God’s temple make with idols? We’re the living God’s temple! As God said, ‘I will live with them and walk among them. I will be their God, and they will be my people.’
- **2 Cor 8:2 (Tight, accurate, preserves Greek nuance):**
  - *Before:* Even while enduring a harsh trial of hardship, their overflowing joy combined with their rock-bottom poverty to spill over into astonishingly rich generosity.
  - *After:* Even in a severe test of hardship, their overflowing joy and extreme poverty welled up into a wealth of generosity.
- **2 Cor 9:7 (Removing em-dashes & padding):**
  - *Before:* Each person should give what they have freely decided in their own heart—never grudgingly or under pressure—because God delights in someone who gives with a glad heart.
  - *After:* Each person should give what they’ve decided in their heart, not reluctantly or under pressure. God loves a joyful giver.
- **2 Cor 11:23 (Rhetorical punch):**
  - *Before:* Are they servants of Christ? I sound out of my mind, yet I am far more so! I have labored far harder, been jailed far more often, endured countless beatings, and faced death time and again.
  - *After:* Servants of Christ? I sound out of my mind, yet I’m far more so! Harder labors, more jails, countless beatings, often near death.
- **2 Cor 12:9 (SR-GNT faithful grace/power anchor, uncontracted oracle):**
  - *Before:* Yet he has answered me, ‘My grace is all you need, for true power reaches its full strength in weakness.’ That is why I will gladly boast all the more about my weaknesses, so that the power of Christ may shelter me with its presence.
  - *After:* He told me, ‘My grace is enough for you, because power reaches its fullness in weakness.’ So I’ll gladly boast even more in my weaknesses, so Christ’s power may shelter me.
- **2 Cor 13:13–14 (Dignified Trinitarian benediction & Byzantine alignment):**
  - *After (13:13):* May the grace of the Lord Jesus Christ, the love of God, and the fellowship of the Holy Spirit be with all of you.
  - *After (13:14):* `[[May the grace of the Lord Jesus Christ, the love of God, and the fellowship of the Holy Spirit be with all of you. Amen.]]`

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("2CO", ch, src, tr)` plus structural, typographic, and glossary checks across all 13 chapters:

```text
SHA256 BEFORE: 758ddf259db1e15f32d44eec6f478e7665c78a838943988d022dd6950c8a5b0f
SHA256 AFTER : 758ddf259db1e15f32d44eec6f478e7665c78a838943988d022dd6950c8a5b0f
SHA256 MATCH : 100% IDENTICAL

  Ch |  V |  OLV | ODV_B | ODV_A |  Delta |  vsOLV |      ; |      — |  >=32w |     Audit
--------------------------------------------------------------------------------------------
  1  | 24 |  632 |   761 |   493 |  -268 |   -139 |  2→0   | 16→0   |  6→0   | e=0 w=0
  2  | 17 |  391 |   445 |   314 |  -131 |    -77 |  5→0   |  8→0   |  1→0   | e=0 w=0
  3  | 18 |  398 |   467 |   335 |  -132 |    -63 |  4→0   | 10→0   |  4→0   | e=0 w=0
  4  | 18 |  411 |   504 |   336 |  -168 |    -75 |  6→0   |  6→0   |  4→0   | e=0 w=0
  5  | 21 |  491 |   578 |   397 |  -181 |    -94 |  4→0   |  5→0   |  5→0   | e=0 w=0
  6  | 18 |  370 |   432 |   304 |  -128 |    -66 |  7→0   |  8→0   |  0→0   | e=0 w=0
  7  | 16 |  428 |   507 |   325 |  -182 |   -103 |  2→0   |  7→0   |  2→0   | e=0 w=0
  8  | 24 |  575 |   635 |   430 |  -205 |   -145 |  2→0   | 10→0   |  6→0   | e=0 w=0
  9  | 15 |  393 |   473 |   300 |  -173 |    -93 |  1→0   |  8→0   |  9→0   | e=0 w=0
 10  | 18 |  434 |   511 |   349 |  -162 |    -85 |  3→0   |  6→0   |  5→0   | e=0 w=0
 11  | 33 |  753 |   838 |   567 |  -271 |   -186 |  6→0   | 10→0   |  3→0   | e=0 w=0
 12  | 21 |  600 |   694 |   464 |  -230 |   -136 |  4→0   | 13→0   |  4→0   | e=0 w=0
 13  | 14 |  347 |   422 |   293 |  -129 |    -54 |  3→0   |  5→0   |  3→0   | e=0 w=0
--------------------------------------------------------------------------------------------
 TOT | 257| 6223 |  7267 |  4907 | -2360 |  -1316 | 49→0   | 112→0   | 52→0   | e=0 w=0
Delta %: -32.5%
Ratio min: 0.78 at 5:14 (14/18) | max: 2.00 at 11:25 (22/11)
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 13 chapters.
- **Poetry line counts (`\n`):** `0` `is_poetry: true` verses in 2CO; `0` `\n` mismatches.
- **Byzantine-only brackets:** `13:14` wrapped in `[[ ... ]]` with `Amen.` preserved.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Stiff Bible-ese openers:** Zero causal `For `, zero `Therefore`, zero `Behold`, zero `Indeed,`. (The sole `For` sentence opener is prepositional `For our sake,` in solemn `5:21`.)
- **Contractions:** Restrained, natural curly-apostrophe (`’`) contractions in conversational epistolary prose; zero contractions in all 11 OT citations, the Lord’s oracle (`12:9`), `5:21`, and both benedictions (`13:13–14`).
- **Pauline glossary locks:** Verified intact (`brothers and sisters`, `God’s holy people`, `good news`, `united with Christ`, `reconcile` / `reconciliation`, `right standing with God` / `righteousness`, `confident hope`, `church`, `grace`, `peace`, `fellowship`, `apostle`, `Satan`).

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **2CO 2:14** | leads us in Christ’s triumph | θριαμβεύοντι ἡμᾶς ἐν τῷ Χριστῷ | leads us as captives in Christ’s triumphal procession | Classic lexical debate on `θριαμβεύω`: either triumphant fellow-participants or conquered captives paraded in Christ’s victory (cf. Col 2:15). |
| **2CO 3:18** | behold the Lord’s glory as in a mirror | τὴν δόξαν Κυρίου κατοπτριζόμενοι | reflect the Lord’s glory as in a mirror | NT *hapax* `κατοπτριζόμενοι` (middle voice) primarily conveys *beholding* in a mirror, though many interpreters allow or favor the secondary nuance *reflecting* (cf. 4:4, 6). |
| **2CO 5:14** | one died for all, so all died | εἷς ὑπὲρ πάντων ἀπέθανεν, ἄρα οἱ πάντες ἀπέθανον | one died on behalf of all, and therefore all have died | `ἀπέθανον` can be read representationally (all died *in/with* Christ) or substitutionally (all were spiritually dead, or died to sin). ODV keeps Paul’s crisp logic open without over-specifying. |
| **2CO 5:19** | not counting people’s sins against them | μὴ λογιζόμενος αὐτοῖς τὰ παραπτώματα αὐτῶν | not charging their trespasses against them | Forensic/accounting verb `λογίζομαι` echoes Ps 32:2 LXX (`credit/debit`). `sins` improves ODV accessibility while `OLV` preserves `trespasses`. |
| **2CO 5:21** | made the one who knew no sin to be sin | τὸν μὴ γνόντα ἁμαρτίαν ὑπὲρ ἡμῶν ἁμαρτίαν ἐποίησεν | made the one who knew no sin to be a sin offering | LXX uses `ἁμαρτία` to render Hebrew *ḥaṭṭāʾt* (‘sin offering’, e.g., Lev 4:21; Isa 53:10). ODV keeps literal ‘to be sin’ to avoid narrowing the theological exchange. |
| **2CO 7:15** | with fear and trembling | μετὰ φόβου καὶ τρόμου | with deep reverence and awe | Idiomatic biblical pair echoing Ps 2:11 / Phil 2:12; ODV retains the vivid literal image while exegetical tradition understands humble respect toward Titus’s mission. |
| **2CO 12:7** | a thorn in my body | σκόλοψ τῇ σαρκί | a stake in the flesh | `σκόλοψ` denotes either a sharp splinter/thorn or a pointed stake/impaling rod (LSJ). `thorn` is established English idiom; `flesh` (`σάρξ`) spans physical body and mortal weakness. |
| **2CO 12:9** | power reaches its fullness in weakness | ἡ γὰρ δύναμις ἐν ἀσθενείᾳ τελεῖται | my power is made perfect in weakness *(Byz.)* | SR-GNT omits possessive `μου` and reads `τελεῖται` (`is brought to completion`); the Byzantine Majority Text reads `ἡ γὰρ δύναμίς μου ... τελειοῦται`. ODV strictly follows SR-GNT. |
