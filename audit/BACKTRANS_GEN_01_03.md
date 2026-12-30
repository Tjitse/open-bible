# Pass 3: Two-Stage Blind Back-Translation Audit — Genesis 1–3 (`GEN 1–3`)

**Date:** 2026-12-28  
**Scope:** `GEN 1–3` (80 verses: ch. 1 = 31, ch. 2 = 25, ch. 3 = 24)  
**Target files:** `json/ot/GEN\ch_{01..03}.json`  
**Source & governance authorities:** WLC / OSHB (`data/ot/GEN/ch_{01..03}.json`), `CHARTER.md` v2.0 (§5), `data/ot/glossary_pentateuch.json`  
**Protocol:** Strict Two-Stage Blind Back-Translation Audit (Stage 1 read **only** `verse`, `literary` [`OLV`], and `dynamic` [`ODV`] with zero access to Hebrew, `OAV`, or `exegetical_note`; Stage 2 verified every Stage 1 flag against WLC Hebrew, OSHB morphology, `OAV`, `exegetical_note`, and glossary locks).

---

## Executive Summary

- **Stage 1 blind flags logged:** 37 checkpoints across `GEN 1–3`
- **Stage 2 surgical fixes applied:** **18 field-level JSON edits** (24 sub-clause refinements across **16 distinct verses**: ch. 1 = 6 field edits across 5 verses; ch. 2 = 4 field edits across 4 verses; ch. 3 = 8 field edits across 7 verses)
- **Stage 1 flags cleared / retained as WLC-faithful or glossary-locked:** 21 checkpoints (preventing unnecessary churn and preserving Pass 2A/2B clean-room originality)
- **Post-edit verification (`audit_ot_chapter`):** **0 errors, 0 warnings** across all three chapters
- **Hard locks:** 100% preserved (`H3068` = 20× [ch. 1: 0, ch. 2: 11, ch. 3: 9], zero `LORD`, bare `God` in `3:1b, 3, 5`, `is_poetry: true` with `\n` strictly on `1:27, 2:23, 3:14–19`, zero `[...]` in `OLV`/`ODV`, zero straight ASCII quotes, 100% balanced curly quotes, zero stray markdown italics in `exegetical_note`).

---

## Applied Surgical Fixes (Stage 1 Flag → Stage 2 WLC Verdict → Before / After)

### Genesis 1 (`ch_01.json` — 6 field edits, 5 verses)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 WLC & Glossary Verdict | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1:11` | `OLV` | Plural possessive `their` paired with singular `kind`; clashes with `1:12` `according to their kinds` (×2). | **FIX.** WLC `לְמִינוֹ` (`H4327`, 3ms collective). Aligning plural English `their kinds` matches `OLV 1:12` (×2), `1:21`, `1:24`, `1:25`. | `bearing fruit according to their kind, with their seed inside.` | `bearing fruit according to their kinds, with their seed inside.` |
| `1:11` | `ODV` | Ungrounded adjective `lush`; `seed-producing` drifts from `1:12`/`1:29` `seed-bearing`. | **FIX.** WLC `דֶּשֶׁא` (`H1877`) = fresh greenery/sprouting vegetation (not tropical “lush”); `עֵשֶׂב מַזְרִיעַ זֶרַע` matches `1:12`. | `Let the earth sprout lush vegetation: seed-producing plants` | `Let the earth sprout fresh vegetation: seed-bearing plants` |
| `1:12` | `ODV` | Ungrounded adjective `lush` repeated from `1:11`. | **FIX.** WLC `דֶּשֶׁא` (`H1877`). Harmonize with `ODV 1:11` `fresh vegetation`. | `The earth produced lush vegetation:` | `The earth produced fresh vegetation:` |
| `1:14` | `OLV` | `stand for signs` is idiomatic-English ambiguous (“represent/abbreviate/tolerate”). | **FIX.** WLC `וְהָיוּ לְאֹתֹת וּלְמוֹעֲדִים`. `stand as` removes ambiguity while remaining clean-room distinct from ESV (`be for`) and NIV (`serve as`). | `let them stand for signs and appointed times,` | `let them stand as signs and appointed times,` |
| `1:18` | `OLV` | `keep light separate` adds durative nuance not present in `1:4, 6, 7, 14`. | **FIX.** WLC `וּלֲהַבְדִּיל` (`H914`, same Hiphil infinitive as `1:14`). Restores exact 5× `separate` lock for `בָּדַל`. | `and to keep light separate from darkness.` | `and to separate light from darkness.` |
| `1:22` | `OLV` | Shifts from `multiply` to `increase` inside the same verse. | **FIX.** WLC uses the exact same root `רָבָה` (`H7235`) in both clauses (`וּרְבוּ` ... `יִרֶב`). Restores root echo and matches `ODV 1:22`. | `and let birds increase upon the earth.` | `and let birds multiply upon the earth.` |

### Genesis 2 (`ch_02.json` — 4 field edits, 4 verses)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 WLC & Glossary Verdict | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2:2` | `OLV` | Tense clash: `By the seventh day God brought to completion` (simple past with `By [time]`). | **FIX.** WLC `וַיְכַל אֱלֹהִים בַּיּוֹם הַשְּׁבִיעִי` (`H3615`). `had brought to completion` fixes English grammar and matches `ODV 2:2` (`had completed`) and `exegetical_note` while preserving the MT *seventh day* lock. | `By the seventh day God brought to completion` | `By the seventh day God had brought to completion` |
| `2:10` | `ODV` | Ungrounded adjective `major` in `four major branches`. | **FIX.** WLC `לְאַרְבָּעָה רָאשִׁים` (`H7218`, “four heads”) contains no qualifier corresponding to `major`. | `and from there it split into four major branches.` | `and from there it split into four branches.` |
| `2:19` | `ODV` | Misplaced modifier (`every bird of the sky from the ground`) + internal `יָצַר` drift (`formed` vs `2:7–8` `shaped`). | **FIX.** WLC `וַיִּצֶר יְהוָה אֱלֹהִים מִן־הָאֲדָמָה כָּל־חַיַּת הַשָּׂדֶה וְאֵת כָּל־עוֹף הַשָּׁמַיִם` (`H3335`). Fronting `from the ground` clears modifier ambiguity and restores `ODV` consistency with `2:7–8` `shaped`. | `So Yahweh God formed every wild animal of the field and every bird of the sky from the ground,` | `So from the ground Yahweh God shaped every wild animal of the field and every bird of the sky,` |
| `2:24` | `ODV` | Tautological `clings closely`; `so that` shifts sequential outcome into purpose clause. | **FIX.** WLC `וְדָבַק בְּאִשְׁתּוֹ וְהָיוּ לְבָשָׂר אֶחָד` (weqatal `וְהָיוּ`). Tightens prose without echoing ESV `hold fast` and preserves MT pronoun `they` (without LXX/SP `the two`). | `and clings closely to his wife, so that they become one flesh.` | `and clings to his wife, and they become one flesh.` |

### Genesis 3 (`ch_03.json` — 8 field edits, 7 verses)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 WLC & Glossary Verdict | Before | After |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `3:1` | `ODV` | (a) Omits `of the field`; (b) `You cannot eat` weakens prohibition to inability. | **FIX.** WLC `חַיַּת הַשָּׂדֶה` (present in MT; kept in `ODV 2:19, 20, 3:14`) and `לֹא תֹאכְלוּ` (prohibition, not physical inability). | `of all the wild animals that Yahweh God had made. He said to the woman, “Did God actually say, ‘You cannot eat from any tree in the garden’?”` | `of all the wild animals of the field that Yahweh God had made. He said to the woman, “Did God actually say, ‘You must not eat from any tree in the garden’?”` |
| `3:3` | `ODV` | Omits `the fruit of` and relocates `standing in the middle of the garden` inside God’s quoted speech. | **FIX.** WLC `וּמִפְּרִי הָעֵץ אֲשֶׁר בְּתוֹךְ־הַגָּן אָמַר אֱלֹהִים`. Restores `the fruit of` and places the woman’s spatial descriptor accurately outside God’s quoted words. | `yet God said, ‘Do not eat from the tree standing in the middle of the garden—do not even touch it—or you will die.’”` | `yet about the fruit of the tree in the middle of the garden, God said, ‘Do not eat from it, and do not even touch it, or you will die.’”` |
| `3:11` | `OLV` | Hanging/clipped preposition: `From the tree I commanded you not to eat`. | **FIX.** WLC `הֲמִן־הָעֵץ אֲשֶׁר צִוִּיתִיךָ לְבִלְתִּי אֲכָל־מִמֶּנּוּ אָכָלְתָּ`. Keeps the fronted casus pendens cleanly without hanging syntax. | `From the tree I commanded you not to eat—have you eaten from it?` | `The tree I commanded you not to eat from—have you eaten from it?` |
| `3:12` | `ODV` | `put here with me` erases the repeated verb echo with `gave me`. | **FIX.** WLC `נָתַתָּה` ... `נָתְנָה` (`H5414`), explicitly spotlighted in `exegetical_note` as Adam’s pointed blame-shift (“you gave ... she gave”). | `The woman you put here with me—` | `The woman you gave to be with me—` |
| `3:14` | `OLV` | Modern/commuter-like `travel` for a serpent; awkward aux inversion `dust shall you eat`. | **FIX.** WLC `עַל־גְּחֹנְךָ תֵלֵךְ וְעָפָר תֹּאכַל`. Replaces `travel` with vivid `crawl` and smooths `dust shall you eat` → `dust you shall eat` while preserving poetic cadence. | `on your belly you shall travel,`<br>`and dust shall you eat all the days of your life.` | `on your belly you shall crawl,`<br>`and dust you shall eat all the days of your life.` |
| `3:14` | `ODV` | Oracle refrain drift: `every day of your life` vs `3:17` `all the days of your life`. | **FIX.** WLC `כָּל־יְמֵי חַיֶּיךָ` (exact match to `3:17`). Locks twin oracle refrain across `OLV` and `ODV`. | `and eat dust every day of your life.` | `and eat dust all the days of your life.` |
| `3:18` | `ODV` | Ungrounded adjective `wild` in `wild plants of the field`. | **FIX.** WLC `עֵשֶׂב הַשָּׂדֶה` (`H6212 + H7704`), which `2:5` frames as cultivated field plant (contrasting with `שִׂיחַ הַשָּׂדֶה`, `wild shrub`). Confirmed by `exegetical_note` (`3:18`). | `and you will eat the wild plants of the field.` | `and you will eat the plants of the field.` |
| `3:24` | `ODV` | Mechanical-sounding `revolving` in `flaming, revolving sword`. | **FIX.** WLC `לַהַט הַחֶרֶב הַמִּתְהַפֶּכֶת` (`H3858 + H2015`). Replaces industrial `revolving` with vivid poetic `whirling` (matching `OLV` and clean-room distinct from KJV/ESV/NIV/NLT). | `along with a flaming, revolving sword` | `along with a flaming, whirling sword` |

---

## Stage 1 Flags Audited & Retained (No Edit Needed)

| Ref | Stage 1 Observation | Stage 2 WLC / Charter Basis for Keeping |
| :--- | :--- | :--- |
| `1:4` | `ODV` `divided` vs `separated` | Permitted by `glossary_pentateuch.json` (`בָּדַל`, `ODV: separate / divide`); `OLV` locks `separated`. |
| `1:5, 8, 13, 19, 23, 31` | `a second… a fifth… the sixth` (`OLV`) vs `the second… the sixth` (`ODV`); `day one` | Exact WLC article fidelity in `OLV` (cardinal `אֶחָד`, anarthrous ordinals Days 2–5, articular `הַשִּׁשִּׁי` Day 6). `day one` locked. |
| `1:15, 17` | `OLV` `let them be for lights... giving light` / `shine light` | Mirrors WLC `וְהָיוּ לִמְאוֹרֹת... לְהָאִיר` faithfully. |
| `1:20–21` | `OLV` `swarm with living swarms`, `gliding` | Deliberate cognate accusative (`יִשְׁרְצוּ... שֶׁרֶץ`) and accurate aquatic sense of `הָרֹמֶשֶׂת` (`H7430`). |
| `1:24–25` | `ODV` double kind-marker; `various`; `small creatures` | Both `לְמִינָהּ` markers are in WLC `1:24`; `various kinds` approved in glossary (`מִין`); `small creatures` reflects `רֶמֶשׂ`. |
| `1:26–27` | `ODV 1:27` `them` vs `OLV` `him` | Inclusive agreement with `humanity` in `ODV`; `OAV` and `OLV` strictly preserve singular `אֹתוֹ` (`him`) → plural `אֹתָם` (`them`). |
| `1:29–30` | `ODV` `I hereby give` vs `I give` | Verb `נָתַתִּי` is ellipsed in `1:30`; natural English continuation. |
| `2:1` | `ODV` `everything that inhabits them, were fully completed` | Acceptable dynamic paraphrase of `צָבָא` and Pual `וַיְכֻלּוּ`. |
| `2:3` | `OLV` `he rested from all his work that God had created and made` | Mirrors MT’s explicit subject repetition `שָׁבַת ... בָּרָא אֱלֹהִים`. |
| `2:4–7` | Long periodic sentence; `earth and heavens` reversal; `mist` vs `underground spring` | Exact chiasm in `2:4b`; `אֵד` (`H108`) documented crux (`OLV` `mist` / `ODV` `underground spring` reflecting LXX `πηγή` & Akk. *edû*); `ground`/`soil` allowed in `ODV`. |
| `2:10–14` | `OLV` `headwaters`, `winds around` vs `winds through`, missing `river` in `2:11` | `headwaters` matches LXX `ἀρχάς`; `סָבַב` (`H5437`) spans both glosses; MT omits `הַנָּהָר` in `2:11` and includes it in `2:13–14`. |
| `2:16–17` | `ODV` em-dash transition; `surely die` | Punchy contemporary cadence; preserves `surely die` hard lock. |
| `2:21` | `OLV` `closed up flesh in its place` | Preserves anarthrous `בָּשָׂר` (`וַיִּסְגֹּר בָּשָׂר תַּחְתֶּנָּה`) without echoing ESV `closed up its place with flesh`. |
| `2:23` | Triple `this one` in `OLV`; `Woman`/`Man` capitalization | Mirrors Hebrew `זֹאת` ×3 and `אִשָּׁה`/`אִישׁ` paronomasia. |
| `3:4` | `OLV` `You shall surely not die;` | Direct mirror of `2:17` and rare fronted `לֹא־מוֹת תְּמֻתוּן`. |
| `3:6–8` | `desirable to give insight`; `loincloths`; `cool breeze`/`evening breeze` | Exact Hiphil `לְהַשְׂכִּיל` (`H7919`), `חֲגֹרֹת` (`H2290`), and glossary-locked `לְרוּחַ הַיּוֹם` (`רוּחַ`). |
| `3:10` | `OLV` `Your sound I heard` | Mirrors fronted `אֶת־קֹלְךָ` emphasizing Adam’s anxiety. |
| `3:15` | `OLV` `Enmity I will set`; `crush` / `strike` | Mirrors fronted `וְאֵיבָה` and preserves locked double-`שׁוּף` note & asymmetry. |
| `3:16` | `OLV` `painful toil and your pregnancy` vs `ODV` `in childbearing`; `Yet` | Preserves hendiadys (`עִצְּבוֹנֵךְ וְהֵרֹנֵךְ`) literally in `OLV`, unpacked in `ODV`; both lock `painful toil` + `desire`. |
| `3:17–24` | `Adam` vs `the man`; `she was` vs `would become`; `animal skin`; aposiopesis `—”` | Exact match to `glossary_pentateuch.json` (`אָדָם`): `Adam` where MT drops the article (`2:20b, 3:17, 3:21`) or naming context (`ODV 3:20`); `הָיְתָה` documented; `3:22` em-dash locked. |

---

## Automated Verification Output

```text
GEN 1 audit_ot_chapter result: ([], [])
GEN 2 audit_ot_chapter result: ([], [])
GEN 3 audit_ot_chapter result: ([], [])
H3068 counts: {1: 0, 2: 11, 3: 9} Total: 20
Poetry verses: ['1:27', '2:23', '3:14', '3:15', '3:16', '3:17', '3:18', '3:19']
TOTAL ERRORS=0, TOTAL WARNINGS=0
ALL HARD LOCKS VERIFIED!
```
