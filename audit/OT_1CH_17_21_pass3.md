# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 17–21

- **Scope:** `1CH 17–21` (`101` prose verses, `1,605` WLC tokens)
- **Method:** Two-Stage Blind Back-Translation Audit (Stage 1 English-only blind reading of `analytical`, `literary`, `dynamic`; Stage 2 source comparison against MT/WLC, `sources/morphhb/wlc/1Chr.xml`, Swete `LXX-B`, parallel `2Sam.xml`, and `brief_1CH.md`)
- **Stamped `auditor_model`:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Post-edit Gate:** `export_bible.audit_ot_chapter` returned `([], [])` on all 5 chapters; `verify_historical.py 1CH` reports `21/29` stamped (0 errors in `ch 17–21`; remaining 8 errors are unstamped `ch 22–29`).

---

## 1. Stage 1 Blind Back-Translation Check (Selected Key Clauses)

- **Nathan’s Oracle (`17:1–15`):** Clean prose narrative; `17:2` masculine singular (`All that [is] in your heart, do`), `17:5` elliptical tabernacle (`from tabernacle [to tabernacle]`), `17:13` `חֶסֶד` (`steadfast love`), `17:14` first-person divine possession (`in my house and in my kingdom forever`).
- **David’s Prayer (`17:16–27`):** Elevated liturgical prose (0 `\n`), `17:16` `YHWH God` / `Yahweh God`, `17:17` royal rank crux (`rank [order] of the man of high-degree` / `exalted rank`), `17:21` person shift preserved (`for himself` → `for yourself`), `17:25` `uncovered [the] ear` / `revealed`, `17:27` declarative blessing (`you have been pleased to bless`). *Flagged:* `17:21` OLV dropped possessive `your` before `people`.
- **Wars & Tallies (`18–20`):** `18:3` Hadadezer/David referent handled (`OAV`/`OLV` neutral, `ODV` disambiguated), `18:6` bracketed `[garrisons]` vs `18:13` unbracketed `garrisons`, `18:10` `Hadoram`, `18:16` `Abimelech` / `Shavsha`, `19:2` `חֶסֶד` (`steadfast-love [kindness]` / `kindness` / `covenant loyalty`), `19:3` MT verb order (`search-out … overthrow … spy-out`), `19:13` Joab’s speech (`Be strong, and let us show-ourselves-strong … may YHWH do the good in his eyes`), `20:5` `Elhanan son of Jair struck-down Lahmi, [the] brother of Goliath the Gittite`, `20:6` `man of stature` / `twenty-four`. *Flagged:* `20:3` ODV added ungrounded adjective `heavy` before `saws`.
- **Census, Plague & Ornan (`21:1–30`):** `21:1` anarthrous adversary vs `Satan`, `21:4–5` unharmonized tallies (`1,100,000` / `470,000`), `21:15` `as he was destroying`, `21:21` `face to the ground`, `21:29` `high place in Gibeon`, `21:30` `seek [inquire of] God`. *Flagged:* `21:12` OLV `will carry back` vs deliberative `should`, `21:20` ODV added `ran` to `hid themselves`, `21:28` ODV `continued to offer` implying pre-altar sacrifice.

---

## 2. Stage 2 Quantitative, Lock & Apparatus Verification

| Chapter | Verses | Tokens | `H3068` | `H430` | `H136` | `is_poetry` / `\n` | False `Sp2fs` | K/Q | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| `1CH 17` | `27` | `408` | `14` | `12` | `0` | `0` / `0` | `17:2, 10` (2ms ✓) | `0` | `([], [])` |
| `1CH 18` | `17` | `243` | `3` | `0` | `0` | `0` / `0` | `0` | `18:10` (`לשאול`/`לִשְׁאָל`, Q ✓) | `([], [])` |
| `1CH 19` | `19` | `319` | `1` | `1` | `0` | `0` / `0` | `0` | `0` | `([], [])` |
| `1CH 20` | `8` | `143` | `0` | `0` | `0` | `0` / `0` | `0` | `20:5` (`יעור`/`יָעִיר`, Q, *Lahmi* ✓) | `([], [])` |
| `1CH 21` | `30` | `492` | `23` | `6` | `0` | `0` / `0` | `21:10, 11, 23` (2ms ✓) | `0` | `([], [])` |
| **Total** | **`101`** | **`1,605`** | **`41`** | **`19`** | **`0`** | **`0` / `0`** | **`5/5` ✓** | **`2/2` ✓** | **All `([], [])`** |

- **Tetragrammaton & Titles:** `OAV` = `41/41` `YHWH`, `OLV`/`ODV` = `41/41` `Yahweh`, `0` all-caps `LORD`, `0` `Adonai`. Verified `2SA 7:18–29` literally contains **`7`** occurrences of `אֲדֹנָי יְהוִה` (`7:18, 19 [2×], 20, 22, 28, 29`), confirming `17:16`’s `exegetical_note` (note `brief_1CH.md` §5.E casually states “six”).
- **Paragraphing & Markers:** `is_paragraph_start` verified on `17:1, 3, 8, 16; 18:1, 9; 19:1, 4, 8, 13, 16; 20:1, 4; 21:1, 8, 9, 13, 16, 18, 27`. Verified `1Chr.17.22` `n="c"` accent note on `עַמְּךָ` and `x-paseq` **after `יִשְׂרָאֵל`** (corrected in note — see below). Verified `1Chr.20.4` `exegesis` word-division note on `אַחֲרֵי כֵן`.
- **Lexical & Text-Critical Locks:** `17:14` (*my house and my kingdom*), `17:13; 19:2` (`חֶסֶד`), `17:17` (`כְּתוֹר הָאָדָם הַמַּעֲלָה`), `19:3` (MT verb order), `20:5` (*Lahmi* + exact `2Sam 21:19` Hebrew comparison), `20:6` (`אִישׁ מִדָּה` = *stature*, not *tribute*; `20:4–5` have *Rephaim*/*Lahmi*, no `מִדָּה`), `20:8` (`אֵל` archaic plural), `21:1` (anarthrous `שָׂטָן` / Swete `διάβολος`), `21:4–5` (Swete `LXX-B` omissions documented), `21:12` (`2Sam 24:13` MT *seven years* verified), `21:15` (*as he was destroying*), `21:21` (*face to the ground*), `21:27` (`נָדָן` `H5084` verified unique in Biblical Hebrew across all WLC XML files), `21:29` (*high place*), `21:30` (`דָּרַשׁ` *seek/inquire of*).
- **Qumran / DSS Bound:** **`0`** Qumran/DSS citations in `1CH 17–21` (compliant with `4Q118` preserving only `2CH 28:27–29:3`).
- **Hygiene & Quotes:** `0` internal filenames, `0` raw XML/OSHB tags, `0` meta-language (`locked`, `primary tiers`, `Overrides`), `0` ASCII quotes, `0` stray `*`/`_`/`\``, `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled words. Chapter-level curly quotes 100% balanced across all 3 tiers (`ch 17`: `5/5`, `ch 18`: `0/0`, `ch 19`: `4/4`, `ch 20`: `0/0`, `ch 21`: `11/11`, `final_d=0`).

---

## 3. Itemized Surgical Edits Applied (`7` Fixes + `5` Stamps)

| Ref | Field | Before | After | Reason |
|---|---|---|---|---|
| `17:16` | `exegetical_note` | `(vv. 17, 26, 27)` | `(vv. 17, 20, 26, 27)` | Complete verse list where `1CH` uses simple `יְהוָה` / `אֱלֹהִים` for `2SA 7:18–29` `אֲדֹנָי יְהוִה` (`2SA 7:22` → `1CH 17:20`). |
| `17:21` | `literary` | `before the people you redeemed from Egypt?` | `before your people, whom you redeemed from Egypt?` | Restore omitted possessive `your` for MT `מִפְּנֵי עַמְּךָ`. |
| `17:22` | `exegetical_note` | `places a paseq vertical divider after לְעָם.` | `places a paseq vertical divider after יִשְׂרָאֵל (before לְךָ).` | **Factual error fix** verified directly against `1Chr.xml`: `<seg type="x-paseq">` follows `יִשְׂרָאֵל`, not `לְעָם`. |
| `20:3` | `dynamic` | `cut them with saws, iron picks, and heavy saws.` | `cut them with a saw, iron picks, and saws.` | Remove unsupported qualifier `heavy`; match MT singular `בַּמְּגֵרָה` + plural `וּבַמְּגֵרוֹת`. |
| `21:12` | `literary` | `what answer I will carry back` | `what answer I should carry back` | Better capture deliberative imperfect `מָה־אָשִׁיב` (matching `ODV` `should`). |
| `21:20` | `dynamic` | `his four sons who were with him ran to hide.` | `his four sons who were with him hid themselves.` | Remove unsupported verb `ran`; match MT participle `מִתְחַבְּאִים`. |
| `21:28` | `dynamic` | `he continued to offer sacrifices there.` | `he offered sacrifices there.` | Match Wayyiqtol `וַיִּזְבַּח שָׁם` without implying ongoing sacrifice prior to the `21:26` altar. |
| `17–21` | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Pass 3 stamp on all 5 chapters. |
