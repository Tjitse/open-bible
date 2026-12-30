# Pass 2A: Fidelity & Lexical Audit — 2 Samuel 22 (`2SA 22`)

- **Target file:** `json/ot/2SA/ch_22.json`
- **Source file:** `data\ot\2SA\ch_22.json` (`51` verses, `382` WLC tokens, `51/51` Swete LXX `B` aligned)
- **Parallel cross-check:** `data\ot\PSA\ch_18.json` (all 40+ Psalm 18 notes verified verbatim against MT!)
- **Translator model:** `Gemini Neon (XHigh)` | **`auditor_model`:** `""` (left blank for Pass 3)
- **Verdict:** **PASS (post-edit)** — `audit_ot_chapter('2SA', 22, src, tr)` = `([], [])`, `112` poetic lines exact across all 3 tiers (`OAV`, `OLV`, `ODV`), zero hygiene/typography errors.

---

## 1. Quantitative & Hard-Lock Verification

| Check | Result |
|---|---|
| Verse count / prose vs. poetry | `51` vv total: `22:1` prose (`is_poetry: false`, `0` `\n`); `22:2–51` = `50` poetic vv (`is_poetry: true`) |
| Exact poetic line counts (vs. `brief_2SA.md`) | **`OAV`: `112` / `OLV`: `112` / `ODV`: `112`** (`4` lines: vv. `3, 7, 16`; `3` lines: vv. `8, 9, 31, 44, 49, 51`; `2` lines: remaining `41` vv; `0` monocola) |
| Divine Name `H3068` (`יְהוָה`) | **`18/18` per-verse exact match** (`1 [2×], 2, 4, 7, 14, 16, 19, 21, 22, 25, 29 [2×], 31, 32, 42, 47, 50`): `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`), `0` all-caps `LORD` |
| `H3069` / `H136` / `H3050` / `H6879` | `0` / `0` / `0` / `0` (`22:31` `צְרוּפָה` verified `H6884` ‘refined’) |
| `H430` (`אֱלֹהִים`) / `H410` (`אֵל`) / `H5945` (`עֶלְיוֹן`) | `6` (`3, 7, 22, 30, 32, 47`) / `4` (`31, 32, 33, 48`) / `1` (`14`) |
| **`22:6` `H7585` (`שְׁאוֹל`) HARD LOCK** | **`Sheol`** in `OAV`, `OLV`, AND `ODV`; `0` `hell` / `grave` |
| Masoretic *Ketiv/Qere* (`6/6`) | All 6 follow *Qere* in main tiers and explicitly document both `Ketiv` and `Qere` in `exegetical_note`: `22:8` (`ותגעש`/`וַיִּתְגָּעַשׁ`), `22:15` (`ויהמם`/`וַיָּהֹם`), `22:23` (`משפטו`/`מִשְׁפָּטָיו`), `22:33` (`דרכו`/`דַּרְכִּי`), `22:34` (`רגליו`/`רַגְלַי`), `22:51` (`מגדיל`/`מִגְדּוֹל`) |
| Qumran / DSS Bounds (`4Q51` `4QSamᵃ`) | Extant bounds respected (`22:17, 19, 21, 24, 26–28, 30–31, 33–51`); lacunae explicitly marked where noted (`22:1–16, 18, 20, 22–23, 25, 29, 32`); **`0` `4Q52`/`4QSamᵇ`, `4Q53`, `1Q7`** |
| `2SA 22` vs. `PSA 18` Non-Harmonization | Verified across all major divergences (`22:3, 5, 8, 11, 12, 13, 14, 15, 16, 20, 21, 23, 24, 25, 26, 27, 28, 29, 30, 32, 33, 35, 36, 37, 38, 39*, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49*, 50, 51`). *Minor `22:39` and `22:49` bleed fixed below.* |
| `Token #N` note citations | `11/11` verified against `data/ot/2SA/ch_22.json` (`22:2, 6, 9, 13, 23, 26, 34, 36, 39, 41, 51`) |
| Typography & public note hygiene | `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` doubled adjacent words, `0` internal filenames/raw tags/`CHAPTER 22 AUDIT`/`CHARTER`/`GLOSSARY`, 100% balanced curly double quotes (`1`/`1` opening v. 2, closing v. 51) and single curly quotes (`0` balance errors) |

---

## 2. Itemized Surgical Edits Applied (`13` replacements across `11` verses)

### A. Translation Fidelity & Non-Harmonization Fixes
1. **`22:1` (`OLV`):** `these words of song` → `the words of this song` — restores feminine demonstrative `הַזֹּאת` modifying `הַשִּׁירָה` rather than masculine `דִּבְרֵי`.
2. **`22:3` (`OLV`):** `and the victorious horn of my salvation,` → `and the horn of my salvation,` — removes unattested modifier `victorious` on bare construct `קֶרֶן יִשְׁעִי`.
3. **`22:3` (`OLV` & `ODV`):** `my savior, who rescues me from violence.` → `my savior—you rescue me from violence.` (`OLV`); `my rescuer who frees me from violent foes.` → `my rescuer—you free me from violence.` (`ODV`) — preserves the Hebrew shift to 2ms direct address (`תֹּשִׁעֵנִי`) and glossary lock `H2555` (`violence`) in `ODV`.
4. **`22:4` (`OLV`):** `worthy of all praise,` → `worthy of praise,` — trims unattested `all` on `מְהֻלָּל`.
5. **`22:6` (`OLV`):** `the traps of death lay waiting before my path.` → `the traps of death confronted me on my path.` — aligns static `lay waiting` with active Piel `קִדְּמֻנִי` (cf. Swete LXX `προέφθασάν με`).
6. **`22:18` (`OLV`):** `for they overpowered me.` → `for they were too strong for me.` — preserves comparative state `כִּי אָמְצוּ מִמֶּנִּי`.
7. **`22:23` (`OLV`):** `For all his ordinances stood continually before me,` → `For all his judgments stood before me,` — aligns with glossary `H4941` (`judgment`) and trims unattested `continually`.
8. **`22:38` (`OLV`):** `never turning back until they were spent.` → `never turning back until they were consumed.` — faithfully renders `עַד־כַּלּוֹתָם` (destruction/completion, not mere fatigue).
9. **`22:39` (`OAV`, `OLV`, `ODV`):**
   - `OAV`: `so they could not rise,` → `and they did not rise,`
   - `OLV`: `unable to rise again;` → `never to rise again;`
   - `ODV`: `so they could not get up;` → `and they never got back up;`
   - Eliminates `PSA 18:39` harmonization (`וְלֹא־יֻכְלוּ קוּם`, “could not rise”); `2SA 22:39` MT reads bare `וְלֹא יְקוּמוּן` (`and they do/did not rise`).
10. **`22:49` (`OAV`):** `yea, above those-rising-against-me` → `and above those-rising-against-me` — replaces KJV archaism / `PSA 18:49` `אַף` echo with bare `2SA 22:49` conjunction `וּמִקָּמַי`.

### B. Public Exegetical Note Hygiene & Clarity Fixes
11. **`22:1` (`exegetical_note`):** `CHAPTER 22 AUDIT & VERIFIED QUMRAN BOUNDS:` → `TEXTUAL & POETIC SUMMARY:` (and trimmed internal `locked` / `hard lock` phrasing).
12. **`22:5` (`exegetical_note`):** Removed internal `GLOSSARY LOCK:` label.
13. **`22:6` (`exegetical_note`):** `SHEOL HARD LOCK (CHARTER §5.1 / GLOSSARY H7585):` → `SHEOL (H7585):`; fixed redundant `hunter’s hunting-cords` → `a hunter’s cords`.
14. **`22:34` (`exegetical_note`):** `POETIC בָּמָה LOCK (GLOSSARY H1116):` → `POETIC בָּמָה (H1116):`.
15. **`22:50` (`exegetical_note`):** Clarified `—omitting Κύριε` → `—Paul omitting Κύριε`.
16. **`22:51` (`exegetical_note`):** `CRITICAL OSHB HOMOGRAPH OVERRIDE & GLOSSARY LOCKS:` → `CRITICAL OSHB HOMOGRAPH OVERRIDE & KEY TERMS:` (and removed internal `locked` labels).

---

## 3. Verification Output

```text
([], [])
lines: {'analytical': 112, 'literary': 112, 'dynamic': 112}
auditor_model: ''
ERRORS: []
poetic_vv: 50
H3068 total: 18
H3069 total: 0
KQ total: 6
Sheol v6 OK: True
```
