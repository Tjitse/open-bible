# John 15–21 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/JHN/ch_15.json` through `ch_21.json` (`224` verses across 7 chapters; `26` poetry verses in John 17; `0` `byzantine_only` / `omitted_both` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_15.json`–`ch_21.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `caad5217d859e37dbe34823310428a702aa823bb1ad1d78156aedb9f3311f3ea` |
| **After** | `caad5217d859e37dbe34823310428a702aa823bb1ad1d78156aedb9f3311f3ea` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **JHN 15** | 27 | 627 | 688 | **530** | −158 (−23.0%) | 7 → **0** | 9 → **0** | 3 → **0** |
| **JHN 16** | 33 | 846 | 916 | **650** | −266 (−29.0%) | 6 → **0** | 10 → **0** | 2 → **0** |
| **JHN 17** | 26 | 673 | 704 | **599** | −105 (−14.9%) | 2 → **0** | 17 → **0** | 6 → **0** |
| **JHN 18** | 40 | 969 | 1,002 | **775** | −227 (−22.7%) | 1 → **0** | 5 → **0** | 1 → **0** |
| **JHN 19** | 42 | 1,064 | 1,077 | **838** | −239 (−22.2%) | 1 → **0** | 8 → **0** | 3 → **0** |
| **JHN 20** | 31 | 747 | 777 | **616** | −161 (−20.7%) | 3 → **0** | 8 → **0** | 4 → **0** |
| **JHN 21** | 25 | 742 | 790 | **559** | −231 (−29.2%) | 6 → **0** | 8 → **0** | 7 → **0** |
| **TOTAL** | **224** | **5,668** | **5,954** | **4,567** | **−1,387 (−23.3%)** | **26 → 0** | **65 → 0** | **26 → 0** |

- **ODV vs. OLV shift:** From **+286 words bloated** above OLV to **−1,101 words tighter** than OLV.
- **Word-to-Greek ratio range (all 224 verses):** `0.67` (`18:16`, `20:28`, `21:2`) to `1.89` (`20:5`) — strictly inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples

- **John 15:4–5 (Eliminating semicolons, em-dashes, and bloat; keeping `I am` uncontracted):**
  - *Before (15:5):* I am the vine, and you are the branches. Anyone who stays in me, with me remaining in them, will yield an abundant harvest—because severed from me, you are powerless to produce a single thing.
  - *After (15:5):* I am the vine, and you’re the branches. Whoever remains in me, and I in them, bears much fruit. Apart from me, you can’t do anything.
- **John 16:7 & 16:33 (Tightening dialogue, removing em-dashes, adding natural contractions):**
  - *Before (16:7):* Still, I am telling you the plain truth: my departure is truly for your benefit. Unless I leave, the Advocate and Helper will not come to you; once I go, however, I will send him straight to you.
  - *After (16:7):* Still, I’m telling you the truth: it’s for your good that I leave. If I don’t go, the Advocate and Helper won’t come to you. If I go, I’ll send him to you.
  - *Before (16:33):* I have spoken all of this so that you may find deep peace in me. In the world you endure crushing pressure and hardship—yet hold firm with confidence: I have already won the victory over the world.’
  - *After (16:33):* I’ve told you all this so you’ll have peace in me. In the world you’ll face trouble. Take heart! I’ve conquered the world.’
- **John 17:1, 17:19, 17:24 (High Priestly Prayer — restoring exact `\n` poetry line breaks, dignified & uncontracted):**
  - *Before (17:19):* And on their behalf I am consecrating myself—offering myself to God—so that they too may be genuinely consecrated in truth. *(0 `\n`, 1 em-dash)*
  - *After (17:19):* On their behalf I consecrate myself,\nso that they too may be consecrated in truth. *(exact 1 `\n` matching `literary`, 0 em-dashes)*
  - *Before (17:24):* Father, it is my desire that the whole company you have given me be right where I am, with me, so that they may witness my radiant glory—the glory you gave me because you loved me before the world’s foundation was laid. *(42w, 0 `\n`)*
  - *After (17:24):* Father, I want those you have given me\nto be with me where I am.\nMay they see my radiant glory, which you gave me\nbecause you loved me\nbefore the world was founded. *(exact 4 `\n` matching `literary`, split to 15w + 20w)*
- **John 18:36 (Regal uncontracted kingship statement, trimming padding):**
  - *Before:* Jesus answered, ‘My kingdom does not originate from this world. If it did, my own attendants would be fighting to keep me from being handed over to the Jewish leaders. As it is, my royal rule comes from another realm altogether.’
  - *After:* Jesus answered, ‘My kingdom is not from this world. If it were, my guards would fight to keep me from the Jewish leaders. As it is, my kingdom is not from here.’
- **John 19:30 (`Τετέλεσται!` rendered crisply without verbose expansion):**
  - *Before:* When Jesus had taken the sour wine, he declared, ‘It has been brought to completion!’ Then he bowed his head and gave up his spirit.
  - *After:* When Jesus took the sour wine, he said, ‘It is finished!’ Then he bowed his head and gave up his spirit.
- **John 20:25 (Splitting/tightening 34w sentence while preserving every Greek detail):**
  - *Before:* Again and again the other disciples told him, ‘We have seen the Lord!’ But Thomas insisted, ‘Unless I see the nail scars in his hands with my own eyes, press my finger into the wounds left by the nails, and reach my hand into his pierced side, I will never believe it!’
  - *After:* The others said, ‘We’ve seen the Lord!’ ‘Unless I see the nail marks in his hands, put my finger there, and my hand in his side, I won’t believe,’ he replied.
- **John 21:15–17 & 21:23 (Preserving `ἀγαπάω`/`φιλέω` shift, tightening prose, restoring `brothers and sisters`):**
  - *Before (21:23):* Because of this, a rumor spread among the community of believers that this disciple would never die. Jesus, however, had not actually said that he would not die; he had simply said, ‘If I want him to stay alive until I return, what concern is that of yours?’
  - *After (21:23):* So the rumor spread among the brothers and sisters that this disciple would not die. Yet Jesus had not said that. He only said, ‘If I want him to stay until I return, what’s that to you?’

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("JHN", ch, src, tr)` plus structural, typographical, quote-stack, contraction, and glossary checks across all 7 chapters:

```text
SHA256 BEFORE: caad5217d859e37dbe34823310428a702aa823bb1ad1d78156aedb9f3311f3ea
SHA256 AFTER : caad5217d859e37dbe34823310428a702aa823bb1ad1d78156aedb9f3311f3ea
SHA256 MATCH : True

JHN 15: v=27 | OLV= 627 | ODV  688-> 530 (vs OLV  -97) | ;=7->0 —= 9->0 | >=32w=3->0 | r=[0.80(16), 1.50(17)] | errs=0 warns=0
JHN 16: v=33 | OLV= 846 | ODV  916-> 650 (vs OLV -196) | ;=6->0 —=10->0 | >=32w=2->0 | r=[0.82(6), 1.83(1)]   | errs=0 warns=0
JHN 17: v=26 | OLV= 673 | ODV  704-> 599 (vs OLV  -74) | ;=2->0 —=17->0 | >=32w=6->0 | r=[0.82(17), 1.57(22)] | errs=0 warns=0
JHN 18: v=40 | OLV= 969 | ODV 1002-> 775 (vs OLV -194) | ;=1->0 —= 5->0 | >=32w=1->0 | r=[0.67(16), 1.38(4)]  | errs=0 warns=0
JHN 19: v=42 | OLV=1064 | ODV 1077-> 838 (vs OLV -226) | ;=1->0 —= 8->0 | >=32w=3->0 | r=[0.75(25), 1.67(29)] | errs=0 warns=0
JHN 20: v=31 | OLV= 747 | ODV  777-> 616 (vs OLV -131) | ;=3->0 —= 8->0 | >=32w=4->0 | r=[0.67(28), 1.89(5)]  | errs=0 warns=0
JHN 21: v=25 | OLV= 742 | ODV  790-> 559 (vs OLV -183) | ;=6->0 —= 8->0 | >=32w=7->0 | r=[0.67(2), 1.50(14)]  | errs=0 warns=0
TOTAL : v=224 | OLV=5668 | ODV 5954->4567 (delta -1387, vs OLV -1101) | ;=26->0 —=65->0 | >=32w=26->0

GLOBAL RATIO RANGE: [0.67 (18:16), 1.89 (20:5)]
POETRY PARITY: 26/26
GLOSSARY CHECKS: 44/44 PASSED
ISSUES (0)
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Poetry line counts (`\n`):** `26/26` `is_poetry: true` verses in John 17 match `literary` `\n` count exactly (up from `0/26` before polish).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% stack-balanced across all 7 chapters; `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Text-critical brackets:** `0` `byzantine_only` / `omitted_both` verses in JHN 15–21.
- **Glossary locks (`JHN_glossary.json`):** `44/44` targeted checks verified intact (`true and genuine`, `vine`, `remain`, `servants`/`friends`, `Advocate and Helper`, `Spirit of truth`, `testify`, `very beginning`, `I tell you the solemn truth`, `loves dearly`, `appointed hour`, `all humanity`, `eternal life`, `radiant glory`, `Consecrate`, `I am`, `Jewish leaders`, `temple courts`, `from above`, `miraculous signs`, `Messiah`, `Son of God`, `true life`, `brothers and sisters`).
- **Dialogue contractions:** Consistent curly-apostrophe (`’`) contractions inside spoken prose dialogue; `0` contractions in narrative prose; uncontracted cadence preserved in John 17 (High Priestly Prayer), OT quotations (`15:25`, `19:24`, `19:36`, `19:37`), divine `I am` / echoing `I am not` (`15:1`, `15:5`, `18:5–8`, `18:17`, `18:25`), and Pilate's/Jesus's formal declarations (`18:36`, `19:22`, `19:30`).

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **John 15:2** | `He cuts off` | αἴρει | `He lifts up` | Verb `αἴρω` ordinarily means “take away / lift up”; Johannine wordplay with `καθαίρει` (“prunes clean”) favors removal of barren shoots, though some interpreters suggest lifting drooping vines off the ground. |
| **John 17:2** | `so that to everyone you have given him you may grant eternal life` | ἵνα πᾶν ὃ δέδωκας αὐτῷ, δῷς αὐτῷ ζωὴν αἰώνιον | `so that he may give eternal life to all you have given him` (Byz. `δῴη` / var. `δώσει`) | SR-GNT reads second-person subjunctive `δῷς` (“you [Father] may give”); Byzantine Majority Text and many translations adopt third-person `δῴη` (“he [Son] may give”). |
| **John 18:37** | `You say I’m a king` | Σὺ λέγεις ὅτι βασιλεύς εἰμι | `You say so, because I am a king` | Conjunction `ὅτι` may introduce indirect speech (“that I am a king”) or give the ground (“because I am a king”). Both acknowledge Jesus’s kingship while reframing it around truth. |
| **John 19:14** | `about noon` | ὥρα ἦν ὡς ἕκτη | `about six in the morning` / `about the sixth hour` | Under Jewish sunrise reckoning, the sixth hour is around noon (matching SR-GNT/Alexandrian/Byzantine witnesses); some harmonizations with Mark 15:25 propose Roman midnight reckoning (6 a.m.). |
| **John 19:29** | `a hyssop stalk` | ὑσσώπῳ | `a javelin` (conjecture `ὑσσῷ`) | Overwhelming manuscript attestation (`𝔓⁶⁶`, `ℵ`, `A`, `B`, `𝔐`) reads `ὑσσώπῳ` (“hyssop”), evoking the Passover hyssop branch of Exodus 12:22 rather than a Roman spear. |
| **John 20:17** | `Stop clinging to me` | Μή μου ἅπτου | `Do not touch me` / `Do not hold on to me` | Present imperative with `μή` forbids ongoing clinging rather than physical contact itself (contrast `20:27`), signaling Mary must release Jesus’s former earthly presence as he ascends to the Father. |
| **John 20:31** | `so you may keep believing` | ἵνα πιστεύητε | `so you may come to believe` (var. aorist `πιστεύσητε`) | Major verbal-aspect crux: SR-GNT adopts present subjunctive `πιστεύητε` (ongoing faith/perseverance); other early witnesses (`ℵ²`, `A`, `C`, `D`, `𝔐`) read aorist `πιστεύσητε` (ingressive faith). |
| **John 21:15–17** | `love` (`ἀγαπάω`) vs. `love dearly` (`φιλέω`) | ἀγαπᾷς με / φιλῶ σε / φιλεῖς με | `love` for both verbs | John uses `ἀγαπάω` and `φιλέω` with broad semantic overlap elsewhere (`3:35`/`5:20`; `11:5`/`11:36`); ODV subtly marks the lexical shift on Jesus’s third question without endorsing rigid lexical dichotomies. |
