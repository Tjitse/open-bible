# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 29–31

**Batch:** `B8` (`ch 29–31`, `84` prose verses, `1,305` WLC tokens)  
**Auditor Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Translator Model (Source):** `Gemini Neon (XHigh)`  
**Audit Method:** Strict Two-Stage Blind Back-Translation (`Stage 1` English-only review of `analytical`, `literary`, `dynamic` prior to loading any Hebrew/LXX/notes; `Stage 2` full source verification against `data/ot/2CH/ch_29..31.json`, `brief_2CH.md`, `glossary_historical.json`, and `export_bible.audit_ot_chapter`).  
**Outcome:** **PASS** — `7` surgical edits across `8` tier fields applied (`2` in ch. 29, `4` in ch. 30, `2` in ch. 31), plus `auditor_model` stamp on all 3 chapters. `export_bible.audit_ot_chapter` returns `([], [])` on all 3 chapters.

---

## 1. Stage 1 — Blind Back-Translation Summary

All 84 verses across `OAV`, `OLV`, and `ODV` were extracted and read strictly without inspecting MT Hebrew, Swete LXX, or exegetical notes:

- **Hezekiah’s speech to the Levites (`29:5–11`):** Coherent, rhetorically balanced, and cleanly back-translatable across `OLV` and `ODV` (consecration call → indictment of ancestral unfaithfulness → judgment consequences → covenant resolve → Levitical vocation exhortation). Flagged `29:11` (`burners-of-incense`) and `29:16` (`inner sanctuary` vs `inner part`) for source check.
- **Temple cleansing & rededication (`29:12–36`):** Clear narrative flow and ceremonial chronology (days 1, 8, 16). Flagged `29:32–33` (`bulls` vs `cattle` for `בָּקָר`), `29:34` (`more priests`), and `29:16` / `30:14` (`Brook Kidron` vs `Kidron Valley` — confirmed `Brook Kidron` is consistent with `OLV` `2CH 15:16`, so retained).
- **Hezekiah’s Passover letter & intercessory prayer (`30:6–9, 18–19`):** Back-translates accurately to the reciprocal `return` call, covenant mercy formula, and heartfelt plea for pardon despite ceremonial irregularity. Flagged `30:16` `OLV` (compression/loss of `according to their ordinance`), `30:18` `ODV` (`Many` vs `majority`), `30:22` `ODV` (`praising` vs `giving thanks` + `warmly and encouragingly`), and `30:24` `OLV` (interpolated `for offerings`).
- **Idol purge & Levitical provisions (`31:1–21`):** Crisp administrative clarity. Flagged `31:15` `OLV`/`ODV` (`their fellow priests` — potential referent narrowing against Levitical oversight in `31:14, 19`) and `31:21` `ODV` (`commandments`, plural vs singular — retained as natural collective English matching Swete `προστάγμασιν`).

---

## 2. Stage 2 — Quantitative, Lock & Hygiene Verification

| Check | `ch 29` | `ch 30` | `ch 31` | Status |
|---|---:|---:|---:|---|
| Verses (prose, `is_poetry: false`) | `36/36` | `27/27` | `21/21` | **PASS** (`84/84`) |
| Embedded `\n` characters | `0` | `0` | `0` | **PASS** |
| `H3068` (`YHWH` / `Yahweh`, `0` `LORD`) | `27` | `19` | `11` | **PASS** (exact per-verse parity) |
| `H430` (`God`) | `5` | `11` | `6` | **PASS** |
| `H136` (`ʾădōnāy`) | `0` | `0` | `0` | **PASS** |
| Swete `LXX-B` coverage | `36/36` | `27/27` | `21/21` | **PASS** (`84/84`) |
| Masoretic *Ketiv/Qere* (follow *Qere*, cite both) | `4/4` (`vv. 8, 13, 14, 28`) | `0/0` | `2/2` (`vv. 12, 13`) | **PASS** (`6/6`) |
| `4Q118` / DSS citations | `vv. 1–3` ONLY | `0` | `0` | **PASS** (`0` outside `29:1–3`) |
| Curly quote balance (chapter/speech-level) | Balanced | Balanced | Balanced | **PASS** (`0` ASCII quotes) |
| `OLV`/`ODV` forbidden items (`behold`, `shall`, contractions, single `[...]`) | `0` | `0` | `0` | **PASS** |
| Doubled words / stray `*` or `_` / double spaces | `0` | `0` | `0` | **PASS** |
| Public note hygiene (no internal filenames, XML/OSHB tags, `WLC`, `OAV`/`OLV`/`ODV`, `locked`, `primary tiers`, `Overrides`) | Clean | Clean | Clean | **PASS** |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |

### Specific Lexical & Apparatus Locks Verified
- **`29:23` (`H8163` `שָׂעִיר`):** Literal `male goats` across all 3 tiers (`0` *goat-demons* / *satyrs*).
- **`29:21, 22, 32` (`H352` `אַיִל`):** `rams` across all 3 tiers.
- **`29:25` (`H5035` `נֶבֶל`):** `harps` across all 3 tiers.
- **`29:29` (`H3766` `כָּרַע`):** `knelt down` across all 3 tiers.
- **`29:33; 30:24` (`H6629` `צֹאן`):** `sheep and goats` across all 3 tiers.
- **`30:26`:** `days` (`since the days of Solomon` / `from [the] days of Solomon`) across all 3 tiers.
- **`30:3` (`לְמַ דַּי` / `לְמַדַּי`) & `31:1` notes:** Both intact and accurate (`30:3` explains both single-word Codex Leningradensis `לְמַדַּי` and split `לְמַ` + `דַּי`; `31:1` explains the minor punctuation variation on `יִשְׂרָאֵל`).
- **`OLV` `Brook Kidron` (`29:16; 30:14`):** Confirmed consistent with `OLV` `2CH 15:16`; retained unchanged.

*(Multi-verse speeches opening at `29:5`, `29:18`, `30:6`, `30:18` and closing at `29:11`, `29:19`, `30:9`, `30:19` balance curly double quotes across each speech and across the full chapter.)*

---

## 3. Itemized Surgical Edits Applied

| Ref | Tier | Before | After | Reason |
|---|---|---|---|---|
| **`29:16`** | `ODV` | `entered the inner sanctuary of the temple of Yahweh` | `entered the interior of the temple of Yahweh` | MT `לִפְנִימָה` (`H6441`, interior) refers to entering the main hall (`הֵיכָל`), not exclusively the Most Holy Place; preserves the `inner sanctuary` lock for `דְּבִיר` (`H1687`). |
| **`29:33`** | `OLV` | `six hundred bulls and three thousand sheep and goats.` | `six hundred cattle and three thousand sheep and goats.` | MT uses collective `בָּקָר` (`H1241`, not `פָרִים`); unlike burnt offerings (`29:32`; Lev 1:3), peace/consecrated offerings allow male or female (Lev 3:1). Aligns with `OAV` and `ODV`. |
| **`30:16`** | `OLV` | `They took their accustomed posts according to the Law of Moses the man of God.` | `They took their appointed posts according to their ordinance, as set forth in the Law of Moses the man of God.` | Restores omitted `כְּמִשְׁפָּטָם` (*according to their ordinance*, cf. Swete `κατὰ τὸ κρίμα αὐτῶν`) rather than flattening it into `accustomed`. |
| **`30:18`** | `ODV` | `Many of the people—especially from Ephraim` | `Most of the people—especially from Ephraim` | Restores full lexical weight of `מַרְבִּית הָעָם` (*a majority of the people*, `H4768`), matching `OAV`/`OLV`. |
| **`30:22`** | `ODV` | `spoke warmly and encouragingly to all the Levites ... offering fellowship sacrifices and praising Yahweh` | `spoke with warm encouragement to all the Levites ... offering fellowship sacrifices and giving thanks to Yahweh` | Preserves lexical distinction between `יָדָה` Hithpael (`H3034`, giving thanks/confessing) and `הָלַל` (`H1984`, praising, v. 21), and trims a slight commercial echo. |
| **`30:24`** | `OLV` | `gave the assembly one thousand bulls and seven thousand sheep and goats for offerings, and the officials gave the assembly` | `contributed to the assembly one thousand bulls and seven thousand sheep and goats, and the officials contributed to the assembly` | Reflects cultic Hiphil `הֵרִים` (`H7311`, set apart as a sacred contribution) and removes the ungrounded interpolation `for offerings`. |
| **`31:15`** | `OLV` | `distributing portions to their fellow priests by divisions` | `distributing portions to their brothers by divisions` | Fixes referent narrowing of `לַאֲחֵיהֶם`: Kore is a Levite (`31:14`), and regional distribution covers both priests and enrolled Levites (`31:19`). Matches `29:34` `OLV`. |
| **`31:15`** | `ODV` | `who distributed the portions to their fellow priests by divisions` | `who distributed the portions to their kinsmen by divisions` | Same referent-narrowing fix for `לַאֲחֵיהֶם` (`31:14, 19`). |

---

## 4. Files Modified

- `json/ot/2CH/ch_29.json` (`2` text edits + `auditor_model` stamp)
- `json/ot/2CH/ch_30.json` (`4` text edits + `auditor_model` stamp)
- `json/ot/2CH/ch_31.json` (`2` text edits + `auditor_model` stamp)
- `audit/OT_2CH_29_31_pass3.md` (this report)
