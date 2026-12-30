# Pass 3 Audit Report — Proverbs (`PRO`) Chapters 10–13

> **Scope:** Two-Stage Blind Back-Translation Audit & Final Certification Stamp (Pass 3) of `translations/ot/PRO/ch_10.json`–`ch_13.json` (`116` verses, `842` WLC/OSHB tokens).
> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`, `sources/morphhb/wlc/Prov.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, and prior Pass 2A (`OT_PRO_10_13_pass2a.md`) and Pass 2B (`OT_PRO_10_13_pass2b.md`) reports.
> **Certification Stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` applied to all 4 chapters (`ch_10.json`–`ch_13.json`) **only after** all checks passed `0` issues / `0` warnings / `0` info.

---

## 1. Stage 1 — Strict Blind English-Only Read Summary

Before opening ANY Hebrew/Greek file, `Prov.xml`, Swete CSV, `brief_PRO.md`, `glossary_wisdom.json`, or Pass 2A/2B report, ALL `116` verses (`PRO 10:1–13:25`, `32 + 31 + 28 + 25 = 116`) were read strictly English-only across `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`).

Flagged blind-read snags included:
- **Awkward / ambiguous syntax:** `10:24` (`OAV` `“one [God]”`), `12:14` (`OAV` `“one [God]”`), `13:21` (`OAV` SOV/OVS ambiguity: `“but [the] righteous good will repay”`).
- **Semantic / lexical drift or predication flips:** `11:13` (`OLV` `“steady spirit”` for `נֶאֱמַן־רוּחַ`), `11:16` (`OLV` ungrounded `“mere wealth”` + weakened verb echo), `11:24` (`OLV` `“clutches what is owed”` inverting `מִיֹּשֶׁר`), `11:27` (`OLV` `“calls it back on himself”` shifting `תְּבוֹאֶנּוּ`), `11:30` (`OLV` & `ODV` flipping subject/predicate of `וְלֹקֵחַ נְפָשׂוֹת חָכָם`), `13:24` (`ODV` softening `שׂוֹנֵא` to `“does not love”`).
- **Doublets / idiom / register slips:** `10:30` (`OLV` doublet `“totter or fall”`), `11:18` (`OLV` doublet `“Hollow, lying”`), `11:21` (`OLV` stiff `“go clear”`), `12:9` (`OLV` colloquial `“in tow”`), `13:13` (`OLV` cryptic `“forfeits all to it”`).
- **Checked & retained as justified by MT / apparatus:** `11:7` (`אוֹנִים` `H202`/`H205` dual derivation documented in note), `11:14` (`OAV` collective singular `counselor[s]`), `12:13` (dual parse of `מוֹקֵשׁ רָע` documented in note), `12:28` (`OAV` literal exposure of `וְדֶרֶךְ נְתִיבָה אַל־מָוֶת`), `13:25` (`OLV` `“stays wanting”` for `תֶּחְסָר`), `10:1` L1 (`The proverbs of Solomon:` locked heading).

---

## 2. Stage 2 — Itemized Surgical Edits Applied (`15` Field Edits / `14` Verses)

No sound verses were churned, zero commercial echoes (ESV/NIV/KJV/NASB) were introduced, and zero `exegetical_note` entries were altered.

| # | Ref | Tier | Before | After | Source-Verified Rationale |
|---:|---|---|---|---|---|
| 1 | `10:24` | `OAV` | `but [the] desire of righteous-ones one [God] will grant.` | `but [the] desire of righteous-ones he [God] will grant.` | Resolves jarring `“one [God]”` while preserving `3ms` `יִתֵּן` (`H5414`) + referent. |
| 2 | `10:30` | `OLV` | `The righteous will never totter or fall,` | `The righteous will never totter,` | Removes doublet for single MT verb `יִמּוֹט` (`H4131`); echoes `12:3` `OLV` `“will not totter.”` |
| 3 | `11:13` | `OLV` | `but a steady spirit guards a matter well.` | `but a trustworthy spirit guards a matter well.` | Restores exact `H539` (`נֶאֱמַן־רוּחַ`) reliability/trustworthiness sense. |
| 4 | `11:16` | `OLV` | `A woman of grace takes hold of honor,` / `while ruthless men lay hold of mere wealth.` | `A woman of grace holds fast to honor,` / `while ruthless men hold fast to wealth.` | Removes ungrounded `“mere”` and mirrors exact MT repetition `תִּתְמֹךְ`/`יִתְמְכוּ` (`H8551`). |
| 5 | `11:18` | `OLV` | `Hollow, lying wages come to the wicked,` | `Lying wages come to the wicked,` | Removes doublet for single construct `פְעֻלַּת־שָׁקֶר` (`H8267`). |
| 6 | `11:21` | `OLV` | `Strike hands on it: the wicked will not go clear,` | `Strike hands on it: the wicked will not be cleared,` | Replaces stiff/ambiguous `“go clear”` with forensic idiom matching Niphal `יִנָּקֶה` (`H5352`). |
| 7 | `11:24` | `OLV` | `another clutches what is owed and slips into want.` | `another withholds beyond fairness and slips into want.` | **Critical semantic fix:** `מִיֹּשֶׁר` (`H3476`) means *“more than is right/fair,”* NOT *“what is owed.”* |
| 8 | `11:27` | `OLV` | `but whoever hunts for harm calls it back on himself.` | `but whoever hunts for harm finds it coming upon him.` | Restores `תְבוֹאֶנּוּ` (`H935` — harm arrives upon him unbidden rather than summoned). |
| 9 | `11:30` | `OLV` | `and a wise person wins human lives.` | `and whoever wins human lives is wise.` | **Predication fix:** MT `וְלֹקֵחַ נְפָשׂוֹת חָכָם` makes *winning lives* the subject and *wise* the predicate. |
| 10 | `11:30` | `ODV` | `and wise living wins others over to life.` | `and someone who wins people over to life is wise.` | Same MT predication fix; avoids KJV `“wins souls”` echo and keeps zero 5-gram `OLV`/`ODV` clash. |
| 11 | `12:9` | `OLV` | `Better humble status with a servant in tow,` | `Better humble status with a servant at hand,` | Replaces colloquial `“in tow”` with dignified literary register. |
| 12 | `12:14` | `OAV` | `and [the] recompense of a human’s hands one [God] repays to him.` | `and [the] recompense of a human’s hands he [God] repays to him.` | Resolves jarring `“one [God]”` while preserving Qere Hiphil `יָשִׁיב` (`H7725`). |
| 13 | `13:13` | `OLV` | `He who scorns the word forfeits all to it,` | `He who scorns the word pays its forfeit,` | Resolves cryptic `“to it”` and overstatement `“forfeits all,”` holding `חָבַל I/II` in crisp parallel with `“repaid.”` |
| 14 | `13:21` | `OAV` | `but [the] righteous good will repay.` | `but [the] righteous—good will repay [them].` | Disambiguates fronted accusative `וְאֶת־צַדִּיקִים` in blind English reading while keeping MT word order. |
| 15 | `13:24` | `ODV` | `A parent who holds back the rod does not love his son,` / `but one who truly loves him disciplines him early and carefully.` | `A parent who holds back the rod acts as if he hates his son,` / `but one who loves him disciplines him early and carefully.` | Restores `שׂוֹנֵא` (`H8130` *“hates”*) matching `exegetical_note` and trims unnecessary `“truly.”` |

**Counts by chapter:** `PRO 10`: `2` (`1 OAV, 1 OLV`) · `PRO 11`: `8` (`7 OLV, 1 ODV`) · `PRO 12`: `2` (`1 OAV, 1 OLV`) · `PRO 13`: `3` (`1 OAV, 1 OLV, 1 ODV`). Total = **`15` field edits across `14` verses**.

---

## 3. Verification of Prior Locks, Witnesses & Typography

- **All `15` Pass 2A fixes intact (`100%`):** `10:2` (`οὐκ ὠφελήσουσιν θησαυροὶ ἀνόμους`), `10:4` (`רְמִיָּה I`/`II`), `10:8` & `10:10` (`ODV` `a reckless-talking fool`), `10:26` (*paseq* after `כַּחֹמֶץ`, confirmed in `Prov.xml`), `11:8` (`Dan 6:25 [Eng. 6:24]`), `11:9` (`ODV` `through knowledge`), `11:15` (`רָעַע I H7489a`), `11:25` (`יָרָה H3384`/`רָוָה H7301`), `12:9` (`מִמְּתַכַּבֵּד`), `12:19` (`רָגַע I H7280`), `12:26` (`ἁμαρτάνοντας δὲ καταδιώξεται κακά`), `13:13` (`חָבַל II`), `13:17` (`ODV` `A wicked messenger`), `13:20` (`רָעַע I H7489a`).
- **`13:20` (`ODV`) *Qere* alignment intact:** `“Spending time with the wise makes you wise, / while keeping company with fools brings harm.”` (declarative aphorism following Qere participles `הוֹלֵךְ`/`יֶחְכָּם`, not Ketiv imperatives).
- **Direct `Prov.xml` & Swete CSV confirmation:** Checked `10:26` (`x-paseq` after `כַּ/חֹ֤מֶץ`), `11:3`/`12:14`/`13:20` K/Q tags, `Pro.10:2` (`οὐκ ὠφελήσουσιν θησαυροὶ ἀνόμους, δικαιοσύνη δὲ ῥύσεται ἐκ θανάτου.`), `Pro.11:4` (`''`), `Pro.12:26` (includes middle clause `ἁμαρτάνοντας δὲ καταδιώξεται κακά`), `Pro.13:6` (`''`), and `Pro.13:20`.
- **Qumran DSS bounds (`4QProvᵇ` / `4Q103`):** All mentions strictly confined to extant `13:6–9` (plus `13:1` chapter intro noting `13:6–9`); `0` out-of-bounds citations in chs. 10–12.
- **Divine names & K/Q:** **`8 / 8 / 8`** `YHWH` (`OAV`) / `Yahweh` (`OLV`, `ODV`), **`0`** all-caps `LORD`; **`3v / 4p`** K/Q (`11:3`, `12:14`, `13:20` double) all follow Qere and explain Ketiv & Qere.
- **Poetry, line parity & word ratio:** **`116 / 116`** `is_poetry: true`, exact `\n` line-break parity across all 3 tiers (`0` monocola), `0` word-ratio violations (`0.85 <= ratio <= 4.20`).
- **Typography & hygiene:** **`0`** ASCII straight quotes (`'`/`"`), **`0`** unbalanced curly quotes (stack-verified across all 4 fields of all `116` verses), **`0`** banned archaicisms/contractions/`[...]` in `OLV`/`ODV`, **`0`** doubled words, **`0`** stray `*`/`_`/`->`, **`0`** `hell`/`grave`/`leprosy`, **`100%`** NFC Greek normalization, **`0`** bare OXIA or stray Greek punctuation dots. Cross-tier identical lines: only locked heading `10:1` L1 (`The proverbs of Solomon:` in `OLV` == `ODV`).

---

## 4. Final Post-Stamp Pipeline Verification Output

### `export_bible.audit_ot_chapter("PRO", ch, src, tr)`
- `ch 10`: `stamp_ok=True`, `audit=([], [])`
- `ch 11`: `stamp_ok=True`, `audit=([], [])`
- `ch 12`: `stamp_ok=True`, `audit=([], [])`
- `ch 13`: `stamp_ok=True`, `audit=([], [])`

### `verify_wisdom.verify_range("PRO", range(10, 14))`
```json
{
  "book": "PRO",
  "chapters": 4,
  "verses": 116,
  "issues": [],
  "warnings": [],
  "info": [],
  "h3068": 8,
  "h3069": 0,
  "h3050": 0,
  "oav_yhwh": 8,
  "olv_yahweh": 8,
  "odv_yahweh": 8,
  "poetry": 116,
  "sheol_ok": 0,
  "kq_ok": 3,
  "kq_total": 3,
  "kq_pairs": 4,
  "auditor_ok": 4
}
```
