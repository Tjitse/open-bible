# Pass 3 Two-Stage Blind Back-Translation Audit Report — Job (`JOB`) Chapters 1–5

**Auditor Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Scope:** `JOB 1–5` (`5` chapters, `109` verses, `1,112` WLC/OSHB tokens; `38` prose / `71` poetic verses)  
**Certification Status:** **CERTIFIED — PASS (`0` issues, `0` warnings, `auditor_model: 5/5`)**

---

## 1. Stage 1 — Blind Back-Translation Review (Pre-Source)

All `109` verses (`analytical`, `literary`, `dynamic`) and all `14` pericope titles in `JOB/ch_01.json`–`ch_05.json` were extracted and inspected strictly **before** opening `data/ot/JOB/ch_01..05.json`, `brief_JOB.md`, `glossary_wisdom.json`, or `exegetical_note` fields.

### Genuine Blind Flags Escalated to Stage 2
1. **`JOB 5:19` (`dynamic` — Unidiomatic/Ungrammatical English):** Read *“He will rescue you from six disasters after another”* — conflates *“six disasters”* with *“one after another.”*
2. **`JOB 3:15` (`dynamic` — Apparatus Gloss Leak in Reading Tier):** Read *“and packed their palaces—or tombs—with silver.”* Parenthetical/dashed alternative interrupts dynamic reading flow.
3. **`JOB 3:13` (`literary` — Parallel Conditional Tense Drift):** Read *“For by now I would lie down in quiet; / I would have slept, and found my rest—”* (mixes present-unreal *“would lie down”* with past-unreal *“would have slept”*).
4. **Cleared After Stage 2 Verification (No Edit Warranted):**
   - `1:5` (`OAV` *“sons”* vs. `OLV`/`ODV` *“children”* for inclusive `בָנַי`, matching `1:4, 13, 18–19`).
   - `1:12, 2:7` (`OAV` *“from with [the] presence [face] of YHWH”* — literal rendering of `מֵעִם/מֵאֵת פְּנֵי`).
   - `1:14` (`ODV` *“the donkeys”* vs. `OAV`/`OLV` *“female donkeys”* — natural dynamic smoothing; `1:3` already specifies *“female donkeys”*).
   - `1:19` (`OAV` *“young-people”* for `הַנְּעָרִים`, covering Job’s sons and daughters).
   - `3:14` (`OLV` *“rebuilt ruins”* vs. `ODV` *“built grand monuments that are now mere ruins”* — both are recognized philological readings of `הַבֹּנִים חֳרָבוֹת לָמוֹ`, explicitly explained in `3:14` `exegetical_note`).
   - `3:16` (`OAV` literal *“I would not have been”* vs. `OLV`/`ODV` resuming *“why was I not…”* from `3:11–12`).
   - `3:19` (`OAV` literal singular *“there he [is]”* for `שָׁם הוּא`; `OLV`/`ODV` pluralized idiomatically).
   - `5:5` (Hebrew itself shifts from singular `קְצִירוֹ` to plural `חֵילָם`).
   - `5:27` (Hebrew itself shifts from singular *“I”* in `5:3, 8` to guild plural `חֲקַרְנוּהָ` *“we have searched it out”*).

---

## 2. Stage 2 — Applied Surgical Edits (Source-Verified)

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| **`JOB 3:13`** | `literary` | `For by now I would lie down in quiet;\nI would have slept, and found my rest—` | `For by now I would have lain down in quiet;\nI would have slept, and found my rest—` | Aligns both parallel counterfactual qatal verbs (`שָׁכַבְתִּי` and `יָשַׁנְתִּי`) in consistent past-unreal conditional mood. |
| **`JOB 3:15`** | `dynamic` | `…and packed their palaces—or tombs—with silver.` | `…and packed their palaces with silver.` | Removes apparatus-style alternative gloss from the dynamic reading tier; `בָּתֵּיהֶם` (*their houses*; Swete `LXX-B` `τοὺς οἴκους αὐτῶν`) retains both *palaces* and *burial chambers* nuances in `exegetical_note`. |
| **`JOB 5:19`** | `dynamic` | `He will rescue you from six disasters after another;` | `He will rescue you from six disasters, one after another;` | Fixes ungrammatical English conflation while faithfully conveying the graded numerical sequence `בְּשֵׁשׁ צָרוֹת … וּבְשֶׁבַע`. |

All `5` translation files (`ch_01.json`–`ch_05.json`) were stamped with:  
`"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 3. Hard-Lock Verification Matrix (`JOB 1–5`)

| Hard Lock | Required | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `5` ch / `109` vv / `1,112` tok | `5` ch / `109` vv / `1,112` tok | PASS |
| Prose Verses (`0` `\n`) | `38` vv (incl. `1:21`, `3:1–2`, `4:1`) | `38` vv (`1:1–22`, `2:1–13`, `3:1–2`, `4:1`) | PASS |
| Poetic Verses (3-tier `\n` parity) | `71` vv | `71` vv (`3:3–26`, `4:2–21`, `5:1–27`), 100% parity | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `18` (`10` ch 1, `8` ch 2, `0` ch 3–5; `0` `LORD`) | `18/18` (`10, 8, 0, 0, 0`), `0` `LORD` | PASS |
| `H430` (`אֱלֹהִים`) | `12` (`7` ch 1, `4` ch 2, `1` ch 5 [`5:8`]) | `12` | PASS |
| `H433` (`אֱלוֹהַּ` / `Eloah`) | `5` (`3:4, 3:23, 4:9, 4:17, 5:17`) | `5/5` (`[Eloah]` in `OAV`) | PASS |
| `H410` (`אֵל` / `El`) | `1` (`5:8`) | `1/1` (`[El]` in `OAV`) | PASS |
| `H7706` (`שַׁדַּי` / `Shaddai`) | `1` (`5:17`) | `1/1` (`Almighty [Shaddai]` / `the Almighty`) | PASS |
| `H7854` (`הַשָּׂטָן`) | `14` (`7` ch 1, `7` ch 2) | `14/14` (`adversary [Satan]` / `Adversary` / `Accuser`) | PASS |
| `H1288` `בָּרַךְ` antiphrastic euphemisms | `4` (`1:5, 1:11, 2:5, 2:9`) | `4/4` (`bless/Bless [curse/Curse]` in `OAV`, `curse/Curse` in `OLV`/`ODV`) | PASS |
| Masoretic *Ketiv/Qere* notes | `5/5` (`1:4, 1:10, 1:21, 2:7, 5:18`) | `5/5` following *Qere* with both *Ketiv* and *Qere* documented | PASS |
| `2:9 [1]–[5]` Swete `LXX-B` expansion | Notes-only (`93` total / `80` expanded Greek words) | Verified notes-only; zero insertion into `OAV`/`OLV`/`ODV` | PASS |
| `3:8` *Leviathan* (`H3882`) | Locked across all 3 tiers | `Leviathan` in `OAV`, `OLV`, and `ODV` | PASS |
| Qumran DSS extant bounds (`DJD VI`) | `4Q157` (`3:5–9; 4:16–5:4`) only; `0` Hebrew DSS in ch `1–5` | 100% accurate; zero out-of-bounds citations | PASS |
| Quotes, Typography & Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | `0` violations across all `109` vv (`OLV`/`ODV` clean; multi-verse speech quotes balance cleanly chapter-wide) | PASS |
| Pericope Coverage | Contiguous `1–N` per chapter | `14` pericopes (`3, 3, 3, 2, 3`), zero gaps/overlaps | PASS |

*(Note: Automated checks noted `"back and forth"` in `1:7` and `2:2` as idiomatic modern English, not archaic `"forth"`, and verified single-quote balance across `1:5` and `3:24` notes.)*

---

## 4. Final Automated Certification Output

- `export_bible.audit_ot_chapter("JOB", ch, src, tr)`:
  - `ch_01`: `([], [])` — `stamp_ok=True`
  - `ch_02`: `([], [])` — `stamp_ok=True`
  - `ch_03`: `([], [])` — `stamp_ok=True`
  - `ch_04`: `([], [])` — `stamp_ok=True`
  - `ch_05`: `([], [])` — `stamp_ok=True`
- `verify_wisdom.verify_range("JOB", range(1, 6))`:
  - `{'book': 'JOB', 'chapters': 5, 'verses': 109, 'issues': [], 'warnings': [], 'info': [], 'h3068': 18, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 18, 'olv_yahweh': 18, 'odv_yahweh': 18, 'poetry': 71, 'sheol_ok': 0, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5, 'auditor_ok': 5}`
