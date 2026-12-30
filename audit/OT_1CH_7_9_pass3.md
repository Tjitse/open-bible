# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 7–9

**Audit Type:** Two-Stage Blind Back-Translation Audit & Final Stamp (Charter v2.0)  
**Scope:** `1CH 7` (`40` vv / `426` WLC tokens), `1CH 8` (`40` vv / `301` tokens), `1CH 9` (`44` vv / `491` tokens) — **`124` prose verses / `1,218` WLC tokens**  
**Files Audited & Stamped:**
- `json/ot/1CH/ch_07.json`
- `json/ot/1CH/ch_08.json`
- `json/ot/1CH/ch_09.json`

**Applied `auditor_model` Stamp (all 3 chapters):**  
`Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`

---

## 1. Stage 1 — Blind Back-Translation Findings (English Tiers Only)

All 124 verses across `OAV`, `OLV`, and `ODV` were extracted and inspected prior to reading `data\ot\1CH\ch_07..09.json`, `brief_1CH.md`, or `exegetical_note` fields. Items flagged blindly for Stage 2 source verification:

1. **Voice / root consistency in `8:6–7`:** `OAV` used active `"exiled them"`, `OLV` used `"carried into exile"` / `"carried them into exile"`, while `ODV` softened both to `"relocated"`.
2. **Verb-tense shift in `8:38` & `9:44` (`OLV`):** `"Azel had six sons, and these are their names:"` shifted past → present within a single sentence (whereas `OAV` and `ODV` maintained past tense `"were"`).
3. **Unmarked addition in `9:2` (`OLV`):** `"the first to dwell again in their possessions"` introduced `"again"` (absent from literal `OAV` `"first inhabitants"`).
4. **Dangling elliptical clause in `9:27` (`OAV`):** `"and they [were] over the key, and morning by morning."` read syntactically incomplete without supplied verbal force.
5. **Verified non-errors (checked and retained):**
   - Count summaries in `ODV` (`7:8` `"nine"`, `7:10` `"seven"`, `8:1` `"five"`, `8:10` `"seven"`, `8:38`/`9:44` `"six"`).
   - Apparent doublets/orthographic shifts across parallels (`7:20–21` Shuthelah/Tahath; `7:32` Shomer vs. `7:34` Shemer; `7:32` Hotham vs. `7:35` Helem; `8:3`/`8:5` Gera; `8:29` unnamed father vs. `9:35` Jeiel; `8:30–31` 8 sons vs. `9:36–37` 10 sons incl. Ner & Mikloth; `8:32` Shimeah vs. `9:38` Shimeam; `8:35` Tarea + Ahaz vs. `9:41` Tahrea; `8:36` Jehoaddah vs. `9:42` Jarah; `8:37` Raphah vs. `9:43` Rephaiah; `9:8` Ibneiah vs. Ibnijah; `9:40` `Merib-baal` / `Meri-baal` in `OAV`).
   - Compressed/ambiguous MT genealogical syntax in `7:12, 14–16, 21, 25, 35` and `9:17` (`OAV` `"brother [kinsmen]"`).
   - `8:12` `OAV`/`OLV` singular `"its"` on Lod vs. `ODV` `"their"`.
   - `9:1` `OAV` `"and behold"` (literal `וְהִנָּם`; absent from `OLV`/`ODV`).

---

## 2. Stage 2 — Source, Text-Critical & Charter Lock Verification

| Gate / Lock | Ch 7 | Ch 8 | Ch 9 | Total | Status |
|---|---:|---:|---:|---:|---|
| Verses (all `is_poetry: false`, `0` `\n`) | `40` | `40` | `44` | **`124`** | PASS |
| WLC/OSHB Tokens | `426` | `301` | `491` | **`1,218`** | PASS |
| `H3068` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` `LORD`) | `0` | `0` | `3` (`9:19, 20, 23`) | **`3`** | PASS |
| `H430` (`God`) | `0` | `0` | `4` (`9:11, 13, 26, 27`) | **`4`** | PASS |
| `H136` / `H3069` / `H3050` | `0` | `0` | `0` | **`0`** | PASS |
| Swete `LXX-B` Alignment (`has_lxx_text`) | `40/40` | `40/40` | `44/44` | **`124/124`** | PASS |
| Masoretic *Ketiv/Qere* (vv/pairs, Qere followed, both in note) | `4/5` (`7:1, 10, 31, 34×2`) | `1/1` (`8:25`) | `3/3` (`9:4, 33, 35`) | **`8/9`** | PASS |
| Short vv (`<= 4` tok) strictly inside `[0.85, 4.20]` | `1` (`7:27`) | `14` | `1` (`9:37`) | **`16`** (`0` OOB) | PASS |
| Qumran / DSS Citations | `0` | `0` | `0` | **`0`** | PASS |
| Straight ASCII quotes / unbalanced curly quotes / stray `*`/`_`/`\`` | `0` | `0` | `0` | **`0`** | PASS |
| `OLV`/`ODV` single `[...]`, `behold`, `shall`, contractions, double words | `0` | `0` | `0` | **`0`** | PASS |
| Internal filenames / meta-language / raw OSHB morph tags in notes | `0` | `0` | `0` | **`0`** | PASS |

*(Note: Strong’s numbers `H####` in `exegetical_note` match the established `1CH` apparatus convention confirmed in `ch_01.json` and `ch_06.json`; programmatic cross-check verified every `H####` cited across all 124 notes matches actual verse tokens or explicitly cross-referenced adjacent verses `7:12`, `7:38`, and `9:22` `H7200/H7203`.)*

### Specific Theological & Textual Locks Verified
- **`7:34` double K/Q:** Follows both *Qere* forms (`וְרָהְגָּה`, `וְחֻבָּה`); documents both *Ketiv* forms (`ורוהגה`, `יחבה`) in `exegetical_note`.
- **`7:40` plural `רָאשֵׁי הַנְּשִׂיאִים`:** `OAV` `"heads of the chieftains [princes]"`, `OLV` `"chiefs of the princes"`, `ODV` `"top tribal leaders"`.
- **`8:7` `הֶגְלָם` finite verb:** `OAV` `"he exiled them"`, `OLV` `"it was he who carried them into exile"`, `ODV` updated to `"carried them into exile"` (not proper name *"Heglam"*).
- **`8:12` `Benjaminite` & `וּבְנֹתֶיהָ`:** `OAV`/`OLV` retain singular `"its"` (matching Lod); `exegetical_note` explicitly notes Benjaminite towns and MT `Shemed` vs. Swete `Σήμηρ`.
- **`8:32; 9:38` `וְאַף`:** Genuine emphatic particle (`H637`), rendered `"And indeed"` (`OAV`) / `"also"` (`OLV`).
- **`9:1` `בְּמַעֲלָם`:** Locked `"unfaithfulness"` across all three tiers (`OAV`, `OLV`, `ODV`); links directly to `2:7`, `5:25`, `10:13`.
- **`9:4` word-split K/Q:** Follows 2-word *Qere* `בָּנִי מִן` (*Bani, from [the sons of Perez]*); documents 1-word *Ketiv* `בנימן` (*Benjamin*) in `exegetical_note`.
- **`9:33` K/Q:** Follows *Qere* `פְּטוּרִים` (*exempt*); documents *Ketiv* `פטירים` in `exegetical_note`.
- **`9:35` K/Q:** Follows *Qere* `יְעִיאֵל` (*Jeiel*); documents *Ketiv* `יעואל` (*Jeuel*) in `exegetical_note`.

---

## 3. Itemized Surgical Edits Applied (`6` Verse Edits + `3` Stamps)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| **`8:6`** | `ODV` | `...before they were relocated to Manahath:` | `...before they were carried into exile to Manahath:` | Restores lexical force of `וַיַּגְלוּם` (`גָּלָה` H1540 Hiphil) and harmonizes with `8:7` and `9:1`. |
| **`8:7`** | `ODV` | `It was Gera who relocated them, and he became...` | `It was Gera who carried them into exile, and he became...` | Enforces exact `הֶגְלָם` finite-verb lock (*carried them into exile*) across `OLV` and `ODV`. |
| **`8:38`** | `OLV` | `Azel had six sons, and these are their names:` | `Azel had six sons, and these were their names:` | Resolves past/present tense clash within one sentence; aligns with `OAV`/`ODV` narrative past. |
| **`9:2`** | `OLV` | `Now the first to dwell again in their possessions...` | `Now the first to dwell in their possessions...` | Removes unbracketed interpretive addition `"again"` absent from MT `הַיּוֹשְׁבִים הָרִאשֹׁנִים` (`ODV` retains dynamic `"resettle"`). |
| **`9:27`** | `OAV` | `...over the key, and morning by morning.` | `...over the key, and [to open it] morning by morning.` | Supplies elliptical verbal phrase in `OAV` brackets for `וְלַבֹּקֶר לַבֹּקֶר` following `מַפְתֵּחַ`. |
| **`9:44`** | `OLV` | `Azel had six sons, and these are their names:` | `Azel had six sons, and these were their names:` | Identical past/present tense fix as parallel `8:38`. |

---

## 4. Final Automated Gate Verification (`export_bible.audit_ot_chapter`)

```text
1CH ch_07: errs=[], warns=[], stamp_ok=True, vv=40, poetry=0, nl=0, LORD=0, ascii_q=0, olv_odv_brk=0, short_oob=[]
1CH ch_08: errs=[], warns=[], stamp_ok=True, vv=40, poetry=0, nl=0, LORD=0, ascii_q=0, olv_odv_brk=0, short_oob=[]
1CH ch_09: errs=[], warns=[], stamp_ok=True, vv=44, poetry=0, nl=0, LORD=0, ascii_q=0, olv_odv_brk=0, short_oob=[]
ALL_OK: True
```

**Final Verdict:** **PASS & STAMPED** (`1CH 7–9` cleared for export).
