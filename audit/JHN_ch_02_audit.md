# Pass 2 Adversarial Exegetical & Clean-Room Audit Log — John Chapter 2

- **Book / Chapter:** Gospel of John (`JHN`), Chapter 2 (25 verses, 430 SR-GNT tokens)
- **Draft Audited:** `translations/nt/JHN/drafts/ch_02.json` (`Gemini Carbon (Medium)`)
- **Finalized Output:** `translations/nt/JHN/ch_02.json`
- **Auditor:** `Gemini Helium (High)`
- **Date:** 2026-12-27
- **Standards:** SR-GNT token stream (`data/nt/JHN/ch_02.json`), `CHARTER.md`, `data/nt/JHN/glossary.json` (64 locked Johannine lemmas), `data/nt/JHN/major_variants_guide.json`

## Summary of Validation Checks
- **JSON & Schema:** Valid UTF-8 JSON; top-level keys `{book_code, chapter, translator_model, auditor_model, pericopes, verses}` preserved.
- **Verse Coverage:** 25 / 25 verses present; all `analytical`, `literary`, `dynamic`, and `exegetical_note` fields non-empty.
- **English-to-Greek Word Count Ratios:** `0.85x–1.83x` across all 3 tiers (`0` warnings outside `0.65x–2.80x`).
- **Typographic Quotes & Brackets:** `0` straight ASCII quotes (`'` / `"`), `0` unbalanced primary (`‘ ’`) or nested (`“ ”`) curly quotes, `0` unbalanced brackets (`[ ]`).
- **Total Field Edits Applied:** **25** edits across 17 verses.

## Itemized Changes

| Verse | Tier / Field | Category | Before | After | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2:2 | `analytical` | Particle / syntax | `Now both Jesus was invited, and his disciples,` | `Now Jesus also was invited, and his disciples,` | Token 3 `καί` is adverbial, linking Jesus back to his mother in 2:1 rather than forming correlative `both…and`. |
| 2:2 | `literary` | Clean-room / consistency | `Jesus also was invited to the marriage feast, along with his disciples.` | `Jesus, too, was invited to the wedding feast, together with his disciples.` | Removed ESV opening echo (`Jesus also was invited to the…`) and aligned `wedding feast` with 2:1. |
| 2:4 | `literary` | Idiom / clarity | `What shared claim lies between me and you, woman?` | `What concern is this between me and you, woman?` | Smoothed wooden phrasing while keeping `Τί ἐμοὶ καὶ σοί` symmetrical and avoiding `come` echo. |
| 2:4 | `dynamic` | Clean-room / fidelity | `‘Dear woman, why press this matter between us?` | `‘Woman, why bring this between you and me?` | Dropped unattested `Dear` (NIV 1984 echo; `γύναι` is courteous without sentimental adjective). |
| 2:6 | `literary` | Clean-room / preposition | `stood there for the Jewish rites of purification,` | `were set there in keeping with Jewish purification customs,` | Eliminated ESV echo (`for the Jewish rites of purification`) and mirrored `κατά`. |
| 2:6 | `dynamic` | Clean-room / bracket discipline | `Nearby stood six large stone water jars used for Jewish ceremonial washing, each holding twenty to thirty gallons.` | `Six stone water jars, kept for Jewish purification rituals, were standing there, each holding about twenty to thirty gallons.` | Dropped unattested `large`, broke NIV echo, and added `about` for accurate liquid `μετρητής` conversion. |
| 2:7 | `literary` | Clean-room / consistency | `Jesus said to them, ‘Fill the jars with water.’ And they filled them up to the brim.` | `Jesus instructed them, ‘Fill the water jars with water.’ And they filled them to the very brim.` | Eliminated verbatim ESV match; aligned `water jars` with 2:6. |
| 2:7 | `dynamic` | Fidelity | `‘Fill these jars with water.’ So they filled them all the way to the brim.` | `‘Fill the jars with water.’ So they filled them right to the top.` | Greek has definite article `τὰς`, not demonstrative `ταύτας`; removed `to the brim` echo. |
| 2:8 | `analytical` | Discourse marker / variant | `And they brought [it].` | `Then they brought [it].` | Distinguished SR-GNT subject-switch `Οἱ δὲ` from Byzantine `Καί`. |
| 2:8 | `literary` | Discourse marker / variant | `And they brought it.` | `So they brought it.` | Reflected SR-GNT `Οἱ δὲ` narrative transition. |
| 2:9 | `dynamic` | Fidelity | `So the steward called the bridegroom aside` | `So the steward called the bridegroom over` | Less interpretive than `aside` for `φωνεῖ`. |
| 2:11 | `exegetical_note` | Text-critical accuracy | `whereas P66, A, L, and 𝔐 insert τὴν ἀρχὴν` | `P66, P75, ℵ*, B; P66* initially wrote πρώτην ἀρχὴν before dotting out πρώτην), whereas later witnesses (ℵ^2, A, 𝔐) insert τὴν ἀρχὴν` | Corrected witness error: P66 aligns with anarthrous `ἀρχὴν`, not articular `τὴν ἀρχήν`. |
| 2:12 | `exegetical_note` | Text-critical accuracy | `whereas P66, P75, ℵ, A, and 𝔐 read οἱ ἀδελφοὶ αὐτοῦ.` | `whereas the Byzantine majority (A, D, 𝔐) and other early witnesses read οἱ ἀδελφοὶ αὐτοῦ.` | Tightened witness citation for `οἱ ἀδελφοὶ [αὐτοῦ]` against conflicting apparatus reports. |
| 2:13 | `literary` | Verbal aspect | `As the Jewish Passover drew near,` | `When the Jewish Passover was near,` | Preserved stative imperfect `ἦν` rather than inceptive `drew near`. |
| 2:14 | `literary` | Fidelity | `and the money-changers seated at their stalls.` | `and the money-changers seated there.` | Removed unattested `at their stalls` (`καθημένους`). |
| 2:15 | `analytical` | OAV precision | `having made a whip out-of rush-cords,` | `having made a whip out-of cords,` | Removed unattested modifier `rush-` from OAV (`ἐκ σχοινίων`); retained in ODV. |
| 2:15 | `exegetical_note` | Text-critical accuracy | `τὰ κέρματα and ἀνέτρεψεν (‘overturned’, P66, P75, B, W), whereas the Byzantine text reads collective singular τὸ κέρμα and ἀνέστρεψεν (L, 𝔐; A has ἀνέστρεψεν).` | `plural τὰ κέρματα (P66, P75, B) and ἀνέτρεψεν (‘overturned’, P66, B), whereas the Byzantine text reads collective singular τὸ κέρμα (ℵ, A, 𝔐) and ἀνέστρεψεν (P75, A, 𝔐).` | Corrected P75 alignment (`ἀνέστρεψεν`, not `ἀνέτρεψεν`) and `ℵ` attestation for `τὸ κέρμα`. |
| 2:16 | `literary` | Verbal aspect | `And to those who sold the doves he said, ‘Carry these things out from here; cease turning my Father’s house into a house of trade!’` | `And to those who were selling the doves he said, ‘Carry these things out from here; stop making my Father’s house a house of trade!’` | Reflected ongoing present participle `πωλοῦσιν` and crisp present prohibitive `μὴ ποιεῖτε`. |
| 2:16 | `dynamic` | Clean-room | `‘Get these things out of here! Stop turning my Father’s house into a marketplace!’` | `‘Take these things away from here! Do not keep turning my Father’s house into a place of business!’` | Eliminated near-verbatim NIV echo (`Get these out of here! Stop turning my Father’s house into a market!`). |
| 2:20 | `literary` | Verbal aspect | `‘Forty-six years has this sanctuary stood under construction,` | `‘It took forty-six years to build this sanctuary,` | Preserved complexive aorist `οἰκοδομήθη` cleanly without implying current scaffolding. |
| 2:22 | `literary` | Verbal aspect / glossary | `remembered that he had spoken this, and they believed the Scripture and the word that Jesus had uttered.` | `remembered that he had been saying this, and they believed the Scripture and the word that Jesus had declared.` | Preserved imperfect `ἔλεγεν` and glossary distinction between `λέγω` and `λαλέω`. |
| 2:23 | `dynamic` | Glossary separation | `While he remained in Jerusalem` | `While he was in Jerusalem` | Avoided echoing locked `μένω` (`remain`) for `ἦν`. |
| 2:24 | `literary` | Verbal aspect / clean-room | `Yet Jesus himself did not entrust himself to them, because he knew everyone,` | `Yet Jesus himself would not entrust himself to them, since he knew all people,` | Preserved imperfect `οὐκ ἐπίστευεν` (`would not`) and softened ESV cadence. |
| 2:24 | `dynamic` | Clean-room / wordplay | `Yet Jesus on his part did not entrust himself to them, because he truly knew everyone.` | `Yet Jesus himself would not put his trust in them, because he truly knew every one of them.` | Eliminated verbatim ESV phrase (`on his part did not entrust himself to them`); restored `πιστεύω` wordplay with 2:23. |
| 2:25 | `literary` | Catchword symmetry | `concerning a person, for he himself knew what lay within a human being.` | `concerning any person, for he himself knew what lay within a person.` | Mirrored repeated `ἄνθρωπος` (`τοῦ ἀνθρώπου … τῷ ἀνθρώπῳ`) leading into 3:1. |

## Audited Clean (No Change Required)
- Locked Johannine glossary items verified across Chapter 2 (`λόγος` lowercase in 2:22, `ἀρχή`, `εἰμί / γίνομαι`, `μαρτυρέω`, `πιστεύω`, `γινώσκω / οἶδα`, `δόξα`, `Ἰουδαῖος`, `μένω`, `εὑρίσκω`, `σημεῖον`, `ὥρα / νῦν`, `μαθητής`, `ὕδωρ`, `τηρέω`, `θεωρέω`, `νεκρός`, `ἑορτή`, `λαλέω / λέγω`, `γράφω`, `πατήρ`, `ὄνομα`).
- Historical presents preserved cleanly in OAV (`λέγει` 2:3, 4, 5, 7, 8, 10; `φωνεῖ` 2:9).
- Sanctuary lexical boundary (`ἱερόν` = `temple-precinct` / `temple courts` in 2:14–15 vs. `ναός` = `sanctuary` in 2:19–21) maintained consistently across all three tiers.
