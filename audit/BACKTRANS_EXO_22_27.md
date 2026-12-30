# Wave E2 Pass 3 — Two-Stage Blind Back-Translation Audit (`EXO 22–27`)

- **Corpus:** Open Bible Clean-Room Old Testament — Wave E2 (`EXO 22–27`, 6 chapters, **179 verses**)
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1: `OLV`/`ODV` English-only blind read with zero Hebrew, `OAV`, or `exegetical_note` exposure; Stage 2: full unblind comparison against WLC/OSHB Hebrew, `OAV`, `exegetical_note`, `brief_16_27.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_EXO_22_27_fidelity_audit.md`, and `OT_EXO_22_27_literary_audit.md`)
- **Files Edited:** `translations/ot/EXO/ch_22.json`–`ch_27.json` (no other OT or NT files modified)
- **Surgical Edits Applied:** **9 edits total** (`0` `OAV`, **`3` `OLV`**, **`6` `ODV`**, `0` `exegetical_note`)
- **Automated Gate (`export_bible.audit_ot_chapter` + Hard-Lock Suite):** **`0 errors, 0 warnings`** across all 6 chapters
- **Final `auditor_model` Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` set on all 6 files (`ch_22.json`–`ch_27.json`)

---

## 1. Per-Chapter Edit Count & Verification Matrix

| Ch. | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | `H3068` | K/Q Notes | Gate | `auditor_model` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`EXO 22`** | 30 | 0 | 0 | **1** | 0 | **1** | **2** (`10, 19`) | `22:4, 22:26` | `0 err / 0 warn` | Set |
| **`EXO 23`** | 33 | 0 | **2** | 0 | 0 | **2** | **3** (`17, 19, 25`) | — | `0 err / 0 warn` | Set |
| **`EXO 24`** | 18 | 0 | 0 | **1** | 0 | **1** | **11** (`1, 2, 3×2, 4, 5, 7, 8, 12, 16, 17`) | — | `0 err / 0 warn` | Set |
| **`EXO 25`** | 40 | 0 | 0 | **2** | 0 | **2** | **1** (`1`) | — | `0 err / 0 warn` | Set |
| **`EXO 26`** | 37 | 0 | **1** | 0 | 0 | **1** | **0** | — | `0 err / 0 warn` | Set |
| **`EXO 27`** | 21 | 0 | 0 | **2** | 0 | **2** | **1** (`21`) | `27:11` | `0 err / 0 warn` | Set |
| **TOTAL** | **179** | **0** | **3** | **6** | **0** | **9** | **18** | **3** | **`0 err / 0 warn`** | **6/6 Set** |

---

## 2. Stage 1 Blind English-Only Audit Summary

Reading strictly `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 179 verses (zero Hebrew, `OAV`, or `exegetical_note` consulted during Stage 1) surfaced **15 English-only probes** across the Covenant Code (`22–23`), Covenant Ratification (`24`), and Tabernacle Blueprints (`25–27`):

- **Covenant Code (`22–23`):** `22:1–2` pronoun shift (`him` → `He`), `22:4` `ODV` redundant grazing clause implying owner’s own field first, `22:6` `OLV` `the man’s house`, `23:5` `OLV` awkward `leaving it with him`, `23:12` `ODV` `slave born in your household`, `23:24` `OLV` ambiguous `tear them down` following `practices`, `23:25` `he` → `I` person shift, `23:27` `OLV` unidiomatic `panic all the peoples you enter`.
- **Covenant Ratification (`24`):** `24:1` implicit 3rd-person `he` referring to Yahweh, `24:10` `OLV` `sapphire` vs. `ODV` `glowing lapis lazuli ... clear and bright`.
- **Tabernacle Blueprints (`25–27`):** `25:29` `OLV` `ladles` vs. `ODV` `incense dishes`, `25:31–34` `ODV` `blossoms` (`25:31`) vs. `petals` (`25:33–34`), `26:6` `ODV` minor pleonasm `single unified`, `26:13` `OLV` `on each side ... over both sides` vs. `ODV` `on each end ... over both sides`, `26:25` `OLV` omitted `on the west side`, `27:14–16` `ODV` `entrance` (`27:14–15`) vs. `gate` (`27:16`), `27:19` `ODV` `remaining equipment`, `27:20` `OLV` `a lamp` vs. `ODV` `the lamp`.

No `is_poetry` mismatches, no doubled words, no contractions or `shall` in `ODV`, no stray brackets, and no `LORD` tokens appeared during blind reading.

---

## 3. Stage 2 Unblind Itemized Surgical Edits (9 Edits)

| # | Ref | Tier | Original | Revised | Source / Back-Translation Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | **`EXO 22:4`** | `ODV` | If someone lets his livestock graze in a field or vineyard and allows them to wander and graze in someone else’s field, he must make restitution with the best produce from his own field and vineyard. | If someone strips a field or vineyard bare by letting his livestock loose to graze in someone else’s field, he must make restitution with the best produce from his own field and vineyard. | Stage 1 flagged redundant `graze ... and graze` and misleading phrasing implying the livestock started in the owner’s own field. Revised `ODV` faithfully reflects Hiphil `יַבְעֶר` (*cause to be grazed bare*) + `וְשִׁלַּח` (*let loose*) + Piel `וּבִעֵר` (*graze in another’s field*). Preserves `OLV` lock `and lets his livestock loose` untouched. |
| 2 | **`EXO 23:5`** | `OLV` | If you see the donkey of one who hates you collapsed under its load, you shall refrain from leaving it with him; you shall surely help him release it. | If you see the donkey of one who hates you collapsed under its load, hold back from abandoning it to him; you shall surely help him release it. | Eliminates awkward English ambiguity (`leaving it with him`) **and** catches a residual near-verbatim `ESV` echo missed in Pass 2B (`you shall refrain from leaving it with him`), while faithfully preserving `וְחָדַלְתָּ מֵעֲזֹב לוֹ` (`עָזַב I` *abandon*) against `עָזַב II` (*help release*). |
| 3 | **`EXO 23:27`** | `OLV` | I will send my dread ahead of you and panic all the peoples you enter, and I will make all your enemies turn their backs before you. | I will send my dread ahead of you and panic every people among whom you come, and I will make all your enemies turn their backs before you. | Fixes unidiomatic English phrase `peoples you enter` (introduced during Pass 2B’s echo-break). Aligns precisely with MT `אֲשֶׁר תָּבֹא בָּהֶם` (*among whom you come*) and `OAV` without re-introducing any commercial echo. |
| 4 | **`EXO 24:10`** | `ODV` | Beneath his feet was something like a pavement of glowing lapis lazuli, as clear and bright as the sky itself. | Beneath his feet was something like a pavement of lapis lazuli, as clear and radiant as the sky itself. | Removes unsupported `glowing` modifier absent from MT `לִבְנַת הַסַּפִּיר`; renders `טֹהַר` (`H2892`, *clearness / radiant purity*) accurately as `clear and radiant`. Preserves `brief_16_27.md` §3.6 `sapphire` (`OLV`) / `lapis lazuli` (`ODV`) distinction. |
| 5 | **`EXO 25:33`** | `ODV` | Each branch is to have three cups shaped like almond blossoms, each with a bud and petals—three on one branch and three on the next, and so on for all six branches extending from the lampstand. | Each branch is to have three cups shaped like almond blossoms, each with a bud and a blossom—three on one branch and three on the next, and so on for all six branches extending from the lampstand. | Fixes intra-chapter lexical inconsistency on `פֶּרַח` (`H6525`, `blossoms` in `25:31` vs. `petals` in `25:33–34`) and restores MT singular number (`כַּפְתֹּר וָפָרַח`, *a bud and a blossom*). Aligns with `brief_16_27.md` §2.4B. |
| 6 | **`EXO 25:34`** | `ODV` | On the central shaft of the lampstand there must be four cups shaped like almond blossoms, with their buds and petals. | On the central shaft of the lampstand there must be four cups shaped like almond blossoms, with their buds and blossoms. | Harmonizes `פֶּרַח` (`H6525`) consistently as `blossoms` across `25:31, 33, 34` in `ODV`, matching `OAV`, `OLV`, and `brief_16_27.md` §2.4B. |
| 7 | **`EXO 26:13`** | `OLV` | And the extra cubit on each side in the length of the curtain panels of the tent shall hang down over both sides of the tabernacle to cover it. | And the extra cubit at each end in the length of the curtain panels of the tent shall hang down over both sides of the tabernacle to cover it. | Resolves geometric ambiguity between panel ends (`מִזֶּה ... מִזֶּה` along the 30-cubit panel length) and Tabernacle flanks (`צִדֵּי הַמִּשְׁכָּן`), harmonizing cleanly with `ODV`. |
| 8 | **`EXO 27:14`** | `ODV` | On one side of the entrance, hang fifteen cubits of linen hangings supported by three posts and three bases. | On one side of the gate, hang fifteen cubits of linen hangings supported by three posts and three bases. | Harmonizes courtyard `gate` (`שַׁעַר`, `27:16`) across `27:14–16` in `ODV`, matching `OLV` and avoiding confusion with the Tabernacle tent `entrance` (`פֶּתַח`, `26:36`). |
| 9 | **`EXO 27:15`** | `ODV` | On the other side of the entrance, also hang fifteen cubits of hangings supported by three posts and three bases. | On the other side of the gate, also hang fifteen cubits of hangings supported by three posts and three bases. | Harmonizes courtyard `gate` (`27:14–16`) across `ODV`, eliminating the jarring shift from `entrance` to `gate` within three consecutive verses. |

---

## 4. Stage 1 Probes Reviewed & Intentionally Retained (No Edit Needed)

| Ref | Blind-Read Observation | Stage 2 Unblind Verdict |
| :--- | :--- | :--- |
| **`22:2`** | `OLV` `He shall surely make restitution` shifts referent | **RETAIN** — Faithfully mirrors MT’s terse implicit 3ms subject (driving the LXX `ἀνταποθανεῖται` divergence documented in `exegetical_note`); `ODV` cleanly clarifies `A thief`. |
| **`22:6`** | `OLV` `from the man’s house` | **RETAIN** — Literal MT `מִבֵּית הָאִישׁ`; `ODV` clarifies `neighbor’s house`. |
| **`23:12`** | `ODV` `slave born in your household` | **RETAIN** — Accurate dynamic rendering of `בֶּן־אֲמָתְךָ` (houseborn servant, per `exegetical_note`). |
| **`23:24`** | `OLV` `tear them down completely` | **RETAIN** — Follows MT plural suffix `-ēm` (`הָרֵס תְּהָרְסֵם`) without injecting an un-bracketed noun; `ODV` specifies `their idols` and `exegetical_note` explains `[their idols/shrines]`. |
| **`23:25`** | `he will bless ... I will take sickness away` | **RETAIN** — Exact MT person shift (`וּבֵרַךְ` 3ms → `וַהֲסִרֹתִי` 1cs), documented in `exegetical_note`. |
| **`24:1`** | `Then he said to Moses, “Come up to Yahweh...”` | **RETAIN** — Exact MT 3rd-person self-reference (`וְאֶל־מֹשֶׁה אָמַר ... עֲלֵה אֶל־יְהוָה`). |
| **`25:29`** | `OLV` `ladles` vs. `ODV` `incense dishes` | **RETAIN** — Intentional tier distinction matching `brief_16_27.md` §2.4B (`כַּף` `H3709`: `ladles [incense-dishes]`; Lev 24:7 / LXX `θυίσκας`). |
| **`26:6`** | `ODV` `single unified structure` | **RETAIN** — Clear contemporary idiomatic rendering of `וְהָיָה הַמִּשְׁכָּן אֶחָד`. |
| **`26:25`** | `OLV` omits `on the west side` | **RETAIN** — Follows MT verbatim immediately after `26:22–23`; `ODV` supplies helpful geographical recap. |
| **`27:19`** | `ODV` `All the remaining equipment` | **RETAIN** — Helpful dynamic clarification distinguishing bronze exterior implements from ch. 25’s pure-gold interior utensils (`OAV`/`OLV` remain literal). |
| **`27:20`** | `OLV` `a lamp` vs. `ODV` `the lamp` | **RETAIN** — `OLV` matches anarthrous `נֵר תָּמִיד`; `ODV` smoothly bridges to `27:21` `tend the lamp`. |

---

## 5. Hard-Lock & Automated Gate Verification

- **`export_bible.audit_ot_chapter`:** **`0 errors, 0 warnings`** across all 6 chapters (`EXO 22–27`).
- **`H3068` (`יהוה`) exact counts:** `2 / 3 / 11 / 1 / 0 / 1` = **`18`** (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`); `0` `LORD` / `Jehovah` in main tiers.
- **Preserved Pass 2A/2B Locks:**
  - `22:4` `OLV`: `and lets his livestock loose` — **PASS**
  - `23:17`: `the Lord [Master] YHWH` (`OAV`) / `the Lord Yahweh` (`OLV`) / `the Sovereign Yahweh` (`ODV`) — **PASS**
  - `23:19b` `OLV`: `You shall not boil a young goat in its mother’s milk.` — **PASS**
  - `22:4, 22:26, 27:11` `exegetical_note`: all retain explicit `Ketiv` / `Qere` documentation — **PASS**
  - `27:21`: `tent of meeting` present verbatim in `OAV`, `OLV`, and `ODV` — **PASS**
  - **All 12 core sanctuary locks (`מִשְׁכָּן`, `אֹהֶל מוֹעֵד`, `אָרוֹן`, `כַּפֹּרֶת`, `מִזְבֵּחַ`, `פָּרֹכֶת`, `מְנוֹרָה`, `עֵדוּת`, `תְּרוּמָה`, `אָדָן`, `קֶרֶשׁ`, `בְּרִיחַ`):** **`0` misses** across `EXO 25–27` (anaphoric `frame` in `ODV` `26:19, 21, 27, 28` follows ten occurrences of `upright frame`).
- **Typography & Register Hygiene:**
  - `0` single `[...]` in `OLV`/`ODV`
  - `0` straight ASCII quotes (`'`/`"`) anywhere across main tiers or notes
  - `100%` balanced curly double quotes (`“ ”`) and curly single quotes (`‘ ’`) across all 4 fields of every chapter
  - `0` stray markdown `*`/`_` in main tiers or notes (ignoring literal filename `ch_22.json`)
  - `0` `shall` and `0` contractions in `ODV`
  - `0` doubled words in main tiers
  - `0` archaisms in `OLV`/`ODV`
- **`auditor_model`:** Set to `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` on `ch_22.json`–`ch_27.json`.

---

## 6. Final Verdict

**PASS — WAVE E2 `EXO 22–27` COMPLETE & SIGNED OFF.** All 5 committee passes (Pass 0 Brief, Pass 1 Clean-Room Translation, Pass 2A Fidelity Audit, Pass 2B Literary/Clean-Room Audit, Pass 3 Two-Stage Blind Back-Translation Audit) are complete with **`0 errors, 0 warnings`**.
