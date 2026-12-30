# Pass 2A Fidelity Audit — Amos (`AMO`) 1–5 (`86` vv)

- **Auditor:** Pass 2A Fidelity Auditor (leaving `auditor_model: ""` for Pass 3)
- **Scope:** `translations/ot/AMO/ch_01.json`–`ch_05.json` (`86` verses) vs. WLC/OSHB source (`data/ot/AMO/ch_01.json`–`ch_05.json`), Swete `LXX-B`, and `data/ot/glossary_minor_prophets.json`
- **Translator:** `Gemini Neon (XHigh)` · **`auditor_model`:** `""` across all 5 chapters
- **Final `export_bible.audit_ot_chapter("AMO", ch, src, tr)`:** `([], [])` for all `ch` in `1..5`

---

## 1. Hard Locks & Automated Hygiene Verification

| Check | Expected | Actual | Status |
|---|---|---|---|
| Prose vs. Poetry | `1:1` prose (`0` `\n`) · `85` poetic vv (`\n` parity, ratio `[0.85, 4.20]`) | `1` prose + `85` poetry, exact `\n` parity, all ratios in range | PASS |
| `H3068` (`יהוה`) | `38` (`YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | `38` exact parity, `0` `LORD` | PASS |
| `H3069` (`אֲדֹנָי יְהוִה`) | `8` (`1:8, 3:7, 3:8, 3:11, 3:13, 4:2, 4:5, 5:3`) | `8/8` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| Combined Tetragrammaton | `46` | `46` | PASS |
| `H5002` (`נְאֻם־`) | `12×` in `AMO 1–5` (`declaration-of` / `declares`) | `12/12` locked | PASS |
| `H4941` / `H6666` / `H7611` | `justice` / `righteousness` / `remnant` | `100%` locked (`5:7, 5:15, 5:24; 1:8, 5:15`) | PASS |
| `5:16` stacked title | Unique `יְהוָה אֱלֹהֵי צְבָאוֹת אֲדֹנָי` | Verified **unique** (`1×` across entire WLC `data/ot/`) | PASS |
| `1:2` motto parallel | Verbatim `JOL 4:16` (`EV 3:16`) | Verified against `data/ot/JOL/ch_04.json` | PASS |
| `5:8` // `9:6` refrain | Verbatim `הַקּוֹרֵא לְמֵי־הַיָּם ... יְהוָה שְׁמוֹ` | Verified against `data/ot/AMO/ch_09.json` | PASS |
| `3:7` `סוֹד`, `4:13` LXX, `5:25–27` | `סוֹד`, `τὸν χριστὸν αὐτοῦ`, Sikkuth/Kiyyun + Acts 7:42–43 | Verified verbatim against WLC & Swete `LXX-B` | PASS |
| Quoted Swete Greek | `97` Greek phrases checked verbatim vs. `lxx_text` | `97/97` verified (remaining `12` script diffs are acute/grave isolation, `...` ellipses, `⸂⸆⸃` markers, or `Acts 7:43` `ἐπέκεινα Βαβυλῶνος`) | PASS |
| Frequency / hapax claims | Verified against WLC `data/ot/` | All verified (`H5349=2×`, `H5781=2× [2:13]`, `H915=1×`, `H1833=1×`, `H1729=1×`, `H2038=1×`, `H7808=1×`, `H1082=4×`, `H1318=1×`, `H1930=2× [5:16]`, `H3069=21×`, `H5002=21×`, `H7611=3× in AMO`) | PASS |
| Curly quotes & typography | `0` ASCII quotes, balanced curly quotes (`max_depth=1` ch-level) | `0` ASCII quotes, chapter-level depth `0` across all 3 tiers & notes, `0` single-quote imbalances | PASS |
| Clean register | `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` `*`/`_`, `0` meta-language | `0` hits across all `86` vv | PASS |

---

## 2. Itemized Surgical Edits Applied (`9` replacements across `4` files)

No edits needed in `ch_02.json`. All edits leave `auditor_model: ""`.

1. **`AMO 1:11` (`literary`)** — Commercial echo + dropped 3ms suffix on `וְשִׁחֵת רַחֲמָיו` (*Piel* + 3ms pl.):
   - `and cast aside all compassion;` → `and destroyed his own compassion;`
2. **`AMO 1:12` (`exegetical_note`)** — Swete Greek gloss error (`τειχέων αὐτῆς` = *“of her walls”*, not *“the foundations of her walls”*):
   - `into τειχέων αὐτῆς (‘the foundations of her walls’).` → `into τειχέων αὐτῆς (‘of her walls,’ yielding ‘the foundations of her walls’).`
3. **`AMO 3:11` (`literary`)** — Singular/plural mismatch on `עֻזֵּךְ` (`עֹז`, H5797, singular):
   - `he will strip away your strongholds from you,` → `he will strip away your strength from you,`
4. **`AMO 4:1` (`dynamic`)** — Unattested padding (`so we can feast`) for `הָבִיאָה וְנִשְׁתֶּה`:
   - `“Bring us drinks so we can feast!”` → `“Bring it over, and let us drink!”`
5. **`AMO 4:1` (`exegetical_note`)** — Morphological precision (`פָּרוֹת` noun, `אַחֲרִיתְכֶן` noun + 2fp suffix, `וְהִשְׁלַכְתֶּנָה` 2fp verb):
   - `alternate with feminine plural participles and verbs (פָּרוֹת, הָעֹשְׁקוֹת, אַחֲרִיתְכֶן, תֵּצֶאנָה).` → `alternate with feminine plural nouns, participles, suffixes, and verbs (פָּרוֹת, הָעֹשְׁקוֹת, אַחֲרִיתְכֶן, תֵּצֶאנָה, וְהִשְׁלַכְתֶּנָה).`
6. **`AMO 4:3` (`exegetical_note`)** — Swete `LXX-B` transliteration error (`Ῥομμάν` with omicron):
   - `(‘to Mount Remman’).` → `(‘to Mount Romman’).`
7. **`AMO 5:16` (`dynamic`)** — Over-specification (`hire`) for `וְקָרְאוּ` (`קָרָא`, *call/summon*):
   - `and hire skilled mourners to lead the wailing.` → `and call in skilled mourners to lead the wailing.`
8. **`AMO 5:24` (`analytical`)** — Avoid NIV phrasing *“roll on”* while sharpening literal `גָּלַל`:
   - `Instead, let justice roll-on like waters,` → `Instead, let justice roll like waters,`
9. **`AMO 5:24` (`literary`)** — Remove verbatim NIV echo *“like a never-failing stream”*:
   - `and righteousness like a never-failing stream.` → `and righteousness like a perennial stream.`

---

## 3. Spot-Check Notes (No Edit Required)

- **OSHB tags correctly overridden by Pass 1:** `AMO 5:11` `מִמֶּנּוּ` (tagged `Sp1cp` in OSHB; correctly rendered 3ms *“from him”* referring to `דָּל`); `AMO 5:26` `מַלְכְּכֶם` (tagged `H4432`; rendered *“your king”*, noting consonantal/vocalic ambiguity).
- **`AMO 4:10` `מַחֲנֵיכֶם`:** Singular construct with heavy 2mp suffix (`HNcbsc/Sp2mp`, *“your camp”*); correctly rendered singular across all tiers.
- **Cross-references verified:** `Exod 22:12` (EV `22:13`), `Ps 45:9` (EV `45:8`), `Ps 89:36` (EV `89:35`), `AMO 6:8` (`בְּנַפְשׁוֹ`), `AMO 8:7` (`בִּגְאוֹן יַעֲקֹב`), `JOL 4:16` (EV `3:16`).
- **Verdict:** Ready for Pass 3 audit.
