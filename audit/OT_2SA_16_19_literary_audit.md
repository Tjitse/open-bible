# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel (`2SA`) Chapters 16–19

- **Scope:** `2SA 16:1–19:44` (`128` prose verses; `is_poetry: false`, `0` `\n`)
- **Files Audited & Updated:**
  - `json/ot/2SA/ch_16.json` (`23` vv, `18` vv edited)
  - `json/ot/2SA/ch_17.json` (`29` vv, `18` vv edited)
  - `json/ot/2SA/ch_18.json` (`32` vv, `19` vv edited)
  - `json/ot/2SA/ch_19.json` (`44` vv, `28` vv edited)
- **Total Verses Edited:** `83` of `128` verses
- **`auditor_model`:** Preserved as `""` on all 4 chapters (Pass 3 stamps)
- **Official Verification (`export_bible.audit_ot_chapter`):**
  - `ch_16`: `([], [])` — `0 errors, 0 warnings`
  - `ch_17`: `([], [])` — `0 errors, 0 warnings`
  - `ch_18`: `([], [])` — `0 errors, 0 warnings`
  - `ch_19`: `([], [])` — `0 errors, 0 warnings`

---

## 1. Key Pass 2B Fixes Summary

1. **Eliminated all `15` `behold` occurrences in `OLV` (`→ 0`):**
   - `ch_16` (`6×`): `16:1, 16:3, 16:4, 16:5, 16:8, 16:11`
   - `ch_17` (`1×`): `17:9`
   - `ch_18` (`4×`): `18:10, 18:24, 18:26, 18:31`
   - `ch_19` (`4×`): `19:2, 19:9, 19:21, 19:42`
2. **Removed archaic KJV/ESVisms in `OLV`:**
   - Replaced `Moreover` (`17:1, 17:8`), `obeisance` (`16:4` → `bow in homage`), `Arise`/`arose` (`17:1, 17:21, 17:22, 19:8, 19:9` → `set out`/`Rise`/`rose`), archaic double `O` (`19:1, 19:5`), and stiff ESV `shall` (`17:12, 18:20`).
3. **Broke ESV/KJV/NIV/BSB cadences across all 4 centerpiece sequences:**
   - **Shimei’s curse (`16:5–13`):** Sharpened relentless participle/infinitive-absolute pace (`16:5`), crisp invective (`16:7–8`, preserving `worthless scoundrel` for `בְּלִיַּעַל`), *Qere*-exact causal logic (`16:10`), and flanking ridge staging (`16:13`).
   - **Hushai vs Ahithophel (`16:15–17:28`):** Fresh psychological rhetoric in Ahithophel’s strike plan (`17:1–3`) and Hushai’s bear/lion/sand/dew counter-counsel (`17:8–12`), replaced `ordained to defeat` (`17:14` → `decreed to overturn`), smoothed `17:23` suicide cadence, and replaced archaic `parched pulse` in `ODV 17:28` with `roasted seeds`.
   - **Absalom’s death, messengers & David’s grief cry (`18:1–19:9`):** Tightened `18:3, 5, 7–8, 10–14, 17–18` (retaining `forest devoured` and `heart/heart` paronomasia in `18:14`), elevated runner suspense (`18:20, 22, 24, 26–27, 31`), freshened David’s fivefold `my son` grief cry (`19:1`, zero KJV `would God`), and sharpened Joab’s rebuke (`19:6–8`, retaining `speak to the heart` idiom).
   - **Barzillai & north–south dispute (`19:32–44`):** Refreshed `19:32–41` (preserving *Qere* `crossed the Jordan` in `19:32`, `deep in years`, `sustain`, `savor`, ancestral tomb request), and sharpened `19:42, 44` (`retorted`, `contempt`, `harsher`).
4. **Tier differentiation (`OAV` vs `OLV` vs `ODV`):**
   - Eliminated all high-similarity pairs (`≥ 0.90` SequenceMatcher ratio reduced from `10+` to **`0`** across all `128` verses!).
5. **Minor note hygiene:**
   - `18:32` `exegetical_note`: normalized `FINAL VERSE OF MT/WLC CHAPTER 18!` → `final verse of MT/WLC ch. 18!`.

---

## 2. Hard Locks & Hygiene Verification

| Check | Status |
|---|---|
| `H3068` (`14×` total: `ch_16`: 7, `ch_17`: 2, `ch_18`: 3, `ch_19`: 2) | **PASS** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`) |
| `16:11` `told him to` (NOT `permitted`) | **PASS** |
| `18:29` `the king’s servant and your servant` | **PASS** |
| `19:20` **three** *puncta extraordinaria* dots (NOT four) | **PASS** |
| `19:25` `mustache` (`שְׂפָמוֹ`) | **PASS** |
| `19:32` `crossed the Jordan` (*Qere*) | **PASS** |
| `19:1` free of KJV `would God` | **PASS** |
| `K/Q` (`18` vv / `19` pairs) follow *Qere*, cite `Ketiv` + `Qere` | **PASS** |
| `ch_19` `+1` Swete offset notes (`MT 19:1` = Swete `18:33`, `MT 19:2–44` = Swete `19:1–43`) | **PASS** |
| `is_poetry: false` & `0` `\n` on all `128` vv | **PASS** |
| `OLV` `behold` / contractions / single `[...]` | **PASS (`0 / 0 / 0`)** |
| `ODV` `shall` / contractions / single `[...]` | **PASS (`0 / 0 / 0`)** |
| ASCII quotes / unbalanced double curly quotes / stray `*` or `_` / doubled words | **PASS (`0 / 0 / 0 / 0`)** |
| Internal filenames / raw tags / `4Q52` in `exegetical_note` | **PASS (`0`)** |
| `auditor_model` preserved `""` | **PASS** |
| `export_bible.audit_ot_chapter` (`ch_16..19`) | **PASS `(0, 0)` on all 4 chapters** |

---

## 3. Itemized Verses Modified

- **`ch_16` (`18` vv):** `1` (`OLV`), `3` (`OLV`), `4` (`OLV`), `5` (`OLV`), `6` (`OLV`), `7` (`OLV`, `ODV`), `8` (`OLV`), `9` (`OLV`), `10` (`OLV`), `11` (`OLV`), `12` (`OLV`), `13` (`OLV`), `15` (`OLV`), `17` (`OLV`), `18` (`OLV`), `21` (`OLV`), `22` (`OLV`), `23` (`OLV`).
- **`ch_17` (`18` vv):** `1` (`OLV`), `2` (`OLV`), `3` (`OLV`), `5` (`OLV`), `8` (`OLV`), `9` (`OLV`), `10` (`OLV`), `11` (`OLV`), `12` (`OLV`), `14` (`OLV`), `15` (`OLV`), `17` (`OLV`), `21` (`OLV`), `22` (`OLV`), `23` (`OLV`), `26` (`OLV`), `27` (`OLV`), `28` (`ODV`).
- **`ch_18` (`19` vv):** `1` (`OLV`), `3` (`OLV`), `5` (`OLV`), `7` (`OLV`), `8` (`OLV`), `10` (`OLV`), `11` (`OLV`), `12` (`OLV`), `13` (`OLV`), `14` (`OLV`), `17` (`OLV`), `18` (`OLV`), `20` (`OLV`), `22` (`OLV`), `24` (`OLV`), `26` (`OLV`), `27` (`OLV`), `31` (`OLV`), `32` (`exegetical_note`).
- **`ch_19` (`28` vv):** `1` (`OLV`), `2` (`OLV`), `3` (`OLV`), `4` (`OLV`), `5` (`OLV`), `6` (`OLV`), `7` (`OLV`), `8` (`OLV`), `9` (`OLV`), `15` (`OLV`), `17` (`OLV`), `19` (`OLV`), `21` (`OLV`), `24` (`OLV`), `26` (`OLV`), `30` (`OLV`), `32` (`OLV`), `33` (`OLV`), `34` (`OLV`), `35` (`OLV`), `36` (`OLV`), `37` (`OLV`), `38` (`OLV`), `39` (`OLV`), `40` (`OLV`), `41` (`OLV`), `42` (`OLV`), `44` (`OLV`).
