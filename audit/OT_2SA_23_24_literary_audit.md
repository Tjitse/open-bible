# Pass 2B Literary, Register & Clean-Room Audit Report — 2 Samuel (`2SA`) 23–24

- **Scope:** `json/ot/2SA/ch_23.json` (`39` vv) and `ch_24.json` (`25` vv) — `64` verses total (closing chapters of **2 Samuel**).
- **Status:** Complete — **`0` errors, `0` warnings** via `export_bible.audit_ot_chapter`. `auditor_model` preserved as `""` (Pass 3 stamps).
- **Total surgical edits:** `35` (`23` in `ch_23.json`, `12` in `ch_24.json`).

---

## 1. Critical Finding Resolved

- **`24:17` (`OLV`):** Eliminated the sole prohibited `behold` (`1 → 0`) by recasting `“Behold, I have sinned, and I have done wickedly.”` → `“See, I myself have sinned, and I myself have acted wickedly.”` (preserving `הִנֵּה` deictic punch and doubled emphatic `אָנֹכִי` while staying cleanly separated from `ODV` `“Look, I am the one who has sinned…”`).

---

## 2. Hard-Lock & Mechanical Verification Table

| Check | `ch_23` | `ch_24` | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** |
| `H3068` (`OAV` `YHWH` / `OLV`,`ODV` `Yahweh`) | `5 / 5 / 5` | `18 / 18 / 18` | **PASS** (`23×` total, `0` `LORD`) |
| `23:1–7` `is_poetry: true` line counts | `[5, 2, 4, 3, 4, 2, 3]` (`23` lines across all 3 tiers) | N/A (`0` poetic vv) | **PASS** |
| Prose `is_poetry: false` & `0` `\n` | `23:8–39` | `24:1–25` | **PASS** |
| Masoretic `Ketiv/Qere` (*Qere* in main tiers; both cited in note) | `8` vv / `12` pairs | `4` vv / `4` pairs | **PASS** |
| `OLV` `behold` / contractions / single `[...]` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| `ODV` `shall` / contractions / single `[...]` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| ASCII quotes / unbalanced curly quotes / stray `*` or `_` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| Doubled adjacent words / internal note leaks / `4Q52` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| Pass 2A locks (`23:5`, `23:17`, `23:20`, `24:1`, `24:14`, `24:24`) | All intact | All intact | **PASS** |

*(Note: `23:1–7` double quotes open in `23:1` and close in `23:7`; inner single quotes open in `23:3` and close in `23:4`; `24:22–23` double quotes open in `24:22` and close in `24:23`. `DJD` references in `23:9, 12` and `24:16` are legitimate scholarly citations.)*

---

## 3. Itemized Surgical Edits — Chapter 23 (`23` edits)

### David’s Last Words (`23:1–7` — Poetic Cadence & Clean-Room Polish)
1. **`23:1` (`OLV`, `ODV`):** Escaped ESV/KJV `"Now these are the last words…"` and `"sweet singer"` echoes; anarthrous Hebrew-poetic `"Oracle of David, son of Jesse, / and oracle of the man raised aloft, / anointed of the God of Jacob, / and favored singer of Israel’s songs:"` (`OLV`); `"These are David’s closing words:"` (`ODV`).
2. **`23:2` (`OLV`, `ODV`):** Highlighted rare poetic noun `מִלָּה` (`H4405`) as `"utterance"` in `OLV` (matching its own note) and tightened `"on my tongue"` in `OLV`/`ODV`.
3. **`23:3` (`OLV`):** Restored exact Hebrew verb correspondence (`אָמַר` → `"has said"`, `דִּבֶּר` → `"has spoken"`) and chiastic foregrounding (`"to me the Rock of Israel has spoken"`); broke ESV `"When one rules justly…"` echo.
4. **`23:4` (`OLV`):** Broke ESV `"he dawns like…"` and KJV `"a morning without clouds"` echoes while retaining locked `light` (`אוֹר`) and `earth` (`אֶרֶץ`): `"shines like morning light as the sun rises, / a morning clear of clouds— / radiance after rain, raising tender grass from the earth.’"`.
5. **`23:5` (`OLV`, `ODV`):** Preserved Pass 2A lock **`securely guarded`** untouched in `ODV` while refreshing `OLV` (`"Does not my house stand thus with God? / For he has set for me an everlasting covenant, / ordered in full and faithfully kept; / for all my deliverance and every desire—will he not make them flourish?"`) and eliminating ESV `"made with me"` in `ODV` (`"established an everlasting covenant for me,"`). *(Final pass replaced `"set in full order"` with `"ordered in full"` to eliminate `"set … set"` echo across lines 2–3.)*
6. **`23:6` (`OLV`):** Restored singular collective `כְּקוֹץ` (`"a thornbush cast aside"`), removed dynamic `"bare"` from formal `OLV`, and broke ESV `"thrown away / cannot be taken"` echo.
7. **`23:7` (`OLV`, `ODV`):** Escaped ESV `"shaft of a spear"` echo in `OLV` (`"a spear’s wooden shaft, / and in fire they will be wholly burned on the spot.”"`) and NIV `"where they lie"` echo in `ODV` (`"and they will be wholly consumed by fire in that very place.”"`).

### The Three, Chief Warriors & Roster of the Thirty (`23:8–39`)
8. **`23:8` (`OLV`):** Tightened `"whom David had"` → `"who served David"` and smoothed verbless chronicle syntax (`"he was Adino the Eznite; he stood against eight hundred slain at one time."`).
9. **`23:9` (`OLV`):** Pluperfect `"who had gathered"`.
10. **`23:10` (`OLV`):** Escaped ESV `"hand grew weary, and his hand clung"` echo with `"until his hand was exhausted and clung fast to the sword; and Yahweh brought about a great victory that day, and the troops turned back after him only to strip the slain."`.
11. **`23:11` (`OLV`):** Replaced unattested `"foraging band"` with `"raiding band"` and tightened `"from before"` → `"before"`.
12. **`23:12` (`OLV`):** Escaped ESV `"took his stand in the middle of the plot"` → `"planted himself in the midst of the plot"`.
13. **`23:13` (`OLV`):** Removed doubled `"at … at"` (`"went down during harvest time to David at the cave of Adullam"`).
14. **`23:15` (`OLV`):** Broke near-verbatim ESV wish echo and aligned `בֹּאר` with `"cistern"` (`"David longed deeply and said, “If only someone would give me a drink of water from the cistern beside Bethlehem’s gate!”"`).
15. **`23:16` (`OLV`):** Harmonized `"cistern"` with v. 15 and tightened `"and carried it and brought it"` → `"and carried it back to David. Yet he refused to drink it, and poured it out to Yahweh."`.
16. **`23:17` (`OLV`):** Followed MT directly without borrowing Chronicles' `"Shall I drink"` verb, breaking ESV echo (`"“Far be it from me, O Yahweh, to do such a thing! Is this the blood of the men who went at the risk of their lives?” So he would not drink it. Such were the deeds of the three mighty warriors."`). **`OAV` lock `[Is this the]` untouched.**
17. **`23:18` (`OLV`):** Escaped ESV `"won a name"` → `"won renown among the Three"`.
18. **`23:19` (`OLV`):** Escaped ESV `"attain to"` → `"yet he did not reach the rank of the Three"`.
19. **`23:20` (`OLV`):** Harmonized `"cistern"` (`הַבֹּאר`) with vv. 15–16 and refreshed `"inside a cistern on a day of snow"`. **Pass 2A lock `son of a valiant man` untouched in `OLV`/`ODV`.**
20. **`23:21` (`OLV`):** Corrected `"imposing stature"` (1 Chr 11:23 `מִדָּה`) to MT-faithful `"striking appearance"` (`מַרְאֶה`).
21. **`23:22` (`OLV`):** Matched v. 18 (`"won renown alongside the three mighty warriors"`).
22. **`23:23` (`OLV`):** Mirrored v. 19 (`"yet he did not reach the rank of the Three"`) and differentiated `"royal guard"` from `ODV` `"personal bodyguard"`.
23. **`23:29` (`OLV`):** Resolved double `"of … of"` → `"from Gibeah of the sons of Benjamin"`.

---

## 4. Itemized Surgical Edits — Chapter 24 (`12` edits)

1. **`24:3` (`OLV`):** Refreshed near-ESV cadence (`"“May Yahweh your God add to the people a hundredfold what they are, while my lord the king watches with his own eyes! Yet why does my lord the king take pleasure in this matter?”"`).
2. **`24:6` (`OLV`):** `"turned around to Sidon"` → `"circled around to Sidon"` (faithful to `סָבִיב`).
3. **`24:9` (`OLV`):** `"sum of the numbering"` → `"tally of the muster"` (consistent with `muster` in vv. 2, 4).
4. **`24:10` (`OLV`):** Refreshed ESV echo (`"“I have sinned deeply in what I have done! Now, O Yahweh, please take away your servant’s iniquity, for I have acted in utter folly.”"`).
5. **`24:11` (`OLV`):** Aligned anterior *Qatal* `"came"` → `"had come"` (matching `OAV`/`ODV` and `exegetical_note`).
6. **`24:12` (`OLV`):** Escaped ESV `"Three things I offer you"` → `"“Three things I set before you; choose one of them, and I will execute it upon you.”"`.
7. **`24:13` (`OLV`):** Escaped near-verbatim ESV `"consider and decide what answer I shall return to him who sent me"` → `"“Now consider closely and decide what reply I shall carry back to the one who sent me.”"`.
8. **`24:16` (`OLV`):** Refreshed ESV cadence (`"When the angel stretched out his hand toward Jerusalem to destroy it, Yahweh relented of the calamity and said to the angel bringing destruction among the people, “Enough! Withdraw your hand now.” And the angel of Yahweh was standing beside the threshing floor of Araunah the Jebusite."`).
9. **`24:17` (`OLV`):** **Eliminated hard `behold` violation (`1 → 0`)**; see §1.
10. **`24:20` (`OLV`):** Tightened `"coming on toward him"` → `"approaching him"`, dropped redundant `"And"`.
11. **`24:21` (`OLV`):** Tightened `"in order to build"` → `"to build"` and aligned `עָצַר` (`"may be held back"`).
12. **`24:25` (`OAV`, `OLV`, `ODV`, `exegetical_note`):** Locked **deliberate canonical bookend inclusio with `2SA 21:14`** (`OAV` `"let-himself-be-entreated"`, `OLV` `"So Yahweh heeded the entreaty for the land, and the plague was held back from Israel."`, `ODV` `"Then Yahweh answered prayer on behalf of the land, and the plague upon Israel came to an end."`; note gloss updated accordingly).

*(Pass 2A locks untouched: `24:1` `anger`, `24:14` `his mercies are great`, `24:24` `at no cost to myself` / `at full price`.)*
