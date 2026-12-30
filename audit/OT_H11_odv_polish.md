# OT Batch H11 ODV Polish Report — 1 Kings 1–7 (`1KI ch_01`–`ch_07`)

**Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/1KI/ch_01.json` through `ch_07.json` (7 chapters, 268 verses).  
**Division Glossary:** `reader\data\HISTORICAL_glossary.json` (23 `1KI`-relevant entries consulted).  
**Numbering:** MT versification (`1KI 4` = 20 vv.; `1KI 5` = 32 vv., corresponding to EV 4:21–5:18).  
**Register:** Dignified, uncontracted modern English suited to Solomon's accession (`1KI 1–2`), the Gibeon dream and judicial wisdom (`1KI 3`), administrative rosters (`1KI 4`), international diplomacy (`1KI 5`), and Temple architecture (`1KI 6–7`).

---

## Section 1: Before/After Non-`dynamic` SHA-256

Computed across all non-`dynamic` top-level metadata and verse fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, etc.) for `ch_01.json`–`ch_07.json` serialized deterministically (`sort_keys=True, ensure_ascii=False`).

| Check | SHA-256 |
|---|---|
| **Before** | `5e95e324041b56cfbbfc62436c8769bca5dce4cdb0467a855c113bf312b43096` |
| **After** | `5e95e324041b56cfbbfc62436c8769bca5dce4cdb0467a855c113bf312b43096` |
| **Status** | **IDENTICAL (100% non-`dynamic` preservation verified)** |

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Chapter | Verses | Updated | OLV Words | ODV Before | ODV After | Delta (ODV) | vs. OLV | `;` | `—` | `>=32w` | Ratio Min–Max | `shall` | `LORD` | Contractions |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `1KI 1` | 53 | 29 | 1,441 | 1,398 | 1,286 | -112 | -155 | 1→0 | 7→0 | 7→0 | 1.07–2.11 | 0 | 0 | 0 |
| `1KI 2` | 46 | 18 | 1,432 | 1,358 | 1,266 | -92 | -166 | 2→0 | 10→0 | 8→0 | 0.88–2.86 | 0 | 0 | 0 |
| `1KI 3` | 28 | 11 | 835 | 827 | 785 | -42 | -50 | 1→0 | 9→0 | 4→0 | 1.00–2.25 | 0 | 0 | 0 |
| `1KI 4` | 20 | 18 | 327 | 319 | 284 | -35 | -43 | 21→0 | 0→0 | 1→0 | 0.89–1.83 | 0 | 0 | 0 |
| `1KI 5` | 32 | 29 | 824 | 835 | 680 | -155 | -144 | 1→0 | 1→0 | 4→0 | 1.00–1.91 | 0 | 0 | 0 |
| `1KI 6` | 38 | 22 | 969 | 891 | 767 | -124 | -202 | 1→0 | 8→0 | 7→0 | 1.10–2.57 | 0 | 0 | 0 |
| `1KI 7` | 51 | 27 | 1,388 | 1,272 | 1,155 | -117 | -233 | 9→0 | 15→0 | 6→0 | 0.89–2.73 | 0 | 0 | 0 |
| **Total** | **268** | **154** | **7,216** | **6,900** | **6,223** | **-677** | **-993** | **36→0** | **50→0** | **37→0** | **0.88–2.86** | **0** | **0** | **0** |

*Note:* Every chapter's `ODV` is now noticeably tighter and crisper than `OLV`, including `1KI 5` (which previously ran +11 words longer than `OLV` and is now -144 words tighter).

---

## Section 3: Notable Before / After Samples

- **1KI 1:9** (em-dashes & bloat trimmed):  
  - *Before:* `Adonijah held a sacrificial feast of sheep, cattle, and fattened calves at the Stone of Zoheleth near the spring of En-rogel. He invited all his brothers—the other sons of the king—along with all the men of Judah who served in the royal court.`  
  - *After:* `Adonijah sacrificed sheep, cattle, and fattened calves at the Stone of Zoheleth near En-rogel. He invited all his brothers, the king’s sons, and all the royal officials of Judah.`
- **1KI 1:52** (semicolon eliminated, crisp balance):  
  - *Before:* `Solomon replied, “If he proves himself to be an honorable man, not a single hair of his head will fall to the ground; but if any wrongdoing is found in him, he will die.”`  
  - *After:* `Solomon replied, “If he proves himself an honorable man, not one hair will fall to the ground. But if wickedness is found in him, he will die.”`
- **1KI 2:26** (long sentence split, `Sovereign Yahweh` compound lock preserved):  
  - *Before:* `Then the king said to Abiathar the priest, “Go back to your fields in Anathoth. You deserve to die, yet I will not execute you today, because you carried the ark of Sovereign Yahweh before my father David and shared in all the hardships my father suffered.”`  
  - *After:* `Then the king said to Abiathar the priest, “Go to your estate in Anathoth. You deserve death, yet I will not execute you today. You carried the ark of Sovereign Yahweh before my father David and shared in all my father’s hardships.”`
- **1KI 3:9** (em-dash eliminated, Torah/glossary resonance restored):  
  - *Before:* `So give your servant a receptive, attentive heart to govern your people and to distinguish between right and wrong—for who could possibly govern this vast people of yours?”`  
  - *After:* `Give your servant a listening heart to govern your people and distinguish between good and evil. Who is able to govern this weighty people of yours?”`
- **1KI 4:13** (semicolon & 35w sentence resolved, ratio preserved at `1.27`):  
  - *Before:* `Ben-geber was in Ramoth-gilead; his territory included the villages of Jair son of Manasseh in Gilead as well as the district of Argob in Bashan, with its sixty large walled cities secured by bronze bars;`  
  - *After:* `Ben-geber was in Ramoth-gilead. His district included the villages of Jair son of Manasseh in Gilead and Argob in Bashan, with sixty walled cities barred with bronze.`
- **1KI 5:19** (`Therefore` opener smoothed, 43w sentence split, 2× `Yahweh` retained):  
  - *Before:* `Therefore I intend to build a temple for the name of Yahweh my God, just as Yahweh promised my father David when he said, ‘Your son, whom I will place on your throne to succeed you, will build the temple for my name.’`  
  - *After:* `I intend to build a temple for the name of Yahweh my God, fulfilling Yahweh’s promise to my father David. ‘Your son, whom I will place on your throne, will build the temple for my name.’`
- **1KI 6:6** (50w architectural sentence split into crisp dimensions):  
  - *Before:* `The lowest story of the side annex was five cubits wide, the middle story six cubits wide, and the top story seven cubits wide, because he built stepped ledges into the exterior Temple walls so that the floor beams could rest on them without piercing the walls of the Temple.`  
  - *After:* `The lowest story of the side annex was five cubits wide, the middle six, and the top seven. He built stepped ledges into the outer walls so the beams would not pierce the Temple walls.`
- **1KI 7:50** (semicolon, em-dashes, and 36w sentence resolved):  
  - *Before:* `the cups, wick trimmers, sprinkling bowls, incense dishes, and firepans of pure gold; and even the gold door sockets for the doors of the inner room—the Most Holy Place—and for the doors of the main hall.`  
  - *After:* `and the pure gold cups, wick trimmers, sprinkling bowls, incense dishes, and firepans. He also made gold sockets for the doors of the Most Holy Place and the main hall.`

---

## Section 4: Verifier & Gate Results

| Gate / Verifier | Result |
|---|---|
| `export_bible.audit_ot_chapter("1KI", ch, src, tr)` (ch 1–7) | **PASS** — `errs=[], warns=[]` on all 7 chapters |
| `verify_historical.py 1KI` (whole book) | **PASS** — `PERFECT (0 errors, 0 warnings)` (`H3068=255, H3069=2`, `OAV YHWH=257, OLV Yahweh=257, ODV Yahweh=257`, `Poetry: 3/3`, `Sheol: 2/2`, `K/Q noted: 44/44`) |
| Non-`dynamic` SHA-256 preservation | **PASS** — exact match |
| Divine Name Lock (`count(Yahweh) >= count(H3068 + H3069)` per verse) | **PASS** — 0 shortfalls; 0 all-caps `LORD` |
| Compound Lock (`1KI 2:26` `Sovereign Yahweh`) | **PASS** |
| Sheol Lock (`1KI 2:6, 2:9` `Sheol`, no `grave`/`hell`) | **PASS** |
| OT Ratio Band (`[0.85, 4.20]`) | **PASS** — batch range **`0.88–2.86`** |
| Punctuation (`;`, `—`, `>=32w`) | **PASS** — `; = 0`, `— = 0`, `>=32w = 0` |
| Archaic `shall` (`\bshall\b`) | **PASS** — `0` |
| Contractions (narrative & poetry = 0; batch total = 0) | **PASS** — `0` |
| Curly Quotes (`“ ”` outer, `‘ ’` nested, balanced across every chapter) | **PASS** — 0 negative/unclosed/misnested quotes |
| ASCII quotes / single brackets `[...]` / markdown `*`/`_` / doubled words | **PASS** — all `0` |
| Unicode NFC clean | **PASS** — 0 non-NFC strings |
| Poetry `\n` parity | **PASS** — 0 `is_poetry: true` verses in ch 1–7; 0 stray `\n` in prose |
| JSON formatting (`ensure_ascii=False, indent=2` + trailing `\n`) | **PASS** — all 7 files |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| `1KI 1:9` | `Stone of Zoheleth` | `אֶבֶן הַזֹּחֶלֶת` | `Serpent’s Stone` (cf. `OLV`) | Proper name vs. etymological rendering of `זֹחֵל` (‘crawling thing / serpent’). |
| `1KI 2:8` | `cursed me bitterly` | `קִלְלַנִי קְלָלָה נִמְרֶצֶת` | `cursed me with a grievous/sickening curse` | Niphal participle of `מָרַץ` (`H4834`) conveys intense, noxious malice. |
| `1KI 3:7` | `I am only a young lad` | `וְאָנֹכִי נַעַר קָטֹן` | `I am only a young man / inexperienced youth` | Humility idiom rather than literal infancy (Solomon is already married). |
| `1KI 3:9` | `a listening heart` | `לֵב שֹׁמֵעַ` | `an understanding/discerning mind` | Preserves the literal Hebrew metaphor of obedience and attentiveness (`שָׁמַע`). |
| `1KI 6:31` | `a recessed five-sided doorframe` | `הָאַיִל מְזוּזוֹת חֲמִשִׁית` | `the lintel and doorposts formed a fifth [of the wall]` | Architectural crux: either five-stepped/pentagonal framing or a one-fifth wall opening proportion. |
| `1KI 7:7` | `from floor to ceiling` | `מֵהַקַּרְקַע עַד הַקַּרְקָע` | `from one end of the floor to the other` | Follows the widely adopted emendation `הַקֹּרוֹת` (‘rafters/ceiling’) reflected in Syriac/Vulgate and noted in `exegetical_note`. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` citations matching `ODV` wording across `1KI 1–7` remain aligned — specifically:
- `1KI 2:26`: `the ark of Sovereign Yahweh` preserved verbatim.
- `1KI 7:7`: `from floor to ceiling` preserved verbatim.
- `1KI 7:18`: `pomegranates ... on top of the pillars` ordering preserved cleanly.
- All `Yahweh` citations across `ch_01`–`ch_07` match verbatim.
