# Pass 3 Two-Stage Blind Back-Translation Audit Report — Job (`JOB`) 22–25

- **Scope:** `JOB 22–25` (`4` chapters, `78` verses, `574` WLC/OSHB tokens)
- **Files Certified:** `translations/ot/JOB/ch_22.json` through `ch_25.json`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Applied (`4/4`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Status:** **PASS — CERTIFIED** (`8` surgical text edits + `4` `auditor_model` stamps)

---

## 1. Stage 1 — Blind Back-Translation Summary

All `78` verses (`analytical`, `literary`, `dynamic`) and all `8` pericope titles across `JOB 22–25` were read strictly in English before inspecting Hebrew source files, `lxx_text`, `brief_JOB.md`, or `glossary_wisdom.json`. Key blind-read flags raised for Stage 2 source adjudication:

- **Semantic drift / dramatization:** `22:4` ODV (`drags you into court against him`); `23:6` ODV (`to crush me in court`); `24:18` OLV (`They skim swiftly across the water’s surface` — misleadingly buoyant) and ODV (`Swift as scum... they vanish` — unsupported noun); `24:20` ODV (`rotten tree`); `24:21` ODV (`who has no sons to defend her`).
- **Lexical register / glossary checks:** `22:11` OLV (`dark` as noun vs. `darkness`); `23:17` OLV (`the dark` vs. `the darkness`); `23:8` OLV (`Look—`); `24:20` (`maggot`/`worm`).
- **Hebrew pronoun / number shifts (expected poetic cruces verified in Stage 2):** `22:8` (2nd → 3rd person), `22:9` (active/passive), `22:17` (`from us` → `to them`), `22:20` (`adversary` / `their remnant`), `24:4–5`, `24:9–10`, `24:16–17`, `24:22–24`.
- **Poetic readability & cadence:** Clear, dignified, speakable, and well-differentiated across `OAV` / `OLV` / `ODV`; `24:19` `Sheol` retained across all three tiers; `25:1–6` crisp and well-balanced.

---

## 2. Stage 2 — Surgical Edits Applied (`8` Edits)

Every Stage 1 flag was adjudicated against WLC Hebrew, OSHB morphology, Swete `LXX-B`, and `glossary_wisdom.json`. Only genuine, source-verified improvements were applied:

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| **`22:4`** | `ODV` | `and drags you into court against him?` | `and comes into court with you?` | Hebrew `יָבוֹא עִמְּךָ בַּמִּשְׁפָּט` is comitative (*enter into judgment with you*), mocking Job’s hope for a hearing rather than God forcibly dragging him in. |
| **`22:11`** | `OLV` | `or dark so thick you cannot see,` | `or darkness so thick you cannot see,` | Aligns `H2822 חֹשֶׁךְ` with locked glossary rendering `darkness` and strengthens poetic cadence. |
| **`23:6`** | `ODV` | `Would he use his overwhelming power to crush me in court?` | `Would he use his overwhelming power against me in court?` | Removes over-translated `to crush me`; faithfully reflects forensic `יָרִיב עִמָּדִי` (*contend with me*). |
| **`23:17`** | `OLV` | `Still, I am not silenced by the dark,` | `Still, I am not silenced by the darkness,` | Aligns `H2822 חֹשֶׁךְ` with locked glossary rendering `darkness` across all three tiers. |
| **`24:18`** | `OLV` | `They skim swiftly across the water’s surface;` | `Light and swift, they drift across the waters;` | Fixes misleadingly buoyant image from blind reading; reflects ephemeral curse of `קַל־הוּא עַל־פְּנֵי־מַיִם`. |
| **`24:18`** | `ODV` | `Swift as scum on the surface of water, they vanish;` | `Light and swift on the water’s surface, they are swept away;` | Removes unsupported noun / commercial-translation echo `scum`, rendering MT `קַל־הוּא` cleanly. |
| **`24:20`** | `ODV` | `and injustice is snapped in two like a rotten tree.` | `and injustice is snapped in two like a tree.` | Aligns `ODV` with MT `כָּעֵץ`; Swete `LXX-B` `ξύλῳ ἀνιάτῳ` remains transparently documented in `exegetical_note`. |
| **`24:21`** | `ODV` | `He preys on the childless woman who has no sons to defend her,` | `He preys on the barren woman who has no child to defend her,` | Avoids narrowing `עֲקָרָה לֹא תֵלֵד` exclusively to male children while retaining social clarity. |

*(All other Stage 1 flags—including `22:17` `לָמוֹ`, `22:20` collective `קִימָנוּ`, `22:29` `גֵּוָה`, `22:30` `אִי־נָקִי`, `23:2` `יָדִי`, `23:9` `יַעְטֹף`, `23:12` `מֵחֻקִּי`, `24:5–10` pronoun shifts, `24:6` cataphora `בְּלִילוֹ`, `24:16–17`, `24:22–24`—were verified faithful to MT with thorough `exegetical_note` transparency.)*

---

## 3. Verification & Hard-Lock Results

| Check | Requirement | Verified Result |
|---|---|---|
| `export_bible.audit_ot_chapter` (`ch 22–25`) | `([], [])` on all `4` chapters | **`([], [])` × 4** |
| `verify_wisdom.verify_range("JOB", range(22, 26))` | `issues: []`, `warnings: []`, `auditor_ok: 4` | **`issues: []`, `warnings: []`, `auditor_ok: 4`** |
| Prose vs. Poetry (`\n` parity) | Prose = `22:1, 23:1, 25:1` (`0` `\n`); Poetry = `75` vv (exact parity) | **`prose=3, poetry=75, nl_bad=0`** |
| `word_ratio` (`eng_words / heb_tokens`) | `[0.85, 4.20]` | **`min=1.00, max=3.60`** |
| Divine names | `H3068=0` (`0` `LORD`), `H433=3`, `H410=5`, `H7706=7` | **`H3068=0, LORD=0, H433=3, H410=5, H7706=7`** |
| `H7585` (*Sheol*) lock | `24:19` `Sheol` in all 3 tiers | **`sheol_ok=1` (3/3 tiers)** |
| Masoretic *Ketiv/Qere* notes | `2/2` (`24:1`, `24:6`) — Qere in main tiers, K & Q in notes | **`kq_ok=2/2` (`kq_pairs=2`, WLC-verified)** |
| Swete `LXX-B` & DSS accuracy | `0` Greek quote mismatches; verified DSS bounds | **`0` mismatches; `11Q10` (`17:14–42:11`) only** |
| Quotes, punctuation & style gates | `0` ASCII quotes, balanced curly quotes, `0` `[...]`/`behold`/`shall`/contractions in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | **`0` across all checks** |
| `OAV` note on `behold` (verb) | Verbal `behold` in `23:9` (`חזה`) and `24:15` (`שור`) | **Verified literal verbs, not archaic interjection `הֵן`/`הִנֵּה`** |
| Multi-verse quotation span | `22:13–14` (`“What... walks-about.”`) | **Balanced across `22:13` (open) and `22:14` (close)** |
