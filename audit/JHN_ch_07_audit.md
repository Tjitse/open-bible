# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 7

- **Input Draft:** `translations/nt/JHN/drafts/ch_07.json` (`translator_model`: `Gemini Neon (High)`)
- **Canonical Output:** `translations/nt/JHN/ch_07.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_07.json` (SR-GNT, 53 verses, 851 tokens, 37 Byzantine diffs, 1 `byzantine_only` verse), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-7.8`, `VAR-7.39`, `VAR-7.53-8.11`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after **47 field edits across 32 verses**, including **21 wrong glossary `#N` index citations across 19 verses**, Byzantine text-leak removal in `7:46` ODV, tense/aspect/particle fixes, and clean-room rephrasing of NIV/NASB/ESV echoes)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 53 / 53 contiguous (`7:1–53`) |
| Pericope coverage | 6 contiguous pericopes (`P1: 1–13`, `P2: 14–24`, `P3: 25–36`, `P4: 37–44`, `P5: 45–52`, `P6: 53–53`) |
| `byzantine_only` flags & `[[ ... ]]` wrapping | PASS (`7:53` only: `byzantine_only: true`, all 3 tiers wrapped in `[[...]]`; `7:1–52` `false`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, `exegetical_note` entries, and pericope titles |
| Balanced `[ ]`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes across all 3 tiers) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `1.00x–1.67x` (avg `1.32x`), OLV `1.00x–1.82x` (avg `1.29x`), ODV `0.89x–2.36x` (avg `1.34x`; `7:53` checked against `byzantine_text.split()`) |
| Glossary `#N` citation accuracy (vs. 64-entry `glossary.json`) | PASS (40 / 40 verified after fixing 21 systematically shifted citations) |

## 2. Critical Variant, Structural & Glossary Verification
- **`VAR-7.8` (John 7:8):** PASS. SR-GNT (`οὔπω`) and RP Byzantine agree on `οὔπω` (`not yet`); all three tiers render `not yet` (`not yet going-up` / `not yet going up` / `not yet going up`). `exegetical_note` accurately documents `P66, P75, B, L, T, W, Θ, Ψ, f1, f13, 33, 𝔐`, Byzantine additions (`ταύτην`, `ὁ καιρὸς ὁ ἐμός`), the major Sinaiticus/Western reading `οὐκ` (`ℵ, D, K, Π, 1241`, Old Latin, Vulgate, Old Syriac, Sahidic), and Porphyry’s accusation.
- **`VAR-7.39` (John 7:39):** PASS. All three tiers follow SR-GNT’s stark anarthrous `οὔπω γὰρ ἦν Πνεῦμα` and aorist participle `οἱ πιστεύσαντες` (OAV: `whom those who believed into him were about to receive; for not yet was [the] Spirit [given], because Jesus was not yet glorified`). `exegetical_note` documents `P66^c, P75, ℵ, K, T, Θ, Π, Ψ, Coptic`, Byzantine `ἅγιον` + `οἱ πιστεύοντες`, B/Latin/Syriac `δεδομένον`, and D `ἐπʼ αὐτοῖς`.
- **`VAR-7.53-8.11` (John 7:53):** PASS. `byzantine_only: true`, all three tiers enclosed in double square brackets `[[...]]` translating RP `Καὶ ἀπῆλθεν ἕκαστος εἰς τὸν οἶκον αὐτοῦ·`, and `exegetical_note` explicitly records omission in `𝔓66, 𝔓75, ℵ, B` (plus `L, N, T, W, X, Δ, Θ, Ψ`, versions, and patristic commentators) and leaf-space confirmation for `A` and `C`.
- **Key SR-GNT vs. Byzantine checks confirmed:** `7:3` fut. ind. `θεωρήσουσιν` and fronted `σοῦ τὰ ἔργα`; `7:4` `τι ἐν κρυπτῷ`, masc. `αὐτός`; `7:8` `οὔπω`; `7:10` `εἰς τὴν ἑορτήν` before `τότε`; `7:12` `περὶ αὐτοῦ ἦν πολὺς`, `δὲ`; `7:14` anarthrous `Ἰησοῦς`; `7:15` inferential `οὖν`; `7:16` anarthrous `Ἰησοῦς`; `7:19, 22, 23` `Μωϋσῆς`/`Μωϋσέως`; `7:20` omits `καὶ εἶπεν`; `7:24` present impv. `κρίνετε`; `7:26` omits 2nd `ἀληθῶς`; `7:31` fronted `Ἐκ τοῦ ὄχλου δὲ πολλοί`, bare `μή`; `7:32` `οἱ ἀρχιερεῖς καὶ οἱ Φαρισαῖοι`; `7:33` `χρόνον μικρόν`; `7:34, 36` retain 2nd `με`; `7:39` `οἱ πιστεύσαντες`, bare `Πνεῦμα`; `7:40` omits `Πολλοί`, plural `τῶν λόγων τούτων`; `7:41` `Οἱ δὲ ἔλεγον`; `7:42` `Οὐχ`, `ἔρχεται ὁ Χριστός`; `7:44` simple `ἔβαλεν`; `7:46` shorter `Οὐδέποτε ἐλάλησεν οὕτως ἄνθρωπος` (fixed ODV leak of Byz `ὡς οὗτος ὁ ἄνθρωπος`); `7:49` hapax `ἐπάρατοι`; `7:50` `πρότερον` (NOT Byz `νυκτός`); `7:51` `πρῶτον παρʼ αὐτοῦ`; `7:52` `εἶπαν`, present `ἐγείρεται`.
- **Locked Johannine lemmas verified:** `λόγος` (`#1`), `εἰμί / γίνομαι` (`#3`), `μαρτυρία / μαρτυρέω` (`#7`), `πιστεύω` (`#8`), `ἀληθινός` (`#9`) vs. `ἀληθής` (`#33`), `κόσμος` (`#10`), `γινώσκω / οἶδα` (`#11`), `δόξα` (`#16`), `Ἰουδαῖος` (`#21`, register distinction preserved across festival `7:2` vs. authorities `7:1, 11, 13, 15, 35`), `μένω` (`#23`), `εὑρίσκω` (`#25`), `σημεῖον` (`#27`), `πνεῦμα` (`#31`), `κρίνω / κρίσις` (`#35`), `ὥρα / νῦν` (`#37`), `δοξάζω` (`#38`), `παρρησία` (`#39`), `ὕδωρ` (`#44`), `πέμπω / ἀποστέλλω` (`#48`), `θεωρέω` (`#49`), `ἔργον` (`#50`), `δίδωμι` (`#53`), `ἑορτή` (`#54`), `λαλέω / λέγω` (`#60`), `πατήρ` (`#62`).

## 3. Itemized Audit Changes (47 Edits Across 32 Verses)

### A. Systematic Glossary Index Reference Corrections (21 wrong citations in 19 verses)
| Verse | Incorrect Draft Ref | Corrected Canonical Ref | Lemma |
|---|---|---|---|
| **7:2** | `glossary #46` | `glossary #54` | `ἑορτή` |
| **7:3** | `glossary #41`, `#42` | `glossary #49`, `#50` | `θεωρέω`, `ἔργον` |
| **7:4** | `glossary #37` | `glossary #39` | `παρρησία` |
| **7:6** | `glossary #35` | `glossary #37` | `ὥρα / νῦν` |
| **7:13** | `glossary #37`, `#51` | `glossary #39`, `#60` | `παρρησία`, `λαλέω / λέγω` |
| **7:16** | `glossary #40` | `glossary #48` | `πέμπω / ἀποστέλλω` |
| **7:17** | `glossary #51` | `glossary #60` | `λαλέω / λέγω` |
| **7:19** | `glossary #45` | `glossary #53` | `δίδωμι` |
| **7:21** | `glossary #42` | `glossary #50` | `ἔργον` |
| **7:22** | `glossary #53` | `glossary #62` | `πατήρ` |
| **7:24** | `glossary #34` | `glossary #35` | `κρίνω / κρίσις` |
| **7:26** | `glossary #37` | `glossary #39` | `παρρησία` |
| **7:29** | `glossary #40` | `glossary #48` | `πέμπω / ἀποστέλλω` |
| **7:30** | `glossary #35` | `glossary #37` | `ὥρα / νῦν` |
| **7:33** | `glossary #40` | `glossary #48` | `πέμπω / ἀποστέλλω` |
| **7:38** | `glossary #38` | `glossary #44` | `ὕδωρ` |
| **7:39** | `glossary #36` | `glossary #38` | `δοξάζω` |
| **7:46** | `glossary #51` | `glossary #60` | `λαλέω / λέγω` |
| **7:51** | `glossary #34` | `glossary #35` | `κρίνω / κρίσις` |

### B. Textual, Aspectual, Lexical, Clean-Room & Apparatus Edits
| Verse | Field(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **7:4** | Note | SR-GNT places closing `”` early after `εἶναι` | Added explicit note documenting SR-GNT’s misplaced closing quotation mark. |
| **7:5** | ODV | Dropped explanatory `γάρ` and flattened imperfect `ἐπίστευον` (`did not put`) | `For even his own brothers were not putting their trust in him at that time.` |
| **7:7** | OAV, OLV | Dropped emphatic `ἐγώ`; OLV echoed ESV/NASB cadence | OAV: `because I myself bear-witness`; OLV: `The world has no power to hate you, yet me it hates, because I myself bear witness concerning it that its works are evil.` |
| **7:10** | ODV | Lost qualifying `ὡς` in `ὡς ἐν κρυπτῷ` | `privately, as though in secret.` |
| **7:12** | OLV, ODV | OLV expanded `Ἀγαθός ἐστιν` to `good man` (ESV/NIV); ODV rendered `τὸν ὄχλον` as `the people` | OLV: `‘He is good,’`; ODV: `deceiving the crowd.` |
| **7:14** | OLV | Clean-room proximity to NRSV (`already half over`) | `Now with the festival already at its midpoint, Jesus went up into the temple courts and began teaching.` |
| **7:15** | OLV, ODV | Both dropped inferential `οὖν`; OLV flattened imperfect `Ἐθαύμαζον` (`marveled`) | OLV: `So the Judean authorities were marveling and asking, ...`; ODV: `So the Jewish religious leaders were amazed and asked, ...` |
| **7:19** | ODV | Added unwarranted `else` (`Why else are you trying...`) | `Why are you trying to kill me?’` |
| **7:22** | Note | Missed `ἄνθρωπον` catchword bridge to v. 23 | Added note highlighting `ἄνθρωπον` (‘man/person’) linking vv. 22–23. |
| **7:24** | OLV | NIV echo (`mere outward appearance`) | `Stop judging by outward appearance, and instead render righteous judgment.’` |
| **7:26** | OAV | Dropped cautious interrogative nuance of `Μήποτε` and flattened aorist `ἔγνωσαν` (`have ... come-to-know`) | `Can it be that the rulers truly came-to-know that this [man] is the Christ?` |
| **7:27** | OLV, ODV | Shifted present maxim `γινώσκει` to future (`will know`) | OLV: `no one knows where he is from.’`; ODV: `nobody knows where he comes from.’` |
| **7:33** | ODV | Shifted present `εἰμι` to future (`I will be with you`) | `I am with you only a little while longer before I return to the One who sent me.` |
| **7:35** | ODV | Dropped inferential `οὖν` and changed Greek interrogative `;` to `!` | `So the Jewish religious leaders said to one another, ... teach the Greeks?` |
| **7:37** | OLV, ODV | OLV echoed NIV verbatim (`last and greatest day`); ODV superlative `greatest` for positive `μεγάλῃ` | OLV: `Now on the last day—the great day of the festival—Jesus stood and cried aloud, ‘If anyone is thirsty, let him come to me and drink.`; ODV: `On the final, great day of the festival, Jesus stood and called out in a loud voice, ...` |
| **7:38** | OLV, ODV | OLV echoed NASB (`Out of his innermost being will flow`); ODV dropped `αὐτοῦ` obscuring the vv. 37–38 antecedent crux | OLV: `“Out of his innermost depths will flow rivers of living water.”’`; ODV: `“Streams of living water will flow from deep within them.”’` |
| **7:45** | OLV | Perfect `have you not brought` for aorist `οὐκ ἠγάγετε` | `‘Why did you not bring him in?’` |
| **7:46** | ODV | **Byzantine variant leak**: `this man` imported Byz `ὡς οὗτος ὁ ἄνθρωπος` into SR shorter text | `The guards answered, ‘No one has ever spoken like this!’` |
| **7:47** | OLV | Dropped negative bias of interrogative `Μή` | `‘Surely you have not been led astray as well?` |
| **7:49** | ODV | Unwarranted addition `by God` for bare `ἐπάρατοί εἰσιν` | `and they are under a curse!’` |
| **7:51** | ODV | Shifted present `τί ποιεῖ` (`what he is doing`) to perfect (`what they have actually done`) | `finding out what they are actually doing?’` |
| **7:52** | Note | Clarify implied object of `Ἐραύνησον` | Noted `where ‘the Scriptures’ is the implied object` (echoing 5:39). |

## 4. Verification
Validated `translations/nt/JHN/ch_07.json` programmatically with Python (`apply_audit_ch78.py` and `stats_ch78.py`): **0 errors**, **0 ratio warnings**, **0 straight quotes**, **0 quote/bracket imbalances**, **100% glossary citation accuracy**.
