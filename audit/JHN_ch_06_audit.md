# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 6

- **Input Draft:** `translations/nt/JHN/drafts/ch_06.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_06.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_06.json` (SR-GNT, 71 verses, 1,236 tokens, 46 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-6.69`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after **80 field edits across 57 verses** addressing verbal aspect, particles, OAV bracketing, emphatic pronouns, glossary alignment, and clean-room rephrasing of ESV/NIV/NRSV/NLT echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 71 / 71 contiguous (`6:1–71`) |
| Pericope coverage | 6 contiguous pericopes (`P1: 1–15`, `P2: 16–21`, `P3: 22–34`, `P4: 35–51`, `P5: 52–59`, `P6: 60–71`) |
| `byzantine_only` flags | PASS (all 71 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes across all 3 tiers) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.91x–1.67x` (avg `1.25x`), OLV `0.86x–1.73x` (avg `1.23x`), ODV `0.78x–1.94x` (avg `1.32x`) |

## 2. Critical Variant, Structural & Glossary Verification
- **`VAR-6.69` (John 6:69):** PASS. All three tiers render SR-GNT `ὁ Ἅγιος τοῦ Θεοῦ` as `the Holy One of God` and preserve the double perfects `πεπιστεύκαμεν καὶ ἐγνώκαμεν` (`we have believed and have come-to-know` / `we have believed and have come to know` / `we have put our trust in you and have come to know for certain`). `exegetical_note` accurately documents `P75, ℵ, B, C*, D, L, W`, `P66` conflation (`ὁ χριστὸς ὁ ἅγιος τοῦ θεοῦ`), and `C^3, Θ, Ψ, f1, f13, 𝔐` harmonization to Matt 16:16 (`ὁ χριστὸς ὁ υἱὸς τοῦ θεοῦ τοῦ ζῶντος`).
- **`ἐσθίω` vs. `τρώγω` shift (vv. 53–58):** PASS. `ἐσθίω` (10× in vv. 5–53, plus `ἔφαγον` in v. 58) rendered consistently as `eat` / `ate`, contrasting with the 4× shift to present-stem `τρώγω` (vv. 54, 56, 57, 58) rendered `chewing [feeding-upon]` in OAV and `feeds upon` / `feeds on` in OLV/ODV.
- **`Ἐγώ εἰμι` refrains:** PASS. Absolute theophany (`6:20`, `I am`) and all four bread predicate declarations (`6:35, 41, 48, 51`) harmonized consistently to `I am` across all three tiers (removed inconsistent `[myself]` bracket in `6:48` OAV and aligned `6:48` ODV to `I am the bread of life.`).
- **Locked Johannine lemmas verified:** `λόγος` (`#1`, lowercase `word / saying / message`, `6:60`), `ἀρχή` (`#2`, `6:64`), `εἰμί / γίνομαι` (`#3`, `6:16–17, 21, 25, 46, 62`), `ζωή` (`#4`, `6:27–68`), `σκοτία` (`#5`, `6:17`), `πιστεύω` (`#8`, `πιστεύω εἰς` vs. dative `6:30` vs. absolute `6:47`), `ἀληθινός` (`#9`, `6:32`) vs. `ἀληθής` (`#32`, `6:55`), `κόσμος` (`#10`, `6:14, 33, 51`), `γινώσκω / οἶδα` (`#11`), `σάρξ` (`#14`, `6:51–56, 63`), `θεάομαι` (`#17`, `6:5`) / `θεωρέω` (`#49`, `6:2, 19, 40, 62`) / `ὁράω`, `Ἰουδαῖος` (`#21`, festival `6:4` vs. synagogue critics `6:41, 52`), `μένω` (`#23`, `6:27, 56`), `υἱὸς τοῦ ἀνθρώπου` (`#26`, `6:27, 53, 62`), `σημεῖον` (`#27`, `6:2, 14, 26, 30`), `ζωὴ αἰώνιος / αἰών` (`#29`), `πνεῦμα` (`#30`, `6:63`), `μαθητής` (`#40`, `6:3–66`), `ἀμὴν ἀμήν` (`#42`, `6:26, 32, 47, 53`), `ἄρτος` (`#43`), `πέμπω / ἀποστέλλω` (`#48`), `λαλέω / λέγω` (`#60`, `6:59, 63`), `γράφω` (`#61`, `6:31, 45`), `δίδωμι` (`#53`) vs. `παραδίδωμι` (`6:64, 71`).
- **Key SR-GNT vs. Byzantine checks confirmed:** `6:2` `δὲ ... ἐθεώρων τὰ σημεῖα`, `6:3` anarthrous `Ἰησοῦς`, `6:5` `ἀγοράσωμεν`, `6:7` concise `ἕκαστος βραχύ`, `6:9` omits `ἓν`, masc. `ὃς`, `6:10` asyndetic `Εἶπεν`, `Ἀνέπεσαν`, `ὡς`, `6:11` omits `τοῖς μαθηταῖς, οἱ δὲ μαθηταί`, `6:13` plural `ἐπερίσσευσαν`, `6:14` plural `ἃ ἐποίησεν σημεῖα`, `6:15` omits 2nd `αὐτόν`, keeps `πάλιν`, `6:17` anarthrous `πλοῖον`, `οὔπω`, `6:22` finite `εἶδον`, omits gloss, `6:23` asyndetic `ἄλλα ἦλθεν πλοῖα`, `6:24` `τὰ πλοιάρια`, `6:29` present subj. `πιστεύητε`, `6:32` `Μωϋσῆς`, `6:35` omits `δέ`, emphatic `πρὸς ἐμέ`, future `διψήσει`, `6:37` emphatic `πρός ἐμέ`, `6:38` `ἀπὸ τοῦ οὐρανοῦ`, `6:39` omits `πατρός`, `6:40` `Τοῦτο γάρ ... τοῦ Πατρός μου`, `6:42` `Πῶς νῦν λέγει`, `6:43` asyndetic `Ἀπεκρίθη Ἰησοῦς`, `6:44` `κἀγώ`, `6:45` asyndetic `Πᾶς ὁ ἀκούσας`, `6:47` absolute `ὁ πιστεύων`, `6:49` `ἐν τῇ ἐρήμῳ τὸ μάννα`, `6:51` omits repeated `ἣν ἐγὼ δώσω`, `6:52` retains `αὐτοῦ`, `6:55` adjective `ἀληθής`, `6:57–58` active future `ζήσει`, omits `ὑμῶν τὸ μάννα`, `6:63` perfect `λελάληκα`, `6:65` omits `μου`, `6:68` asyndetic `Ἀπεκρίθη αὐτῷ`, `6:69` `ὁ Ἅγιος τοῦ Θεοῦ`, `6:71` genitive `Σίμωνος Ἰσκαριώτου`, omits `ὤν`.

## 3. Itemized Audit Changes (80 Field Edits Across 57 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **6:1** | ODV | NIV echo (`far shore of the Sea of Galilee`) & `Lake` for `θάλασσα` | `Afterward, Jesus traveled across to the opposite shore of the Sea of Galilee, which people also called the Sea of Tiberias.` |
| **6:2** | OLV, ODV | Flattened imperfect `ἐθεώρων` (`beheld` / pluperfect `had witnessed`) | OLV: `were beholding`; ODV: `kept witnessing` |
| **6:3** | OLV | Flattened imperfect `ἐκάθητο` & ESV cadence | `Then Jesus climbed the hillside, and there he was seated with his disciples.` |
| **6:5** | OLV | Glossary #17 drift (`seeing` for `θεασάμενος`) | `beholding` |
| **6:6** | OLV, ODV | OLV dropped `δέ` & flattened imperfect `ἔλεγεν` (ESV echo); ODV echoed NIV | OLV: `Now he was saying this to test him, for he himself already knew what he was about to do.`; ODV: `He posed this question simply to test Philip, since he already knew what he meant to do.` |
| **6:7** | OAV, OLV, ODV | OAV unbracketed `one`; OLV echoed ESV & hinted at Byz `αὐτῶν`; ODV echoed NIV/NLT | OAV: `each`; OLV: `Two hundred denarii of loaves would not suffice for them, even for each to receive a morsel.`; ODV: `Two hundred days’ wages would not buy enough loaves for each person here to get even a scrap!` |
| **6:8** | ODV | Dropped dative `αὐτῷ` & borderline `0.67x` ratio from unspaced em-dashes | `Another of his disciples, Andrew, Simon Peter’s brother, spoke up to him:` (`1.00x`) |
| **6:9** | OLV | Echoed ESV/NRSV/NASB/KJV `among so many` | `yet what do these amount to for so many?` |
| **6:10** | OAV, OLV, ODV | OAV missing `[being]`; OLV echoed ESV/NIV & lost `recline`; ODV echoed NIV | OAV: `the number [being] about five thousand.`; OLV: `Have the people recline. ... thick grass covered that place; so the men reclined`; ODV: `Direct everyone to sit down.` |
| **6:11** | OLV, ODV | OLV echoed ESV & shifted `reclining` to `seated`; ODV echoed NIV | OLV: `offered thanks, and passed them out to those who were reclining, doing the same with the small fish—giving them as much as they wished.`; ODV: `spoke a prayer of thanksgiving, and handed them out to the people seated around him...` |
| **6:12** | OLV, ODV | OLV echoed ESV/NRSV; ODV echoed NLT/NIV `goes to waste` | OLV: `Once they were satisfied ... Collect the remaining broken pieces, so that none may be lost.`; ODV: `so that none of it is lost.` |
| **6:13** | OLV, ODV | OLV near-verbatim ESV echo; ODV differentiated cleanly | OLV: `So they collected them and packed twelve wicker baskets with broken pieces remaining from the five barley loaves after everyone had eaten.`; ODV: `The disciples gathered everything together and filled twelve carrying baskets with leftover pieces from those five barley loaves.` |
| **6:14** | OLV, ODV | OLV near-verbatim NIV echo & lost imperfect `ἔλεγον`; ODV preserved imperfect & trimmed `to one another` | OLV: `When the crowd saw the signs he performed, they kept saying, ‘Truly this is the Prophet coming into the world!’`; ODV: `the people kept saying, ‘Without a doubt, this is the promised Prophet who comes into the world!’` |
| **6:15** | OLV | Echoed ESV `about to come and take him by force... withdrew again to the mountain` | `Knowing, then, that they were poised to come and seize him by force to crown him king, Jesus retreated once more onto the mountain completely alone.` |
| **6:18** | OLV | Ingressive `began to heave` flattened imperfect passive `διηγείρετο` | `Meanwhile the sea was churning violently as a strong wind blew.` |
| **6:19** | OLV | Glossary #49 drift (`saw` for `θεωροῦσιν`) | `beheld` |
| **6:21** | OLV | `gladly` over-rendered `Ἤθελον` (no `χαρά`) | `eagerly` |
| **6:23** | OLV | `However,` implied Byz `δέ` against asyndetic SR-GNT; echoed ESV/NRSV | `Other boats from Tiberias put ashore near the spot where they had eaten the bread after the Lord offered thanks.` |
| **6:25** | OLV, ODV | OLV echoed ESV; differentiated ODV | OLV: `Upon finding him across the sea, they asked him, ‘Rabbi, when did you arrive here?’`; ODV: `When they tracked him down across the lake, they asked, ‘Rabbi, when did you get here?’` |
| **6:26** | OLV, ODV | OLV near-verbatim ESV echo & `perceived` vs. `εἴδετε`; ODV colloquial `stuffed yourselves` | OLV: `Truly, truly, I tell you, you search for me not because you saw signs, but because you ate of the loaves and were completely filled.`; ODV: `filled your stomachs` |
| **6:27** | OAV, OLV, ODV | OAV erroneous `upon` for direct object `τοῦτον`; OLV near-verbatim ESV echo; ODV unattested `royal` & NIV `spoils` | OAV: `for this [One] the Father—God—sealed.`; OLV: `Do not toil for food that perishes, but for the food that remains unto eternal life, which the Son of Man will grant you; for God the Father has sealed him as his own.`; ODV: `goes bad and perishes` / `his own seal of approval` |
| **6:28** | OLV, ODV | OLV echoed ESV; ODV echoed NIV | OLV: `What should we do to carry out the works of God?`; ODV: `What do we need to do so we can accomplish the works God desires?` |
| **6:29** | OLV, ODV | Flattened SR-GNT durative present subjunctive `πιστεύητε`; OLV echoed ESV | OLV: `This is God’s work: that you keep on believing in the One he sent.`; ODV: `keep putting your trust in the One he sent.` |
| **6:30** | OAV, ODV | OAV unbracketed `work`; ODV slangy `pull off` | OAV: `What [work] do you do?`; ODV: `What remarkable work will you perform?` |
| **6:31** | OLV | ESV echo | `Our forefathers ate manna in the desert; just as Scripture stands written, “Bread from heaven he gave them to eat.”’` |
| **6:32** | OLV | Flattened perfect `δέδωκεν` (`was not ... gave`) & ESV cadence | `it is not Moses who has given you the bread from heaven` |
| **6:33** | OLV | ESV echo | `For God’s bread is the one descending from heaven and imparting life to the world.’` |
| **6:34** | OLV | Exact ESV echo | `Then they said to him, ‘Sir, grant us this bread continually.’` |
| **6:35** | OLV | Dropped `πώποτε` & exact ESV echo | `The one who comes to me will never hunger, and the one who believes in me will never ever thirst.` |
| **6:36** | OLV, ODV | OLV verbatim NIV echo; both implied `καθώς` instead of `ὅτι` | OLV: `Yet I told you that you have indeed seen me, and still you do not believe.`; ODV: `Yet I told you that you have seen me with your own eyes, and still you refuse to believe.` |
| **6:37** | OLV | Verbatim ESV echo | `All that the Father gives to me will come to me, and the one coming to me I will never drive outside.` |
| **6:38** | OLV, ODV | OLV verbatim ESV echo; ODV corporate `agenda` | OLV: `For I have descended from heaven not to carry out my own will, but the will of the One who sent me.`; ODV: `my own plans` |
| **6:39** | OLV | Verbatim ESV echo | `that I should lose none of all that he has given me, but rather raise it up on the last day.` |
| **6:41** | OLV | Ingressive `began grumbling` flattened imperfect `Ἐγόγγυζον` | `were grumbling` |
| **6:42** | OLV | ESV closeness (preserved SR-GNT `νῦν` = `now`, avoiding Byz `οὖν`) | `And they kept asking, ‘Is this not Jesus, the son of Joseph, whose father and mother we ourselves know? How can he say now, “I have descended from heaven”?’` |
| **6:43** | OLV | Exact ESV echo; sharpened present imperative cessation nuance | `Jesus replied to them, ‘Cease grumbling among yourselves.` |
| **6:44** | OLV, ODV | OLV verbatim ESV echo; both highlighted emphatic `κἀγώ` | OLV: `No one is able to come to me unless the Father who sent me draws him—and I myself will raise him up on the last day.`; ODV: `and I myself will raise them up` |
| **6:46** | OLV | Unattested `alone` (`μόνος` absent) & ESV cadence | `except the One who is from God—this One has seen the Father.` |
| **6:48** | OAV, ODV | Inconsistent `[myself]` in OAV & refrain drift in ODV vs. `6:35` | OAV & ODV aligned to `I am the bread of life.` |
| **6:51** | OLV | Slight ESV cadence closeness | `Whoever eats of this bread will live forever; and indeed the bread I will give is my own flesh, for the life of the world.’` |
| **6:52** | OLV | Ingressive `began arguing` flattened imperfect `Ἐμάχοντο` | `were arguing fiercely with one another, asking,` |
| **6:53** | OLV | Slight ESV closeness; sharpened reflexive plural `ἐν ἑαυτοῖς` | `you possess no life within yourselves.` |
| **6:54** | OLV | Slight ESV closeness; reflected `κἀγώ` | `The one who feeds upon my flesh and drinks my blood possesses eternal life, and I myself will raise him up on the last day.` |
| **6:56** | OLV | Glossary #23 literary alignment (`remains`) & ESV opening | `The one who feeds upon my flesh and drinks my blood remains in me, and I in him.` |
| **6:58** | OLV | Awkward `not like what the ancestors ate, and died` | `not as the ancestors ate and yet died; the one who feeds upon this bread will live forever.’` |
| **6:59** | OLV | Glossary #60 drift (`spoke` for `λέγω`/`εἶπεν`) | `These things he said while teaching in the synagogue at Capernaum.` |
| **6:60** | OLV | Glossary #1 drift (`teaching` for `λόγος`) | `This saying is harsh; who can bear to listen to it?’` |
| **6:61** | OLV | ESV opening closeness | `But Jesus, aware within himself` |
| **6:62** | OLV | Verbatim ESV echo & glossary #49 drift (`see` for `θεωρῆτε`) | `What then if you should behold the Son of Man ascending back to where he was before?` |
| **6:63** | OLV | ESV/NRSV echo & collapsed double `ἐστιν` | `The Spirit is the one who gives life; the flesh accomplishes nothing. The words I have spoken to you are spirit, and they are life.` |
| **6:64** | OLV | Near-verbatim ESV echo | `For from the beginning Jesus knew which ones did not believe, and which one would betray him.` |
| **6:65** | OLV | Preposition precision for `ἐκ τοῦ Πατρός` | `from the Father` |
| **6:66** | OLV, ODV | OLV ESV closeness; ODV lexical consistency with `6:60–61` (`μαθηταί`) | OLV: `From that point on, many of his disciples withdrew and walked with him no longer.`; ODV: `disciples` |
| **6:67** | OAV, OLV | OAV emphatic `ὑμεῖς`; OLV negative-expectation `Μή` & ESV closeness | OAV: `‘Not you yourselves also want to go-away, [do you]?’`; OLV: `‘Surely you do not also wish to go away?’` |
| **6:68** | OLV | Exact ESV echo & lost fronted `Ῥήματα` emphasis | `‘Lord, to whom shall we go? It is you who hold words of eternal life.` |
| **6:69** | ODV | Restored dropped opening `Καί` | `And we have put our trust in you...` |
| **6:71** | OLV | Flattened imperfect `Ἔλεγεν` & ESV cadence | `He was speaking of Judas, son of Simon Iscariot, for though one of the Twelve, this man was about to betray him.` |
