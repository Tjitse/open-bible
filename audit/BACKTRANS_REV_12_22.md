# Wave B: Two-Stage Blind Back-Translation Audit — Revelation 12–22 (`REV 12–22`)

- **Scope:** `REV 12–22` (11 chapters, `translations/nt/REV/ch_12.json` through `ch_22.json`)
- **Base Text & Authorities:** SR-GNT (`data/nt/REV/ch_{12..22}.json`), `CHARTER.md`, `data/nt/glossary_revelation.json`
- **Methodology:**
  - **Stage 1 (Strict Blind Read):** Read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) without consulting `data/nt/`, `analytical` (`OAV`), `exegetical_note`, or glossary files. Flagged awkward English, grammar/agreement issues, logical-connector drift, metaphor shifts, pronoun shifts, and intra-book/intra-verse inconsistencies.
  - **Stage 2 (SR-GNT Verification & Surgical Fix):** Cross-checked every Stage-1 flag against raw SR-GNT Greek tokens, morphology, `exegetical_note`, and `glossary_revelation.json`. Applied **21 genuine, high-value surgical edits** while preserving every intentional SR-GNT base reading and mandatory lexical lock.
- **Post-Edit Gate Status:**
  - `export_nt.audit_chapter`: **0 errors, 0 warnings** across all 11 chapters (`REV 12–22`)
  - Hard-gate formatting & stack-based curly-quote sweep: **0 issues** (0 straight ASCII quotes, 0 single `[...]` in `OLV`/`ODV`, 0 stray markdown italics, 0 ASCII papyrus sigla, 100% balanced `‘ ’` and `“ ”`)

---

## 1. Mandatory Lexical & Text-Critical Locks Verified

| Lock | Requirement | Status | Verification Summary |
|---|---|---|---|
| `ζῷον` | *living creature*, zero *beast* bleed | **PASS** | Automated lemma scan across all 11 chapters (`REV 12–22`): 0 misses, 0 *beast* bleed. |
| `θηρίον` | *wild beast* / *beast* | **PASS** | Automated lemma scan across all 11 chapters: 0 misses. |
| `ἀρνίον` | *Lamb* | **PASS** | Automated lemma scan across all 11 chapters: 0 misses. |
| `12:18` | `ἐστάθη` (3rd sg., not `ἐστάθην`) | **PASS** | `OLV`: *And he took his stand*; `ODV`: *And the dragon took its stand*; `OAV`: *And he stood*. |
| `13:7` | Shorter SR-GNT text | **PASS** | Omits Byzantine/ℵ addition `ποιῆσαι πόλεμον μετὰ τῶν ἁγίων καὶ νικῆσαι αὐτούς`. |
| `13:18` | `666` | **PASS** | `OLV`: *six hundred sixty-six*; `ODV`: *666*. |
| `15:3` | `αἰώνων` (not `ἐθνῶν`) | **PASS** | `OLV` / `ODV`: *King of the ages*. |
| `15:6` | `λίθον` (not `λίνον`) | **PASS** | `OLV`: *pure, gleaming stone*; `ODV`: *pure, dazzling stone*. |
| `21:3` | `σκηνόω` | **PASS** | `OLV`: *tabernacle ... pitch his dwelling*; `ODV`: *dwelling place ... shelter them in his presence*. |
| `22:14` | `πλύνοντες τὰς στολάς` | **PASS** | `OLV`: *wash their robes*; `ODV`: *wash their robes clean*. |
| `22:19` | `ξύλου` (not `βίβλου`) | **PASS** | `OLV` / `ODV`: *tree of life*. |

---

## 2. Itemized Surgical Edits Applied (21 Total)

| # | Ref | Tier | Category & SR-GNT Basis | Before | After |
|---:|---|---|---|---|---|
| 1 | `12:14` | `ODV` | Definite article / Exod 19:4 allusion (`τοῦ ἀετοῦ τοῦ μεγάλου`, double articular) | `two wings of a great eagle` | `two wings of the great eagle` |
| 2 | `14:9` | `ODV` | Logical-connector drift (conjunctive `καί` flattened to disjunctive `or`) | `worships the beast and its statue, or accepts its mark` | `worships the beast and its statue, and accepts its mark` |
| 3 | `14:11` | `ODV` | Logical-connector drift (`καὶ εἴ τις` flattened to `or`) | `and its statue, or for anyone who receives` | `and its statue, and for anyone who receives` |
| 4 | `14:13` | `OLV` | Awkward English `ἵνα`-clause syntax (`ἵνα ἀναπαήσονται`) | `‘that they shall find rest from their toils,` | `‘so that they may find rest from their toils,` |
| 5 | `14:18` | `OLV` | Lexical accuracy (`ἤκμασαν` from `ἀκμάζω` = peak ripeness, not spoiled "overripe") | `for its grapes are overripe.’` | `for its grapes are at peak ripeness.’` |
| 6 | `16:14` | `ODV` | Dropped `γάρ` & weakened active present participle (`ποιοῦντα` → "capable of performing") | `These are demonic spirits capable of performing miraculous signs;` | `For these are demonic spirits performing miraculous signs;` |
| 7 | `17:2` | `ODV` | Metaphor drift (`ἐπόρνευσαν` softened to "corrupt alliances", breaking chs. 17–19 consistency) | `earth’s rulers indulged in corrupt alliances,` | `earth’s rulers shared in her immorality,` |
| 8 | `17:4` | `ODV` | Metaphor drift (`τῆς πορνείας αὐτῆς` softened to "her corrupt ways") | `and the filth of her corrupt ways.` | `and the filth of her immorality.` |
| 9 | `18:9` | `OLV` | Aspect/conjunction drift (`ὅταν βλέπωσιν` single coming event vs. habitual "whenever") | `over her whenever they watch the smoke` | `over her when they see the smoke` |
| 10 | `18:12` | `OLV` | Number mismatch with v. 11 (`γόμον` singular in both `18:11` and `18:12`) | `cargoes of gold and silver,` | `cargo of gold and silver,` |
| 11 | `18:13` | `OLV` | Lexical error (`μύρον` = perfumed ointment, not `σμύρνα` myrrh; matches `OAV`/`ODV`) | `incense, myrrh, and frankincense;` | `incense, perfumed ointment, and frankincense;` |
| 12 | `19:13` | `OLV` | Awkward translationese (`κέκληται` rendered "stands called") | `by which he stands called is The Word of God.` | `by which he has been called is The Word of God.` |
| 13 | `19:15` | `OLV` | Intra-book consistency (`ῥάβδῳ σιδηρᾷ` = `iron rod` in `2:27` & `12:5` `OLV`) | `shepherd them with an iron scepter,` | `shepherd them with an iron rod,` |
| 14 | `20:12` | `OLV` | Intra-verse glossary clash (`βιβλίον` switched `scroll` → `book` in same sentence) | `another scroll was opened, which is the book of life.` | `another scroll was opened, which is the scroll of life.` |
| 15 | `21:11` | `OLV` | Ungrammatical English (`a rarest gemstone` for anarthrous `λίθῳ τιμιωτάτῳ`) | `Her brilliance was like a rarest gemstone,` | `Her brilliance was like a most precious stone,` |
| 16 | `21:22` | `OLV` | Intra-verse `ναός` echo split (`temple` / `sanctuary` obscuring deliberate Greek repetition) | `the Lord God the Almighty is its sanctuary, together with the Lamb.` | `the Lord God the Almighty is its temple, together with the Lamb.` |
| 17 | `21:22` | `ODV` | Intra-verse `ναός` echo split (`temple` / `sanctuary`) | `and the Lamb are themselves its sanctuary.` | `and the Lamb are themselves its temple.` |
| 18 | `21:25` | `ODV` | Temporal idiom drift (`ἡμέρας` = "by day", not "all day long"; `κλεισθῶσιν` = "shut/closed") | `never be locked all day long—because` | `never be shut by day—because` |
| 19 | `21:27` | `OLV` | Intra-book consistency (`βιβλίον` = `scroll of life` in `13:8`, `17:8`, `20:12` `OLV`; `βίβλος` = `book` in `3:5`, `20:15`) | `written in the Lamb’s book of life.` | `written in the Lamb’s scroll of life.` |
| 20 | `22:12` | `ODV` | Redundant doublet for single verb `ἀποδοῦναι` | `to reward or repay each person` | `to repay each person` |
| 21 | `22:16` | `OLV` | Lexical/idiom accuracy (`γένος` = offspring/descendant, not abstract "his royal line") | `I am both David’s root and his royal line,` | `I am both David’s root and his offspring,` |

### Summary by Chapter
- `REV 12`: 1 edit (`12:14 ODV`)
- `REV 13`: 0 edits
- `REV 14`: 4 edits (`14:9 ODV`, `14:11 ODV`, `14:13 OLV`, `14:18 OLV`)
- `REV 15`: 0 edits
- `REV 16`: 1 edit (`16:14 ODV`)
- `REV 17`: 2 edits (`17:2 ODV`, `17:4 ODV`)
- `REV 18`: 3 edits (`18:9 OLV`, `18:12 OLV`, `18:13 OLV`)
- `REV 19`: 2 edits (`19:13 OLV`, `19:15 OLV`)
- `REV 20`: 1 edit (`20:12 OLV`)
- `REV 21`: 5 edits (`21:11 OLV`, `21:22 OLV`, `21:22 ODV`, `21:25 ODV`, `21:27 OLV`)
- `REV 22`: 2 edits (`22:12 ODV`, `22:16 OLV`)

---

## 3. Notable Stage-1 Blind Flags Verified & Intentionally Retained

| Ref | Stage-1 Question | Stage-2 SR-GNT Resolution |
|---|---|---|
| `13:3` | "slaughtered to death" sounded redundant | **Retained.** Exact literal rendering of `ὡς ἐσφαγμένην εἰς θάνατον`, locked in `glossary_revelation.json` (`σφάζω`) to echo `5:6`. |
| `13:6` | Abrupt apposition `his tabernacle—those who dwell in heaven` | **Retained.** SR-GNT omits `καί` before `τοὺς ἐν τῷ οὐρανῷ σκηνοῦντας`. |
| `13:14` | Tense shift `bears ... lived` | **Retained.** Faithfully preserves present `ἔχει` + aorist `ἔζησεν`. |
| `16:16` | Pronoun ambiguity in `they assembled them` | **Retained.** Greek singular `συνήγαγεν` agrees with neuter plural `πνεύματα` (`16:14`), documented in `exegetical_note`. |
| `17:11` | Pronoun shift `it` (`17:8`) → `he himself` (`17:11` `OLV`) | **Retained.** Reflects Greek shift from neuter `τὸ θηρίον` to masculine `καὶ αὐτὸς ὄγδοός ἐστιν`. |
| `17:12` | Seemingly illogical `received a kingdom in this manner, yet ...` | **Retained.** SR-GNT actually reads `οὕτω` (A, 2053), contrasting with BYZ/ℵ `οὔπω` ("not yet"). Explicitly documented in `exegetical_note`. |
| `18:3` | `all the nations have fallen` vs. `14:8` `drink` | **Retained.** SR-GNT reads `πέπτωκαν` (perfect of `πίπτω`), creating a wordplay with `18:2` `Ἔπεσεν, ἔπεσεν`. Documented in `exegetical_note`. |
| `18:21` | `like a massive boulder` instead of "millstone" | **Retained.** SR-GNT reads `λίθον ὡς λίθον μέγαν` (ℵ*), vs. BYZ `μύλον` and A `μύλινον`. Documented in `exegetical_note`. |
| `19:2` | `ODV` triplet `true, faithful, and just` | **Retained.** Honors `glossary_revelation.json` dynamic rendering of `ἀληθινός` (`true and faithful`) + `δίκαιος` (`just`). |
| `19:5` | Missing `and` before `you who revere him` | **Retained.** Accurately follows SR-GNT omission of `καί` (vs. BYZ). |
| `19:7–8` | Quote closes at `19:7`; `19:8` unquoted | **Retained.** Correctly separates the heavenly chorus (`19:7`) from John's narrator gloss (`19:8`, `τὸ γὰρ βύσσινον...`). |
| `21:11–12` | `Her brilliance` (`21:11`) → `It had` (`21:12`) | **Retained.** Natural English transition from personified bride imagery to city architecture. |
