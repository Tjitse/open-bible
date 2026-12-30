# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 1–3 (`DEU 1–3`, 112 Verses)

> **Audit Scope:** Pass 2A adversarial fidelity, Masoretic/LXX/SP/DSS textual criticism, Pentateuch glossary compliance, and clean-room originality check across `ch_01.json`–`ch_03.json` (`46 + 37 + 29 = 112` verses, `654 + 532 + 461 = 1,647` WLC/OSHB tokens).
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — **unmodified**), `data/ot/DEU/brief_01_11.md`.
> **Pass 3 Stamp Policy:** `auditor_model` intentionally left `""` across all three JSON files (stamped exclusively at Pass 3).
> **Result Summary:** **5 surgical edits applied across 4 verses** (`DEU 1:3`, `2:31`, `3:20`, `3:24` [`OLV`+`ODV`]); **`export_bible.audit_ot_chapter('DEU', ch, src_ch, tr_ch)`** returns **`0 errors, 0 warnings`** on all three chapters.

---

## 1. Quantitative Gate Summary

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `H136` | `H430` (`God`/`god`) | `H410` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | Poetry (`\n`) | K/Q | WLC ¶ Starts | Swete LXX | Ratios (`min`–`max`) | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 1`** | 46 | 654 | 24 | 0 | 0 | 14 (`14`/`0`) | 0 | 24 | 24 | 24 | 0 | 0 | 1 (`1`) | 46/46 | `1.32`–`3.50` | `0 err / 0 warn` |
| **`DEU 2`** | 37 | 532 | 16 | 0 | 0 | 7 (`7`/`0`) | 0 | 16 | 16 | 16 | 0 | 1 (`2:33`) | 5 (`1, 2, 9, 17, 31`) | 37/37 | `1.11`–`3.00` | `0 err / 0 warn` |
| **`DEU 3`** | 29 | 461 | 11 | **1** (`3:24`) | **1** (`3:24`) | 5 (`5`/`0`) | 1 (`3:24` `god`) | 12 | 12 | 12 | 0 | 0 | 2 (`1, 23`) | 29/29 | `1.23`–`2.69` | `0 err / 0 warn` |
| **Total** | **112** | **1,647** | **51** | **1** | **1** | **26 (`26`/`0`)** | **1** | **52** | **52** | **52** | **0** | **1** | **8** | **112/112** | **`1.11`–`3.50`** | **`0 err / 0 warn`** |

### Structural, Formatting & Clean-Room Checks
- **Divine Name & `LORD` Ban:** **52 / 52** Tetragrammaton occurrences match exactly per verse (`OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh`); **0** all-caps `LORD` anywhere in `OAV`, `OLV`, or `ODV`.
- **Compound Title Lock (`DEU 3:24#1–2`, `אֲדֹנָי יְהוִה`, `H136 + H3069`):** Verified **`OAV = Lord YHWH`**, **`OLV = Lord Yahweh`**, **`ODV = Sovereign Yahweh`**. Token `#15` (`H410` `אֵל`) verified lowercase **`god`** in all three tiers.
- **Poetry Hard Lock:** `is_poetry: false` and `0` `\n` line breaks across all 112 verses.
- **Formatting Gates:**
  - Single square brackets `[...]` in `OLV`/`ODV`: **0**
  - Straight ASCII quotes (`'`/`"`) in tiers or notes: **0**
  - Curly double quotes (`“...”`) balanced and properly nested: **`DEU 1` (`13/13` all tiers)**, **`DEU 2` (`7/7` all tiers)**, **`DEU 3` (`5/5` all tiers)**; single nested quotes (`‘...’`) verified balanced (`1:28`, `1:42`, `2:4–6`).
  - Stray markdown (`*` / `_`) in tiers or `exegetical_note`: **0**
  - Doubled adjacent words: **0**
  - `ODV` `\bshall\b` and English contractions: **0**
  - Non-empty `exegetical_note` on all 112 verses: **112 / 112**
- **Ketiv/Qere Lock (`DEU 2:33`):** Primary tiers follow Masoretic *Qere* **`בָּנָיו`** (*his sons*); `exegetical_note` explicitly documents *Ketiv* **`בנו`**, *Qere* **`בָּנָיו`**, SP `בניו`, Swete LXX `τοὺς υἱοὺς αὐτοῦ`, and LXX 3ms verb shift **`ἐπάταξεν`** (*he struck*) vs. MT 1cp `וַנַּךְ` (*we struck*).

---

## 2. Itemized Surgical Edits Applied (`ch_01.json`–`ch_03.json`)

| # | Ref | Tier | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **`DEU 1:3`** | `literary` | `…according to all that Yahweh had given him in commandment to them,` | `…according to all that Yahweh had commanded him for them,` | Hebrew `צִוָּה` (Piel `H6680`) is simply *commanded*; removes archaic verbatim commercial echo (`given him in commandment to them`) and aligns cleanly with `OAV` (*commanded him for them*). |
| 2 | **`DEU 2:31`** | `literary` | `…begin now to take possession, that you may occupy his land.”` | `…begin now to take possession, that you may possess his land.”` | Enforces locked root `יָרַשׁ` (`H3423`, brief §4.1) and preserves Hebrew doubled-root paronomasia `רָשׁ לָרֶשֶׁת` (*take possession … possess*). |
| 3 | **`DEU 3:20`** | `literary` | `…and they also occupy the land that Yahweh your God gives them beyond the Jordan.` | `…and they also take possession of the land that Yahweh your God is giving them beyond the Jordan.` | Enforces locked root `יָרַשׁ` (`H3423` → *take possession of*, giving 11/11 consistency across `DEU 1–3`) and active Qal participle `נֹתֵן` (*is giving*, matching `1:20, 25; 2:29`). |
| 4 | **`DEU 3:24`** | `literary` | `“Lord Yahweh, you have only begun to show your servant your greatness and your mighty hand. For what god is there in heaven or on earth who can do such works and mighty deeds as yours?` | `“Lord Yahweh, you have begun to show your servant your greatness and your strong hand; for what god is there in heaven or on earth who can perform works and mighty deeds like yours?` | Removes unflagged addition `only` (no `רַק` in MT `אַתָּה הַחִלּוֹתָ`), renders `חֲזָקָה` accurately (*strong*), aligns `כְמַעֲשֶׂיךָ וְכִגְבוּרֹתֶךָ`, eliminates verbatim commercial echo, and preserves hard lock `Lord Yahweh` + lowercase `god`. |
| 5 | **`DEU 3:24`** | `dynamic` | `“Sovereign Yahweh, you have only begun to show your servant your greatness and your mighty power. What god in heaven or on earth can perform works and mighty deeds like yours?` | `“Sovereign Yahweh, you have begun to show your servant your greatness and your mighty power. What god in heaven or on earth can perform works and mighty deeds like yours?` | Removes unflagged addition `only` (strictly faithful to MT `אַתָּה הַחִלּוֹתָ`) while preserving hard lock `Sovereign Yahweh` and lowercase `god`. |

*(Cross-Pentateuch harmonization note: `DEU 1:36` `wholly followed Yahweh` was intentionally **retained** because it matches `NUM 32:12` `OLV` verbatim, alongside `NUM 14:24` `followed me fully`.)*

---

## 3. Key Cruces, OSHB Overrides & Morphology Verification

| Ref | Feature / Lemma | Verification Status |
| :--- | :--- | :--- |
| **`DEU 1:1`** | `מוֹל סוּף` (`H5489`) / LXX `πλησίον τῆς ἐρυθρᾶς` | PASS — Overrode automated `Red Sea` → **`Suph`** in all tiers; Swete LXX `πλησίον τῆς ἐρυθρᾶς` and `Καταχρύσεα` noted in apparatus. |
| **`DEU 1:5`** | `בֵּאֵר` (`H874`, Piel) | PASS — Rendered *make-plain [expound]* (`OAV`), *expound* (`OLV`), *explain … clearly* (`ODV`); 3× OT distribution noted. |
| **`DEU 1:14, 41`** | `עָנָה` (`H6030a`) | PASS — Overrode automated `dwell` → *answered*. |
| **`DEU 1:17`** | `תַכִּירוּ פָנִים` (`H5234`) | PASS — Overrode `treat as foreign` → *show partiality* / *favoritism*. |
| **`DEU 1:21#15; 2:7#19; 3:26#12`** | Pausal 2ms mis-tagged `Sp2fs` (`לָךְ`/`עִמָּךְ`) | PASS — All 3 translated as masculine singular *you* and explicitly flagged in `exegetical_note`. |
| **`DEU 1:30, 41, 42; 3:22`** | `לָחַם` (`H3898a`) | PASS — Overrode automated `eat` → *fight*. |
| **`DEU 1:31`** | `נְשָׂאֲךָ` / LXX `ἐτροφοφόρησέν` (`Acts 13:18`) | PASS — Rendered faithfully across all tiers; Swete LXX `ἐτροφοφόρησεν` and Acts 13:18 variant (`ἐτροποφόρησεν`) documented accurately. |
| **`DEU 1:44`** | `חָרְמָה` (`H2767`) | PASS — Overrode `asylum` → *Hormah*. |
| **`DEU 2:1#11`** | `וַנָּסָב` (mis-tagged `Vqw1cs` = 1cp) | PASS — Translated 1cp *we circled / skirted / wandered*; mis-tag noted. |
| **`DEU 2:2, 17`** | 4-token speech intros | PASS — `2:2` (`OAV 6w`, `OLV 5w`, `ODV 6w`, NO `, saying:` in `OLV`/`ODV`); `2:17` (`OAV 6w`, `OLV 5w`, `ODV 6w`, NO `, saying:` in `OLV`/`ODV`). |
| **`DEU 2:3; 3:26`** | `רַב־לָכֶם` / `רַב־לָךְ` (`H7227`) | PASS — Overrode `chief` → *Enough for you / circled … long enough* (`2:3`) and *Enough from you! / That is enough!* (`3:26`). |
| **`DEU 2:6#8`** | `תִּכְרוּ` (`H3739`, `כָּרָה II`) | PASS — Overrode `give a feast` → *buy / purchase*. |
| **`DEU 2:8#10`** | `מֵאֵילַת` (`H359`) | PASS — Overrode `grove of lofty trees` → *Elath*. |
| **`DEU 2:9#4–5, 19#6`** | `אֶל`/`אַל` (`H408`) + `צוּר I` (`H6696a`) | PASS — Overrode `Prep` & `fashion; delineate` → *do not harass*. |
| **`DEU 2:24, 25, 31 bis; 3:24`** | `חָלַל I` (`H2490a`, all 5×) | PASS — Overrode `pollute; defile; profane` → *begin / begun*. |
| **`DEU 2:34; 3:6`** | `חָרַם` (`H2763`, 3×) | PASS — Harmonized *devoted/devoting to (complete) destruction* across `2:34` and `3:6`. |
| **`DEU 2:5, 9 bis, 12, 19 bis; 3:20`** | `יְרֻשָּׁה` (`H3425`, all 7 Torah×) | PASS — All 7 occurrences rendered **`possession`** across all 3 tiers. |
| **`DEU 3:4, 13, 14`** | `חֶבֶל` (`H2256a`, 3×) | PASS — Overrode `pain; pang; pains of travail` → *region*. |
| **`DEU 3:11`** | `אַמָּה` (`H520a`, 3×) | PASS — Overrode `foundation` → *cubits* / *cubit*. |
| **`DEU 3:14#19–20`** | `חַוֺּת יָאִיר` (`H2334`) | PASS — Overrode `tent-village` → *Havvoth-jair* (matches `NUM 32:41`). |
| **`DEU 3:15`** | 4-token clause | PASS — `OAV 6w`, `OLV 6w`, `ODV 8w` (ratios `1.50`–`2.00`). |
| **`DEU 3:23#1`** | `וָאֶתְחַנַּן` (`H2603a`) | PASS — Overrode `be loathsome` → *pleaded for mercy / pleaded*. |
| **`DEU 3:26#1`** | `וַיִּתְעַבֵּר` (`H5674`) / LXX `ὑπερεῖδεν` | PASS — Overrode `pass over` → *was angry with me*; Swete LXX softening `ὑπερεῖδεν Κύριος ἐμέ` verified and noted. |
| **`DEU 3:29`** | 5-token closing verse | PASS — `OAV 9w`, `OLV 8w`, `ODV 9w` (ratios `1.60`–`1.80`). |
| **Qere Perpetuum** | `הִוא` / `הַהִוא` (12× in `DEU 1–3`) | PASS — All 12 verified and noted (`1:9, 16, 18; 2:20, 34; 3:4, 8, 11, 12, 18, 21, 23`). |

---

## 4. Strict Anti-Lacuna Qumran DSS Verification (`brief_01_11.md` §7.1)

Every single Qumran scroll citation across all 112 verses was programmatically checked against DJD I/III/XIV extant bounds:

- **Extant manuscripts cited strictly within verified bounds:**
  - `4QDeutʰ` (`4Q35`): `1:1–17, 22–23, 29–41, 43–2:6, 28–30` — **0 out-of-bounds citations.**
  - `4QDeutᶜ` (`4Q30`): `2:29–30; 3:25–26` — **0 out-of-bounds citations.**
  - `4QDeutᵈ` (`4Q31`): `2:24–33; 3:14–29` — **0 out-of-bounds citations.**
  - `4QDeutᵉ` (`4Q32`): `3:24` — **0 out-of-bounds citations.**
  - `4QDeutᵐ` (`4Q40`): `3:18–22` — **0 out-of-bounds citations.**
  - `4QDeutᵒ` (`4Q42`): `2:8` — **0 out-of-bounds citations.**
  - `1QDeutᵃ` (`1Q4`): `1:22–25` — **0 out-of-bounds citations.**
  - `1QDeutᵇ` (`1Q5`): `1:7–13` — **0 out-of-bounds citations.**
  - `2QDeutᵃ` (`2Q10`): `1:7–9` — **0 out-of-bounds citations.**
- **Banned lacunose witnesses checked (`0` occurrences):** `4Q28`, `4Q29`, `4Q36`, `4Q44`, `4Q46`, `2Q11`, `Mas1c`, `P.Ryl.458` — **ALL ZERO.**

---

## 5. Automated Swete LXX & Token-Index Audit Summary

- Programmatic verification of every Greek word/phrase cited inside `exegetical_note` against `data/ot/DEU/ch_01.json`–`ch_03.json` `lxx_text` returned **0 fabrications / 0 misquotes** (only 3 intentional cross-verse/NT references flagged and confirmed: `1:1` `Δευτερονόμιον`/`τὸ δευτερονόμιον` from `17:18`, and `1:31` `ἐτροποφόρησεν` from the `Acts 13:18` textual variant).
- Programmatic verification of every `Token #N` citation across `DEU 1–3` confirmed **100% exact consonantal match** with `data/ot/DEU/ch_01.json`–`ch_03.json`.
- Programmatic verification of `Strong’s` `H####` citations confirmed **0 stray/incorrect Strong’s numbers** (only 2 intentional cross-references: `1:3` `H3069` chapter count and `1:40` `H5489` contrasting `1:1`).
- Untouched files confirmed: `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `data/ot/glossary_pentateuch.json` (`146` entries).
