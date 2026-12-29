# Pass C — Two-Stage Blind Back-Translation Audit: Romans (ROM 1, 3, 4, 5, 7, 8, 9, 11)

- **Audit Method:** Strict two-stage protocol — Stage 1 performed **blind** on `OLV` (`literary`) and `ODV` (`dynamic`) only; Stage 2 verified every flag against raw SR-GNT Greek tokens/morphology (`data/nt/ROM/ch_*.json`), `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing `exegetical_note` entries.
- **Files Audited & Updated:** `translations/nt/ROM/ch_{01,03,04,05,07,08,09,11}.json`
- **Surgical Fixes Applied:** **30** edits across **27** verses (11 `OLV`, 19 `ODV`).
- **Pass B Locks Preserved (Verified):**
  - `ROM 1:17 OLV` — `The righteous one shall live by faith.` ✅
  - `ROM 3:25 OLV` — `propitiation—the mercy seat of atonement` ✅ *(stray space after closing em-dash removed only)*
  - `ROM 4:3 OLV` — `believed God, and it was credited to him as righteousness` ✅
  - `ROM 8:3 ODV` — `weak flesh` ✅
  - `ROM 8:4 ODV` — `fallen flesh` ✅
- **Verification Gate (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 8 chapters (`ROM 01, 03, 04, 05, 07, 08, 09, 11`).
- **Typography & Hard Gates:** 0 single `[...]`, 0 ASCII quotes, 0 em-dash whitespace errors, 0 double spaces, 100% balanced curly quotes (including multi-verse OT block quotes `3:10–18`, `4:7–8`, `9:27–28`, `11:9–10`, `11:26–27`).

---

## Summary of Stage 2 Fixes (Before → After)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 Greek Verdict & Fix |
| :--- | :--- | :--- | :--- |
| **1:12** | OLV | Redundant triple mutual wording | `συμπαρακληθῆναι` is a single compound verb. **Removed redundant `together`.** |
| **1:15** | OLV | Logical-connector drift (`Therefore`) | `Οὕτως` (Adv, manner/resumptive), not `οὖν`. **Changed `Therefore,` → `So,`.** |
| **1:17** | ODV | Double gloss `from start to finish` | Unflagged interpretive doublet alongside `from faith to faith` (`ἐκ πίστεως εἰς πίστιν`). **Removed `, from start to finish`.** |
| **3:20** | OLV | **Logical-connector reversal (`Therefore`)** | `Διότι` (G1360) = **because/for**, introducing the ground of v. 19 (`Διότι ... διὰ γάρ`). **Changed `Therefore ... , since` → `Because ... —for`.** |
| **3:20** | ODV | **Logical-connector reversal (`For this reason`)** | Same `Διότι ... γάρ` fix. **Changed `For this reason, ... ;` → `Because ... —for`.** |
| **3:25** | OLV | Em-dash whitespace typo | `atonement— through faith`. **Removed stray space → `atonement—through faith`.** *(Pass B lock verbatim.)* |
| **3:27** | ODV | `principle` blurs `νόμος` wordplay | Paul deliberately puns on `νόμος` (`Διὰ ποίου νόμου; ... διὰ νόμου πίστεως`). **Restored `law` wording.** |
| **4:12** | OLV | Broken apposition (`of ... —for those`) | Parallel dative `τοῖς οὐκ ἐκ περιτομῆς μόνον`. **Changed `—for those` → `—of those`.** |
| **4:15** | ODV | Unwarranted `written` modifier | Greek reads simply `νόμος` (`μὴ ὄντος` / `οὐκ ἔστιν νόμος`). **Removed `written`.** |
| **4:18** | ODV | Unwarranted narrative expansion | `under the stars` imports Gen 15:5 narrative detail absent from `κατὰ τὸ εἰρημένον`. **Removed `under the stars`.** |
| **4:20** | ODV | Awkward tautology `honored God’s glory` | `δοὺς δόξαν τῷ Θεῷ`. **Changed → `gave honor to God,`.** |
| **5:2** | OLV | Unidiomatic calque `boast upon` | `καυχώμεθα ἐπʼ ἐλπίδι`. **Changed → `boast in the hope` (matches 5:3).** |
| **5:4** | ODV | Breaks *sorites* chain repetition | `ὑπομονή` repeated from 5:3 (`patient endurance` → `perseverance`). **Aligned → `patient endurance`.** |
| **5:5** | OLV | False adversative `Yet` | Continuative `δέ` crowning 5:4’s chain. **Changed `Yet` → `And`.** |
| **5:10** | ODV | Lexical drift (`peace has been restored`) | Flattens `καταλλαγέντες` into `εἰρήνη` (5:1). **Changed → `we are reconciled,`.** |
| **5:11** | ODV | Lexical drift (`this restored peace`) | Flattens `τὴν καταλλαγήν`. **Changed → `this reconciliation.`** |
| **5:13** | ODV | Unwarranted `written` modifier | Greek reads simply `μὴ ὄντος νόμου`. **Removed `written`.** |
| **5:20** | OLV | Ambiguous dangling pronoun `beside it` | `παρεισῆλθεν` has no object pronoun in Greek. **Changed → `slipped in alongside`.** |
| **5:20** | ODV | Ambiguous dangling pronoun `beside them` | No clear plural antecedent in 5:19. **Changed → `slipped onto the scene alongside all this,`.** |
| **7:6** | OLV | Tense clash (`now we were discharged`) | `Νυνὶ δὲ κατηργήθημεν` (logical present + aorist). **Changed → `now we have been discharged`.** |
| **7:20** | ODV | Overstated `refuse to want` | `ὃ οὐ θέλω` (identical to 7:16). **Changed → `I do not want to do,`.** |
| **7:21** | ODV | `grim pattern` drops `νόμος` motif | `Εὑρίσκω ἄρα τὸν νόμον` links to `law` in 7:22–25. **Changed → `grim law`.** |
| **7:25** | OLV | Redundant interpretive gloss `on my own` | `αὐτὸς ἐγώ` = `I myself`; `on my own` over-specifies in formal tier. **Removed `on my own,`.** |
| **8:24** | ODV | Mixed metaphor `horizon into which we were saved` | `Τῇ γὰρ ἐλπίδι ἐσώθημεν`. **Changed → `For it was with this confident hope that we were saved.`** |
| **8:29** | ODV | Awkward phrasing `chose to know in advance` | `προέγνω` (cf. 11:2 ODV `chose and knew`). **Changed → `knew and chose beforehand, ... ahead of time`.** |
| **9:13** | ODV | Softened citation marker & gloss | Direct Mal 1:2–3 quote (`Καθὼς γέγραπται ... ἠγάπησα ... ἐμίσησα`). **Changed → `Just as Scripture declares: ‘I loved Jacob, and I rejected Esau.’`** |
| **11:8** | ODV | **Theological agency shift (`refuse to see`)** | `μὴ βλέπειν` = not seeing, not willful refusal (contrasts `fail to hear` in same line). **Changed → `eyes that fail to see and ears that fail to hear`.** |
| **11:10** | ODV | **Dropped Greek phrase `διὰ παντός`** | `διὰ παντὸς σύγκαμψον` omitted and replaced with `under a heavy load`. **Changed → `keep their backs bowed low forever!`** |
| **11:17** | OLV | Ambiguous pronoun `among them` | Reads as “broken-off branches” instead of remaining believing Israel (`ἐν αὐτοῖς`). **Changed → `among the remaining branches`.** |
| **11:36** | ODV | **Subject–verb grammar error** | Singular `all glory` requires singular verb. **Changed `belong` → `belongs`.** |

---

## Stage 2 Exact Diffs

### ROM 1
- **1:12 `OLV`**
  - `- that is, that we may be mutually encouraged together among you through each other’s faith, both yours and mine.`
  - `+ that is, that we may be mutually encouraged among you through each other’s faith, both yours and mine.`
- **1:15 `OLV`**
  - `- Therefore, as far as it rests with me, I am eager to preach the gospel to you also who are in Rome.`
  - `+ So, as far as it rests with me, I am eager to preach the gospel to you also who are in Rome.`
- **1:17 `ODV`**
  - `- Because in this good news, God’s own saving righteousness is being unveiled—from faith to faith, from start to finish—just as Scripture declares: ‘The one who is right with God by faith will live.’`
  - `+ Because in this good news, God’s own saving righteousness is being unveiled—from faith to faith—just as Scripture declares: ‘The one who is right with God by faith will live.’`

### ROM 3
- **3:20 `OLV`**
  - `- Therefore by works of the law no mortal flesh will be justified before him, since through the law comes clear knowledge of sin.`
  - `+ Because by works of the law no mortal flesh will be justified before him—for through the law comes clear knowledge of sin.`
- **3:20 `ODV`**
  - `- For this reason, no human being will ever be put right with God by performing the works of the Law; all the Law can do is bring a crystal-clear awareness of our sin.`
  - `+ Because no human being will ever be put right with God by performing the works of the Law—for all the Law can do is bring a crystal-clear awareness of our sin.`
- **3:25 `OLV`**
  - `- whom God publicly put forward as a propitiation—the mercy seat of atonement— through faith, by his blood—to demonstrate his righteousness, because he had passed over sins committed beforehand`
  - `+ whom God publicly put forward as a propitiation—the mercy seat of atonement—through faith, by his blood—to demonstrate his righteousness, because he had passed over sins committed beforehand`
- **3:27 `ODV`**
  - `- Where does that leave human boasting, then? Completely shut out! On what principle? One based on doing works? No—on the principle of faith!`
  - `+ Where does that leave human boasting, then? Completely shut out! By what sort of law? One grounded in works? No—through a law of faith!`

### ROM 4
- **4:12 `OLV`**
  - `- and likewise the father of the circumcised—for those who are not merely circumcised, but who also walk in the footsteps of the faith our father Abraham held before he was circumcised.`
  - `+ and likewise the father of the circumcised—of those who are not merely circumcised, but who also walk in the footsteps of the faith our father Abraham held before he was circumcised.`
- **4:15 `ODV`**
  - `- Because the Law ends up producing wrath—whereas where there is no written Law, there can be no formal violation of it.`
  - `+ Because the Law ends up producing wrath—whereas where there is no Law, there can be no formal violation of it.`
- **4:18 `ODV`**
  - `- When every human basis for hope was gone, Abraham still believed in confident hope, and so became the father of many nations—just as God had told him under the stars: ‘That is how vast your descendants will be.’`
  - `+ When every human basis for hope was gone, Abraham still believed in confident hope, and so became the father of many nations—just as God had told him: ‘That is how vast your descendants will be.’`
- **4:20 `ODV`**
  - `- Yet when it came to God’s promise, he never stumbled in unbelief; instead, he was filled with strength in his faith and honored God’s glory,`
  - `+ Yet when it came to God’s promise, he never stumbled in unbelief; instead, he was filled with strength in his faith and gave honor to God,`

### ROM 5
- **5:2 `OLV`**
  - `- through whom we have likewise gained admission by faith into this grace where we stand, and we boast upon the hope of God’s glory.`
  - `+ through whom we have likewise gained admission by faith into this grace where we stand, and we boast in the hope of God’s glory.`
- **5:4 `ODV`**
  - `- and perseverance builds proven character, and proven character gives rise to confident hope.`
  - `+ and patient endurance builds proven character, and proven character gives rise to confident hope.`
- **5:5 `OLV`**
  - `- Yet hope never puts us to shame, because God’s own love stands poured out within our hearts through the Holy Spirit given to us.`
  - `+ And hope never puts us to shame, because God’s own love stands poured out within our hearts through the Holy Spirit given to us.`
- **5:10 `ODV`**
  - `- For if we were reconciled to God through his Son’s death back when we were his enemies, how much more surely, now that peace has been restored, will we be rescued through his risen life!`
  - `+ For if we were reconciled to God through his Son’s death back when we were his enemies, how much more surely, now that we are reconciled, will we be rescued through his risen life!`
- **5:11 `ODV`**
  - `- Even more than that, we boast joyfully in God himself through our Lord Jesus Christ, through whom we have now received this restored peace.`
  - `+ Even more than that, we boast joyfully in God himself through our Lord Jesus Christ, through whom we have now received this reconciliation.`
- **5:13 `ODV`**
  - `- Sin was certainly present in the world long before the Law of Moses arrived, even though sin is not formally tallied on the books when no written law exists.`
  - `+ Sin was certainly present in the world long before the Law of Moses arrived, even though sin is not formally tallied on the books when no law exists.`
- **5:20 `OLV`**
  - `- Now the law slipped in beside it so that the trespass would multiply; yet where sin multiplied, grace overflowed beyond measure,`
  - `+ Now the law slipped in alongside so that the trespass would multiply; yet where sin multiplied, grace overflowed beyond measure,`
- **5:20 `ODV`**
  - `- The Law of Moses slipped onto the scene beside them, making human offenses multiply all the more clearly. Yet wherever sin multiplied, God’s grace overflowed beyond all measure,`
  - `+ The Law of Moses slipped onto the scene alongside all this, making human offenses multiply all the more clearly. Yet wherever sin multiplied, God’s grace overflowed beyond all measure,`

### ROM 7
- **7:6 `OLV`**
  - `- Yet now we were discharged from the law, having died to what once held us fast, so that we serve as slaves in the Spirit’s newness and not in the oldness of the written letter.`
  - `+ Yet now we have been discharged from the law, having died to what once held us fast, so that we serve as slaves in the Spirit’s newness and not in the oldness of the written letter.`
- **7:20 `ODV`**
  - `- So if I keep doing the very thing I refuse to want, it is no longer I myself running the show, but the sin entrenched inside me.`
  - `+ So if I keep doing the very thing I do not want to do, it is no longer I myself running the show, but the sin entrenched inside me.`
- **7:21 `ODV`**
  - `- So I discover this grim pattern at work inside me: the very moment I set my heart on doing what is good, evil is waiting right at my elbow.`
  - `+ So I discover this grim law at work inside me: the very moment I set my heart on doing what is good, evil is waiting right at my elbow.`
- **7:25 `OLV`**
  - `- Thanks be to God through Jesus Christ our Lord! So then, on my own, I myself serve the law of God with my mind, yet with my flesh I serve the law of sin.`
  - `+ Thanks be to God through Jesus Christ our Lord! So then, I myself serve the law of God with my mind, yet with my flesh I serve the law of sin.`

### ROM 8
- **8:24 `ODV`**
  - `- For this confident hope is the horizon into which we were saved. Yet something already seen is not hope—who still hopes for what lies right before their eyes?`
  - `+ For it was with this confident hope that we were saved. Yet something already seen is not hope—who still hopes for what lies right before their eyes?`
- **8:29 `ODV`**
  - `- For those whom God chose to know in advance, he also marked out beforehand to be reshaped into the likeness of his Son, so that his Son would stand as the firstborn among a vast family of brothers and sisters.`
  - `+ For those whom God knew and chose beforehand, he also marked out ahead of time to be reshaped into the likeness of his Son, so that his Son would stand as the firstborn among a vast family of brothers and sisters.`

### ROM 9
- **9:13 `ODV`**
  - `- This echoes what Scripture says: ‘I chose to love Jacob, but I rejected Esau.’`
  - `+ Just as Scripture declares: ‘I loved Jacob, and I rejected Esau.’`

### ROM 11
- **11:8 `ODV`**
  - `- just as Scripture declares: ‘God put them under a heavy spirit of numbness—giving them eyes that refuse to see and ears that fail to hear—right down to this very day.’`
  - `+ just as Scripture declares: ‘God put them under a heavy spirit of numbness—giving them eyes that fail to see and ears that fail to hear—right down to this very day.’`
- **11:10 `ODV`**
  - `- Darken their eyes so they cannot see, and leave their backs bowed low under a heavy load!’`
  - `+ Darken their eyes so they cannot see, and keep their backs bowed low forever!’`
- **11:17 `OLV`**
  - `- Yet if some of the branches were broken off, and you—a wild olive shoot—were grafted in among them and became a sharer in the nourishing root of the olive tree,`
  - `+ Yet if some of the branches were broken off, and you—a wild olive shoot—were grafted in among the remaining branches and became a sharer in the nourishing root of the olive tree,`
- **11:36 `ODV`**
  - `- For everything originates from him, continues through him, and finds its goal in him. To him belong all glory forever! Amen.`
  - `+ For everything originates from him, continues through him, and finds its goal in him. To him belongs all glory forever! Amen.`

---

## Key Stage 1 Flags Audited & Confirmed Kept (No Change Needed)

- **1:5 `ODV` (`me` vs `we`)** — Epistolary plural `ἐλάβομεν` explained in `exegetical_note`; `OLV` preserves `we`.
- **1:19 `OLV` (`plain among them`)** — Faithful to `ἐν αὐτοῖς`.
- **1:25 `OLV` (`the lie`)** — Matches articular `τῷ ψεύδει`.
- **1:28 `OLV` (`disqualified mind`)** — Preserves wordplay `ἐδοκίμασαν` / `ἀδόκιμον`.
- **3:9 `OLV` (`Are we any better off?`)** — Accurate to middle `Προεχόμεθα`; `ODV` clarifies `we Jews`.
- **3:19–31 (`law` vs `Law`)** — Matches `glossary_pauline.json` tier policy (`OLV`: lowercase `law`; `ODV`: capitalized `Law`).
- **3:24 `OLV` (`declared righteous`)** — Participial continuation of `δικαιούμενοι` following `πάντες` (3:23).
- **4:3 `ODV` (`credited that trust`)** — Supported by `4:5` (`λογίζεται ἡ πίστις αὐτοῦ`) and `exegetical_note`; `OLV` lock untouched.
- **5:1 `OLV`/`ODV` (`let us have` / `let us live in`)** — Matches SR-GNT hortatory subjunctive `ἔχωμεν`.
- **5:19 `OLV` (`were made sinners ... will be made righteous`)** — Valid literary rendering of `καθίστημι`; `OAV` locks `constituted`.
- **7:4 `OLV` (`you ... we`)** — Mirrors exact Greek shift (`ὑμεῖς ... καρποφορήσωμεν`).
- **7:21 `OLV` (`this law`)** — Preserves `τὸν νόμον`.
- **8:2 `OLV`/`ODV` (`you`)** — Matches SR-GNT reading `σε`.
- **8:7 `OLV` (`For`)** — Accurate for `Διότι`.
- **8:10 `OLV` (`the Spirit is life`)** — Matches SR-GNT capitalization `Πνεῦμα`.
- **8:12 `OLV`** — Mirrors Paul’s deliberate ellipsis/aposiopesis.
- **8:28 `OLV`/`ODV` (`God works`)** — Matches SR-GNT `συνεργεῖ ὁ Θεός`.
- **9:5 `OLV`/`ODV` (`God over all`)** — Matches SR-GNT punctuation and balanced `exegetical_note` presenting both punctuation options.
- **9:22 `OLV` (`fitted for destruction`)** — Preserves middle/passive nuance of `κατηρτισμένα`.
- **11:6 `OLV`/`ODV`** — Matches SR-GNT (omits Byzantine longer expansion).
- **11:7 `OLV` (`chosen remnant`)** — Matches `exegetical_note` gloss of abstract `ἡ ἐκλογή`.
- **11:31 `OLV`/`ODV` (`now`)** — Matches SR-GNT (double `νῦν`).
- **11:32 `ODV` (`every group alike`)** — Faithfully reflects corporate `τοὺς πάντας` explained in `exegetical_note`.

---

## Automated Verification Output

```text
audit_chapter(ROM, 01) -> ([], [])
audit_chapter(ROM, 03) -> ([], [])
audit_chapter(ROM, 04) -> ([], [])
audit_chapter(ROM, 05) -> ([], [])
audit_chapter(ROM, 07) -> ([], [])
audit_chapter(ROM, 08) -> ([], [])
audit_chapter(ROM, 09) -> ([], [])
audit_chapter(ROM, 11) -> ([], [])
PASS B LOCK CHECK: 5/5 passed
TYPOGRAPHY HARD-GATE CHECK: 0 issues
TOTAL audit_chapter errors=0, warnings=0
```
