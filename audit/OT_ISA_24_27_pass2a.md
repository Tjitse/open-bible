# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 24–27

- **Scope:** `ISA 24–27` (`69` vv, `824` WLC/OSHB tokens — *Isaiah Apocalypse*)
- **Files Audited:** `translations/ot/ISA/ch_24.json`–`ch_27.json` against `data/ot/ISA/ch_24.json`–`ch_27.json`, `sources/morphhb/wlc/Isa.xml`, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`, Swete `LXX-B`, and full 39-book OT WLC (`data/ot/`).
- **Auditor Status:** `auditor_model` intentionally left `""` across all 4 chapters for Pass 3.

---

## 1. Quantitative & Hard-Lock Verification

| Chapter | Verses | Tokens | Genre / `\n` Parity | `H3068` | `H3069` | `H3050` | `H430` | `H136` | K/Q (v/p) | `export_bible.audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| **24** | 23 | 256 | Poetry (`23/23`, exact `\n` parity) | 7 | 0 | 0 | 1 | 0 | 0/0 | `([], [])` | `""` |
| **25** | 12 | 161 | Poetry (`12/12`, exact `\n` parity) | 5 | **1** | 0 | 2 | 1 | **1/1** | `([], [])` | `""` |
| **26** | 21 | 233 | Poetry (`21/21`, exact `\n` parity) | 11 | 0 | **1** | 1 | 0 | **1/2** | `([], [])` | `""` |
| **27** | 13 | 174 | Poetry (`13/13`, exact `\n` parity) | 4 | 0 | 0 | 0 | 0 | 0/0 | `([], [])` | `""` |
| **Total** | **69** | **824** | **`69/69` poetic (`100%`)** | **27** | **1** | **1** | **4** | **1** | **2/3** | **ALL `([], [])`** | **ALL `""`** |

- **Divine Names (`29` exact parity, `0` `LORD`):**
  - `H3068` = `27` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`).
  - `H3069` = `1` (`25:8` `אֲדֹנָי יְהוִה`): `Lord YHWH` (`OAV`) / `the Lord Yahweh` (`OLV`, consistent with `3:15; 7:7; 10:23–24; 22:5, 12, 14, 15`) / `Sovereign Yahweh` (`ODV`).
  - `H3050` = `1` (`26:4` `בְּיָהּ יְהוָה`): `Yah YHWH` (`OAV`) / `Yah Yahweh` (`OLV`/`ODV`).
  - `H7585` (*Sheol*) = `0`; `H6918+H3478` (*Holy One of Israel*) = `0`.
  - `H6635` (*hosts/armies* in `יְהוָה צְבָאוֹת` at `24:23; 25:6`): `of hosts` (`OAV`/`OLV`) / `of armies` (`ODV`).
- **Masoretic *Ketiv/Qere* (`2` vv / `3` pairs — verified against `sources/morphhb/wlc/Isa.xml`):**
  - `25:10`: *Ketiv* `במי` / *Qere* `בְּמוֹ` — primary tiers follow *Qere* (`in`); `exegetical_note` cites both.
  - `26:20` (pair 1): *Ketiv* `דלתיך` / *Qere* `דְּלָתְךָ` — primary tiers follow *Qere* (`your door`, sg.); note cites both.
  - `26:20` (pair 2): *Ketiv* `יעבור` / *Qere* `יַעֲבָר` — primary tiers follow *Qere* (`passes-by` / `passes by`); note cites both.
- **Key Cruces Verified:**
  - `25:6–8`: banquet of rich fare/lees (`מְמֻחָיִם` `H4229` vs. `וּמָחָה` `H4229`), `וּבִלַּע`/`בִּלַּע` (`בָּלַע`), Swete `κατέπιεν ὁ θάνατος ἰσχύσας`, and Paul’s `1 Cor 15:54` (`Κατεπόθη ὁ θάνατος εἰς νῖκος`).
  - `26:19`: preserves MT `1cs` suffix `נְבֵלָתִי` (`my corpse [dead-bodies]` / `my dead bodies`), `טַל אוֹרֹת` (`lights [or: herbs]`), and `רְפָאִים תַּפִּיל`; notes Syriac/Targum and Swete verbatim.
  - `27:1`: `לִוְיָתָן` (`Leviathan`), `בָּרִחַ` (`fleeing`), `עֲקַלָּתוֹן` (`twisting`), `תַּנִּין` (`sea-monster [dragon]`, avoiding OSHB homograph gloss `jackal`); KTU 1.5 I 1–3 citation accurate.
  - `27:2`: LC `כֶּרֶם חֶמֶד` (`vineyard of delight`, supported by Swete `ἀμπελὼν καλός· ἐπιθύμημα`); notes `כֶּרֶם חֶמֶר` variant.
- **Hygiene & Balance:** `0` ASCII quotes, `100%` chapter- and note-level balanced curly double & single quotes (`26:1–6` multi-verse song quote balanced), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language, `0` word-ratio violations (`0.85 <= ratio <= 4.2`).
- **`verify_major_prophets.py ISA`:** **`0` non-auditor issues and `0` warnings** on `ISA 24–27` (only expected `missing auditor_model` for chs. 24–27).

---

## 2. Programmatic Verification of WLC Frequencies, Hapax Claims, `1QIsaᵃ` & Swete Greek

- **Hapax / Rare OT Frequency Claims (full 39-book WLC scan across `data/ot/`):**
  - All **`8` claimed biblical hapax legomena** verified **`1×` OT exact** (plus `1` doubled hapax): `H7591` (`24:12`), `H7334` (`24:16`, `2×` both in `24:16`), `H544` (`25:1`), `H4963` (`25:10`), `H698` (`25:11`), `H6129` (`27:1`), `H6585` (`27:4`), `H5432` (`27:8`), `H1615` (`27:9`).
  - Additional exact `1×` OT lemmas noted: `H626` (`24:22`), `H3875` (`25:7`), `H5259` (`25:7`), `H4087` (`25:10`), `H6702` (`27:4`).
  - All `2×` OT claims verified exact: `H1110` (`24:1` `ISA 24:1; NAM 2:11`), `H5363` (`24:13` `ISA 17:6; 24:13`), `H4412` (`24:20` `ISA 1:8; 24:20`), `H6724` (`25:5` `ISA 25:5; 32:2`).
  - All cross-referenced rare lemmas verified: `H219` (`4×`), `H8239` (`5×`), `H2553` (`8×`), `H3842` (`3×`), `H2535` (`6×`), `H4525` (`7×`), `H616` (`4×`), `H4213` (`4×`), `H5378` (`4×`), `H1119` (`9×`), `H7811` (`3×`), `H6694` (`3×`), `H1281` (`3×`), `H3882` (`6×`), `H2531` (`6×`), `H2561` (`1×` `DEU 32:14`), `H8570` (`5×`), `H5585` (`6×`), `H2251` (`5×`), `H2212` (`7×`), `H4654` (`3×`), `H2158` (`6×`), `H6682` (`4×`), `H6150` (`3×`).
- **Swete `LXX-B` Greek Verification:** `68` Greek runs scanned across `ch_24..27.json` → **`66/66` same-verse Swete spans matched verbatim exact**; the remaining `2` are (a) `25:8` NT citation `Κατεπόθη ὁ θάνατος εἰς νῖκος` (`1 Cor 15:54`) and (b) `27:4` cross-reference to Swete `27:3` `τεῖχος` (`ἡμέρας δὲ πεσεῖται τεῖχος`, verified verbatim in `ch_27.json` `27:3`).
- **`1QIsaᵃ` / Qumran Claims:** `0` mentions in `ISA 24–27` notes (`0` erroneous citations).
- **OSHB Automated Gloss Bugs Avoided by Translator (noted, source `data/` untouched):** `25:4` `בַּצַּר` (`pebble; flint` → `distress`), `25:5` `יַעֲנֶה` (`dwell` → `עָנָה II` `be brought low`), `25:8` `וּמָחָה` (`full of marrow` → `מָחָה I` `wipe away`), `26:10` `יֻחַן` (`be loathsome` → Hophal `חָנַן` `be shown favor`), `27:1` `הַתַּנִּין` (`jackal` → `dragon / sea-monster`), `27:10` `וְנֶעֱזָב` (`restore; repair` → `forsaken`), `27:11` `יְחֻנֶּנּוּ` (`be loathsome` → `show favor`).
- **OT Cross-References:** `100%` of cited `ch:v` references exist in WLC `data/ot/`.

---

## 3. Itemized Surgical Edits Applied (`8` Edits Across `4` Files)

| File | Ref & Field | Before | After | Rationale |
|---|---|---|---|---|
| `ch_24.json` | `24:4` `literary` | `the lofty ones of the earth languish away.` | `the lofty ones of the people of the earth languish.` | Restores omitted MT **`עַם`** (`people`) in `מְרוֹם עַם־הָאָרֶץ` (previously aligned with LXX minus). |
| `ch_25.json` | `25:2` `dynamic` | `the palace of ruthless foreigners is no longer a city—` | `the palace of foreigners is no longer a city—` | Removes intrusive modifier `ruthless` (`עָרִיצִים`, which appears in v. 3, not v. 2 `אַרְמוֹן זָרִים`). |
| `ch_25.json` | `25:3` `literary` | `Therefore strong peoples will glorify you;` | `Therefore a strong people will glorify you;` | Matches MT singular **`עַם־עָז`** (`a strong people`), consistent with singular `the city` (`קִרְיַת`) and `OAV`. |
| `ch_26.json` | `26:3` `literary` | `The steadfast mind you keep in perfect peace,` | `The steadfast mind you guard in unbroken peace,` | Eliminates KJV/ESV/NRSV phrasing echo (`in perfect peace`) while preserving `תִּצֹּר` (`guard`) and superlative `שָׁלוֹם שָׁלוֹם`. |
| `ch_26.json` | `26:3` `dynamic` | `You guard in unbroken peace those whose minds are stayed on you,` | `You keep those with steadfast minds in deep, lasting peace,` | Eliminates KJV/ESV phrasing echo (`minds are stayed on you`) with crisp, original contemporary diction. |
| `ch_26.json` | `26:8` `literary` | `In the path of your judgments, Yahweh, we wait for you;` | `Indeed, in the path of your judgments, Yahweh, we wait for you;` | Restores omitted Hebrew emphatic particle **`אַף`** (`Indeed`), matching `OAV` and `ODV`. |
| `ch_26.json` | `26:20` `literary` | `Come, my people, enter your inner chambers,` | `Go, my people, enter your inner chambers,` | Faithfully renders MT **`לֵךְ`** (`H3212`, `go`) in harmony with `OAV`/`ODV` and free of KJV/ESV/NRSV `Come, my people` echo. |
| `ch_27.json` | `27:4` `analytical` & `exegetical_note` | `I would march against them, I would burn them up altogether.` | `I would march against them [lit. it], I would burn them [lit. it] up altogether.` (+ note explaining `3fs` suffixes on `בָּהּ` and `אֲצִיתֶנָּה`) | Transparently marks the collective feminine singular `3fs` Hebrew suffixes in `OAV` and `exegetical_note`. |

---

## 4. Residual Notes for Pass 3

- None blocking. All `69/69` poetic verses, `27` `H3068` + `1` `H3069` (`25:8`) + `1` `H3050` (`26:4`), `2/3` *Ketiv/Qere* pairs (`25:10; 26:20`), `25:6–8`, `26:19`, `27:1–2`, Swete Greek, WLC frequencies, and hygiene gates pass cleanly. Ready for Pass 3 blind back-translation and final `auditor_model` stamp.
