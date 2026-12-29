# Wave A2: Two-Stage Blind Back-Translation Audit — Johannine Epistles & Jude

**Scope:** `1JN 1–5`, `2JN 1`, `3JN 1`, `JUD 1` (8 chapters)  
**Protocol:** Strict Two-Stage Blind Back-Translation (`Stage 1`: English-only blind read of `OLV` & `ODV`; `Stage 2`: SR-GNT Greek verification against `data/nt/{BOOK}/ch_*.json`, `CHARTER.md`, `data/nt/JHN/glossary.json`, and `data/nt/glossary_general.json`)  
**Total Applied Edits:** **42** (40 `OLV`/`ODV` tier edits + 2 `exegetical_note` quote synchronizations) across 7 chapter files (`2JN 1` required 0 edits)  

---

## Hard-Gate & Pass B Lock Verification

- **Pass B Lock — `1JN 2:2 OLV`:** Preserved verbatim (`the propitiation—the atoning sacrifice—for our sins`). Only the trailing third em-dash before `not for ours alone` was refined to a semicolon for readability.
- **Pass B Lock — `1JN 4:10 OLV`:** Preserved verbatim and untouched (`the propitiation—the atoning sacrifice—for our sins`).
- **Zero single `[...]` in `OLV`/`ODV`:** Verified across all 8 chapters.
- **Zero straight ASCII quotes (`'`, `"`):** Verified across all 8 chapters.
- **100% balanced curly quotes (`‘ ’` / `“ ”`):** Verified across all 8 chapters (noting standard multi-verse quotation opening in `JUD 1:14` and closing in `JUD 1:15`, and bracketed nested gloss `[‘Greetings’]` inside `2JN 1:10–11` `OAV`).
- **Zero ASCII papyrus sigla or stray markdown italics:** Verified across all 8 chapters (`*` occurrences inside `1JN 1:4`, `5:18`, `5:20`, and `JUD 1:22` exegetical notes are original-hand manuscript sigla `A*`, `B*`, `C*`).
- **Clean-room check:** Eliminated verbatim echoes of ESV (`makes/make a practice of sinning`, `in word or talk ... in deed and in truth`, `We love because he first loved us`), NIV (`keeps on sinning`, `set our hearts at rest in his presence`), and KJV archaisms (`what manner of love`, `giving all diligence`).
- **`export_nt.audit_chapter` (post-edit):**
  - `1JN 1`: **0 errors, 0 warnings**
  - `1JN 2`: **0 errors, 0 warnings**
  - `1JN 3`: **0 errors, 0 warnings**
  - `1JN 4`: **0 errors, 0 warnings**
  - `1JN 5`: **0 errors, 0 warnings**
  - `2JN 1`: **0 errors, 0 warnings**
  - `3JN 1`: **0 errors, 0 warnings**
  - `JUD 1`: **0 errors, 0 warnings**

---

## Summary by Chapter & Category

| Chapter | Edits | Status |
|---------|------:|--------|
| `1JN 1` | 3 | 0 errors, 0 warnings |
| `1JN 2` | 9 | 0 errors, 0 warnings |
| `1JN 3` | 12 | 0 errors, 0 warnings |
| `1JN 4` | 6 | 0 errors, 0 warnings |
| `1JN 5` | 6 | 0 errors, 0 warnings |
| `2JN 1` | 0 | 0 errors, 0 warnings (no edits needed) |
| `3JN 1` | 2 | 0 errors, 0 warnings |
| `JUD 1` | 4 | 0 errors, 0 warnings |

| Category | Count |
|----------|------:|
| Natural phrasing | 5 |
| Over-read removal | 4 |
| Pronoun disambiguation | 4 |
| Lexical fidelity | 2 |
| Theological precision | 2 |
| Clean-room / archaism | 2 |
| Clean-room | 2 |
| Note synchronization | 2 |
| Doctrinal over-read removal | 2 |
| Doctrinal precision | 1 |
| Verbal aspect / over-read | 1 |
| Punctuation / readability | 1 |
| Pronoun disambiguation / consistency | 1 |
| Pronoun consistency | 1 |
| Syntax / Greek distinction | 1 |
| Clean-room / fidelity | 1 |
| Clean-room / lexical precision | 1 |
| Logical connector drift | 1 |
| Syntax / completeness | 1 |
| Clean-room / lexical fidelity | 1 |
| Doctrinal / semantic accuracy | 1 |
| Clean-room / emphatic pronoun | 1 |
| Natural phrasing / fidelity | 1 |
| Clean-room / consistency | 1 |
| Syntax / readability | 1 |
| Doctrinal / SR-GNT continuity | 1 |

---

## Key Doctrinal & Text-Critical Checks Confirmed Clean (No Change Required)

- **`1JN 1:4` vs. `2JN 1:12` joy pronoun:** `1JN 1:4` faithfully follows SR-GNT `ἡμῶν` (“our joy”); `2JN 1:12` faithfully follows SR-GNT `ὑμῶν` (“your joy”).
- **`1JN 1:7`:** Present-tense `καθαρίζει` (“cleanses” / “continually cleanses”) accurately reflects ongoing cleansing.
- **`1JN 2:19`:** Semitic-Greek negation `οὐκ ... πάντες` (“none of them”) is properly retained and documented.
- **`1JN 2:20`:** SR-GNT masculine `πάντες` (“all of you know”) is faithfully distinguished from Byzantine `πάντα` (“know all things”).
- **`1JN 3:8`:** Present `ἁμαρτάνει` (“has been sinning”) and aorist `λύσῃ` (“undo”) are crisp and accurate.
- **`1JN 5:2`:** SR-GNT reads `τηρῶμεν` (“keep”), properly matching `OLV`/`ODV` (vs. Alexandrian `ποιῶμεν` “do”).
- **`1JN 5:6–8`:** Cleanly distinguishes `διά` (“through”) vs. `ἐν` (“with”), omits the spurious Comma Johanneum (thoroughly documented in the `5:7` note), and renders `εἰς τὸ ἕν εἰσιν` faithfully.
- **`1JN 5:18`:** Faithfully follows SR-GNT `ὁ γεννηθεὶς ἐκ τοῦ θεοῦ τηρεῖ αὐτόν` (“the One who was born of God protects them”) vs. Byzantine reflexive `ἑαυτόν`.
- **`1JN 5:20`:** Preserves the grammatical openness of `Οὗτος` (“This One is the true God and eternal life”).
- **`2JN 1:7`:** Accurately preserves present participle `ἐρχόμενον` (“coming in the flesh”) vs. `1JN 4:2` perfect `ἐληλυθότα` (“has come in the flesh”).
- **`2JN 1:8`:** Consistently keeps SR-GNT 2nd-person plural verbs (“you … you … you”) vs. Byzantine 1st-person plural.
- **`JUD 1:5`:** Faithfully follows SR-GNT `Ἰησοῦς` (“Jesus”), now matched seamlessly by `JUD 1:6 ODV` (`he` instead of `God`).
- **`JUD 1:15`:** Preserves the fourfold `ἀσεβ-` wordplay across `OAV`/`OLV`.
- **`JUD 1:16` vs. `1:18`:** Correctly distinguishes `αὐτῶν` (“their desires,” v. 16) from `ἑαυτῶν` (“their own ungodly desires,” v. 18).
- **`JUD 1:22–23`:** Faithfully follows SR-GNT’s three-group structure with rare imperative `ἐλεᾶτε`.

---

## Itemized Before / After Edit Log

### `1JN 1`

**1. `1JN 1:8` (`ODV`) — Doctrinal precision**
- **Before:** If we claim that we are free from sin, we are only fooling ourselves, and the truth has no place in us.
- **After:** If we claim that we are have no sin in us, we are only fooling ourselves, and the truth has no place in us.
- **Rationale:** Avoids sinless-perfection or freed-from-dominion ambiguity; reflects ἁμαρτίαν οὐκ ἔχομεν.

**2. `1JN 1:9` (`ODV`) — Lexical fidelity**
- **Before:** If we openly confess our sins, God is faithful and just—he will forgive our sins and wash us clean from every wrong we have done.
- **After:** If we openly confess our sins, God is faithful and just—he will forgive our sins and wash us clean from all wrongdoing.
- **Rationale:** Avoids narrowing πάσης ἀδικίας to completed past actions alone.

**3. `1JN 1:10` (`ODV`) — Verbal aspect / over-read**
- **Before:** If we claim that we have never sinned, we call God a liar, and his word does not live in us.
- **After:** If we claim that we have not sinned, we call God a liar, and his word does not live in us.
- **Rationale:** Perfect active οὐχ ἡμαρτήκαμεν asserts “have not sinned,” not necessarily lifelong “never.”

### `1JN 2`

**4. `1JN 2:1` (`ODV`) — Lexical fidelity**
- **Before:** My dear children, I am writing all of this to you so that you will not sin. Yet if anyone does stumble into sin, we have an Advocate and Helper standing before the Father on our behalf: Jesus Christ, the Righteous One.
- **After:** My dear children, I am writing all of this to you so that you will not sin. Yet if anyone does sin, we have an Advocate and Helper standing before the Father on our behalf: Jesus Christ, the Righteous One.
- **Rationale:** Removes euphemistic softening of aorist subjunctive ἐάν τις ἁμάρτῃ.

**5. `1JN 2:2` (`OLV`) — Punctuation / readability**
- **Before:** and he himself is the propitiation—the atoning sacrifice—for our sins—not for ours alone, but also for the sins of the entire world.
- **After:** and he himself is the propitiation—the atoning sacrifice—for our sins; not for ours alone, but also for the sins of the entire world.
- **Rationale:** Replaces third consecutive em-dash with semicolon while preserving Pass B lock “the propitiation—the atoning sacrifice—for our sins” verbatim.

**6. `1JN 2:2` (`ODV`) — Theological precision**
- **Before:** He himself is the atoning sacrifice that deals with our sins—and not for our sins alone, but for the sins of the entire world.
- **After:** He himself is the atoning sacrifice for our sins—and not for our sins alone, but for the sins of the entire world.
- **Rationale:** Removes flat/vague gloss “deals with”; crisply renders ἱλασμός ... περὶ τῶν ἁμαρτιῶν ἡμῶν.

**7. `1JN 2:6` (`OLV`) — Pronoun disambiguation / consistency**
- **Before:** whoever claims to remain in him must himself walk just as he walked.
- **After:** whoever claims to remain in him must walk just as Jesus walked.
- **Rationale:** Eliminates ambiguous “he” after “him”/“himself” and aligns gender-inclusive register with 2:4–5, 9–11 (ἐκεῖνος = Jesus).

**8. `1JN 2:9` (`OLV`) — Pronoun consistency**
- **Before:** The one who claims to be in the light while hating his brother or sister is still in the darkness even now.
- **After:** The one who claims to be in the light while hating a brother or sister is still in the darkness even now.
- **Rationale:** Matches gender-inclusive phrasing of 2:10–11 (“a brother or sister”).

**9. `1JN 2:12` (`ODV`) — Over-read removal**
- **Before:** I am writing to you, dear children, because your sins have been forgiven through the power of his name.
- **After:** I am writing to you, dear children, because your sins have been forgiven because of his name.
- **Rationale:** Removes un-Greek “the power of” from διὰ τὸ ὄνομα αὐτοῦ.

**10. `1JN 2:16` (`ODV`) — Natural phrasing**
- **Before:** For everything that drives this world—the cravings of mortal appetite, the greed of the eyes, and arrogant boasting over wealth and status—does not come from the Father, but originates in the world itself.
- **After:** For everything that drives this world—the cravings of the body, the greed of the eyes, and arrogant boasting over wealth and status—does not come from the Father, but originates in the world itself.
- **Rationale:** Replaces stiff/unidiomatic “mortal appetite” for ἡ ἐπιθυμία τῆς σαρκός.

**11. `1JN 2:27` (`OLV`) — Syntax / Greek distinction**
- **Before:** And as for you, the anointing you received from him remains in you, and you have no need for anyone to teach you. Instead, just as his anointing teaches you about everything—and it is true and no lie—just as it taught you, remain in him.
- **After:** And as for you, the anointing you received from him remains in you, and you have no need for anyone to teach you. Instead, as his anointing teaches you about everything—and it is true and no lie—even just as it taught you, remain in him.
- **Rationale:** Eliminates repetitive double “just as ... just as” and mirrors Greek ὡς vs. καθώς.

**12. `1JN 2:27` (`ODV`) — Over-read removal**
- **Before:** Yet as for you, the anointing you received from him remains within you, so you do not need anyone to instruct you with some new secret. His own anointing teaches you about everything you need, and its teaching is completely true, with no falsehood in it—so stay faithful to what it taught you, and remain in him.
- **After:** Yet as for you, the anointing you received from him remains within you, so you do not need anyone else to teach you. His own anointing teaches you about everything you need, and its teaching is completely true, with no falsehood in it—so stay faithful to what it taught you, and remain in him.
- **Rationale:** Removes un-Greek specificity “with some new secret” from ἵνα τις διδάσκῃ ὑμᾶς.

### `1JN 3`

**13. `1JN 3:1` (`OLV`) — Clean-room / archaism**
- **Before:** See what manner of love the Father has granted us, that we should be called children of God—and indeed we are! For this reason the world does not recognize us, because it did not know him.
- **After:** Look at what extraordinary love the Father has granted us, that we should be called children of God—and indeed we are! For this reason the world does not recognize us, because it did not know him.
- **Rationale:** Replaces KJV archaism “what manner of love” with dignified rendering of ποταπὴν ἀγάπην.

**14. `1JN 3:6` (`OLV`) — Clean-room / fidelity**
- **Before:** No one who remains in him keeps on sinning; no one who goes on sinning has truly seen him or come to know him.
- **After:** No one who remains in him persists in sin; no one who persists in sin has seen him or come to know him.
- **Rationale:** Eliminates NIV verbatim echo “keeps on sinning,” keeps parallel phrasing for ἁμαρτάνει / ἁμαρτάνων, and drops un-Greek “truly” before seen.

**15. `1JN 3:6` (`ODV`) — Clean-room**
- **Before:** Whoever remains in union with him does not make a practice of sinning; anyone who persists in sinning has never truly seen him or known him.
- **After:** Whoever remains in union with him does not keep living in sin; anyone who persists in sinning has never truly seen him or known him.
- **Rationale:** Eliminates ESV verbatim echo “make a practice of sinning” while retaining characterizing present aspect.

**16. `1JN 3:6` (`Note`) — Note synchronization**
- **Before:** Alongside v. 9 and 5:18, this stark antithesis must be read together with 1:8–2:2 (where believers confess sin and have an Advocate when they stumble). Here the present-tense active participles and verb (ὁ μένων, οὐχ ἁμαρτάνει, ὁ ἁμαρτάνων) contrast two incompatible spheres of ongoing life and allegiance—abiding in the sinless Christ versus persisting in the rebellious lawlessness of vv. 4, 8. OAV preserves the raw Greek verbal simplicity (‘does not sin’), while OLV and ODV unpack the characterizing/habitual aspect (‘keeps on sinning / makes a practice of sinning’).
- **After:** Alongside v. 9 and 5:18, this stark antithesis must be read together with 1:8–2:2 (where believers confess sin and have an Advocate when they stumble). Here the present-tense active participles and verb (ὁ μένων, οὐχ ἁμαρτάνει, ὁ ἁμαρτάνων) contrast two incompatible spheres of ongoing life and allegiance—abiding in the sinless Christ versus persisting in the rebellious lawlessness of vv. 4, 8. OAV preserves the raw Greek verbal simplicity (‘does not sin’), while OLV and ODV unpack the characterizing/habitual aspect (‘persists in sin / keep living in sin’).
- **Rationale:** Updates exegetical note quotation to match revised OLV/ODV.

**17. `1JN 3:9` (`OLV`) — Clean-room / lexical precision**
- **Before:** No one who has been born of God makes a practice of sinning, because God’s seed remains within them; they cannot go on sinning, because they have been born of God.
- **After:** No one who has been born of God continues practicing sin, because God’s seed remains within them; they cannot persist in sin, because they have been born of God.
- **Rationale:** Eliminates ESV verbatim echo “makes a practice of sinning,” preserves ποιέω ἁμαρτίαν (“practicing sin”) vs. ἁμαρτάνω (“persist in sin”) in 3:6 and 5:18.

**18. `1JN 3:9` (`Note`) — Note synchronization**
- **Before:** Framed by a double perfect passive inclusio (ὁ γεγεννημένος ἐκ τοῦ Θεοῦ ... ἐκ τοῦ Θεοῦ γεγέννηται, highlighting an abiding new birth from above, cf. John 3:3–8). Noun σπέρμα αὐτοῦ (‘his seed’) denotes God’s implanted life-principle—the indwelling Word and Spirit (cf. 2:14, 27; 3:24; 1 Pet 1:23)—which makes settled alliance with sin fundamentally alien to the believer’s new nature. As in v. 6, OAV renders Greek present aspect literally (‘does not do sin ... is not able to sin’), while OLV/ODV bring out the characterizing present force (‘makes a practice of sinning / cannot go on sinning’).
- **After:** Framed by a double perfect passive inclusio (ὁ γεγεννημένος ἐκ τοῦ Θεοῦ ... ἐκ τοῦ Θεοῦ γεγέννηται, highlighting an abiding new birth from above, cf. John 3:3–8). Noun σπέρμα αὐτοῦ (‘his seed’) denotes God’s implanted life-principle—the indwelling Word and Spirit (cf. 2:14, 27; 3:24; 1 Pet 1:23)—which makes settled alliance with sin fundamentally alien to the believer’s new nature. As in v. 6, OAV renders Greek present aspect literally (‘does not do sin ... is not able to sin’), while OLV/ODV bring out the characterizing present force (‘continues practicing sin / cannot persist in sin’).
- **Rationale:** Updates exegetical note quotation to match revised OLV/ODV.

**19. `1JN 3:13` (`ODV`) — Logical connector drift**
- **Before:** So do not be surprised, brothers and sisters, if the world hates you.
- **After:** Do not be surprised, brothers and sisters, if the world hates you.
- **Rationale:** Removes un-Greek transitional “So”; SR-GNT opens asyndetically with Μὴ θαυμάζετε.

**20. `1JN 3:15` (`OLV`) — Syntax / completeness**
- **Before:** Everyone who hates a brother or sister is a murderer, and you know that no murderer has eternal life remaining within.
- **After:** Everyone who hates a brother or sister is a murderer, and you know that no murderer has eternal life remaining within them.
- **Rationale:** Completes abrupt ending to render Greek ἐν ἑαυτῷ, matching 3:9 “within them.”

**21. `1JN 3:16` (`OLV`) — Pronoun disambiguation**
- **Before:** By this we have come to know what love is: that he laid down his life for us; and we also ought to lay down our lives for our brothers and sisters.
- **After:** By this we have come to know what love is: that Christ laid down his life for us; and we also ought to lay down our lives for our brothers and sisters.
- **Rationale:** Resolves dangling “he” (immediately after “murderer” in v. 15) identifying distal demonstrative ἐκεῖνος as Christ.

**22. `1JN 3:17` (`OLV`) — Natural phrasing**
- **Before:** Now if anyone possesses the world’s goods and sees a brother or sister in need, yet closes off their heart of compassion from them, how does the love of God remain in such a person?
- **After:** Now if anyone possesses the world’s goods and sees a brother or sister in need, yet shuts their heart of compassion against them, how does the love of God remain in such a person?
- **Rationale:** Smooths awkward “closes off ... from them” to natural idiomatic English for κλείσῃ τὰ σπλάγχνα αὐτοῦ ἀπ’ αὐτοῦ.

**23. `1JN 3:18` (`OLV`) — Clean-room / lexical fidelity**
- **Before:** Little children, let us not love merely in word or speech, but in deed and in truth.
- **After:** Little children, let us not love with mere words or with the tongue, but in action and in truth.
- **Rationale:** Breaks ESV/KJV echo (“in word or talk ... in deed and in truth”) and restores concrete τῇ γλώσσῃ (“the tongue”).

**24. `1JN 3:19` (`OLV`) — Clean-room**
- **Before:** By this we shall know that we belong to the truth, and we shall set our hearts at rest in his presence
- **After:** By this we shall know that we belong to the truth, and we shall quiet our hearts in his presence
- **Rationale:** Breaks verbatim NIV echo (“set our hearts at rest in his presence”) while remaining faithful to πείσομεν τὰς καρδίας ἡμῶν ἔμπροσθεν αὐτοῦ.

### `1JN 4`

**25. `1JN 4:3` (`OLV`) — Natural phrasing**
- **Before:** and every spirit that does not confess Jesus is not from God. And this is the spirit of the antichrist, of which you have heard that it is coming, and even now it is already in the world.
- **After:** and every spirit that does not confess Jesus is not from God. And this is the spirit of the antichrist, which you have heard is coming, and even now it is already in the world.
- **Rationale:** Smooths wooden calque of ὃ ἀκηκόατε ὅτι ἔρχεται.

**26. `1JN 4:10` (`ODV`) — Theological precision**
- **Before:** This is what real love is: not that we first loved God, but that he loved us and sent his Son to be the atoning sacrifice that deals with our sins.
- **After:** This is what real love is: not that we first loved God, but that he loved us and sent his Son to be the atoning sacrifice for our sins.
- **Rationale:** Matches 2:2 ODV; removes flat/vague gloss “deals with” while preserving Pass B lock on 4:10 OLV untouched.

**27. `1JN 4:17` (`OLV`) — Pronoun disambiguation**
- **Before:** By this love has been brought to completion among us, so that we may have bold confidence on the day of judgment: because just as he is, so also are we in this world.
- **After:** By this love has been brought to completion among us, so that we may have bold confidence on the day of judgment: because just as Christ is, so also are we in this world.
- **Rationale:** Resolves ambiguous “he” after repeated “God” in v. 16 (distal demonstrative ἐκεῖνος = Christ).

**28. `1JN 4:17` (`ODV`) — Over-read removal**
- **Before:** In this way love reaches its full maturity among us, giving us bold confidence to stand on the day of judgment—because right here in this world, we already share Christ’s own standing and character.
- **After:** In this way love reaches its full maturity among us, giving us bold confidence to stand on the day of judgment—because right here in this world, we are just as Christ is.
- **Rationale:** Tightens interpretive addition “standing and character” back to crisp Greek καθὼς ἐκεῖνός ἐστιν, καὶ ἡμεῖς ἐσμεν.

**29. `1JN 4:18` (`OLV`) — Doctrinal / semantic accuracy**
- **Before:** There is no fear in love; rather, mature love drives out fear, because fear brings punishment with it, and whoever lives in fear has not been brought to completion in love.
- **After:** There is no fear in love; rather, mature love drives out fear, because fear entails punishment, and whoever lives in fear has not been brought to completion in love.
- **Rationale:** Prevents misreading κόλασιν ἔχει as “feeling afraid causes God to punish you.”

**30. `1JN 4:19` (`OLV`) — Clean-room / emphatic pronoun**
- **Before:** We love because he first loved us.
- **After:** We love because he himself loved us first.
- **Rationale:** Breaks verbatim ESV/NIV/NRSV echo while restoring emphatic Greek αὐτός (“he himself”).

### `1JN 5`

**31. `1JN 5:1` (`OLV`) — Natural phrasing / fidelity**
- **Before:** Everyone who believes that Jesus is the Christ has been born of God, and everyone who loves the Father who gave birth loves also the child who has been born of him.
- **After:** Everyone who believes that Jesus is the Christ has been born of God, and everyone who loves the One who gave birth also loves the child who has been born of him.
- **Rationale:** Removes mixed metaphor and un-Greek supplied “Father” for τὸν γεννήσαντα, and normalizes “loves also” → “also loves.”

**32. `1JN 5:9` (`ODV`) — Over-read removal**
- **Before:** If we accept sworn human testimony in everyday life, God’s own testimony carries far greater weight—and this is God’s testimony: he has solemnly testified concerning his Son.
- **After:** If we accept human testimony, God’s own testimony carries far greater weight—and this is God’s testimony: he has solemnly testified concerning his Son.
- **Rationale:** Removes un-Greek additions “sworn” and “in everyday life” from τὴν μαρτυρίαν τῶν ἀνθρώπων.

**33. `1JN 5:16` (`OLV`) — Pronoun disambiguation**
- **Before:** If anyone sees a brother or sister committing a sin that does not lead to death, let that person ask, and God will give them life—to those whose sin does not lead to death. There is sin that leads to death; I am not saying that one should pray about that.
- **After:** If anyone sees a brother or sister committing a sin that does not lead to death, let that person ask, and God will grant life to that brother or sister—to those whose sin does not lead to death. There is sin that leads to death; I am not saying that one should pray about that.
- **Rationale:** Eliminates ambiguous “them” right after “that person” (the intercessor).

**34. `1JN 5:16` (`ODV`) — Doctrinal over-read removal**
- **Before:** If you see a fellow believer falling into a sin that does not lead to spiritual death, pray for them, and God will grant them renewed life—this applies to those whose sin does not lead to death. There is a sin that leads to death; I am not telling you to intercede about that.
- **After:** If you see a fellow believer falling into a sin that does not lead to death, pray for them, and God will grant them life—this applies to those whose sin does not lead to death. There is a sin that leads to death; I am not telling you to intercede about that.
- **Rationale:** Removes interpretive qualifiers “spiritual” and “renewed” not present in Greek θάνατον / ζωήν.

**35. `1JN 5:17` (`ODV`) — Doctrinal over-read removal**
- **Before:** Every act of wrongdoing is indeed sin, yet not every sin leads to spiritual death.
- **After:** Every act of wrongdoing is indeed sin, yet not every sin leads to death.
- **Rationale:** Matches 5:16 ODV; avoids locking contested θάνατος exclusively to “spiritual death.”

**36. `1JN 5:18` (`OLV`) — Clean-room / consistency**
- **Before:** We know that no one who has been born of God makes a practice of sinning; rather, the One who was born of God protects them, and the evil one does not lay hold of them.
- **After:** We know that no one who has been born of God persists in sin; rather, the One who was born of God protects them, and the evil one does not lay hold of them.
- **Rationale:** Eliminates ESV verbatim echo “makes a practice of sinning,” aligning ἁμαρτάνει with 3:6 OLV.

### `3JN 1`

**37. `3JN 1:10` (`ODV`) — Pronoun disambiguation**
- **Before:** Because of this, if I come I will confront him openly about everything he is doing—slandering us with vicious, empty talk. And as if that were not enough, he refuses to welcome the traveling brothers himself, blocks anyone else who wants to welcome them, and even throws them out of the church!
- **After:** Because of this, if I come I will confront him openly about everything he is doing—slandering us with vicious, empty talk. And as if that were not enough, he refuses to welcome the traveling brothers himself, blocks anyone else who wants to welcome them, and even throws those who try out of the church!
- **Rationale:** Clarifies that Diotrephes expels willing hosts (τοὺς βουλομένους), not the traveling brothers.

**38. `3JN 1:13` (`OLV`) — Natural phrasing**
- **Before:** I had much to write to you, yet I do not wish to write it to you with ink and pen;
- **After:** I had much to write to you, yet I do not wish to write it with ink and pen;
- **Rationale:** Eliminates clunky repeated “to you ... to you” while keeping locked verb “write” (γράφω).

### `JUD 1`

**39. `JUD 1:3` (`OLV`) — Clean-room / archaism**
- **Before:** Beloved, while I was giving all diligence to write to you regarding our shared salvation, I felt compelled to write instead, urging you to contend earnestly for the faith handed down once for all to the saints.
- **After:** Beloved, while I was making every effort to write to you regarding our shared salvation, I found it necessary to write instead, urging you to contend earnestly for the faith handed down once for all to the saints.
- **Rationale:** Replaces KJV archaism “giving all diligence” with natural prose for πᾶσαν σπουδὴν ποιούμενος and ἀνάγκην ἔσχον.

**40. `JUD 1:4` (`OLV`) — Syntax / readability**
- **Before:** For certain ungodly people slipped in stealthily, who long ago were marked down for this judgment—perverting the grace of our God into licentiousness and denying our only Master and Lord, Jesus Christ.
- **After:** For certain ungodly people—long ago marked down for this judgment—slipped in stealthily, perverting the grace of our God into licentiousness and denying our only Master and Lord, Jesus Christ.
- **Rationale:** Fixes awkward split relative clause while preserving aorist παρεισέδυσαν (“slipped in”).

**41. `JUD 1:6` (`ODV`) — Doctrinal / SR-GNT continuity**
- **Before:** And remember the angels who did not keep their appointed domain and abandoned their proper home: God has kept them bound in everlasting chains beneath thick gloom, awaiting judgment on the great day.
- **After:** And remember the angels who did not keep their appointed domain and abandoned their proper home: he has kept them bound in everlasting chains beneath thick gloom, awaiting judgment on the great day.
- **Rationale:** Restores pronoun continuity with SR-GNT subject Ἰησοῦς (“Jesus”) from v. 5, matching OLV.

**42. `JUD 1:23` (`OLV`) — Natural phrasing**
- **Before:** others save by tearing them from the fire; and to still others show mercy in fear, hating even the tunic stained by the flesh.
- **After:** save others by tearing them from the fire; and to still others show mercy in fear, hating even the tunic stained by the flesh.
- **Rationale:** Normalizes awkward inverted word order “others save” for natural English cadence.
