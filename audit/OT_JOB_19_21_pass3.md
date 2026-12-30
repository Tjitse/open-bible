# Pass 3 Two-Stage Blind Back-Translation Audit — Job (`JOB`) 19–21

- **Scope:** `JOB` chapters `19–21` (`92` verses, `661` tokens; `3` prose intros `19:1, 20:1, 21:1` + `89` poetic verses)
- **Status:** **CERTIFIED — PASS (`issues: []`, `warnings: []`, `auditor_ok: 3`)**
- **Auditor Stamp (`auditor_model` on `ch_19.json`, `ch_20.json`, `ch_21.json`):**
  `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`

---

## Stage 1 — Blind Back-Translation Summary (English Only, Pre-Source)

Read only English `analytical`, `literary`, `dynamic`, and pericope titles across all `92` verses before opening `data/ot/JOB/ch_19..21.json`, `brief_JOB.md`, or `glossary_wisdom.json`. Overall coherence, dramatic voice, speaker transitions, and tier separation were strong. Four subtle items warranted source verification and surgical correction (`19:14`, `19:27`, `20:16`, `21:25`); other apparent shifts (e.g., `19:17` `brothers`, `20:17` jussive vs. indicative, `21:10` sg./pl. harmonization, `21:13` `painless instant`, `21:14–15` multi-verse quote span, `21:28` `tyrant`) were verified as defensible and documented in apparatus notes.

---

## Stage 2 — Surgical Fixes Applied (`4` Edits)

| Ref | Tier | Before | After | Source Basis (WLC / OSHB / Swete `LXX-B`) |
|---|---|---|---|---|
| **`JOB 19:14`** | `dynamic` | `My own relatives have vanished,` | `My own relatives have deserted me,` | `חָדְלוּ` (`H2308` *ḥādal*, “cease, fail, hold back”) = relatives ceased showing up, not vanished. `13/4 = 3.25` (≤ `4.20`). |
| **`JOB 19:27`** | `dynamic` | `whom my own eyes will see, and not as a stranger—` | `whom my own eyes will see, and not another—` | `וְלֹא־זָר` (parallel to `אֲנִי`/`עֵינַי`; `LXX-B`: `καὶ οὐκ ἄλλος`) = “and not another [person]”, removing referent shift from `as`. Hard-locked `OLV` (`will see, and not a stranger—`) preserved verbatim. |
| **`JOB 20:16`** | `literary` | `a viper’s tongue will finish him.` | `a viper’s tongue will slay him.` | `תַּהַרְגֵהוּ` (`H2026` *hārag*, “slay, kill”; `LXX-B`: `ἀνέλοι`) — replaces colloquial `finish him` with elevated literary register. |
| **`JOB 21:25`** | `literary` | `Another dies bitter to the soul,` | `Another dies bitter of soul,` | `בְּנֶפֶשׁ מָרָה` (“with/in a bitter soul”; `LXX-B`: `ὑπὸ πικρίας ψυχῆς`) — fixes unidiomatic `bitter to the soul`. |

*(No prose/note churn applied; `19:25` `OAV` retains `my Redeemer [Kinsman-Vindicator] lives`, `OLV`/`ODV` retain `my Redeemer lives`.)*

---

## Hard-Lock & Hygiene Verification

| Gate | Requirement | Verified Result |
|---|---|---|
| Prose vs. Poetry | `3` prose (`19:1, 20:1, 21:1`, `0` `\n`, ratio ≥ `0.85`); `89` poetic (exact `\n` parity) | **PASS** (`3` prose / `89` poetic) |
| `19:14` `word_ratio` | ≤ `4.20` across all 3 tiers (`4` Hebrew tokens) | **PASS** (`OAV 2.75`, `OLV 2.75`, `ODV 3.25`) |
| Divine Names | `H3068=0` (`0` `LORD`), `H433=5`, `H410=5`, `H430=1`, `H7706=2` | **PASS** (exact counts) |
| `21:13` `Sheol` | `Sheol` across all 3 tiers | **PASS** (`sheol_ok: 1`) |
| Masoretic K/Q Notes | `4/4` (`19:29, 20:11, 21:13, 21:20`) | **PASS** (`kq_ok: 4, kq_total: 4, kq_pairs: 4`) |
| Crux Locks | `19:25` `my Redeemer lives`; `19:27` `OLV` `will see, and not a stranger—` | **PASS** (`OAV` has `my Redeemer [Kinsman-Vindicator] lives`; `OLV`/`ODV` have exact `my Redeemer lives`; `19:27` `OLV` exact) |
| Hygiene & DSS Bounds | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, accurate `11Q10`/no-Hebrew-DSS notes | **PASS** (`20:8` `dissolving` false-positive substring confirmed benign) |
| `export_bible.audit_ot_chapter` | `([], [])` on `ch 19, 20, 21` | **PASS** (`([], [])` × 3) |
| `verify_wisdom.verify_range` | `issues: []`, `warnings: []`, `auditor_ok: 3` | **PASS** (`issues: []`, `warnings: []`, `info: []`, `auditor_ok: 3`) |
