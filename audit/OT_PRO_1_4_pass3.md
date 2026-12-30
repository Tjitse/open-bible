# Pass 3 Two-Stage Blind Back-Translation & Final Certification Report — Proverbs (`PRO`) Chapters 1–4 (`B1` of 9)

- **Scope:** `PRO 1:1–4:27` (`4` chapters, `117` verses, `838` WLC/OSHB tokens)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`
- **Primary Sources Checked (Stage 2 only):** `data/ot/PRO/ch_01..04.json`, `sources/morphhb/wlc/Prov.xml`, `sources/LXX-Swete-1930/` (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, book `Pro`), `exports/audit/OT_PRO_1_4_pass2a.md`, `exports/audit/OT_PRO_1_4_pass2b.md`
- **Final `auditor_model` Stamp (applied to all `4` files after 0-issue verification):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Blind English-Only Back-Translation Summary & Flags

Stage 1 read **solely** `chapter`, `verse`, `analytical`, `literary`, and `dynamic` from `translations/ot/PRO/ch_01..04.json` with zero access to source JSON, `Prov.xml`, `brief_PRO.md`, Swete CSV, or prior audit reports.

### Blind Narrative & Structural Reading
- **`1:1–7` (Superscription & Prologue):** Smooth, clear purpose-clause chain (`to know... to discern... to receive... to give...`) capped by the parenthetical exhortation to the wise (`1:5–6`) and the thematic motto (`1:7`, `fear of YHWH/Yahweh`).
- **`1:8–19` (Parental Appeal & Gang Ambush):** Vivid direct speech (`1:11–14`, quotes properly opened and closed), vivid Sheol imagery (`1:12`), warning against the gang (`1:15–16`), bird-net proverb (`1:17`), and poetic-justice inversion (`1:18–19`).
- **`1:20–33` (Lady Wisdom’s First Speech):** Dramatic public summons (`1:20–21`), rhetorical reproach (`1:22–23`), indictment (`1:24–25`), judgment (`1:26–27`), third-person distancing shift (`1:28–32`), and contrasting promise (`1:33`).
- **`2:1–22` (Conditional Pursuit & Rescue):** One sustained conditional period (`if... if... if... then`, `2:1–5`), grounded in Yahweh’s gift (`2:6–8`), producing discernment (`2:9–11`) that rescues from perverse men (`2:12–15`) and the forbidden/strange woman (`2:16–19`), leading to enduring habitation in the land (`2:20–22`).
- **`3:1–35` (Trust, Wisdom Hymn, Neighborly Ethics):** Balanced paternal imperatives and rewards (`3:1–12`), beatitude hymn to Wisdom and creation (`3:13–20`), daytime/nighttime security (`3:21–26`), neighborly prohibitions (`3:27–31`), and divine retribution/blessing contrasts (`3:32–35`).
- **`4:1–27` (Three Generations, Two Paths, Whole-Body Guard):** Plural summons (`4:1–2`), grandfather’s speech embedded in quotation marks (`4:3–9`), two-paths contrast (`4:10–19`), and closing anatomical appeal to guard heart, mouth, eyes, and feet (`4:20–27`).

### Key Stage 1 Blind Flags (Evaluated Against Sources in Stage 2)

| Blind Flag | Ref | Tier(s) | Observation & Stage 2 Disposition |
|---|---|---|---|
| Split enjambment & passive redundancy | `PRO 1:17` | `OLV` | `in plain sight / of every winged bird is spread in vain` broke construct phrase and doubled `laid open ... is spread`. **FIXED (Edit #1).** |
| Ambiguous irony (`wait to shed`) | `PRO 1:18` | `OLV` | `their own blood they wait to shed` sounded like intended self-harm rather than ironic self-destruction. **FIXED (Edit #2).** |
| Jarring imperative cue (`Watch—`) | `PRO 1:23` | `ODV` | `Watch—I will pour out my heart and mind` mismatched an internal verbal revelation. **FIXED (Edit #3).** |
| Stacked causal subordinators (`Because..., since...`) | `PRO 1:25` | `OLV`, `ODV` | Following `1:24` (`Because...`), `1:25` opened with `since` instead of continuing the MT coordinate chain (`וַתִּפְרְעוּ`). **FIXED (Edits #4–5).** |
| Over-intensified verb (`choke on`) | `PRO 1:31` | `ODV` | `choke on` replaced Hebrew `שָׂבַע` (*be sated / have one’s fill*) with an unattested suffocation metaphor. **FIXED (Edit #6).** |
| Stiff adverbial collocation (`Esteem her high`) | `PRO 4:8` | `OLV` | Bare `high` with `Esteem` read stiffly; `Hold her high` is cleaner and echoes Pilpel `סַלְסְלֶהָ`. **FIXED (Edit #7).** |
| Missing causal connector `כִּי` | `PRO 4:16` | `OLV` | Dropped `For` weakened the logical link to `4:14–15` (present in `OAV`/`ODV` and MT). **FIXED (Edit #8).** |
| Missing `כִּי` + unattested `daily` | `PRO 4:17` | `OLV` | Dropped `For` and inserted `daily` not present in MT `כִּי לָחֲמוּ לֶחֶם רֶשַׁע`. **FIXED (Edit #9).** |
| Pronoun drift `you` → `they` | `PRO 1:28` | All | Confirmed authentic MT rhetorical shift (`1:22–27` 2mp → `1:28–32` 3mp; noted in apparatus). **Verified — no edit.** |
| Temporal `Once` for `כִּי` | `PRO 2:10` | `OLV` | Defensible conditional/temporal `כִּי` (`LXX` `ἐὰν γὰρ`), linking cleanly to `2:11`. **Verified — no edit.** |
| Dual-sense `at your side as confidence` | `PRO 3:26` | `OLV` | Intentionally captures Hebrew `בְכִסְלֶךָ` dual nuance (trust + flank/side; documented in note). **Verified — no edit.** |
| Number shifts (`1:4, 1:5, 4:22`) | `PRO 1:4–5; 4:22` | `OLV`/`ODV` | Idiomatic English handling of generic singular/distributive MT shifts (`לְמֹצְאֵיהֶם … בְּשָׂרוֹ`). **Verified — no edit.** |
| Speech shifts (`1:12–14, 3:5, 3:24, 4:12`) | Various | `OLV`/`ODV` | Idiomatic literary/dynamic cadence matching MT semantics and clean-room tone. **Verified — no edit.** |

*(All other minor Stage 1 notes—including `1:1`, `1:6`, `1:7`, `1:13`, `1:20`, `2:4`, `2:7`, `2:16`, `2:17`, `2:20`, `3:4`, `3:8`, `3:12`, `3:14`, `3:15`, `3:18`, `3:20`, `3:30`, `3:34`, `3:35`, `4:1`, `4:7`, `4:25`, `4:26`—were verified accurate against `Prov.xml`, Swete `Pro` CSV, and `exegetical_note`.)*

---

## 2. Stage 2 — Itemized Surgical Fixes (`9` Edits / `7` Verses)

| # | Ref | Tier | Before | After | Basis |
|---:|---|---|---|---|---|
| 1 | `PRO 1:17` | `OLV` | `For a net laid open in plain sight / of every winged bird is spread in vain;` | `For a net is spread out to no avail / in plain sight of every winged bird;` | Fixes split enjambment & redundant `laid open ... is spread`; zero ESV/KJV echo (`2.00` ratio, `16/8`) |
| 2 | `PRO 1:18` | `OLV` | `Yet it is their own blood they wait to shed; / it is their own lives they ambush.` | `Yet their own blood is what they stalk in secret; / it is their own lives they ambush.` | Resolves self-harm ambiguity; matches `אָרַב` ironic poetic justice (`3.40` ratio, `17/5`) |
| 3 | `PRO 1:23` | `ODV` | `Respond to my warning and turn back! / Watch—I will pour out my heart and mind to you / and make my words plain to you.` | `Respond to my warning and turn back! / See—I will pour out my heart and mind to you / and make my words plain to you.` | Idiomatic rendering of `הִנֵּה` before speech-act without `behold` (`2.67` ratio, `24/9`) |
| 4 | `PRO 1:25` | `OLV` | `since you brushed aside all my counsel / and would not accept my reproof,` | `and you brushed aside all my counsel, / refusing to accept my reproof,` | Eliminates stacked `Because..., since...`; matches MT `וַתִּפְרְעוּ` (`2.00` ratio, `12/6`) |
| 5 | `PRO 1:25` | `ODV` | `since you ignored every piece of my counsel / and wanted nothing to do with my correction,` | `and you ignored every piece of my counsel, / wanting nothing to do with my correction,` | Eliminates stacked `Because..., since...`; matches MT `וַתִּפְרְעוּ` (`2.50` ratio, `15/6`) |
| 6 | `PRO 1:31` | `ODV` | `So they will eat whatever harvest their conduct yields / and choke on their own schemes.` | `So they will eat whatever harvest their conduct yields / and have more than their fill of their own schemes.` | Restores fidelity to `שָׂבַע` (H7646, *be sated/surfeited*, not *choke*); zero commercial echo (`3.80` ratio, `19/5`) |
| 7 | `PRO 4:8` | `OLV` | `Esteem her high, and she will raise you up; / embrace her, and honor will be her gift.` | `Hold her high, and she will raise you up; / embrace her, and honor will be her gift.` | Fixes stiff `Esteem her high`; crisp Pilpel `סַלְסְלֶהָ` echo (`3.40` ratio, `17/5`) |
| 8 | `PRO 4:16` | `OLV` | `No sleep visits them unless they have wrought evil; / rest is stripped from them until they topple someone.` | `For no sleep visits them unless they have wrought evil; / rest is stripped from them until they topple someone.` | Restores MT causal `כִּי` linking back to `4:14–15` (`1.73` ratio, `19/11`) |
| 9 | `PRO 4:17` | `OLV` | `They dine daily upon bread of wickedness, / and drink down wine of violent deeds.` | `For they feed upon bread of wickedness, / and drink down wine of violent deeds.` | Restores MT causal `כִּי` and drops unattested `daily` (`2.00` ratio, `14/7`) |

*(Note: `ch_02.json` and `ch_03.json` required `0` edits in Pass 3; all `exegetical_note` entries and `OAV` lines were left untouched.)*

---

## 3. Hard Locks, Swete LXX, DSS & Pass 2A Preservation Checks

| Gate | Target | Verified Result | Status |
|---|---|---|---|
| `H3068` (`יְהוָה`) | `13` (`1:7, 29; 2:5, 6; 3:5, 7, 9, 11, 12, 19, 26, 32, 33`) | `OAV` `YHWH` = `13`, `OLV` `Yahweh` = `13`, `ODV` `Yahweh` = `13`, `0` all-caps `LORD` | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` (verified in `Prov.xml`) | PASS |
| `H7585` (`Sheol`) | `1` (`1:12`), `0` `hell`/`grave` | `1/1/1` (`Sheol` in all 3 tiers; `0` `hell`/`grave`) | PASS |
| Masoretic *Ketiv/Qere* | `9/9` (`1:27; 2:7, 8; 3:15, 27, 28, 30, 34; 4:16`) | `9/9` `Qere` in primary tiers; `Ketiv`/`Qere` verbatim in notes | PASS |
| Prose vs. Poetry & Line Parity | `1:1` prose (`0` `\n`) + `116` poetic (`>= 2` lines, exact `\n` parity) | `1` prose + `116` poetic, `100%` line parity | PASS |
| Swete LXX (`Pro`) CSV Check | `1:16` & `4:7` blank; `3:16[1]`, `3:22[1]`, `4:27[1–2]` additions | Verified directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` | PASS |
| `4Q102` DSS Extant Bounds | `1:27–2:1` ONLY | Cited solely in `1:1` overview, `1:27–33`, `2:1`; explicitly disclaimed elsewhere | PASS |
| Pass 2A Fixes Intact Verbatim | `14/14` (`3:12 OLV` `a son`, `1:20, 1:25, 3:8, 3:12 note, 3:14, 3:24, 4:1, 4:4, 4:11, 4:12, 4:14, 4:15, 4:24`) | `14/14` verified verbatim | PASS |
| Typography & Charter Hygiene | `0` ASCII quotes, balanced curly quotes, `0` `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` archaicisms/doubled words/stray `*`/`_`/meta-language/`->`, `0` `OLV==ODV` | `0` issues across all `117` vv & `4` chapters (word ratios `1.40–3.80`, all inside `[0.85, 4.20]`) | PASS |
| `auditor_model` Stamp | Exact required string on `ch_01..04.json` | `4/4` stamped & verified | PASS |

---

## 4. Final Post-Stamp Verification Output

- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `PRO 1`: `([], [])` — `auditor_model = 'Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `PRO 2`: `([], [])` — `auditor_model = 'Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `PRO 3`: `([], [])` — `auditor_model = 'Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `PRO 4`: `([], [])` — `auditor_model = 'Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- **`verify_wisdom.verify_range("PRO", range(1, 5))`:**
  - `{'book': 'PRO', 'chapters': 4, 'verses': 117, 'issues': [], 'warnings': [], 'info': [], 'h3068': 13, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 13, 'olv_yahweh': 13, 'odv_yahweh': 13, 'poetry': 116, 'sheol_ok': 1, 'kq_ok': 9, 'kq_total': 9, 'kq_pairs': 9, 'auditor_ok': 4}`
