# Pass 2 Independent Adversarial Fidelity & Clean-Room Audit — Gospel of John, Chapter 5

- **Input Draft:** `translations/nt/JHN/drafts/ch_05.json` (`translator_model`: `Gemini Carbon (High)`)
- **Canonical Output:** `translations/nt/JHN/ch_05.json` (`auditor_model`: `Gemini Helium (High)`)
- **Base Text & References:** `data/nt/JHN/ch_05.json` (SR-GNT, 47 verses including Byzantine-only `5:4`), `data/nt/JHN/glossary.json` (64 locked lemmas), `data/nt/JHN/major_variants_guide.json` (`VAR-5.2`, `VAR-5.3b-4`), `CHARTER.md`
- **Audit Verdict:** **PASS** (after 8 translation fixes + typographic curly-quote conversion across 38 `exegetical_note` entries)

## 1. Automated Verification Summary
| Check | Result |
|---|---|
| JSON validity & schema (`book_code, chapter, translator_model, auditor_model, pericopes, verses`) | PASS |
| Verse count & continuity | 47 / 47 contiguous (`5:1–47`) |
| Pericope coverage | 3 pericopes covering `5:1–47` (`P1: 1–18`, `P2: 19–30`, `P3: 31–47`) |
| `byzantine_only` alignment | PASS (`5:4` = `true`, all others `false`) |
| `5:4` double brackets `[[ ... ]]` | PASS across ALL THREE tiers (`analytical`, `literary`, `dynamic`) |
| Straight ASCII quotes (`'`, `"`) | 0 across all tiers, notes, and pericope titles (38 notes converted) |
| Balanced brackets `[ ]`, parens `( )`, curly quotes `‘ ’` / `“ ”` | PASS (0 mismatches / 0 unclosed multi-verse quotes) |
| English-to-Greek word count ratio (`0.65x–2.80x`) | `0.92x–2.00x` (avg OAV `1.35x`, OLV `1.32x`, ODV `1.39x`); `5:4` vs. `byzantine_text` (27 words): OAV `1.41x`, OLV `1.33x`, ODV `1.37x` |

## 2. Critical Variant & Glossary Verification
- **`VAR-5.2` (John 5:2):** PASS. All three tiers follow SR-GNT `Βηθσαϊδά` (`Bethsaida [or: Bethesda]` in OAV, `Bethsaida [Bethesda]` in OLV, `Bethsaida [traditionally Bethesda]` in ODV), and `exegetical_note` thoroughly documents `Βηθσαϊδά` ($\mathfrak{P}^{75}$, B, W, Ψ), `Βηθζαθά` ($\aleph$, L, 33), and `Βηθεσδά` (A, C, $\Theta$, $\mathfrak{M}$) corroborated by the Qumran Copper Scroll (`3Q15 XI.12`).
- **`VAR-5.3b-4` (John 5:3–4):** PASS.
  - `5:3` translates the shorter SR-GNT base text without `waiting for the moving of the water` (ODV trimmed `"large"` so as not to imply Byzantine `πολύ`).
  - `5:4` carries `"byzantine_only": true`, translates `byzantine_text` faithfully inside double square brackets `[[ ... ]]` across all three tiers (preserving imperfect aspect `was descending / was stirring-up / was becoming / was being held-fast`), and clearly explains earliest omission ($\mathfrak{P}^{66}, \mathfrak{P}^{75}, \aleph, \text{B}, \text{C}^*, \text{D}, \text{W}^{supp}, \text{T}, 0125$, Old Latin, `syr^c`, Coptic), obeli/asterisks, and the four non-Johannine hapax legomena (`κατὰ καιρόν`, `ταραχή`, `δήποτε`, `νόσημα`).
- **Locked Johannine lemmas verified:** `Ἰουδαῖος` (`#21`, festival in `5:1` vs. Jerusalem religious authorities in `5:10, 15–18`), `ὕδωρ` (`#44`, vv. 4, 7), `κρίνω / κρίσις` (`#35`, vv. 22, 24, 27, 29–30), `πέμπω / ἀποστέλλω` (`#48`, vv. 23–24, 30, 33, 36–38), `υἱὸς τοῦ ἀνθρώπου` (`#26`, v. 27 with `[the]` bracket marking anarthrous Greek), `νεκρός / ἀνάστασις` (`#52`, vv. 21, 25, 29), `ὥρα / νῦν` (`#37`, vv. 25, 28, 35), `ἀμὴν ἀμήν` (`#42`, vv. 19, 24–25), `φιλέω` (`#34`, v. 20), `δόξα` (`#16`, vv. 41, 44), `μαρτυρία / μαρτυρέω` (`#7`, vv. 31–34, 36–37, 39), `ἐξουσία` (`#13`, v. 27), `μένω` (`#23`, v. 38), `λόγος` (`#1`, vv. 24, 38), `γράφω` (`#61`, v. 46).
- **Other SR-GNT vs. Byzantine checks:** `5:1` anarthrous `ἑορτή`, `5:5` `αὐτοῦ`, `5:8` `Ἔγειρε`, `5:10` `καί ... σου`, `5:11` `ὃς δέ`, `5:12` clipped `Ἆρον καὶ περιπάτει`, `5:16` omits `καὶ ἐζήτουν αὐτὸν ἀποκτεῖναι`, `5:17` omits `Ἰησοῦς`, `5:19` `ἔλεγεν`, `5:25/28` active futures `ἀκούσουσιν / ζήσουσιν`, `5:27` omits ascensive `καί`, `5:30` omits `πατρός`, `5:36` `μείζων`, `δέδωκέν`, `ἃ ποιῶ`, `5:37` `ἐκεῖνος`, `5:44` `τοῦ μόνου Θεοῦ`.

## 3. Itemized Audit Changes

### A. Translation Fidelity, Emphatic Pronouns & Clean-Room Polish
| Verse | Tier | Issue Found | Fix Applied |
|---|---|---|---|
| **5:3** | ODV | `"a large crowd"` inadvertently echoed Byzantine `πλῆθος πολύ` rather than SR-GNT `πλῆθος` | Changed to `"a crowd of sick people"` |
| **5:7** | OAV | Slightly awkward `"in [the time] which I myself am coming"` | Clarified to `"in [the time in] which I myself am coming"` |
| **5:19** | OLV | `"nothing of his own accord"` / `"whatever the Father does"` echoed ESV cadence | Rephrased to `"Jesus therefore answered them, ‘Truly, truly, I say to you: the Son cannot act on his own initiative, but only as he sees the Father acting; for whatever the Father does, these very things the Son does in like manner."` |
| **5:20** | OAV | Flattened emphatic `ὑμεῖς` (`ἵνα ὑμεῖς θαυμάζητε`) | Changed to `"so that you yourselves may be marveling."` |
| **5:22** | OLV | Dropped conjunctive `Οὐδέ` (`For neither`) and closely echoed ESV | Changed to `"For neither does the Father himself judge anyone; rather, he has committed all judgment to the Son,"` |
| **5:30** | OLV | Closely echoed ESV `"I can do nothing on my own. As I hear, I judge, and my judgment is just, because I seek not my own will, but the will of him who sent me."` | Rephrased to `"I cannot act on my own authority; just as I hear, I judge, and my judgment is righteous, because I do not seek my own will, but the will of the One who sent me."` |
| **5:35** | OAV | Flattened emphatic `ὑμεῖς` (`ὑμεῖς δὲ ἠθελήσατε`) | Changed to `"yet you yourselves willed"` |
| **5:45** | OLV | `"on whom you have set your hope"` echoed ESV verbatim | Changed to `"in whom you have placed your hope."` |

### B. Typographic Quote Normalization in `exegetical_note` (38 verses)
Converted all straight ASCII single quotes (`'`) to typographic curly quotes (`‘` / `’`) in 38 `exegetical_note` entries: `5:1, 2, 3, 5, 6, 7, 8, 10, 11, 12, 13, 14, 16, 17, 18, 20, 21, 22, 23, 24, 25, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 39, 40, 42, 44, 45, 46, 47`. Verified zero remaining straight quotes or misdirected curly quotes anywhere in `ch_05.json`.
