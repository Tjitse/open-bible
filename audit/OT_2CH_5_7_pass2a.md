# Pass 2A Audit Report — 2 Chronicles (`2CH`) Chapters 5–7

- **Scope:** `2CH 5:1–14` (`14` vv, `246` tok), `2CH 6:1–42` (`42` vv, `741` tok), `2CH 7:1–22` (`22` vv, `395` tok) — **Total: `78` verses, `1,382` WLC tokens**
- **Targets audited & surgically edited:**
  - `json/ot/2CH/ch_05.json` (`3` edits)
  - `json/ot/2CH/ch_06.json` (`2` edits)
  - `json/ot/2CH/ch_07.json` (`3` edits)
- **Stamping:** `auditor_model` intentionally left `""` across all 3 files for Pass 3.

---

## 1. Automated Gate Verification (Post-Edit)

| Chapter | Verses | WLC Tokens | `H3068` | `H430` | `H136` | K/Q (v/p) | `LXX-B` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **5** | 14 | 246 | 8 | 2 | 0 | 2/2 | 14/14 | `([], [])` | `""` |
| **6** | 42 | 741 | 16 | 13 | 0 | 0/0 | 42/42 | `([], [])` | `""` |
| **7** | 22 | 395 | 16 | 4 | 0 | 1/1 | 22/22 | `([], [])` | `""` |
| **Total** | **78** | **1,382** | **40** | **19** | **0** | **3/3** | **78/78** | **PASS (`0` errs)** | **`""`** |

- **Divine Names:** All `40` `H3068` occurrences (`5=8, 6=16, 7=16`) match 1:1 per verse across `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`); `0` all-caps `LORD`; `H3069=0`, `H3050=0`, `H136=0`.
- **Locked Poetry (`4` vv / `10` lines exact across ALL 3 tiers):**
  - `6:1` → `[2, 2, 2]` (`1KI 8:12` parallel)
  - `6:2` → `[2, 2, 2]` (`1KI 8:13` parallel)
  - `6:41` → `[4, 4, 4]` (`PSA 132:8–9` parallel)
  - `6:42` → `[2, 2, 2]` (`PSA 132:10` parallel)
  - Sum: **`[2, 2, 4, 2] = 10` lines**. All other **`74` verses** (including inline liturgical refrains `5:13; 7:3, 6`) are strictly `is_poetry: false` with `0` `\n`.
- **Brackets & Quotes:** `0` single `[...]` in `OLV`/`ODV`; `0` straight ASCII quotes; `0` stray markdown italics; chapter-level double and nested single curly quotes 100% balanced across multi-verse speeches (`5:13`, `6:1–2`, `6:4–11` incl. `6:5–6, 8–9`, `6:14–42` incl. `6:16, 37`, `7:12–22` incl. `7:18, 21, 22`).
- **Qumran / DSS:** **`0` citations** across all `78` verses (`4Q118` preserves only `2CH 28:27–29:3`).

---

## 2. Specific Fidelity & Apparatus Checks

1. **Masoretic *Ketiv/Qere* (`3/3` pairs — main text follows *Qere*, notes cite BOTH):**
   - `5:12`: `מחצררים` / `מַחְצְרִים` — **PASS** (Hiphil ptc., sounding trumpets).
   - `5:13`: `למחצצרים` / `לַמְחַצְּרִים` — **PASS** (Piel ptc., for the trumpeters).
   - `7:6`: `מחצצרים` / `מַחְצְרִים` — **PASS** (Hiphil ptc., sounding trumpets).
2. **Morph Traps & Lexical Locks:**
   - **False `Sp2fs` (`5/5`, ALL masculine addressing Yahweh):** `6:2, 24, 26, 36, 39` (`לָךְ`) — **PASS** (all rendered masculine *you* and documented as pausal 2ms in notes).
   - **Genuine `HTa` (`6:18`):** `אַף כִּי` (`H637`) — **PASS** (*indeed how-much-less / how much less!*).
   - **Lexical Locks:** `5:12` `H5035` *harps* (not *skin-bottle*) — **PASS**; `5:13; 6:14, 42; 7:3, 6` `H2617` *steadfast love / unfailing love* (not *shame*) — **PASS**; `6:31` `H2416` *living / live* — **PASS**.
3. **Chronicler vs. `PSA 132:8–10` (`6:41–42`):**
   - `6:41`: Preserves `וְעַתָּה`, `אֱלֹהִים` (`2×`), `לְנוּחֶךָ`, *salvation* (`תְשׁוּעָה` vs. `צֶדֶק`), and *rejoice in goodness* (`יִשְׂמְחוּ בַטּוֹב` vs. `יְרַנֵּנוּ`).
   - `6:42`: Preserves inverted chiastic order, plural-looking `מְשִׁיחֶיךָ` (*anointed one*, noting both sg./pl. interpretations), and `חַסְדֵי דָּוִיד`. **Swete CSV verification:** `00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv` confirms `2Ch.6:42` literally reads `Κύριε ὁ θεός, μὴ ἀποστρέψῃς τὸ πρόσωπόν σου, μνήσθητι τὰ ἐλέη Δαυεὶδ τοῦ δούλου σου.` — Codex Vaticanus (`LXX-B`) **omits** `מְשִׁיחֶיךָ` (`τοῦ χριστοῦ σου`) altogether, so the `6:42` note is accurate as written.
4. **Theology of `7:14`:** Fourfold repentance (*humble themselves*, *pray*, *seek my face*, *turn from their evil/wicked ways*) and threefold divine pledge (*hear from heaven*, *forgive their sin*, *heal their land*) are preserved faithfully across all 3 tiers, syntactically linked to the `7:13` protasis and anchored in the Temple-covenant context (`7:12–16`).
5. **Swete `LXX-B` Parallel Check:** Every quoted Greek string across all `78` notes was checked against `data/ot/2CH/ch_05..07.json` (and directly against Swete CSV at `6:41–42`). Only `7:20` omitted a word (`εἰς`); fixed below. (Isolated-form acute accents vs. in-clause grave accents such as `Σαλωμών`/`Σαλωμὼν` are standard Greek orthography.)

---

## 3. Itemized Surgical Edits Applied (`8` Total)

| Ref | File | Category | Before | After | Rationale |
|---|---|---|---|---|---|
| `5:1` | `ch_05.json` | Public note hygiene | `246 WLC tokens` | `246 Hebrew words` | Remove internal corpus/pipeline jargon |
| `5:12` | `ch_05.json` | Public note hygiene | `primary tiers strictly follow Qere` | `the main text follows the Qere` | Remove internal tier meta-language |
| `5:13` | `ch_05.json` | Public note hygiene | `primary tiers strictly follow Qere` | `the main text follows the Qere` | Remove internal tier meta-language |
| `6:1` | `ch_06.json` | Public note hygiene | `741 WLC tokens` | `741 Hebrew words` | Remove internal corpus/pipeline jargon |
| `6:26` | `ch_06.json` | Morph/source accuracy | `and Piel תַעֲנֵם in 1 Kgs 8:35` | `and the identical form תַעֲנֵם in 1 Kgs 8:35` | `1KI 8:35` `תַעֲנֵם` has identical pointing and is tagged Hiphil (`HVhi2ms/Sp3mp`) in WLC/OSHB, not Piel |
| `7:1` | `ch_07.json` | Public note hygiene | `395 WLC tokens` | `395 Hebrew words` | Remove internal corpus/pipeline jargon |
| `7:6` | `ch_07.json` | Public note hygiene | `primary tiers strictly follow Qere` | `the main text follows the Qere` | Remove internal tier meta-language |
| `7:20` | `ch_07.json` | Verbatim Swete Greek | `παραβολὴν καὶ διήγημα` | `παραβολὴν καὶ εἰς διήγημα` | Restore omitted `εἰς` to match Swete `LXX-B` verbatim |

**No translation text edits were required** across `OAV`, `OLV`, or `ODV` in any of the `78` verses: token-by-token Hebrew fidelity, sacrifice tallies (`5:6; 7:5`), covenant terminology, poetic cadence, and clean-room originality all passed. Ready for Pass 2B / Pass 3.
