# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 13

- **Input Draft:** `translations/nt/JHN/drafts/ch_13.json` (`translator_model`: `Gemini Neon (High)`)
- **Canonical Output:** `translations/nt/JHN/ch_13.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_13.json` (SR-GNT, 38 verses, 657 tokens, 22 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after **22 field edits across 18 verses** addressing verbal aspect, dropped particles, OAV `[brackets]`, locked glossary fidelity, SR-GNT vs. Byzantine accuracy, and clean-room rephrasing of ESV/NIV/NRSV/NASB/NLT echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 38 / 38 contiguous (`13:1–38`) |
| Pericope coverage | 5 contiguous pericopes (`P1: 1–11`, `P2: 12–20`, `P3: 21–30`, `P4: 31–35`, `P5: 36–38`) |
| `byzantine_only` flags | PASS (all 38 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches; `end_single=0`, `end_double=0`, `problems=0` across all 3 tiers) |
| Stray noun `faith` (`πίστις` = 0× in John) | 0 occurrences across OAV, OLV, ODV |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.89x–1.80x` (avg `1.35x`), OLV `0.76x–1.79x` (avg `1.33x`), ODV `0.94x–2.12x` (avg `1.47x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **`VAR-13.10` (`εἰ μὴ τοὺς πόδας` + `λούω` vs. `νίπτω`):** PASS. All three tiers follow SR-GNT’s footwashing exception (`εἰ μὴ τοὺς πόδας νίψασθαι`) and preserve the contrast between whole-body bathing (`λελουμένος`, `λούω`) and foot rinsing (`νίψασθαι`, `νίπτω`). Polished all three tiers: OAV `wholly clean`, OLV restored adversative `but` (fixing flattened causal `for`) + `except to rinse his feet`, ODV `clean from head to foot` (fixing `the rest of them`). `exegetical_note` documents both Byzantine `ἤ` and the shorter Sinaiticus/Origen/Tertullian omission.
- **`VAR-13.32` (shorter SR-GNT omitting `Εἰ ὁ θεὸς ἐδοξάσθη ἐν αὐτῷ`):** PASS. All three tiers omit the conditional staircase clause per P66, ℵ*, B, C*, D, L, W, X, Old Latin, `syr^s`, `cop^sa`; `exegetical_note` accurately documents the Byzantine/Vulgate/ℵ²/A/C² addition and reflexive `ἐν αὑτῷ` vs. `ἐν ἑαυτῷ`.
- **`κόλπος` (13:23; glossary #20):** PASS. Forms the architectural inclusio with 1:18: OAV `in the bosom of Jesus`, OLV `at Jesus’ intimate side`, ODV `in closest intimacy right beside Jesus`.
- **`τεκνία` (13:33; glossary context):** PASS. Preserves tender diminutive vocative (`Little-children` / `Little children` / `My little children`), distinct from Christological `υἱός` and believer `τέκνα θεοῦ`.
- **`ἐγώ εἰμι` (13:19; glossary #28):** PASS. Preserved absolute and undiluted (`that I am`) across all three tiers, matching Isa 43:10 LXX and echoing 8:24, 28, 58.
- **`ἐντολή` (13:34; glossary #47) & `ἀγαπάω / ἀγάπη` (13:1, 23, 34, 35; glossary #33):** PASS. Locked `commandment` (OAV/OLV) / `command` (ODV) and `love` across all occurrences; aspect contrast `ἀγαπᾶτε` (present subjunctive) vs. `ἠγάπησα` (aorist) preserved transparently in OAV.
- **Key SR-GNT vs. Byzantine checks confirmed (21 `has_byzantine_diff` verses, all documented):** `13:1` aorist `ἦλθεν`, `13:2` present participle `γινομένου` + nominative `Ἰούδας Σίμωνος Ἰσκαριώτης`, `13:3` omits `ὁ Ἰησοῦς`, `13:6` asyndetic `Λέγει αὐτῷ`, `13:11` recitative `ὅτι`, `13:12` finite `καὶ ἀνέπεσεν` + `πάλιν εἶπεν` (OLV realigned to SR-GNT!), `13:19` `πιστεύσητε ὅταν γένηται`, `13:20` `ἄν τινα`, `13:23` partitive `εἷς ἐκ`, `13:25` `οὖν`, `13:26` simple `βάψας` + genitive `Ἰσκαριώτου`, `13:29` anarthrous `Ἰούδας`, `13:30` `ἐξῆλθεν εὐθύς`, `13:31` `Ὅτε οὖν ... Ἰησοῦς`, `13:36` `ἀκολουθήσεις δὲ ὕστερον`, `13:37` `ὁ Πέτρος`, `13:38` historical present `Ἀποκρίνεται` + simple `ἀρνήσῃ` (closing quote `’` verified balanced across all three tiers!).
- **Additional locked lemmas verified:** `δοῦλος` / `ἀπόστολος` (13:16), `μαθητής` (13:5, 22, 23, 35), `μαρτυρέω` (13:21, polished ODV `testified openly` to remove doubled `solemn`), `Ἰουδαῖος` authorities register (13:33), `γινώσκω / οἶδα` (13:7, 12, 28, 35 — sharpened OLV 13:7!), `αἰών` (13:8), `νῦν` / `ὥρα` (13:1, 31, 36), `ἄρτος` (13:18), `ὕδωρ` (13:5), `πνεῦμα` (13:21), `κόσμος` (13:1), `ψυχή` vs. `ζωή` (13:37–38).

## 3. Itemized Audit Changes (22 Field Edits Across 18 Verses)

| Verse | Field | Category | Before | After | Rationale |
|---|---|---|---|---|---|
| **13:1** | `literary` | Clean-Room / Lexical Fidelity | `Now before the festival of the Passover, Jesus, knowing that his hour had come to depart out of this world to the Father, having loved his own who were in the world, loved them utterly, to the very end.` | `Now before the Passover festival, Jesus knew that his hour had come to pass out of this world to the Father. Having loved his own who were in the world, he loved them utterly, to the very end.` | Break ESV periodic echo and echo μεταβαίνω ('pass out', Passover wordplay). |
| **13:1** | `dynamic` | Clean-Room Originality | `he now showed them the fullest reach of his love,` | `he loved them completely,` | Break NIV echo ('showed them the full extent of his love'). |
| **13:4** | `literary` | Clean-Room / Lexical Fidelity | `rose from the table, laid aside his outer garments, and taking a linen towel, tied it around his waist.` | `got up from the supper, laid aside his outer garments, took a linen towel, and wrapped it around himself.` | Break ESV echo, preserve τοῦ δείπνου ('the supper') and reflexive ἑαυτόν ('himself'). |
| **13:5** | `analytical` | Verbal Aspect / Clarity | `with which he was having-been-girded.` | `with which he had been girded.` | Render periphrastic pluperfect ἦν διεζωσμένος in natural transparent English. |
| **13:6** | `literary` | Syntax / Aspect / Clean-Room | `who said to him, ‘Lord, are you going to wash my feet?’` | `who said to him, ‘Lord, you—are you washing my feet?’` | Capture emphatic σύ μου juxtaposition and present νίπτεις while breaking ESV/NRSV echo. |
| **13:7** | `literary` | Clean-Room / Glossary | `‘What I am doing you do not grasp right now, but afterward you will understand.’` | `‘What I am doing you do not know right now, yet afterward you will come to understand.’` | Break ESV/NASB echo and preserve οἶδα vs. γινώσκω shift (glossary #11). |
| **13:8** | `literary` | Style / Clean-Room | `‘Never—not forever—shall you wash my feet!’ Jesus answered him, ‘Unless I wash you, you have no share with me.’` | `‘Never, for all time, shall you wash my feet!’ Jesus replied to him, ‘If I do not wash you, you share no portion with me.’` | Polish awkward 'Never—not forever', break verbatim ESV ('you have no share with me'), echo Hebrew ḥēleq ('portion'). |
| **13:10** | `analytical` | Style / Clarity | `rather he is clean whole;` | `rather he is wholly clean;` | Smooth awkward 'clean whole' for καθαρὸς ὅλος. |
| **13:10** | `literary` | Particle / VAR-13.10 / Lexical | `needs only to wash his feet, for he is wholly clean;` | `has no need except to rinse his feet, but is wholly clean;` | Restore adversative ἀλλʼ ('but', not causal 'for'), preserve VAR-13.10 εἰ μή ('except'), and distinguish νίπτω ('rinse') from λούω ('bathed'). |
| **13:10** | `dynamic` | Lexical Fidelity | `the rest of them is completely clean.` | `rather, they are clean from head to foot.` | Correct 'the rest of them' to reflect καθαρὸς ὅλος ('wholly clean'). |
| **13:12** | `literary` | SR-GNT Fidelity | `put his outer garments back on, and reclined once more at the table, he said to them, ‘Do you understand what I have done for you?` | `taken up his outer garments, and reclined at table, he spoke to them again: ‘Do you understand what I have done to you?` | Align πάλιν placement with SR-GNT (modifying εἶπεν) rather than Byzantine ἀναπεσὼν πάλιν, and match ὑμῖν ('to you'). |
| **13:14** | `literary` | Clean-Room / Lexical Fidelity | `If I, then—your Lord and Teacher—have washed your feet, you also ought to wash one another’s feet.` | `If I, then—the Lord and the Teacher—have washed your feet, you too are bound to wash one another’s feet.` | Break verbatim ESV echo, preserve articular titles ὁ Κύριος καὶ ὁ Διδάσκαλος and force of ὀφείλετε. |
| **13:16** | `literary` | Clean-Room / Glossary | `no servant is greater than his master, nor is a messenger greater than the one who sent him.` | `no slave outranks his master, nor does a commissioned envoy outrank the one who sent him.` | Break ESV echo, highlight δοῦλος ('slave', glossary #54) and non-titular šālîaḥ ἀπόστολος ('envoy'). |
| **13:18** | `literary` | Aspect / Clean-Room | `“The one who shares bread with me has lifted up his heel against me.”` | `“The one who eats bread with me has raised his heel against me.”` | Preserve present participle τρώγων ('eats') and break ESV phrasing. |
| **13:21** | `dynamic` | Style / Glossary | `He declared solemnly, ‘I tell you the solemn truth:` | `He testified openly, ‘I tell you the solemn truth:` | Remove doubled 'solemn' and honor forensic ἐμαρτύρησεν ('testified', glossary #7). |
| **13:26** | `literary` | Lexical Fidelity | `this piece of bread` | `the morsel of bread` | Match definite article τό (not demonstrative 'this') and echo ψωμίον consistently. |
| **13:26** | `dynamic` | Lexical Fidelity | `this piece of bread` | `a piece of bread` | Remove ungrounded demonstrative 'this' (Greek reads τὸ ψωμίον). |
| **13:29** | `literary` | Dropped Particle / Consistency | `Since Judas kept the common purse, some supposed` | `For since Judas kept the money box, some supposed` | Restore dropped explanatory particle γάρ ('For') and unify 'money box' with 12:6. |
| **13:33** | `literary` | Clean-Room / Syntax | `so now I say to you.` | `so I tell you now.` | Break ESV echo and reflect final placement of ἄρτι. |
| **13:34** | `literary` | Clean-Room Originality | `A new commandment I give to you, that you love one another: just as I have loved you, so you also must love one another.` | `A new commandment I am giving you: love one another; just as I have loved you, so you must love one another.` | Break verbatim ESV echo while retaining locked ἐντολή, δίδωμι, and ἀγαπάω. |
| **13:35** | `literary` | Preposition Fidelity / Clean-Room | `if you have love for one another.’` | `if you have love among one another.’` | Preserve Greek preposition ἐν ἀλλήλοις ('among one another') and break verbatim ESV echo. |
| **13:36** | `literary` | Clean-Room Originality | `yet you shall follow afterward.’` | `later, though, you will follow.’` | Break ESV echo while preserving δέ contrast. |
