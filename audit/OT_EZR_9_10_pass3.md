# Pass 3 Audit Report — Ezra (`EZR`) Chapters 9–10 (`B4`, Final Batch)

**Date:** 2026-12-29  
**Scope:** `EZR 9:1–10:44` (`2` chapters, `59` prose verses, `751` WLC tokens — final batch of `Ezra`)  
**Targets:** `translations/ot/EZR/ch_09.json`, `translations/ot/EZR/ch_10.json`  
**Audit Method:** Strict Two-Stage Blind Back-Translation (`Stage 1`: English-only extraction of `analytical`/`literary`/`dynamic`; `Stage 2`: full MT/WLC, Swete `LXX-B`, and `brief_EZR.md` comparison)  
**Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Whole-Book Verifier:** `python pipeline/verify_historical.py EZR` → **`PERFECT (0 errors, 0 warnings)`** (`10/10` ch, `280` vv, `10/10` stamped)

---

## 1. Stage 1 — Blind Back-Translation Summary (Pre-Source Inspection)

Read solely from the English tiers (`OAV`, `OLV`, `ODV`) prior to opening `data/ot/EZR/ch_09..10.json` or `brief_EZR.md`:

- **`9:1–5` (Report & Mourning):** Officials report non-separation of Israel, priests, and Levites from eight surrounding peoples’ abominations; intermarriage led by civic leaders. Ezra rends tunic and robe, plucks hair from head and beard, sits stunned until evening offering, kneels, and spreads palms to Yahweh. Clean referent tracking and clear dramatic escalation.
- **`9:6–15` (Penitential Prayer):** Cohesive corporate confession from shame (`9:6`) through historical exile (`9:7`), present fragile favor (`9:8–9`: surviving remnant, tent peg, brightened eyes, sheltering wall), citation of prophetic/Torah warning (`9:10–12`), mercy exceeding deserts (`9:13`), rhetorical dread of total consumption (`9:14`), and silent submission before righteous judgment (`9:15`). Blind flags: `9:7` `ODV` phrasing (`just as we do today` after `facing ...` and dropped `until this day` in clause 1); `9:9` `ODV` plural `subject peoples` for singular Judah.
- **`10:1–17` (Assembly in the Rain):** Mass weeping (`10:1`); Shecaniah proposes covenant renewal (`10:2–3`); rallying charge to Ezra (`10:4`); oath and fast (`10:5–6`); three-day summons with confiscation/expulsion penalty (`10:7–8`); Kislev 20 rainstorm assembly (`10:9–14`); solitary opposition/supervision note (`10:15`); three-month judicial commission (`10:16–17`). Blind flags: `10:16` `ODV` specificity (`one from each family division` vs. `OLV` `according to each family line` and `OAV` Niphal `were set-apart`); `10:19` `ODV` `each presented a ram` vs. collective `they offered a ram`.
- **`10:18–44` (Register of Offenders):** Cleanly formatted list of priestly, Levitical, singer, gatekeeper, and lay offenders, culminating in the sober observation that marriages had produced children (`10:44`). Zero ungrammatical lists, zero awkward hyphens, consistent conjunction patterns.

---

## 2. Stage 2 — Verification Against MT/WLC, Swete `LXX-B`, and Locks

| Gate | Requirement | Verified Result | Status |
|---|---|---|:---:|
| `H3068` Tetragrammaton | `3 / 1` (`ch 9` / `ch 10`); `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD` | `ch 9`: `3` (`vv. 5, 8, 15`); `ch 10`: `1` (`v. 11`); `0` `LORD` in all tiers | ✅ |
| `H430` / `H426` / `H136` | `H430`: `11 / 8`; `H426 = 0`; `H136 = 0` | `H430`: `11` (`ch 9`: `4, 5, 6[2], 8[2], 9[2], 10, 13, 15`), `8` (`ch 10`: `1, 2, 3[2], 6, 9, 11, 14`); `H426 = 0`; `H136 = 0` | ✅ |
| Prose / Poetry Lock | `59/59` `is_poetry: false`, `0` `\n` (incl. `9:6–15`) | `59/59` `false`, `0` `\n` across all 3 tiers | ✅ |
| Masoretic *Ketiv/Qere* | `7/7` follow *Qere*, both cited (`10:2, 12, 29, 35, 37, 43, 44`) | `10:2` (`עולם`/`עֵילָם`), `10:12` (`כדבריך`/`כִּדְבָרְךָ`), `10:29` (`ירמות`/`וְרָמוֹת`), `10:35` (`כלהי`/`כְּלוּהוּ`), `10:37` (`ויעשו`/`וְיַעֲשָׂי`), `10:43` (`ידו`/`יַדַּי`), `10:44` (`נשאי`/`נָשְׂאוּ`) — all `7/7` accurate | ✅ |
| Key Lexical / Morph Locks | `10:4` `2ms` (`עִמָּךְ`), `10:8` *forfeited/confiscated*, `10:14` `אַף` = *anger*, `10:15` *Only*, `9:8` *tent peg* & *brighten our eyes* | All verified across `OAV`, `OLV`, `ODV` (and cleanly explained in notes without raw morph tags) | ✅ |
| Short-Verse Ratios | `10` vv (`10:20, 32, 35–42`) inside `[0.85, 4.20]` | `10:20` `(2.25/2.00/2.00)`, `10:32, 42` `(1.33/1.33/1.33)`, `10:35, 36, 40` `(1.00/1.00/1.00)`, `10:37` `(1.33/1.33/1.33)`, `10:38` `(1.67/1.00/1.00)`, `10:39` `(2.00/1.00/1.00)`, `10:41` `(1.33/1.00/1.00)` | ✅ |
| Offender Register Count | Verify MT count vs. notes | `17` priests (`4+2+5+6`) + `10` Levites/singers/gatekeepers (`6+1+3`) + `86` lay (`7+6+6+4+6+8+8+7+27+7`) = **`113`** men (matches `10:18, 43` notes); `LXX-B` `10:25` confirmed `6` names | ✅ |
| Qumran / DSS Bounds | **`0`** Qumran/DSS citations in `ch 9–10` | `0` hits for `Qumran`/`DSS`/`4Q`/`DJD`/`Dead Sea` across all `59` notes | ✅ |
| Quote Balance & Hygiene | Curly quotes balanced, `0` ASCII quotes, `0` stray `*`/`_`, `0` meta-language/filenames/raw tags, `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled words | Ch 9: `“”` `2/2`, `‘’` `1/1` (`9:11–12`). Ch 10: `“”` `3/3`, `‘’` `0/0`. Zero hygiene violations across all tiers & notes (`LORD` appears in notes `9:5, 8, 15; 10:11` strictly as substitution warning `'LORD'`). | ✅ |

---

## 3. Surgical Edits Applied (`4` Fixes + `2` Chapter Stamps)

| Ref | Tier | Before | After | Source Basis / Rationale |
|---|---|---|---|---|
| **`9:7`** | `ODV` | `Ever since the days of our ancestors, our guilt has been immense. ... facing the sword, captivity, looting, and open disgrace, just as we do today.` | `Ever since the days of our ancestors right down to this day, our guilt has been immense. ... facing the sword, captivity, looting, and open disgrace, just as we are today.` | Restores omitted `עַד הַיּוֹם הַזֶּה` in clause 1 and fixes verb mismatch (`facing ... as we do` → `as we are today`, `כְּהַיּוֹם הַזֶּה`). Ratio `2.00`. |
| **`9:9`** | `ODV` | `We may be subject peoples,` | `We may be a subject people,` | Aligns singular corporate self-designation of Judah/Yehud (`עֲבָדִים אֲנַחְנוּ`) cleanly in Ezra’s prayer voice. Ratio `1.82`. |
| **`10:16`** | `ODV` | `one from each family division,` | `representing each family division,` | Removes unattested numerical constraint (`one`); MT reads `לְבֵית אֲבֹתָם` (*according to their fathers’ house*). Ratio `2.05`. |
| **`10:19`** | `ODV` | `each presented a ram from the flock` | `they presented a ram from the flock` | Aligns with MT collective wording (`וַאֲשֵׁמִים אֵיל־צֹאן עַל־אַשְׁמָתָם`) without forcing an interpretive singular distribution. Ratio `2.89`. |
| **`ch 9–10`** | Meta | `auditor_model: ""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Final Pass 3 committee stamp completing `10/10` Ezra chapters. |

---

## 4. Whole-Book Sign-Off

```text
=== EZR VERIFICATION ===
Chapters: 10 | Verses: 280 | auditor_model: 10/10
Divine Name tokens: H3068=37, H3069=0 | OAV YHWH=37, OLV Yahweh=37, ODV Yahweh=37
Poetry: 0/0 | Sheol: 0/0 | Skin-disease: 0/0 | K/Q noted: 29/29 (37 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
