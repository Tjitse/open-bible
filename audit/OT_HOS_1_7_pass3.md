# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Hosea (`HOS`) 1–7

- **Scope:** `HOS 1–7` (`7` chapters, `100` verses, `1,251` WLC/OSHB tokens)
- **Auditor Stamp:** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)` (verified on all `7/7` files `ch_01.json`–`ch_07.json`)
- **Automated Gate:** `export_bible.audit_ot_chapter("HOS", ch, src, tr)` → **`([], [])` on ALL `7/7` chapters**
- **Overall Verdict:** **CERTIFIED — PASS (1 surgical edit applied, 0 critical defects remaining)**

---

## 1. Stage 1 — Blind Back-Translation Summary (English-Only)

Read exclusively `analytical`, `literary`, `dynamic`, and pericope titles for all `100` verses prior to opening WLC Hebrew, OSHB morphology, `brief_HOS.md`, `glossary_minor_prophets.json`, or Swete `LXX-B`.

### Key Blind Flags & Stage 2 Adjudication

| Ref | Blind Flag | Stage 2 Source Verification | Action |
|---|---|---|---|
| `1:6` | `that forgiving I should forgive them` vs L `that I should ever forgive them` | `כִּי־נָשֹׂא אֶשָּׂא לָהֶם` (`נָשָׂא לְ`, "forgive/pardon"); alternative "carry away" and LXX `ἀντιτάξομαι` documented in note | **HOLD** |
| `1:9` | `I—I will not be [yours]` | Intentional OAV em-dash marking explicit independent pronoun `אָנֹכִי` before 1cs verb `לֹא־אֶהְיֶה` | **HOLD** |
| `2:2` | ODV adds `of exile` | `וְעָלוּ מִן־הָאָרֶץ`; fair dynamic explication matching Exodus/exile double resonance noted in apparatus | **HOLD** |
| `2:8` | Pronoun shift `your` → `her` across lines 1–2 | Confirmed in MT: 2fs `דַּרְכֵּךְ` → 3fs `גְּדֵרָהּ` / `נְתִיבוֹתֶיהָ`; LXX smoothing documented in note | **HOLD** |
| `2:10` | `I—I gave` & subject shift `they made for Baal` | `אָנֹכִי נָתַתִּי` (emphatic 1cs) & `עָשׂוּ` (Qal Qatal 3cp) verified in MT | **HOLD** |
| `2:25` | Singular `he will say` | `וְהוּא יֹאמַר` (3ms referring to Lo-Ammi) — hard lock satisfied in all 3 tiers | **HOLD** |
| `4:4` | `your people like those-contending-with a priest` | Follows MT pointing `וְעַמְּךָ כִּמְרִיבֵי כֹהֵן`; revocalization and LXX documented in note | **HOLD** |
| `4:6` | `the knowledge` (A) vs `knowledge` (L) vs `true knowledge` (D) | Anaphoric `הַדָּעַת` (referring to `דַּעַת אֱלֹהִים` in `4:1`) | **HOLD** |
| `4:8` | `sin [sin-offering]` & `their appetite [soul]` | `חַטַּאת` double entendre + distributive 3ms suffix `נַפְשׁוֹ` verified in MT | **HOLD** |
| `4:9` | Singular `him/his` (A) vs plural `them/their` (L/D) | Collective ms suffixes in MT (`עָלָיו`, `דְּרָכָיו`, `מַעֲלָלָיו`, `לוֹ`) | **HOLD** |
| `4:10` | `have played-the-prostitute` (A) vs `will play` (L/D) | `הִזְנוּ` (Qatal 3cp) following `וְאָכְלוּ` (`Weqatal` 3cp); both iterative/future (L/D) and perfect (A) are faithful | **HOLD** |
| **`4:18`** | **`OLV` `"they rush into prostitution;"`** | **`הַזְנֵה הִזְנוּ` (Hiphil inf. abs. + Qatal) expresses intensive/habitual continuation, NOT a motion verb ("rush into")** | **EDITED → `"they keep playing the prostitute;"`** |
| `5:3` | `I—I know Ephraim` | Intentional OAV em-dash marking explicit `אֲנִי` before 1cs `יָדַעְתִּי` | **HOLD** |
| `5:5` | `has stumbled` (A) vs `will stumble` (L/D) | Prophetic perfect `כָּשַׁל` documented in note | **HOLD** |
| `5:13` | `you` (pl) shift after `Ephraim/Judah` (sg) | Confirmed in MT (`לָכֶם` / `מִכֶּם`, 2mp); `King Jareb` hard lock satisfied | **HOLD** |
| `5:14` | `I—I` (A) / `I—I alone—` (L) | True Hebrew reduplication `אֲנִי אֲנִי` verified in MT | **HOLD** |
| `6:5` | `your judgments` (A) vs `judgment against you` (L) vs `my verdict against you` (D) | Objective genitive `וּמִשְׁפָּטֶיךָ` (2ms suffix); LXX/Syr/Tg division `וּמִשְׁפָּטִי כָאוֹר` noted | **HOLD** |
| `6:11` | `when I restore` (A) / `would restore` (L) / `seek to restore` (D) | `בְּשׁוּבִי` (Qal inf. const. + 1cs) bridges cleanly to `7:1` | **HOLD** |
| `7:13` | `And I—I would ransom them` | Intentional OAV em-dash marking explicit `וְאָנֹכִי` before 1cs `אֶפְדֵּם`; `אוֹי` (`H188`) confirmed `2×` in HOS (`7:13`, `9:12`) | **HOLD** |
| `7:14` | `gather` (L/D) vs LXX "gash themselves" | Faithful to MT `יִתְגּוֹרָרוּ`; `יִתְגּוֹדָדוּ` / LXX `κατετέμνοντο` documented in note | **HOLD** |

---

## 2. Surgical Edit Applied

| File | Ref | Tier | Before | After | Basis |
|---|---|---|---|---|---|
| `translations/ot/HOS/ch_04.json` | `4:18` | `literary` | `When their drink runs dry, they rush into prostitution;\nher rulers passionately love dishonor.` | `When their drink runs dry, they keep playing the prostitute;\nher rulers passionately love dishonor.` | Faithful to Hiphil inf. abs. + Qatal `הַזְנֵה הִזְנוּ` (continuous/emphatic), aligning with Hosea's `play the prostitute` leitmotif and `OAV`/`ODV` |

---

## 3. Hard-Lock & Hygiene Certification Matrix

| Check | Result | Verification Details |
|---|---|---|
| `H3068` → `YHWH` / `Yahweh` / `Yahweh` | **PASS (`25/25/25`)** | Ch 1 (`6`), Ch 2 (`4`), Ch 3 (`4`), Ch 4 (`5`), Ch 5 (`3`), Ch 6 (`2`), Ch 7 (`1`); **`0` `LORD`** |
| `6:10` Masoretic *Ketiv/Qere* | **PASS** | `שעריריה` (*Ketiv*) / `שַׁעֲרוּרִיָּה` (*Qere*) transparently documented |
| Prose vs. Poetry & `\n` Parity | **PASS** | Prose: `1:1–9; 3:1–5` (`is_poetry: false`, `0` `\n`); Poetry: `2:1–25; 4:1–7:16` (`is_poetry: true`, exact `\n` parity, word ratio in `[0.85, 4.2]`) |
| `ch 2` `[EV 1:10–2:23]` Tags | **PASS (`25/25`)** | `2:1–2` → `[EV 1:10–1:11]`; `2:3–25` → `[EV 2:1–2:23]`; internal `[EV ...]` cross-refs verified |
| `5:13` `King Jareb` | **PASS** | `King Jareb` across all 3 tiers (`H3377`, `2×` in HOS: `5:13`, `10:6`) |
| `2:25` Singular `he will say` | **PASS** | `and he will say` across all 3 tiers (`וְהוּא יֹאמַר`, 3ms) |
| `7:9` `כֹּחַ II H3581` | **PASS** | `strength` across all 3 tiers; note identifies `כֹּחַ II H3581` (avoiding OSHB `"chameleon"` trap) |
| `7:13` `2×` (`H188` `אוֹי`) | **PASS** | Confirmed `2×` across HOS 1–14 (`7:13`, `9:12`), accurately stated in `7:13` note |
| Locked Lemmas | **PASS** | `חֶסֶד` (`2:21; 4:1; 6:4; 6:6`), `דַּעַת אֱלֹהִים` (`4:1; 6:6`), `אֱמוּנָה` (`2:22`), `לֹא עַמִּי` (`1:9; 2:25`), `לֹא רֻחָמָה` (`1:6, 8; 2:25`) |
| Swete `LXX-B` Greek Verification | **PASS (`157` segments)** | Checked directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (bypassing shifted `ch_02.json` `lxx_text`); zero fabricated/misaligned citations |
| Factual Note Counts | **PASS** | Verified `H188` (`2×`), `H2617` (`6×`), `H669` (`37×`), `H5002+H3068` (`4×`), `H2183` (`6×`), `H2184` (`2×`), `H8111` (`6×`), `H3377` (`2×`) |
| Quotes, Typography & Register | **PASS** | `0` ASCII quotes, `100%` balanced curly quotes (`A/L/D/N`), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`5:2` `"agent"` = normal English `"agent of correction"`) |
| Pericope Coverage | **PASS (`18/18`)** | All `100` verses mapped cleanly to `HOS-01-P1` through `HOS-07-P3` |
| `export_bible.audit_ot_chapter` | **PASS (`7/7`)** | `([], [])` on `ch_01` through `ch_07` |
| `auditor_model` Stamp | **PASS (`7/7`)** | Exact string stamped on `ch_01.json`–`ch_07.json` |

---

## 4. Per-Chapter Final Verification

| Ch | Verses | `H3068` (`OAV`/`OLV`/`ODV`) | Mode | `audit_ot_chapter` | Stamp Verified |
|---:|---:|---|---|---|---:|
| `01` | 9 | `6/6/6` | Prose (`0` `\n`) | `([], [])` | Yes |
| `02` | 25 | `4/4/4` | Poetry | `([], [])` | Yes |
| `03` | 5 | `4/4/4` | Prose (`0` `\n`) | `([], [])` | Yes |
| `04` | 19 | `5/5/5` | Poetry | `([], [])` | Yes |
| `05` | 15 | `3/3/3` | Poetry | `([], [])` | Yes |
| `06` | 11 | `2/2/2` | Poetry | `([], [])` | Yes |
| `07` | 16 | `1/1/1` | Poetry | `([], [])` | Yes |
| **Total** | **100** | **`25/25/25`** | — | **`7/7` `([], [])`** | **`7/7`** |
