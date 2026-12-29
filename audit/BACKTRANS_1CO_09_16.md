# Back-Translation Audit Report: 1 Corinthians 9–16 (`1CO 9–16`)

**Audit Wave:** Wave A1 — Two-Stage Blind Back-Translation Audit  
**Scope:** 1 Corinthians chapters 9–16 (8 chapters)  
**Protocol:**
1. **Stage 1 (Blind Read):** Inspected ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 8 chapters without consulting Greek source data, `analytical` (`OAV`), or exegetical notes. Flagged ambiguous pronouns, doctrinal/semantic drift (with focused scrutiny on `11:23–29`, `12–14`, and `15` resurrection), logical-connector drops, awkward phrasing, and potential echoes of copyrighted modern translations.
2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek text, morphological tags, `CHARTER.md`, `data/nt/glossary_pauline.json`, and existing chapter `exegetical_note` apparatus. Applied ONLY genuine, high-value surgical fixes directly to `translations/nt/1CO/ch_{09..16}.json`.

**Total Surgical Edits Applied:** 41

---

## Summary by Chapter

| Chapter | Edits Applied | Categories |
| --- | ---: | --- |
| 1 Corinthians 9 | 7 | Clean-room echo, Clean-room echo & lexical precision, Clean-room echo & metaphor fidelity, Dropped Greek particle, Semantic drift, Semantic precision, Unwarranted narrowing |
| 1 Corinthians 10 | 4 | Clean-room echo, Rhetorical/doctrinal over-affirmation & SR-GNT fidelity |
| 1 Corinthians 11 | 7 | Doctrinal precision, Interpretive editorializing, Lexical accuracy, Logical connector & theological drift, Sacramental/doctrinal precision, Semantic flattening, Unwarranted addition |
| 1 Corinthians 12 | 5 | Awkward pleonasm & lexical precision, Clean-room echo, Grammatical/lexical shift |
| 1 Corinthians 13 | 4 | Awkward phrasing & lexical precision, Unwarranted addition, Verbal aspect |
| 1 Corinthians 14 | 2 | Referential error, Softening hedge |
| 1 Corinthians 15 | 10 | Clean-room echo, Clean-room echo & aorist aspect, Clean-room echo & register, Doctrinal/lexical precision, Dropped adverb, Lexical consistency & modernized syntax, Lexical precision & echo avoidance, Unwarranted addition |
| 1 Corinthians 16 | 2 | Conditional nuance, Verbal aspect & adverb precision |

---

## Itemized Before / After Log

### `1CO 9:2` (ODV) — Semantic drift (ἄλλοις)
- **Before:** Even if outsiders refuse to recognize me as an apostle, you certainly know I am one—your very existence in the Lord is the official stamp authenticating my apostleship.
- **After:** Even if others refuse to recognize me as an apostle, you certainly know I am one—your very existence in the Lord is the official stamp authenticating my apostleship.
- **Rationale:** Greek ἄλλοις means simply ‘others’ (potentially rival teachers or other churches, not exclusively non-believing ‘outsiders’).

### `1CO 9:7` (OLV) — Clean-room echo & lexical precision (ὀψωνίοις)
- **Before:** Who ever serves as a soldier at his own expense? Who plants a vineyard without eating its fruit? Or who tends a flock without partaking of the flock’s milk?
- **After:** Who ever serves as a soldier on his own pay? Who plants a vineyard without eating its fruit? Or who tends a flock without partaking of the flock’s milk?
- **Rationale:** Avoids ESV/NRSV/NASB phrasing ‘serves as a soldier at his own expense’ and reflects military ὀψωνίοις (‘pay/rations’).

### `1CO 9:9` (OLV) — Clean-room echo (Deut 25:4 citation)
- **Before:** For in the law of Moses it stands written, ‘You shall not muzzle an ox while it is treading out the grain.’ Is it merely for oxen that God is concerned?
- **After:** For in the law of Moses it stands written, ‘You must not muzzle a threshing ox.’ Is it merely for oxen that God is concerned?
- **Rationale:** Breaks verbatim ESV/NRSV phrasing ‘You shall not muzzle an ox while it is treading out the grain’ and mirrors concise Greek Οὐ φιμώσεις βοῦν ἀλοῶντα.

### `1CO 9:13` (ODV) — Unwarranted narrowing (οἱ τὰ ἱερὰ ἐργαζόμενοι)
- **Before:** Surely you know that priests who carry out temple duties live on food from the temple, and those who minister at the altar receive their portion from the sacrifices offered there.
- **After:** Surely you know that those who carry out sacred duties live on food from the temple, and those who minister at the altar receive their portion from the sacrifices offered there.
- **Rationale:** Greek leaves the subject broad (‘those who work sacred things’), encompassing Levites and temple attendants as well as priests.

### `1CO 9:17` (OLV) — Dropped Greek particle (γάρ)
- **Before:** If I do this of my own free will, I have a reward; if not of my own will, I am still entrusted with a stewardship.
- **After:** For if I do this of my own free will, I have a reward; if not of my own will, I am still entrusted with a stewardship.
- **Rationale:** Restores causal γάρ linking Paul’s compulsory commission (v. 16) directly to his stewardship argument (v. 17).

### `1CO 9:22` (OLV) — Semantic precision (πάντως)
- **Before:** To the weak I became weak, so that I might win the weak. To all I have become all things, so that in every way I might save some.
- **After:** To the weak I became weak, so that I might win the weak. To all I have become all things, so that by all means I might save some.
- **Rationale:** Greek πάντως means ‘by all means / at all events’ (matching OAV ‘by-all-means’), sharper than ‘in every way.’

### `1CO 9:27` (OLV) — Clean-room echo & metaphor fidelity (ὑπωπιάζω, δουλαγωγῶ)
- **Before:** Instead, I discipline my body severely and bring it into subjection, lest after acting as herald to others I myself should prove disqualified.
- **After:** Instead, I strike my body hard and subdue it like a slave, lest after acting as herald to others I myself should prove disqualified.
- **Rationale:** Avoids ESV/NASB ‘discipline my body’ and preserves the vivid boxing/captive metaphors (strike hard under the eye; lead as a slave).

### `1CO 10:12` (OLV) — Clean-room echo (ESV/KJV/NRSV)
- **Before:** Therefore, let the one who thinks he stands firm take heed lest he fall.
- **After:** Therefore, let whoever assumes he stands firm watch carefully lest he fall.
- **Rationale:** Breaks formulaic ‘thinks he stands ... take heed lest he fall’ echo while matching ὁ δοκῶν ἑστάναι βλεπέτω μὴ πέσῃ.

### `1CO 10:13` (OLV) — Clean-room echo (ESV/NRSV/NASB)
- **Before:** No trial has overtaken you that is not common to humanity. Yet God is faithful; he will not permit you to be tested beyond what you can bear, but alongside the trial he will also open the way out, enabling you to endure it.
- **After:** No testing has seized you except what is ordinary to human life. Yet God is faithful; he will not permit you to be tested beyond what you can bear, but alongside the test he will also provide the way out, enabling you to endure it.
- **Rationale:** Removes ‘No trial has overtaken you that is not common to humanity’ echo and preserves vivid εἴληφεν (‘has seized’) + ἀνθρώπινος (‘ordinary to human life’).

### `1CO 10:23` (ODV) — Rhetorical/doctrinal over-affirmation & SR-GNT fidelity
- **Before:** You say, ‘Everything is allowed for us’—true, yet not everything is helpful. ‘Everything is allowed’—yes, yet not everything builds others up.
- **After:** You say, ‘Everything is allowed’—yet not everything is helpful. ‘Everything is allowed’—yet not everything builds others up.
- **Rationale:** Removes inserted ‘—true,’ and ‘—yes,’ that over-affirm a Corinthian slogan Paul immediately constrains, and removes ‘for us’ (SR-GNT omits μοι).

### `1CO 10:29` (OLV) — Clean-room echo (ESV/NRSV/NASB)
- **Before:** I mean not your own conscience, but the other person’s. For why should my freedom be judged by someone else’s conscience?
- **After:** I mean not your own conscience, but the other person’s. For why should my freedom be put under judgment by another’s conscience?
- **Rationale:** Breaks verbatim ESV/NRSV string ‘For why should my freedom be judged by someone else’s conscience?’

### `1CO 11:9` (ODV) — Semantic flattening (διὰ τὸν ἄνδρα)
- **Before:** Nor was man created for woman’s sake; woman was created to be man’s partner.
- **After:** Nor was man created for woman’s sake; rather, woman was created for man’s sake.
- **Rationale:** Restores exact structural parallelism with the first clause (διὰ τὴν γυναῖκα / διὰ τὸν ἄνδρα) instead of softening the second clause to ‘partner.’

### `1CO 11:10` (ODV) — Doctrinal precision (διὰ τοὺς ἀγγέλους)
- **Before:** For this reason, a woman ought to exercise authority over her own head as she worships, out of reverence for the angels.
- **After:** For this reason, a woman ought to exercise authority over her own head as she worships, because the angels are present.
- **Rationale:** Replaces ‘out of reverence for the angels’ (which risks implying angel-veneration) with ‘because the angels are present,’ matching the verse’s own exegetical note.

### `1CO 11:16` (ODV) — Interpretive editorializing (συνήθειαν)
- **Before:** And if anyone wants to argue endlessly about this, let it be clear: neither we nor any of God’s churches follow such a defiant habit.
- **After:** And if anyone wants to argue endlessly about this, let it be clear: neither we nor any of God’s churches follow such a custom.
- **Rationale:** Replaces loaded ‘defiant habit’ with neutral, accurate ‘custom’ matching Greek συνήθειαν.

### `1CO 11:19` (ODV) — Logical connector & theological drift (δεῖ, ἵνα)
- **Before:** No doubt there will be cliques among you—at least that exposes which people among you truly pass the test!
- **After:** Indeed, there must even be factions among you, so that those among you who truly pass the test will be clearly revealed!
- **Rationale:** Restores necessity verb δεῖ (‘must’) and purpose clause ἵνα (‘so that’), removing fatalistic ‘No doubt ... at least that.’

### `1CO 11:22` (OLV) — Lexical accuracy (Οὐκ ἐπαινῶ)
- **Before:** Do you not have homes of your own for eating and drinking? Or do you look down on the church of God and humiliate those who have nothing? What am I to say to you? Shall I commend you for this? Certainly not!
- **After:** Do you not have homes of your own for eating and drinking? Or do you look down on the church of God and humiliate those who have nothing? What am I to say to you? Shall I commend you for this? I do not commend you!
- **Rationale:** ‘Certainly not!’ mimics Paul’s unrelated idiom μὴ γένοιτο!; Greek here emphatically repeats the verb Οὐκ ἐπαινῶ (‘I do not commend you!’).

### `1CO 11:25` (ODV) — Sacramental/doctrinal precision (ἐστίν)
- **Before:** In the same way, after the meal he lifted the cup and said, ‘This cup seals the new covenant in my blood. Every time you drink it, keep doing this to remember me.’
- **After:** In the same way, after the meal he lifted the cup and said, ‘This cup is the new covenant in my blood. Every time you drink it, keep doing this to remember me.’
- **Rationale:** Restores direct copula ‘is’ for Greek ἐστίν in the words of institution rather than interpretive gloss ‘seals.’

### `1CO 11:28` (OLV) — Unwarranted addition (‘first’) & phrasing
- **Before:** Let each person examine himself first, and in that way eat of the bread and drink of the cup.
- **After:** Let each person examine himself, and in that way eat from the bread and drink from the cup.
- **Rationale:** Removes ‘first’ (no πρῶτον in Greek; καὶ οὕτως already marks sequence) and freshens ESV-like ‘eat of the bread and drink of the cup’ to ‘eat from ... drink from.’

### `1CO 12:15` (OLV) — Clean-room echo (ESV/NRSV)
- **Before:** If the foot should say, ‘Because I am not a hand, I do not belong to the body,’ that would not make it any less a part of the body.
- **After:** If the foot should say, ‘Because I am not a hand, I do not belong to the body,’ that does not stop it from belonging to the body.
- **Rationale:** Breaks verbatim ESV/NRSV string ‘that would not make it any less a part of the body’ while preserving Greek litotes.

### `1CO 12:16` (OLV) — Clean-room echo (ESV/NRSV)
- **Before:** And if the ear should say, ‘Because I am not an eye, I do not belong to the body,’ that would not make it any less a part of the body.
- **After:** And if the ear should say, ‘Because I am not an eye, I do not belong to the body,’ that does not stop it from belonging to the body.
- **Rationale:** Breaks verbatim ESV/NRSV string ‘that would not make it any less a part of the body’ to stay consistent with 12:15.

### `1CO 12:16` (ODV) — Clean-room echo (ESV/NRSV)
- **Before:** And if the ear complains, ‘Since I am not an eye, I do not belong to the body,’ that still does not make it any less part of the body.
- **After:** And if the ear complains, ‘Since I am not an eye, I do not belong to the body,’ that still does not cut it off from the body.
- **Rationale:** Removes residual ‘make it any less part of the body’ echo in ODV for natural, original idiomatic flow.

### `1CO 12:24` (OLV) — Awkward pleonasm & lexical precision (συνεκέρασεν)
- **Before:** whereas our presentable parts have no such need. Rather, God has composed the body together, giving greater honor to the part that lacked it,
- **After:** whereas our presentable parts have no such need. Rather, God has blended the body together, giving greater honor to the part that lacked it,
- **Rationale:** Replaces redundant ‘composed ... together’ with ‘blended ... together,’ faithfully capturing συγκεράννυμι (per verse note).

### `1CO 12:28` (ODV) — Grammatical/lexical shift (δυνάμεις)
- **Before:** And in the church God has appointed first apostles, second prophets, third teachers; after those, workers of miracles, then gifts of healing, helping those in need, guiding the community, and speaking in various kinds of tongues.
- **After:** And in the church God has appointed first apostles, second prophets, third teachers; after those, mighty miracles, then gifts of healing, helping those in need, guiding the community, and speaking in various kinds of tongues.
- **Rationale:** Preserves Paul’s shift from persons (apostles/prophets/teachers) to abstract gifts/deeds (δυνάμεις = ‘mighty miracles/powers,’ not ‘workers of miracles’).

### `1CO 13:8` (OLV) — Awkward phrasing & lexical precision (πίπτει)
- **Before:** Love never collapses. As for prophecies, they will be brought to an end; as for tongues, they will fall silent; as for knowledge, it will be rendered obsolete.
- **After:** Love never falls. As for prophecies, they will be brought to an end; as for tongues, they will fall silent; as for knowledge, it will be rendered obsolete.
- **Rationale:** ‘collapses’ sounds odd applied to love; ‘falls’ directly renders SR-GNT simple πίπτει (distinguished from Byzantine ἐκπίπτει ‘fails/falls away’).

### `1CO 13:8` (ODV) — Unwarranted addition (‘partial’)
- **Before:** Love never comes to an end. Prophecies will eventually pass away, ecstatic tongues will fall silent, and partial knowledge will be left behind.
- **After:** Love never comes to an end. Prophecies will eventually pass away, ecstatic tongues will fall silent, and knowledge will be left behind.
- **Rationale:** Greek reads simply γνῶσις; adding ‘partial’ prematurely anticipates the explanation Paul introduces in vv. 9–10.

### `1CO 13:11` (ODV) — Verbal aspect (perfects γέγονα, κατήργηκα)
- **Before:** When I was a young child, I talked, thought, and reasoned like a child; once I grew into adulthood, I left childhood ways behind for good.
- **After:** When I was a young child, I talked, thought, and reasoned like a child; now that I have grown into adulthood, I have put childhood ways behind me for good.
- **Rationale:** Restores present-resultant perfect aspect contrasting with the four preceding imperfects, matching OLV and the verse’s aspect note.

### `1CO 13:12` (ODV) — Verbal aspect (aorist passive ἐπεγνώσθην)
- **Before:** Right now we see only a dim reflection as in a bronze mirror, puzzling out the image, but then we will see face to face. Now my understanding is partial; then I will know completely, just as God already knows me completely.
- **After:** Right now we see only a dim reflection as in a bronze mirror, puzzling out the image, but then we will see face to face. Now my understanding is partial; then I will know completely, just as God has already known me completely.
- **Rationale:** Shifts present ‘already knows’ to completed-action ‘has already known’ to preserve the aorist passive’s antecedent nuance.

### `1CO 14:24` (ODV) — Referential error (ὑπὸ πάντων)
- **Before:** But if everyone is prophesying intelligibly and an unbeliever or newcomer walks in, they are pierced with conviction by every word and thoroughly searched by what they hear;
- **After:** But if everyone is prophesying intelligibly and an unbeliever or newcomer walks in, they are pierced with conviction by everyone present and thoroughly searched by all of them;
- **Rationale:** Greek masculine plural ὑπὸ πάντων (×2) refers to the gathered community prophesying—not ‘by every word’ or ‘by what they hear.’

### `1CO 14:35` (ODV) — Softening hedge (αἰσχρόν ἐστιν)
- **Before:** If they have questions about something they want to learn, they should ask their own husbands at home; for it is considered shameful for a woman to speak out during the church assembly.
- **After:** If they have questions about something they want to learn, they should ask their own husbands at home; for it is shameful for a woman to speak out during the church assembly.
- **Rationale:** Removes ‘considered,’ which turns Paul’s direct indicative into a sociological disclaimer; cultural context stays properly in the exegetical note.

### `1CO 15:8` (OLV) — Clean-room echo (ESV/NRSV/NASB)
- **Before:** and last of all, as to one untimely born, he appeared also to me.
- **After:** and last of all, as to a birth out of its proper time, he appeared also to me.
- **Rationale:** Breaks verbatim classic string ‘as to one untimely born’ while accurately reflecting τῷ ἐκτρώματι.

### `1CO 15:8` (ODV) — Clean-room echo & register (KJV ‘born out of due time’)
- **Before:** and last of all, as to someone born out of season, he appeared to me too.
- **After:** and last of all, as to a child born prematurely, he appeared to me too.
- **Rationale:** Replaces archaic KJV-echoing ‘born out of season’ with clear, natural contemporary English.

### `1CO 15:18` (OLV) — Clean-room echo & aorist aspect (ἀπώλοντο)
- **Before:** Then those also who have fallen asleep in Christ have perished.
- **After:** In that case, those who fell asleep in Christ perished as well.
- **Rationale:** Breaks verbatim ESV/NRSV string and preserves crisp aorist finality of ἀπώλοντο (‘perished’).

### `1CO 15:28` (ODV) — Unwarranted addition (‘gladly’) & cosmic scope (πάντα ἐν πᾶσιν)
- **Before:** And once everything has been brought under his rule, then the Son himself will gladly place himself under the Father who put everything under him, so that God may be everything in everyone.
- **After:** And once everything has been brought under his rule, then the Son himself will be placed under the Father who put everything under him, so that God may be all in everything.
- **Rationale:** Removes unstated emotion adverb ‘gladly,’ restores passive nuance of ὑποταγήσεται, and preserves neuter cosmic scope (‘all in everything,’ not merely personal ‘everyone’).

### `1CO 15:34` (OLV) — Dropped adverb (δικαίως) & added adjective (‘true’)
- **Before:** Come back to your right senses and stop sinning; for some have no true knowledge of God. I say this to your shame.
- **After:** Sober up as is right and stop sinning; for some have no knowledge of God. I say this to your shame.
- **Rationale:** Restores vivid sobriety metaphor Ἐκνήψατε + dropped adverb δικαίως (‘as is right’) and removes unsupported ‘true’ before knowledge.

### `1CO 15:37` (OLV) — Clean-room echo (ESV/NRSV)
- **Before:** and what you sow is not the body that will come into being, but a bare grain—perhaps of wheat or of some other seed.
- **After:** and what you sow is not the body that will come into being, but a bare kernel—of wheat, it may be, or some other kind.
- **Rationale:** Avoids close ESV/NRSV phrasing ‘a bare grain/kernel, perhaps of wheat or of some other’ while capturing εἰ τύχοι (‘it may be’).

### `1CO 15:41` (OLV) — Clean-room echo (KJV/ESV/NRSV/NASB)
- **Before:** The sun has its own glory, the moon has another glory, and the stars have yet another glory; indeed, star differs from star in glory.
- **After:** The sun has its own glory, the moon has another glory, and the stars have yet another glory; indeed, one star differs from another in glory.
- **Rationale:** Breaks verbatim classic echo ‘star differs from star in glory.’

### `1CO 15:53` (OLV) — Lexical precision & echo avoidance (τὸ φθαρτὸν/θνητὸν τοῦτο)
- **Before:** For this perishable nature must clothe itself with imperishability, and this mortal nature must clothe itself with immortality.
- **After:** For this perishable frame must clothe itself with imperishability, and this mortal frame must clothe itself with immortality.
- **Rationale:** Replaces RSV-echoing ‘nature’ (no φύσις in Greek) with embodied ‘frame,’ matching the verse’s own exegetical note.

### `1CO 15:54` (OLV) — Lexical consistency & modernized syntax
- **Before:** And when this perishable nature has clothed itself with imperishability, and this mortal nature has clothed itself with immortality, then shall come to pass the saying that stands written: ‘Death has been swallowed up in victory.’
- **After:** And when this perishable frame has clothed itself with imperishability, and this mortal frame has clothed itself with immortality, then the saying that stands written will come to pass: ‘Death has been swallowed up in victory.’
- **Rationale:** Matches v. 53’s ‘frame’ and smooths archaic ‘then shall come to pass the saying.’

### `1CO 15:56` (ODV) — Doctrinal/lexical precision (κέντρον, δύναμις)
- **Before:** Sin is the venomous sting that gives death its terror, and the Law is what gives sin its lethal grip;
- **After:** Sin is the venomous sting that arms death, and the Law is what gives sin its lethal power;
- **Rationale:** Replaces psychologizing ‘gives death its terror’ with ‘arms death’ and aligns δύναμις with ‘lethal power.’

### `1CO 16:10` (ODV) — Conditional nuance (ἐὰν δὲ ἔλθῃ)
- **Before:** When Timothy arrives, make sure he feels completely at ease among you, for he is doing the Lord’s own work, just as I do.
- **After:** If and when Timothy arrives, make sure he feels completely at ease among you, for he is doing the Lord’s own work, just as I do.
- **Rationale:** Reflects uncertain travel timing noted in the verse’s exegetical note rather than asserting certainty (‘When’).

### `1CO 16:12` (ODV) — Verbal aspect & adverb precision (πολλὰ παρεκάλεσα)
- **Before:** As for our brother Apollos, I urged him repeatedly to visit you along with the other brothers and sisters, yet he was completely unwilling to go right now; he will come whenever the time is right.
- **After:** As for our brother Apollos, I strongly urged him to visit you along with the other brothers and sisters, yet he was completely unwilling to go right now; he will come whenever the time is right.
- **Rationale:** Greek uses aorist παρεκάλεσα + adverb πολλά (‘much/strongly’), not necessarily iterative ‘repeatedly.’

---

## Key Stage-1 Flags Reviewed & Intentionally Retained

- **`1CO 11:23–29` (Lord’s Supper):** `OLV` and `ODV` accurately preserve the shorter SR-GNT text in v. 29 (`without discerning the body`, omitting Byzantine `ἀναξίως` and `τοῦ κυρίου`) and `on the night he was handed over` (v. 23, `OLV`). Traditional liturgical phrasing in vv. 24, 26 (`This is my body, which is for you; do this in remembrance of me`; `proclaim the Lord’s death until he comes`) matches shared public-domain tradition and was retained.
- **`1CO 13:3` (Textual Variant):** Both tiers faithfully translate SR-GNT `ἵνα καυχήσωμαι` (`so that I may boast`, 𝔓⁴⁶, ℵ, A, B, 048, 33, 1739) rather than Byzantine `καυθήσωμαι` (`to be burned`), backed by the apparatus note.
- **`1CO 14:2` (`πνεύματι`):** Capitalized `Spirit` in `OLV`/`ODV` alongside lowercase `in spirit` in `OAV` is deliberately explained in the verse’s `exegetical_note`.
- **`1CO 14:33–35` (Paragraphing & Textual Note):** Punctuation attaching `As in all the churches of the saints` to v. 34 is valid and consistent across tiers; Western displacement (D, F, G) after v. 40 is thoroughly documented in the apparatus note.
- **`1CO 15:25` (`θῇ` subject):** `OLV` retains Greek’s unmarked pronoun `he` (matching `OAV`), while `ODV` clarifies `God` in light of v. 27’s citation of Ps 8:6; documented in the verse’s note.
- **`1CO 15:44–45` (`ψυχικόν` / `πνευματικόν` / `πνεῦμα ζῳοποιοῦν`):** `OLV` retains lowercase `life-giving spirit` parallel to `living soul` while `ODV` highlights `Spirit-animated` / `life-giving Spirit`, explicitly justified in the exegetical notes.
- **`1CO 15:49` (`φορέσωμεν`):** Both tiers preserve the hortatory subjunctive `let us also bear` backed by SR-GNT and the majority of early witnesses (𝔓⁴⁶, ℵ, A, C, D, F, G, 33, 1739, 𝔐).
- **`1CO 15:52` (`we who are alive`):** Contextual dynamic clarity accurately distinguishing `ἡμεῖς` from `οἱ νεκροί` in the immediately preceding clause (echoing v. 51).
- **`1CO 16:23–24` (Closing Benediction):** Retains `Christ` in v. 23 and `Amen.` in v. 24 in agreement with SR-GNT, with Alexandrian variants documented in the notes.

---

## Verification Gates

| Chapter | `export_nt.audit_chapter` Errors | `export_nt.audit_chapter` Warnings | Hard-Gate Errors |
| --- | ---: | ---: | ---: |
| `1CO 09` | 0 | 0 | 0 |
| `1CO 10` | 0 | 0 | 0 |
| `1CO 11` | 0 | 0 | 0 |
| `1CO 12` | 0 | 0 | 0 |
| `1CO 13` | 0 | 0 | 0 |
| `1CO 14` | 0 | 0 | 0 |
| `1CO 15` | 0 | 0 | 0 |
| `1CO 16` | 0 | 0 | 0 |
| **Total** | **0** | **0** | **0** |

- Hard-gate scan (`OLV`/`ODV`): zero single `[...]`, zero straight ASCII quotes, 100% balanced curly quotes (`‘ ’` / `“ ”`), zero ASCII papyrus sigla, zero stray markdown italics, zero double spaces, valid JSON.
