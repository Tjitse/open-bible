# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — Judges 9–12 (`JDG 9–12`)

- **Scope:** `JDG 9–12` (`4` chapters, `130` strictly prose verses, `2,021` WLC/OSHB tokens — Abimelech, Jotham’s Fable, Tola & Jair, Jephthah, *Shibboleth*, Ibzan/Elon/Abdon)
- **Files Audited & Stamped:** `translations/ot/JDG/ch_09.json`, `ch_10.json`, `ch_11.json`, `ch_12.json`
- **Stage 1 Blind Scratch Artifact:** `<local-path>`
- **Governance & Inputs (Stage 2 only):** `CHARTER.md` (v2.0), `data/ot/JDG/ch_09..12.json` (WLC + Swete LXX [B]), `data/ot/JDG/brief_JDG.md`, `data/ot/glossary_historical.json`, `OT_JDG_09_12_fidelity_audit.md`, `OT_JDG_09_12_literary_audit.md`
- **Final `auditor_model` Stamp (all 4 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Verification Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on all 4 chapters (`ch_09`, `ch_10`, `ch_11`, `ch_12`)
- **Stage 1 Blind Flags Raised:** **`22`** (`B-01` through `B-22`) → **`11` flags yielded `12` source-verified surgical edits**, **`11` flags confirmed intentional/acceptable**

---

## 1. Blind Protocol Confirmation

- **Stage 1 (Strict Blind):** Extracted **only** `verse`, `literary` (OLV), and `dynamic` (ODV) from `ch_09..12.json` across all 130 verses. Zero access to Hebrew source JSON, Swete LXX, `OAV`, `exegetical_note`, `brief_JDG.md`, `glossary_historical.json`, or Pass 2A/2B audit reports until Stage 1 was saved verbatim.
- **Stage 2 (Reconciliation & Surgical Fixes):** Read all source files, briefs, and Pass 2A/2B reports; adjudicated every Stage 1 flag directly against WLC Hebrew and Swete LXX (B); applied **12 genuine surgical edits** (`ch_09`: `6`, `ch_10`: `2`, `ch_11`: `4`, `ch_12`: `0`; `OAV` and `exegetical_note` left 100% untouched); stamped `auditor_model` on all 4 chapters; and passed full programmatic verification.

---

## 2. Final Per-Chapter Verification Matrix

| Ch | Vv | Tokens | `H3068` (src/OAV/OLV/ODV) | Leaks | `LORD` | `is_poetry` | `\n` | ASCII | `[...]` OLV/ODV | MD `*`/`_` | `ODV` `shall`/contr. | `check_curly_balance` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|:---:|:---:|:---:|:---:|---:|---:|---:|---:|---:|:---:|:---:|:---:|
| `9` | 57 | 875 | **`0/0/0/0`** | 0/0/0 | 0 | `false` (57/57) | 0 | 0 | 0 | 0 | 0 / 0 | **`[]` (3/3)** | **`0 err / 0 warn`** | **Stamped** |
| `10` | 18 | 260 | **`7/7/7/7`** | 0/0/0 | 0 | `false` (18/18) | 0 | 0 | 0 | 0 | 0 / 0 | **`[]` (3/3)** | **`0 err / 0 warn`** | **Stamped** |
| `11` | 40 | 663 | **`14/14/14/14`** | 0/0/0 | 0 | `false` (40/40) | 0 | 0 | 0 | 0 | 0 / 0 | **`[]` (3/3)** | **`0 err / 0 warn`** | **Stamped** |
| `12` | 15 | 223 | **`1/1/1/1`** | 0/0/0 | 0 | `false` (15/15) | 0 | 0 | 0 | 0 | 0 / 0 | **`[]` (3/3)** | **`0 err / 0 warn`** | **Stamped** |
| **Total** | **130** | **2,021** | **`22/22/22/22`** *(ch 10–12)* | **0** | **0** | **`0` poetic** | **0** | **0** | **0** | **0** | **0 / 0** | **PASS (12/12)** | **`0 err / 0 warn`** | **4/4 Exact** |

### Hard-Lock Confirmation

| Hard Lock | Result |
|---|---|
| `ch_09` Divine Name (`0/0/0` `YHWH`/`Yahweh`) | **PASS** |
| `ch_10–12` `H3068` (`22/22/22`, `0` `LORD`) | **PASS** |
| *Ketiv/Qere* (`9:8, 9:12, 11:37` — *Qere* in main tiers; both cited in notes) | **PASS** (`3/3`) |
| `10:7` `HTa` `אַף` (`anger` across all 3 tiers) | **PASS** |
| `12:6` `Shibboleth` / `Sibboleth` across all 3 tiers | **PASS** |
| `9:28` `who is Shechem` in `OLV` and `ODV` | **PASS** |
| `is_poetry: false` & `0` `\n` on all 130 verses | **PASS** |
| `OLV` vs `ODV` Jaccard overlap (`> 0.78` count) | **`0` flagged pairs** |

---

## 3. Itemized Surgical Edits Applied (`12` Edits)

### Judges 9 (`6` edits: `5` OLV, `1` ODV)

| Flag | Ref | Tier | Before | After | Source / Blind-Audit Rationale |
|---|---|---|---|---|---|
| `B-01` | `9:2` | `ODV` | `And remind them that I am your own flesh and blood.` | `And remind them that I am their own flesh and blood.` | Fixes pronoun-binding ambiguity (`them` = leaders of Shechem vs `your` = uncles) inside indirect speech, matching `9:3` (“He is our brother”). |
| `B-04` | `9:16` | `OLV` | `if you have moved in truth and blameless honor` | `if you have acted in truth and blameless honor` | Replaces stiff `moved in truth` with accurate `acted` (`עָשִׂיתֶם`, `H6213`) while keeping clean-room distance and locked `blameless` (`H8549`). |
| `B-04` | `9:19` | `OLV` | `if you have truly kept faith and blameless honor` | `if you have indeed acted in truth and blameless honor` | Restores verbatim internal echo with `9:16` for identical Hebrew formula `אִם בֶּאֱמֶת וּבְתָמִים עֲשִׂיתֶם`. |
| `B-06` | `9:27` | `OLV` | `held a harvest festival;` | `held a festival of praise;` | Removes un-lexiconed `harvest` redundancy; renders `הִלּוּלִים` (`H1974`, praise-festivals) faithfully and stays distinct from `ODV`. |
| `B-10` | `9:48` | `OLV` | `lopped off a bough of trees,` | `lopped off a tree bough,` | Smooths awkward English while preserving literal `שׂוֹכַת עֵצִים` (`H7754 + H6086`), distinct from `ODV` (`cut down a branch from the trees`). |
| `B-11` | `9:53` | `OLV` | `Then a lone woman hurled` | `Then a single woman hurled` | **High-value blind catch:** `lone` implies she was alone, contradicting `9:51` (all men and women on the roof). `a single woman` accurately renders `אִשָּׁה אַחַת`, echoes `OLV`’s `a single man` (`9:2`) and `a single stone` (`9:5, 18`), and stays clear of ESV `a certain woman`. |

### Judges 10 (`2` edits: `0` OLV, `2` ODV)

| Flag | Ref | Tier | Before | After | Source / Blind-Audit Rationale |
|---|---|---|---|---|---|
| `B-14` | `10:15` | `ODV` | `Deal with us however you see good—` | `Deal with us however you consider good—` | Fixes slightly unidiomatic `see good` while preserving Pass 2B’s locked `good` (`H2896`) and avoiding glossary-loaded `judge`. |
| `B-15` | `10:18` | `ODV` | `The people and the commanders of Gilead asked one another,` | `The people—that is, the commanders of Gilead—asked one another,` | **High-value blind catch:** Eliminates semantic split into two groups; restores MT apposition `הָעָם שָׂרֵי גִלְעָד` (Swete LXX [B] `ὁ λαὸς οἱ ἄρχοντες Γαλαάδ`). |

### Judges 11 (`4` edits: `3` OLV, `1` ODV)

| Flag | Ref | Tier | Before | After | Source / Blind-Audit Rationale |
|---|---|---|---|---|---|
| `B-16` | `11:13` | `OLV` | `from the Arnon as far as the Jabbok and west to the Jordan—` | `from the Arnon as far as the Jabbok and on to the Jordan—` | Removes unsupported directional gloss `west` absent from MT `מֵאַרְנוֹן וְעַד־הַיַּבֹּק וְעַד־הַיַּרְדֵּן` and Swete LXX (B). |
| `B-18` | `11:33` | `ODV` | `—capturing twenty towns—` | `—across twenty towns—` | Removes unstated verb `capturing`; MT `וַיַּכֵּם ... עֶשְׂרִים עִיר` states he struck them across twenty cities. |
| `B-19` | `11:35` | `OLV` | `you have become the source of my calamity!` | `you have become one of those who trouble me!` | **High-value blind catch:** Restores MT plural partitive `בְּעֹכְרָי` (`among those who trouble me`, echoing Achan in Josh 6:18; 7:25) lost in Pass 2B’s paraphrase; stays distinct from ESV/NIV/NRSV. |
| `B-20` | `11:37` | `OLV` | `Spare me for two months,` | `Let me be for two months,` | **High-value blind catch:** `Spare me` wrongly suggests pleading to be spared from execution; `Let me be` matches `הַרְפֵּה מִמֶּנִּי` (`let go of me / leave me alone`) neutrally without echoing ESV/NIV/NRSV verbatim. |

### Judges 12 (`0` edits)

All 15 verses passed blind reconstruction cleanly with zero genuine drift, ambiguity, or error requiring alteration.

---

## 4. Stage 1 Flags Resolved Without Edit (`11` Flags)

| Flag | Ref | Disposition & Source Verification |
|---|---|---|
| `B-02` | `9:6` | Accurate rendering of construct `עִם־אֵלוֹן מֻצָּב` (`beside the oak of the pillar` / `standing pillar`). |
| `B-03` | `9:9` | `בִּי` (`by/in me`, referring to the olive tree’s oil) rendered idiomatically as `with which` (`OLV`) and `used to` (`ODV`); `OAV` keeps `by which`. |
| `B-05` | `9:21` | `ODV` `stayed out of reach of` is natural dynamic rendering of `מִפְּנֵי`; `OLV` keeps explicit `for fear of`. |
| `B-07` | `9:29` | `OLV` keeps literal `And he said to Abimelech`; `ODV` `boasted against Abimelech` naturally unpacks the absent-addressee taunt. |
| `B-08` | `9:31` | `צָרִים` (`H6696`, besieging / stirring up against) properly explained in `exegetical_note`; context fits `stirring up` / `turning`. |
| `B-09` | `9:44` | **Confirmed intentional MT retention:** MT reads plural `וְהָרָאשִׁים` even though v. 43 specifies three companies (1 + 2 = 3). `OAV`/`OLV` faithfully retain plural `companies`, documented in `exegetical_note` alongside Swete LXX (B) `οἱ ἀρχηγοί`. |
| `B-12` | `10:8` | `ODV` clause smoothing (`Starting that very year... for eighteen years`) and `former` clarify Transjordanian context without altering meaning. |
| `B-13` | `10:11–12` | Both tiers clearly resolve MT’s rhetorical anacoluthon; explained in `exegetical_note`. |
| `B-17` | `11:26` | `בָּעֵת הַהִיא` (`at that time`, referring to the 300-year span) accurately rendered idiomatically; `OAV` keeps literal `in that time`. |
| `B-21` | `11:40` | `ODV` doublet `commemorate and lament` explicitly documented in `exegetical_note` (bridging Hebrew `לְתַנּוֹת` `H8567` and Swete LXX [B] `θρηνεῖν`); `OAV`/`OLV` keep single `recount`/`commemorate`. |
| `B-22` | `12:4` | `OLV` (`fugitives ... dwelling in the midst of`) and `ODV` (`renegades ... living right among`, Pass 2A Edit 5) both faithfully render MT’s taunt crux. |

---

## 5. Final Pass 3 Verdict

**PASS — FINAL SIGN-OFF COMPLETE.** Judges 9–12 (`4` chapters, `130` prose verses, `2,021` tokens) is approved, stamped with `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on all four files, verified with **`0 errors, 0 warnings`** via `export_bible.audit_ot_chapter`, and fully compliant with `CHARTER.md` v2.0.
