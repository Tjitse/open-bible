# Pass 2B Audit Report — Nehemiah (`NEH`) Chapters 8–10

- **Scope:** `NEH 8:1–18`, `9:1–37`, `10:1–40` (`95` prose verses, `1,354` WLC tokens)
- **Target files modified:**
  - `json/ot/NEH/ch_08.json` (`15` verses, `21` field edits)
  - `json/ot/NEH/ch_09.json` (`35` verses, `35` field edits)
  - `json/ot/NEH/ch_10.json` (`7` verses, `7` field edits)
- **Total surgical edits:** `63` field edits across `57` verses (`auditor_model` intentionally left `""` for Pass 3!)

---

## 1. Automated Gate Results (`export_bible.audit_ot_chapter` + Hygiene)

| Chapter | Verses | `audit_ot_chapter` | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` | `H430` | `H136` | `is_poetry` / `\n` | `behold` (`OLV`) | `shall` (`OLV`/`ODV`) | Contractions / `[...]` (`OLV`/`ODV`) | `auditor_model` |
|---|---:|---|---|---|---|---|---|---|---|---|---|
| `NEH 8` | 18 | `([], [])` | `6 / 6 / 6` | `0` | `5` | `1` (`8:10`) | `0` / `0` | `0` | `0` | `0` / `0` | `""` |
| `NEH 9` | 37 | `([], [])` | `6 / 6 / 6` | `0` | `7` | `0` | `0` / `0` | `0` | `0` | `0` / `0` | `""` |
| `NEH 10` | 40 | `([], [])` | `3 / 3 / 3` | `0` | `12` | `1` (`10:30`) | `0` / `0` | `0` | `0` | `0` / `0` | `""` |
| **Total** | **95** | **ALL PASS** | **`15 / 15 / 15`** | **`0`** | **`24`** | **`2`** | **`0` / `0`** | **`0`** | **`0`** | **`0` / `0`** | **`""`** |

### Typography, Clean-Room & Public Note Hygiene
- **Curly quotes:** 100% balanced (`ch_08`: `“/”` `5/5` per tier, `‘` `106` in notes; `ch_09`: `“/”` `1/1` spanning `9:5–37`, `‘` `1` inner quote at `9:18`, `‘` `153` in notes; `ch_10`: `“/”` `0/0`, `‘` `69` in notes). Single-quote depth check: `0` unclosed quotes.
- **Straight ASCII quotes / markdown (`*`, `_`) / doubled words:** `0` across all tiers and notes.
- **Internal meta-language & DSS check:** `0` occurrences of `locked`, `primary tiers`, `overrides`, `WLC`, `OAV`/`OLV`/`ODV`, `OSHB`, `morphhb`, `xml`, `json`, `Pass 0/1/2`, `CHARTER`, `Qumran`, `DSS`, `Dead Sea`, `Schøyen`, or `Museum of the Bible`.
- **Short verses (`10:3–8, 12–14, 16–28`, `22` vv):** untouched, all ratios inside `[0.85, 4.20]`.

---

## 2. Hard Pass 2B Fixes Applied

| Ref | Tier | Issue Found | Surgical Fix |
|---|---|---|---|
| `NEH 8:10` | `ODV` | Used *“strength and refuge”* instead of locked *“stronghold”* | Restored *“for the joy of Yahweh is your stronghold.”* (preserved across all 3 tiers) |
| `NEH 8:10` | `OLV` | Narrowed `מַמְתַקִּים` (*sweet drinks*) to *“sweet wine”*; ESV phrasing echo | Refreshed to *“feast on rich fare and sweet drink ... Do not be downcast, for the joy of Yahweh is your stronghold.”* |
| `NEH 8:14–17` | `ODV` | Mixed *“temporary shelters”* (`8:14`) with *“booths”* (`8:15–17`) | Harmonized `ODV` to *“temporary shelters”* / *“shelters”* across `8:14–17` (keeping *“booths”* in `OAV`/`OLV`) |
| `NEH 9:29` | `OLV` | **`shall` violation** (*“he shall live”*) + ESV phrasing echo (*“by which if a person does them he shall live”*) | Rewrote cleanly: *“—the very statutes that give life to anyone who keeps them.”* (zero `shall`, echoed Leitwort *arrogant*) |
| `NEH 9:36` | `OLV` | **Double `behold` violation** + verbatim ESV echo | Rewrote cleanly: *“See, this day we are slaves! In the very land you gave our fathers so that they might eat its fruit and enjoy its goodness—here we are, slaves upon it!”* |
| `NEH 10:39` | `OLV` | **Double `shall` violation** (*“shall be”*, *“shall bring up”*) | Replaced with *“will be”* and *“will carry up”* (preserving *“son of Aaron”* and *“storehouse”* vs. `ODV` *“descended from Aaron”* / *“treasury”*) |
| `NEH 10:40` | `OLV` | **`shall` violation** (*“shall bring”*) | Replaced with *“will bring”* and tightened closing sanctuary clause |

---

## 3. Clean-Room Originality & Register Polish Summary

- **`NEH 8` (`15` vv polished — `8:1, 3–12, 15–18`):** Eliminated verbatim/near-verbatim ESV phrasing echoes across Ezra’s Torah reading (`8:1, 3, 6–9, 11–12`), Feast of Booths proclamation (`8:15–18`), and aligned `8:9` `ODV` (*“had begun weeping”* → *“were weeping”* to match Hebrew participle `בּוֹכִים`).
- **`NEH 9` (`35` vv polished — `9:1–2, 4–26, 28–37`):** Overhauled the entire Levitical penitential prose prayer (`9:5–37`) in `OLV` to eliminate near-verbatim commercial-translation strings (`9:6–17, 19–26, 28–37`), restore concrete Hebrew nuances (*“with soil upon themselves”* in `9:1`, *“cut a covenant”* in `9:8`, *“against them”* in `9:10`, *“molten calf”* in `9:18`, past tense in `9:34`, *“upon it”* in `9:36`), sharpen `OLV` vs. `ODV` register separation (`9:5` *everlasting* vs. *eternity*; `9:6` *You are Yahweh—you alone!* vs. *You alone are Yahweh!*), and balance punctuation in `9:32`.
- **`NEH 10` (`7` vv polished — `10:29–30, 32–33, 38–40`):** Tightened `10:29`, sharpened `10:30` (`לִשְׁמוֹר וְלַעֲשׂוֹת` → *“observe and carry out”*), broke the verbatim ESV match in `10:32` (*“leave the harvest ungathered and cancel every claim of debt”*), and refreshed `10:33, 38–40` with *“fresh oil”* (`יִצְהָר`) and *“towns where we farm”* (`עָרֵי עֲבֹדָתֵנוּ`).

---

## 4. Pass 2A Locks Verified Intact

- **`H3068`:** `6 / 6 / 3` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` `LORD`).
- **`H430` / `H136`:** `H430` `5 / 7 / 12`; `H136` `8:10` (*our Lord*) and `10:30` (*YHWH our Lord* / *Yahweh our Lord*).
- **Prose lock:** `95/95` `is_poetry: false`, `0` `\n` (incl. `9:5–37`).
- **K/Q (`3/3`):** `9:6` (`את`/`אַתָּה`), `9:17` (`וחסד`/`חֶסֶד` Yathir Qere), `10:20` (`נובי`/`נֵיבָי`) — primary tiers follow *Qere*; both cited in `exegetical_note`.
- **Crux & gloss locks:** `8:8` `מְפֹרָשׁ` (*clearly*); `8:10` *joy of Yahweh is your stronghold*; `9:17` *slow to anger*; `9:18` `אַף כִּי`; `9:26` masculine `2ms` (*against you*); `9:28` *ruled over* (`רָדָה I`); Zone 3 Swete shift notes intact (`10:1` = `Swete 19:38`, `10:12` = `Swete 20:11` omission, `10:40` = `Swete 20:39`).
- **Qumran/DSS:** `0` citations anywhere in `NEH 8–10`.
- **Pass 3 Readiness:** READY (leave `auditor_model: ""` intact for Pass 3).
