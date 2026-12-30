# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 18

- **Input Draft:** `translations/nt/JHN/drafts/ch_18.json` (`translator_model`: `Gemini Neon (High)`)
- **Canonical Output:** `translations/nt/JHN/ch_18.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_18.json` (SR-GNT, 40 verses, 754 tokens, 27 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json`, `CHARTER.md`
- **Audit Verdict:** **PASS** (after **46 field edits across 31 verses**, restoring all 9 historical-present verbs in OLV, fixing `ὑπηρέτης` motif drift in `18:36`, restoring dropped `οὖν` / `δέ` / `καί` particles and emphatic pronouns, tightening verbal aspect, harmonizing `praetorium` / `short sword` / `παραδίδωμι`, and rephrasing ESV/NRSV echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 40 / 40 contiguous (`18:1–40`) |
| Pericope coverage | 5 contiguous pericopes (`P1: 1–11`, `P2: 12–18`, `P3: 19–24`, `P4: 25–27`, `P5: 28–40`) |
| `byzantine_only` flags | PASS (all 40 verses `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 bracket/paren errors; `end_sq=0`, `end_dq=0`, `bad_depth=False` across all 3 tiers; multi-verse speech spans `18:20–21` and `18:38–39` properly opened and closed) |
| Historical-present verbs in OLV | 0 flattened misses (`18:3, 5, 17 [×2], 26, 28, 29, 38 [×2]` all restored to present tense) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.87x–1.74x` (avg `1.23x`), OLV `0.87x–1.60x` (avg `1.25x`), ODV `0.87x–1.92x` (avg `1.30x`) |

## 2. Critical Lexical, Theological & Textual Verification
- **Absolute `ἐγώ εἰμι` (`18:5, 6, 8`):** PASS. Rendered `I am` across all three tiers (OAV, OLV, ODV), preserving the predicate-less YHWH self-disclosure (Exod 3:14; Isa 41:4; 43:10; 52:6 LXX) and the sharp antithesis with Peter’s `Οὐκ εἰμί` (`I am not`, `18:17, 25`).
- **Contextual `Ἰουδαῖος` (`18:12, 14, 20, 31, 33, 35, 36, 38, 39`):** PASS. Consistently distinguished per glossary `#21`: Jerusalem leadership (`Judeans [Jewish authorities]` / `Judean authorities` / `Jewish religious leaders` or `Jewish leaders`) in `18:12, 14, 31, 36, 38`; general Jewish worshipers (`Jews` / `Jewish people`) in `18:20`; Roman ethno-political title/identity (`King of the Jews` / `a Jew`) in `18:33, 35, 39`.
- **`παρρησίᾳ` (`18:20`):** PASS. Locked as `openly` across all three tiers (glossary `#36`), contrasted with `ἐν κρυπτῷ` (`in secret` / `behind closed doors`).
- **`βασιλεία / ἐκ τοῦ κόσμου τούτου` (`18:36`):** PASS. Threefold `ἡ βασιλεία ἡ ἐμή` preserved (`My kingdom` across OAV/OLV; `My kingdom ... my royal rule` in ODV), origin preposition `ἐκ` (`out-of` / `originate from` / `from`) paired with `ἐντεῦθεν` (`from-here` / `from here` / `from another realm altogether`). `οἱ ὑπηρέται οἱ ἐμοί` fixed from `servants`/`followers` to `officers`/`attendants` to preserve the ironic echo of the temple `ὑπηρέται` (`18:3, 12, 18, 22; 19:6`) rather than `δοῦλος` (`slave`/`servant`, `18:10, 18, 26`).
- **`ἀλήθεια` (`18:37–38`):** PASS. `truth` across all three tiers (glossary `#33`), paired with `μαρτυρήσω` (`bear-witness` / `bear witness` / `testify`, glossary `#7`) and `ἐκ τῆς ἀληθείας` (`out-of` / `belongs to` / `stands on the side of`).
- **Key SR-GNT vs. Byzantine checks confirmed:** `18:1` singular `τοῦ Κεδρών` & anarthrous `Ἰησοῦς`; `18:2` postposed `Ἐκεῖ`; `18:5` postposed `Ἰησοῦς`; `18:6` omits recitative `ὅτι`, Hellenistic first-aorists `ἀπῆλθαν / ἔπεσαν`; `18:10` `ὠτάριον` (vs. `ὠτίον` in `18:26`); `18:13` `ἤγαγον` (no `αὐτόν`, `[him]` bracketed in OAV); `18:14` `ἀποθανεῖν`; `18:15` anarthrous `ἄλλος μαθητής`; `18:16` `ὁ ἦν γνωστὸς τοῦ ἀρχιερέως`; `18:18` retains `καί` before `ὁ Πέτρος`; `18:20` perfect `λελάληκα` & `πάντες`; `18:21` simple `ἐρωτᾷς / Ἐρώτησον`; `18:22` `παρεστηκὼς` before `τῶν ὑπηρετῶν`; `18:23` anarthrous `Ἰησοῦς`; `18:24` retains inferential `οὖν` (proving sequential transfer from Annas to Caiaphas); `18:25` omits Byz `οὖν` after `Ἠρνήσατο`; `18:27` anarthrous `Πέτρος`; `18:28` `ἀλλὰ φάγωσιν` (no second `ἵνα`); `18:29` pleonastic `ἔξω` & hist. pres. `φησίν`; `18:30` `κακὸν ποιῶν`; `18:31` omits Byz `οὖν` after `Εἶπον`; `18:32` augmented `ἤμελλεν`; `18:34` `Ἀπὸ σεαυτοῦ`; `18:36` `ἠγωνίζοντο ἄν`; `18:37` `ὁ Ἰησοῦς` & single `Ἐγὼ`; `18:38` clause-final `αἰτίαν`; `18:39` `ἀπολύσω ὑμῖν` (×2); `18:40` omits Byz `πάντες`.

## 3. Itemized Audit Changes (46 Field Edits Across 31 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **18:1** | OLV, ODV | OLV used `spoken` for `εἰπών` (`λέγω`), dropped emphatic `αὐτός`, and echoed ESV; ODV added unattested `left the city` and narrowed plural `Ταῦτα` to `this prayer` | OLV: `When Jesus had said these things, he went out with his disciples across the winter torrent of the Kidron, where there was a garden, into which he himself and his disciples entered.`; ODV: `After he finished speaking, Jesus went out with his disciples and crossed the Kidron ravine.` |
| **18:2** | OLV | Near-verbatim ESV echo (`who was betraying him, also knew the place, because Jesus had often met there`); `betraying` drifted from `handing over` chain | `Now Judas, the one handing him over, also knew the spot, because Jesus had often gathered there with his disciples.` |
| **18:3** | OLV, ODV | OLV flattened historical present `ἔρχεται` to `came` and softened definite `τὴν σπεῖραν`; ODV added unattested `blazing` | OLV: `So Judas, taking the cohort of soldiers and officers from the chief priests and Pharisees, comes there with lanterns, torches, and weapons.`; ODV: `all carrying lanterns, torches, and weapons.` |
| **18:4** | OLV, ODV | Dropped inferential `οὖν` in both tiers | OLV: `Then Jesus, knowing all that was coming upon him, stepped forward and said to them,`; ODV: `So Jesus, fully aware of everything about to happen to him,` |
| **18:5** | OLV | Flattened historical present `Λέγει` to `said`, dropped `καί` (`also`), added unattested `there`, drifted from `παραδίδωμι` (`handing him over`) | `Jesus says to them, ‘I am.’ And Judas, the one handing him over, was also standing with them.` |
| **18:6** | OLV, ODV | Dropped `οὖν` in both; OLV echoed ESV/NRSV verbatim (`drew back and fell to the ground`); ODV over-dramatized (`staggered`, `flat`) | OLV: `So as soon as he said to them, ‘I am,’ they recoiled backward and fell to the ground.`; ODV: `So the moment Jesus said, ‘I am,’ they shrank back and fell to the ground.` |
| **18:9** | OLV | Shifted aorist `ἀπώλεσα` to English perfect (`I have not lost`) | `‘Of those whom you have given me, I did not lose a single one.’` |
| **18:10** | OLV, ODV | OLV echoed ESV closely and dropped `δὲ` / `short sword` (`μάχαιρα`); ODV added unattested `lunged at` | OLV: `Then Simon Peter, carrying a short sword, drew it, struck the high priest’s servant, and cut off his right ear. Now the servant’s name was Malchus.`; ODV: `struck the high priest’s servant, and sliced off his right ear.` |
| **18:11** | OLV | `sword` drifted from `short sword` (`μάχαιρα`) in `18:10` | `Put your short sword back into its sheath!` |
| **18:15** | OLV | Dropped opening `δὲ` | `Now Simon Peter and another disciple were following Jesus.` |
| **18:17** | OLV, ODV | OLV flattened both historical presents `Λέγει ... Λέγει` to `said ... said`; ODV dropped `οὖν` and added unattested `looked at Peter` | OLV: `Then the servant girl who kept the gate says to Peter, ‘You are not one of this man’s disciples too, are you?’ He says, ‘I am not.’`; ODV: `So the servant girl on watch at the gate asked Peter,` |
| **18:18** | OLV | Reordered away from pluperfect `Εἱστήκεισαν` and echoed ESV closely | `Now the servants and officers were standing by a charcoal fire they had built, because it was cold, and were warming themselves; and Peter too was with them, standing and warming himself.` |
| **18:19** | OLV | `Meanwhile` softened inferential `οὖν` | `So the high priest questioned Jesus` |
| **18:20** | OLV | Shifted aorists `ἐδίδαξα` / `ἐλάλησα` to English perfects, obscuring contrast with perfect `λελάληκα`, and echoed ESV | `I always taught in synagogues and in the temple courts, where all the Jews gather, and in secret I spoke nothing.` |
| **18:21** | OLV, ODV | OLV flattened perfect ptc. `ἀκηκοότας`, softened demonstrative `ἴδε` to `surely`, and echoed ESV; ODV added unattested `Call in` | OLV: `Ask those who have heard what I spoke to them; look, these people know what I said.’`; ODV: `Ask the people who heard me what I told them—` |
| **18:22** | OLV, ODV | OLV echoed ESV (`Is that how you answer the high priest?`); ODV used melodramatic `barked` | OLV: `As soon as he said this, one of the officers standing beside him slapped Jesus, saying, ‘Is this how you answer the high priest?’`; ODV: `he demanded.` |
| **18:23** | OLV, ODV | OLV mixed perfect (`have spoken`) and aorist (`spoke`) for a single aorist `ἐλάλησα`; ODV added unattested `steadily` | OLV: `‘If I spoke wrongly, testify concerning the wrong; but if rightly, why do you strike me?’`; ODV: `Jesus replied,` |
| **18:25** | OLV | Echoed ESV closely and dropped demonstrative force of `ἐκεῖνος` | `So they asked him, ‘Surely you are not one of his disciples as well, are you?’ That man denied it and said, ‘I am not.’` |
| **18:26** | OLV | Flattened historical present `Λέγει` to `asked` | `says, ‘Did I not see you myself in the garden with him?’` |
| **18:27** | OLV, ODV | Dropped `οὖν` in both; OLV echoed ESV (`at once`) | OLV: `So Peter denied it once more, and immediately a rooster crowed.`; ODV: `So Peter denied it a third time—` |
| **18:28** | OLV, ODV | OLV flattened historical present `Ἄγουσιν` to `led`, drifted from `praetorium` (`19:9`), and echoed ESV verbatim; ODV dropped `οὖν` | OLV: `Then they lead Jesus from Caiaphas’s residence to the praetorium; it was early morning. They themselves did not step inside the praetorium, so that they would avoid ritual defilement and be able to eat the Passover.`; ODV: `Then, early the next morning, the officials took Jesus` |
| **18:29** | OLV | Flattened historical present `φησίν` to `asked` | `and asks, ‘What charge are you bringing against this man?’` |
| **18:30** | OLV | Close ESV phrasing (`doing evil`) | `‘If this man were not committing evil, we would not have handed him over to you.’` |
| **18:31** | OLV | Dropped opening `οὖν` | `So Pilate said to them,` |
| **18:33** | OLV, ODV | OLV drifted from `praetorium` (`18:28; 19:9`); ODV dropped `οὖν` | OLV: `So Pilate went back inside the praetorium,`; ODV: `So Pilate went back inside his headquarters,` |
| **18:34** | OLV | Shifted aorist `εἶπόν` to English perfect (`have others told`) | `or did others tell you about me?’` |
| **18:35** | OLV | Flattened `Μήτι`, shifted aorist `παρέδωκάν` to perfect, and echoed ESV | `‘Surely I am not a Jew? Your own nation and the chief priests handed you over to me. What have you done?’` |
| **18:36** | OLV, ODV | Lexical drift on `οἱ ὑπηρέται οἱ ἐμοί` (`servants` / `followers` obscured ironic link to temple `ὑπηρέται` of `18:3, 12, 18, 22; 19:6`); ODV shifted imperfect `ἠγωνίζοντο` to pluperfect | OLV: `my officers would be fighting`; ODV: `my own attendants would be fighting` |
| **18:37** | OLV | Dropped `οὖν` and muted SR-GNT emphatic `Ἐγὼ` | `Then Pilate said to him, ‘So you are a king?’ Jesus answered, ‘You say that I am a king. For this I myself was born,` |
| **18:38** | OLV, ODV | OLV flattened both historical presents `Λέγει ... λέγει`, dropped `Καὶ` and emphatic `Ἐγὼ`, and shifted `ἐν αὐτῷ` to `against him`; ODV inserted interpretive `cynically` | OLV: `Pilate says to him, ‘What is truth?’ And after saying this, he went out again to the Judean authorities and says to them, ‘I myself find no basis for a charge in him.`; ODV: `‘What is truth?’ Pilate asked, and without waiting for an answer, he walked back outside` |
| **18:40** | OLV, ODV | Dropped inferential `οὖν` in both tiers | OLV: `So they shouted back,`; ODV: `So they roared back,` |
