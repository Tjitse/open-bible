# Pass 2A Fidelity Audit — Job (`JOB`) Chapters 19–21

- **Scope:** `JOB 19–21` (`92` verses, `661` WLC/OSHB tokens; `3` prose + `89` poetic)
- **Files Audited & Edited:** `translations/ot/JOB/ch_19.json`, `ch_20.json`, `ch_21.json` (read-only: `data/ot/JOB/ch_19..21.json`, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`, `sources/morphhb/wlc/Job.xml`, `sources/HebrewLexicon/BrownDriverBriggs.xml`, `HebrewStrong.xml`)
- **Governance:** `CHARTER.md` v2.0 | **`auditor_model`:** left `""` for Pass 3
- **Result:** **PASS** after **5 surgical edits** (`0` remaining fidelity, Greek-quote, cross-reference, or hygiene defects)

---

## 1. Hard Locks & Automated Verification Summary

| Check | Requirement | Verified Result |
|---|---|---|
| `export_bible.audit_ot_chapter` (`ch 19–21`) | `([], [])` each | **`([], [])` × 3** |
| `verify_wisdom.verify_range("JOB", 19..21)` | `0` non-auditor issues / warnings | **`0` warnings, `0` info**; only expected `missing auditor_model` (×3) |
| Prose verses (`19:1, 20:1, 21:1`) | `3` vv, `0` `\n`, ratio `>= 0.85` | **PASS** (`3` vv, `0` `\n`; min ratio `1.00` at `19:1` dynamic `3/3`) |
| Poetic verses (`19:2–29, 20:2–29, 21:2–34`) | `89` vv, exact 3-tier `\n` parity (`>= 2L`) | **PASS** (`89/89` exact parity; max ratio `3.67` at `20:28` analytical) |
| `19:14` (4-token poetic verse) | Ratio `<= 4.20` (`<= 16` words) | **PASS** (`analytical`: `13/4 = 3.25`, `literary`: `12/4 = 3.00`, `dynamic`: `12/4 = 3.00`) |
| Divine names & `H7585` | `H3068=0`, `H433=5`, `H410=5`, `H430=1`, `H7706=2`, `H7585=1` | **PASS** (`H3068=0`, `0` `LORD`; `H433=5` [`19:6,21,26; 21:9,19`]; `H410=5` [`19:22; 20:15,29; 21:14,22`]; `H430=1` [`20:29`]; `H7706=2` [`21:15,20`]; `H7585=1` [`21:13`]) |
| `21:13` `Sheol` lock | `Sheol` in all 3 tiers | **PASS** (`OAV`, `OLV`, `ODV` all render `Sheol`) |
| Masoretic *Ketiv/Qere* (`4/4`) | Qere in primary tiers; K+Q in notes | **PASS** (`19:29` `שדין`/`שַׁדּוּן`, `20:11` `עלומו`/`עֲלוּמָיו`, `21:13` `יבלו`/`יְכַלּוּ`, `21:20` `עינו`/`עֵינָיו`) |
| `19:25–27` crux | `my Redeemer lives`; `מִבְּשָׂרִי` dual reading; `LXX-B`; `11Q10` lacuna | **PASS** (`my Redeemer lives` in all 3 tiers; `from [or: without] my flesh` in `OAV`; locative & privative readings, verbatim Swete `LXX-B`, and `11Q10` lacuna documented) |
| Swete `LXX-B` Greek quotes | Verbatim match to `data/ot/JOB/ch_19..21.json` | **PASS** (`0` exact substring diffs after fixing `19:26` punctuation) |
| WLC hapax / OT frequency claims | Verified across all 39 OT books | **PASS** (`8/8` true 1× hapaxes verified: `H1970, H4879, H7863, H3022, H3589, H7946, H5845, H4221`; `H5607` clarified to `2×` OT / BDB `שֵׂפֶק` vs. `סֵפֶק`) |
| Cantillation & special WLC features | Verified against `sources/morphhb/wlc/Job.xml` | **PASS** (`19:5` dagesh in `חֶרְפָּתִּי` + `n="1"` note; `19:12` & `21:17` `x-paseq`; `20:25, 20:26, 21:33` `ole-weyored`/`etnah`/`revia`; `21:15` `נַעַבְדֶנּוּ` false `Sp1cp` properly read as `3ms`) |
| Hygiene gates | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | **PASS** (`0` defects; `21:14–15` uses standard multi-verse curly double-quote pair `“`…`”`) |

---

## 2. Itemized Surgical Edits Applied (`5` edits)

| # | Ref | Field | Issue Found | Edit Applied | Verification |
|---:|---|---|---|---|---|
| 1 | `JOB 19:26` | `exegetical_note` | Swete `LXX-B` quote used raised dot `·` instead of the period `.` in `data/ot/JOB/ch_19.json` (`…ταῦτα. παρὰ γὰρ…`) | Replaced `ταῦτα· παρὰ` with `ταῦτα. παρὰ` | Exact Greek substring check: **`0` diffs** across all 92 vv |
| 2 | `JOB 19:27` | `literary` | Dangling transitive verb without explicit object: *“and my own eyes will gaze upon, and not a stranger—”* | Changed `will gaze upon, and not a stranger—` → `will see, and not a stranger—` | Matches MT `וְעֵינַי רָאוּ וְלֹא־זָר` cleanly; natural English cadence; `0` line/ratio issues |
| 3 | `JOB 20:22` | `exegetical_note` | Imprecise hapax/Strong’s citation: *“the hapax noun שִׂפְקוֹ (‘his sufficiency, plenty,’ סֵפֶק H5607)”* — Strong’s `H5607` occurs **`2×`** in WLC (`JOB 20:22` and `36:18`), and BDB distinguishes sin-spelled `[ שֵׂפֶק ]` (*sufficiency, plenty*, `20:22` hapax) from `סֵפֶק` (`36:18`) | Updated to *“the hapax noun שִׂפְקוֹ (‘his sufficiency, plenty,’ BDB שֵׂפֶק, grouped with סֵפֶק in 36:18 under H5607)”* | Verified against WLC `data/ot/` (`H5607=2`) and `BrownDriverBriggs.xml` |
| 4 | `JOB 20:29` | `exegetical_note` | Overstated cross-reference: claimed Job echoes `20:29` *“word-for-word in 27:13”* — `27:13` (`זֶה חֵלֶק־אָדָם רָשָׁע עִם־אֵל וְנַחֲלַת עָרִיצִים מִשַּׁדַּי יִקָּחוּ`) shares only the opening clause with `20:29` (`…מֵאֱלֹהִים וְנַחֲלַת אִמְרוֹ מֵאֵל`) | Updated to *“whose opening clause Job will echo verbatim in 27:13 (זֶה חֵלֶק־אָדָם רָשָׁע).”* | Verified directly against `data/ot/JOB/ch_27.json` |
| 5 | `JOB 21:17` | `exegetical_note` | Slightly inaccurate paraphrase of `18:6` (*“the lamp in his tent is snuffed out”* conflates `18:6a` `אוֹר חָשַׁךְ בְּאָהֳלוֹ` and `18:6b` `וְנֵרוֹ עָלָיו יִדְעָךְ`) | Tightened to *“‘the light of the wicked goes out [יִדְעָךְ]... the light grows dark in his tent, and his lamp above him goes out’”* | Verified directly against `data/ot/JOB/ch_18.json` |

---

## 3. Notable Fidelity Checks Passed Without Edit

- **OSHB Gloss Traps Properly Overridden:** `H6030 עָנָה` (*answer*, not *dwell*), `H2603 חָנַן I` (*implore favor / have pity*, `19:16, 21`, distinguished from `חָנַן II` *be loathsome*, `19:17`), `H1481 גּוּר I` (*sojourn*, `19:15`, vs. `גּוּר III` *fear*, `19:29`), `H5800 עָזַב I` (*let go / abandon*, `20:13, 19`, not *repair*), `H2686 חֻצָּצוּ` (*be cut off / apportioned*, `21:21`, not *archers*), `H5492 סוּפָה` (*storm-wind*, `21:18`, not *Suphah*), `H5647 עָבַד` + `נַעַבְדֶנּוּ` (`21:15`, false `Sp1cp` morph corrected to `3ms` *him*).
- **Rare Morphology Accurately Handled:** `19:11` Hiphil `וַיַּחַר` (`HVhw3ms`), `19:15` 3fp `תַּחְשְׁבֻנִי`, `19:23` Hophal `וְיֻחָקוּ`, `20:8` Hophal `וְיֻדַּד`, `20:9` 3fs `תְּשׁוּרֶנּוּ` with `מְקוֹמוֹ`, `20:27` Hithpolel ptc `מִתְקוֹמָמָה`, `21:2` inf. abs. `שִׁמְעוּ שָׁמוֹעַ`, `21:3` sudden 2ms `תַלְעִיג`, `21:13` Aramaizing `יֵחָתּוּ` (*go down*).
- **Key Cross-References Spot-Checked:** `JOB 3:10, 20; 4:13; 5:26; 7:8, 10, 11; 8:3; 9:34; 13:17, 24; 14:7, 20, 21; 15:8, 11, 21; 16:9, 18–19; 17:14; 18:2, 5–6, 19, 21; 22:18; 28:7; 29:4, 6, 9; 30:31; 33:25; 36:11; 40:4; PSA 75:9; 89:46; 102:6` — all confirmed accurate.
- **No Unresolved Issues:** Ready for Pass 3 final review and `auditor_model` stamp.
