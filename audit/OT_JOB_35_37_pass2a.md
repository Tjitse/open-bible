# Pass 2A Fidelity Audit Report — Job (`JOB`) Chapters 35–37

**Date:** 2026-12-30  
**Scope:** `JOB 35–37` (`3` chapters, `73` verses, `544` WLC/OSHB tokens; `2` prose intros + `71` poetic verses)  
**Sources Checked:**
- **MT / WLC / OSHB XML:** `sources\morphhb\wlc\Job.xml` + full 40-file OT concordance (`sources/morphhb/wlc/*.xml`)
- **Lexicon:** `sources\HebrewLexicon\BrownDriverBriggs.xml` (BDB 1906)
- **Swete LXX (1930, `LXX-B`):** `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`
- **Project Governance:** `CHARTER.md` v2.0, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`
- **Audited Files:** `translations/ot/JOB/ch_35.json`, `ch_36.json`, `ch_37.json` (`auditor_model` left **`""`** per Pass 2A protocol)

---

## 1. Executive Summary

`JOB 35–37` exhibits strong Hebrew fidelity, tight poetic cadence, clean three-tier differentiation, and accurate handling of OSHB morphological traps (`35:3, 4; 36:4` false `Sp2fs`, `35:14` `Sp1cp`, `36:11` `Acmdc`, `36:19` `b/1222`). Programmatic and word-by-word auditing identified **15 surgical defects** across all three chapters — **all 15 corrected directly in JSON**, including:

- **1 factual OT/Job frequency error** (`36:5` `כַּבִּיר` `H3524`: `8/10` → **`7/10`** in Job, adding omitted `31:25` and `Isa 16:14; 17:12; 28:2`).
- **2 inverted BDB Roman-numeral homonyms** (`36:33` `רֵעַ I`/`II`, `37:1` `נָתַר I`/`II`).
- **4 non-BDB homonym/morph labels** (`36:2` `כָּתַר`, `36:8` `חֶבֶל`/`חֵבֶל`, `36:18` `סָפַק`/`שֶׂפֶק`/`שֵׂפֶק`, `36:22` `יָרָה`/`מוֹרֶה H3384b`).
- **4 translation fidelity fixes** (`35:3` `ODV` `2ms` suffix `to me` → `to you`; `35:16` `OAV` restored apodosis `וְ`; `36:16` `OAV` Qatal `has allured`; `37:6` `ODV` removed ungrounded `gentle`).
- **4 Swete LXX Greek quote punctuation micro-fixes** (`35:13`, `36:12`, `37:12`, `37:20`) plus clearer sg./pl. `Ketiv`/`Qere` glosses on `37:12`.

Post-edit checks: **`export_bible.audit_ot_chapter` → `([], [])` on all 3 chapters**; **`verify_wisdom.verify_range` → `0` warnings and `0` non-auditor issues** (only the 3 expected `missing auditor_model` notices); **Swete Greek quotes → `65/65` exact verbatim matches** against `01-Swete_word_with_punctuations.csv`.

---

## 2. Structural, Divine-Name, K/Q, Swete & DSS Verification Matrix

| Gate | Expected (`brief_JOB.md` / `Job.xml`) | Verified Result | Status |
|---|---|---|---:|
| Chapters / Verses / Prose vs. Poetry | `3` ch / `73` vv / `2` prose (`35:1, 36:1`) / `71` poetic (`0` monocola) | `3` ch / `73` vv / `2` prose (`35:1, 36:1`) / `71` poetic; `37:1` poetic; exact `\n` parity across all 3 tiers | **PASS** |
| `H3068` / `H3069` / `H3050` | `0` / `0` / `0` | `0` / `0` / `0`; zero `LORD` in all tiers & notes | **PASS** |
| `H430` / `H433` / `H410` / `H7706` | `ch 35`: `0/1/2/1` • `ch 36`: `0/1/3/0` • `ch 37`: `0/2/3/1` | Verified exact against `Job.xml` and `ch_35–37` overview notes | **PASS** |
| Elihu (`H453`) orthography | `35:1` defective `אֱלִיהוּ` (like `32:4`); `36:1` full `אֱלִיהוּא` | Verified across all 7 `H453` tokens in `Job.xml` (`32:2, 5, 6; 34:1; 36:1` with `א`; `32:4; 35:1` without `א`) | **PASS** |
| Ketiv / Qere (`Job.xml`) | `1` pair total: **`37:12`** K `בתחבולתו` / Q `בְּתַחְבּוּלֹתָיו` | Primary tiers follow Qere; `exegetical_note` cites exact K/Q; glosses clarified to show sg. vs. pl. | **PASS** |
| Section breaks & *paseq* | `x-samekh` after `34:37`; `x-pe` after `35:16` & `37:24`; `paseq` at `35:13; 36:16, 28; 37:4, 6, 12 [2×], 14, 21` | All cited section breaks and *paseq* positions verified exact against `Job.xml` | **PASS** |
| Swete `LXX-B` CSV parity | `72/73` populated; **`35:3` sole genuine empty slot (`355227`)**; `36:28 [1]–[2]` | `0` JSON-vs-Swete-CSV diffs; `35:3` slot `355227` (`''`) accurately documented; `36:28 [1]–[2]` notes-only verbatim; **`65/65` Greek quotes verbatim** post-edit | **PASS** |
| Qumran DSS bounds (`brief_JOB.md` §6) | `4Q99`: `35:11, 16; 36:7–11, 13–27, 32–33; 37:1–5, 14–15`; `11Q10`: `17:14–42:11` | Every DSS mention falls strictly inside verified DJD bounds (`0` out-of-bounds citations) | **PASS** |
| Hapax & rarity counts (`sources/morphhb/wlc/*.xml`) | `9` hapaxes (`35:15` `H6580`, `36:19` `H3981`, `37:9` `H4215`, `37:11` `H7377`/`H2959`, `37:16` `H4657`/`H4652`, `37:18` `H7209`, `37:21` `H925`) + `36:2` `H2191` (`5×`: `Isa 28:10, 13; Job 36:2`) + `36:27` `H108` (`2×`: `Gen 2:6; Job 36:27`) | All `9` hapaxes verified `OT=1`; `H2191` and `H108` verified exact; **`36:5` `H3524` fixed (`8/10` → `7/10`)** | **PASS (after fix)** |
| Hard locks & hygiene | Zero ASCII quotes, balanced curly quotes (`35:10–11` multi-verse quote), zero `[...]`/contractions/`shall`/`behold` in `OLV`/`ODV`, zero `*`/`_`, zero meta-language, `word_ratio ∈ [0.85, 4.20]` | All assertions PASSED across all 3 chapters; `auditor_model` left `""` | **PASS** |

---

## 3. Itemized Surgical Edits Applied

### Chapter 35 (`ch_35.json` — `3` edits)
| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `35:3` | `dynamic` | `“What benefit is it to me?` | `“What benefit is it to you?` | Restores `2ms` pronominal suffix fidelity for `לָךְ` (matching `OAV`/`OLV`; avoids silent `2ms` → `1cs` shift). |
| `35:13` | `exegetical_note` | `αὐτὸς γὰρ ὁ παντοκράτωρ ὁρατής ἐστιν.` | `αὐτὸς γὰρ ὁ παντοκράτωρ ὁρατής ἐστιν (‘for the Almighty himself is one who sees’).` | Matches Swete CSV verbatim (no trailing period in Swete) and adds English gloss. |
| `35:16` | `analytical` | `Job [in] vapor [futility] opens-wide his mouth;` | `and Job [in] vapor [futility] opens-wide his mouth;` | Restores explicit apodosis conjunction `וְ` on `וְאִיּוֹב` in `OAV`. |

### Chapter 36 (`ch_36.json` — `8` edits)
| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `36:2` | `exegetical_note` | `(כָּתַר II H3803, Aramaic sense ‘wait for, bear with,’ distinct from homograph כָּתַר I ‘surround, crown’;` | `(כָּתַר H3803, Aramaic sense ‘wait for, bear with,’ distinct from Hebrew ‘surround, crown’;` | BDB (`k.dt.aa`) has no `I`/`II` split on `כָּתַר`. |
| `36:5` | `exegetical_note` | `appearing 8 of its 10 Hebrew Bible times in Job, aligning with 8:2, 15:10, 34:17, and 34:24` | `appearing 7 of its 10 Hebrew Bible occurrences in Job—8:2, 15:10, 31:25, 34:17, 34:24, and twice here in 36:5; outside Job only Isa 16:14; 17:12; 28:2` | **Factual error fix:** WLC confirms `H3524` is `7/10` in Job (`31:25` was also omitted). |
| `36:8` | `exegetical_note` | `חֶבֶל I H2256, ‘cord, rope,’ distinct from homograph חֶבֶל III ‘labor pain,’` | `חֶבֶל I H2256a, ‘cord, rope,’ distinct from חֵבֶל ‘pain, pang’ and homograph חֶבֶל II ‘destruction,’` | Matches BDB (`h.af.ab`, `h.af.ac`, `h.ag.ab`): `חֵבֶל` (*pain*) has no Roman numeral, and `II` is *destruction*. |
| `36:12` | `exegetical_note` | `...αὐτοὺς τὸν κύριον.` | `...αὐτοὺς τὸν κύριον (clause continuing into v. 13).` | Swete CSV ends with a comma `,` continuing into v. 13, not a period. |
| `36:16` | `analytical` | `And indeed he allures you from [the] mouth of distress` | `And indeed he has allured you from [the] mouth of distress` | Aligns `OAV` aspect with Hebrew Hiphil Qatal `הֲסִיתְךָ` (`HVhp3ms`). |
| `36:18` | `exegetical_note` | `סָפַק I ... homograph סֵפֶק II (‘sufficiency, abundance, wealth,’ cf. 20:22 בִּמְלֹאות שִׂפְקוֹ)` | `סָפַק / שָׂפַק (...; BDB שֶׂפֶק ‘hand-clapping, mockery’) ... noun שֵׂפֶק (from שָׂפַק II ‘suffice,’ cf. 20:22 בִּמְלֹאות שִׂפְקוֹ, ‘sufficiency, abundance, wealth’)` | Aligns homonym labeling strictly with BDB (`o.cj.aa`/`o.cj.ab` vs. `u.bx.aa`/`u.bx.ab`). |
| `36:22` | `exegetical_note` | `Hiphil participle יָרָה III H3384, ‘instruct, teach,’ distinct from homograph יָרָה I ‘shoot’` | `noun מוֹרֶה H3384b, ‘teacher,’ derived from the Hiphil participle of יָרָה H3384, ‘throw, shoot; direct, teach’` | BDB (`j.di.aa`) has no `יָרָה III`/`I` split; OSHB tags `מוֹרֶה` as `HNcmsa` (`H3384b`). |
| `36:33` | `exegetical_note` | `רֵעַ II (‘shouting, thunder-roar, crash,’ H7452, distinct from homograph רֵעַ I ‘friend,’` | `רֵעַ I (‘shouting, thunder-roar, crash,’ H7452, distinct from homograph רֵעַ II ‘friend,’` | **Inverted BDB homonyms fixed** (`t.bo.ab` `mod="I"` vs. `t.dl.ab` `mod="II"`). |

### Chapter 37 (`ch_37.json` — `4` edits)
| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `37:1` | `exegetical_note` | `נָתַר II (‘start up, leap,’ H5425, distinct from homograph נָתַר I ‘loosen’;` | `נָתַר I (‘start up, leap,’ H5425a, distinct from homograph נָתַר II ‘be free, loosen’;` | **Inverted BDB homonyms fixed** (`n.gl.aa` `mod="I"` vs. `n.gm.aa` `mod="II"`). |
| `37:6` | `dynamic` | `and he tells the gentle shower and the torrential downpour to fall with his might.` | `and he tells the rain shower and the torrential downpour to fall with his might.` | Removes ungrounded adjective `gentle` for Hebrew `גֶּשֶׁם מָטָר`. |
| `37:12` | `exegetical_note` | `plural בְּתַחְבּוּלֹתָיו (‘by his guidance / wise steering,’ ...), whereas the Ketiv writes singular בתחבולתו (‘by his guidance’). ... ἐν θεεβουλαθὼθ εἰς ἔργα αὐτῶν.` | `plural בְּתַחְבּוּלֹתָיו (‘by his guidances / wise steerings,’ ...), whereas the Ketiv writes singular בתחבולתו (‘by his guidance / steering’). ... ἐν θεεβουλαθὼθ εἰς ἔργα αὐτῶν· (‘in theeboulathōth for their works’).` | Distinguishes sg. Ketiv vs. pl. Qere glosses; matches Swete CSV raised dot `·` verbatim and adds gloss. |
| `37:20` | `exegetical_note` | `μὴ βίβλος ἢ γραμματεύς μοι παρέστηκεν.` | `μὴ βίβλος ἢ γραμματεύς μοι παρέστηκεν, ἵνα ἄνθρωπον ἑστηκὼς κατασιωπήσω; (‘is a book or a scribe standing beside me, that standing I should silence a mortal?’).` | Swete CSV continues with a comma into the next clause; quoted in full verbatim with gloss. |

---

## 4. Notable Verified Readings Retained (No Change Required)

- **`35:3, 4; 36:4`:** All three OSHB `Sp2fs` tags (`לָךְ`, `עִמָּךְ`, `עִמָּךְ`) verified as pausal `2ms` addressing Job; properly rendered and noted.
- **`35:14`:** OSHB `Sp1cp` tag on `תְשׁוּרֶנּוּ` accurately treated as energic `3ms` (`him`).
- **`36:11`:** OSHB `Acmdc` tag on `וּשְׁנֵיהֶם` accurately treated as masculine-plural construct of `שָׁנָה` (`H8141`, *years*).
- **`36:19`:** OSHB tags `בְצָר` as `b/1222` (*gold ore*); note clearly explains both `צַר` (*distress*, `H6862`) and `בֶּצֶר` (*gold ore*, `H1222`).
- **`36:24`:** `שֹׁרְרוּ` (`HVop3cp`, `H7891` `שִׁיר` Poʿlel) accurately distinguished from Swete LXX-B `ὧν ἦρξαν ἄνδρες` (*rule*).
- **`36:33`:** Note accurately distinguishes MT vocalization `מִקְנֶה אַף עַל־עוֹלֶה` from revocalization `מְקַנֵּא אַף עַל־עַוְלָה`.
- **`37:6, 19, 20; 35:14; 36:12`:** Leningrad Codex / BHS accent and form notes match `Job.xml` verbatim.
- **MT cross-references:** All spot-checked shifted Psalm/Deut cross-references (`Ps 42:9; 77:7; 18:20; 18:12; 48:3; Deut 23:18`) follow MT versification accurately.

---

## 5. Final Verification Output

```text
export_bible ch 35: ([], [])
export_bible ch 36: ([], [])
export_bible ch 37: ([], [])
verify_wisdom: {'book': 'JOB', 'chapters': 3, 'verses': 73,
  'issues': ['JOB 35: missing auditor_model', 'JOB 36: missing auditor_model', 'JOB 37: missing auditor_model'],
  'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0,
  'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 71,
  'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 0}
Swete Greek quotes: 65/65 EXACT verbatim matches!
```

*Ready for Pass 2B / Pass 3 (`auditor_model` intentionally left `""`).*
