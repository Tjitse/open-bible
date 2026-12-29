# Wave A1: Two-Stage Blind Back-Translation Audit — Remaining Pauline Chapters

**Scope:** `GAL 1, 4–6`, `EPH 3–6`, `PHP 1, 3–4`, `COL 3–4` (13 chapters)  
**Protocol:**
1. **Stage 1 (Blind):** Read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 13 chapters with zero access to `data/nt/`, `analytical` (`OAV`), or `exegetical_note`. Flagged ambiguous/shifted pronouns, doctrinal over-reads, aspect/mood drift, dropped Greek particles, grammar/punctuation/diction issues, and echoes of copyrighted modern Bibles (ESV/NIV/NRSV/NASB/KJV).
2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek tokens/morphology, Byzantine divergences, `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing `exegetical_note`s. Applied **only genuine, high-value surgical fixes** directly to `translations/nt/{BOOK}/ch_*.json`.

---

## Executive Summary

| Metric | Result |
|---|---|
| Chapters audited | 13 (`GAL 1, 4–6`; `EPH 3–6`; `PHP 1, 3–4`; `COL 3–4`) |
| Surgical edits applied | **86** (82 `OLV`, 4 `ODV`) |
| Chapters edited | 12 (`GAL 6` passed blind & SR-GNT audit with 0 edits needed) |
| Pass B lock (`GAL 5:14` Lev 19:18) | **Intact (untouched)** |
| `export_nt.audit_chapter` | **0 errors, 0 warnings** across all 13 chapters |
| Hard gates (single `[...]`, ASCII quotes, balanced curly quotes, stray markdown/sigla) | **0 violations** |

---

## Surgical Fixes Applied (Itemized Before/After)

### Galatians 1 (`GAL 1`)
- **1:1 (`ODV`) — Over-specification:** Greek plural ἀπʼ ἀνθρώπων means ‘from humans/human authorities,’ not specifically a council.
  - Before: `commissioned neither by a human council nor through any human intermediary,`
  - After: `commissioned neither by human authorities nor through any human intermediary,`
### Galatians 4 (`GAL 4`)
- **4:31 (`OLV`) — Conjunction / Syntax:** Greek ἀλλὰ τῆς ἐλευθέρας reads naturally with ‘but’ rather than clipped ‘rather of.’
  - Before: `we are not children of a slave woman, rather of the free woman.`
  - After: `we are not children of a slave woman, but of the free woman.`
### Galatians 5 (`GAL 5`)
- **5:1 (`OLV`) — Clean-room / Idiom:** Avoids ESV echo (‘stand firm therefore’) and mixed metaphor (‘entangled in a yoke’); preserves aorist ἠλευθέρωσεν and ἐνέχεσθε.
  - Before: `For freedom Christ freed us; stand firm, therefore, and do not again become entangled in a yoke of slavery.`
  - After: `For freedom Christ freed us—therefore stand firm, and do not be held fast again under a yoke of slavery.`
- **5:4 (`OLV`) — Verbal aspect:** Both Κατηργήθητε and ἐξεπέσατε are aorist (eventive), not English present perfect; ‘fell away’ also matches OAV rather than mild ‘slipped away.’
  - Before: `You have been cast loose from Christ, all of you who seek to be justified by the law; you have slipped away from grace.`
  - After: `You were cut off from Christ, all of you who seek to be justified by the law; you fell away from grace.`
- **5:7 (`ODV`) — Grammar / US idiom:** Adds missing preposition ‘from’ consistent with US English style across the corpus.
  - Before: `to stop you obeying the truth?`
  - After: `to stop you from obeying the truth?`
- **5:10 (`ODV`) — Over-read:** Greek ὅστις ἐὰν ᾖ means simply ‘whoever he may be’; ‘claim to be’ turns a possibility noted in commentary into text.
  - Before: `no matter how important they claim to be.`
  - After: `no matter who they may be.`
- **5:11 (`OLV`) — Clean-room / Lexical:** Eliminates exact ESV echo (‘the offense of the cross has been removed’); aligns with OAV ‘stumbling-block … abolished’ (σκάνδαλον, κατήργηται).
  - Before: `In that case, the offense of the cross has been removed!`
  - After: `In that case, the stumbling block of the cross has been abolished!`
- **5:24 (`OLV`) — Verbal aspect / Clean-room:** Greek ἐσταύρωσαν is aorist (decisive past act), not present perfect; eliminates ESV echo.
  - Before: `And those who belong to Christ Jesus have crucified the flesh together with its passions and cravings.`
  - After: `And those belonging to Christ Jesus crucified the flesh along with its passions and cravings.`
- **5:25 (`OLV`) — Dropped particle:** Restores dropped Greek particle καί (‘also’) in Πνεύματι καὶ στοιχῶμεν and avoids exact modern-Bible echo.
  - Before: `If we live by the Spirit, let us align with the Spirit.`
  - After: `If we live by the Spirit, let us also walk in step with the Spirit.`
### Ephesians 3 (`EPH 3`)
- **3:19 (`OLV`) — Archaic diction:** Replaces archaic ‘unto’ with natural literary ‘to’ in εἰς πᾶν τὸ πλήρωμα.
  - Before: `unto the entire fullness of God.`
  - After: `to the entire fullness of God.`
### Ephesians 4 (`EPH 4`)
- **4:4 (`OLV`) — Dropped particle / Preposition:** Restores dropped Greek particle καί (‘also’) and ἐν in καθὼς καὶ ἐκλήθητε ἐν μιᾷ ἐλπίδι.
  - Before: `just as you were called to the one hope of your calling—`
  - After: `just as you also were called in the one hope of your calling—`
- **4:7 (`OLV`) — Verbal aspect:** Greek ἐδόθη is aorist passive (‘was given’), matching OAV, rather than English present perfect.
  - Before: `grace has been given according to`
  - After: `grace was given according to`
- **4:8 (`OLV`) — Clean-room / Cognate accusative:** Eliminates exact ESV/RSV/NRSV echo (‘led a host of captives in his train’); ‘in his train’ is absent from Greek ᾐχμαλώτευσεν αἰχμαλωσίαν.
  - Before: `he led a host of captives in his train;`
  - After: `he captured captivity itself;`
- **4:10 (`OLV`) — Clean-room:** Eliminates ESV echo (‘far above all the heavens, that he might fill all things’).
  - Before: `He who descended is the very one who also ascended far above all the heavens, that he might fill all things.`
  - After: `The one who descended is the very one who also ascended high above every heaven, so that he might fill all things.`
- **4:12 (`OLV`) — Phrasing / Clarity:** Smooths awkward doublet ‘train and mend’ for καταρτισμόν while preserving its restorative nuance.
  - Before: `to train and mend the saints`
  - After: `to mend and prepare the saints`
- **4:15 (`OLV`) — Mood / Clean-room:** Greek αὐξήσωμεν is 1st-person plural hortatory subjunctive (‘let us grow’), NOT declarative ‘we are to grow up’; also clears exact ESV echo.
  - Before: `Rather, holding and speaking the truth in love, we are to grow up in every way into him who is the head, Christ,`
  - After: `Rather, speaking and living the truth in love, let us grow in every way into him who is the head—Christ,`
- **4:16 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘builds itself up in love’).
  - Before: `causes the body to grow so that it builds itself up in love.`
  - After: `brings about the body’s growth, building itself up in love.`
- **4:18 (`OLV`) — Clean-room / Aspect:** Eliminates exact ESV echo and preserves perfect passive participles ἐσκοτωμένοι … ἀπηλλοτριωμένοι.
  - Before: `They are darkened in their understanding, alienated from the life of God because of the ignorance within them, due to the stony hardening of their hearts.`
  - After: `With their minds darkened, they stand estranged from the life of God through the ignorance inside them, because of the callous hardness of their hearts.`
- **4:24 (`OLV`) — Clean-room / Genitive:** Eliminates exact ESV echo (‘created after the likeness of God in true righteousness and holiness’); preserves genitive τῆς ἀληθείας.
  - Before: `created after the likeness of God in true righteousness and holiness.`
  - After: `created in God’s likeness in the righteousness and holiness of truth.`
- **4:27 (`OLV`) — Clean-room:** Eliminates NIV echo (‘give the devil a foothold’).
  - Before: `and give no foothold to the devil.`
  - After: `and leave no opening for the devil.`
- **4:28 (`OLV`) — Clean-room:** Eliminates ESV echo (‘something to share with anyone in need’).
  - Before: `working honestly with his hands, so that he may have something to share with whoever is in need.`
  - After: `doing honest labor with his hands, so that he may have means to share with anyone in need.`
- **4:30 (`OLV`) — Clean-room / Preposition:** Eliminates exact ESV echo (‘by whom you were sealed for the day of redemption’) and restores ἐν ᾧ.
  - Before: `by whom you were sealed for the day of redemption.`
  - After: `in whom you were marked with a seal until the day of redemption.`
- **4:32 (`OLV`) — Verbal aspect / Clean-room:** Restores aorist ἐχαρίσατο (‘forgave’) and Γίνεσθε (‘Become’); eliminates exact ESV/NRSV/KJV echo.
  - Before: `Be kind to one another, tenderhearted, forgiving one another generously, just as God in Christ has forgiven you.`
  - After: `Become kind to one another, compassionate, graciously forgiving each other, just as God in Christ graciously forgave you.`
- **4:32 (`ODV`) — Verbal aspect:** Restores aorist ἐχαρίσατο (‘freely forgave’), matching OAV and grounding present forgiveness in the completed cross event.
  - Before: `just as God in Christ has freely forgiven you.`
  - After: `just as God in Christ freely forgave you.`
### Ephesians 5 (`EPH 5`)
- **5:5 (`OLV`) — Clean-room / Idiom:** Eliminates exact ESV echo (‘For you may be sure of this, that’) and renders emphatic ἴστε γινώσκοντες cleanly.
  - Before: `For of this you may be sure, knowing that`
  - After: `Know this with full certainty:`
- **5:18 (`OLV`) — Verbal aspect / Clean-room:** Eliminates ESV echo and preserves continuous present passive imperative πληροῦσθε (‘be continually filled’).
  - Before: `for in that lies reckless dissipation, but be filled with the Spirit,`
  - After: `in which lies reckless dissipation; instead, be continually filled by the Spirit,`
- **5:19 (`OLV`) — Clean-room / Syntax:** Eliminates exact ESV echo (‘addressing one another in psalms…’); preserves bare dative τῇ καρδίᾳ.
  - Before: `addressing one another in psalms and hymns and spiritual songs, singing and making melody to the Lord with your whole heart,`
  - After: `speaking to one another in psalms, hymns, and Spirit-led songs, singing and making music in your heart to the Lord,`
- **5:20 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `giving thanks always and for everything to God the Father in the name of our Lord Jesus Christ,`
  - After: `always offering thanks for all things to God the Father in the name of our Lord Jesus Christ,`
- **5:21 (`OLV`) — Clean-room:** Eliminates exact ESV echo while preserving lexical link to vv. 22, 24.
  - Before: `submitting to one another out of reverence for Christ.`
  - After: `submitting yourselves to one another in reverence for Christ.`
- **5:26 (`OLV`) — Clean-room / Imagery:** Eliminates exact ESV echo (‘by the washing of water with the word’); preserves bridal-bath imagery of λουτρῷ noted in commentary.
  - Before: `having cleansed her by the washing of water with the word,`
  - After: `cleansing her through the bath of water by the word,`
- **5:27 (`OLV`) — Clean-room:** Eliminates ESV echo (‘without spot or wrinkle or any such thing…’).
  - Before: `without spot or wrinkle or any such flaw, that she might be holy and unblemished.`
  - After: `free of blemish, wrinkle, or any such defect—holy and blameless.`
- **5:28 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `In the same way husbands too ought to love their own wives as their own bodies. He who loves his own wife loves himself.`
  - After: `So too husbands ought to love their own wives as their own bodies; whoever loves his own wife loves himself.`
- **5:32 (`OLV`) — Clean-room / Connector:** Eliminates exact ESV echo (‘This mystery is profound’) and preserves μέγα (‘great’) and δέ (‘yet’).
  - Before: `This mystery is profound—and I am speaking with reference to Christ and the church.`
  - After: `This mystery is great—yet I am speaking about Christ and the church.`
- **5:33 (`OLV`) — Clean-room / Lexical:** Eliminates exact ESV echo and matches OAV ‘revere’ for φοβῆται.
  - Before: `and let the wife see that she respects her husband.`
  - After: `and let the wife ensure that she reveres her husband.`
### Ephesians 6 (`EPH 6`)
- **6:5 (`OLV`) — Idiom / Lexical:** Restores Paul’s exact idiom μετὰ φόβου καὶ τρόμου (‘fear and trembling’); ‘respect and trembling’ sounded mismatched.
  - Before: `with respect and trembling,`
  - After: `with fear and trembling,`
- **6:8 (`OLV`) — Over-specification:** Greek τοῦτο means ‘this [very thing]’; removes supplied noun ‘reward’ in formal-equivalent OLV.
  - Before: `that same reward he will receive back from the Lord,`
  - After: `that very thing he will receive back from the Lord,`
- **6:12 (`OLV`) — Lexical precision:** Replaces poeticized ‘gloom’ with core biblical term ‘darkness’ for τοῦ σκότους τούτου.
  - Before: `with the dark overlords governing this present gloom,`
  - After: `with the world-rulers of this darkness,`
- **6:13 (`OLV`) — Over-specification:** Greek ἅπαντα κατεργασάμενοι means ‘having accomplished all things,’ without narrowing to ‘every duty.’
  - Before: `having carried every duty through to the end—still stand unbroken.`
  - After: `having accomplished all things—still stand firm.`
- **6:22 (`OLV`) — Clean-room:** Eliminates exact ESV echo while keeping ‘I have sent’ aligned with the verse’s exegetical note.
  - Before: `I have sent him to you for this very purpose, that you may know how we are faring, and that he may encourage your hearts.`
  - After: `I have sent him to you for this very reason, that you may learn how things stand with us and that he may strengthen your hearts.`
- **6:23 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `Peace be to the brothers and sisters, and love with faith, from God the Father and the Lord Jesus Christ.`
  - After: `May peace rest upon the brothers and sisters, and love joined with faith, from God the Father and the Lord Jesus Christ.`
### Philippians 1 (`PHP 1`)
- **1:7 (`OLV`) — Punctuation / Syntax:** Resolves comma splice after the em-dash clause by inserting explanatory ‘for.’
  - Before: `because I carry you in my heart—both in my chains`
  - After: `because I carry you in my heart—for both in my chains`
- **1:11 (`OLV`) — Clean-room / Aspect:** Eliminates ESV echo and captures perfect passive πεπληρωμένοι (‘filled to the full’).
  - Before: `filled with the harvest of righteousness that comes through Jesus Christ, to the glory and praise of God.`
  - After: `filled to the full with the fruit of righteousness mediated through Jesus Christ, bringing glory and praise to God.`
- **1:24 (`OLV`) — Archaic diction:** Replaces archaic ‘needful’ with natural ‘necessary’ for ἀναγκαιότερον.
  - Before: `is more needful for your sake.`
  - After: `is more necessary for your sake.`
- **1:27 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘striving side by side for the faith of the gospel’).
  - Before: `that you stand firm in one spirit, with one soul striving side by side for the faith of the gospel,`
  - After: `that you stand firm in one spirit, contending together with a single soul for the faith of the gospel,`
- **1:28 (`OLV`) — Clean-room / Syntax:** Eliminates ESV echo and smooths clipped parallel ‘yet of your salvation.’
  - Before: `For them this is a clear sign of their ruin, yet of your salvation—and that from God.`
  - After: `To them this stands as plain proof of ruin, yet of your salvation—and this comes from God.`
- **1:30 (`OLV`) — Clean-room / Fidelity:** Eliminates exact ESV echo and preserves repeated ἐν ἐμοί.
  - Before: `engaged in the same contest that you saw in me and now hear is still mine.`
  - After: `facing the same struggle that you saw in me and now hear continues in me.`
### Philippians 3 (`PHP 3`)
- **3:1 (`OLV`) — Phrasing / Repetition:** Removes awkward doubled ‘for you it keeps you.’
  - Before: `and for you it keeps you safe.`
  - After: `and for you it provides safety.`
- **3:6 (`OLV`) — Clean-room / Cadence:** Tightens participial cadence and avoids ESV echo.
  - Before: `as to righteousness under the law, having proved blameless.`
  - After: `in righteousness under the law, proven blameless.`
- **3:7 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `Yet whatever gains were mine, these I have counted as loss for the sake of Christ.`
  - After: `Yet whatever assets stood as gain to me, these I have reckoned as loss because of Christ.`
- **3:8 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘because of the surpassing worth of knowing Christ Jesus my Lord…’).
  - Before: `because of the surpassing worth of knowing Christ Jesus my Lord. For his sake I suffered the loss of everything and regard it all as refuse, so that I may gain Christ`
  - After: `on account of the incomparable greatness of knowing Christ Jesus my Lord. Because of him I forfeited all things and consider them mere refuse, in order to gain Christ`
- **3:9 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `not having a righteousness of my own derived from the law, but that which comes through faith in Christ—the righteousness from God that rests on faith—`
  - After: `not possessing a righteousness of my own drawn from the law, but the one received through faith in Christ—the righteousness from God resting upon faith—`
- **3:13 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `forgetting what is behind and stretching forward toward what lies ahead,`
  - After: `leaving behind what lies past and straining hard toward what stands ahead,`
- **3:18 (`OLV`) — Verbal aspect / Clean-room:** Restores imperfect ἔλεγον (‘often used to warn’) and eliminates exact ESV echo.
  - Before: `of whom I have often told you, and now tell you even with tears—`
  - After: `about whom I often used to warn you, and now speak of even while weeping—`
- **3:19 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `Their end is destruction, their god is their belly, and their glory lies in their shame; their minds are set on earthly things.`
  - After: `Their final outcome is ruin, their appetite is their god, and their boasting is in their shame—people whose thoughts stay fixed on earthly things.`
- **3:21 (`OLV`) — Clean-room / Literalness:** Eliminates exact ESV echo and reflects τὸ σῶμα τῆς ταπεινώσεως ἡμῶν faithfully.
  - Before: `who will transform our lowly body to be conformed to his glorious body, by the working of the power that enables him even to bring all things into subjection to himself.`
  - After: `who will reshape the body of our lowliness to share the form of his glorious body, by the power at work enabling him even to subject all things to himself.`
### Philippians 4 (`PHP 4`)
- **4:3 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘side by side with me in the gospel…’).
  - Before: `for they struggled side by side with me in the gospel, together with Clement and the rest of my co-workers, whose names are in the book of life.`
  - After: `for they contended alongside me in the gospel, together with Clement and my remaining co-workers, whose names stand in the book of life.`
- **4:6 (`OLV`) — Clean-room:** Eliminates ESV/NIV echo.
  - Before: `Do not be anxious about anything, yet in every situation, through prayer and petition with thanksgiving, let your requests be presented to God.`
  - After: `Be anxious about nothing; rather, in every circumstance let your requests be made known before God through prayer and petition paired with thanksgiving.`
- **4:7 (`OLV`) — Clean-room / Imagery:** Eliminates exact ESV echo and restores the Roman military garrison verb φρουρήσει highlighted in the commentary.
  - Before: `And the peace of God, which surpasses all understanding, will stand guard over your hearts and your minds in Christ Jesus.`
  - After: `And the peace of God, towering past all human thought, will garrison your hearts and your minds in Christ Jesus.`
- **4:8 (`OLV`) — Clean-room:** Eliminates exact ESV echo across the sixfold virtue list.
  - Before: `whatever is true, whatever is honorable, whatever is just, whatever is pure, whatever is lovely, whatever is commendable—if there is any moral excellence and if anything worthy of praise—dwell upon these things.`
  - After: `whatever is true, whatever is noble, whatever is righteous, whatever is pure, whatever is endearing, whatever is of good report—if there is any virtue and anything deserving praise—ponder these things.`
- **4:12 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘I know how to be brought low, and I know how to abound’).
  - Before: `I know how to be brought low, and I know how to abound.`
  - After: `I know what it is to be humbled, and I know how to live in surplus.`
- **4:18 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `I have received full payment and even more; I am amply supplied, having received from Epaphroditus the gifts you sent—a fragrant aroma, an acceptable sacrifice, well-pleasing to God.`
  - After: `I have been paid in full and have more than enough; I stand filled, having accepted from Epaphroditus the gifts you sent—a sweet fragrance, an acceptable sacrifice, pleasing to God.`
### Colossians 3 (`COL 3`)
- **3:2 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `Set your minds on the things above, not on the things upon the earth.`
  - After: `Direct your minds toward the realities above, not toward what belongs upon the earth.`
- **3:3 (`OLV`) — Verbal aspect:** Restores punctiliar aorist Ἀπεθάνετε (‘you died’) paired with stative perfect κέκρυπται (‘stands hidden’).
  - Before: `For you have died, and your life lies hidden with Christ in God.`
  - After: `For you died, and your life stands hidden with Christ in God.`
- **3:5 (`OLV`) — Clean-room:** Eliminates exact ESV echo in vice list.
  - Before: `Put to death, therefore, the earthly members: sexual immorality, impurity, passion, evil desire, and greed, which is idolatry.`
  - After: `Put to death, therefore, those earthly members: sexual immorality, moral impurity, lustful passion, wicked craving, and greed, which is idolatry.`
- **3:8 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `anger, wrath, malice, slander, and abusive speech from your mouth.`
  - After: `settled anger, rage, spite, slander, and shameful talk from your mouth.`
- **3:12 (`OLV`) — Clean-room:** Eliminates ESV echo while preserving μακροθυμίαν.
  - Before: `Therefore, as God’s chosen ones, holy and dearly loved, clothe yourselves with heartfelt compassion, kindness, humility, gentleness, and patience,`
  - After: `As God’s chosen, holy, and beloved people, clothe yourselves therefore with deep compassion, kindness, humility, gentleness, and patient forbearance,`
- **3:13 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `just as the Lord graciously forgave you, so you also must forgive.`
  - After: `just as the Lord freely forgave you, so must you forgive as well.`
- **3:16 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `Let the word of Christ dwell richly among you, as in all wisdom you teach and admonish one another with psalms, hymns, and spiritual songs, singing to God with gratitude in your hearts.`
  - After: `Let Christ’s word make its rich home among you; in all wisdom teach and counsel one another with psalms, hymns, and Spirit-led songs, singing to God with gratitude in your hearts.`
- **3:18 (`OLV`) — Clean-room:** Eliminates exact ESV/NRSV echo (‘as is fitting in the Lord’).
  - Before: `as is fitting in the Lord.`
  - After: `as befits those in the Lord.`
- **3:21 (`OLV`) — Clean-room:** Eliminates exact ESV echo (‘lest they become discouraged’).
  - Before: `Fathers, do not exasperate your children, lest they become discouraged.`
  - After: `Fathers, do not provoke your children, so that they do not lose heart.`
- **3:22 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `Slaves, obey in everything your earthly masters, not with eye-service as people-pleasers, but with sincerity of heart, fearing the Lord.`
  - After: `Slaves, obey your earthly masters in all things—not by surface show as people-pleasers, but with undivided hearts, revering the Lord.`
- **3:24 (`OLV`) — Clean-room / Lexical:** Eliminates exact ESV echo and preserves ἀπολήμψεσθε (‘receive back’).
  - Before: `knowing that from the Lord you will receive the inheritance as your reward. It is the Lord Christ whom you serve.`
  - After: `knowing that from the Lord you will receive back the reward that is the inheritance. You serve Christ the Lord.`
- **3:25 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `and there is no partiality.`
  - After: `and with him there is no favoritism.`
### Colossians 4 (`COL 4`)
- **4:2 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `Devote yourselves steadfastly to prayer, staying watchful in it with thanksgiving,`
  - After: `Persevere steadily in prayer, remaining alert in it with thankfulness,`
- **4:3 (`OLV`) — Clean-room:** Eliminates exact ESV echo while preserving sentence join from v. 2.
  - Before: `and pray for us at the same time, that God may open to us a door for the word, to speak the mystery of Christ, on account of which I am also in chains,`
  - After: `and pray for us at the same time, asking God to unlock a door for the message so we may proclaim the mystery of Christ, for which I am in chains,`
- **4:4 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `that I may make it plain, as I ought to speak.`
  - After: `so that I may disclose it clearly, just as I must speak.`
- **4:5 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `Walk in wisdom toward outsiders, redeeming the opportune time.`
  - After: `Live wisely in your conduct toward outsiders, seizing the opportune time.`
- **4:7 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `he is a beloved brother, a faithful servant, and a fellow slave in the Lord.`
  - After: `he is a dear brother, a faithful servant, and a fellow slave with me in the Lord.`
- **4:8 (`OLV`) — Clean-room:** Eliminates exact ESV echo; harmonized with Eph 6:22 OLV.
  - Before: `I have sent him to you for this very purpose, so that you may know how we are and that he may encourage your hearts,`
  - After: `I have sent him to you for this exact reason, that you may learn how things stand with us and that he may strengthen your hearts,`
- **4:9 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `along with Onesimus, our faithful and beloved brother, who is one of you. They will tell you everything that is happening here.`
  - After: `accompanied by Onesimus, that trustworthy and cherished brother from your own congregation. Together they will report all that takes place here.`
- **4:10 (`OLV`) — Clean-room / Aspect:** Eliminates exact ESV echo and restores aorist ἐλάβετε (‘received’).
  - Before: `Aristarchus, my fellow prisoner, sends you his greetings, as does Mark, the cousin of Barnabas (concerning whom you have received instructions: if he comes to you, welcome him),`
  - After: `Aristarchus, my fellow captive, greets you, along with Mark, Barnabas’s cousin—about whom you received instructions: should he arrive among you, receive him warmly—`
- **4:12 (`OLV`) — Clean-room:** Eliminates exact ESV echo.
  - Before: `that you may stand mature and fully assured in all the will of God.`
  - After: `that you may stand complete and thoroughly convinced in everything God wills.`
- **4:13 (`OLV`) — Lexical precision:** Greek πολὺν πόνον (‘much strenuous toil/distress’) is stronger than ‘works hard.’
  - Before: `For I bear witness to him that he works hard on your behalf, and for those in Laodicea and those in Hierapolis.`
  - After: `For I can testify on his behalf that he toils intensely for you, as well as for those in Laodicea and Hierapolis.`
- **4:16 (`OLV`) — Clean-room:** Eliminates ESV echo.
  - Before: `And when this letter has been read among you, see that it is also read in the church of the Laodiceans, and that you in turn read the letter coming from Laodicea.`
  - After: `Once this letter is read among you, arrange for it to be read in the Laodicean church too, and make sure you yourselves read the letter from Laodicea.`
- **4:17 (`OLV`) — Verbal aspect / Clean-room:** Restores aorist παρέλαβες (‘received’) and eliminates ESV echo.
  - Before: `Take care to fulfill the ministry that you have received in the Lord.`
  - After: `Attend carefully to the service you received in the Lord, that you bring it to completion.`
- **4:18 (`OLV`) — Clean-room / Syntax:** Eliminates ESV echo and mirrors Greek nominal clause Ὁ ἀσπασμὸς τῇ ἐμῇ χειρὶ Παύλου.
  - Before: `I, Paul, write this greeting with my own hand. Remember my chains. Grace be with you.`
  - After: `This greeting is written in my own hand—Paul. Keep my chains in mind. Grace be with you.`

---

## Notable Stage-1 Flags Checked & Retained Without Edit

- **`GAL 1:10` (`OLV`):** `servant` retained per `glossary_pauline.json` (`δοῦλος`: *servant/slave* allowed in apostolic self-designation).
- **`GAL 1:16` (`ODV`):** `to me and within me` retained; matches `exegetical_note` defending the fused sense of `ἐν ἐμοί`.
- **`GAL 4:6` (`OLV`/`ODV`):** `you are sons … our hearts` faithfully reflects SR-GNT `ἐστε υἱοί … ἡμῶν` (Byzantine harmonizes to `ὑμῶν`).
- **`GAL 4:10` (`ODV`):** `new moons` for `μῆνας` retained as faithful thought-for-thought Jewish-calendar unpacking (explained in `exegetical_note`).
- **`GAL 4:14` (`OLV`/`ODV`):** faithfully reflects SR-GNT `τὸν πειρασμὸν ὑμῶν ἐν τῇ σαρκί μου`.
- **`GAL 5:14` (`OLV`/`ODV`):** **Pass B lock** (Lev 19:18) verified intact and untouched.
- **`GAL 6:1` (`OLV`/`ODV`):** plural-to-singular shift (`you … yourself`) faithfully reflects SR-GNT `σκοπῶν σεαυτόν`.
- **`GAL 6:12–13` (`OLV`/`ODV`):** `Christ Jesus` (`Χριστοῦ Ἰησοῦ`) and perfect passive `οἱ περιτετμημένοι` (`those who are circumcised`) verified exact against SR-GNT.
- **`GAL 6:16` (`OLV`/`ODV`):** `even upon the Israel of God` retained alongside `exegetical_note` documenting both epexegetical and additive readings.
- **`EPH 6:14–15, 17` (`OLV`):** single quotes around OT allusions mirror SR-GNT Greek quotation marks.
- **`PHP 1:16–17` (`OLV`/`ODV`):** Alexandrian order/readings match SR-GNT apparatus note.
- **`PHP 4:23` (`OLV`/`ODV`):** `Amen` is present in SR-GNT.
- **`COL 4:15` (`OLV`/`ODV`):** feminine `Νύμφαν` with plural `αὐτῶν` (`their house`) verified exact against SR-GNT.
