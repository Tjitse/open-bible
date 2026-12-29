# Wave B: Two-Stage Blind Back-Translation Audit — John 13, 15, 16, 18, 19, 20, 21

## Scope & Protocol
- **Book / Chapters:** Gospel of John (`JHN`) `13, 15, 16, 18, 19, 20, 21` (7 chapters, 236 verses).
- **Stage 1 (Blind Pass):** Read only `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 236 verses without opening `data/nt/` or `analytical` (`OAV`), flagging ambiguous/dangling pronouns, logical-connector drift, doctrinal over-reads, tense/punctuation issues, register inconsistencies, and awkward phrasing.
- **Stage 2 (SR-GNT Verification & Surgical Fix):** Verified every Stage-1 flag against raw SR-GNT Greek tokens, morphology, Byzantine diff strings, `CHARTER.md`, `data/nt/JHN/glossary.json`, and existing `exegetical_note` apparatus entries before applying **only genuine, high-value surgical fixes**.

## Summary
- **Total surgical edits applied:** **26** (across **25** verses; `OLV`: **16**, `ODV`: **10**).
- **By chapter:** JHN 13: 4, JHN 15: 3, JHN 16: 4, JHN 18: 3, JHN 19: 5, JHN 20: 4, JHN 21: 3
- **Mandatory Locks Verified (0 drift):**
  - `Ἰουδαῖος`: `Judean authorities` (OLV) / `Jewish religious leaders` or `Jewish leaders` (ODV) for hostile leadership (13:33; 18:12, 14, 31, 36, 38; 19:7, 12, 14, 31, 38; 20:19); `Jews` / `Jewish` for identity, customs, festivals, and royal title.
  - `παράκλητος`: `Advocate` (OLV) / `Advocate and Helper` (ODV) locked at 15:26 and 16:7.
  - `Ἑβραϊστί`: `Hebrew` (OLV) / `Aramaic` (ODV) locked at 19:13, 19:17, 19:20, 20:16.
  - `κόλπος`: `intimate side` (OLV 13:23) retained per `glossary.json` #20.
  - `Rule 1` past-tense narrative historical presents in `OLV`: **0 warnings**.

## Automated Verification Gates
| Chapter | `export_nt.audit_chapter` Errors | Warnings | Mechanical Gates |
|---|---:|---:|---|
| JHN 13 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 15 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 16 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 18 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 19 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 20 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |
| JHN 21 | 0 | 0 | PASS (0 straight quotes, balanced curly quotes, 0 single `[...]`, 0 double spaces, 0 stray markdown, 0 ASCII papyrus sigla, 0 OLV contractions) |

## Itemized Before / After Log

### 1. `JHN 13:10` (ODV) — Logical Connector
- **SR-GNT Greek:** `εἰ μὴ τοὺς πόδας νίψασθαι, ἀλλʼ ἔστιν καθαρὸς ὅλος`
- **Before:** needs only to rinse off their feet; rather, they are clean from head to foot.
- **After:** needs only to rinse off their feet; in fact, they are clean from head to foot.
- **Rationale:** In English, “rather” normally corrects a negated clause; following “needs only,” “in fact” conveys the positive contrast idiomatically.

### 2. `JHN 13:20` (ODV) — Lexical Precision / Over-Explicitness
- **SR-GNT Greek:** `λαμβάνει τὸν πέμψαντά με`
- **Before:** welcomes the Father who sent me.’
- **After:** welcomes the One who sent me.’
- **Rationale:** SR-GNT has τὸν πέμψαντά με (“the One who sent me”) without Πατήρ; aligns ODV with OLV and ODV 15:21 / 16:5.

### 3. `JHN 13:27` (ODV) — Verbal Aspect / Specificity
- **SR-GNT Greek:** `Ὃ ποιεῖς, ποίησον τάχιον.`
- **Before:** ‘Whatever you are about to do, go and do it quickly.’
- **After:** ‘What you are doing—go and do it quickly.’
- **Rationale:** Greek has specific relative Ὃ (not “whatever”) and present active ποιεῖς (“you are doing”), capturing the betrayal already underway.

### 4. `JHN 13:36` (OLV) — Grammar / Punctuation (Comma Splice)
- **SR-GNT Greek:** `οὐ δύνασαί μοι νῦν ἀκολουθῆσαι, ἀκολουθήσεις δὲ ὕστερον.`
- **Before:** cannot follow me now, later, though, you will follow.’
- **After:** cannot follow me now; later, though, you will follow.’
- **Rationale:** Fixes comma splice between two independent clauses with a semicolon matching the contrastive δέ.

### 5. `JHN 15:19` (ODV) — Over-Read / Temporal Addition
- **SR-GNT Greek:** `Εἰ ἐκ τοῦ κόσμου ἦτε`
- **Before:** If you still belonged to the world,
- **After:** If you belonged to the world,
- **Rationale:** No ἔτι (“still”) appears in Greek; removes unwarranted temporal implication while preserving the counterfactual condition.

### 6. `JHN 15:22` (ODV) — Lexical Scope / Glossary Alignment
- **SR-GNT Greek:** `ἁμαρτίαν οὐκ εἴχοσαν`
- **Before:** they would not be guilty of this sin;
- **After:** they would not be guilty of sin;
- **Rationale:** No demonstrative modifier appears in Greek; preserves John’s root singular ἁμαρτία (“sin,” glossary #35) without narrowing to one act.

### 7. `JHN 15:24` (ODV) — Lexical Scope / Glossary Alignment
- **SR-GNT Greek:** `ἁμαρτίαν οὐκ εἴχοσαν`
- **Before:** they would not be guilty of this sin;
- **After:** they would not be guilty of sin;
- **Rationale:** Matches 15:22 fix: no demonstrative modifier in Greek; preserves root singular ἁμαρτία.

### 8. `JHN 16:2` (ODV) — Doctrinal / Lexical Precision
- **SR-GNT Greek:** `δόξῃ λατρείαν προσφέρειν τῷ Θεῷ`
- **Before:** will think he is presenting a holy sacrifice to God.
- **After:** will think he is offering sacred service to God.
- **Rationale:** λατρεία denotes sacred service / cultic worship (LSJ, Abbott-Smith p. 265), not specifically θυσία (“sacrifice”).

### 9. `JHN 16:13` (OLV) — Readability / Clause Punctuation
- **SR-GNT Greek:** `ἀλλʼ ὅσα ἀκούσει, λαλήσει`
- **Before:** whatever he will hear he will speak,
- **After:** whatever he will hear, he will speak,
- **Rationale:** Preserves SR-GNT’s distinctive future ἀκούσει while adding the Greek-matching clause boundary comma for clean oral cadence.

### 10. `JHN 16:28` (OLV) — Logical Connector / Misleading Idiom
- **SR-GNT Greek:** `πάλιν ἀφίημι τὸν κόσμον, καὶ πορεύομαι πρὸς τὸν Πατέρα`
- **Before:** once more I leave the world and journey to the Father.’
- **After:** again, I leave the world and journey to the Father.’
- **Rationale:** “Once more” falsely implies Jesus left the world a prior time; discourse-contrastive πάλιν (“again, / in turn”) marks the upward return.

### 11. `JHN 16:28` (ODV) — Logical Connector / Misleading Idiom
- **SR-GNT Greek:** `πάλιν ἀφίημι τὸν κόσμον, καὶ πορεύομαι πρὸς τὸν Πατέρα`
- **Before:** and once more, I am leaving the world behind and returning to the Father.’
- **After:** now in turn, I am leaving the world behind and returning to the Father.’
- **Rationale:** Eliminates misleading “once more” implication; clearly conveys the turning-point of the descent–ascent parabola.

### 12. `JHN 18:12` (OLV) — Lexical Consistency (Same Chapter)
- **SR-GNT Greek:** `Ἡ οὖν σπεῖρα, καὶ ὁ χιλίαρχος`
- **Before:** Then the detachment of soldiers, their commander,
- **After:** Then the cohort of soldiers, their commander,
- **Rationale:** Aligns σπεῖρα in 18:12 with 18:3 OLV (“the cohort of soldiers”), eliminating same-scene drift.

### 13. `JHN 18:22` (OLV) — Ambiguous Pronoun
- **SR-GNT Greek:** `εἷς παρεστηκὼς τῶν ὑπηρετῶν ἔδωκεν ῥάπισμα τῷ Ἰησοῦ`
- **Before:** one of the officers standing beside him slapped Jesus,
- **After:** one of the officers standing by slapped Jesus,
- **Rationale:** Removes ambiguous “beside him” (could point to Jesus or the high priest); Greek παρεστηκώς is absolute with no pronoun.

### 14. `JHN 18:25` (OLV) — Natural Literary Phrasing
- **SR-GNT Greek:** `Ἠρνήσατο ἐκεῖνος καὶ εἶπεν, “Οὐκ εἰμί.”`
- **Before:** That man denied it and said, ‘I am not.’
- **After:** He denied it and said, ‘I am not.’
- **Rationale:** “That man” reads stiff and detached immediately after naming Simon Peter; standard narrative “He” reads naturally in OLV.

### 15. `JHN 19:6` (OLV) — Lexical Consistency
- **SR-GNT Greek:** `οἱ ἀρχιερεῖς καὶ οἱ ὑπηρέται`
- **Before:** when the chief priests and their temple officers saw him,
- **After:** when the chief priests and the officers saw him,
- **Rationale:** Aligns ὑπηρέται with OLV 18:3, 12, 18, 22 (“officers”) and removes unstated “their temple.”

### 16. `JHN 19:16` (OLV) — Logical Connector / Repetition
- **SR-GNT Greek:** `ἵνα σταυρωθῇ. Παρέλαβον Δὲ τὸν Ἰησοῦν· αὑτόν ἀπήγαγον`
- **Before:** to be crucified. Then they took charge of Jesus and led him away.
- **After:** to be crucified. And they took charge of Jesus and led him away.
- **Rationale:** SR-GNT has Τότε οὖν in v. 16a and δέ (not τότε) in v. 16b; removes repetitive “Then … Then.”

### 17. `JHN 19:19` (OLV) — Internal Consistency
- **SR-GNT Greek:** `Ἰησοῦς ὁ Ναζωραῖος`
- **Before:** It read, ‘Jesus the Nazarene, the King of the Jews.’
- **After:** It read, ‘Jesus of Nazareth, the King of the Jews.’
- **Rationale:** Aligns OLV 19:19 with OLV 18:5, 18:7 and ODV 18:5, 18:7, 19:19 (all “Jesus of Nazareth”).

### 18. `JHN 19:28` (OLV) — Tense Sequence
- **SR-GNT Greek:** `εἰδὼς ὁ Ἰησοῦς ὅτι ἤδη πάντα τετέλεσται`
- **Before:** knowing that all things have now been brought to completion,
- **After:** knowing that all things had now been brought to completion,
- **Rationale:** Aligns embedded verb with past-tense narrative frame (“Jesus said”), eliminating jarring tense shift in English prose.

### 19. `JHN 19:31` (OLV) — Ambiguous / Dangling Pronoun
- **SR-GNT Greek:** `ἠρώτησαν τὸν Πιλᾶτον ἵνα κατεαγῶσιν αὐτῶν τὰ σκέλη, καὶ ἀρθῶσιν.`
- **Before:** asked Pilate to have their legs broken and the bodies removed.
- **After:** asked Pilate to have the men’s legs broken and the bodies removed.
- **Rationale:** Removes dangling “their” (which could grammatically refer back to “the Judean authorities” or “the bodies”).

### 20. `JHN 20:7` (OLV) — Tautology / Tier Alignment
- **SR-GNT Greek:** `καὶ τὸ σουδάριον, ὃ ἦν ἐπὶ τῆς κεφαλῆς αὐτοῦ`
- **Before:** and the head-cloth that had been over his head,
- **After:** and the face-cloth that had been over his head,
- **Rationale:** Eliminates awkward repetition “head-cloth … head”; aligns OLV with OAV (“face-cloth”) and Latin sudarium.

### 21. `JHN 20:19` (ODV) — Redundancy / Chronological Clarity
- **SR-GNT Greek:** `Οὔσης οὖν ὀψίας τῇ ἡμέρᾳ ἐκείνῃ τῇ μιᾷ σαββάτων`
- **Before:** That Sunday evening—still the first day of the week—the disciples were behind locked doors
- **After:** That evening, on the first day of the week, the disciples were behind locked doors
- **Rationale:** Removes awkward redundant parenthetical “That Sunday evening—still the first day of the week—” and aligns with ODV 20:1.

### 22. `JHN 20:23` (OLV) — Awkward / Archaic Syntax
- **SR-GNT Greek:** `Ἄν τινων ἀφῆτε τὰς ἁμαρτίας, ἀφέωνται αὐτοῖς·`
- **Before:** If you forgive anyone’s sins, they stand forgiven them; if you retain anyone’s,
- **After:** If you forgive anyone’s sins, they stand forgiven; if you retain anyone’s,
- **Rationale:** Removes clunky archaic bare dative “forgiven them” while retaining the perfect-passive force “stand forgiven … stand retained.”

### 23. `JHN 20:27` (ODV) — Doctrinal Nuance / Clean-Room Phrasing
- **SR-GNT Greek:** `καὶ μὴ γίνου ἄπιστος, ἀλλὰ πιστός.`
- **Before:** Stop letting unbelief take hold of you—choose to believe!’
- **After:** Stop slipping into unbelief; instead, become one who believes!’
- **Rationale:** Removes voluntaristic “choose to believe” absent from γίνομαι; avoids modern-Bible echoes and preserves John’s avoidance of noun πίστις.

### 24. `JHN 21:5` (OLV) — Register Consistency (OLV)
- **SR-GNT Greek:** `Παιδία, μή τι προσφάγιον ἔχετε;`
- **Before:** ‘Lads, you haven’t any fish to eat, have you?’
- **After:** ‘Lads, you have no fish to eat, do you?’
- **Rationale:** Removes the lone contraction (“haven’t”) found across all 7 audited OLV chapters while keeping the μή negative-expectation tag.

### 25. `JHN 21:11` (OLV) — Modifier Placement
- **SR-GNT Greek:** `εἵλκυσεν τὸ δίκτυον εἰς τὴν γῆν μεστὸν ἰχθύων μεγάλων ἑκατὸν πεντήκοντα τριῶν`
- **Before:** hauled the net onto the land, brimming with large fish—one hundred and fifty-three of them; and even with so many,
- **After:** hauled the net, brimming with large fish—one hundred and fifty-three of them—onto the land; and even with so many,
- **Rationale:** Attaches “brimming with large fish” directly to “the net” instead of “the land.”

### 26. `JHN 21:20` (OLV) — Word Order / Natural Cadence
- **SR-GNT Greek:** `ὃς καὶ ἀνέπεσεν ἐν τῷ δείπνῳ ἐπὶ τὸ στῆθος αὐτοῦ`
- **Before:** —the very one who also had leaned back at the supper against his chest and asked,
- **After:** —the very one who had also leaned back against his chest at the supper and asked,
- **Rationale:** Smooths awkward adverb/phrase ordering (“also had leaned back at the supper against his chest”).

## Notable Stage-1 Flags Investigated & Intentionally Retained
- **`JHN 13:2` (OLV `in the heart`):** SR-GNT omits `Ἰούδα` (Byzantine smooths to genitive `Ἰούδα`); existing `exegetical_note` explicitly records the intentional ambiguity (`Judas’s heart, or possibly the devil’s own heart/resolve`). Retained.
- **`JHN 13:23` (OLV `intimate side`):** Locked in `data/nt/JHN/glossary.json` #20 (`κόλπος`). Retained.
- **`JHN 13:32` (OLV/ODV omitting `If God has been glorified in him`):** Matches earliest Alexandrian/Western witnesses and SR-GNT (`VAR-13.32`). Retained.
- **`JHN 16:24` (OLV `Keep asking` vs. ODV `Start asking`):** Matches existing `exegetical_note` on present imperative `Αἰτεῖτε`; ODV conveys the ingressive context smoothly. Retained.
- **`JHN 18:10, 18, 26` (OLV `servant` for `δοῦλος`):** Within `glossary.json` #36 range (`servant [slave]`); natural for high priest’s household staff while preserving `slave` in 13:16; 15:15, 20. Retained.
- **`JHN 18:28` (OLV `Then they led Jesus`):** Faithful to Greek unmarked plural `Ἄγουσιν` following flashback in vv. 25–27; ODV clarifies `the officials`. Retained.
- **`JHN 19:38` (OLV/ODV `they came and took him away`):** Matches SR-GNT plural `Ἦλθον οὖν καὶ ἦραν αὑτόν` (vs. Byzantine singular `Ἦλθεν ... ἦρεν`). Retained.
- **`JHN 21:17` (OLV open quote at end of verse):** Intentionally continues Jesus’ speech directly into `21:18`, closing at end of `21:18`. Verified balanced.
- **`JHN 21:23` (OLV `brothers and sisters`):** Intentional inclusive rendering of fellowship plural `τοὺς ἀδελφούς`, documented in `exegetical_note`. Retained.
