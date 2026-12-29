# Wave C: Two-Stage Blind Back-Translation Audit — Luke 17–24 (`LUK 17–24`)

- **Scope:** `c:\documentary\open-bible\translations\nt\LUK\ch_17.json` – `ch_24.json` (8 chapters)
- **Protocol:** Strict Two-Stage Blind Audit
  - **Stage 1 (Blind):** Extracted and read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 8 chapters without consulting `data/nt/LUK/`, `analytical` (`OAV`), or `exegetical_note`. Scanned mechanically for brackets, straight ASCII quotes, unbalanced curly quotes, doubled words, whitespace anomalies, and narrative historical presents in `OLV`.
  - **Stage 2 (Greek Verification & Surgical Fixes):** Cross-checked every Stage 1 flag—plus glossary locks (`glossary_synoptics_acts.json`), inter-verse punctuation seams, quote nesting, and `exegetical_note` formatting (stray `*italic*` markdown and ASCII papyrus sigla)—against raw SR-GNT Greek (`data/nt/LUK/ch_17.json`–`ch_24.json`), `OAV`, `exegetical_note`, and `CHARTER.md`.
- **Total Exact Edits Applied:** **18 surgical fixes** (17 `OLV`, 1 `ODV`, 0 `OAV`, 0 `exegetical_note`)
- **Automated Audit Result:** **0 errors, 0 warnings** (`export_nt.audit_chapter` across `LUK 17`–`LUK 24`)

---

## 1. Itemized Surgical Fixes (18 Total)

| # | Ref | Tier | Before | After | Greek & Audit Rationale |
|---|---|---|---|---|---|
| 1 | `LUK 18:22` | `OLV` | `Still one thing remains lacking in you:` | `Still one thing is lacking to you:` | Greek `Ἔτι ἕν σοι λείπει·`. Removes tautology (“remains lacking”) and corrects preposition from “in you” to dative “to you” (`σοι`), avoiding modern-version echo. |
| 2 | `LUK 18:25` | `OLV` | `thread the eye of a needle` | `pass through the eye of a needle` | Greek `διὰ τρήματος βελόνης εἰσελθεῖν`. Fixes strained English collocation (a camel does not “thread” the eye of a needle) with dignified clean-room phrasing. |
| 3 | `LUK 19:4` | `OLV` | `to view him,` | `to see him,` | Greek `ἵνα ἴδῃ αὐτόν`. Replaces stiff collocation (“to view him”) with natural, exact English. |
| 4 | `LUK 19:8` | `OLV` | `Zacchaeus stood firm and told the Lord,` | `Zacchaeus stood up and told the Lord,` | Greek `Σταθεὶς δὲ, Ζακχαῖος εἶπεν πρὸς τὸν Κύριον`. Removes ungrounded over-interpretation (“stood firm”); aorist participle `σταθείς` denotes standing up to speak publicly. |
| 5 | `LUK 20:18` | `OLV` | `it will grind to chaff.’` | `it will crush and scatter like chaff.’` | Greek `λικμήσει αὐτόν`. Fixes broken English collocation (“grind to chaff”—chaff is winnowed, not ground) while preserving both Dan 2:35/44 pulverizing and winnowing imagery. |
| 6 | `LUK 20:20` | `OLV` | `pretended to be sincere,` | `pretended to be righteous,` | Greek `ὑποκρινομένους ἑαυτοὺς δικαίους εἶναι`. Fixes genuine lexical shift/softening: `δίκαιος` means *righteous* (aligned with `OAV` and glossary `δικαιοσύνη`/`δίκαιος`), not *sincere* (`εἰλικρινής`). |
| 7 | `LUK 21:21` | `OLV` | `must depart out,` | `must depart from it,` | Greek `ἐκχωρείτωσαν`. Eliminates redundant tautology (“depart out”) while preserving the `ἐκ-` force of evacuation from Jerusalem. |
| 8 | `LUK 22:4` | `OLV` | `and he went off` | `And he went off` | Inter-verse punctuation/capitalization fix: `22:3` `OLV` ends with a period (`.`), matching SR-GNT and `OAV` (`Καὶ ἀπελθὼν...`). |
| 9 | `LUK 22:46` | `OLV` | `lest you enter into testing.’` | `lest you enter into temptation.’` | Greek `ἵνα μὴ εἰσέλθητε εἰς πειρασμόν`. Eliminates internal lexical drift breaking the 6-verse Gethsemane inclusio with `22:40` (`OLV` `temptation`; `OAV` and `ODV` already matched across both verses). |
| 10 | `LUK 23:16` | `ODV` | `So I will have him punished and set him free.’` | `So I will have him flogged and set him free.’` | Greek `Παιδεύσας οὖν αὐτὸν, ἀπολύσω`. Eliminates internal lexical drift and softening against the identical repeated sentence in `23:22` (`ODV` `flogged`; `OLV` `flogged` in both). |
| 11 | `LUK 23:29` | `OLV` | `breasts that never gave suck!”` | `breasts that never nursed!”` | **Text-critical variant bleed fix.** SR-GNT reads `ἔθρεψαν` (‘nourished / nursed’, `𝔓⁷⁵, ℵ, B, C*, L`), whereas Byzantine `𝔐` reads `ἐθήλασαν` (‘gave suck’). Replaces archaic Byzantine rendering with SR-GNT reading matching `OAV` and `ODV`. |
| 12 | `LUK 23:42` | `OLV` | `remember me as you come into your kingdom!’` | `remember me when you come into your kingdom!’` | Greek `ὅταν ἔλθῃς εἰς τὴν βασιλείαν σου`. `ὅταν` + aorist subjunctive denotes indefinite temporal point (“when”), not simultaneous “as.” Retains SR-GNT `into` (`εἰς`) vs. Byzantine `ἐν`. |
| 13 | `LUK 23:46` | `OLV` | `he breathed out his last.` | `he breathed his last.` | Greek `ἐξέπνευσεν`. Removes awkward blended pleonasm (“breathed out his last”), matching `ODV` and dignified idiomatic English. |
| 14 | `LUK 24:1` | `OLV` | `the spices they had readied.` | `the spices they had prepared.` | Greek `ἃ ἡτοίμασαν ἀρώματα`. Fixes internal lexical drift across adjacent verse boundary `23:56` (`prepared spices`) → `24:1`, matching `OAV` and `ODV`. |
| 15 | `LUK 24:5` | `OLV` | `bent their faces downward to the earth;` | `bent their faces to the earth;` | Greek `κλινουσῶν τὰ πρόσωπα εἰς τὴν γῆν`. Eliminates redundant tautology (“bent ... downward to the earth”). |
| 16 | `LUK 24:34` | `OLV` | `the Lord was raised, and has appeared to Simon!’` | `the Lord was raised, and appeared to Simon!’` | Greek `Ὄντως ἠγέρθη ὁ Κύριος, καὶ ὤφθη Σίμωνι`. Restores uniform verbal aspect for two coordinated **aorist** passives (`was raised ... appeared`), matching `OAV` and `ODV`. |
| 17 | `LUK 24:41` | `OLV` | `‘Do you have anything edible here?’` | `‘Do you have any food here?’` | Greek `Ἔχετέ τι βρώσιμον ἐνθάδε;`. Replaces overly clinical “edible” with natural, dignified, clean-room English. |
| 18 | `LUK 24:44` | `OLV` | `the Prophets, and Psalms must be fulfilled.’` | `the Prophets, and the Psalms must be fulfilled.’` | Greek `ἐν τῷ νόμῳ Μωϋσέως, καὶ τοῖς προφήταις, καὶ ψαλμοῖς`. Restores natural English article parallelism for the tripartite canon in `OLV` (matching `ODV`), while keeping `OAV` anarthrous. |

---

## 2. Notable Stage 1 Flags Verified & Intentionally Retained

- **`LUK 17:35` `OLV` (`yet`):** Faithfully renders `δέ` (vs. `καί` in `17:34`).
- **`LUK 19:26–27` `OAV`/`OLV` (no inner quotes):** Deliberately preserves the Greek syntactic merger where `Λέγω ὑμῖν` without `εἶπεν` transitions seamlessly from the king to Jesus’s direct address to the crowd (documented in note).
- **`LUK 20:36` `OLV` (`children of God ... children of the resurrection`):** Consistent with `glossary_synoptics_acts.json` (plural inclusive `υἱοί` for redeemed children, cf. Matt 5:9) and documented in note.
- **`LUK 23:53` `OLV` (`it` → `it` → `him`):** Deliberate, faithful reflection of SR-GNT’s tender pronoun shift from neuter `αὐτό` to masculine `αὐτόν` (`𝔓⁷⁵, ℵ, B, C*, L`; documented in note).
- **`LUK 24:32` `OLV`/`ODV` (no `within us`):** SR-GNT (`B, D`) omits `ἐν ἡμῖν` (present in `𝔓⁷⁵, ℵ, A, L, W, 𝔐`; documented in note).
- **`LUK 24:38` `OLV` (singular `heart`):** SR-GNT reads collective singular `ἐν τῇ καρδίᾳ ὑμῶν` (vs. Byzantine plural `καρδίαις`).
- **`LUK 23:34` `exegetical_note` (`*`):** Two authentic manuscript asterisks (`D*` and `ℵ*`), NOT markdown italics; 0 stray italics and 0 ASCII papyrus sigla across all 8 chapters.
- **Rule 1 (Narrative Historical Presents):** Verified 0 present-tense narrative historical presents inside `OLV` narrator prose across `LUK 17–24` (e.g., `17:37` `λέγουσιν` and `24:12` `βλέπει` are rendered in past tense in `OLV`/`ODV`).
- **Glossary Audit:** Verified consistency across `ἱερόν` vs `ναός`, `βασιλεία`, `δεῖ`, `ἰδού`, `υἱὸς τοῦ ἀνθρώπου`, `υἱὸς τοῦ Θεοῦ`, `Πνεῦμα Ἅγιον`, `δοῦλος` (`slave`), `διδάσκαλος` (`Teacher`) vs `ἐπιστάτης` (`Master`), `ἀμήν` (`Truly`), `συνέδριον` (`Sanhedrin`), `Σατανᾶς`/`διάβολος`, `σάββατον`, and `ἀδελφός`/`ἀδελφοί`.

---

## 3. Pass B Locks & Text-Critical Constraints Verification

| Constraint | Status | Verified Text / State |
|---|---|---|
| `LUK 18:17` `OLV` Pass B Lock | **PASS (verbatim)** | `Truly I say to you, whoever does not receive the kingdom of God like a little child will by no means enter it.` |
| `LUK 20:17` `OLV` Pass B Lock | **PASS (verbatim)** | `“The stone the builders rejected` / `has become the cornerstone”?` |
| `LUK 21:33` `OLV` Pass B Lock | **PASS (verbatim)** | `Heaven and earth will pass away, yet my words shall by no means pass away.` |
| `LUK 17:36` (`omitted_both`) | **PASS** | Enclosed in `[[ ... ]]` in all tiers (`byzantine_only: false`). |
| `LUK 22:43, 22:44, 23:17` (`byzantine_only: true`) | **PASS** | Enclosed in `[[ ... ]]` in all tiers (`byzantine_only: true`). |
| `LUK 23:34` (shorter SR-GNT reading) | **PASS** | Omits `23:34a`; documented in note. |
| `LUK 23:35, 24:12, 24:51` (SR-GNT readings) | **PASS** | Preserved untouched as documented. |

---

## 4. Automated Chapter Audit (`export_nt.audit_chapter`)

```
LUK 17: ([], [])  -> 0 errors, 0 warnings
LUK 18: ([], [])  -> 0 errors, 0 warnings
LUK 19: ([], [])  -> 0 errors, 0 warnings
LUK 20: ([], [])  -> 0 errors, 0 warnings
LUK 21: ([], [])  -> 0 errors, 0 warnings
LUK 22: ([], [])  -> 0 errors, 0 warnings
LUK 23: ([], [])  -> 0 errors, 0 warnings
LUK 24: ([], [])  -> 0 errors, 0 warnings
TOTAL:  0 errors, 0 warnings
```
