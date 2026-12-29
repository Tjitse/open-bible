# Wave A1: Two-Stage Blind Back-Translation Audit — 2 Corinthians (1–13)

- **Scope:** `2CO 1–13` (13 chapters, `translations/nt/2CO/ch_01.json`–`ch_13.json`)
- **Protocol:** Strict two-stage blind audit — Stage 1 read English `OLV`/`ODV` only (no Greek or `OAV`), Stage 2 verified every flag against SR-GNT Greek (`data/nt/2CO/ch_*.json`), `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing `exegetical_note` entries.
- **Total Surgical Edits Applied:** **26** edits across **12** chapters
- **Preserved Locks & Boundaries:**
  - **Pass B lock intact:** `2CO 5:21 ODV` preserved verbatim (`might become the very righteousness of God`).
  - **Byzantine versification alignment intact:** `2CO 13:14` retains `[[ ... ]]` in `OAV`/`OLV`/`ODV` (matching `byzantine_only: true`).
- **Verification Gates:**
  - `export_nt.audit_chapter` (all 13 chapters): **0 errors, 0 warnings**
  - Custom hard-gate scan (single `[...]`, straight ASCII quotes, unbalanced curly quotes, ASCII papyrus sigla, stray markdown, double spaces): **0 issues**
  - JSON validity: **13/13 valid UTF-8 JSON**

## Itemized Before / After Log

### 1. `2CO 1:17` (`ODV`) — Doctrinal/ethical precision
- **Before:** When I made those plans and later changed them, do you really think I was being flippant? Do I decide things by shallow, self-serving motives, speaking out of both sides of my mouth—saying ‘Yes, yes’ when I really mean ‘No, no’?
- **After:** When I made those plans and later changed them, do you really think I was being flippant? Do I decide things by shallow, self-serving motives, speaking out of both sides of my mouth—saying ‘Yes, yes’ one moment and ‘No, no’ the next?
- **SR-GNT Rationale:** Greek ἵνα ᾖ παρʼ ἐμοὶ τὸ “Ναὶ, ναὶ”, καὶ τὸ “Οὒ, οὔ;” rebuts fickleness/vacillation (τῇ ἐλαφρίᾳ), not deliberate duplicity.

### 2. `2CO 1:19` (`OLV`) — Verbal aspect (perfect)
- **Before:** For the Son of God, Jesus Christ, whom we proclaimed among you—I and Silvanus and Timothy—was not ‘Yes’ and ‘No,’ but in him it has always been ‘Yes.’
- **After:** For the Son of God, Jesus Christ, whom we proclaimed among you—I and Silvanus and Timothy—was not ‘Yes’ and ‘No,’ but in him it has become an enduring ‘Yes.’
- **SR-GNT Rationale:** Preserves the sharp aspect shift from aorist ἐγένετο to perfect γέγονεν (decisive realization with enduring state) rather than flattening to “always been.”

### 3. `2CO 2:5` (`ODV`) — Logical-connector accuracy
- **Before:** Now, if a certain person has caused sorrow, he has not hurt me so much as he has hurt all of you—at least to some degree, so I do not overstate it.
- **After:** Now, if a certain person has caused sorrow, he has not merely hurt me; to some degree—so that I do not overstate it—he has hurt all of you.
- **SR-GNT Rationale:** Eliminates tension with 2:4 (“many tears”) and aligns cleanly with Greek οὐκ ἐμὲ λελύπηκεν, ἀλλὰ ἀπὸ μέρους, ἵνα μὴ ἐπιβαρῶ, πάντας ὑμᾶς.

### 4. `2CO 2:16` (`OLV`) — Number accuracy
- **Before:** to the one a scent from death to death, to the other a fragrance from life to life. And who is competent for these things?
- **After:** to some a scent from death to death, to others a fragrance from life to life. And who is competent for these things?
- **SR-GNT Rationale:** Greek οἷς μὲν ... οἷς δέ is dative plural, matching the plural groups in v. 15.

### 5. `2CO 3:14` (`OLV`) — Pronoun disambiguation
- **Before:** Yet their minds grew dull. For until this very day, at the reading of the old covenant, that same veil remains unlifted, because in Christ it is brought to an end.
- **After:** Yet their minds grew dull. For until this very day, at the reading of the old covenant, that same veil remains unlifted, because in Christ the veil is brought to an end.
- **SR-GNT Rationale:** Resolves ambiguous pronoun “it” (could be misread as “old covenant”) in favor of neuter antecedent τὸ κάλυμμα (“the veil”), agreeing with neuter ἀνακαλυπτόμενον.

### 6. `2CO 3:18` (`ODV`) — Clean-room phrasing
- **Before:** And all of us—with no veil covering our faces—behold the Lord’s glory as in a mirror, and are continually being transformed into his very likeness, moving from one degree of glory to an ever greater glory; and this comes from the Lord, who is the Spirit.
- **After:** And all of us—with no veil covering our faces—behold the Lord’s glory as in a mirror, and are continually being transformed into his very likeness, advancing from glory into an ever-deeper glory; and this comes from the Lord, who is the Spirit.
- **SR-GNT Rationale:** Removes verbatim ESV/NRSV echo “from one degree of glory” while vividly rendering ἀπὸ δόξης εἰς δόξαν.

### 7. `2CO 4:2` (`ODV`) — Semantic precision
- **Before:** On the contrary, we have turned our backs on every secret, shameful tactic. We refuse to operate with deceit or twist God’s word to suit ourselves; instead, by setting the truth out in plain sight, we entrust our reputation to every person’s conscience right before God.
- **After:** On the contrary, we have turned our backs on every secret, shameful tactic. We refuse to operate with deceit or twist God’s word to suit ourselves; instead, by setting the truth out in plain sight, we openly present ourselves to every person’s conscience right before God.
- **SR-GNT Rationale:** Greek συνιστάνοντες ἑαυτοὺς means commending/presenting ourselves—not merely managing or entrusting “our reputation.”

### 8. `2CO 4:10` (`OLV`) — Clean-room / naturalness
- **Before:** always bearing about in our body the dying of Jesus, so that Jesus’s life may also be revealed in our body.
- **After:** always carrying in our body the dying of Jesus, so that Jesus’s life may also be revealed in our body.
- **SR-GNT Rationale:** Removes archaic KJV echo “bearing about in our body” while accurately rendering περιφέροντες.

### 9. `2CO 4:13` (`ODV`) — Internal consistency
- **Before:** Yet we share that same Spirit-given faith expressed in Scripture: ‘I trusted, and therefore I spoke out.’ In that same spirit, we trust God, and that is why we keep speaking out,
- **After:** Yet we share that same spirit of faith expressed in Scripture: ‘I trusted, and therefore I spoke out.’ In that same spirit, we trust God, and that is why we keep speaking out,
- **SR-GNT Rationale:** Eliminates contradiction between capitalized “Spirit-given” and lowercase “that same spirit” within the same verse; matches OAV/OLV and Ps 115:1 LXX context.

### 10. `2CO 4:18` (`ODV`) — Doctrinal / syntax precision
- **Before:** so long as we keep our gaze fixed not on what is visible right now, but on what cannot yet be seen; for everything visible is temporary, while what is unseen lasts forever.
- **After:** as we keep our gaze fixed not on what is visible right now, but on what cannot yet be seen; for everything visible is temporary, while what is unseen lasts forever.
- **SR-GNT Rationale:** Greek genitive absolute μὴ σκοπούντων ἡμῶν expresses attendant circumstance/manner, not a conditional requirement (“so long as”) for receiving eternal glory.

### 11. `2CO 5:3` (`OLV`) — Naturalness / clarity
- **Before:** if indeed, having put on our clothing, we shall not be found naked.
- **After:** if indeed, once we are clothed, we shall not be found naked.
- **SR-GNT Rationale:** Removes tautological phrasing “having put on our clothing ... naked” while faithfully reflecting SR-GNT aorist middle participle ἐνδυσάμενοι.

### 12. `2CO 5:3` (`ODV`) — Doctrinal precision
- **Before:** for once we are clothed with it, we will never be left spiritually naked.
- **After:** for once we are clothed with it, we will never be left naked and bodiless.
- **SR-GNT Rationale:** Paul’s metaphor (vv. 1–4) concerns embodied resurrection vs. disembodied existence (γυμνοί), not moral/“spiritual” nakedness.

### 13. `2CO 5:6` (`ODV`) — Critical clarity fix
- **Before:** So we remain confident at all times, knowing that as long as we live in this body, we are away from home with the Lord—
- **After:** So we remain confident at all times, knowing that as long as we live in this body, we are living away from home, apart from the Lord—
- **SR-GNT Rationale:** Eliminates severe parsing ambiguity where “away from home with the Lord” reads as the opposite of ἐκδημοῦμεν ἀπὸ τοῦ Κυρίου.

### 14. `2CO 5:17` (`ODV`) — Number / variant precision
- **Before:** Therefore, if anyone is united with Christ, there is a whole new creation! The old world has passed away; look, something brand new has arrived!
- **After:** Therefore, if anyone is united with Christ, there is a whole new creation! The old world has passed away; look, new things have burst into being!
- **SR-GNT Rationale:** Reflects plural neuter καινά and perfect γέγονεν in SR-GNT (γέγονεν καινά) without narrowing to singular “something” or importing Byzantine τὰ πάντα.

### 15. `2CO 7:11` (`OLV`) — Lexical precision
- **Before:** For look at what this very grief according to God accomplished in you: what earnestness—yes, what defense, what indignation, what dread, what yearning, what zeal, what justice! In every respect you showed yourselves pure in the matter.
- **After:** For look at what this very grief according to God accomplished in you: what earnestness—yes, what defense, what indignation, what dread, what yearning, what zeal, what exacting of justice! In every respect you showed yourselves pure in the matter.
- **SR-GNT Rationale:** Captures concrete forensic/disciplinary force of ἐκδίκησιν, harmonizing with OAV and exegetical note (cf. 2:6).

### 16. `2CO 8:4` (`OLV`) — Concision / redundancy
- **Before:** begging us with urgent appeal for the grace and partnership of sharing in this ministry to the saints.
- **After:** begging us with urgent appeal for the grace and partnership of this ministry to the saints.
- **SR-GNT Rationale:** Removes redundant “partnership of sharing” for single Greek noun κοινωνίαν.

### 17. `2CO 8:14` (`ODV`) — Antecedent / scope fix
- **Before:** Right now your surplus can cover what they lack, so that another day their surplus can cover what you lack—creating genuine balance among you.
- **After:** Right now your surplus can cover what they lack, so that another day their surplus can cover what you lack—creating fair balance between you and them.
- **SR-GNT Rationale:** Greek contrasts ὑμῶν (Corinth) and ἐκείνων (Jerusalem saints); “among you” wrongly confines the reciprocity inside Corinth.

### 18. `2CO 9:5` (`OLV`) — Lexical precision
- **Before:** So I thought it necessary to urge the brothers to go on ahead to you and arrange in advance the bountiful gift you had previously promised, so that it may be ready as a willing blessing and not as something extracted grudgingly.
- **After:** So I thought it necessary to urge the brothers to go on ahead to you and arrange in advance the bountiful gift you had previously promised, so that it may be ready as a willing blessing and not as a grasping exaction.
- **SR-GNT Rationale:** Greek πλεονεξίαν denotes greed/grasping exaction, distinct from giver reluctance (ἐκ λύπης, 9:7).

### 19. `2CO 9:6` (`OLV`) — Number & parallelism
- **Before:** Keep this in mind: the one who sows sparingly will reap sparingly as well, and the one who sows generously with blessing will reap with blessing as well.
- **After:** Keep this in mind: the one who sows sparingly will reap sparingly as well, and the one who sows with blessings will reap with blessings as well.
- **SR-GNT Rationale:** Matches plural ἐπʼ εὐλογίαις (bis) and removes asymmetric addition “generously” to preserve exact Pauline symmetry.

### 20. `2CO 10:13` (`OLV`) — Critical logic fix
- **Before:** We, however, will not boast past unmeasured bounds, but strictly by the measure of the territory God apportioned to us—a measure reaching all the way to you.
- **After:** We, however, will not boast beyond proper measure, but strictly by the measure of the territory God apportioned to us—a measure reaching all the way to you.
- **SR-GNT Rationale:** Eliminates double-negative error (“past unmeasured bounds”) rendering οὐκ εἰς τὰ ἄμετρα καυχησόμεθα.

### 21. `2CO 11:17` (`ODV`) — Doctrinal over-specification
- **Before:** This boastful talk I am about to give does not come as a command from the Lord; I am speaking like a fool in this bold display of bragging.
- **After:** This boastful talk I am about to give is not spoken in the Lord’s way; I am speaking like a fool in this bold display of bragging.
- **SR-GNT Rationale:** Greek οὐ κατὰ Κύριον λαλῶ means “not in accordance with the Lord’s pattern/way,” not specifically a technical “command” distinction.

### 22. `2CO 11:25` (`OLV`) — Naturalness / polish
- **Before:** three times I endured the rods; once I was stoned; three times I suffered shipwreck; a full night and day I have passed in the open deep;
- **After:** three times I endured the rods; once I was stoned; three times I suffered shipwreck; a full night and day I have spent in the open deep;
- **SR-GNT Rationale:** Replaces slightly archaic “passed” with natural “spent” while preserving perfect tense πεποίηκα.

### 23. `2CO 11:28` (`OLV`) — Naturalness / concision
- **Before:** And beyond all those outward trials, there presses upon me day by day the care weighing on me for all the churches.
- **After:** And beyond all those outward trials, there is the daily pressure upon me: my care for all the churches.
- **SR-GNT Rationale:** Eliminates awkward repetition (“presses upon me ... weighing on me”) and mirrors the crisp apposition ἡ ἐπίστασίς μοι ἡ καθʼ ἡμέραν, ἡ μέριμνα πασῶν τῶν ἐκκλησιῶν.

### 24. `2CO 12:2` (`OLV`) — Pronoun consistency
- **Before:** I know a man in Christ who fourteen years ago—whether inside his body or outside the body, I cannot tell; God knows—was snatched up to the third heaven.
- **After:** I know a man in Christ who fourteen years ago—whether inside the body or outside the body, I cannot tell; God knows—was snatched up to the third heaven.
- **SR-GNT Rationale:** Aligns with Greek (no possessive pronoun) and matches 12:3 OLV (“inside the body or apart from the body”).

### 25. `2CO 12:16` (`OLV`) — Direct-quote clarity
- **Before:** Be that as it may, you say, I did not burden you directly—yet, crafty fellow that I am, I caught you by trickery!
- **After:** Be that as it may, I did not burden you directly—yet, as you say, ‘crafty fellow that I am, I caught you by trickery!’
- **SR-GNT Rationale:** Unmistakably sets off the opponents’ sarcastic accusation with balanced curly single quotes so readers cannot misread Paul as admitting deceit.

### 26. `2CO 13:6` (`OLV`) — Lexical consistency
- **Before:** And I hope you will come to recognize that we ourselves have not failed the test.
- **After:** And I hope you will come to recognize that we ourselves are not unapproved.
- **SR-GNT Rationale:** Restores uniform rendering of ἀδόκιμοι across 13:5 (“unapproved”), 13:6 (“unapproved”), and 13:7 (“approved / unapproved”).

## Notable Stage-1 Flags Verified & Retained (No Edit Needed)

- `2CO 1:11 ODV` (`gracious deliverance`): contextually faithful to rescue in v. 10 (`ἐρρύσατο`).
- `2CO 1:24 ODV` (`already stand firm`): accurately conveys the established state of perfect `ἑστήκατε`.
- `2CO 3:6 ODV` (`written code`): acceptable idiomatic rendering of `γράμμα` in dynamic register.
- `2CO 8:15 ODV` (`of the wilderness manna`): helpful dynamic clarification of Exod 16:18 citation.
- `2CO 10:6 OLV` (`discipline every act of disobedience`): harmonizes directly with `exegetical_note` (“exercising apostolic discipline”).
- `2CO 13:5 OLV` (`assay your own selves!`): intentionally preserves the metallurgical testing metaphor highlighted in `exegetical_note` (`ἀδόκιμος` as counterfeit coin/ore).

## Clean-Room & Hard-Gate Summary

| Check | Result |
|---|---|
| `export_nt.audit_chapter` (2CO 01–13) | 0 errors, 0 warnings |
| Single `[...]` in `OLV`/`ODV` | 0 |
| `[[ ... ]]` outside `byzantine_only` `13:14` | 0 |
| Straight ASCII quotes (`'` / `"`) | 0 |
| Balanced curly quotes (`‘ ’` / `“ ”`) | 100% |
| ASCII papyrus sigla / stray markdown italics | 0 |
| Pass B Lock `2CO 5:21 ODV` | Preserved verbatim |
| Clean-room originality | Verified (`3:18 ODV` ESV/NRSV echo and `4:10 OLV` KJV echo removed) |
