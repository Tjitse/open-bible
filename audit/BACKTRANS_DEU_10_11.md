# Wave D1 Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 10–11 (`DEU 10–11`)

> **Scope:** `open-bible/translations/ot/DEU/ch_10.json`, `ch_11.json` (2 chapters, 54 verses, 832 WLC/OSHB tokens)
> **Milestone:** **Completes ALL 11/11 chapters of Deuteronomy Wave D1 (`DEU 1–11`, 348 verses, 5,286 tokens).**
> **Base Text:** Masoretic Text (Westminster Leningrad Codex / `openscriptures/morphhb`, CC BY 4.0)
> **Secondary Witnesses:** Swete Septuagint (`LXX`, 1909–1930, Codex Vaticanus `B` base), Samaritan Pentateuch (`SP`), verified Qumran DSS bounds (`brief_01_11.md` §7.1)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance) · `glossary_pentateuch.json` (**146 locked entries — UNMODIFIED**) · Prior audits: `OT_DEU_10_11_fidelity_audit.md` (Pass 2A) & `OT_DEU_10_11_literary_audit.md` (Pass 2B)
> **Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (on BOTH `ch_10.json` and `ch_11.json`)
> **Audit Verdict:** **PASS — `0 errors, 0 warnings`** on both chapters after **10 surgical edits** (`4` in `DEU 10`, `6` in `DEU 11`).

---

## 1. Edit Count Summary by Chapter & Field

| Chapter | Verses Audited | Verses Edited | `OAV` Edits | `OLV` Edits | `ODV` Edits | `exegetical_note` Edits | Total Field Edits |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 10`** | 22 | 4 | 1 | 1 | 0 | 2 | **4** |
| **`DEU 11`** | 32 | 5 | 0 | 1 | 3 | 2 | **6** |
| **Combined** | **54** | **9** | **1** | **2** | **3** | **4** | **10** |

---

## 2. Quantitative Gate Verification Summary

| Metric / Gate | `DEU 10` | `DEU 11` | Combined (`DEU 10–11`) | Status |
| :--- | :---: | :---: | :---: | :---: |
| Verses (MT / Translation / Swete LXX) | 22 / 22 / 22 | 32 / 32 / 32 | **54 / 54 / 54** | ✅ PASS |
| WLC Tokens | 324 | 508 | **832** | ✅ PASS |
| `H3068` (`יְהוָה`) | 21 | 18 | **39** | ✅ PASS |
| `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh` | 21 / 21 / 21 | 18 / 18 / 18 | **39 / 39 / 39** | ✅ PASS |
| All-caps `LORD` in `OAV`/`OLV`/`ODV` | 0 | 0 | **0** | ✅ PASS |
| `is_poetry: true` / `\n` line breaks | 0 / 0 | 0 / 0 | **0 / 0** | ✅ PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | **0** | ✅ PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | **0** | ✅ PASS |
| Stray markdown (`*`, `_`, `` ` ``) | 0 | 0 | **0** | ✅ PASS |
| Doubled adjacent words | 0 | 0 | **0** | ✅ PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | **0 / 0** | ✅ PASS |
| Tier curly double quotes (`“/”`) | `OAV` 2/2, `OLV` 2/2, `ODV` 2/2 | `OAV` 0/0, `OLV` 0/0, `ODV` 0/0 | **100% balanced** | ✅ PASS |
| Tier curly single quotes / apostrophes (`‘/’`) | `0/0` across all 3 tiers | `OLV` 0/4\* (0 unbalanced) | **100% balanced** | ✅ PASS |
| Note curly quotes (`“/”` and `‘/’` stack check) | 22/22 balanced | 32/32 balanced | **100% balanced**† | ✅ PASS |
| Word-count ratio (`0.85–4.2` gate) | `1.29` (`10:9` OLV) – `2.90` (`10:20` OAV) | `1.22` (`11:2` OLV) – `3.67` (`11:15` OAV) | **All 54 vv in range** | ✅ PASS |
| `export_bible.audit_ot_chapter` | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | **`0 errors, 0 warnings`** | ✅ PASS |
| `auditor_model` stamped | Exact committee string | Exact committee string | **2/2 stamped** | ✅ PASS |

\* Possessive apostrophes in `DEU 11` `OLV`: `Egypt’s` (`11:4`), `heaven’s` (`11:11`), `Yahweh’s` (`11:17`), `children’s` (`11:21`).
† Single automated stack-check hit on `10:15` (`v. 14’s`) is a numeric possessive apostrophe, verified manually.

---

## 3. Stage 1 Blind Back-Translation Protocol Attestation

1. **Strict Blind Extraction:** Only the `literary` (`OLV`) and `dynamic` (`ODV`) English fields for all 54 verses of `DEU 10–11` were extracted (`dump_blind.py` → `stage1_blind_deu_10_11.txt`), with zero exposure to WLC Hebrew, `analytical` (`OAV`), `exegetical_note`, Swete LXX, SP, DSS, `glossary_pentateuch.json`, `brief_01_11.md`, or prior audit reports.
2. **Locked Blind Notes:** Independent Hebrew reconstructions and potential drift flags were locked across all 54 verses in `stage1_blind_notes.md` **prior to** Stage 2 source inspection.
3. **Key Blind Flags Confirmed Genuine in Stage 2:**
   - **`10:17` `OLV`:** Blind reading immediately flagged missing definite article (`God great, mighty, and awesome` → confirmed articular `הָאֵל הַגָּדֹל הַגִּבֹּר וְהַנּוֹרָא`!).
   - **`11:2` `ODV`:** Blind reading immediately questioned `Remember today` for implied `וִידַעְתֶּם` (*know/acknowledge/recognize*) and its syntactic attachment — confirmed genuine lexical drift (`יָדַע` ≠ `זָכַר`) AND misplaced main-clause object!
   - **`11:8` vs `11:22` `OLV`/`ODV`:** Blind reading flagged `this entire commandment` (`11:8`) vs `all this commandment` (`11:22`) — confirmed **`11:8` lacks demonstrative `הַזֹּאת`**, whereas `11:22` has `הַזֹּאת`!
   - **`11:10` `ODV`:** Blind reading flagged `irrigate it by foot` as ambiguous in English (sounds like *walking on foot* rather than working sluices/device *with your foot* — confirmed `בְרַגְלְךָ`).
4. **Additional Stage 2 Adversarial Catches:**
   - **`10:15` `OAV`:** Dropped restrictive particle `רַק` (`H7535`, *only*), already present in `OLV` (`only`) and `ODV` (`exclusively`).
   - **`10:6–7` `exegetical_note`:** Lone `Aravah` spellings in all of `DEU 1–11` (all other 25× occurrences use `Arabah`, incl. `11:30`).
   - **`11:13` & `11:28` `exegetical_note`:** Two missing commas introduced during Pass 2A apparatus insertions.

---

## 4. Stage 2 Adversarial Comparison — Itemized Surgical Edits (**10 Total**)

| # | Ref | Field | Before | After | Source-Verified Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `DEU 10:6` | `exegetical_note` | `the Aravah corridor` | `the Arabah corridor` | Harmonizes spelling with all 25× `Arabah` occurrences across `DEU 1–11` (incl. `11:30`). |
| 2 | `DEU 10:7` | `exegetical_note` | `the southern Aravah` | `the southern Arabah` | Harmonizes spelling with all 25× `Arabah` occurrences across `DEU 1–11` (incl. `11:30`). |
| 3 | `DEU 10:15` | `analytical` | `Yet on your [sg.] fathers YHWH set-affection [delighted] to love them,` | `Yet only on your [sg.] fathers YHWH set-affection [delighted] to love them,` | Restores dropped restrictive particle `רַק` (`H7535`, *only*), matching `OLV` (`only`), `ODV` (`exclusively`), and `10:15` note. |
| 4 | `DEU 10:17` | `literary` | `Lord of lords—God great, mighty, and awesome,` | `Lord of lords—the God who is great, mighty, and awesome,` | Blind catch: restores definite article on articular appositive `הָאֵל הַגָּדֹל הַגִּבֹּר וְהַנּוֹרָא` while preserving Hebrew word order (`הָאֵל` fronted) and clean-room diction (no ESV echo). |
| 5 | `DEU 11:2` | `dynamic` | `Remember today that I am not speaking to your children, who never knew or witnessed the discipline of Yahweh your God—his greatness, his mighty hand, and his outstretched arm,` | `Recognize today—I am not speaking to your children, who never knew or witnessed it—the discipline of Yahweh your God, his greatness, his mighty hand, and his outstretched arm,` | **Major blind catch:** Fixes `וִידַעְתֶּם` (`H3045`, *know/recognize*, NOT `זָכַר` *remember*) and restores `the discipline … outstretched arm` as direct object of the main verb rather than subordinating it inside the parenthetical clause about the children. |
| 6 | `DEU 11:8` | `literary` | `Therefore keep this entire commandment that I command you today,` | `Therefore keep the entire commandment that I command you today,` | Blind catch: MT `11:8` reads `אֶת־כָּל־הַמִּצְוָה` (NO demonstrative `הַזֹּאת`), contrasting with `11:22` (`הַזֹּאת`). |
| 7 | `DEU 11:8` | `dynamic` | `Therefore carefully obey this entire command that I am giving you today,` | `Therefore carefully obey the entire command that I am giving you today,` | Aligns `ODV` with MT `אֶת־כָּל־הַמִּצְוָה` (no `הַזֹּאת`) and `OAV`/`OLV`. |
| 8 | `DEU 11:10` | `dynamic` | `had to irrigate it by foot like a vegetable garden.` | `had to irrigate it with your foot like a vegetable garden.` | Blind catch: removes English idiom ambiguity of `by foot` (*walking*), faithfully reflecting Hebrew `בְּרַגְלְךָ` (*using your foot* to work sluices/device). |
| 9 | `DEU 11:13` | `exegetical_note` | `to 2ms adds ‘all’ (πάσας),` | `to 2ms, adds ‘all’ (πάσας),` | Punctuation fix restoring missing comma in Pass 2A Swete LXX note. |
| 10 | `DEU 11:28` | `exegetical_note` | `‘the curses’ repeats ὅσα ἐγὼ ἐντέλλομαι ὑμῖν σήμερον` | `‘the curses,’ repeats ὅσα ἐγὼ ἐντέλλομαι ὑμῖν σήμερον` | Punctuation fix restoring missing comma in Pass 2A Swete LXX note. |

---

## 5. Verification of Requested Checkpoints & Harmonizations

| Ref | Checkpoint | Status & Findings |
| :--- | :--- | :--- |
| **`10:5`** | Enduring state (`וַיִּהְיוּ שָׁם`) | ✅ `OAV` `and they have been there`; `OLV` `and there they remain`; `ODV` `They remain there still`. Clean and accurate. |
| **`10:6–7`** | Moserah itinerary & Aaron | ✅ Proper names preserved (`Beeroth Bene-jaakan`, `Moserah`, `Eleazar`, `Gudgodah`, `Jotbathah`; `ODV` glosses `Beeroth` as `wells of Bene-jaakan`). `Aravah` → `Arabah` harmonized in both notes. SP Hor harmonization documented. |
| **`10:9`** | `חֵלֶק` = `portion` | ✅ `portion` (`H2506a`, overriding OSHB `smoothness`) across all 3 tiers; echoes `NUM 18:20`. `ODV` `fellow tribes` idiomatic for `אֶחָיו`. |
| **`10:10`** | `גַּם בַּפַּעַם הַהִוא` | ✅ Blind flag verified acceptable: `OAV` `also at that time`; `OLV` `Once more`; `ODV` `Once again` (referring to the second 40-day stay). |
| **`10:12–13`** | Wholehearted devotion & syntax | ✅ `OLV` participial chaining after `Only to fear` preserves all 5 requirements without meaning drift and maintains Pass 2B anti-echo; `whole heart and [your whole] soul` harmonized with `11:13`. |
| **`10:16`** | `עָרְלַת לְבַבְכֶם` | ✅ `OAV`/`OLV` retain concrete `foreskin of your heart`; `ODV` unpacks metaphor (`Cut away the stubbornness of your hearts`). Accurate. |
| **`10:17`** | `God of gods and Lord of lords` | ✅ Locked title exact across all 3 tiers (`H430#6` lowercase `gods`, `H136#7 + H113#8`); `shows no partiality` verified; `OLV` definite article restored (`the God who is great, mighty, and awesome`). |
| **`10:18–19`** | Justice & love for `גֵּר` | ✅ `sojourner` (`OAV`/`OLV`) / `resident alien` (`ODV`) locked per glossary; `bread`/`food` and `clothing`; Swete LXX `προσηλύτῳ` plus documented. |
| **`11:4`** | `יַם־סוּף` consistency | ✅ Checked across `DEU`: `1:40`, `2:1`, `11:4` all use `[the] Sea of Reeds [Red Sea]` (`OAV`) and `Red Sea` (`OLV`/`ODV`). Consistent. |
| **`11:10`** | Egypt foot-irrigation | ✅ `OLV` `from which you came out` preserved; `ODV` tightened `by foot` → `with your foot`. |
| **`11:14–16`** | MT 1cs `give` & LXX shift | ✅ MT 1cs `I will give` preserved in `11:14–15` across all 3 tiers (`ODV` `send`/`provide`); `11:15b`→`11:16a` LXX boundary shift & `יִפְתֶּה` (`H6601b` vs `H6601a`) accurately documented. |
| **`11:18–20`** | Harmonization w/ `DEU 6:6–9` | ✅ `11:18b` matches `6:8` verbatim (`OLV`/`ODV`, 2mp-adjusted in `ODV`); `11:19` matches `6:7` while distinguishing `לִמַּד` (*teach*) vs `שִׁנַּן` (*sharpen*); `11:20` matches `6:9` verbatim (`OLV`/`ODV`). |
| **`11:22`** | `שָׁמֹר תִּשְׁמְרוּן` & `הַזֹּאת` | ✅ `carefully keep` / `all this commandment` (`הַזֹּאת` preserved, contrasted cleanly with `11:8` fix). |
| **`11:24`** | Territorial borders | ✅ `OLV` `and from the River` smooths boundary pairs (matches `ODV` & LXX `καὶ ἀπὸ τοῦ ποταμοῦ`); `ODV` `southern wilderness` / `Mediterranean Sea in the west` idiomatic geographic clarity. |
| **`11:25`** | `dread … fear` order | ✅ Exact MT/LXX order `dread … fear` (`פַּחְדְּכֶם וּמוֹרַאֲכֶם`) across all 3 tiers (`OAV`, `OLV`, `ODV`). |
| **`11:30`** | `Gilgal` / `oaks of Moreh` | ✅ `Gilgal` (`H1537`), `oaks of Moreh` (`H436 + H4176`), `Arabah`, `the Canaanites` (matching `DEU 1:7; 7:1` in `OAV`), and SP `מול שכם` + LXX `Γολγόλ` / `τὸ κατοικοῦν ἐπὶ δυσμῶν` verified accurate. |

---

## 6. Clean-Room & Non-Modification Attestation

- No copyrighted commercial translations or lexicons were consulted or echoed.
- **Files NOT modified:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..09.json`, `glossary_pentateuch.json`.
- **Files created/modified:** `open-bible/translations/ot/DEU/ch_10.json`, `open-bible/translations/ot/DEU/ch_11.json`, and this report (`open-bible/exports/audit/BACKTRANS_DEU_10_11.md`).
- **Wave D1 Status:** **`DEU 1–11` (11/11 chapters, 348 verses) — Pass 3 complete.**
