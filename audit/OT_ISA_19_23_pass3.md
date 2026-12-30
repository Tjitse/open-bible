# Pass 3 Two-Stage Blind Back-Translation Audit Report — Isaiah (`ISA`) 19–23

- **Scope:** `ISA 19–23` (`5` chapters, `91` verses, `1,150` WLC/OSHB tokens)
- **Files Audited, Edited & Certified:** `translations/ot/ISA/ch_19.json` – `ch_23.json`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Certified `auditor_model` Stamp (exact on all `5` files):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`, WLC/OSHB (`data/ot/ISA/ch_19..23.json`), Swete LXX-B, Qumran DSS (`1QIsaᵃ` notes-only).

---

## 1. Stage 1 — Blind Back-Translation Read (Pre-Source)

All `91` verses (`analytical`, `literary`, `dynamic`) and all `13` pericope titles across `ISA 19–23` were read completely blind before opening Hebrew source files, Swete LXX-B, `brief_ISA.md`, `glossary_major_prophets.json`, or `exegetical_note`s. Key flags raised blind for Stage 2 source check:

- `19:5` `ODV` phrase `"the Nile sea"` sounded awkward/redundant.
- `19:12` `OAV` archaic particle `"pray"` (`נָא`); check `"let them know"` nuance.
- `19:17` `OAV` bare intransitive `"will dread"` sounded incomplete/ungrammatical.
- `20:2` `OAV` `"shall"` (verify allowed outside `OLV`/`ODV`) and `20:2–6` running quote balance.
- `21:2` `OLV` present tense `"I bring to an end"` vs. `OAV`/`ODV`; `ODV` naming `"Babylon"` early before the dramatic reveal of `21:9`.
- `21:3` privative `מִן` (`"from hearing / seeing"` vs. `"too ... to"`).
- `21:5` infinitive absolutes + `"spreading the rug"` crux; `21:8` `"cried [like] a lion"` crux; `21:14` tense/mood of `קִדְּמוּ`.
- `22:15–24` running quote balance (`“` in `22:15`, `‘` in `22:16`, closing `’”` in `22:24`).
- `22:16` (`2ms → 3ms`) and `22:19` (`1cs → 3ms`) pronoun shifts in `OAV`/`OLV` (smoothed in `ODV`).
- `23:2` `OAV` ungrammatical double object (`"[whom the] merchants ... filled [enriched] you!"`).
- `23:12` impersonal `"it will not rest for you"`; `23:13` number shift (`they` vs. `he`) and K/Q check.
- `23:15` `ODV` anticipatory `"forgotten prostitute"` before `23:16`.

---

## 2. Stage 2 — Source Check & Surgical Fixes Applied (`9` Edits Across `4` Chapters)

Every genuine, source-verified issue was corrected directly in JSON (`0` gratuitous churn):

| Ref | Tier / Field | Before | After | Source Basis |
|---|---|---|---|---|
| `19:1` | `exegetical_note` | `Ps 68:5; 104:3` | `Ps 68:5 [EV 68:4]; 104:3` | MT-vs-EV versification consistency matching `19:2, 11, 15, 25; 22:4, 22; 23:8, 17, 18` |
| `19:5` | `ODV` | `The waters of the Nile sea will dry up, / and the great river will grow parched and empty.` | `The waters of the sea will dry up, / and the Nile will grow parched and empty.` | Eliminates awkward `"Nile sea"` mashup while cleanly rendering `הַיָּם` and `נָהָר` |
| `19:12` | `OAV` | `Let them declare, pray, to you,` | `Let them declare, please, to you,` | Replaces archaic particle `"pray"` (`נָא`, `H4994`), aligning with `OAV`'s own note and `ISA 1–18` |
| `19:17` | `OAV` | `will dread,` | `will be-in-dread,` | Fixes bare intransitive English `"will dread"` and matches `OAV` `19:16` (`פָּחַד`, `H6342`) |
| `21:2` | `OLV` | `All the groaning she caused, I bring to an end.` | `All the groaning she caused I have brought to an end.` | Reflects Hiphil prophetic perfect `הִשְׁבַּתִּי` and removes intrusive comma |
| `21:2` | `ODV` | `I will put an end to all the groaning Babylon has caused.` | `I will put an end to all the groaning she has caused.` | Preserves the poetic reveal of Babylon at `21:9` (consistent with `21:1` note) |
| `22:16` | `exegetical_note` | *(ended after Silwan inscription)* | Appended sentence noting `2ms → 3ms` shift (`לְּךָ` → `קִבְרוֹ` / `לוֹ`) | Matches `22:19` note; explains preserved apostrophe shift in `OAV`/`OLV` |
| `23:2` | `OAV` | `[whom the] merchants of Sidon, crossing [the] sea, / filled [enriched] you!` | `[the] merchants of Sidon, crossing [the] sea, / filled [enriched] you!` | Fixes ungrammatical double-object anacoluthon; faithful to independent clause `סֹחֵר צִידוֹן עֹבֵר יָם מִלְאוּךְ` |
| `23:15` | `ODV` | `the song of the forgotten prostitute:` | `the song of the prostitute:` | Faithful to MT `כְּשִׁירַת הַזּוֹנָה`; avoids pre-empting `23:16` (`זוֹנָה נִשְׁכָּחָה`) |

**Verified & Intentionally Retained (No Edit Needed):**
- `20:2` `OAV` `"shall"` (faithful modal imperfect `תַחֲלֹץ`; matches `ISA 1–18` `OAV` convention; `0` `shall` in `OLV`/`ODV`).
- `21:3` `OAV` literal `"from hearing / seeing"` (with privative `מִן` lucidly rendered in `OLV`/`ODV` and explained in note).
- `21:9` `OAV` `"riders of men"` (preserves parallel with `21:7` `"riders of donkey, riders of camel"`).
- `22:16` (`2ms → 3ms`) and `22:19` (`1cs → 3ms`) shifts in `OAV`/`OLV` (genuine MT features; smoothed in `ODV`).
- `22:15–24` running quotes (`“` opened `22:15`, `‘` opened `22:16`, closed `’”` at `22:24`) and `20:2–6` quotes verified balanced.
- `19:18` `1QIsaᵃ` (`עיר החרס`, *City of the Sun*) and `21:8` `1QIsaᵃ` (`הרואה`, *the seer/lookout*) verified extant, notes-only.
- `19:14, 19` `OLV` `"midst"` and `23:7` `OLV` `"sojourn"` retained as appropriate elevated literary register.

---

## 3. Hard-Lock & Automated Verification Summary

| Check | Result | Status |
|---|---|---|
| Chapters / Verses / Tokens | `5` ch / `91` vv / `1,150` tokens | PASS |
| Prose vs. Poetry | Prose `20:1–6` (`6` vv, `0` `\n`); Poetry `85` vv (exact `\n` parity across `OAV`/`OLV`/`ODV`) | PASS |
| `H3068` + `H3069` Parity | `H3068 = 30` (`19`:17, `20`:2, `21`:2, `22`:4, `23`:5) + `H3069 = 4` (`22:5, 12, 14, 15`) = `34` exact (`OAV` `YHWH=34`, `OLV` `Yahweh=34`, `ODV` `Yahweh=34`; `0` `LORD`) | PASS |
| Compound `אֲדֹנָי יְהוִה` | `4/4` (`22:5, 12, 14, 15`): `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) | PASS |
| Masoretic *Ketiv/Qere* | `2/2` noted (`23:12` `כתיים`/`כִּתִּים`, `23:13` `בחיניו`/`בַחוּנָיו`) | PASS |
| Quotes & Typography | `0` ASCII quotes (`"`, `'`), 100% balanced curly quotes (`“”`/`‘’`) | PASS |
| `OLV`/`ODV` Prohibitions | `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]` brackets | PASS |
| Cleanliness & Meta-Language | `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | PASS |
| `export_bible.audit_ot_chapter` | `ISA 19–23` all returned `([], [])` | PASS |
| `verify_major_prophets.py ISA` | `0` errors of any kind on `ISA 19–23` (`auditor_model: 23/66`) | PASS |
| Exact `auditor_model` Stamp | Verified exact match on all `5/5` files (`ch_19.json` – `ch_23.json`) | PASS |

**Certification:** **PASS — Certified for release (`ISA 19–23`).**
