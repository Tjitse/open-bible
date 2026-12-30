# Pass 3 Audit Report — Ezekiel (`EZK`) Chapters 13–16 (Two-Stage Blind Back-Translation & Final Certification)

**Scope:** `translations/ot/EZK/ch_13.json` through `ch_16.json` (`117` verses; `117` prose / `0` poetic).  
**Governance:** `CHARTER.md` v2.0, `data/ot/EZK/brief_EZK.md`, `data/ot/glossary_major_prophets.json`, Pass 2A report (`exports/audit/OT_EZK_13_16_pass2a.md`), Pass 2B report (`exports/audit/OT_EZK_13_16_pass2b.md`).  
**Certification Stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (applied strictly **after** all edits and pre-stamp verification passed).  
**Pass 2A Preservation:** Zero edits made to any `exegetical_note`; all `7` Pass 2A fixes (`10/10` substring assertions) remain 100% intact.

---

## 1. Stage 1 — Strict Blind English-Only Read

Before opening ANY Hebrew/Greek source file, `Ezek.xml`, Swete CSV, `brief_EZK.md`, `glossary_major_prophets.json`, or Pass 2A/2B report, ALL `117` verses of `EZK 13–16` were extracted (`analytical`, `literary`, `dynamic` only — zero `hebrew`, zero `lxx_text`, zero `exegetical_note`) and read end to end.

### Blind Flags Logged (Key Actionable Snags)
- **Pronoun / Number / Entity Shifts:** `13:14` `ODV` (abrupt `"the city"` after `"the wall"`); `14:16` `ODV` (`"their sons nor their daughters"` vs. `14:18, 20`); `16:21` `OAV`/`OLV` (triple `"them"` ambiguity); `16:39` `ODV` (plural `"vaulted shrines"` vs. sg. in `16:24, 31`); `16:45` `ODV` (**2fs `"your husband and your children"`** vs. 3fs `"her"` in `OAV`/`OLV`); `16:52` `OAV` (sg. `"your sister"` vs. pl. `"your sisters"` in `OLV`/`ODV`); `16:61` `OAV` (`"the older ... the younger"` vs. pl. adjectives).
- **Theological / Lexical / Metaphor Drift:** `13:19` `ODV` (`"profaned my name"` vs. `"profaned me"`); `14:9` `ODV` (**theological softening:** `"allowed that prophet to be deceived"` vs. active Piel); `16:7` `ODV` (euphemistic `"your hair grew long"`); `16:17` `ODV` (`"melted it down"` added); `16:30` `OLV`/`ODV` (`"feverish"` doublet); `16:41` `ODV` (`"many other nations"` erasing `"women"` allegory); `16:42` `OLV` (`"exhaust my fury"` flattening `נוּחַ` into `כָּלָה`); `16:47` `ODV` (redundant `"quickly"`); `16:54` `ODV` (`"by your own downfall"` narrowing `בְּנַחֲמֵךְ אֹתָן`).
- **Tense & Syntax Checks:** `16:46` `ODV` (past `"who lived"` for Samaria vs. present `"living"` for Sodom); `13:11` `OAV` (`"has-come"` prophetic perfect); `13:18` `OAV` (`"joints of my hands"`); `14:8` `OAV` (`"appalled [desolate]"`).

*(All `7` blind flags in `EZK 15` cleared cleanly — zero issues across `15:1–8`.)*

---

## 2. Stage 2 — Source Verification & Itemized Surgical Edits (`18` Edits Across `16` Verses in `3` Chapters)

Every Stage 1 flag was verified directly against `sources/morphhb/wlc/Ezek.xml`, `data/ot/EZK/ch_13..16.json`, `sources/HebrewLexicon/BrownDriverBriggs.xml` (`LexicalIndex.xml`), `sources/LXX-Swete-1930/00-Swete_versification.csv`, `brief_EZK.md`, `glossary_major_prophets.json`, and `EZK 5:13`.

### `ch_13.json` (`2` edits)
1. **`13:14` `ODV`:** `When the city collapses,` → `When it—that very city—collapses,` *(smooths the unintroduced noun while preserving MT’s intentional fem. shift `וְנָפְלָה ... בְּתוֹכָהּ` revealing Jerusalem as the wall).*
2. **`13:19` `ODV`:** `You have profaned my name among my people` → `You have profaned me among my people` *(MT `וַתְּחַלֶּלְנָה אֹתִי` lacks `שֵׁם`; aligns with `OAV`/`OLV`).*

### `ch_14.json` (`2` edits)
3. **`14:9` `ODV`:** `it is I, Yahweh, who have allowed that prophet to be deceived;` → `I, Yahweh, myself have enticed that prophet;` *(removes theological softening; restores active Piel 1cs `אֲנִי יְהוָה פִּתֵּיתִי` while avoiding ESV echo).*
4. **`14:16` `ODV`:** `they could save neither their sons nor their daughters.` → `they could save neither sons nor daughters.` *(MT `אִם־בָּנִים וְאִם־בָּנוֹת` carries no possessive suffixes; aligns with `14:16` `OAV`/`OLV` and `14:18, 20` `ODV`).*

### `ch_15.json` (`0` edits)
- Zero snags in Stage 1 or Stage 2; certified as-is.

### `ch_16.json` (`14` edits across `12` verses)
5. **`16:7` `ODV`:** `and your hair grew long—` → `and your hair grew in—` *(restores MT `וּשְׂעָרֵךְ צִמֵּחַ`, Piel `צָמַח` = sprouted/grew in at puberty; removes Victorian euphemism).*
6. **`16:17` `ODV`:** `melted it down into male idol figures,` → `used it to make male idol figures,` *(MT `וַתַּעֲשִׂי־לָךְ צַלְמֵי זָכָר` does not specify smelting).*
7. **`16:21` `OAV`:** `causing them to-pass-through to them?` → `causing them to-pass-through to them [the idols]?` *(disambiguates triple `"them"` in `OAV` while retaining literal MT `לָהֶם`).*
8. **`16:21` `OLV`:** `causing them to pass through the fire to them?` → `causing them to pass through the fire to those idols?` *(matches `16:20` `OLV` `"to those images"` and `16:21` `ODV` `"for those idols"`).*
9. **`16:30` `OLV`:** `How feverish and sick is your heart,` → `How feeble is your heart,` *(BDB `a.dw.aa` `H535` `אָמַל` = `"be weak, languish"`, single adj., not `"feverish"` doublet).*
10. **`16:30` `ODV`:** `How utterly sick and feverish is your heart,` → `How utterly weak your heart has grown,` *(aligns with BDB `H535`; clean-room phrasing free of ESV/KJV/NIV echoes).*
11. **`16:39` `ODV`:** `tear down your vaulted shrines` → `tear down your vaulted shrine` *(MT `גַבֵּךְ` is singular, matching `16:24, 31, 39` `OAV`/`OLV` and `16:24, 31` `ODV`).*
12. **`16:41` `ODV`:** `while many other nations look on.` → `while many women look on.` *(restores MT courtroom allegory `לְעֵינֵי נָשִׁים רַבּוֹת`, matching `16:45–46`).*
13. **`16:42` `OLV`:** `Then I will exhaust my fury against you,` → `Then I will settle my fury upon you,` *(distinguishes Hiphil `נוּחַ` `H5117` from `כָּלָה` `"spend/exhaust"` at `13:15`; harmonizes exactly with `EZK 5:13` `OLV`).*
14. **`16:45` `ODV`:** `despising your husband and your children—` → `who despised her husband and her children—` *(fixes genuine 2fs/3fs pronoun bug: MT `גֹּעֶלֶת אִישָׁהּ וּבָנֶיהָ` has 3fs suffixes referring to the mother).*
15. **`16:46` `ODV`:** `who lived with her surrounding towns` → `living with her surrounding towns` *(matches parallel fs active participle `הַיּוֹשֶׁבֶת` for both Samaria and Sodom).*
16. **`16:47` `ODV`:** `you quickly surpassed them in corruption` → `you surpassed them in corruption` *(removes redundant `"quickly"` after `"as if that were far too small a thing"` for `כִּמְעַט קָט`).*
17. **`16:54` `ODV`:** `providing them with bitter comfort by your own downfall.` → `providing them with bitter comfort.` *(removes overly narrow gloss `"by your own downfall"`; MT `בְּנַחֲמֵךְ אֹתָן` reflects both `vv. 51–52` and equal restoration in `v. 53`).*
18. **`16:61` `OAV`:** `the older [greater] than you along-with the younger [smaller] than you—` → `those older [greater] than you along-with those younger [smaller] than you—` *(renders MT plural adjectives `הַגְּדֹלוֹת` / `הַקְּטַנּוֹת` cleanly).*

### Verified Non-Errors Retained Intentionally
- **`13:11` `OAV` (`has-come`):** Accurate prophetic perfect (`הָיָה גֶּשֶׁם שׁוֹטֵף`).
- **`13:18` `OAV` (`joints of my hands [every wrist]`):** Exact MT `יָדַי` (documented in `exegetical_note`).
- **`13:20` `OAV` (`there` / `—even lives—`):** Exact MT `שָׁם` and repeated `אֶת נְפָשִׁים`.
- **`14:8` `OAV` (`make him appalled [desolate]`):** Exact WLC pointing `וַהֲשִׂמֹתִיהוּ` (`H8074`).
- **`16:52` `OAV` (`your sister` vs. `your sisters`):** Exact MT collective sg. `לַאֲחוֹתֵךְ` balanced by pl. `אַחְיוֹתֵךְ`.

---

## 3. Quantitative, Pass 2A Preservation & Hygiene Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Total verses / poetry split | `117` (`117` prose / `0` poetic) | `117` (`117` prose / `0` poetic) | PASS |
| `YHWH` / `Yahweh` (`H3068` + `H3069`) | `51` / `51` / `51` | `51` / `51` / `51` | PASS |
| `H136 + H3069` compounds | `30` / `30` / `30` | `30` `Lord YHWH` / `30` `Lord Yahweh` / `30` `Sovereign Yahweh` | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `6` / `6` / `6` | `6` `son of man` (`OAV`/`OLV`) / `6` `mortal` (`ODV`) | PASS |
| All-caps `LORD` | `0` | `0` | PASS |
| Ketiv/Qere (`v/p`) | `14v / 20p` | `14v / 20p` | PASS |
| Pass 2A `exegetical_note` edits (`7` edits) | `10/10` checks intact | `10/10` OK | PASS |
| ASCII quotes / `[...]` in `OLV`/`ODV` / archaicisms / doubled words / stray markdown | `0` | `0` | PASS |
| Balanced curly quotes (`OAV`/`OLV`/`ODV`/`NOTE`) | `[]` on all `4` chapters | `[]` on all `4` chapters | PASS |
| NFC Greek & bare OXIA (`data` + `exegetical_note`) | `100%` NFC, `0` bare OXIA | `0` issues | PASS |
| `auditor_model` stamp | Exact Pass 3 string on `ch_13`–`ch_16` | `stamp_ok=True` on all `4` chapters | PASS |

---

## 4. Final Post-Stamp Tool Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `EZK 13`: `([], [])`, `stamp_ok=True`, `quotes={'OAV': [], 'OLV': [], 'ODV': [], 'NOTE': []}`
  - `EZK 14`: `([], [])`, `stamp_ok=True`, `quotes={'OAV': [], 'OLV': [], 'ODV': [], 'NOTE': []}`
  - `EZK 15`: `([], [])`, `stamp_ok=True`, `quotes={'OAV': [], 'OLV': [], 'ODV': [], 'NOTE': []}`
  - `EZK 16`: `([], [])`, `stamp_ok=True`, `quotes={'OAV': [], 'OLV': [], 'ODV': [], 'NOTE': []}`
- **`verify_major_prophets.py EZK` (filtered to `ch 13..16`):** **`0` errors, `0` warnings, `0` info flags** (`Filtered hits for EZK 13..16: 0`).
