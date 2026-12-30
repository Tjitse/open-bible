# Pass 2 Adversarial Exegetical & Clean-Room Audit Log — John Chapter 3

- **Book / Chapter:** Gospel of John (`JHN`), Chapter 3 (36 verses, 656 SR-GNT tokens)
- **Draft Audited:** `translations/nt/JHN/drafts/ch_03.json` (`Gemini Carbon (High)`)
- **Finalized Output:** `translations/nt/JHN/ch_03.json`
- **Auditor:** `Gemini Helium (High)`
- **Date:** 2026-12-27
- **Standards:** SR-GNT token stream (`data/nt/JHN/ch_03.json`), `CHARTER.md`, `data/nt/JHN/glossary.json` (64 locked Johannine lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-3.13`, `VAR-3.15`)

## Summary of Validation Checks
- **JSON & Schema:** Valid UTF-8 JSON; top-level keys `{book_code, chapter, translator_model, auditor_model, pericopes, verses}` preserved.
- **Verse Coverage:** 36 / 36 verses present; all `analytical`, `literary`, `dynamic`, and `exegetical_note` fields non-empty.
- **English-to-Greek Word Count Ratios:** `0.89x–2.13x` across all 3 tiers (`0` warnings outside `0.65x–2.80x`).
- **Typographic Quotes & Brackets:** `0` straight ASCII quotes (`'` / `"`), `0` unbalanced primary (`‘ ’`) or nested (`“ ”`) curly quotes (multi-verse spans 3:5–8, 3:10–21, 3:27–36 and nested quotes in 3:7, 3:28 verified), `0` unbalanced brackets (`[ ]`).
- **Major Variants (`VAR-3.13`, `VAR-3.15`):**
  - `VAR-3.13` — **PASS:** All three tiers translate SR-GNT shorter text without `who is in heaven`; `exegetical_note` accurately documents Byzantine/Old Latin/Syriac addition `ὁ ὢν ἐν τῷ οὐρανῷ` and `0141, syr^s`.
  - `VAR-3.15` — **PASS:** All three tiers follow SR-GNT without `may not perish, but` and render `ἐν αὐτῷ` (`in him`); `exegetical_note` documents `P75, B, L, T, W^supp` vs. `P66` (`ἐπ’ αὐτόν`), `ℵ` (`εἰς αὐτόν`), and Byzantine assimilation to 3:16.
- **Total Field Edits Applied:** **22** edits across 20 verses.

## Itemized Changes

| Verse | Tier / Field | Category | Before | After | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 3:1 | `dynamic` | Fidelity | `a prominent member of the Jewish ruling council.` | `a leader on the Jewish ruling council.` | Dropped unattested `prominent` and reflected `ἄρχων` directly. |
| 3:4 | `literary` | Clean-room / particle | `‘How can a man be born when he is old? Can he possibly enter his mother’s womb a second time and be born?’` | `‘How can a man be born once he is old? Surely he cannot enter his mother’s womb a second time and be born?’` | Avoided verbatim ESV/NRSV opening and preserved negative-expecting interrogative `Μή`. |
| 3:4 | `dynamic` | Register / dignity | `Surely a grown man cannot climb back into his mother’s womb a second time to be born!` | `Surely a man cannot go back into his mother’s womb a second time and be born!` | Replaced colloquial `climb back` with dignified `go back` per `CHARTER.md` ODV rules. |
| 3:8 | `dynamic` | Clean-room | `The wind blows wherever it pleases. You hear the sound it makes, yet you cannot tell where it comes from or where it is heading. That is how it is with everyone born of the Spirit.’` | `The wind blows wherever it chooses; you hear its sound, yet you cannot trace where it starts or where it is bound. It is the same for everyone born of the Spirit.’` | Eliminated near-verbatim NIV echo while preserving `πνεῦμα / πνεῖ / φωνή` sense. |
| 3:10 | `dynamic` | Conciseness / glossary | `Jesus replied, ‘You hold office as Israel’s distinguished teacher, and yet you do not understand these things?` | `Jesus replied, ‘You are the very teacher of Israel, and yet you do not recognize these things?` | Removed padded phrasing (`hold office as… distinguished`) and aligned `recognize` with glossary `γινώσκω`. |
| 3:11 | `dynamic` | Tone / fidelity | `yet you people refuse to accept our eyewitness testimony.` | `yet you all refuse to accept our eyewitness testimony.` | Replaced harsh `you people` with neutral plural `you all` for `λαμβάνετε`. |
| 3:12 | `literary` | Glossary separation | `If I spoke to you of earthly things` | `If I told you of earthly things` | Kept glossary #61 separation between `λέγω` (`say/tell`) and `λαλέω` (`speak`). |
| 3:12 | `dynamic` | Lexical accuracy | `if I tell you about the mysteries of heaven?` | `if I tell you about heavenly realities?` | Avoided importing non-Johannine `mysteries` (`μυστήριον` = 0× in John) for `τὰ ἐπουράνια`. |
| 3:15 | `dynamic` | Style / `VAR-3.15` | `so that everyone who puts their trust in him may share eternal life in him.` | `so that everyone who trusts may have eternal life in him.` | Eliminated doubled `in him… in him` for single `ἐν αὐτῷ` while keeping `VAR-3.15` exact. |
| 3:16 | `dynamic` | Clean-room / aspect | `might not perish, but have eternal life.` | `might not perish, but instead possess eternal life.` | Echoed ongoing present subjunctive `ἔχῃ` and avoided ESV/NIV cadence. |
| 3:17 | `literary` | Clean-room | `but in order that the world might be saved through him.` | `but so that through him the world might be saved.` | Eliminated verbatim ESV second-half echo. |
| 3:19 | `literary` | Clean-room / word order | `And this is the judgment: the light has come into the world, and yet humanity loved the darkness rather than the light, for their works were evil.` | `And here lies the judgment: the light has come into the world, yet humankind loved the darkness more than the light, for evil were their works.` | Removed ESV echo and mirrored fronted Greek predicate `πονηρὰ τὰ ἔργα`. |
| 3:20 | `dynamic` | Clean-room | `for fear that their deeds will be exposed for what they are.` | `because they do not want their deeds brought out and exposed.` | Eliminated NIV echo (`for fear that their deeds will be exposed`). |
| 3:21 | `dynamic` | Fidelity | `comes gladly into the light,` | `comes into the light,` | Dropped unattested adverb `gladly`. |
| 3:23 | `dynamic` | Fidelity | `and crowds kept arriving to be baptized.` | `and people kept arriving to be baptized.` | Greek omits `ὄχλος` noun; matched iterative imperfect `παρεγίνοντο`. |
| 3:27 | `dynamic` | Fidelity / glossary | `‘No one can claim a single thing unless it has been granted from heaven.` | `‘No one can receive a single thing unless it has been granted to them from heaven.` | Restored `αὐτῷ` (`to them`), aligned `receive` with glossary `λαμβάνω`, and balanced word-count ratio. |
| 3:28 | `dynamic` | Fidelity | `“I have been sent ahead to prepare the way for him.”` | `“I have been sent ahead of him.”` | Removed unattested echo of 1:23 (`prepare the way`) for `ἔμπροσθεν ἐκείνου`. |
| 3:29 | `literary` | Cognate idiom / clean-room | `rejoices with great joy at the bridegroom’s voice.` | `rejoices with joy at the bridegroom’s voice.` | Mirrored Semitic cognate dative `χαρᾷ χαίρει` without ESV `greatly`. |
| 3:31 | `literary` | Clean-room | `He who comes from above is above all. He who is of the earth belongs to the earth and speaks from the earth. He who comes from heaven is above all.` | `The One who comes from above stands over all. Whoever is from the earth belongs to the earth and speaks from the earth. The One who comes from heaven stands over all.` | Eliminated ESV echo while retaining parallel rhythm and spatial `from above` / `from heaven`. |
| 3:33 | `literary` | Clean-room / glossary | `has set his seal to this: that God is true.` | `has affixed his seal to this: that God is truthful.` | Eliminated ESV echo (`set his seal to this, that God is true`) and foregrounded `ἀληθής`. |
| 3:35 | `literary` | Glossary / clean-room | `has placed all things into his hand.` | `has granted all things into his hand.` | Aligned with glossary `δίδωμι` OLV (`give [grant]`) and avoided ESV `has given all things into his hand`. |
| 3:36 | `literary` | Clean-room / particle | `shall not see life, but the wrath of God remains upon him.’` | `will not see life—rather, the wrath of God remains upon him.’` | Eliminated ESV echo and heightened adversative `ἀλλʼ`. |

## Audited Clean (No Change Required)
- Double entendres verified and properly anchored in text + footnotes: `ἄνωθεν` (`from above [anew]`, 3:3, 7; confirmed spatial in 3:31), `πνεῦμα / πνεῖ / φωνή` (`wind [Spirit] / blows [breathes] / sound [voice]`, 3:8), `ὑψόω` (`lift up`, 3:14), and `μονογενής` (`unique-one [one-of-a-kind]` / `one-and-only` / `one and only`, 3:16, 18).
- Emphatic pronouns preserved (`σὺ` in 3:2, 10, 26; `Αὐτοὶ ὑμεῖς` + `ἐγὼ` in 3:28; `Ἐκεῖνον … ἐμὲ` in 3:30; `ἡ χαρὰ ἡ ἐμὴ` in 3:29).
- SR-GNT vs. Byzantine divergences verified accurately in `exegetical_note` (`3:13` `VAR-3.13`, `3:15` `VAR-3.15`, `3:16–17` `αὐτοῦ`, `3:27` `οὐδὲ ἕν`, `3:28` `μοι`, `3:31` repeated `ἐπάνω πάντων ἐστίν`, `3:32` asyndeton, `3:34` omitted `ὁ θεός`).
