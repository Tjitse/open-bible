# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — Judges 13–16 (`JDG 13–16`, The Samson Cycle)

> **Charter Compliance:** `CHARTER.md` (v2.0)  
> **Scope:** `JDG 13–16` (`4` chapters, `96` verses, `1,604` WLC/OSHB tokens)  
> **Stage 1 Blind Scratch File:** `<local-path>`  
> **Files Audited, Surgically Edited & Stamped:** `translations/ot/JDG/ch_13.json` – `ch_16.json`  
> **Final `auditor_model` Stamp (all 4 files):**  
> `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Executive Summary & Final Verification Gate

- **Stage 1 (Strictly Blind):** Reconstructed all `96` verses solely from `verse`, `is_poetry`, `OLV` (`literary`), and `ODV` (`dynamic`) without reading `OAV`, `exegetical_note`, Hebrew WLC data, `brief_JDG.md`, or prior Pass 2A/2B audit reports. Saved verbatim to `stage1_blind_jdg_13_16.md`.
- **Stage 2 (Source Reconciliation):** Reconciled every blind flag against MT/WLC (`data/ot/JDG/ch_13..16.json`), Swete LXX (Codex Vaticanus `B`), `brief_JDG.md`, `glossary_historical.json`, and Pass 2A/2B audit reports.
- **Surgical Edits Applied:** **`9` surgical fixes** (`8` `OLV`, `1` `ODV`: `ch_13`: `1`, `ch_14`: `2`, `ch_15`: `1`, `ch_16`: `5`), fixing **1 omitted Hebrew noun**, **1 inverted polarity opening word**, **1 passive voice/subject loss in poetry**, **1 dropped conditional protasis hiding a *homoioteleuton* crux**, **1 English ambiguity**, **2 invented words (`newly twisted`, `sat`) / 1 unattested object (`the house`)**, and **2 lexical/prepositional precision fixes (`from Zorah`, `changes of fine clothing`)**.
- **Final `export_bible.audit_ot_chapter` Gate:**
  - `JDG 13`: **`0` errors, `0` warnings** | ratios `[1.56, 2.89]` | `auditor_model` stamped
  - `JDG 14`: **`0` errors, `0` warnings** | ratios `[1.50, 2.94]` | `auditor_model` stamped
  - `JDG 15`: **`0` errors, `0` warnings** | ratios `[1.36, 3.30]` | `auditor_model` stamped
  - `JDG 16`: **`0` errors, `0` warnings** | ratios `[1.57, 3.08]` | `auditor_model` stamped
- **Scope Boundary Integrity:** Zero edits to `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_01..12.json`, `JDG/ch_17..21.json`, `1SA`, `2SA`, `data/nt/`, or `translations/nt/`. Zero edits to `OAV` (`analytical`) or `exegetical_note` fields.

---

## 2. Final Hard-Lock Verification Table

| Metric | Required (`brief_JDG.md` / Charter v2.0) | Verified Post-Pass 3 | Status |
|---|---|---|---|
| Chapters / Verses | `4` / `96` (`25+20+20+31`) | `4` / `96` (`25+20+20+31`) | PASS |
| `auditor_model` (all 4 files) | Exact 5-Pass Committee string | Exact match on `ch_13..16.json` | PASS |
| `H3068` (`25`) + `H3069` (`1`) | **`26 / 26 / 26`** | **`26 / 26 / 26`** | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| `13:8` standalone `H136` | `Lord` (`OAV`/`OLV`/`ODV`) | `Lord` across all 3 tiers | PASS |
| `16:28` compound `H136 + H3069` | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Exact match | PASS |
| `16:23–24` `H430` (Dagon) | Lowercase `god` (`4×` per tier) | `4 / 4 / 4` (`16:23` 2×, `16:24` 2×) | PASS |
| `H5139` (`נָזִיר` Nazirite: `13:5, 7; 16:17`) | **`3 / 3 / 3`** | **`3 / 3 / 3`** | PASS |
| `ch 16` `H5633` (`סֶרֶן` lords/rulers) | **`7×` per tier** (`16:5,8,18[2×],23,27,30`) | `OAV`: `14` tokens (`7×` `lords [rulers]`), `OLV`: `7`, `ODV`: `7` | PASS |
| Locked Poetic Verses (`4` vv / `17` lines) | `14:14` `4/4/4`, `14:18` `6/6/6`, `15:16` `3/3/3`, `16:24` `4/4/4` | **`4/4/4`, `6/6/6`, `3/3/3`, `4/4/4`** | PASS |
| Prose Verses (`is_poetry: false`, `0` `\n`) | `92` (incl. `16:23`) | `92` (incl. `16:23`) | PASS |
| *Ketiv/Qere* (`5` vv / `6` pairs) | `13:17, 16:18, 16:21, 16:25 [2×], 16:26` | All *Qere* in tiers; `Ketiv` & `Qere` in notes | PASS |
| Straight ASCII quotes (`'`/`"`) | `0` | `0` (tiers & notes) | PASS |
| `export_bible.check_curly_balance` | `[]` (0 errors) | `[]` on all 4 chapters × 4 fields (`16/16` clean) | PASS |
| Stray markdown (`*`/`_`) in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall`/`shalt`/contractions in `ODV` | `0` | `0` | PASS |
| Pass 2A surgical edits preserved | `6 / 6` | **`6 / 6`** verified verbatim | PASS |

---

## 3. Itemized Pass 3 Surgical Edits (`9` Edits)

| # | Ref | Tier | Before | After | Blind-Read Discovery & Hebrew Verification |
|---:|---|---|---|---|---|
| 1 | `13:2` | `literary` | `Now in Zorah lived a man of the Danite clan named Manoah; his wife was barren and had borne no children.` | `Now from Zorah came a man of the Danite clan named Manoah; his wife was barren and had borne no children.` | Blind flag caught `in Zorah` vs origin preposition `מִצָּרְעָה` (*from Zorah*; `OAV` and Swete LXX [B] `ἀπὸ Σαρὰλ` confirm *from*). Restores exact preposition while staying echo-free. |
| 2 | `14:18` | `literary` (line 6/6) | `my riddle would never have been found.` | `you would never have found my riddle.` | Blind flag caught passive voice erasing the active 2mp taunt `לֹא מְצָאתֶם חִידָתִי` (*you would not have found my riddle*). Restores active `you` while preserving exact `6/6/6` poetic parity and clean-room distance from ESV/NRSV (*found out*) and NIV/CSB (*solved*). |
| 3 | `14:19` | `literary` | `...and delivered the festal outfits to the men who had declared his riddle.` | `...and delivered the changes of fine clothing to the men who had declared his riddle.` | Blind flag caught terminology drift for `הַחֲלִיפוֹת` (`H2487`) between `14:12–13 OLV` (`changes of fine clothing`) and `14:19 OLV` (`festal outfits`). Harmonizes wager-and-payoff echo across the chapter. |
| 4 | `15:13` | `dynamic` | `“Agreed,” they promised him. “We will only tie you up...` | `“No!” they promised him. “We will only tie you up...` | Blind flag caught polarity softening on Hebrew `לֹא` (*No!*), which directly answers Samson’s fear of attack (`15:12`). Restores direct faithful negation with natural English force. |
| 5 | `16:2` | `literary` | `They encircled the house and kept watch in ambush by the city gate through the night, staying silent until daybreak, telling themselves, “Wait until morning light breaks—then we will kill him.”` | `They encircled the place and kept watch in ambush by the city gate all night, staying silent through the night, telling themselves, “Wait until morning light—then we will kill him.”` | Blind flag caught unattested object `the house` (MT `וַיָּסֹבּוּ` has no explicit noun object; `OAV`/`ODV` supply `the place`), tightened redundant `morning light breaks`, and restored the repeated `כָל־הַלַּיְלָה` (*all night / through the night*). |
| 6 | `16:9` | `literary` | `Men were already concealed in ambush for her inside the inner chamber.` | `An ambush already waited inside the inner chamber on her behalf.` | Blind flag caught misleading English syntax (*in ambush for her* naturally reads as ambushing Delilah rather than waiting at her service/call). Faithfully reflects collective `הָאֹרֵב` and ethical dative `לָהּ`. |
| 7 | `16:11` | `literary` | `“If they lash me securely with unused, newly twisted ropes, my strength will fail and I shall be like any ordinary man.”` | `“If they lash me securely with new ropes never put to work, my strength will fail and I shall be like any ordinary man.”` | Blind flag caught genuine omission of **`מְלָאכָה` (*work*)** and invented modifier **`newly twisted`** in MT `בַּעֲבֹתִים חֲדָשִׁים אֲשֶׁר לֹא־נַעֲשָׂה בָהֶם מְלָאכָה`. Restores exact Hebrew meaning concisely. |
| 8 | `16:13` | `literary` | `He answered her, “Weave the seven braids of my head straight into the loom’s warp.”` | `He answered her, “If you weave the seven braids of my head straight into the loom’s warp…”` | Blind flag caught `OLV` converting MT’s famously truncated conditional protasis `אִם־תַּאַרְגִי` (*If you weave...*) into a bare imperative, obscuring the *homoioteleuton* crux documented in `exegetical_note` (`OAV`/`ODV` both retain `If you weave`). Ellipsis `…` transparently signals the MT seam without interpolating LXX text. |
| 9 | `16:27` | `literary` | `every lord of the Philistines sat inside,` | `every lord of the Philistines was inside,` | Blind flag caught invented posture verb `sat` for verbless Hebrew `וְשָׁמָּה כֹּל סַרְנֵי פְלִשְׁתִּים` (*and there [were] all the lords of the Philistines*). |

---

## 4. Stage 1 Blind Flags Reviewed & Deliberately Retained (No Edit Needed)

All remaining Stage 1 flags were verified against MT/WLC, Swete LXX (`B`), and `exegetical_note` and confirmed as intentional, accurate, or already transparently documented:

- **`13:4, 7, 14` (`ODV` `from now on` / `ceremonially unclean`):** Natural dynamic clarity for prenatal Nazirite command; `13:7` omits the razor clause faithfully matching MT.
- **`13:5, 7; 16:17` (`ODV` `Nazirite set apart to God`):** Exact locked rendering harmonized with `NUM 6` and `glossary_historical.json`; prospective future after `13:3` documented in Pass 2A `13:5` note.
- **`13:8` (`Lord` for `אֲדוֹנָי`):** Exact `H136` lock; `how we should raise` accurately conveys `מַה־נַּעֲשֶׂה לַנַּעַר` in `ODV`.
- **`13:11` (`OLV` `the woman` vs `ODV` `my wife`) & `13:13` (`OLV` `She... to the woman`):** Exact formal MT reflection of `הָאִשָּׁה` in `OLV` and natural idiom in `ODV`.
- **`13:12` (`mishpat`/`ma'aseh`) & `13:17` (*Qere* `your word`):** Accurately captures both `13:12` plural `דְבָרֶיךָ` and `13:17` *Qere* singular `דְבָרְךָ`.
- **`13:18–19` (`OLV` `Yahweh, who worked wondrously` vs `ODV` `Then the angel performed a wondrous act`):** Intentional spectrum expressly documented in `13:19` `exegetical_note` reflecting the genuine Hebrew syntactic ambiguity of `וּמַפְלִא לַעֲשׂוֹת`.
- **`13:23, 25` (`ODV` `all these wonders`, `Camp of Dan`):** Accurate dynamic glossing; `OLV` retains `all these things`, `Mahaneh-dan`, and `impel` (`פָּעַם`).
- **`14:3–4, 11`:** `14:3 OLV` preserves `my own people` (`עַמִּי`); `14:4 ODV` resolves `הוּא` to Yahweh (matching the note’s primary syntax); `14:11 ODV` supplies `the Philistines` clearly.
- **`14:14` (`4/4/4`), `14:15, 17` (7th vs 4th day crux), `15:16` (`3/3/3`), `16:24` (`4/4/4`):** Poetic parity verified; `14:15` note documents MT `שְּׁבִיעִי` vs Swete LXX (`B`) `τετάρτῃ`; `14:17 ODV` (`remaining days`) retained per Pass 2A/2B.
- **`15:3` (`them`), `15:4` (`foxes`), `15:5` (`OLV` `olive groves` vs `ODV` `vineyards and olive groves`):** `15:3` `לָהֶם` addresses father & household; `15:5` `exegetical_note` explicitly documents MT `כֶּרֶם זָיִת` (`OAV`/`OLV`) vs Swete LXX (`B`) `ἀμπελῶνος καὶ ἐλαίας` (`ODV`), retained per Pass 2A/2B.
- **`15:19` (`En-hakkore`), `16:1` (`spend the night`), `16:17` (`mortal` for `כְּכָל־הָאָדָם`), `16:19` (`OLV` `the man` / `ODV` `a man` for `לָאִישׁ`), `16:28` (`for my two eyes` crux):** All faithful, idiomatic, and explicitly noted in the apparatus.

---

## 5. Final Sign-Off

**Judges 13–16 (`JDG 13–16`, The Samson Cycle — 4 chapters, 96 verses, 1,604 tokens)** has passed **Pass 3 Two-Stage Blind Back-Translation Audit** and is **SIGNED OFF** for production export with **`0` errors, `0` warnings**, **`100%` Charter v2.0 compliance**, and final `auditor_model` stamp applied across all four files (`ch_13.json` – `ch_16.json`).
