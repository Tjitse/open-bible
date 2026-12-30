# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 6–9

- **Scope:** `JOB 6:1–9:35` (`4` chapters, `108` verses, `817` WLC/OSHB tokens)
- **Status:** **PASS (Pass 2A Complete)** — `13` surgical edits applied across `ch_06.json`–`ch_09.json`; `auditor_model` left `""` for Pass 3.
- **Governance:** `CHARTER.md` v2.0, `glossary_wisdom.json`, `data/ot/JOB/brief_JOB.md`, WLC/OSHB (`sources/morphhb/wlc/Job.xml`), BDB, Swete `LXX-B` (`data/ot/JOB/ch_06..09.json`).

---

## 1. Automated Gate Verification (Post-Edit)

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", ch, src, tr)` (`ch 6–9`) | **`([], [])`** for all `4` chapters (`ch_06..09`) |
| `verify_wisdom.verify_range("JOB", range(6, 10))` | `108` vv, `poetry: 105`, `h3068: 0`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 0`, `olv_yahweh: 0`, `odv_yahweh: 0`, `sheol_ok: 1`, `kq_ok: 7/7`, `warnings: []`, `issues:` **only** expected `missing auditor_model` (`auditor_model == ""` × `4`) |
| Prose / Poetry & `\n` Parity | `3` prose (`6:1, 8:1, 9:1`, `0` `\n`) / `105` poetry (exact 3-tier `\n` parity, all `>= 2` lines) |
| `word_ratio` Guardrail (`[0.85, 4.20]`) | **PASS** — tightest short vv: `6:1` (`1.00–1.67`), `8:1` (`1.25–1.75`), `9:1` (`1.00–1.67`), `7:14` (`2.75–3.00`), `7:18` (`2.25–3.00`), `9:6` (`2.20–2.80`), `9:31` (`2.80–3.20`) |
| Verbatim Swete `LXX-B` Greek Check (NFC exact) | **`0` mismatches** (down from `4` accent/lemma-form discrepancies fixed below) |
| Hygiene (ASCII quotes, curly balance, `*`/`_`, meta-language, doubled words, `[...]`/`behold`/`shall`/`LORD`/contractions in OLV/ODV) | **`0` issues** |

---

## 2. Hard Locks & Textual Criticism Verification

- **Divine Names:** `H3068 = 0` (`0` `YHWH`/`Yahweh`/`LORD`); `H430 = 0`; `H433` (*Eloah*) = `4×` (`6:4, 8, 9; 9:13`); `H7706` (*Shaddai*) = `4×` (`6:4, 14; 8:3, 5`); `H410` (*El*) = `5×` (`8:3, 5, 13, 20; 9:2`). All rendered consistently per glossary lock.
- **`JOB 7:9` (`H7585` `שְׁאוֹל`):** **`Sheol`** across all `3` tiers (OAV `Sheol [underworld]`, OLV `Sheol`, ODV `Sheol`; zero *hell*/*grave*).
- **All `7/7` Masoretic *Ketiv/Qere* Pairs Verified (vs. `Job.xml`):**
  1. `6:2` — K `והיתי` / Q `וְהַוָּתִי` (follows Qere; note cites both) — **PASS**
  2. `6:21` — K `לא` / Q `לוֹ` (follows Qere; note cites both + Swete variant) — **PASS**
  3. `6:29` — K `ושבי` / Q `וְשׁוּבוּ` (follows Qere; note cites both) — **PASS** (OLV lexicon tightened; see §3)
  4. `7:1` — K `על` / Q `עֲלֵי` (follows Qere; note cites both) — **PASS**
  5. `7:5` — K `וגיש` / Q `וְגוּשׁ` (follows Qere; note cites both) — **PASS**
  6. `9:13` — K `תחתו` / Q `תַּחְתָּיו` (follows Qere; note cites both) — **PASS**
  7. `9:30` — K `במו` / Q `בְמֵי` (follows Qere; note cites both) — **PASS**
- **Key Locks & Special Features:**
  - `7:12` `תַּנִּין` (`H8577b`) → *sea-monster / sea monster / monstrous sea creature* (not *jackal*) — **PASS**
  - `7:20` *Tiqqun Soferim* (`עָלַי` vs. `עָלֶיךָ` / Swete `εἰμὶ δὲ ἐπὶ σοὶ φορτίον`) and `2×` false `Sp2fs` `לָךְ` noted — **PASS**
  - `8:10` false `Sp2fs` `לָךְ` noted — **PASS**
  - `9:8` `בָּמֳתֵי יָם` (`H1116`) → *high-waves [backs] / crests / surging waves of the sea* (not *high place*) — **PASS**
  - `9:13` `רָהַב` (`H7293`) → `Rahab` across all `3` tiers (distinguished from `רָחָב` of Jericho) — **PASS**
  - `9:33` `מוֹכִיחַ` (`H3198`) → *arbiter / neutral mediator*; `לֹא`/`לוּא` + Swete `μεσίτης` noted — **PASS**
- **DSS Extant Bounds:** `ch 6` (none extant), `ch 7` (`4Q99` `7:11–13`), `ch 8` (`4Q100` `8:15–17`), `ch 9` (none extant) — **100% accurate**.
- **Programmatic WLC Hapax & Frequency Verification:** Verified all `29` cited Strong’s lemmas against `data/ot/`: `H16` (`1×`), `H1487` (`1×`), `H2215` (`1×`), `H2495` (`1×`), `H2862` (`1×`), `H2866` (`1×`), `H2907` (`1×`), `H4267` (`1×`), `H4472` (`1×`), `H4645` (`1×`), `H5076` (`1×`), `H5153` (`1×`), `H5539` (`1×`), `H6426` (`1×`), `H6990` (`1×`), `H7373` (`1×`), `H3` (`2×`), `H1161` (`2×`), `H1741` (`2×`), `H5908` (`2×`), `H260` (`3×`), `H7779` (`4×`), `H1892` (`5×` Job), `H7845` (`7×` Job), `H2611` (`8×` Job), unique defective `רִישׁוֹן` (`8:8`), unique Poel `לִמְשֹׁפְטִי` (`9:15`), `PSA 103:16` verbatim match (`7:10`). **Caught & fixed `H3524` (`כַּבִּיר`) count error at `8:2`!**

---

## 3. Itemized Surgical Edits Applied (`13` Replacements)

| Ref | Field | Before → After | Philological / Verification Rationale |
|---|---|---|---|
| `JOB 6:29` | `literary` | `my integrity still stands.` → `my righteousness still stands.` | `צִדְקִי` (`H6664` `צֶדֶק`) denotes *righteousness / just cause*, distinct from `תֹּם`/`תֻּמָּה` (*integrity*). |
| `JOB 7:1` | `dynamic` | `Is not human life on earth ... are not our days` → `Is not a mortal’s life on earth ... are not his days` | Preserves Hebrew `לֶאֱנוֹשׁ` + `3ms` suffix `יָמָיו` (*his days*) consistently across all tiers. |
| `JOB 7:1` | `exegetical_note` | `Swete LXX πειρατήριον` → `Swete LXX πειρατήριόν ἐστιν` | Exact verbatim NFC match to Swete `LXX-B` accentuation. |
| `JOB 7:9` | `exegetical_note` | `Swete LXX ᾅδης, ‘Hades’` → `Swete LXX εἰς ᾅδην, ‘into Hades’` | Exact verbatim NFC match to Swete `LXX-B`. |
| `JOB 7:12` | `exegetical_note` | `rendered θάλασσα ... ἢ δράκων in Swete LXX` → `rendered θάλασσά εἰμι ἢ δράκων in Swete LXX` | Exact verbatim NFC match to Swete `LXX-B`. |
| `JOB 7:17` | `dynamic` | `make so much of us, / and fix all your attention on us,` → `make so much of him, / and fix all your attention on him,` | Fixes singular-to-plural shift (`a mere human being ... us`) and restores `3ms` fidelity (`תְגַדְּלֶנּוּ`, `אֵלָיו`, Ps 8:5). |
| `JOB 7:18` | `dynamic` | `examining us every morning / and putting us on trial` → `examining him every morning / and putting him on trial` | Continues `3ms` fidelity (`וַתִּפְקְדֶנּוּ`, `תִּבְחָנֶנּוּ`). Ratio `11/4 = 2.75`. |
| `JOB 7:20` | `literary` | `what have I done to you,` → `what do I do to you,` | `אֶפְעַל` (`H6466`) is Qal *yiqtol* `1cs` (ongoing/hypothetical effect), not past/perfect. |
| `JOB 8:2` | `exegetical_note` | `כַּבִּיר, 10× in Job;` → `כַּבִּיר, 7× in Job out of 10× in the Old Testament;` | **Factual WLC fix:** `H3524` occurs `7×` in Job (`8:2; 15:10; 31:25; 34:17, 24; 36:5 [2×]`) and `3×` in Isaiah (`16:14; 17:12; 28:2`). |
| `JOB 8:4` | `literary` | `If your children have sinned against him, / he has delivered them` → `If your children sinned against him, / he delivered them` | Restores past eventive force of *qatal* `חָטְאוּ` + *wayyiqtol* `וַיְשַׁלְּחֵם` pointing to Job’s slain children (`1:18–19`). |
| `JOB 8:16` | `exegetical_note` | `Swete LXX ὑγρός` → `Swete LXX ὑγρὸς γάρ ἐστιν` | Exact verbatim NFC match to Swete `LXX-B`. |
| `JOB 8:21` | `exegetical_note` | `spelling of מָלֵא (H4390, ‘will fill,’ cf. Ps 126:2)` → `spelling of מָלֵא (H4390, ‘will fill’; for the same mouth-and-laughter image, cf. Ps 126:2)` | Clarifies that `PSA 126:2` (`יִמָּלֵא`) shares the metaphor, not the Aramaizing final-*he* spelling. |
| `JOB 9:10` | `exegetical_note` | `(changing only ‘and’ to ‘until,’ ... parallel with נִפְלָאוֹת עַד־אֵין מִסְפָּר, ...)` → `(changing ‘and’ to ‘until’ in line 1, ... and adding ‘and’ before נִפְלָאוֹת עַד־אֵין מִסְפָּר, ...)` | Precisely describes both micro-changes between `JOB 5:9` and `JOB 9:10`. |
