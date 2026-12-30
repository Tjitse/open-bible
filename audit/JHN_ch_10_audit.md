# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 10

- **Input Draft:** `translations/nt/JHN/drafts/ch_10.json` (`translator_model`: `Gemini Neon (XHigh)`)
- **Canonical Output:** `translations/nt/JHN/ch_10.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_10.json` (SR-GNT, 42 verses, 697 tokens, 27 Byzantine diffs), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-10.29`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after **24 field edits across 21 verses** plus top-level `auditor_model` metadata, addressing dropped particles/conjunctions, imperfect/aorist aspect fidelity, pronoun over-translation, `ἐξουσία` glossary drift aligned with `ch_01.json` & `ch_05.json`, SR-GNT vs. Byzantine purity, clean-room rephrasing of ESV/NIV echoes, and exegetical-note precision)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 42 / 42 contiguous (`10:1–42`) |
| Pericope coverage | 3 contiguous pericopes (`JHN-10-P1: 1–21`, `JHN-10-P2: 22–39`, `JHN-10-P3: 40–42`) |
| `byzantine_only` flags | PASS (all 42 verses `false`, matching SR-GNT source) |
| Straight ASCII quotes (`'`, `"`) | **0** across all tiers and `exegetical_note` entries |
| Balanced `[ ]`, `( )`, nested curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes across all 3 tiers; 3-level nesting verified in `10:34–38`) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | **0 warnings** — OAV `0.86x–1.75x` (avg `1.27x`), OLV `0.93x–1.83x` (avg `1.24x`), ODV `0.92x–1.75x` (avg `1.34x`) |

## 2. Critical Variant, Structural & Glossary Verification
- **`VAR-10.29` (John 10:29):** PASS. SR-GNT reads the discordant hybrid `Ὁ Πατήρ μου ὃς δέδωκέν μοι, πάντων μεῖζόν ἐστιν` (masculine relative `ὃς` at token 4 paired with neuter comparative `μεῖζόν` at token 8; omitting `μου` after `τοῦ Πατρός`). OAV preserves it transparently per `major_variants_guide.json`: `My Father, who has given [them] to me, is greater [lit. a greater thing] than all, and no one is able to snatch [them] out-of the Father’s hand.` OLV and ODV render smoothly without leaking Byzantine `μου` (`the Father’s hand`). `exegetical_note` documents all four readings (`B*/Old Latin/Vulgate/Bohairic` `ὅ ... μεῖζον`, `SR-GNT/ℵ/L/Ψ` `ὃς ... μεῖζον`, `P66*/A/Θ/X/f1/f13/𝔐` `ὃς ... μείζων` + `μου`, and `D/W/B^2` `ὅ ... μείζων`). *(Note for future apparatus maintenance: `major_variants_guide.json` notes `P75 and C are lacunose` at 10:29; worth cross-checking the Bodmer XIV–XV facsimile directly since general catalog summaries list P75 covering John 1:1–15:8.)*
- **Note on `major_variants_guide.json` token numbering:** `μεῖζόν` is token index **8** (`1:Ὁ 2:Πατήρ 3:μου 4:ὃς 5:δέδωκέν 6:μοι, 7:πάντων 8:μεῖζόν 9:ἐστιν`), not token 9 as cited parenthetically in the guide.
- **Note on SR-GNT punctuation quirk in `10:32`:** `ch_10.json` carries a misplaced raised dot in `ἐκ τοῦ Πατρός· μου`; tokens 12–13 clearly construe together as `my Father` (now noted explicitly in `10:32`'s `exegetical_note`).
- **Papyrus `P45` witness check:** Extant spans for John 10 (`10:7–25` and `10:30–42`) checked against every `P45` reference in `exegetical_note` (vv. 8, 12, 13, 14, 18, 19, 21, 31, 32, 33, 34, 38 — all extant; properly omitted at v. 29).
- **Locked Johannine lemmas verified:**
  - `θύρα` (vv. 1, 2, 7, 9): OAV `door [gate]` / `door`, OLV `gate`, ODV `gate`.
  - `ποιμήν / καλός` (vv. 2, 11 [×2], 12, 14, 16; `καλός` also vv. 32, 33): OAV `shepherd` / `good [noble]`, OLV `shepherd` / `good` (`noble` for works in vv. 32–33), ODV `shepherd` / `good` / `truly noble`.
  - `ἐγώ εἰμι` (vv. 7, 9, 11, 14): `I am` across all three tiers.
  - `ζωή` (vv. 10, 28) vs. `ψυχή` (vv. 11, 15, 17; idiom v. 24): `life` / `life` / `true life` vs. `life [soul]` (OAV) / `life` (OLV/ODV), `eternal life` in v. 28.
  - `αὐλή` vs. `ποίμνη` (vv. 1, 16): strictly distinguished — `αὐλή` = `courtyard [fold]` / `fold` / `sheep pen`; `ποίμνη` = `flock` across all three tiers.
  - `ἁγιάζω` (v. 36): `consecrated` across all three tiers.
  - `γινώσκω / οἶδα` (vv. 4, 5, 6, 14, 15, 27, 38): `know` / `recognize` distinguished carefully, including v. 38 aspect pair `γνῶτε καὶ γινώσκητε` (`come-to-know and may continue-knowing` / `come to know and keep on knowing` / `recognize and truly know`).
  - `ἐξουσία` (v. 18 [×2]): **FIXED** OLV drift from `authority` to locked `the right` (matching `ch_01.json` `1:12` and `ch_05.json` `5:27`).
  - `ἐντολή` (v. 18): OAV/OLV `commandment`, ODV `command`.
  - `παρρησία` (v. 24): OAV `plainly [openly]`, OLV `plainly`, ODV `plainly and clearly`.
  - `Ἰουδαῖος` (vv. 19, 24, 31, 33): broad audience in v. 19 (`Judeans` / `Judean listeners`) vs. hostile Jerusalem leadership in vv. 24, 31, 33 (`Judeans [Jewish authorities]` / `Judean authorities` / `Jewish religious leaders`).
  - `λόγος` (vv. 19, 35, lowercase spoken/divine `word`), `ἀμὴν ἀμήν` (vv. 1, 7), `δίδωμι` (vv. 28–29), `λαμβάνω` (vv. 17–18), `μαρτυρέω` (v. 25), `πιστεύω` (vv. 25–26, 37–38, 42 including `εἰς αὐτόν`), `ἀκολουθέω` (vv. 4, 5, 27), `εὑρίσκω` (v. 9), `σῴζω` (v. 9), `θεωρέω` (v. 12), `ὀφθαλμός / τυφλός` (v. 21), `ἀποστέλλω` (v. 36), `κόσμος` (v. 36), `ἔργον` (vv. 25, 32–33, 37–38), `γράφω` (v. 34), `πατήρ` (10×), `υἱός` (v. 36, anarthrous `God’s Son`), `μένω` (v. 40), `σημεῖον` (v. 41), `ἀληθής` (v. 41), `ὄνομα` (vv. 3, 25), `ἀγαπάω` (v. 17), `λαλέω / λέγω` (v. 6 contrast preserved).
- **Key SR-GNT vs. Byzantine checks confirmed (27 diffs):** `10:3` `φωνεῖ` (not `καλεῖ`), `10:4` asyndetic `Ὅταν τὰ ἴδια πάντα` (not `Καὶ ὅταν τὰ ἴδια πρόβατα`), `10:5` `οἴδασι`, `10:7` `αὐτοῖς πάλιν`, `10:8` retains `πρὸ ἐμοῦ`, `10:9` punctuation only, `10:12` omits `δέ`, singular `ἔστιν`, omits final `τὰ πρόβατα`, `10:13` omits `Ὁ δὲ μισθωτὸς φεύγει`, `10:14` active `γινώσκουσί με τὰ ἐμά` (not passive `γινώσκομαι ὑπὸ τῶν ἐμῶν`), `10:16` `δεῖ με` and plural `γενήσονται`, `10:17` `με ὁ Πατήρ`, `10:18` aorist `ἦρεν` (not present `αἴρει`), `10:19` omits `οὖν`, `10:21` aorist inf. `ἀνοῖξαι`, `10:22` `τότε`, `τοῖς Ἱεροσολύμοις`, asyndetic `Χειμὼν ἦν`, `10:23` retains `τοῦ Σολομῶνος`, `10:26` causal `ὅτι`, omits `καθὼς εἶπον ὑμῖν`, `10:27` plural `ἀκούουσιν`, `10:28` `δίδωμι αὐτοῖς ζωὴν αἰώνιον`, `10:29` `ὃς ... μεῖζόν`, omits `μου` after `τοῦ Πατρός`, `10:31` omits `οὖν`, `10:32` `ἔργα καλά ... ἐμὲ λιθάζετε`, retains `μου`, `10:33` omits `λέγοντες`, `10:34` retains recitative `ὅτι`, `10:38` present impv. `πιστεύετε`, aspect pair `γνῶτε καὶ γινώσκητε`, `ἐν τῷ Πατρί`, `10:39` `αὐτὸν πάλιν`, `10:42` `πολλοὶ ἐπίστευσαν εἰς αὐτὸν ἐκεῖ`.

## 3. Itemized Audit Changes (24 Field Edits Across 21 Verses)

| Verse | Tier(s) | Issue Found | Fix Applied |
|---|---|---|---|
| **meta** | top-level | Missing auditor metadata field | Added `"auditor_model": "Gemini Helium (High)"` |
| **10:1** | OLV, ODV | OLV `that man` narrowed masculine-generic `ἐκεῖνος` and echoed ESV/NASB; ODV dropped resumptive `ἐκεῖνος` | OLV: `that one is a thief and a brigand.`; ODV: `—that person is a thief and a bandit.` |
| **10:4** | ODV | Added `sheep` in `of his own sheep`, unintentionally resembling BYZ `τὰ ἴδια πρόβατα` vs. SR `τὰ ἴδια πάντα` | `After he brings every last one of his own outside,` |
| **10:5** | OLV | Dropped `δέ`, echoed ESV cadence, and missed glossary OLV `recognize` for `οἴδασι` | `Yet a stranger they will never follow; instead, they will flee from him, because they do not recognize the voice of strangers.’` |
| **10:6** | OLV | `failed to recognize` added slight volitional nuance beyond negated aorist `οὐκ ἔγνωσαν` | `yet they did not recognize` |
| **10:8** | ODV | `refused to listen` slightly over-specified plain aorist `οὐκ ἤκουσαν` | `yet the sheep would not listen to them.` |
| **10:9** | OLV | Near-NIV/ESV cadence and collapsed repeated future `will` across `εἰσελεύσεται ... ἐξελεύσεται ... εὑρήσει` | `I am the gate: if anyone enters through me, that one will be saved, and will go in and will go out, and will find pasture.` |
| **10:10** | OLV | English perfect `I have come` flattened aorist `ἦλθον`; dropped `οὐκ ... εἰ μὴ`; echoed ESV/NIV/NRSV | `The thief does not come except to steal, to slaughter, and to destroy; I came so that they may have life, and have it overflowing.` |
| **10:11** | OAV | Over-translated simple genitive `αὐτοῦ` as `his own` (unlike `τὰ ἴδια` in vv. 3, 4, 12) | `lays-down his life [soul]` |
| **10:12** | ODV | `scatter the rest` over-specified generic `αὐτά` | `snatch and scatter them.` |
| **10:16** | OAV | Crasis `κἀκεῖνα` rendered `those-also`, inconsistent with `κἀγώ` = `and-I` (vv. 15, 27, 28, 38) | `and-those [also] it is necessary for me to lead [bring],` |
| **10:18** | OLV | **Glossary drift + verbatim ESV echo:** used `authority` ×2 instead of locked OLV `right` for `ἐξουσία` (cf. `ch_01` 1:12, `ch_05` 5:27) | `I have the right to lay it down, and I have the right to take it up again.` |
| **10:20** | OLV, ODV | OLV dropped `δέ`; ODV shared NIV phrasing `raving mad` | OLV: `Now many of them were saying,`; ODV: `and raving wildly!` |
| **10:21** | OLV | Flattened imperfect `ἔλεγον` to `said`; missed `Μή` negative-expectation question nuance and echoed ESV/NIV/NRSV | `Others were saying, ‘These are not the sayings of one possessed by a demon. A demon cannot open the eyes of the blind, can it?’` |
| **10:22** | OLV | Close ESV echo (`took place in Jerusalem`) | `the Festival of Dedication came about in Jerusalem;` |
| **10:24** | OLV | Flattened imperfect `ἔλεγον` to `said` (erasing aorist `Ἐκύκλωσαν` vs. imperfect `ἔλεγον` contrast) | `encircled him and were saying to him,` |
| **10:27** | OLV | **Verbatim NIV match** (`My sheep listen to my voice; I know them, and they follow me.`) and dropped `τὰ ἐμὰ` / `κἀγὼ` emphasis | `My own sheep hear my voice, and I know them, and they follow me;` |
| **10:28** | OLV | Awkward `never perish, forever,` redundancy and close ESV echo | `they shall by no means perish forever, nor shall anyone snatch them out of my hand.` |
| **10:32** | OLV, note | OLV pluralized singular `ἔργον` (`of these works`); `exegetical_note` lacked SR-GNT raised-dot note on `Πατρός· μου` | OLV: `for which work among them are you stoning me?’`; note documents minor SR-GNT punctuation quirk in tokens 12–13 |
| **10:33** | OLV | Dropped conjunction `καί` before `ὅτι` | `but for blasphemy—and because you, though a human being, make yourself God.’` |
| **10:35** | ODV | `If Scripture called` slightly blurred subject of `εἶπεν` (God speaking in v. 34’s psalm citation) and repeated `Scripture` | `If God called those people “gods”—` |
| **10:36** | OLV | Dropped emphatic `ὑμεῖς` and echoed ESV phrasing | `do you yourselves say of the one whom the Father consecrated` |
| **10:38** | note | Gloss `keep believing` for present impv. `πιστεύετε` risked implying hostile authorities already had faith | `(‘believe / trust continuously’)` |
| **10:41** | OLV | Dropped opening `Καί` (breaking John’s triple-`Καὶ` closing cadence across vv. 40–42) | `And many came to him and were saying,` |
