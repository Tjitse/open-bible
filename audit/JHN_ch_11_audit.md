# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 11

- **Input Draft:** `translations/nt/JHN/drafts/ch_11.json` (`translator_model`: `Gemini Neon (High)`)
- **Canonical Output:** `translations/nt/JHN/ch_11.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_11.json` (SR-GNT, 57 verses, 942 tokens, 32 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after **60 field edits across 47 verses** addressing verbal aspect, particles, emphatic pronouns, lexical boundaries, SR-GNT vs. Byzantine fidelity, and clean-room rephrasing of ESV/NIV/NRSV/NASB/NLT echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 57 / 57 contiguous (`11:1–57`) |
| Pericope coverage | 6 contiguous pericopes (`P1: 1–16`, `P2: 17–27`, `P3: 28–37`, `P4: 38–44`, `P5: 45–53`, `P6: 54–57`) |
| `byzantine_only` flags | PASS (all 57 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches; `end_sq=0`, `end_dq=0`, `bad_depth=0` across all 3 tiers) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.77x–1.78x` (avg `1.26x`), OLV `0.85x–1.78x` (avg `1.25x`), ODV `0.92x–1.86x` (avg `1.32x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **`ἀγαπάω` vs. `φιλέω` (11:3, 5, 36):** PASS. Marked consistently across all three tiers without implying an artificial hierarchy: `φιλέω` (`11:3` `ὃν φιλεῖς`, `11:36` `ἐφίλει`) rendered `have-affection-for [love]` / `was having-affection-for [loving]` (OAV) and `love dearly` / `dearly loved` (OLV/ODV), contrasting cleanly with `ἀγαπάω` (`11:5` `Ἠγάπα`) rendered `was loving` (OAV), `loved` (OLV), and `deeply loved` (ODV).
- **`ἐμβριμάομαι` (11:33, 38):** PASS. Zero flattening to polite grief/sighing (`deeply moved`). Rendered with authentic stern indignation across all three tiers: `indignantly-stirred` (OAV), `stirred with indignation` (OLV, tightened for exact parallelism across vv. 33 & 38), and `fierce indignation` (ODV). Active reflexive `ἐτάραξεν ἑαυτόν` (`11:33`) preserved in OAV/OLV.
- **`δακρύω` (11:35):** PASS. Strictly distinguished from `κλαίω` (`wail / weep`, `11:31, 33`): `Jesus shed tears.` (OAV), `Jesus burst into tears.` (OLV — ingressive aorist), and `Tears spilled from Jesus’ eyes.` (ODV).
- **`τέκνα τοῦ θεοῦ` (11:52):** PASS. Strict Christological lexical boundary (`#63`) upheld: `children of God` across all three tiers (never `sons`), clearly distinguished from `ὁ Υἱὸς τοῦ Θεοῦ` (`11:4, 27`).
- **`Ἰουδαῖος` contextual registers (`#21`):** PASS. Authorities seeking to stone Jesus (`11:8`), ordinary Jewish mourners/neighbors (`11:19, 31, 33, 36, 45`), regional Judea (`11:54`), and Jewish Passover festival (`11:55`) distinguished cleanly across all tiers.
- **Additional locked lemmas verified:** `ζωή` (`#4`, `11:25`), `φῶς` (`#5`, `11:9–10`), `πιστεύω` (`#8`, `11:15, 25–27, 40, 42, 45, 48`), `κόσμος` (`#10`, `11:9, 27`), `γινώσκω / οἶδα` (`#11`, `11:22, 24, 42, 49, 57`), `δόξα / δοξάζω` (`#16 / #38`, `11:4, 40`), `θεάομαι` (`#17`, `11:45`), `μένω` (`#23`, `11:6, 54` — eliminated stray `remained` in `11:20`), `ἀκολουθέω` (`#24`, `11:31`), `εὑρίσκω` (`#25`, `11:17`), `σημεῖον` (`#27`, `11:47`), `ἐγώ εἰμι` (`#28`, `11:25`), `αἰών` (`#29`, `11:26`), `πνεῦμα` (`#31`, `11:33`), `ὥρα / νῦν` (`#37`, `11:8–9, 22`), `παρρησία` (`#39`, `11:14, 54`), `μαθητής` (`#41`, `11:7–8, 12, 16, 54`), `ἐντολή` (`#47`, `11:57`), `πέμπω / ἀποστέλλω` (`#48`, `11:3, 42`), `ὀφθαλμός / τυφλός` (`#51`, `11:37, 41`), `ἀνάστασις` (`#52`, `11:24–25`), `δίδωμι` (`#53`, `11:22, 57`), `ἑορτή` (`#54`, `11:56`), `σῴζω` (`#56`, `11:12`), `φίλος` (`#57`, `11:11`), `λαλέω / λέγω` (`#60`, cleaned up `11:11, 42–43, 49, 56`), `πατήρ` (`#62`, `11:41`).
- **Key SR-GNT vs. Byzantine checks confirmed:** `11:2, 19, 28, 31, 32, 45` `Μαριάμ`, `11:12` `οἱ μαθηταὶ αὐτῷ` (corrected ODV `His` → `The`), `11:17` `τέσσαρας ἤδη ἡμέρας`, `11:18` anarthrous `Βηθανία`, `11:19` `πρὸς τὴν Μάρθαν καὶ Μαριάμ`, `11:21` aorist `ἀπέθανεν`, `11:22` omits Byz `Ἀλλά` (corrected OLV/ODV `Yet` → `And`), `11:28` singular `τοῦτο`, `11:29` `δέ ... ἠγέρθη ... ἤρχετο`, `11:30` retains `ἔτι`, `11:31` `δόξαντες`, `11:37` `ἐδύνατο`, `11:39` `τοῦ τετελευτηκότος` (differentiated in OAV from v. 44), `11:41` omits Byz `οὗ ἦν ὁ τεθνηκὼς κείμενος`, `11:44` asyndetic `Ἐξῆλθεν` and retains 2nd `αὐτόν`, `11:45` omits Byz `ὁ Ἰησοῦς` (corrected OLV `Jesus` → `he`), `11:46` anarthrous `Ἰησοῦς`, `11:50` `λογίζεσθε ... ὑμῖν` (`for you`), `11:53` `ἐβουλεύσαντο`, `11:54` `ἔμεινεν ... μετὰ τῶν μαθητῶν` (omits Byz `αὐτοῦ`), `11:57` plural `ἐντολὰς` (omits Byz `καί`).

## 3. Itemized Audit Changes (60 Field Edits Across 47 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **11:1** | OLV | Close to ESV (`Now a certain man was ill, Lazarus of Bethany...`) | `There was a certain man who lay ill, Lazarus of Bethany, from the village of Mary and her sister Martha.` |
| **11:2** | OLV | Added `this` before `Mary`; close to ESV | `This was the Mary who anointed the Lord with fragrant ointment and dried his feet with her hair, and her brother Lazarus lay ill.` |
| **11:3** | ODV | Prematurely introduced `friend` (`φίλος`, first used in v. 11) and `very` | `So the sisters sent a message to Jesus: ‘Lord, the one you love dearly is ill.’` |
| **11:4** | OLV | Exact ESV verbatim | `Upon hearing this, Jesus said, ‘This sickness does not end in death; rather, it serves the glory of God, so that the Son of God may be glorified through it.’` |
| **11:6** | OLV | `Yet` misrendered inferential `οὖν` as adversative; echoed ESV | `So when he heard that Lazarus was ill, he remained where he was for two more days.` |
| **11:7** | OLV | Exact ESV verbatim & flattened historical present `λέγει` | `Then afterward he says to the disciples, ‘Let us go back to Judea.’` |
| **11:9** | OLV | Close to ESV/NRSV | `Jesus replied, ‘Does the day not have twelve hours? Whoever walks by day does not stumble, because they see the light of this world.` |
| **11:10** | OLV | Harmonized parallel structure with v. 9 | `Yet whoever walks by night stumbles, because the light is not in them.’` |
| **11:11** | OLV | Used `spoke` (`λαλέω`) for `λέγει`, flattened historical present, and added unattested `again` | `After saying these things, he then says to them, ‘Our friend Lazarus has fallen asleep, yet I am going to awaken him.’` |
| **11:12** | OLV, ODV | OLV echoed ESV; ODV read Byz `αὐτοῦ` (`His disciples`) instead of SR-GNT `αὐτῷ` | OLV: `So the disciples replied to him, ‘Lord, if he has fallen asleep, he will be restored.’`; ODV: `The disciples replied, ‘Lord, if he is sleeping, that means he will pull through!’` |
| **11:13** | OLV, ODV | OLV echoed ESV `taking rest in ... sleep`; differentiated ODV | OLV: `Now Jesus had spoken of his death, whereas they assumed he meant the repose of sleep.`; ODV: `...thought he meant getting restful sleep.` |
| **11:14** | OLV | Exact ESV verbatim | `Then Jesus said openly to them, ‘Lazarus is dead,` |
| **11:15** | OLV | Exact ESV verbatim (`and for your sake I am glad...`) | `and for your sake I rejoice that I was not there, so that you may believe. Yet let us go to him.’` |
| **11:16** | OLV | Near-verbatim ESV/NRSV; added `his` not in SR-GNT | `So Thomas, called Didymus—the Twin—said to the fellow disciples, ‘Let us go as well, so that we may die with him.’` |
| **11:18** | ODV | Near-verbatim NIV (`less than two miles`) | `Bethany was close to Jerusalem, only about a mile and three-quarters away.` |
| **11:19** | OLV, ODV | OLV echoed ESV; ODV `So` misrendered `δὲ` as inferential | OLV: `Now many among the Judeans had come to Martha and Mary to console them over their brother.`; ODV: `Meanwhile, many Jewish neighbors from Jerusalem had come out to comfort Martha and Mary in the loss of their brother.` |
| **11:20** | OLV, ODV | OLV exact ESV verbatim & used `remained` (`μένω` collision) for `ἐκαθέζετο`; differentiated ODV | OLV: `So when Martha heard that Jesus was on his way, she went out to meet him, while Mary kept sitting inside the house.`; ODV: `As soon as Martha heard that Jesus was approaching...` |
| **11:21** | OLV | Dropped inferential `οὖν` & verbatim ESV/NIV/NRSV opening | `So Martha said to Jesus, ‘Lord, if you had been here, my brother would not have died.` |
| **11:22** | OLV, ODV | `Yet` implied Byz `Ἀλλὰ` against SR-GNT `καὶ νῦν` | OLV: `And even now I know that whatever you ask of God, God will grant to you.’`; ODV: `And even now, I know that God will grant you whatever you ask of him.’` |
| **11:23** | OLV | Verbatim ESV/NIV/NRSV & flattened historical present `Λέγει` | `Jesus says to her, ‘Your brother will rise again.’` |
| **11:24** | OLV | Verbatim ESV/NRSV & flattened historical present `Λέγει` | `Martha says to him, ‘I know that he will rise again in the resurrection on the last day.’` |
| **11:25** | OLV | Echoed ESV cadence (`though they die, yet shall they live`) | `Jesus said to her, ‘I am the resurrection and the life. Whoever believes in me will live, even if they die,` |
| **11:27** | OAV, OLV, ODV | Muted emphatic `ἐγὼ`; OLV flattened historical present `Λέγει` & echoed ESV/NRSV; ODV shifted present participle `ἐρχόμενος` to past `was to come` | OAV: `...I myself have come-to-believe [and still believe]...`; OLV: `She says to him, ‘Yes, Lord; I myself have come to believe that you are the Christ, the Son of God, the One coming into the world.’`; ODV: `...the One who is coming into the world.’` |
| **11:29** | OLV | Dropped `δέ` & flattened imperfect `ἤρχετο` | `Now as soon as Mary heard this, she rose quickly and was on her way to him.` |
| **11:30** | OLV | `For` implied `γάρ` instead of `δέ`; echoed ESV | `Now Jesus had not yet entered the village, but was still at the spot where Martha had met him.` |
| **11:31** | OLV, ODV, Note | OLV exact ESV/NRSV echo; differentiated ODV; note plural typo `v. 42, 45` | OLV: `So the Judeans who had been comforting her inside the house, seeing Mary stand up hastily and go out, followed her—supposing she was heading to the tomb to weep there.`; ODV: `...going to the tomb to weep...`; Note: `(serving vv. 42, 45)` |
| **11:32** | OLV | Exact ESV/NIV echo | `So once Mary arrived where Jesus was and saw him, she dropped down at his feet and said to him, ‘Lord, if you had been here, my brother would not have died.’` |
| **11:33** | OLV | Echoed ESV opening; added unattested `deeply` / `greatly` | `So when Jesus saw her weeping, and the Judeans who had come with her weeping as well, he was stirred with indignation in his spirit and agitated himself,` |
| **11:34** | OLV | Verbatim ESV/NRSV & flattened historical present `Λέγουσιν` | `and asked, ‘Where have you laid him?’ They say to him, ‘Lord, come and see.’` |
| **11:36** | OLV | `remarked` flattened imperfect `Ἔλεγον` | `So the Judeans were saying, ‘See how dearly he loved him!’` |
| **11:37** | OLV, ODV | OLV echoed ESV; ODV added unattested `whispered` & rendered definite `τοῦ τυφλοῦ` as `a blind man` | OLV: `Yet some among them said, ‘Was this man who opened the eyes of the blind unable to prevent this one too from dying?’`; ODV: `Yet others in the crowd asked, ‘He opened the eyes of the blind man—couldn’t he have kept Lazarus from dying too?’` |
| **11:38** | OLV | Flattened historical present `ἔρχεται`; aligned `ἐμβριμάομαι` cleanly with v. 33 | `Then Jesus, once more stirred with indignation within himself, comes to the tomb. It was a cave, and a stone lay across its opening.` |
| **11:39** | OAV, OLV, ODV | OAV flattened SR-GNT `τετελευτηκότος` into `having-died` (matching v. 44); OLV flattened both historical presents `Λέγει` & echoed ESV; ODV paraphrased `ὄζει` as `decaying` | OAV: `...sister of the [one] having-passed-away [deceased]...`; OLV: `Jesus says, ‘Remove the stone.’ Martha, the sister of the deceased, says to him, ‘Lord, by now there is a stench, for it is the fourth day.’`; ODV: `...by now there will be an awful odor—he has been in there four days!’` |
| **11:40** | OLV | Exact ESV/NIV/NRSV verbatim & flattened historical present `Λέγει` | `Jesus says to her, ‘Did I not say to you that if you believe, you will see the glory of God?’` |
| **11:41** | OLV | Near-verbatim ESV; restored `αἴρω` echo (`lifted away ... lifted`) | `So they lifted away the stone. Then Jesus lifted his eyes upward and said, ‘Father, I give you thanks that you have heard me.` |
| **11:42** | OLV | Dropped `δέ` & emphatic `Ἐγώ`/`σύ`; used `spoke` (`λαλέω`) for `εἶπον` (`λέγω`) | `Yet I myself knew that you always hear me; still, I said this for the sake of the crowd standing around, so that they may believe that you yourself sent me.’` |
| **11:43** | OLV | Used `spoken` (`λαλέω`) for `εἰπὼν` (`λέγω`) | `After saying these things, he cried out in a loud voice, ‘Lazarus, come forth!’` |
| **11:44** | OLV | Inverted Greek word order (`feet and hands`); flattened historical present `Λέγει` | `Out stepped the man who had died, his feet and hands bound with linen strips, and his face wrapped about with a burial cloth. Jesus says to them, ‘Unbind him, and let him go.’` |
| **11:45** | OLV | Inserted Byz `Jesus` against SR-GNT implicit subject `he`; slight ESV echo | `So many among the Judeans who had come to Mary and beheld what he did believed in him.` |
| **11:47** | OLV | Flattened imperfect `ἔλεγον` & verbatim ESV (`What are we to do? For this man...`) | `So the chief priests and the Pharisees convened a session of the Sanhedrin and kept saying, ‘What are we to do? This man is performing many signs.` |
| **11:48** | OLV | Exact ESV cadence echo | `If we permit him to continue like this, all will believe in him, and the Romans will come and strip away both our holy place and our nation.’` |
| **11:49** | OLV | Used `spoke` (`λαλέω`) for `εἶπεν` & dropped emphatic `Ὑμεῖς` | `Then one of them, Caiaphas, who was high priest that year, said to them, ‘You yourselves know nothing at all!` |
| **11:50** | OLV | Close to ESV (`it is better for you that one man should die...`) | `Nor do you reckon that it is to your advantage for one man to die for the people, rather than the entire nation perishing?’` |
| **11:52** | OLV | Slight ESV/NRSV echo; preserved `ἵνα ... συναγάγῃ εἰς ἕν` clause shape | `and not for the nation alone, but so that he might also gather the scattered children of God into one.` |
| **11:54** | OLV | Close to ESV; flattened imperfect `περιεπάτει` & replaced locked `μένω` (`remained`) with `stayed` | `So Jesus no longer traveled openly among the Judeans; instead, he withdrew to the region bordering the wilderness, to a town called Ephraim, and there he remained with the disciples.` |
| **11:56** | OAV, OLV | OAV used `speaking` (`λαλέω`) for `ἔλεγον` (`λέγω`); OLV flattened `ἔλεγον` & echoed NRSV tag | OAV: `...and were saying with one another...`; OLV: `So they kept searching for Jesus, and standing in the temple courts they kept saying to one another, ‘What do you think? Surely he will not come to the festival?’` |
| **11:57** | OLV | `For` implied `γάρ` instead of `δέ` | `Now the chief priests and the Pharisees had issued orders that if anyone knew where he was, they should report it, so that they might arrest him.` |
