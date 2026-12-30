# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Amos (`AMO`) 1–5

**Auditor Stamp:** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`  
**Scope:** `AMO` chapters `1–5` (`86` verses: `1` prose, `85` poetic)  
**Sources Verified:** Westminster Leningrad Codex (`data/ot/AMO/ch_01..05.json`) · OSHB morphology · Swete Septuagint (`1909–1930`, `86/86` populated) · `data/ot/glossary_minor_prophets.json` (`200` entries) · `data/ot/AMO/brief_AMO.md` · `CHARTER.md` v2.0  
**Status:** **CERTIFIED — `([], [])` on all 5 chapters**

---

## 1. Stage 1 — Blind Back-Translation Summary (Pre-Source Read)

Prior to opening Hebrew/LXX source files, glossary, or brief, all `86` verses (`OAV`, `OLV`, `ODV`) and all `18` pericope titles in `translations/ot/AMO/ch_01..05.json` were read blind in English only.

Key blind flags raised for Stage 2 source check:
- `1:3` `OAV` trailing `Gilead—` / `1:4` lowercase `so I will send fire` (contrast `.` + `So` in `1:6..2:4`).
- `1:11` pronoun referent for `his compassions` / `his own compassion`.
- `2:1` `ODV` number/gender shift (`they burned` vs. `2:3` `her midst`) and `lime ash`.
- `2:7` `those-trampling` (`שׁאף` overlap) and `2:8` `unjust`/`oppressive fines`.
- `2:13` `pressing-down beneath you` (Hiphil force of hapax `עוּק`).
- `2:16` `ODV` `throw off his gear and flee naked` (expansion vs. `עָרוֹם`).
- `3:11` `your strength` (`OAV`/`OLV`) vs. `your defenses` (`ODV`).
- `3:12` `damask of a bed` (`דְּמֶשֶׁק עָרֶשׂ`).
- `4:1` `their lords [husbands]` (`OAV`) vs. `your husbands` (`OLV`/`ODV`).
- `4:3` `Harmon` (`הַהַרְמוֹנָה`).
- `4:10` `ODV` awkward collocation `the stench of your dead camp`.
- `5:8` `OAV` word-order ambiguity `turning to morning deep-darkness`.
- `5:12` `OAV` 3mp shift `they push-aside` vs. `OLV`/`ODV` 2mp smoothing.
- `5:16` `ODV` doubled `call in` and stacked title `YHWH, God of Hosts, [the] Lord`.
- `5:21` `ODV` `cannot stand the stench of your solemn gatherings` (check against `וְלֹא אָרִיחַ`).
- `5:26` `Sikkuth`/`Kiyyun` future vs. past sense (`וּנְשָׂאתֶם`).
- Pericope boundary `AMO-05-P2` (`5:4–8`) vs. `AMO-05-P3` (`5:9–15`).

---

## 2. Stage 2 — Source Check & Surgical Edits Applied

Only **2** genuine, source-verified surgical edits were applied; all other blind flags checked out cleanly against WLC Hebrew, OSHB morphology, Swete `LXX-B`, and Masoretic paragraphing (no unnecessary churn).

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| `AMO 4:10` | `ODV` | `and I made the stench of your dead camp rise right into your nostrils;` | `and I made the stench of the dead in your camp rise right into your nostrils;` | Eliminates awkward English collocation `your dead camp`; faithful to `בְּאֹשׁ מַחֲנֵיכֶם` in context of `הָרַגְתִּי בַחֶרֶב בַּחוּרֵיכֶם`. |
| `AMO 5:21` | `ODV` | `and I cannot stand the stench of your solemn gatherings.` | `and I take no pleasure in the aroma of your solemn gatherings.` | Replaces unattested `stench` with accurate rendering of litotes `וְלֹא אָרִיחַ` (“I will not smell with delight”), preserving the olfactory allusion to Lev 26:31. |

### Key Verified Non-Edits (Confirmed Against MT / LXX-B)
- `1:3–4` `OAV`: Em-dash `Gilead—` / `so` transparently reflects the suspended causal clause before apodosis (`וְשִׁלַּחְתִּי`).
- `1:11`: Edom’s own compassion (`וְשִׁחֵת רַחֲמָיו`); `OLV` lock `destroyed his own compassion` verified.
- `2:1, 2:3`: Collective `they` → `her` matches `1:6–7`, `1:9–10`, `1:13–14` in `ODV`; `lime ash` bridges `לַשִּׂיד` and LXX `εἰς κονίαν`.
- `2:7–8`: `הַשֹּׁאֲפִים` (`trampling`, cf. LXX `τὰ πατοῦντα`) and `יֵין עֲנוּשִׁים` (cf. LXX `οἶνον ἐκ συκοφαντιῶν`) properly supported in apparatus.
- `2:13`, `2:16`, `3:12`, `4:3`, `5:26`: All famous cruces (`עוּק`, `עָרוֹם`, `דְּמֶשֶׁק`, `הַהַרְמוֹנָה`, `סִכּוּת`/`כִּיּוּן` + Acts 7:42–43 LXX `Ῥαιφάν`) accurately rendered and documented with Swete `LXX-B` divergences.
- `3:11`: `your strength` locked in `OAV`/`OLV`; `ODV` `your defenses` idiomatically unpacks `עֻזֵּךְ`.
- `4:1`: Hebrew gender/person shift (`לַאֲדֹנֵיהֶם`) preserved in `OAV` (`their`) and naturally smoothed in `OLV`/`ODV` (`your`); `ODV` lock `Bring it over, and let us drink!` verified.
- `5:8`: `OAV` preserves Hebrew word order (`לַבֹּקֶר צַלְמָוֶת`); `OLV`/`ODV` clarify unambiguously.
- `5:9`: `AMO-05-P3` starts at a verified Masoretic paragraph boundary (`5:1, 5:4, 5:9, 5:16, 5:18`).
- `5:12`: `OAV` preserves MT 3mp shift (`הִטּוּ` → `they push-aside`).
- `5:16`: `ODV` lock `call in` verified; standalone `H136` (`אֲדֹנָי`) after `יְהוָה אֱלֹהֵי צְבָאוֹת` accurately rendered `[the] Lord` / `the Lord` (distinct from the `8` `H136+H3069` compounds).
- `5:24`: `OAV` `roll` and `OLV` `perennial stream` locks verified (`וְיִגַּל ... כְּנַחַל אֵיתָן`).
- Note check: Zero Qumran/DSS citations in `AMO 1–5` notes (only geographic `Dead Sea` in `2:1`). Zero unverified claims or stray markdown italics.

---

## 3. Hard-Lock & Automated Verification Matrix

| Check | Target | Verified Result | Status |
|---|---|---|---|
| Verse count | `86` (`15+16+15+13+27`) | `86` | PASS |
| Prose vs. poetry | `1:1` prose (`0` `\n`), `85` poetic vv (`\n` parity) | `1` prose (`0` `\n`), `85` poetic (`100%` parity) | PASS |
| `H3068` (`יהוה`) | `38` (`8+7+5+7+11`) | `38` | PASS |
| `H3069` (`יְהוִה`) | `8` (`1:8, 3:7, 3:8, 3:11, 3:13, 4:2, 4:5, 5:3`) | `8` exact refs | PASS |
| Tetragrammaton parity | `46` (`H3068+H3069`), `0` all-caps `LORD` | `46/46/46`, `0` `LORD` | PASS |
| Compound titles (`8/8`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `8/8` all three tiers | PASS |
| `H136` (`אֲדֹנָי`) | `9` (`1+0+4+2+2`, incl. standalone `5:16`) | `9` exact tokens | PASS |
| `H430` (`אֱלֹהִים`) | `10` (`0+1+1+3+5`) | `10` exact tokens | PASS |
| `1:11` lock | `destroyed his own compassion` (`OLV`) | Present | PASS |
| `3:11` lock | `your strength` (`OAV`/`OLV`) | Present | PASS |
| `4:1` lock | `Bring it over, and let us drink!` (`ODV`) | Present | PASS |
| `5:16` lock | `call in` (`ODV`) | Present | PASS |
| `5:24` locks | `OAV` `roll` / `OLV` `perennial stream` | Present | PASS |
| ASCII quotes | `0` (`"` / `'`) across text, notes, pericopes | `0` | PASS |
| Curly quote balance | `100%` balanced `“ ”` and `‘ ’` (nested depth `0`) | `0` imbalances across all 5 ch | PASS |
| `OLV`/`ODV` register bans | `0` `behold`, `shall`, contractions, `[...]` | `0` | PASS |
| Doubled words | `0` | `0` | PASS |
| Stray `*` / `_` | `0` across text, notes, pericopes | `0` | PASS |
| Internal meta-language | `0` in `exegetical_note` | `0` | PASS |
| `word_ratio` (`0.85–4.2`) | Within bounds for all `86` vv | `0` violations | PASS |
| `auditor_model` stamp | Exact string on all `5` files | `5/5` exact match | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` on `ch_01..05` | `([], [])` on all `5` chapters | PASS |

---

## 4. Per-Chapter Audit Certification

| Chapter | Verses | `H3068` | `H3069` | `audit_ot_chapter` | `auditor_model` Exact |
|---:|---:|---:|---:|---|---|
| `AMO 1` | 15 | 8 | 1 | `([], [])` | `True` |
| `AMO 2` | 16 | 7 | 0 | `([], [])` | `True` |
| `AMO 3` | 15 | 5 | 4 | `([], [])` | `True` |
| `AMO 4` | 13 | 7 | 2 | `([], [])` | `True` |
| `AMO 5` | 27 | 11 | 1 | `([], [])` | `True` |
| **Total** | **86** | **38** | **8** | **`([], [])` × 5** | **`5/5`** |
