# Pass 2B Audit Report — Ezra (`EZR`) 4–6

**Stage:** Pass 2B (Literary Polish, 3-Tier Register Separation & Clean-Room Originality Audit)  
**Scope:** `EZR 4:1–24`, `EZR 5:1–17`, `EZR 6:1–22` (`63` prose verses, `1,125` WLC/OSHB tokens, `52` Imperial Aramaic verses in `4:8–6:18`)  
**Targets Edited:**
- `json/ot/EZR/ch_04.json` (`23` surgical edits; `auditor_model` left `""`)
- `json/ot/EZR/ch_05.json` (`17` surgical edits; `auditor_model` left `""`)
- `json/ot/EZR/ch_06.json` (`20` surgical edits; `auditor_model` left `""`)

**Total Surgical Edits:** `60` (`OAV` preserved untouched as formal analytical mirror; `OLV` and `ODV` polished for register separation, epistolary/chancery cadence, and clean-room freshness).

---

## 1. Automated Verification Summary

| Gate | Ch. 4 (`24` vv) | Ch. 5 (`17` vv) | Ch. 6 (`22` vv) | Status |
|---|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | PASS |
| `auditor_model` (must remain unstamped) | `""` | `""` | `""` | PASS |
| `H3068` (`OAV` `YHWH` / `OLV`,`ODV` `Yahweh` / `0` `LORD`) | `2` | `0` | `2` | PASS (`4/4`) |
| `H430` (Heb. `God`) | `4` | `0` | `3` | PASS (`7/7`) |
| `H426` (Aram. `God`) | `1` | `12` | `14` | PASS (`27/27`) |
| `H136` | `0` | `0` | `0` | PASS |
| Imperial Aramaic vv (`4:8–6:18`) | `17` | `17` | `18` | PASS (`52/52`) |
| `is_poetry: false` & `0` `\n` | `24/24` | `17/17` | `22/22` | PASS (`63/63`) |
| `Ketiv/Qere` notes (`12` vv / `17` pairs) | `6/6` | `4/4` | `2/2` | PASS |
| `4Q117` bounds (`4:2–6, 4:9–11, 5:17–6:5`) | `0` outside | `0` outside | `0` outside | PASS |
| `OLV`/`ODV` `shall` / `behold` / contractions / single `[...]` | `0` | `0` | `0` | PASS |
| Straight ASCII quotes / stray `*`/`_` / doubled words | `0` | `0` | `0` | PASS |
| Chapter-level curly quote balance (`“ ”` and nested `‘ ’`) | `0 / 0` | `0 / 0` | `0 / 0` | PASS |
| Public note hygiene (zero meta-language, filenames, tags) | `0` hits | `0` hits | `0` hits | PASS |
| Word-to-token ratio (`[0.85, 4.20]`) | `24/24` | `17/17` | `22/22` | PASS |

---

## 2. Key Pass 2B Fixes Applied

### A. Elimination of `shall` in `OLV` (`6` verses / `9` occurrences → `0`)
- **`4:21` `OLV`:** `shall not be rebuilt` → `will not be rebuilt until I issue a further decree.`
- **`6:3` `OLV`:** `its height shall be sixty cubits` → `its height is to be sixty cubits`
- **`6:5` `OLV`:** `You shall put them in the house of God.` → `place them in the house of God.`
- **`6:8` `OLV`:** `what you shall do ... the outlay shall be paid` → `what you are to do ... their outlay is to be paid`
- **`6:11` `OLV`:** `a beam shall be pulled ... he shall be impaled ... his house shall be made` → `a beam is to be torn ... he is to be lifted up and impaled ... his house will be turned into a heap of refuse.`
- **`6:12` `OLV`:** `who shall put out a hand` → `who stretches out a hand`

*(Analytical `OAV` retains `shall` strictly where reflecting Hebrew/Aramaic imperfect/jussive syntax.)*

### B. Clean-Room Freshness (Commercial-Translation Echoes Eliminated)
Major near-verbatim ESV echoes in `OLV` re-crafted directly from MT/Aramaic:
- **`4:3`:** `“You have nothing to do with us in building...` → `“It is not for you and us to share in building a house for our God; we alone will build for Yahweh, the God of Israel, as King Cyrus of Persia has commanded us.”` (`ODV` also tightened.)
- **`4:5`:** Restored Hebrew wordplay (`יוֹעֲצִים`/`עֲצָתָם`) cleanly: `hired counselors against them to undo their counsel`.
- **`4:12`:** `Be it known to the king` → `Let it be made known to the king`; preserved **`have completed`** (`אשכללו`/`שַׁכְלִילוּ` Qere lock) across `OLV`/`ODV`.
- **`4:14`:** Preserved locked Aramaic idiom **`salt of the palace`** across all three tiers (`ODV`: `eat the palace’s salt and cannot stand by while the king is disgraced`).
- **`4:18`–`4:19`:** Re-crafted Artaxerxes’s rescript opening away from ESV phrasing (`read aloud and made plain in my presence`; `a search was conducted; it was discovered... rebellion and sedition have broken out within it`).
- **`5:3`, `5:8`–`5:11`, `5:16`–`5:17`:** Re-crafted Tattenai’s inquiry and Imperial Aramaic letter (`5:17` previously matched ESV nearly word-for-word) into crisp, authentic Achaemenid chancery prose.
- **`6:5`, `6:7`–`6:12`, `6:14`–`6:15`, `6:19`–`6:22`:** Re-crafted Cyrus’s Ecbatana memorandum, Darius’s decree (`6:8, 11–12`), the completion summary (`6:14`), and the resumed Hebrew Passover/Unleavened Bread account (`6:20` previously matched ESV word-for-word; `6:22` preserves the `שִׂמְחָה`/`שִׂמְּחָם` root echo and `4:4` `strengthen their hands` inclusio).

### C. 3-Tier Register Separation
- Eliminated `OAV`=`OLV` exact duplicates (`4:6`, `4:7`, `4:9` structure checked, `4:18`) and reduced high `OAV`/`OLV` and `OLV`/`ODV` overlaps (`4:1, 4:8, 4:10–11, 4:13, 4:15–17, 4:20, 4:22–24; 5:1–2, 5:4–7, 5:12–15; 6:1–2, 6:4, 6:6, 6:13, 6:17`).
- Distinct voices verified across `OAV` (hyper-literal analytical mirror with `[...]` supplied words), `OLV` (dignified, fluent formal prose preserving concrete Semitic imagery and chancery cadence), and `ODV` (vivid, clear contemporary prose free of clunky Hebraisms/Aramaisms).

---

## 3. Pass 2A Locks Verified Preserved
- **`H5013` (`5:1`):** *prophesied* in all 3 tiers.
- **Language-switch notes:** `4:8` (Imperial Aramaic begins, 52 vv) and `6:19` (Hebrew resumes).
- **Aramaic/Persian locks:** `H2942` (*decree/commander*), `H6347` (*governor*), `H6600` (*reply/edict*), `H4430` (*king*), `H1001` (`6:2` *citadel*), `אׇסְפַּרְנָא` (*diligently*), `עֲבַר־נַהֲרָה` (*Beyond the River*).
- **Key apparatus locks:** `4:6` prolepsis (`4:6–23`), `4:14` *salt of the palace*, `5:15` *these vessels* (`אֵל` K/Q), `6:21` Swete LXX note, and all `12/12` K/Q verses (`17` pairs) following *Qere* with both readings cited.
- **Note check:** `5:3` contains `"imperial audit"` in legitimate historical prose (not pipeline meta-language).
