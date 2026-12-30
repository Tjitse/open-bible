# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — Hebrews 8–13 (`HEB` 8–13)

- **Auditor Model:** Gemini Helium (High)
- **Source Base:** SR-GNT (CC BY 4.0) vs. Robinson-Pierpont Byzantine Majority Text (Public Domain)
- **Charter & Glossary:** `CHARTER.md`, `data/nt/glossary_hebrews.json` (40 locked lemmas)
- **Scope:** 6 chapters (`HEB` 8–13), 174 verses (8: 13v, 9: 28v, 10: 39v, 11: 40v, 12: 29v, 13: 25v)
- **Finalized Outputs:** `translations/nt/HEB/ch_08.json` – `ch_13.json`

## 1. Automated Hard-Gate Verification Results

| Gate | Requirement | Result |
|---|---|---|
| JSON Validity & Schema | Exact top-level & verse keys + `auditor_model` | **PASS** (0 errors) |
| Verse Count Parity | Match `data/nt/HEB/ch_08..13.json` (174 verses) | **PASS** (174 / 174) |
| `byzantine_only` Flags | Exact match to source | **PASS** (0 mismatches) |
| Inline Single Brackets | 0 single `[...]` in `OLV` / `ODV` | **PASS** (0 found) |
| Straight ASCII Quotes | 0 `'` or `"` in any field including `exegetical_note` | **PASS** (0 found) |
| Curly Quote Balance | Balanced `‘ ’` primary & `“ ”` nested | **PASS** (0 errors across all tiers & notes) |
| Word Ratios vs. SR-GNT | Strictly `0.65x–2.85x` | **PASS** (`0.86x` min at 8:12 OAV – `2.50x` max at 9:16 OLV) |
| Manuscript Sigla Formatting | Superscript `𝔓⁴⁶`, `𝔓¹³`, `D²`; no lacunose `B` citations | **PASS** (0 unformatted; 0 bad `B` citations after 9:14) |
| Locked Glossary (`μονογενής`) | Zero `only begotten` in translation tiers | **PASS** (0 found) |

## 2. Mandatory Focus-Passage & Text-Critical Audit Matrix

| Passage | Audit Requirement | Verification |
|---|---|---|
| `HEB 8:8–12` | Jer 31:31–34 quotation, nested curly quotes, clean-room originality | **PASS** — Nested `‘ … “Know the Lord” … ’` balanced across all 3 tiers (`ODV`: `“Get to know the Lord”`); `OLV`/`ODV` rewritten to eliminate ESV/NRSV/NIV echoes and accurately render `συντελέσω` (‘bring to completion’ / ‘conclude’) and `ἵλεως ἔσομαι` (‘show mercy’). |
| `HEB 9:11` | SR-GNT `τῶν γενομένων ἀγαθῶν` vs. Byzantine `μελλόντων` | **PASS** — All 3 tiers render realized `γενομένων` (‘have come [to be]’); `OLV` rewritten for originality; `𝔓⁴⁶` & `D²` sigla normalized. |
| `HEB 9:14, 24, 26` | Codex Vaticanus (`B`) lacuna check | **FIXED** — Removed erroneous Codex `B` citations from 9:14 (`ἡμῶν`/`ὑμῶν`), 9:24, and 9:26. Codex `B` breaks off abruptly in 9:14 at `καθα[ριεῖ]`, before reaching the pronoun and before 9:14b–13:25. |
| `HEB 9:16–17` | `διαθήκη` legal pivot (`testament` / `will`) bridged with `covenant` | **PASS** — `OAV` (`testament`), `OLV` (`will and testament`), `ODV` (`will`); `9:16` `exegetical_note` explicitly bridges legal `διαθήκη` to `covenant` in vv. 15 and 18–20; ESV echoes eliminated. |
| `HEB 10:34` | SR-GNT `τοῖς δεσμίοις` vs. Byzantine `δεσμοῖς μου` + `ὕπαρξιν` | **FIXED** — All 3 tiers render `prisoners`/`those in prison`; corrected `OLV` `lasting inheritance` → `abiding possession` (`ὕπαρξιν` ≠ `κληρονομία`); clarified `𝔓⁴⁶` reads `δεσμοῖς` (without `μου`) and `A, D*, 33, 1739` attest `δεσμίοις`. |
| `HEB 11:1` | `ὑπόστασις` cross-linked to `1:3` & `3:14`; zero ESV/NIV echoes | **PASS** — `exegetical_note` cross-links `1:3` and `3:14`; `OAV` (`substance`), `OLV` (`substance ... decisive proof`), `ODV` (`present reality and guarantee ... living proof`). |
| `HEB 11:13` | Witness attribution accuracy for `προσδεξάμενοι` / `κομισάμενοι` / `λαβόντες` | **FIXED** — Separated SR-GNT `προσδεξάμενοι`, early Alexandrian `κομισάμενοι` (`𝔓⁴⁶, ℵ*`), and Byzantine `λαβόντες` (`A, D, 𝔐`). |
| `HEB 11:17` | Perfect `προσενήνοχεν` vs. conative imperfect `προσέφερεν` + `μονογενῆ` | **PASS** — `OAV` (`has-offered` / `was-offering` / `unique-one`); `OLV` (`offered up` / `was in the act of offering` / `one-and-only son`); `ODV` (`offered up` / `was ready to offer up` / `one and only son`). Zero `only begotten`. |
| `HEB 12:1–2` | `ἀρχηγός`, `τελειωτής`, `ὑπομονή`, stative perfect `κεκάθικεν`, comma note | **PASS** — `pioneer`, `perfecter`, `endurance`, `has-sat-down` / `remains seated` / `now sits forever`; documented SR-GNT vs. Byzantine comma placement around `διʼ ὑπομονῆς` (using U+02BC Greek elision `ʼ`). |
| `HEB 12:28` | `χάρις` idiomatic sense (`gratitude` / `thankfulness`) | **PASS** — `gratitude` (`OAV`/`OLV`), `thankfulness` (`ODV`); `OLV` rewritten away from ESV. |
| `HEB 13:20–21` | SR-GNT `ἐν παντὶ ἀγαθῷ` (no `ἔργῳ`) & `ἐν ἡμῖν` (note BYZ `ἐν ὑμῖν`) | **PASS** — All 3 tiers omit `ἔργῳ` and render first-person plural `in us` / `within us`; `OLV` rewritten to eliminate ESV echo; `𝔓⁴⁶` normalized. |
| `HEB 8–10, 11:9, 13:10` | Sanctuary terms (`σκηνή`, `τὰ ἅγια`, `Ἅγια`, `Ἅγια Ἁγίων`) | **PASS** — Strictly differentiated: outer room `Ἅγια` = `Holy Place` (9:2), inner room `Ἅγια Ἁγίων` = `Most Holy Place` / `Holy of Holies` (9:3), heavenly shrine `τὰ ἅγια` = `sanctuary` / `holy places`, wilderness/patriarchal `σκηνή` = `tent` / `tabernacle` (`tents` in 11:9). |
| `HEB 8:11; 10:19; 13:22–23` | `ἀδελφοί` locking (inclusive plural vs. singular) | **PASS** — `10:19` & `13:22`: `brothers` (`OAV`), `brothers and sisters` (`OLV`/`ODV`). `8:11` (Jer 31:34 singular parallel) & `13:23` (singular Timothy): `brother` across all 3 tiers. |

## 3. Substantive Line-by-Line Changes (Draft → Final)

Every field change beyond pure manuscript-sigla superscript normalization is itemized below:
**Total substantive field edits:** 80 | **Pure manuscript-sigla normalizations (`𝔓46→𝔓⁴⁶`, `𝔓13→𝔓¹³`, `D2→D²`):** 47


## Chapter 8

### `HEB 8:3` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV/NRSV echo ('For every high priest is appointed to offer gifts and sacrifices; therefore it is necessary for this... priest also to have something to offer').
- **Draft:** For every high priest is appointed to offer both gifts and sacrifices; therefore it is necessary for this high priest also to have something to offer.
- **Final:** Every high priest is appointed to offer both gifts and sacrifices; so it is necessary that this one too have something to offer.

### `HEB 8:5` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote Exod 25:40 quote to remove ESV/NIV echo ('See that you make everything according to the pattern shown you on the mountain') and removed ungrounded supplied 'God' (Greek: φησιν 'he says').
- **Draft:** They serve in a copy and shadow of the heavenly realities, just as Moses was divinely instructed when he was about to construct the tabernacle: ‘See to it,’ God says, ‘that you make everything according to the pattern shown to you on the mountain.’
- **Final:** They serve in a copy and shadow of the heavenly realities, just as Moses was divinely instructed when he was about to construct the tabernacle: ‘Take care,’ he says, ‘to make everything in keeping with the model revealed to you on the mountain.’

### `HEB 8:6` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote to remove ESV echo ('enacted on better promises') and replaced supplied 'Christ' with 'he' to match Greek; preserves locked mediator/better/covenant/promises.
- **Draft:** As it is, however, Christ has obtained a ministry that is far more excellent, inasmuch as he is also the mediator of a better covenant, which has been enacted on better promises.
- **Final:** As it now stands, however, he has obtained a ministry far more distinguished, just as he is the mediator of a better covenant, one established upon better promises.

### `HEB 8:8` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote Jer 31:31 citation to eliminate verbatim ESV echo ('Behold, the days are coming, declares the Lord, when I will establish a new covenant...'). 'Bring to completion' matches συντελέσω precisely.
- **Draft:** For finding fault with them, he says: ‘Behold, the days are coming, declares the Lord, when I will establish a new covenant with the house of Israel and with the house of Judah—
- **Final:** For finding fault with them, he says: ‘See, days are coming, says the Lord, when I will bring to completion a new covenant with the house of Israel and with the house of Judah—

### `HEB 8:8` — `dynamic` *(Clean-Room & Fidelity)*
- **Rationale:** Refreshed Jer 31:31 dynamic rendering; 'conclude' mirrors συντελέσω.
- **Draft:** Yet God found fault with the people and declared: ‘Look, the days are coming, says the Lord, when I will make a new covenant with the house of Israel and with the house of Judah.
- **Final:** Yet God found fault with the people and said: ‘Look, the time is coming, declares the Lord, when I will conclude a new covenant with the house of Israel and with the house of Judah.

### `HEB 8:9` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote Jer 31:32 to remove ESV/NRSV echo ('not like the covenant that I made with their fathers/ancestors on the day I took them by the hand to lead them out...'). Preserves κἀγὼ ἠμέλησα.
- **Draft:** not like the covenant that I made with their ancestors on the day I took them by the hand to lead them out of the land of Egypt; for they did not continue in my covenant, and so I turned away from them, declares the Lord.
- **Final:** not after the manner of the covenant I made with their ancestors on the day I grasped their hand to bring them out of the land of Egypt; because they did not remain steadfast in my covenant, I too disregarded them, says the Lord.

### `HEB 8:9` — `dynamic` *(Clean-Room)*
- **Rationale:** Refreshed Jer 31:32 dynamic flow away from ESV/NRSV phrasing.
- **Draft:** It will not be like the covenant I made with their ancestors on the day I took them by the hand to lead them out of Egypt. Because they did not remain faithful to my covenant, I turned away from them, says the Lord.
- **Final:** It will not resemble the covenant I made with their ancestors on the day I took hold of their hand to bring them out of Egypt. Because they refused to stay faithful to my covenant, I turned my attention away from them, says the Lord.

### `HEB 8:10` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote Jer 31:33 to eliminate ESV/NRSV echo while preserving Hebraic-Greek εἰς Θεόν / εἰς λαόν covenant formula.
- **Draft:** For this is the covenant that I will make with the house of Israel after those days, declares the Lord: I will put my laws into their minds and inscribe them upon their hearts; and I will be their God, and they shall be my people.
- **Final:** Because this is the covenant I will seal with the house of Israel after those days, says the Lord: I will set my laws inside their minds and engrave them upon their hearts; I will be God to them, and they shall be a people to me.

### `HEB 8:10` — `dynamic` *(Clean-Room)*
- **Rationale:** Refreshed Jer 31:33 dynamic phrasing.
- **Draft:** Instead, this is the covenant I will make with the house of Israel after those days, says the Lord: I will place my laws directly into their minds and write them onto their hearts. I will be their God, and they will be my people.
- **Final:** Instead, here is the covenant I will make with the house of Israel after those days, declares the Lord: I will set my laws deep within their minds and write them across their hearts. I will be their God, and they will belong to me as my people.

### `HEB 8:11` — `literary` *(Clean-Room)*
- **Rationale:** Rewrote Jer 31:34a to remove close ESV/NRSV echo ('from the least to the greatest') while keeping nested curly quotes balanced.
- **Draft:** And no longer shall each one teach his fellow citizen and each his brother, saying, “Know the Lord,” for all of them shall know me, from the least to the greatest.
- **Final:** No longer shall each instruct his fellow citizen or each his brother, saying, “Know the Lord,” for every one of them shall know me, from the smallest to the greatest among them.

### `HEB 8:12` — `literary` *(Clean-Room)*
- **Rationale:** Removed verbatim ESV/NIV/NRSV echo ('I will remember their sins no more').
- **Draft:** For I will be merciful toward their wrongdoings, and I will remember their sins no more.’
- **Final:** Because I will be merciful toward their wrongs, and their sins I will call to mind no longer.’

### `HEB 8:12` — `dynamic` *(Clean-Room & Fidelity)*
- **Rationale:** Mirrors ἵλεως ἔσομαι ('show mercy') accurately and freshly.
- **Draft:** For I will forgive their wicked deeds, and I will never again hold their sins in mind.’
- **Final:** For I will show mercy toward their wrongdoings, and I will never bring their sins to mind again.’

### `HEB 8:13` — `literary` *(Clean-Room)*
- **Rationale:** Polished closing clause away from 'vanishing away' (ESV/NRSV).
- **Draft:** In speaking of a ‘new’ covenant, he has declared the first one obsolete; and whatever is becoming obsolete and growing old is on the verge of vanishing away.
- **Final:** In speaking of a ‘new’ covenant, he has declared the first one obsolete; and whatever is becoming obsolete and growing old is close to disappearing.

## Chapter 9

### `HEB 9:1` — `analytical` *(Particle Restoration (OAV))*
- **Rationale:** Restored dropped inferential particle οὖν ('then') alongside μὲν ('indeed').
- **Draft:** Now indeed the first [covenant] had regulations of sacred-service and the earthly holy-place.
- **Final:** Now then indeed the first [covenant] had regulations of sacred-service and the earthly holy-place.

### `HEB 9:5` — `literary` *(Clean-Room)*
- **Rationale:** Removed verbatim ESV echo ('Of these things we cannot now speak in detail').
- **Draft:** Above the ark were the cherubim of glory overshadowing the mercy seat. Of these things we cannot now speak in detail.
- **Final:** Above the ark were the cherubim of glory overshadowing the mercy seat. We cannot pause just now to describe these things piece by piece.

### `HEB 9:11` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Rewrote to eliminate ESV echo while preserving SR-GNT τῶν γενομένων ἀγαθῶν and locked high priest / more perfect / tent.
- **Draft:** But when Christ appeared as high priest of the good things that have come, passing through the greater and more perfect tent—not made with hands, that is, not of this creation—
- **Final:** But Christ, arriving as high priest of the good things that have now come into being, passing through the greater and more perfect tent—not built by human hands, that is, not belonging to this created order—

### `HEB 9:12` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('entered once for all into the holy places, not by means of the blood of goats and calves but by means of his own blood') and smoothed syntax with v. 11.
- **Draft:** he entered once for all into the sanctuary—not through the blood of goats and calves, but through his own blood—having obtained eternal redemption.
- **Final:** entered the sanctuary once for all—not carrying the blood of goats and calves, but by his own blood—winning eternal redemption.

### `HEB 9:14` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim ESV echo ('offered himself without blemish to God, purify our conscience from dead works to serve the living God').
- **Draft:** how much more will the blood of Christ, who through the eternal Spirit offered himself without blemish to God, cleanse your conscience from dead works to worship the living God!
- **Final:** how much more will the blood of Christ—who through the eternal Spirit offered himself unblemished to God—cleanse your conscience from lifeless works to worship the living God!

### `HEB 9:14` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Corrected factual manuscript error: Codex B breaks off at καθα[ριεῖ] in 9:14 and does NOT attest ἡμῶν. Upgraded 𝔓46 → 𝔓⁴⁶ and standardized Byz → 𝔐.
- **Draft:** Shatters external ritual limits with a Trinitarian climax: Christ offered himself voluntarily as an unblemished victim (ἄμωμος, LXX sacrificial perfection, Exod 29:1; Lev 1:3) διὰ Πνεύματος αἰωνίου (‘through the eternal Spirit’—understood either of the Holy Spirit empowering his self-offering or of Christ’s own indestructible divine spirit). His blood achieves what animal blood never could (v. 9): cleansing συνείδησις (‘conscience’) from νεκρὰ ἔργα (‘dead works’, echoing 6:1) to render living worship (λατρεύειν) to Θεῷ ζῶντι (‘the living God’). Note SR-GNT reads second-person ὑμῶν (‘your conscience’, matching ℵ, A, D*, Byz), while some early witnesses (𝔓46, B) read first-person ἡμῶν (‘our conscience’).
- **Final:** Shatters external ritual limits with a Trinitarian climax: Christ offered himself voluntarily as an unblemished victim (ἄμωμος, LXX sacrificial perfection, Exod 29:1; Lev 1:3) διὰ Πνεύματος αἰωνίου (‘through the eternal Spirit’—understood either of the Holy Spirit empowering his self-offering or of Christ’s own indestructible divine spirit). His blood achieves what animal blood never could (v. 9): cleansing συνείδησις (‘conscience’) from νεκρὰ ἔργα (‘dead works’, echoing 6:1) to render living worship (λατρεύειν) to Θεῷ ζῶντι (‘the living God’). Note SR-GNT reads second-person ὑμῶν (‘your conscience’, matching ℵ, A, D*, 𝔐), while some early witnesses (e.g., 𝔓⁴⁶) read first-person ἡμῶν (‘our conscience’); Codex Vaticanus (B) breaks off abruptly in this verse at καθα[ριεῖ], before the pronoun.

### `HEB 9:15` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('Therefore he is the mediator of a new covenant, so that those who are called may receive the promised eternal inheritance').
- **Draft:** Therefore he is the mediator of a new covenant, so that those who are called may receive the promised eternal inheritance—now that a death has occurred to redeem them from the transgressions committed under the first covenant.
- **Final:** For this reason he is the mediator of a new covenant, so that those who have been called may receive the promise of the eternal inheritance, because a death has taken place to ransom them from the transgressions under the first covenant.

### `HEB 9:16` — `literary` *(Clean-Room & Legal Pivot)*
- **Rationale:** Removed ESV echo ('where a will is involved, the death of the one who made it must be established') and clarified 'will and testament'.
- **Draft:** For where there is a will, the death of the one who made it must be established.
- **Final:** For where there is a will and testament, the death of the one who drew it up must be established.

### `HEB 9:16` — `exegetical_note` *(Apparatus Clarity)*
- **Rationale:** Explicitly bridged διαθήκη legal pivot with 'covenant' in vv. 15 and 18–20 across all three tiers.
- **Draft:** Here and in v. 17, the author executes a brilliant Hellenistic legal pivot on the dual meaning of διαθήκη: everywhere else in Hebrews it translates Hebrew bĕrît (‘covenant’), but in standard Greek legal usage διαθήκη meant ‘last will and testament’—a natural bridge from κληρονομία (‘inheritance’) in v. 15! Forensic verb φέρεσθαι (‘be brought forward / legally established in court’) shows that an inheritance cannot pass until the testator’s (τοῦ διαθεμένου) death is certified.
- **Final:** Here and in v. 17, the author executes a brilliant Hellenistic legal pivot on the dual meaning of διαθήκη: everywhere else in Hebrews (including vv. 15 and 18–20) it translates Hebrew bĕrît (‘covenant’), but in standard Greek legal usage διαθήκη meant ‘last will and testament’—a natural bridge from κληρονομία (‘inheritance’) in v. 15! Forensic verb φέρεσθαι (‘be brought forward / legally established in court’) shows that an inheritance cannot pass until the testator’s (τοῦ διαθεμένου) death is certified. The glossary lock therefore shifts transparently from ‘covenant’ to ‘testament’ (OAV) / ‘will and testament’ (OLV) / ‘will’ (ODV) solely in vv. 16–17.

### `HEB 9:17` — `literary` *(Clean-Room & Legal Pivot)*
- **Rationale:** Removed close ESV echo ('For a will takes effect only at death, since it is not in force as long as the one who made it is alive').
- **Draft:** For a will takes effect only at death, since it is never in force while the one who made it is still alive.
- **Final:** For a will and testament is validated only upon death; it carries no force while its maker still lives.

### `HEB 9:18` — `literary` *(Clean-Room)*
- **Rationale:** Removed verbatim ESV echo ('Therefore not even the first covenant was inaugurated without blood').
- **Draft:** Therefore not even the first covenant was inaugurated without blood.
- **Final:** Hence not even the first covenant was put into force apart from blood.

### `HEB 9:20` — `literary` *(Clean-Room)*
- **Rationale:** Polished away from ESV 'commanded for you'.
- **Draft:** saying, ‘This is the blood of the covenant that God has commanded for you.’
- **Final:** saying, ‘This is the blood of the covenant that God ordained for you.’

### `HEB 9:22` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed verbatim ESV/NRSV echo ('without the shedding of blood there is no forgiveness'); exact to αἱματεκχυσία and οὐ γίνεται ἄφεσις.
- **Draft:** And according to the law, nearly everything is cleansed with blood, and apart from the shedding of blood there is no forgiveness.
- **Final:** And under the law almost everything is cleansed by blood; apart from blood poured out, there comes no forgiveness.

### `HEB 9:24` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Removed erroneous Codex B citation (B is lacunose after Heb 9:14!) and upgraded 𝔓46 → 𝔓⁴⁶.
- **Draft:** Rare adjective ἀντίτυπα (‘earthly counterparts/replicas’, corresponding to heaven’s archetypal τύπος in 8:5) contrasts the hand-made earthly sanctuary (χειροποίητα ἅγια) with αὐτὸν τὸν οὐρανόν (‘heaven itself’). Forensic verb ἐμφανισθῆναι (‘appear officially before a court or sovereign’) τῷ προσώπῳ τοῦ Θεοῦ (‘before the face of God’) portrays Christ’s triumphant, permanent advocacy ὑπὲρ ἡμῶν (‘on our behalf’). Text-critical note: SR-GNT orders εἰσῆλθεν ἅγια Χριστός (anarthrous, 𝔓46, ℵ, A, B, C, D*); the Byzantine Majority Text orders ἅγια εἰσῆλθεν ὁ χριστός.
- **Final:** Rare adjective ἀντίτυπα (‘earthly counterparts/replicas’, corresponding to heaven’s archetypal τύπος in 8:5) contrasts the hand-made earthly sanctuary (χειροποίητα ἅγια) with αὐτὸν τὸν οὐρανόν (‘heaven itself’). Forensic verb ἐμφανισθῆναι (‘appear officially before a court or sovereign’) τῷ προσώπῳ τοῦ Θεοῦ (‘before the face of God’) portrays Christ’s triumphant, permanent advocacy ὑπὲρ ἡμῶν (‘on our behalf’). Text-critical note: SR-GNT orders εἰσῆλθεν ἅγια Χριστός (anarthrous, 𝔓⁴⁶, ℵ, A, C, D*); the Byzantine Majority Text orders ἅγια εἰσῆλθεν ὁ χριστός.

### `HEB 9:26` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Removed erroneous Codex B citation (B is lacunose after Heb 9:14!) and upgraded 𝔓46 → 𝔓⁴⁶.
- **Draft:** Reductio ad absurdum (imperfect ἔδει, ‘he would have had to suffer repeatedly’ from creation’s dawn) yields the triumphant climax Νυνὶ δὲ (‘But as it now is!’): ἅπαξ (‘once’, locked glossary) ἐπὶ συντελείᾳ τῶν αἰώνων (‘at the climax/consummation of the ages’), Christ πεφανέρωται (perfect passive, ‘has been manifested with abiding effect’) εἰς ἀθέτησιν ἁμαρτίας (‘for the complete annulment/removal of sin’, echoing 7:18) through his own sacrifice. Text-critical note: SR-GNT reads intensive Νυνί (𝔓46, ℵ, A, B, C, D); the Byzantine Majority Text reads νῦν.
- **Final:** Reductio ad absurdum (imperfect ἔδει, ‘he would have had to suffer repeatedly’ from creation’s dawn) yields the triumphant climax Νυνὶ δὲ (‘But as it now is!’): ἅπαξ (‘once’, locked glossary) ἐπὶ συντελείᾳ τῶν αἰώνων (‘at the climax/consummation of the ages’), Christ πεφανέρωται (perfect passive, ‘has been manifested with abiding effect’) εἰς ἀθέτησιν ἁμαρτίας (‘for the complete annulment/removal of sin’, echoing 7:18) through his own sacrifice. Text-critical note: SR-GNT reads intensive Νυνί (𝔓⁴⁶, ℵ, A, C, D); the Byzantine Majority Text reads νῦν.

### `HEB 9:28` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo; reflects passive ὀφθήσεται ('will be seen / appear') vividly while preserving locked salvation.
- **Draft:** so Christ, having been offered once to bear the sins of many, will appear a second time—apart from sin—to bring salvation to those who eagerly await him.
- **Final:** so too Christ, once offered up to carry the sins of many, will be seen a second time—free of sin—by those who earnestly watch for him, bringing salvation.

## Chapter 10

### `HEB 10:1` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo ('For since the law has but a shadow of the good things to come...') and preserved the Greek anacoluthon (singular ὁ νόμος ... plural δύνανται 'they can never').
- **Draft:** For since the law holds only a shadow of the good things to come—not the true form of the realities themselves—it can never, by the same sacrifices offered year after year continually, make perfect those who draw near.
- **Final:** For the law possesses only a shadow of the coming good things, not the very substance and likeness of the realities; with the same sacrifices offered year after year without ceasing, they can never make perfect those who draw near.

### `HEB 10:4` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV/NRSV echo ('For it is impossible for the blood of bulls and goats to take away sins').
- **Draft:** For it is impossible for the blood of bulls and goats to take away sins.
- **Final:** For the blood of bulls and goats can never possibly sweep away sins.

### `HEB 10:12` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Added verified 𝔓⁴⁶ attestation for οὗτος.
- **Draft:** SR-GNT reads emphatic demonstrative Οὗτος δέ (‘But this one’, ℵ, A, C, D*, 33, 1739), contrasting directly with πᾶς μὲν ἱερεύς (v. 11), while the Byzantine Majority Text reads αὐτὸς δέ (‘But he’). Aorist participle προσενέγκας (‘having offered once’) and aorist ἐκάθισεν (‘sat down’, echoing Ps 110:1 / 109:1 LXX, cf. 1:3; 8:1) proclaim a finished priestly work. The phrase εἰς τὸ διηνεκές (‘for all time / perpetually’) can modify either the single sacrifice (as rendered here, matching v. 14) or the sitting down (‘sat down forever’).
- **Final:** SR-GNT reads emphatic demonstrative Οὗτος δέ (‘But this one’, 𝔓⁴⁶, ℵ, A, C, D*, 33, 1739), contrasting directly with πᾶς μὲν ἱερεύς (v. 11), while the Byzantine Majority Text reads αὐτὸς δέ (‘But he’). Aorist participle προσενέγκας (‘having offered once’) and aorist ἐκάθισεν (‘sat down’, echoing Ps 110:1 / 109:1 LXX, cf. 1:3; 8:1) proclaim a finished priestly work. The phrase εἰς τὸ διηνεκές (‘for all time / perpetually’) can modify either the single sacrifice (as rendered here, matching v. 14) or the sitting down (‘sat down forever’).

### `HEB 10:14` — `literary` *(Clean-Room)*
- **Rationale:** Removed near-verbatim ESV echo ('For by a single offering he has perfected for all time those who are being sanctified'). Matches locked τελειόω ('bring to completion') and ἁγιάζω ('make holy').
- **Draft:** For by a single offering he has made perfect for all time those who are being sanctified.
- **Final:** For with one offering he has brought to completion for all time those who are being made holy.

### `HEB 10:19` — `literary` *(Clean-Room)*
- **Rationale:** Removed close NRSV/ESV echo ('since we have confidence to enter the holy places by the blood of Jesus').
- **Draft:** Therefore, brothers and sisters, since we have boldness to enter the sanctuary by the blood of Jesus,
- **Final:** Having, then, brothers and sisters, bold freedom to enter the sanctuary by the blood of Jesus,

### `HEB 10:20` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV/NIV echo and preserved exact apposition of τοῦτʼ ἔστιν τῆς σαρκὸς αὐτοῦ with the curtain.
- **Draft:** by the fresh and living way that he opened for us through the curtain—that is, through his flesh—
- **Final:** along the fresh and living path he inaugurated for us through the curtain—that is, his own flesh—

### `HEB 10:22` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim ESV echo ('with a true heart in full assurance of faith, with our hearts sprinkled clean from an evil conscience and our bodies washed with pure water').
- **Draft:** let us draw near with a sincere heart in full assurance of faith, our hearts sprinkled clean from an evil conscience and our bodies washed with pure water.
- **Final:** let us draw near with an honest heart in the full certainty of faith, having our hearts sprinkled clean from a guilty conscience and our bodies bathed in pure water.

### `HEB 10:23` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim ESV/NRSV echo ('Let us hold fast the confession of our hope without wavering, for he who promised is faithful'). 'Trustworthy' matches locked πιστός.
- **Draft:** Let us hold fast without wavering to the confession of our hope, for he who promised is faithful.
- **Final:** Let us grip firmly the confession of our hope without bending, because the One who promised is trustworthy.

### `HEB 10:25` — `literary` *(Clean-Room)*
- **Rationale:** Broke verbatim ESV/NRSV tail ('all the more as you see the Day drawing near').
- **Draft:** not abandoning our assembling together, as is the habit of some, but encouraging one another—and all the more as you see the Day drawing near.
- **Final:** not abandoning our assembling together, as is the habit of some, but encouraging one another—and the more earnestly as you watch the Day drawing near.

### `HEB 10:26` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim ESV echo ('For if we go on sinning deliberately after receiving the knowledge of the truth, there no longer remains a sacrifice for sins').
- **Draft:** For if we go on sinning deliberately after receiving the full knowledge of the truth, there no longer remains a sacrifice for sins,
- **Final:** For if we keep on sinning willfully after coming to know the truth, no further sacrifice for sins remains,

### `HEB 10:27` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Refreshed away from ESV 'fury of fire that will consume the adversaries' and mirrors ζῆλος accurately.
- **Draft:** but only a fearful expectation of judgment and ‘a raging fire that is about to consume the adversaries.’
- **Final:** but only a fearful expectation of judgment and ‘a zealous fire poised to devour the adversaries.’

### `HEB 10:28` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated close ESV echo ('Anyone who has set aside the law of Moses dies without mercy on the evidence of two or three witnesses').
- **Draft:** Anyone who has set aside the law of Moses dies without mercy on the testimony of two or three witnesses.
- **Final:** Rejecting the law of Moses, a person dies without mercy upon the word of two or three witnesses.

### `HEB 10:34` — `literary` *(Lexical Precision)*
- **Rationale:** Corrected 'lasting inheritance' → 'abiding possession' (Greek ὕπαρξιν = possession/property, distinct from κληρονομία = inheritance).
- **Draft:** For you showed compassion to those in prison, and you accepted with joy the confiscation of your belongings, knowing that you yourselves possess a better and lasting inheritance.
- **Final:** For you showed compassion to those in prison, and you accepted with joy the confiscation of your belongings, knowing that you yourselves possess a better and abiding possession.

### `HEB 10:34` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Corrected 10:34 witness list: documented 𝔓⁴⁶ reading δεσμοῖς without μου and removed uncertain 𝔓13 citation for δεσμίοις. Upgraded 𝔓46 → 𝔓⁴⁶.
- **Draft:** Contains two notable textual divergences between SR-GNT and the Byzantine Majority Text: (1) SR-GNT reads τοῖς δεσμίοις (‘with the prisoners’, 𝔓13, A, D*, 33, 1739), whereas the Byzantine Majority Text reads τοῖς δεσμοῖς μου (‘with my chains’, aligning with Pauline authorship traditions); (2) SR-GNT reads ἑαυτοὺς κρείσσονα ὕπαρξιν καὶ μένουσαν (‘yourselves to have a better and abiding possession’, 𝔓46, ℵ, A, 33, 1739), while Byzantine reads dative ἑαυτοῖς, Attic spelling κρείττονα, and adds ἐν οὐρανοῖς (‘in heaven’). Note Koine spelling κρείσσονα (one of 2× alongside 11× κρείττων in the thirteen-fold ‘better’ motif of Hebrews) and the vivid contrast between confiscated τῶν ὑπαρχόντων (‘earthly property’) and abiding ὕπαρξιν (‘true substance/estate’).
- **Final:** Contains two notable textual divergences between SR-GNT and the Byzantine Majority Text: (1) SR-GNT reads τοῖς δεσμίοις (‘with the prisoners’, A, D*, 33, 1739), whereas the Byzantine Majority Text reads τοῖς δεσμοῖς μου (‘with my chains’, aligning with Pauline authorship traditions; notably, 𝔓⁴⁶ reads τοῖς δεσμοῖς without μου—an early slip that helps explain how later scribes supplied μου); (2) SR-GNT reads ἑαυτοὺς κρείσσονα ὕπαρξιν καὶ μένουσαν (‘yourselves to have a better and abiding possession’, 𝔓⁴⁶, ℵ, A, 33, 1739), while Byzantine reads dative ἑαυτοῖς, Attic spelling κρείττονα, and adds ἐν οὐρανοῖς (‘in heaven’). Note Koine spelling κρείσσονα (one of 2× alongside 11× κρείττων in the thirteen-fold ‘better’ motif of Hebrews) and the vivid contrast between confiscated τῶν ὑπαρχόντων (‘earthly property’) and abiding ὕπαρξιν (‘true substance/estate’).

### `HEB 10:35` — `literary` *(Clean-Room & Glossary)*
- **Rationale:** Removed ESV/NIV echo ('Do not throw away... your confidence... great reward') and locked παρρησία as 'boldness'.
- **Draft:** Do not throw away, then, this confidence of yours; it carries a great reward.
- **Final:** Therefore never discard your boldness, for it holds a vast reward.

### `HEB 10:36` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed near-verbatim ESV echo ('For you have need of endurance, so that when you have done the will of God you may receive what is promised') and mirrored κομίσησθε ('carry off').
- **Draft:** For you have need of endurance, so that when you have done the will of God you may receive what was promised.
- **Final:** You have need of endurance, so that once you have carried out God’s will, you may carry off the promise.

### `HEB 10:39` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim NIV/ESV echo ('shrink back and are destroyed/perish... preserve their souls').
- **Draft:** Yet we do not belong to those who shrink back and perish, but to those who have faith and preserve their souls.
- **Final:** Yet we are not of the spirit that shrinks back into ruin, but of faith that keeps the soul safe.

## Chapter 11

### `HEB 11:3` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated close ESV echo ('what is seen was not made out of things that are visible').
- **Draft:** By faith we perceive that the universe was framed by the spoken word of God, so that what is seen did not come into being out of things that appear.
- **Final:** By faith we perceive that the universe was framed by the spoken word of God, so that the visible world did not arise out of anything that appears.

### `HEB 11:6` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Eliminated near-verbatim ESV/NIV echo ('And without faith it is impossible to please him, for whoever would draw near to God must believe that he exists and that he rewards those who seek him').
- **Draft:** And without faith it is impossible to please him, for whoever draws near to God must believe that he exists and that he rewards those who earnestly seek him.
- **Final:** Apart from faith it is impossible to please God; for anyone who draws near to him must trust that he truly is, and that he proves a rewarder to those who search for him.

### `HEB 11:8` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated near-verbatim ESV echo ('obeyed when he was called to go out to a place that he was to receive as an inheritance. And he went out, not knowing where he was going').
- **Draft:** By faith Abraham obeyed when he was called to set out for a place that he was to receive as an inheritance; and he went out, not knowing where he was going.
- **Final:** By faith Abraham, upon being called, obeyed by setting out for a land he was destined to receive as an inheritance—stepping forth without knowing where his road would lead.

### `HEB 11:10` — `literary` *(Clean-Room)*
- **Rationale:** Replaced NIV echo 'whose architect and builder is God' with 'whose designer and maker is God'.
- **Draft:** for he was looking forward to the city that has true foundations, whose architect and builder is God.
- **Final:** for he was looking forward to the city that has true foundations, whose designer and maker is God.

### `HEB 11:13` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated close ESV/NRSV echo ('without having received the things promised... greeted them from afar... strangers and exiles on the earth').
- **Draft:** All these died in faith without having received the things promised; instead, they saw them from afar and welcomed them, confessing that they were strangers and exiles upon the earth.
- **Final:** In faith all these died without yet receiving the promises; from a great distance they sighted them and hailed them, owning themselves strangers and sojourners on the earth.

### `HEB 11:13` — `exegetical_note` *(Text-Critical Accuracy)*
- **Rationale:** Fixed conflated witness attribution: separated SR-GNT προσδεξάμενοι, Alexandrian κομισάμενοι (𝔓⁴⁶, ℵ*), and Byzantine λαβόντες (A, D, 𝔐).
- **Draft:** Pauses the chronicle for a lyrical reflection (vv. 13–16). Κατὰ πίστιν (‘in keeping with / in the sphere of faith’) underscores that death did not defeat their trust. SR-GNT reads μὴ προσδεξάμενοι (‘not having received/welcomed into possession’, ℵ*, P), whereas the Byzantine Majority Text reads μὴ λαβόντες (‘not having received’, matching 𝔓46/A/D κομισάμενοι or λαβόντες). Aorist participle ἀσπασάμενοι (‘having greeted/hailed’, like sailors saluting a distant coastline) pairs with Gen 23:4 LXX / Ps 39:12 LXX (ξένοι καὶ παρεπίδημοι, ‘strangers and temporary residents’, cf. 1 Pet 2:11).
- **Final:** Pauses the chronicle for a lyrical reflection (vv. 13–16). Κατὰ πίστιν (‘in keeping with / in the sphere of faith’) underscores that death did not defeat their trust. SR-GNT reads μὴ προσδεξάμενοι (‘not having received/welcomed into possession’); the primary early Alexandrian reading in 𝔓⁴⁶ and ℵ* is μὴ κομισάμενοι (‘not having obtained’, echoing v. 39), whereas the Byzantine Majority Text (with A, D, 𝔐) reads μὴ λαβόντες (‘not having received’). Aorist participle ἀσπασάμενοι (‘having greeted/hailed’, like sailors saluting a distant coastline) pairs with Gen 23:4 LXX / Ps 39:12 LXX (ξένοι καὶ παρεπίδημοι, ‘strangers and temporary residents’, cf. 1 Pet 2:11).

### `HEB 11:14` — `literary` *(Clean-Room)*
- **Rationale:** Removed ESV echo ('make it clear that they are seeking a homeland').
- **Draft:** For those who speak this way make plain that they are seeking a homeland.
- **Final:** Whoever speaks like this declares openly that a homeland is still their quest.

### `HEB 11:16` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed near-verbatim ESV echo ('they desire a better country, that is, a heavenly one. Therefore God is not ashamed to be called their God, for he has prepared for them a city'). Vividly reflects middle ὀρέγονται.
- **Draft:** Instead, they long for a better homeland—that is, a heavenly one. Therefore God is not ashamed to be called their God, for he has prepared a city for them.
- **Final:** As it is, they stretch out toward a better homeland—a heavenly one. Hence God feels no shame at being named their God, for he has made ready a city for them.

### `HEB 11:26` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('considered the reproach of Christ greater wealth than the treasures of Egypt').
- **Draft:** counting the reproach of Christ greater wealth than the treasures of Egypt, for he kept his gaze fixed on the reward.
- **Final:** judging the disgrace of Christ richer treasure than all the wealth of Egypt, because he kept his eyes fixed upon the reward.

### `HEB 11:35` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo and rendered ἐτυμπανίσθησαν vividly ('beaten on the rack').
- **Draft:** Women received back their dead by resurrection. Yet others were tortured, refusing to accept release, so that they might gain a better resurrection.
- **Final:** Women welcomed back their dead through resurrection; others were beaten on the rack, refusing release, that they might lay hold of a better resurrection.

### `HEB 11:40` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo ('since God had provided something better for us, that apart from us they should not be made perfect'); honors προβλεψαμένου ('foreseen').
- **Draft:** since God had provided something better for us, so that apart from us they should not be made perfect.
- **Final:** because God had foreseen something better for us, so that they would not reach perfection apart from us.

## Chapter 12

### `HEB 12:1` — `exegetical_note` *(Apparatus Clarity)*
- **Rationale:** Documented SR-GNT vs. Byzantine comma placement around διʼ ὑπομονῆς.
- **Draft:** Strong inferential conjunction Τοιγαροῦν (‘consequently therefore’, only here and 1 Thess 4:8 in the NT) applies the entire Chapter 11 gallery directly to the congregation as a stadium footrace (ἀγῶνα, ‘athletic contest/race’). Notice the subtle wordplay between περικείμενον (‘lying/encircling around us’, like a dense crowd or νέφος ‘cloud’ of witnesses—those who testified to faith in ch. 11!) and NT hapax εὐπερίστατον (‘easily standing around / tightly wrapping/entangling’, like a runner’s trailing robe). Paired with ὄγκον (NT hapax: ‘excess bulk, weight, encumbrance’) and locked ὑπομονῆς (‘endurance/perseverance’, cf. 10:36).
- **Final:** Strong inferential conjunction Τοιγαροῦν (‘consequently therefore’, only here and 1 Thess 4:8 in the NT) applies the entire Chapter 11 gallery directly to the congregation as a stadium footrace (ἀγῶνα, ‘athletic contest/race’). Notice the subtle wordplay between περικείμενον (‘lying/encircling around us’, like a dense crowd or νέφος ‘cloud’ of witnesses—those who testified to faith in ch. 11!) and NT hapax εὐπερίστατον (‘easily standing around / tightly wrapping/entangling’, like a runner’s trailing robe). Paired with ὄγκον (NT hapax: ‘excess bulk, weight, encumbrance’) and locked ὑπομονῆς (‘endurance/perseverance’, cf. 10:36). Minor punctuation note: SR-GNT places the comma after διʼ ὑπομονῆς, whereas the Byzantine Majority Text places it before, explicitly linking διʼ ὑπομονῆς with τρέχωμεν (‘let us run with endurance’), which all three tiers follow for clarity.

### `HEB 12:3` — `literary` *(Clean-Room)*
- **Rationale:** Polished away from ESV echo ('grow weary and lose heart').
- **Draft:** For ponder carefully him who has endured such hostility from sinners against themselves, so that you may not grow weary and lose heart in your souls.
- **Final:** For ponder carefully him who has endured such hostility from sinners against themselves, so that you do not tire out or falter in your souls.

### `HEB 12:4` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Eliminated verbatim ESV/NIV echo ('to the point of shedding blood') and removed ungrounded 'shedding' (Greek: μέχρις αἵματος).
- **Draft:** In your struggle against sin, you have not yet resisted to the point of shedding blood,
- **Final:** In contending against sin, you have not yet resisted as far as blood.

### `HEB 12:4` — `dynamic` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV/NIV echo ('to the point of shedding blood').
- **Draft:** In your struggle against sin, you have not yet resisted to the point of shedding blood.
- **Final:** In your battle against sin, your resistance has not yet cost you your blood.

### `HEB 12:11` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('yields the peaceful fruit of righteousness to those who have been trained by it').
- **Draft:** Now no discipline seems joyful at the moment, but painful; yet afterward it yields the peaceful fruit of righteousness to those who have been trained by it.
- **Final:** No discipline feels like joy while it lasts, only grief; yet in time it ripens a peaceful harvest of righteousness for those trained through it.

### `HEB 12:14` — `literary` *(Clean-Room)*
- **Rationale:** Polished away from verbatim ESV/NRSV echo ('without which no one will see the Lord').
- **Draft:** Pursue peace with everyone, and the holiness without which no one will see the Lord.
- **Final:** Pursue peace with all, and that holiness apart from which no one shall behold the Lord.

### `HEB 12:24` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo ('sprinkled blood that speaks a better word than the blood of Abel') and omitted ungrounded 'word' (Greek: κρεῖττον).
- **Draft:** and to Jesus, the mediator of a new covenant, and to the sprinkled blood that speaks a better word than Abel.
- **Final:** and to Jesus, mediator of a new covenant, and to blood of sprinkling that speaks something better than Abel.

### `HEB 12:25` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('See that you do not refuse him who is speaking. For if they did not escape when they refused him who warned them on earth, much less will we escape...').
- **Draft:** See to it that you do not refuse him who is speaking. For if they did not escape when they refused him who warned them on earth, much less shall we escape if we turn away from him who speaks from the heavens.
- **Final:** Take care not to refuse the One who speaks. For if those at Sinai failed to escape when they refused the one who warned them on earth, how much less shall we escape if we turn our backs on the One speaking from heaven?

### `HEB 12:27` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('This phrase, ‘Yet once more,’ indicates the removal of things that are shaken... so that what cannot be shaken may remain').
- **Draft:** This phrase, ‘Yet once more,’ indicates the removal of what can be shaken—that is, created things—so that what cannot be shaken may remain.
- **Final:** Those words, ‘Yet once more,’ signal the removal of all that is shaken—all created things—so that what stands unshaken may abide.

### `HEB 12:28` — `literary` *(Clean-Room & Glossary)*
- **Rationale:** Removed close ESV echo ('receiving a kingdom that cannot be shaken, let us be grateful, and so offer acceptable worship to God with reverence and awe') while locking χάριν = gratitude and λατρεύωμεν = worship.
- **Draft:** Therefore, since we are receiving a kingdom that cannot be shaken, let us be grateful, and so offer acceptable worship to God with reverence and awe;
- **Final:** Therefore, receiving an unshakable kingdom, let us hold gratitude in our hearts, through which we may worship God acceptably, in reverence and awe;

## Chapter 13

### `HEB 13:1` — `literary` *(Clean-Room & Echo)*
- **Rationale:** Changed 'continue' (ESV verbatim) to 'abide', echoing 12:27 'abide' (μενέτω).
- **Draft:** Let brotherly love continue.
- **Final:** Let brotherly love abide.

### `HEB 13:2` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('Do not neglect hospitality to strangers, for... entertained angels').
- **Draft:** Do not neglect hospitality to strangers, for through it some have unknowingly entertained angels.
- **Final:** Never forget to welcome strangers, for by doing so some have hosted angels without knowing it.

### `HEB 13:3` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('Remember those in prison... and those who are mistreated, since you also are in the body').
- **Draft:** Remember those in prison as though you were bound in chains with them, and those who are mistreated, since you yourselves are also in the body.
- **Final:** Hold the prisoners in mind as though bound alongside them, and those enduring abuse as sharing the same mortal body yourselves.

### `HEB 13:5` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed verbatim NIV/ESV echo ('Never will I leave you, and never will I forsake you'); captures quintuple Greek negation.
- **Draft:** Keep your way of life free from the love of money, and be content with what you have; for he himself has declared, ‘Never will I leave you, and never will I forsake you.’
- **Final:** Keep your way of life free from the love of money, and be content with what you have; for he himself has declared, ‘By no means will I release you, nor will I ever abandon you.’

### `HEB 13:7` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV echo ('Remember your leaders, those who spoke the word of God to you; consider the outcome of their way of life, and imitate their faith').
- **Draft:** Remember your leaders, those who spoke the word of God to you; consider the outcome of their way of life, and imitate their faith.
- **Final:** Keep your leaders in memory—those who declared God’s word to you. Weigh closely how their lives concluded, and imitate their faith.

### `HEB 13:9` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Removed close ESV echo and mirrored SR-GNT present participle οἱ περιπατοῦντες ('who live by them').
- **Draft:** Do not be carried away by varied and strange teachings; for it is good for the heart to be strengthened by grace, not by foods, which have never benefited those who lived by them.
- **Final:** Let no varied and foreign teachings sweep you off course; it is well for the heart to be fortified by grace, not by foods, which have brought no benefit to those who live by them.

### `HEB 13:11` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV echo ('For the bodies of those animals whose blood is brought into the sanctuary by the high priest as a sin offering are burned outside the camp').
- **Draft:** For the bodies of those animals whose blood is brought into the sanctuary by the high priest as a sin offering are burned outside the camp.
- **Final:** For whenever the high priest brings animal blood into the sanctuary concerning sin, those animals’ carcasses are burned outside the camp.

### `HEB 13:13` — `literary` *(Clean-Room)*
- **Rationale:** Removed close ESV echo ('Let us therefore go out to him outside the camp, bearing the reproach he endured').
- **Draft:** Let us therefore go out to him outside the camp, bearing the reproach he endured.
- **Final:** Accordingly, let us step out to him beyond the camp, bearing his reproach.

### `HEB 13:14` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV echo ('For here we have no lasting city, but we seek the city that is to come').
- **Draft:** For here we have no lasting city, but we seek the city that is to come.
- **Final:** For we possess no abiding city here; we press on in search of the city yet to come.

### `HEB 13:15` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV echo ('Through him, then, let us continually offer up a sacrifice of praise to God—that is, the fruit of lips that acknowledge his name').
- **Draft:** Through him, then, let us continually offer up a sacrifice of praise to God—that is, the fruit of lips that acknowledge his name.
- **Final:** Through him, then, let us lift up a continual sacrifice of praise to God—the fruit of lips that confess his name.

### `HEB 13:16` — `literary` *(Clean-Room)*
- **Rationale:** Eliminated verbatim ESV echo ('And do not neglect to do good and to share what you have, for with such sacrifices God is well pleased').
- **Draft:** And do not neglect to do good and to share what you have, for with such sacrifices God is well pleased.
- **Final:** Do not forget kindness and generous sharing, for sacrifices like these delight God.

### `HEB 13:20` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Polished cadence; preserves ὁ ἀναγαγών ('led up'), blood, eternal, covenant.
- **Draft:** Now may the God of peace—who brought up from the dead the great Shepherd of the sheep by the blood of the eternal covenant, our Lord Jesus—
- **Final:** Now may the God of peace—who led our Lord Jesus, the great Shepherd of the sheep, up from the dead by the blood of the eternal covenant—

### `HEB 13:21` — `literary` *(Clean-Room & Fidelity)*
- **Rationale:** Eliminated close ESV echo ('equip you with everything good so that you may do his will, working in us what is pleasing in his sight through Jesus Christ, to whom be the glory forever and ever'). Honors SR-GNT ἐν παντὶ ἀγαθῷ (no ἔργῳ) and ἐν ἡμῖν.
- **Draft:** equip you with everything good so that you may do his will, working in us what is well-pleasing in his sight through Jesus Christ, to whom be the glory forever and ever. Amen.
- **Final:** fit you completely in every good thing to carry out his will, working within us whatever delights him through Jesus Christ—to whom be the glory unto the ages of ages. Amen.

## 4. Pure Manuscript-Sigla Normalizations

The following `exegetical_note` entries received only typographic superscript normalization (`𝔓46` → `𝔓⁴⁶`, `𝔓13` → `𝔓¹³`, `D2` → `D²`) with no wording change:

`8:2` (`exegetical_note`), `8:4` (`exegetical_note`), `8:11` (`exegetical_note`), `8:12` (`exegetical_note`), `9:1` (`exegetical_note`), `9:9` (`exegetical_note`), `9:10` (`exegetical_note`), `9:11` (`exegetical_note`), `9:13` (`exegetical_note`), `10:8` (`exegetical_note`), `10:9` (`exegetical_note`), `10:10` (`exegetical_note`), `10:15` (`exegetical_note`), `10:16` (`exegetical_note`), `10:17` (`exegetical_note`), `10:22` (`exegetical_note`), `10:30` (`exegetical_note`), `10:37` (`exegetical_note`), `10:38` (`exegetical_note`), `11:3` (`exegetical_note`), `11:4` (`exegetical_note`), `11:5` (`exegetical_note`), `11:8` (`exegetical_note`), `11:11` (`exegetical_note`), `11:15` (`exegetical_note`), `11:20` (`exegetical_note`), `11:29` (`exegetical_note`), `11:30` (`exegetical_note`), `11:32` (`exegetical_note`), `11:37` (`exegetical_note`), `12:3` (`exegetical_note`), `12:7` (`exegetical_note`), `12:13` (`exegetical_note`), `12:15` (`exegetical_note`), `12:16` (`exegetical_note`), `12:18` (`exegetical_note`), `12:22` (`exegetical_note`), `12:25` (`exegetical_note`), `12:26` (`exegetical_note`), `12:28` (`exegetical_note`), `13:4` (`exegetical_note`), `13:5` (`exegetical_note`), `13:8` (`exegetical_note`), `13:9` (`exegetical_note`), `13:18` (`exegetical_note`), `13:21` (`exegetical_note`), `13:23` (`exegetical_note`)

## 5. Notes on Unmentioned Minor Source Diffs & Correlatives

- **Pure elision/punctuation SR-GNT vs. Byzantine diffs intentionally left unannotated in notes:** `10:20`, `11:16`, `11:31`, `12:5`, `12:11`, `12:21` (`οὕτω` vs `οὕτως`), `13:15` (all orthographic `ʼ`/`’` or comma variations with zero lexical impact). `12:1` comma placement around `διʼ ὑπομονῆς` was explicitly added to the note.
- **`OAV` particle check `10:33`:** Correlative `τοῦτο μὲν ... τοῦτο δέ` rendered idiomatically as `partly ... and partly` (no meaning dropped).
- **All 40 locked Hebrews glossary lemmas** (checked across all occurrences in chs. 8–13) remain fully harmonized across `OAV`, `OLV`, and `ODV`.
