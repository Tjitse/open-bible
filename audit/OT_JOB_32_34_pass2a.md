# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 32–34

- **Scope:** `JOB 32:1–34:37` (`92` verses, `740` WLC/OSHB tokens — Elihu’s Opening Prose Intro & Speeches 1–2)
- **Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Translator Model:** `Gemini Neon (XHigh)` | **`auditor_model`:** `""` (left blank for Pass 3)
- **Files Audited:** `data/ot/JOB/ch_32..34.json`, `translations/ot/JOB/ch_32..34.json`
- **Edits Applied:** **`7` surgical edits across `3` chapters (`1` in `ch_32`, `4` in `ch_33`, `2` in `ch_34`)**

---

## 1. Automated Gate Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 32..34, src, tr)` | `([], [])` on **all `3` chapters** (`ch 32`, `ch 33`, `ch 34`) |
| `verify_wisdom.verify_range("JOB", range(32, 35))` | `92` vv, `86` poetic, **`0` warnings, `0` non-auditor issues** (`3` expected `missing auditor_model` for Pass 3) |
| Prose / Mixed / Poetry Locks | Prose (`32:1–5, 34:1`, `6` vv, `is_poetry: false`, `0` `\n`); Mixed 3-line **`32:6`** (`is_poetry: true`, `3` lines across all 3 tiers); Poetry (`85` vv, exact `\n` parity) |
| Divine Name & Hard Locks | `H3068=0`, `H3069=0`, `H3050=0`, `0` `LORD`; `H430=2` (`32:2; 34:9`); `H433=2` (`33:12, 26`); `H410=11` (`32:13; 33:4, 6, 14, 29; 34:5, 10, 12, 23, 31, 37`); `H7706=4` (`32:8; 33:4; 34:10, 12`); `H7585=0` |
| `32:2` False `HTa` (`אַף`) | Verified noun `אַף` (`H639`, *anger*) across all 3 tiers + explained in `32:2` note |
| Ketiv/Qere (`3/3` vv, `4` pairs) | `kq_ok: 3/3`, `kq_pairs: 4` (`33:19` `וריב`/`וְרוֹב`; `33:21` `ושפי`/`וְשֻׁפּוּ`; `33:28` double `נפשי`/`נַפְשׁוֹ`, `וחיתי`/`וְחַיָּתוֹ`) — Qere in main tiers, Ketiv documented in notes |
| Theological & Lexical Locks | `33:23–24` *mediator angel* (`מַלְאָךְ מֵלִיץ`) + *ransom* (`כֹפֶר`); `34:17, 24` `כַּבִּיר` (*Mighty One* / *mighty*) |
| False OSHB Morph Tags Caught | `32:2` `HTa` (`אַף` noun `H639`); `32:4` `Sp1cp` (`מִמֶּנּוּ` = `3ms`); `34:11` `Sp1cp` (`יַמְצִאֶנּוּ` = `3ms`); `34:29` `Sp1cp` (`יְשׁוּרֶנּוּ` = `3ms`) |
| Verbatim Swete `LXX-B` Quotes | **100% verbatim** against `data/ot/JOB/ch_32..34.json` (`32:17` intentionally cross-references v. `18` opening `Πάλιν λαλήσω·`, verbatim in v. `18`) |
| WLC `Job.xml` Markings & Cross-Refs | Verified all `x-pe` (`32:1, 5`), `x-samekh` (`33:33; 34:37`), `x-paseq` (`32:2, 6[2×]; 33:15, 23, 26, 27; 34:10, 19, 20, 29`), `n="1"` (`32:6`), `n="c"` (`34:10, 19, 22`), and `32` biblical cross-references verbatim against `data/ot/` |
| DSS Extant Bounds | `4Q99` (`32:3–4; 33:10–11, 23–30; 34:28–29`), `2Q15` (`33:28–30`), `11Q10` (`17:14–42:11`) — all strictly within DJD bounds |
| Hygiene Gates | `0` ASCII quotes; balanced curly quotes (`33:9–11`, `34:5–6`, `34:31–32` follow bookwide multi-verse quote style); `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` meta-language; `word_ratio` within `[0.85, 4.20]` |

---

## 2. Programmatic Frequency & Hapax Verification (`data/ot/`)

| Strong’s / Lemma | Claim in Notes | Verified WLC `data/ot/` Result | Status |
|---|---|---|---|
| `H1843` `דֵּעַ` (`32:6`) | `5×` in Job 32–37, nowhere else | `5` OT: `JOB 32:6, 10, 17; 36:3; 37:16` | PASS |
| `H405` `אֶכֶף` (`33:7`) | hapax | `1` OT: `JOB 33:7` | PASS |
| `H2643` `חַף` (`33:9`) | hapax | `1` OT: `JOB 33:9` | PASS |
| `H8569` `תְּנוּאָה` (`33:10`) | elsewhere only `Num 14:34` | `2` OT: `NUM 14:34; JOB 33:10` | PASS |
| `H2092` `זָהַם` (`33:20`) | hapax | `1` OT: `JOB 33:20` | PASS |
| `H6308` `פָּדַע` (`33:24`) | hapax | `1` OT: `JOB 33:24` | PASS |
| `H7375` `רֻטֲפַשׁ` (`33:25`) | unique quadriliteral | `1` OT: `JOB 33:25` | PASS |
| `H502` `אָלַף` (`33:33`) | `3×` Job (`15:5; 33:33; 35:11`), else `Prov 22:25` | `4` OT: exact match | PASS |
| `H2274` `חֶבְרָה` (`34:8`) | hapax | `1` OT: `JOB 34:8` | PASS |
| **`H3524` `כַּבִּיר` (`34:17`)** | `8` of `10` OT times in Job | **`7` of `10` OT in `JOB` (`8:2; 15:10; 31:25; 34:17, 24; 36:5 [2×]`) + `3` in `ISA` (`16:14; 17:12; 28:2`)** | **FIXED** |
| `H4566` `מַעְבָּד` (`34:25`) | only here in Heb; Aram. `Dan 4:34` | `1` OT Heb (`JOB 34:25`); Aram. `H4567` at `DAN 4:34` (= EV `4:37`) | PASS (+EV ref added) |
| `H15` `אָבִי` (`34:36`) | hapax | `1` OT: `JOB 34:36` | PASS |

---

## 3. Itemized Surgical Edits Applied

1. **`JOB 32:9` (`literary`)** — Removed unattested `only` from `It is not only the aged who are wise` → **`It is not the great in years who are wise,`** to preserve MT negation (`לֹא־רַבִּים יֶחְכָּמוּ`, not `לֹא רַק`) and keep `רַבִּים` (*great in years*) distinct from `זְקֵנִים` (*elders*).
2. **`JOB 33:1` (`exegetical_note`)** — Clarified Elihu’s vocative addresses of Job by name: `(אִיּוֹב, here and v. 31).` → **`(אִיּוֹב, here, v. 31, and 37:14).`**
3. **`JOB 33:20` (`exegetical_note`)** — Added verbatim Swete `LXX-B` note documenting the unnegated inversion in line 2: **`καὶ ἡ ψυχὴ αὐτοῦ βρῶσιν ἐπιθυμήσει·`** (*“and his soul will desire food”*).
4. **`JOB 33:25` (`analytical` + `exegetical_note`)** — Tightened `OAV` from jussive-sounding `Let become-fresh ... let him return` to **`Becomes-fresh his flesh more-than youth; / he returns to [the] days of his youthful-vigor.`** to reflect passive perfect `רֻטֲפַשׁ` (`HVQp3ms`), and added note explaining both resultative/gnomic indicative and precative-perfect readings.
5. **`JOB 33:28` (`exegetical_note`)** — Clarified that Swete `LXX-B` `σῶσον ψυχήν μου...` renders MT perfect `פָּדָה` as imperative **`σῶσον`, ‘save’**, rather than echoing `פָּדָה` directly.
6. **`JOB 34:17` (`exegetical_note`)** — Corrected `H3524` (`כַּבִּיר`) OT count from `8 of its 10` to **`7 of its 10 Hebrew Bible times in Job (8:2; 15:10; 31:25; 34:17, 24; 36:5 [2×]; the other 3 stand in Isa 16:14; 17:12; 28:2)`**.
7. **`JOB 34:25` (`exegetical_note`)** — Added EV versification: `Dan 4:34` → **`Dan 4:34 [EV 4:37]`**.

---

## 4. Notable Verified Strengths & Pass 3 Handoff Notes

- Strong poetic fidelity, clean-room originality, and zero modern commercial echoes throughout Elihu’s speeches.
- `32:3` *tiqqun soferim* rabbinic tradition accurately noted.
- All `3` K/Q verses (`4` pairs: `33:19, 33:21, 33:28 [double]`), `33:23–24` mediator angel + ransom, and `34:17/24` `כַּבִּיר` echo are faithfully rendered and annotated.
- **`auditor_model` remains `""`** across `ch_32.json`, `ch_33.json`, and `ch_34.json`, ready for Pass 3 sign-off.
