# Pass 2A Fidelity & Lexical Audit Report — 1 Samuel 17–19 (`1SA 17–19`)

- **Scope:** `1SA 17–19` (`3` chapters, **`112`** verses, **`1,741`** WLC/OSHB Hebrew tokens)
- **Draft Audited:** `translations/ot/1SA/ch_17.json`–`ch_19.json` (`translator_model: "Gemini Neon (XHigh)"`, `auditor_model: ""` preserved for Pass 3)
- **Reference Sources:** `data/ot/1SA/brief_1SA.md`, `data/ot/glossary_historical.json` (`183` locked terms), `data/ot/1SA/ch_17..19.json` (MT/WLC + Swete LXX), `CHARTER.md` v2.0
- **Gate Result:** **`export_bible.audit_ot_chapter`** → **`0 errors, 0 warnings`** across all 3 chapters (`ch 17`: `([], [])`, `ch 18`: `([], [])`, `ch 19`: `([], [])`)

---

## 1. Quantitative Ground-Truth Verification

| Chapter | Verses | WLC Tokens | `H3068` (src / OAV / OLV / ODV) | `H430` | `is_paragraph_start` | K/Q (v/p) | Swete LXX Aligned | Shorter-OG Missing | Poetry Verses |
|---:|---:|---:|---:|---:|---|---:|---:|---:|---|
| `17` | 58 | 914 | `6 / 6 / 6 / 6` | 5 | `1, 12, 15, 17, 34, 37, 38, 45, 55, 57` (10) | `2 / 2` | `32 / 58` | 26 | 0 |
| `18` | 30 | 432 | `4 / 4 / 4 / 4` | 1 | `1, 6, 10, 14, 17, 18, 25, 28, 30` (9) | `4 / 4` | `19 / 30` | 11 | `1` (`18:7`, **`3/3/3`** lines) |
| `19` | 24 | 395 | `3 / 3 / 3 / 3` | 2 | `1, 4, 8, 11, 14, 15` (6) | `4 / 5` | `24 / 24` | 0 | 0 (`19:24` strictly prose) |
| **Total** | **112** | **1,741** | **`13 / 13 / 13 / 13`** | **8** | **25** | **`10 / 11`** | **`75 / 112`** | **37** | **`1` (`18:7`, `3/3/3` lines)** |

---

## 2. Hard-Lock Checklist

| Check | Status | Details |
|---|---|---|
| **Divine Name Lock (`H3068`)** | PASS | Exact **`13/13/13`** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`). `17:45` compound `יְהוָה צְבָאוֹת` locked as `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`). |
| **Poetry Lock (`18:7` only)** | PASS | `18:7`: `is_poetry: true`, exact **`3/3/3`** lines (`OAV = OLV = ODV`). `19:24` and all other `111` verses strictly `is_poetry: false` with `0` `\n`. |
| ***Ketiv/Qere* Lock (`10` vv / `11` pairs)** | PASS | All `10` verses follow *Qere* in main tiers and explicitly document both `Ketiv` and `Qere` in `exegetical_note`: `17:7` (`וחץ`/`וְעֵץ`), `17:23` (`ממערות`/`מִמַּעַרְכוֹת`), `18:1` (`ויאהבו`/`וַיֶּאֱהָבֵהוּ`), `18:6` (`לשור`/`לָשִׁיר`), `18:7` (`באלפו`/`בַּאֲלָפָיו`), `18:9` (`עון`/`עוֹיֵן`), `19:18` (`בנוית`/`בְּנָיוֹת`), `19:19` (`בנוית`/`בְּנָיוֹת`), `19:22` (`בנוית`/`בְּנָיוֹת`), `19:23` (`נוית`/`נָיוֹת` + `בנוית`/`בְּנָיוֹת`). |
| **Morphological & Gloss Overrides** | PASS | `17:4` MT *six cubits and a span* (citing `4QSamᵃ`, Swete LXX `B`, Josephus *Ant.* 6.171 *four cubits and a span*); `17:25` `יַעְשְׁרֶנּוּ` 3ms energic (*enrich him*, overriding `Sp1cp`); `17:28` `HTa` `אַף` → `H639` *anger*; `17:37; 19:3–4` `Sp2fs` pausal `2ms` → masculine *you*; `19:17` `Sp2fs` genuine `2fs` → feminine *you* (*Michal*); `18:5, 14–15, 30` locked `שָׂכַל` (*act wisely / succeed*); `18:10; 19:9` *harmful spirit*; `19:13, 16` locked `תְּרָפִים` (*household idol*). |
| **Shorter-OG Missing-LXX Verses (`37`)** | PASS | All `37` MT-plus verses (`17:12–31, 41, 50, 55–58`; `18:1–5, 10–11, 17–19, 30`) translated cleanly without brackets in `OLV`/`ODV` and accurately annotated. |
| **Strict DSS Extant Bounds** | PASS | `4QSamᵃ` (`4Q51`): `17:3–8, 40–41`; `18:4–5` (explicitly absent from `ch 19`). `1QSam` (`1Q7`): `18:17–18`. `4QSamᵇ` (`4Q52`, c. 250 BCE): `19:10–13, 15–17`. All boundary mentions verified accurate (header summaries and lacuna notices clearly mark absence outside bounds). |
| **Hygiene & Formatting** | PASS | `0` straight ASCII quotes (`'`/`"`); `100%` chapter-level balanced curly quotes (`export_bible.check_curly_balance`; multi-verse speeches properly paired at `17:8–9`, `17:17–18`, `17:34–36`, `17:45–47`, `19:2–3`, `19:4–5`); `0` stray `*`/`_` in notes; `0` internal filenames or raw JSON keys in notes; `0` single `[...]` in `OLV`/`ODV`; `0` `shall` or contractions in `ODV`; all word-count ratios strictly inside `[0.85, 4.20]`. |
| **OT-Wide Note Claim Verification** | PASS (after edits) | Verified programmatically: `H4697` (`1×`, `17:6`), `H3219` (`1×`, `17:40`), `H5770` (`1×`, `18:9`), `H3862` (`1×`, `19:20`), `H7906` (`1×`, `19:22`), `H5958` (`2×`, `17:56; 20:22`), `H7919` Qal (`1×`, `18:30`), `H3372` `לֵרֹא` unique spelling among `17` Qal inf. cstr. forms in MT, `17:54` → MT `21:10` sword at Nob, `17:21` `6` tokens, `17:29` `8` tokens, `19:14` `9` tokens. Three overstated/imprecise lexical claims caught and fixed below (`18:6`, `18:20`, `19:13`) plus `19:1` Strong’s tag attribution. |

---

## 3. Itemized Surgical Edits Applied (`7` edits)

| # | File | Ref | Field | Issue Found (Source-Verified) | Exact Edit Applied |
|---:|---|---|---|---|---|
| 1 | `ch_17.json` | `17:25` | `dynamic` | Over-specification: Hebrew `חָפְשִׁי` (`H2670`, *free/exempt*) does not specify `permanent` or `all`. | Changed `permanent exemption for his father’s household from all royal obligations in Israel.` → `exemption for his father’s household from royal obligations in Israel.` |
| 2 | `ch_18.json` | `18:6` | `exegetical_note` | Imprecise hapax label: `H7991` (`שָׁלִישׁ`) occurs `19×` in the OT (military officer / dry measure); only the **musical-instrument** sense is a hapax. | Changed `hapax שָׁלִשִׁים (H7991, from ‘three’: ...)` → `the hapax musical-instrument sense of שָׁלִשִׁים (H7991, distinct from the military-officer and dry-measure senses of the same root; from ‘three’: ...)` |
| 3 | `ch_18.json` | `18:10` | `analytical` | Construct transparency: MT reads `רוּחַ אֱלֹהִים רָעָה` (construct, no `מֵאֵת`); bracketing `[from]` matches `OAV` analytical rules and `16:15–16` style. | Changed `a harmful spirit from God` → `a harmful spirit [from] God` |
| 4 | `ch_18.json` | `18:20` | `exegetical_note` | Overstated canonical claim: *“only woman in the entire Hebrew Bible explicitly described as loving a man with the verb אָהַב”* overlooks the Shulammite woman’s `3fs` *qatal* `שֶׁאָהֲבָה נַפְשִׁי` (`H157`) in `Song 1:7; 3:1–4` (and `1:3–4`). | Tightened to `the only woman in biblical narrative explicitly described by the narrator as loving a man with the verb אָהַב (‘loved,’ וַתֶּאֱהַב; compare the beloved’s self-expression in Song 1:7; 3:1–4)` |
| 5 | `ch_19.json` | `19:1` | `exegetical_note` | OSHB tag accuracy: claimed `יְהוֹנָתָן` is tagged `H3083`, whereas in `19:1` WLC writes `וִיהוֹנָתָן` and OSHB tags **both** tokens `H3129` (leaving `H3083` undistinguished). | Updated to `short יוֹנָתָן then full וִיהוֹנָתָן (יְהוֹנָתָן, ‘Yahweh has given’; both tagged H3129 here in OSHB rather than distinguishing H3083, overriding automated gloss ‘hath given’).` |
| 6 | `ch_19.json` | `19:9` | `analytical` | Construct transparency: MT reads `רוּחַ יְהוָה רָעָה` (construct, no `מֵאֵת`); matches `18:10` and `16:15–16`. | Changed `a harmful spirit from YHWH` → `a harmful spirit [from] YHWH` |
| 7 | `ch_19.json` | `19:13` | `exegetical_note` | False hapax claim: `H3523` (`כְּבִיר`) and the phrase `כְּבִיר הָעִזִּים` occur **`2×`** in MT — both in `19:13` and `19:16`. | Changed `Hapax legomenon כְּבִיר הָעִזִּים (H3523 + H5795, ...)` → `Rare phrase כְּבִיר הָעִזִּים (occurring only here and in v. 16; H3523 + H5795, ...)` |

---

## 4. Clean-Room & Poetic Cadence Notes

- **`17:4, 7, 26, 37, 45, 47`**: Fresh, dignified, original English free of modern commercial or KJV cliché echoes (`17:47`: *“Yahweh does not rescue through sword or spear; for the war belongs to Yahweh”* / *“Yahweh does not need sword or spear to bring victory”*; `17:45`: *“in the name of Yahweh of Hosts, the God of Israel’s arrayed armies”*).
- **`18:1, 7, 14`**: `18:7` victory refrain locked as exact `3/3/3` lines across all tiers (`OAV` preserves antiphonal `וַתַּעֲנֶינָה`; `OLV`/`ODV` read smoothly and idiomatically).
- **`19:24`**: Correctly retained as prose (`is_poetry: false`, `0` `\n`), preserving the structural echo of `10:11–12`.
- **Minor note on `17:43` / `17:8` Swete digitized text**: Digitized `lxx_text` at `17:8` contains `τρὸς μέ` (for `πρὸς μέ`), correctly not reproduced as a typo in `exegetical_note`.

---

## 5. Final Gate Confirmation

Re-ran `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` after all `7` edits:
- **`1SA 17`:** `0 errors, 0 warnings` (`auditor_model: ""`, `H3068`: `6/6/6/6`, `0` poetry)
- **`1SA 18`:** `0 errors, 0 warnings` (`auditor_model: ""`, `H3068`: `4/4/4/4`, `18:7` = `3/3/3` lines)
- **`1SA 19`:** `0 errors, 0 warnings` (`auditor_model: ""`, `H3068`: `3/3/3/3`, `0` poetry)

**Pass 2A Status: APPROVED — Ready for Pass 2B / Pass 3.**
