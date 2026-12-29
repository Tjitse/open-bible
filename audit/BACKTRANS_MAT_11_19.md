# Wave C — Two-Stage Blind Back-Translation Audit: Matthew 11–19 (`MAT 11–19`)

**Date:** 2026-12-28
**Scope:** `translations/nt/MAT/ch_11.json` through `ch_19.json` (9 chapters)
**Method:** Strict two-stage blind back-translation audit
1. **Stage 1 (Blind):** Read `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 9 chapters without consulting `data/nt/` or `analytical` (`OAV`).
2. **Stage 2 (SR-GNT Verification & Surgical Fix):** Verified every Stage-1 flag (plus automated particle, glossary, quote, bracket, markdown, sigla, and Rule 1 scans) against raw SR-GNT Greek tokens (`data/nt/MAT/ch_11.json`–`ch_19.json`), `CHARTER.md`, and `data/nt/glossary_synoptics_acts.json`.

**Summary Totals:**
- **Verses modified:** 18 (ch. 11: 2; ch. 12: 2; ch. 13: 4; ch. 14: 2; ch. 15: 1; ch. 16: 1; ch. 17: 0; ch. 18: 5; ch. 19: 1)
- **Total field replacements:** 19 (**18 translation-tier edits** — 12 `ODV`, 6 `OLV` — plus **1 `exegetical_note` alignment** at `MAT 13:27`)
- **Automated `export_nt.audit_chapter` result:** **0 errors, 0 warnings** across all 9 chapters.

---

## Itemized Before / After Surgical Edits

| Ref | Tier / Field | Category | SR-GNT Greek / Basis | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MAT 11:12** | `ODV` | Interpretive over-read / verb shift | `βιασταὶ ἁρπάζουσιν αὐτήν` (*seize / snatch it*, not conative *trying to tear it down*) | `...violent opponents are trying to tear it down by force.` | `...violent opponents are seizing it by force.` |
| **MAT 11:24** | `ODV` | Connector drift / false `ἀμήν` echo | `Πλὴν λέγω ὑμῖν` (`πλήν` = *Nevertheless / Yet*, not `ἀμήν` *Truly*) | `Truly I tell you, on judgment day...` | `Yet I tell you, on judgment day...` |
| **MAT 12:31** | `ODV` | Theological term drift (`βλασφημία`) | `πᾶσα ἁμαρτία καὶ βλασφημία ... ἡ δὲ τοῦ Πνεύματος βλασφημία` (God/Spirit-ward *blasphemy*) | `...every kind of sin and slander, yet slander against the Spirit will never be forgiven.` | `...every kind of sin and blasphemy, yet blasphemy against the Spirit will never be forgiven.` |
| **MAT 12:32** | `ODV` | Verb precision (`εἴπῃ κατά`) | `ὃς δʼ ἂν εἴπῃ κατὰ τοῦ Πνεύματος τοῦ Ἁγίου` (matches `speaks against`, not `βλασφημέω`) | `...yet anyone who slanders the Holy Spirit will never be forgiven...` | `...yet anyone who speaks against the Holy Spirit will never be forgiven...` |
| **MAT 13:12** | `ODV` | Over-expansion / gloss addition | `Ὅστις γὰρ ἔχει... ὅστις δὲ οὐκ ἔχει, καὶ ὃ ἔχει ἀρθήσεται` | `Those who welcome what they receive will be given even more until they overflow; yet those who refuse will lose even the little understanding they have.` | `Those who have will be given even more until they overflow; yet those who do not have will lose even the little they have.` |
| **MAT 13:27** | `ODV` | Glossary consistency (`δοῦλος`) | `οἱ δοῦλοι τοῦ οἰκοδεσπότου` (parabolic master-slave register per `glossary_synoptics_acts.json` and `MAT 18:23–33`) | `The landowner’s servants came to him...` | `The landowner’s slaves came to him...` |
| **MAT 13:27** | `exegetical_note` | Note alignment | Align note parenthetical with `ODV` fix above | `Locked lemmas δοῦλος (‘slaves’ OAV/OLV, ‘servants’ ODV)` | `Locked lemmas δοῦλος (‘slaves’)` |
| **MAT 13:28** | `ODV` | Glossary consistency (`δοῦλος`) | `Οἱ δὲ δοῦλοι λέγουσιν αὐτῷ` | `...the servants asked.` | `...the slaves asked.` |
| **MAT 13:33** | `OLV` | Lexical consistency (`ζύμη`) | `ζύμῃ` (aligns with `OLV` *leaven* at `MAT 16:6, 11, 12`) | `The kingdom of heaven is like yeast that a woman took...` | `The kingdom of heaven is like leaven that a woman took...` |
| **MAT 14:22** | `ODV` | Weakened verb force | `ἠνάγκασεν τοὺς μαθητὰς ἐμβῆναι` (*compelled / insisted urgently*) | `Right away Jesus urged his disciples to get back into the boat...` | `Right away Jesus insisted that his disciples get back into the boat...` |
| **MAT 14:30** | `ODV` | Awkward sensory phrasing | `Βλέπων δὲ τὸν ἄνεμον ἰσχυρόν` (*seeing the strong wind*) | `Yet the moment he looked at the howling wind, panic seized him.` | `Yet the moment he saw how fierce the wind was, panic seized him.` |
| **MAT 15:18** | `ODV` | Illogical addition | `Τὰ δὲ ἐκπορευόμενα ἐκ τοῦ στόματος` (actions do not issue from a mouth) | `By contrast, the words and actions that come out of your mouth spring straight from your heart...` | `By contrast, the things that come out of your mouth spring straight from your heart...` |
| **MAT 16:5** | `OLV` | Un-Greek addition & `sea`/`lake` drift | `εἰς τὸ πέραν` (no *lake* in Greek; `OLV` consistently uses *sea* for `θάλασσα`) | `When the disciples reached the other side of the lake, they realized...` | `When the disciples reached the other side, they realized...` |
| **MAT 18:4** | `OLV` | Dropped Greek particle (`οὖν`) | `Ὅστις οὖν ταπεινώσει ἑαυτόν` | `The one who lowers himself in humility like this young child...` | `Therefore, the one who lowers himself in humility like this young child...` |
| **MAT 18:6** | `OLV` | Intra-clause pronoun mismatch | Generic singular antecedent `that person` paired with `his neck` | `...hung around his neck and to be drowned...` | `...hung around their neck and to be drowned...` |
| **MAT 18:19** | `ODV` | Dropped `ἀμήν` formula | `Πάλιν ἀμὴν, λέγω ὑμῖν` (per `glossary_synoptics_acts.json`) | `I tell you this as well: if just two of you...` | `Again, I tell you the truth: if just two of you...` |
| **MAT 18:31** | `OLV` | Dropped Greek particle (`οὖν`) | `Ἰδόντες οὖν οἱ σύνδουλοι αὐτοῦ` (SR-GNT `οὖν` vs. Byzantine `δέ`) | `When his fellow slaves saw what had happened,` | `So when his fellow slaves saw what had happened,` |
| **MAT 18:34** | `ODV` | Anachronistic currency | `πᾶν τὸ ὀφειλόμενον` (Roman-era parabolic context; `talents`/`denarii`) | `...every last cent of his debt.` | `...every last coin of his debt.` |
| **MAT 19:24** | `OLV` | Unnatural phrasing | `εὐκοπώτερόν ἐστιν` (*easier*, not *simpler*) | `...it is simpler for a camel to pass through a needle’s eye...` | `...it is easier for a camel to pass through a needle’s eye...` |

---

## Stage-1 Blind Flags Verified & Cleared (No Edit Needed)

- **MAT 12:49 (`OLV` / `ODV` `and sisters`):** Initially flagged as a possible bleed from v. 50; cleared because `data/nt/glossary_synoptics_acts.json` explicitly cites `Matt 12:49–50` as mixed fictive-kinship plural `ἀδελφοί` locked to inclusive *brothers and sisters* in `OLV`/`ODV` (literal *brothers* retained in `OAV`).
- **MAT 15:19 (`OLV` / `ODV` `slander` for `βλασφημίαι`):** Cleared; in a human-directed vice list, *slander* is contextually accurate (distinct from Spirit-directed *blasphemy* in `12:31`).
- **MAT 16:21 (`OLV` / `ODV` `Jesus Christ`):** Cleared; SR-GNT explicitly reads `ὁ Ἰησοῦς Χριστός` (Byzantine omits `Χριστός`).
- **MAT 17:26 (`OLV` / `ODV` repeated `From outsiders` clause):** Cleared; SR-GNT explicitly reads `Εἰπόντος δέ, “Ἀπὸ τῶν ἀλλοτρίων”, ἔφη αὐτῷ ὁ Ἰησοῦς` (Byzantine omits the genitive absolute repetition).
- **MAT 19:29 (`OLV` / `ODV` `or wife`):** Cleared; SR-GNT explicitly reads `ἢ γυναῖκα`.
- **MAT 13:15 (`ODV` `turn back to me`), 14:5 / 14:12 / 14:36 (`OLV` pronouns), 17:10 (`ODV` `before the Messiah`), 18:8 (`ODV` `eternal life`), 18:19 (`ODV` `for you`):** Mild contextual/idiomatic choices that remain faithful and natural; left untouched to preserve surgical discipline.

---

## Mandatory Locks & Hard Gates Verified

| Gate / Lock | Status |
| :--- | :--- |
| Pass B Lock `MAT 11:6` `OLV` | Preserved intact (`And blessed is anyone who does not stumble on account of me.’`) |
| Pass B Lock `MAT 12:41` `OLV` | Preserved intact (`...and behold, something greater than Jonah is here!`) |
| Pass B Lock `MAT 15:9` `OLV` | Preserved intact (`in vain do they worship me,\nteaching as doctrines the precepts of human beings.”’`) |
| Pass B Lock `MAT 19:30` `OLV` | Preserved intact (`Yet many who are first will be last, and those who are last will be first.’`) |
| `ᾅδης` = *Hades* (`11:23, 16:18`) | Verified in `OLV` & `ODV` (0 occurrences of `hell`) |
| `γέεννα` = *Gehenna* (`18:9`) | Verified in `OLV` & `ODV` (0 occurrences of `hell`) |
| Disputed passages `[[ ... ]]` (`16:3, 17:21, 18:11`) | Verified intact in all tiers |
| `MAT 11:19` `τέκνων` | Verified intact (`children` in `OLV` & `ODV`) |
| `MAT 19:17` SR-GNT | Verified intact (`Why question me concerning what is good? One alone is good.`) |
| Rule 1 past-tense narrative historical presents in `OLV` | 0 violations (all scanned present-indicative hits fall inside direct speech) |
| Single `[...]` in `OLV` / `ODV` | 0 occurrences |
| Straight ASCII quotes (`'`, `"`) | 0 occurrences |
| Curly quote balance (`‘ ’` / `“ ”`) | 100% balanced across all 9 chapters (`d_diff=0` in every chapter and tier) |
| ASCII papyrus sigla / stray markdown italics | 0 occurrences |
| `export_nt.audit_chapter` (ch. 11–19) | **MAT 11–19: 0 errors, 0 warnings** |
