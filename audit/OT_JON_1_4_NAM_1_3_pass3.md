# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Jonah (`JON` 1–4) & Nahum (`NAM` 1–3)

**Auditor / Certifier:** Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)  
**Date:** 2026-12-30  
**Scope:** `JON` ch 1–4 (`48` vv, `4` ch) + `NAM` ch 1–3 (`47` vv, `3` ch) = **`7` chapters / `95` verses**  
**Base Text:** Masoretic Text (WLC / OSHB morphhb) · Secondary Witness: Swete Septuagint (`LXX-B`, 1930 CSV)  
**Status:** **CERTIFIED — `PERFECT (0 errors, 0 warnings)` across both books; `export_bible.audit_ot_chapter` = `([], [])` on all `7/7` chapters**

---

## 1. Stage 1 — Blind Back-Translation Summary (English-Only Pass)

All `95` verses (`analytical`, `literary`, `dynamic`) and all `19` pericope titles were read strictly blind prior to opening Hebrew/LXX source JSONs, briefs, or glossary.

- **Key Stage 1 Flags Raised for Stage 2 Verification:**
  1. `JON 1:3` (`OLV`): feminine pronoun *“her fare”* vs. `OAV` *“its”* / `ODV` *“his”*; *“out from Yahweh’s presence.”*
  2. `JON 1:6` (`ODV`): *“your god … your god”* drops the capitalization/article shift preserved in `OAV` (*“your God … the God”*) and `OLV` (*“your god … that God”*).
  3. `JON 1:9` (`ODV`): *“I worship”* softens the `yrʾ` *fear/revere* thread across `1:5, 9, 10, 16`.
  4. `JON 2:10` (`ODV`): *“with songs of thanksgiving”* pluralizes/over-specifies *“voice of thanksgiving”* (`OAV`).
  5. `JON 3:7` (`ODV`): zeugma *“eat or drink even a drop of water.”*
  6. `JON 3:8` (all 3 tiers): singular *“each … his evil way”* shifts to plural *“their hands.”*
  7. `JON 4:2` (`OAV`): *“concerning the disaster”* breaks `OAV` consistency with `3:10` (*“evil [calamity]”*).
  8. `JON 4:10` (`ODV`): present tense *“You feel deep concern”* vs. past tense in `OAV` (*“had-pity”*) and `OLV` (*“took pity”*).
  9. `NAM 1:8` (all 3 tiers): sudden feminine *“her place”* prior to naming Nineveh in `1:9–11`.
  10. `NAM 1:10` (`OLV`): concessive *“Though”* vs. `OAV` *“For even-as.”*
  11. `NAM 2:14` (`OAV` vs. `OLV`/`ODV`): *“her chariotry … your young-lions”* vs. *“your chariots … your young lions.”*
  12. `NAM 3:9` (all 3 tiers): sudden pronoun shift *“her might”* → *“your help/aid/allies.”*
  13. `NAM 3:15` (`ODV`): *“like a locust swarm”* blurs the repeated term in line 3 (*“young locusts”*).
  14. `NAM 3:17` (`OAV`): singular *“it flees-away, and its place”* shifting to plural *“where [are] they?”*

---

## 2. Stage 2 — Source Verification & Itemized Surgical Edits Applied (`7` Fixes)

| Ref | Tier | Before | After | Source / Rationale |
|---|---|---|---|---|
| `JON 1:6` | `ODV` | `Maybe your god will take notice of us` | `Maybe that God will take notice of us` | Restores MT definite-article shift `אֱלֹהֶיךָ` → `הָאֱלֹהִים` (`the God`), matching `OAV`/`OLV`. |
| `JON 1:9` | `ODV` | `and I worship Yahweh, the God of heaven` | `and I revere Yahweh, the God of heaven` | Preserves the `יָרֵא` / `ירא` *fear/revere* Leitwort linking `1:5, 9, 10, 16`. |
| `JON 2:10` [EV `2:9`] | `ODV` | `with songs of thanksgiving;` | `with a voice of thanksgiving;` | Removes over-specified plural *“songs”* for singular MT `בְּקוֹל תּוֹדָה` (`bĕqôl tôdâ`). |
| `JON 3:7` | `ODV` | `Do not let them eat or drink even a drop of water.` | `Do not let them graze or drink even a drop of water.` | Fixes English zeugma (*“eat … a drop of water”*) and honors MT `אַל־יִרְעוּ`. |
| `JON 4:2` | `OAV` | `and relenting concerning the disaster.` | `and relenting concerning the evil [calamity].` | Restores `OAV` lexical consistency for `הָרָעָה` (`H7451`) matching `1:7, 8; 3:10` (`4:1, 6` Leitwort). |
| `JON 4:10` | `ODV` | `“You feel deep concern over this plant,` | `“You felt deep concern over this plant,` | Fixes present-tense slip for MT Qal Qatal 2ms `חַסְתָּ` (*“you had pity”*), aligning with v. 9 and `OAV`/`OLV`. |
| `NAM 3:15` | `ODV` | `devouring you like a locust swarm.` | `devouring you like young locusts.` | Preserves MT lexical echo `כַּיָּלֶק … כַּיֶּלֶק` (`H3218`) across lines 2–3, distinct from `אַרְבֶּה` (*“swarming locusts”*) in line 4. |

### Verified False Positives / Faithful MT Features Retained Untouched
- **`JON 1:3` (`OLV`):** Feminine *“her fare”* faithfully mirrors MT `שְׂכָרָהּ` (3fs suffix, documented in note).
- **`JON 3:8`:** Singular *“each man from his evil way”* → plural *“in their hands”* faithfully mirrors MT `אִישׁ מִדַּרְכּוֹ … בְּכַפֵּיהֶם`.
- **`NAM 1:8`:** Feminine `מְקוֹמָהּ` (*“her place”*) accurately anticipates Nineveh; `ODV` clearly glosses *“Nineveh’s site.”*
- **`NAM 1:10` (`OLV`):** Concessive *“Though”* for `כִּי` accurately renders the poetic contrast while `OAV` retains literal *“For even-as.”*
- **`NAM 2:14` [EV `2:13`]:** `OAV` *“her chariotry”* accurately mirrors MT 3fs suffix `רִכְבָּהּ` amid 2fs verbs (explained in note; `OLV`/`ODV` harmonize smoothly to *“your”*).
- **`NAM 3:9`:** Shift from 3fs `עָצְמָה` (*“her might”*) to 2fs `בְּעֶזְרָתֵךְ` (*“in your help”*) faithfully reflects MT’s abrupt apostrophe to fallen Thebes (explained in note; Swete LXX smooths to `βοηθοὶ αὐτῆς`).
- **`NAM 3:17` (`OAV`):** `it`/`its` → `they` mirrors exact MT `וְנוֹדַד … מְקוֹמוֹ … אַיָּם` (3ms → 3ms → 3mp).
- **Note on OSHB morph tags:** `JON 2:10` `לָּךְ` and `JON 4:4` `לָךְ` are pausal 2ms forms mis-tagged `2fs` in automated OSHB data; both exegetical notes already identify them correctly as pausal `2ms`.

---

## 3. Swete LXX CSV Verification (`NAM 2:1 [EV 1:15]`)

Confirmed directly against `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`:
- **`Nah.1:15` (tokens `424227–424256`):** `ἰδοὺ ἐπὶ τὰ ὄρη οἱ πόδες εὐαγγελιζομένου καὶ ἀπαγγέλλοντος εἰρήνην· ἑόρταζε, Ἰούδα, τὰς ἑορτάς σου, ἀπόδος τὰς εὐχάς σου, διότι οὐ μὴ προσθήσωσιν ἔτι τοῦ διελθεῖν διὰ σοῦ εἰς παλαίωσιν.`
- **`Nah.2:1` (tokens `424257–424258`):** `Συντετέλεσται, ἐξῆρται·`
- Matches `NAM 2:1` `exegetical_note` accurately, confirming the split-verse witness alignment (`MT 2:1 = Swete Nah.1:15 + Nah.2:1`).

---

## 4. Hard-Lock & Hygiene Certification

| Lock / Metric | `JON` (`ch 1–4`) | `NAM` (`ch 1–3`) | Result |
|---|---:|---:|---|
| Chapters / Verses | `4` / `48` | `3` / `47` | PASS |
| `H3068` (`YHWH` OAV / `Yahweh` OLV & ODV) | `26` / `26` / `26` / `26` | `13` / `13` / `13` / `13` | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| Prose / Poetry map | `40` prose / `8` poetry (`2:3–10`) | `1` prose (`1:1`) / `46` poetry (`1:2–3:19`) | PASS |
| `JON 2:3` `Sheol` across all 3 tiers | `1/1` (`OAV`/`OLV`/`ODV`) | `0/0` | PASS |
| Forbidden *whale* / *gourd* (`JON` main tiers) | `0` | n/a | PASS |
| Masoretic *Ketiv/Qere* (followed *Qere*, noted *Ketiv*) | `0/0` | `4/4` (`1:3, 2:1, 2:6, 3:3`) | PASS |
| `[EV ...]` versification tags | `11/11` (`ch 2`: `[EV 1:17]`–`[EV 2:10]`) | `14/14` (`ch 2`: `[EV 1:15]`–`[EV 2:13]`) | PASS |
| Straight ASCII quotes (`"` / `'`) | `0` | `0` | PASS |
| Balanced curly quotes (chapter-level `“ ”` & `‘ ’`) | `100%` | `100%` | PASS |
| `behold` / `shall` / contractions / `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| Doubled words / stray `*` or `_` / meta-language | `0` | `0` | PASS |
| Poetic `\n` parity (`OAV`/`OLV`/`ODV`) | `100%` | `100%` | PASS |
| `word_ratio` within `[0.85, 4.2]` | `48/48` vv | `47/47` vv | PASS |
| `auditor_model` stamped (exact string) | `4/4` | `3/3` | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` × 4 | `([], [])` × 3 | PASS |
| `verify_minor_prophets.py` | **`PERFECT (0 errors, 0 warnings)`** | **`PERFECT (0 errors, 0 warnings)`** | **PASS** |
