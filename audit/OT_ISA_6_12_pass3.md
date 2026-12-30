# Pass 3 Two-Stage Blind Back-Translation Audit & Certification — Isaiah (`ISA`) 6–12

- **Scope:** `ISA/ch_06.json` – `ch_12.json` (`7` chapters, `137` verses, `1,786` WLC/OSHB tokens)
- **Translator:** `Gemini Neon (XHigh)`
- **Certified `auditor_model` Stamp (exact on all `7` files):**
  `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Governance:** `CHARTER.md` v2.0, `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`, WLC/OSHB (`data/ot/ISA/ch_06..12.json`), Swete LXX-B (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`).

---

## 1. Stage 1 — Blind Back-Translation Review (English-Only)

Read all `137` verses across `analytical` (`OAV`), `literary` (`OLV`), `dynamic` (`ODV`), and all `20` pericope titles prior to opening any Hebrew/LXX source file, glossary, or brief. Flagged candidate issues included:

- Pronoun/number shifts (`6:1`, `6:2`, `6:4`, `6:10`, `7:1`, `7:2`, `7:21`, `8:20–21`, `9:16`, `9:19`, `10:2`, `10:4–5`, `10:15`, `10:17`, `10:26`)
- Register/syntax friction (`6:13` subjunctive `remain`, `7:16` split relative clause in `OLV`, `11:10` `to him ... inquire` in `OAV`)
- Crucial theological/textual watches (`7:6` `ODV` `"puppet king in Jerusalem"`, `7:11` `Sheol`, `7:14` `young woman`, `8:1` `tablet`/`scroll`, `8:9` `Be broken`, `8:14` `ODV` `"for those who trust him"`, `9:10` referent of `"him"`, `10:12` `OLV` 3rd-person `"he will punish"`, `10:13` `bull`/`mighty-one`, `10:30` `ODV` `"Answer her"`, `10:34` `בְּאַדִּיר`, `11:13` `צֹרְרֵי יְהוּדָה`, `11:15` `חָרַם`/`חָרַב`, `12:2` `Yah`, `12:5` `Ketiv`/`Qere`)

---

## 2. Stage 2 — Source Check & Surgical Edits Applied (`4` Edits)

Every Stage 1 flag was verified against WLC Hebrew, OSHB morphology, and Swete LXX-B. Four genuine, high-signal surgical edits were applied (leaving defensible stylistic choices untouched):

| Ref | Tier | Before | After | Source Basis |
|---|---|---|---|---|
| `ISA 6:13` | `OLV` | `Even if a tenth still remain in it,` | `Even if a tenth still remains in it,` | Removes stiff/archaic subjunctive `remain` in modern literary register (`OAV` nominal `"[is] a tenth"`). |
| `ISA 7:16` | `OLV` | `the land will be abandoned` / `before whose two kings you tremble in dread.` | `the land whose two kings you hold in dread` / `will be abandoned.` | Resolves awkward split relative clause discovered in blind back-translation; preserves `4`-line parity and `קָץ` (`dread`) echo of `7:6`. |
| `ISA 10:2` | `OLV` | `and plundering the orphan!` | `and plundering orphans!` | Restores exact Hebrew plural number parity for `יְתוֹמִים` (`Ncmpa`), matching `אַלְמָנוֹת` (`widows`, `Ncfpa`) and `OAV`/`ODV`. |
| `ISA 10:17` | `OLV` | `and his Holy One a flame;` | `and its Holy One a flame;` | Eliminates referent collision between line 2 Israel (`קְדוֹשׁוֹ`) and line 4 Assyria (`שִׁיתוֹ וּשְׁמִירוֹ`), aligning with `OAV` and `OLV` (`11:16` `it`). |

### Selected Stage 1 Flags Verified & Retained (No Churn)
- **`ISA 7:14`:** `young woman` across all 3 tiers; note covers `עַלְמָה` vs `בְּתוּלָה`, Swete `παρθένος`, `1QIsaᵃ` `וקרא`, and Swete `καλέσεις`.
- **`ISA 7:11`:** `Sheol` across all 3 tiers; note documents `שְׁאוֹלָה` (`H7585`) vs `שְׁאָלָה` (`שָׁאַל`) double-entendre.
- **`ISA 8:22–9:20`:** Confirmed directly against `00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv` that Swete `Isa.8:22` leads straight into `Isa.9:1` (`Τοῦτο πρῶτον πίε...`) through `Isa.9:21`. All Greek citations (`9:1, 9:2, 9:3, 9:6, 9:7, 9:11, 9:16, 9:20`) and `[EV 9:1]`–`[EV 9:21]` tags match verbatim.
- **`ISA 10:12` (`OLV`):** Retains locked phrase `fruit of the arrogant heart`; third-person `"he will punish"` reflects Swete `ἐπάξει` and is documented against MT `אֶפְקֹד` (`1cs`).
- **`ISA 10:34` (`OLV`):** `"with its majestic trees"` reflects Swete `σὺν τοῖς ὑψηλοῖς`, transparently complementing `OAV`/`ODV` agentive `"by a Mighty-One"` / `"before the Majestic One"`.
- **`ISA 11:15`:** `MT`/`1QIsaᵃ` `וְהֶחֱרִים` (`devote to destruction`) vs versional `חרב` (`dry up`) cleanly represented and annotated.
- **`ISA 12:2`:** `Yah YHWH` (`OAV`) / `Yah Yahweh` (`OLV`/`ODV`), matching `H3050 + H3068`.

---

## 3. Hard-Lock & Automated Verification Summary

| Check | Result |
|---|---|
| Prose / Poetry Parity | **`47` prose vv (`0` `\n`) + `90` poetry vv (exact `\n` parity across `OAV`/`OLV`/`ODV`) = `137` vv** |
| Token Count & Word Ratios | **`1,786` tokens**; all `411` tier strings within `0.85 <= word_ratio <= 4.2` |
| `H3068` + `H3069` Tetragrammaton | **`35` + `3` (`7:7, 10:23, 10:24`) = `38` exact parity** (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD`) |
| `H3069` Compound Titles | `7:7, 10:23, 10:24` = `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) |
| `H3050` (`12:2`) | **`1` (`12:2`)** rendered `Yah` across all 3 tiers |
| `צְבָאוֹת` / `קְדוֹשׁ יִשְׂרָאֵל` | `12/12` `of hosts` (`OAV`/`OLV`) / `of armies` (`ODV`); `2/2` `Holy One of Israel` (`10:20, 12:6`) |
| `H7585` (`7:11`) & `7:14` Locks | `Sheol` across all 3 tiers (`7:11`); `young woman` across all 3 tiers (`7:14`) |
| `10:12` `OLV` Lock | Exact phrase `fruit of the arrogant heart` present |
| Masoretic *Ketiv/Qere* Notes | **`6/6`** verified (`9:2, 9:6, 10:6, 10:13, 10:32, 12:5`) |
| `[EV ...]` Versification Tags | **`21/21`** exact (`8:23` → `[EV 9:1]`; `9:1–20` → `[EV 9:2]`–`[EV 9:21]`) |
| Typography & Register | `0` ASCII quotes, 100% balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language, `0` double spaces / empty notes |
| `export_bible.audit_ot_chapter` | **`([], [])` on ALL `7` chapters (`ch_06`–`ch_12`)** |
| `verify_major_prophets.py ISA` | **`auditor_model: 12/66` (`Errors: 56`, down from `63`; `0` errors/warnings on `ISA 6–12`)** |
| Exact `auditor_model` Stamp | **EXACT MATCH verified programmatically on all `7` files (`ch_06.json`–`ch_12.json`)** |

**Certification Status:** **PASS / CERTIFIED** for Isaiah chapters 6–12.
