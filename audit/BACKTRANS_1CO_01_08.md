# Wave A1: Two-Stage Blind Back-Translation Audit — 1 Corinthians 1–8 (`1CO 1–8`)

- **Scope:** `translations/nt/1CO/ch_01.json` – `ch_08.json` (8 chapters, 177 verses, `OLV` & `ODV` blind pass followed by SR-GNT verification).
- **Reference Authorities (Stage 2 only):** `data/nt/1CO/ch_01.json` – `ch_08.json` (SR-GNT CC BY 4.0 + Byzantine diff tracking), `CHARTER.md`, `data/nt/glossary_pauline.json`.
- **Total Surgical Edits Applied:** **38** across 8 chapters.
- **Hard-Gate Verification (`export_nt.audit_chapter` + quote/bracket/italics/sigla sweep):** **0 errors, 0 warnings, 0 hard-gate failures**.

## Summary by Chapter

| Chapter | Edits | Key Issues Resolved |
| :--- | :---: | :--- |
| 1 Cor 1 | 4 | Logical connector (`καθώς`), dropped ungrounded demonstrative `this`, tautology (`gladly pleased`), `proves` → `is` (`ἐστίν`). |
| 1 Cor 2 | 3 | SR-GNT causal `γάρ` vs Byzantine `δέ` (2:10), `οὐ δέχεται` vs `οὐ δύναται` (2:14), ESV/NRSV echo broken (2:16). |
| 1 Cor 3 | 5 | Tautology (3:10), ambiguous pronoun `it` (3:13), `ναός` locked to `sanctuary` (3:16), narrowing removed (3:17), NRSV echo broken (3:21). |
| 1 Cor 4 | 8 | Tautology (4:1), restored `γάρ` (4:4), `ἑκάστῳ` un-narrowed (4:5), NRSV/ESV echoes broken (4:6, 4:16), `φυσιόω` locked to `puffed up` (4:18–19), ungrounded `spiritual` dropped (4:19). |
| 1 Cor 5 | 4 | Aorist aspect `ποιήσας` restored (5:2), `σάρξ` glossary-locked to `sinful self` (5:5), ungrounded `in truth` removed (5:7), contrastive `δέ` restored (5:13). |
| 1 Cor 6 | 4 | Over-specification removed (6:7), initial `Καί` restored (6:11), cross-verse conflation with 10:23 fixed (6:12), ESV/NRSV echo broken (6:13). |
| 1 Cor 7 | 7 | ESV/NRSV/NASB/KJV echo broken (7:1 OLV), `καλόν` degree restored (7:1 ODV), `δέ` restored (7:2), `ἡγίασται` softening fixed (7:14), `ἐν εἰρήνῃ` restored (7:15), `ὡς...ὡς` syntax smoothed (7:17), repeated `καλόν` harmonized (7:26). |
| 1 Cor 8 | 3 | Clean-room ESV/NRSV echoes eliminated in 8:2 (`ἔγνω` aorist), 8:4 (`οὐδὲν εἴδωλον`), and 8:9 (`Βλέπετε δὲ μή πως ... πρόσκομμα`). |

## Hard-Gate Verification Checklist

- [x] `export_nt.audit_chapter` on all 8 chapters: **0 errors, 0 warnings**
- [x] Zero single `[...]` brackets inside `OLV` or `ODV`
- [x] Zero straight ASCII quotes (`'`, `"`) in `OAV`, `OLV`, or `ODV`
- [x] 100% balanced curly quotes (`‘ ’` / `“ ”`) across `OAV`, `OLV`, `ODV`
- [x] Zero ASCII papyrus sigla (e.g., `P46`) — Unicode `𝔓⁴⁶`, `𝔓¹⁵` preserved
- [x] Zero stray markdown italics (all `*` characters verified as MS corrector sigla: `ℵ*`, `C*`, `D*`)
- [x] Intra-epistle lexical locks confirmed: `ναός` → `sanctuary` (3:16, 3:17 ×2, 6:19); `φυσιόω` → `puffed up` (4:6, 4:18, 4:19, 5:2, 8:1); `σάρξ` → `sinful self` (5:5 ODV)

## Itemized Before / After Audit Log

| # | Ref | Tier | Category | Before | After | SR-GNT / Charter Rationale |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | 1 Cor 1:6 | `ODV` | `logical-connector` | In this way, the testimony about Christ took firm root among you, | This happened just as the testimony about Christ was firmly established among you, | SR-GNT καθὼς expresses correspondence/confirmation (‘just as’), not consecutive result (‘In this way’). |
| 2 | 1 Cor 1:18 | `OLV` | `added-demonstrative` | For this word about the cross is folly | For the word about the cross is folly | SR-GNT reads Ὁ λόγος γὰρ ὁ τοῦ σταυροῦ with no demonstrative οὗτος. |
| 3 | 1 Cor 1:21 | `OLV` | `tautology` | God was gladly pleased through the folly | God was well pleased through the folly | Removes redundant ‘gladly pleased’ for εὐδόκησεν. |
| 4 | 1 Cor 1:25 | `OLV` | `over-read` | Because God’s foolishness proves wiser than humanity’s wisdom, and God’s weakness proves stronger than humanity’s strength. | Because God’s foolishness is wiser than humanity’s wisdom, and God’s weakness is stronger than humanity’s strength. | SR-GNT reads simple copula ἐστίν (‘is wiser ... is stronger’), without ‘proves’. |
| 5 | 1 Cor 2:10 | `ODV` | `logical-connector / variant-drift` | Yet God has unveiled all of this to us through his Spirit! For the Spirit explores | For God has unveiled all of this to us through the Spirit! Indeed, the Spirit explores | SR-GNT reads causal Ἡμῖν γὰρ (Byzantine reads adversative δέ) and omits αὐτοῦ after τοῦ Πνεύματος. |
| 6 | 1 Cor 2:14 | `ODV` | `lexical / doctrinal-precision` | cannot welcome the truths that come from God’s Spirit; | does not welcome the truths that come from God’s Spirit; | SR-GNT distinguishes οὐ δέχεται (‘does not welcome’) from οὐ δύναται (‘cannot’) in the next clause. |
| 7 | 1 Cor 2:16 | `OLV` | `clean-room-echo` | ‘who has known the mind of the Lord so as to instruct him?’ | ‘who has known the mind of the Lord, who will instruct him?’ | Breaks verbatim ESV/NRSV echo while matching relative clause ὃς συμβιβάσει αὐτόν. |
| 8 | 1 Cor 3:10 | `ODV` | `tautology` | By the grace God graciously entrusted to me, | By the grace God entrusted to me, | Removes redundant ‘grace ... graciously’. |
| 9 | 1 Cor 3:13 | `OLV` | `ambiguous-pronoun` | since it arrives unveiled in fire; | since that Day is revealed in fire; | Resolves pronoun clash where ‘it’ shifted silently from ‘each builder’s work’ to ‘the Day’; aligns ἀποκαλύπτεται with ‘revealed’. |
| 10 | 1 Cor 3:16 | `OLV` | `lexical-lock` | you together are God’s temple, | you together are God’s sanctuary, | Aligns ναός consistently as ‘sanctuary’ across 3:16, 3:17 (2×), and 6:19. |
| 11 | 1 Cor 3:17 | `ODV` | `over-read / narrowing` | If anyone wrecks God’s temple through division, God will bring ruin | If anyone wrecks God’s temple, God will bring ruin | SR-GNT Εἴ τις τὸν ναὸν τοῦ Θεοῦ φθείρει does not restrict the cause to ‘through division’. |
| 12 | 1 Cor 3:21 | `OLV` | `clean-room-echo / precision` | let no one boast in human leaders; | let no one boast in human beings; | Matches ἐν ἀνθρώποις directly and removes NRSV phrasing ‘boast [about] human leaders’. |
| 13 | 1 Cor 4:1 | `ODV` | `tautology` | trusted stewards entrusted with God’s revealed mysteries. | stewards entrusted with God’s revealed mysteries. | Removes awkward repetition ‘trusted ... entrusted’. |
| 14 | 1 Cor 4:4 | `OLV` | `dropped-particle` | My conscience registers nothing against me, | For my conscience registers nothing against me, | Restores dropped causal conjunction γάρ (Οὐδὲν γὰρ ἐμαυτῷ σύνοιδα). |
| 15 | 1 Cor 4:5 | `ODV` | `doctrinal-shift / narrowing` | Then each faithful servant will receive genuine praise directly from God. | Then each person will receive fitting praise directly from God. | SR-GNT reads unrestricted ἑκάστῳ (‘to each one’), not ‘each faithful servant’. |
| 16 | 1 Cor 4:6 | `OLV` | `clean-room-echo / precision` | lest any of you be puffed up in favor of one leader against another. | so that none of you may be puffed up for one over against another. | Drops added ‘leader’ and breaks ESV/NRSV echo ‘in favor of one against another’. |
| 17 | 1 Cor 4:16 | `OLV` | `clean-room-echo / aspect` | Therefore I urge you: become imitators of me. | Therefore I urge you: live as imitators of me. | Breaks ESV/NASB echo while reflecting ongoing present imperative γίνεσθε. |
| 18 | 1 Cor 4:18 | `OLV` | `lexical-lock` | Now some have grown arrogant, | Now some have grown puffed up, | Aligns φυσιόω consistently as ‘puffed up’ across 4:6, 4:18, 4:19, 5:2, and 8:1. |
| 19 | 1 Cor 4:19 | `OLV` | `lexical-lock / aspect` | not the mere talk of these arrogant people, but their power. | not the mere talk of those who are puffed up, but their power. | Aligns φυσιόω as ‘puffed up’ and preserves perfect passive state of τῶν πεφυσιωμένων. |
| 20 | 1 Cor 4:19 | `ODV` | `added-modifier` | whether they possess any real spiritual power. | whether they possess any real power. | Removes ungrounded qualifier ‘spiritual’ (SR-GNT reads bare τὴν δύναμιν). |
| 21 | 1 Cor 5:2 | `ODV` | `verbal-aspect` | so that the man carrying out such a deed would be expelled from your community. | so that the man who committed this deed would be expelled from your community. | Restores aorist aspect of ὁ τὸ ἔργον τοῦτο ποιήσας and demonstrative ‘this’ (matches OLV and v. 3). |
| 22 | 1 Cor 5:5 | `ODV` | `glossary-lock / clean-room` | so that his sinful nature may be shattered | so that his sinful self may be shattered | Aligns σάρξ with glossary_pauline.json (‘sinful self’) and avoids NIV’s contested ‘sinful nature’. |
| 23 | 1 Cor 5:7 | `OLV` | `added-qualifier` | just as in truth you are unleavened. | just as you are unleavened. | Removes ungrounded ‘in truth’ (SR-GNT reads καθώς ἐστε ἄζυμοι). |
| 24 | 1 Cor 5:13 | `OLV` | `dropped-particle` | God will judge those outside. | As for those outside, God will judge them. | Restores contrastive topic-shift particle δέ (Τοὺς δὲ ἔξω ὁ Θεὸς κρινεῖ). |
| 25 | 1 Cor 6:7 | `ODV` | `over-specification` | Why not simply take the financial loss? | Why not simply accept being cheated? | ἀποστερεῖσθε denotes being defrauded/cheated generally, not solely financial loss. |
| 26 | 1 Cor 6:11 | `OLV` | `dropped-particle / clean-room` | That is what some of you once were. | And some of you used to be just like that. | Restores initial conjunction Καί (Καὶ ταῦτά τινες ἦτε) and keeps clean-room phrasing. |
| 27 | 1 Cor 6:12 | `ODV` | `cross-verse-conflation` | —yet not everything builds you up. | —yet not everything is actually helpful. | SR-GNT reads συμφέρει (‘is beneficial/helpful’), not οἰκοδομεῖ (‘builds up’, which belongs to 10:23). |
| 28 | 1 Cor 6:13 | `OLV` | `clean-room-echo` | The body, however, is not meant for sexual immorality, but for the Lord, and the Lord for the body. | Yet the body belongs not to sexual immorality, but to the Lord—and the Lord to the body. | Eliminates ESV/NRSV verbatim echo while keeping exact clause structure of Τὸ δὲ σῶμα οὐ τῇ πορνείᾳ, ἀλλὰ τῷ Κυρίῳ. |
| 29 | 1 Cor 7:1 | `OLV` | `clean-room-echo` | ‘It is good for a man not to touch a woman.’ | ‘It is a good thing for a man not to touch a woman.’ | Eliminates verbatim ESV/NRSV/NASB/KJV echo. |
| 30 | 1 Cor 7:1 | `ODV` | `degree-shift` | ‘It is best for a man to abstain from intimacy with a woman.’ | ‘It is good for a man to abstain from intimacy with a woman.’ | SR-GNT reads positive καλόν (‘good’), not superlative ‘best’. |
| 31 | 1 Cor 7:2 | `ODV` | `dropped-particle` | Because sexual temptation and immorality are so widespread, | Yet because sexual temptation and immorality are so widespread, | Restores adversative particle δέ (Διὰ δὲ τὰς πορνείας) answering the slogan of v. 1. |
| 32 | 1 Cor 7:14 | `ODV` | `doctrinal-softening` | is brought under God’s holy influence through his believing wife, and the unbelieving wife is brought under God’s holy influence through her believing husband. | is set apart as holy through his believing wife, and the unbelieving wife is set apart as holy through her believing husband. | Restores covenantal consecration sense of perfect passive ἡγίασται (matching the next sentence’s ‘set apart as holy’). |
| 33 | 1 Cor 7:15 | `OLV` | `clean-room-echo / preposition` | rather, God has called us to peace. | rather, God has called us in peace. | Matches SR-GNT preposition ἐν (ἐν δὲ εἰρήνῃ) and breaks ESV/NRSV/NIV/NASB ‘called us to peace’. |
| 34 | 1 Cor 7:17 | `OLV` | `syntax / phrasing` | Only let each person walk in the life the Lord has assigned to him, and to which God has called him. | Only let each person walk just as the Lord has assigned to him, and just as God has called him. | Fixes awkward mismatched ‘in the life ... and to which’ and restores parallel ὡς ... ὡς clauses. |
| 35 | 1 Cor 7:26 | `OLV` | `lexical-consistency` | I judge this to be good: it is well for a person to stay just as he is. | I judge this to be good: it is good for a person to stay just as he is. | Preserves intentional repetition of καλόν within the same sentence. |
| 36 | 1 Cor 8:2 | `OLV` | `clean-room-echo / aspect` | If anyone imagines that he has attained some knowledge, he does not yet know as he ought to know; | If anyone supposes he has attained some knowledge, he has not yet come to know in the way one must know; | Eliminates verbatim ESV echo and reflects aorist ἔγνω (‘has not yet come to know’). |
| 37 | 1 Cor 8:4 | `OLV` | `clean-room-echo` | ‘an idol has no real existence in the world,’ | ‘an idol is no real thing in the world,’ | Eliminates ESV/NRSV echo ‘an idol has no real existence’. |
| 38 | 1 Cor 8:9 | `OLV` | `clean-room-echo` | Yet take care that this right of yours does not somehow become a stumbling block to the weak. | Yet watch carefully lest this right of yours somehow become a stumbling stone to the weak. | Eliminates verbatim ESV echo while faithfully rendering Βλέπετε δὲ μή πως ... πρόσκομμα γένηται. |

## Stage-1 Flags Checked & Verified (No Edit Required)

- **1 Cor 1:22–24:** Verified `ἔθνεσιν` (v. 23, Gentiles) vs. `Ἕλληνες`/`Ἕλλησιν` (vv. 22, 24, Greeks) directly reflects SR-GNT (Byzantine assimilates v. 23 to `Ἕλλησιν`).
- **1 Cor 2:1:** Verified `τὸ μυστήριον τοῦ Θεοῦ` reflects SR-GNT (Byzantine reads `μαρτύριον`).
- **1 Cor 2:7 (ODV):** `his hidden plan now revealed` directly matches `glossary_pauline.json` dynamic rendering for `μυστήριον`.
- **1 Cor 3:1 vs. 3:3:** Verified deliberate morphological distinction between SR-GNT `σαρκίνοις` (`fleshy`, 3:1) and `σαρκικοί` (`fleshly`, 3:3).
- **1 Cor 6:2, 3, 15, 19:** Verified `Ἢ` (`Or`) matches SR-GNT in vv. 2, 9, 16, 19 and is absent in vv. 3, 15.
- **1 Cor 7:3, 5, 14 (OLV):** Verified SR-GNT readings `τὴν ὀφειλήν` (7:3), `τῇ προσευχῇ` without fasting (7:5), and `ἐν τῷ ἀδελφῷ` (7:14).
- **1 Cor 7:33–34:** Verified repeated `ἡ ἄγαμος` accurately mirrors SR-GNT text/versification split.
- **1 Cor 8:6 (OLV):** Deliberate creedal/poetic lineation retained per `CHARTER.md` Tier 2 Rule 3.
- **1 Cor 8:8 (OLV):** Verified SR-GNT clause order (`if we abstain ... nor if we eat ...`).
