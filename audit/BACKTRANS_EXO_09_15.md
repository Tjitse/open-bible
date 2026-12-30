# Wave E1 Pass 3 — Two-Stage Blind Back-Translation Audit (`EXO 9–15`)

> **Corpus:** Open Bible Clean-Room Old Testament Wave E1 — **Exodus 9–15** (`7` chapters, `205` verses)  
> **Governance:** `CHARTER.md` v2.0 (§5 OT Governance) | `data/ot/glossary_pentateuch.json` (146 locked entries) | `data/ot/EXO/brief_01_15.md`  
> **Prior Audits Verified:** `exports/audit/OT_EXO_09_15_fidelity_audit.md` (Pass 2A — 7 `exegetical_note` fixes untouched) | `exports/audit/OT_EXO_09_15_literary_audit.md` (Pass 2B — clean-room cadence & `53/53/53` parity preserved)  
> **Gate Status:** **`0 errors, 0 warnings`** (`export_bible.audit_ot_chapter`, post-edit & post-stamp)  
> **Stamped `auditor_model`:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_09.json`–`ch_15.json`

---

## 1. Executive Summary & Edit Totals

Using the strict **Two-Stage Blind Back-Translation Protocol**, all **205 verses** across **Exodus 9–15** were first evaluated **blind** (exposing only `verse`, `is_poetry`, `OLV`, and `ODV` — zero Hebrew, zero `OAV`, zero `exegetical_note`, zero prior audit files) to catch English-only ambiguities, pronoun/number confusion, referent gaps, lexeme inconsistency, and meaning drift. In Stage 2, every blind finding was cross-checked against live WLC/OSHB (`data/ot/EXO/ch_09..15.json`), `OAV`, `exegetical_note`, `brief_01_15.md`, `glossary_pentateuch.json`, `CHARTER.md`, and both Pass 2A/2B audit reports.

This adversarial pass uncovered **10 genuine, source-verified surgical defects** (7 `OLV`, 3 `ODV`, 0 `OAV`, 0 `exegetical_note`) — including 4 subtle issues introduced by Pass 2B edits (`10:22`, `10:26`, `11:3`, `12:22`), 2 blind number shifts (`10:2`, `11:9`), 2 internal consistency/specificity fixes (`9:8` bis), 1 over-specific dynamic gloss (`12:34`), and 1 Song of the Sea imagery correction (`15:8`):

| Chapter | Verses | `analytical` (`OAV`) | `literary` (`OLV`) | `dynamic` (`ODV`) | `exegetical_note` | Total Edits | Gate (`audit_ot_chapter`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 9`** | 35 | 0 | **1** (`9:8`) | **1** (`9:8`) | 0 | **2** | `0 errors, 0 warnings` |
| **`EXO 10`** | 29 | 0 | **3** (`10:2, 22, 26`) | 0 | 0 | **3** | `0 errors, 0 warnings` |
| **`EXO 11`** | 10 | 0 | **2** (`11:3, 9`) | 0 | 0 | **2** | `0 errors, 0 warnings` |
| **`EXO 12`** | 51 | 0 | **1** (`12:22`) | **1** (`12:34`) | 0 | **2** | `0 errors, 0 warnings` |
| **`EXO 13`** | 22 | 0 | 0 | 0 | 0 | **0** | `0 errors, 0 warnings` |
| **`EXO 14`** | 31 | 0 | 0 | 0 | 0 | **0** | `0 errors, 0 warnings` |
| **`EXO 15`** | 27 | 0 | 0 | **1** (`15:8`) | 0 | **1** | `0 errors, 0 warnings` |
| **TOTAL** | **205** | **0** | **7** | **3** | **0** | **10** | **`0 errors, 0 warnings`** |

---

## 2. Stage 1 (Blind) → Stage 2 (Unblind) Pericope Review & Key Catches

### Pericope Summary (Blind English-Only Assessment)
- **Plagues — Livestock, Boils, Hail (`EXO 9:1–35`):** Crisp register, clear nested quotes (`9:1–4, 13–19`), vivid parenthetical agricultural note (`9:31–32`). Blind pass caught the `furnace` (`9:8` `ODV`) vs. `kiln` (`9:8` `OLV`, `9:10` `OLV`/`ODV`) inconsistency and dual-handful specificity gap (`9:8` `OLV`). Confirmed `9:14` (`against your heart`), `9:16` (`kept you standing`), `9:17` (`exalting yourself`), `9:33` (`rain`), and `9:34` (`made his heart heavy—both he and his officials`) match Hebrew syntax faithfully.
- **Plagues — Locusts & Darkness (`EXO 10:1–29`):** Blind pass caught **(1)** `10:2` `OLV` blurring `2ms → 2mp`, **(2)** `10:22` `OLV` flipping `sky` (`10:21`) → `heavens` (`10:22`), and **(3)** `10:26` `OLV` shifting `with what` (`מַה־נַּעֲבֹד`) → `how` (muting Moses’s argument for taking the livestock!). Also probed `10:10` (`evil is right in front of you` vs. `evil scheme in mind`), confirming MT’s deliberate double sense documented in `exegetical_note`, and `10:17` (`only` / `רַק` retained in `OAV`/`OLV`, naturally implicit in `ODV`).
- **Final Plague Announced (`EXO 11:1–10`):** Flashback `11:1` (`Now Yahweh had said`) reads seamlessly after `10:29`. Blind pass caught **(1)** awkward `won the people favor from` in `11:3` `OLV` (breaking the exact `נָתַן חֵן` verb link with `12:36` `had given the people favor`) and **(2)** singular-looking `you` in `11:9` `OLV` where Hebrew uses 2mp `אֲלֵיכֶם` (`you both`, Moses and Aaron). Probed `11:4` (`OLV` omits `to Pharaoh`, faithful to MT; `ODV` properly clarifies it).
- **Passover, Unleavened Bread & Exodus (`EXO 12:1–51`):** Strong ritual clarity and lexical separation (`yeast starter` vs. `leavened bread`, `sojourner` vs. `temporary resident`). Blind pass caught **(1)** `12:22` `OLV` `"leave the doorway of his house"` (reads ambiguously in English as "step away from guarding the doorway" rather than "go outside through the doorway") and **(2)** `12:34` `ODV` `"before any yeast could be added"` (over-specifies `טֶרֶם יֶחְמָץ` compared to `12:39` `"had not risen"`). Confirmed `12:37` (`women and children` in `ODV` matches `10:10, 24` for `טַף`).
- **Consecration & Pillar Guidance (`EXO 13:1–22`):** Cleanest prose chapter in the corpus (`0` edits needed). Verified `13:3, 14, 16` (`בְּחֹזֶק יָד` = `by strength of hand`) vs. `13:9` (`יָד חֲזָקָה` = `with a mighty hand`), `13:9` (`זִכָּרוֹן` = `memorial`) vs. `13:16` (`טוֹטָפֹת` = `frontlets`), `13:5, 11` (`Sp2fs` pausal mis-tags properly translated 2ms), and `13:18` (`Sea of Reeds` / `Red Sea`).
- **Red Sea Crossing (`EXO 14:1–31`):** Riveting narrative pacing (`0` edits needed). Probed `14:4` (`And they did so` = Israel, faithful to MT terseness), `14:20` (`OLV` preserves MT’s terse paradox while `ODV` unpacks darkness for Egypt / light for Israel), `14:25` (`ODV` `"swerve and come off"` unpacks both Hiphil senses of `סוּר`, documented in `exegetical_note`), and `14:30` (`Egypt’s dead` / `lying dead`).
- **Song of the Sea (`EXO 15:1–18, 21`) & Marah/Elim (`EXO 15:19–20, 22–27`):** Exhilarating, clean-room poetic rhythm with exact `53/53/53` line parity. Blind pass caught `15:8` `ODV` `"towering wall"` (conflating `נֵד` `H5067` heap/mound with `חֹמָה` `wall` of `14:22, 29`) and `"froze solid"` (importing false ice imagery for `קָפְאוּ` `H7087` thickened/congealed). **Probed & intentionally preserved** `15:25` (`There he established ... and there he tested them`): blind reading rightly noted pronoun ambiguity between Moses and Yahweh, **preserved** because MT leaves the subject unstated AND adding a third `Yahweh` would break the exact `16/16/16` `H3068` parity lock (`exegetical_note` transparently identifies Yahweh as implicit subject).

---

## 3. Itemized Surgical Edits Applied (10 Total)

| # | Ref | Tier | Category | Before | After | Source / WLC Justification |
| :-: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | **`9:8`** | `OLV` | Specificity (dual) | `“Take handfuls of soot from a kiln,` | `“Take double handfuls of soot from a kiln,` | Dual `חָפְנֵיכֶם` (`H2651`, cupped palms / double handfuls), matching `OAV` & `ODV`. |
| 2 | **`9:8`** | `ODV` | Lexeme consistency | `double handfuls of soot from a furnace,` | `double handfuls of soot from a kiln,` | Same noun `כִּבְשָׁן` (`H3536`) rendered `kiln` in `9:8` `OAV`/`OLV` & `9:10` all 3 tiers. |
| 3 | **`10:2`** | `OLV` | Pronoun/number shift | `—so that you may know that I am Yahweh.”` | `—so that all of you may know that I am Yahweh.”` | Hebrew shifts from `2ms` `תְּסַפֵּר` to `2mp` `וִידַעְתֶּם` (matching `OAV` `[pl.]` & `ODV` `all of you`). |
| 4 | **`10:22`** | `OLV` | Parallelism consistency | `So Moses stretched out his hand toward the heavens,` | `So Moses stretched out his hand toward the sky,` | Restores command-fulfillment echo with `10:21` `OLV` (`toward the sky`, both `עַל־הַשָּׁמָיִם`). |
| 5 | **`10:26`** | `OLV` | Meaning drift (Pass 2B) | `and we do not know how we are to serve Yahweh until we get there.”` | `and we do not know what we must use to serve Yahweh until we arrive there.”` | Restores concrete `מַה־נַּעֲבֹד` (`with what`, arguing why livestock must go) without echoing ESV. |
| 6 | **`11:3`** | `OLV` | Diction / echo (`12:36`) | `Yahweh won the people favor from the Egyptians;` | `Yahweh gave the people favor among the Egyptians;` | Restores exact `נָתַן חֵן` verb (`gave`) matching `12:36` (`had given the people favor`) while keeping 0× `in the sight of`. |
| 7 | **`11:9`** | `OLV` | Pronoun/number clarity | `“Pharaoh will not listen to you,` | `“Pharaoh will not listen to you both,` | Hebrew `2mp` `אֲלֵיכֶם` addresses Moses *and Aaron* (matching `OAV` `[pl.]` & `ODV` `you both`). |
| 8 | **`12:22`** | `OLV` | Blind ambiguity (Pass 2B) | `None of you shall leave the doorway of his house until morning.` | `None of you shall step out through the doorway of his house until morning.` | Eliminates misleading `"leave the doorway"` wording for `לֹא תֵצְאוּ ... מִפֶּתַח־בֵּיתוֹ` without echoing ESV. |
| 9 | **`12:34`** | `ODV` | Over-specification | `before any yeast could be added,` | `before it could rise,` | Exact match to `טֶרֶם יֶחְמָץ` (`before it was leavened`) and `12:39` `ODV` (`had not risen`). |
| 10 | **`15:8`** | `ODV` | Imagery / lexeme precision | `the rushing waters stood upright like a towering wall;\nthe deep waters froze solid in the heart of the sea.` | `the rushing waters stood upright like a towering mound;\nthe deep waters congealed in the heart of the sea.` | Keeps `נֵד` (`H5067` heap/mound) distinct from `חֹמָה` (`wall`, `14:22, 29`), removes false ice imagery for `קָפְאוּ` (`H7087`), preserves 3-line parity. |

---

## 4. Hard Locks, Hygiene & Pass 2A/2B Preservation Verification

| Lock / Gate Item | Status | Post-Edit Verification |
| :--- | :---: | :--- |
| **`H3068` (`יהוה`) exact parity** | PASS | `24 / 21 / 6 / 19 / 15 / 17 / 16` = **`118`** (`OAV` `YHWH` = `OLV` `Yahweh` = `ODV` `Yahweh` = `118`; `0` `LORD`/`Jehovah`). |
| **`15:2` `H3050` (`יָהּ`)** | PASS | **`Yah`** in `OAV`, `OLV`, and `ODV`. |
| **`15:17` `H136` (`אֲדֹנָי`)** | PASS | **`Lord`** in `OAV`, `OLV`, and `ODV`. |
| **`15:13` `H1350` (`גָּאַל`)** | PASS | **`redeemed`** across all 3 tiers. |
| **`10:19; 13:18; 15:4, 22` `יַם־סוּף`** | PASS | `OAV` **`Sea of Reeds [Red Sea]`**, `OLV` **`Sea of Reeds`**, `ODV` **`Red Sea`** (`4/4` exact). |
| **`15:1–18, 21` `is_poetry: true` & line parity** | PASS | Strictly 19 poetic verses (`>= 2` lines each); exact **`53 / 53 / 53`** `\n` lines (`OAV`/`OLV`/`ODV`). Zero newlines in prose verses. |
| **Pass 2A 7 `exegetical_note` fixes** | PASS | All 7 intact verbatim: `12:8`, `13:3`, `14:30`, `15:11`, `15:17`, `15:20`, `15:22`. |
| **Formatting & register hygiene** | PASS | `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `100%` balanced curly double quotes (`“ ”`) & single quote depth (`0` across all 7 chs × 3 tiers), `0` stray markdown `*`/`_`, `0` `shall` or contractions in `ODV`, `0` doubled words, `0` archaisms in `OLV`/`ODV`. |
| **Word-ratio guardrail (`0.85–4.20`)** | PASS | All 615 tier strings pass cleanly (zero outliers `< 0.90` or `> 3.50`). |
| **Cross-tier `OAV`/`OLV`/`ODV` drift scan** | PASS | All negations, `hosts`/`divisions` (`12:17, 41, 51`), `firstborn`/`first-opener` (`13:12, 13, 15`), and `only`/`forever` nuances verified intentional. |

---

## 5. Final Automated Gate Output (Post-Stamp)

```text
=== FULL GATE & HYGIENE VERIFICATION ===
EXO 09: errs=0 warns=0 H3068=24/24/24/24 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 10: errs=0 warns=0 H3068=21/21/21/21 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 11: errs=0 warns=0 H3068=6/6/6/6 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 12: errs=0 warns=0 H3068=19/19/19/19 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 13: errs=0 warns=0 H3068=15/15/15/15 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 14: errs=0 warns=0 H3068=17/17/17/17 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
EXO 15: errs=0 warns=0 H3068=16/16/16/16 issues=[] auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
TOTAL: errs=0 warns=0 H3068=118 poetry_verses=19 lines=[53, 53, 53]
```

No other chapters (`EXO 1–8`, `16–40`) or NT files were modified. **Wave E1 Pass 3 complete.**
