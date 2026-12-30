# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 22–25 (Milestone H4)

- **Scope:** `1CH` chs. 22, 23, 24, 25 (`113` prose verses, `1,197` WLC tokens)
- **Target Files Audited & Surgically Edited:**
  - `json/ot/1CH/ch_22.json` (`19` vv, `307` tok)
  - `json/ot/1CH/ch_23.json` (`32` vv, `333` tok)
  - `json/ot/1CH/ch_24.json` (`31` vv, `270` tok)
  - `json/ot/1CH/ch_25.json` (`31` vv, `287` tok)
- **Sources Cross-Checked:** `data/ot/1CH/ch_22..25.json`, `data/ot/1CH/brief_1CH.md`, `data/ot/glossary_historical.json`, Swete `LXX-B` (`1Ch`) inline alignments in source JSONs
- **Auditor Stamp (`auditor_model`):** Left `""` across all 4 chapters (reserved for Pass 3)
- **Status:** **PASS — 17 surgical `exegetical_note` edits applied; `([], [])` on all 4 chapters**

---

## 1. Automated & Custom Lock Summary

| Check | Expected | Verified | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` × 4 | `([], [])` on chs. 22, 23, 24, 25 | PASS |
| Verses / WLC tokens | `113` vv / `1,197` tok | `19/307`, `32/333`, `31/270`, `31/287` | PASS |
| `H3068` (`YHWH` in OAV / `Yahweh` in OLV & ODV) | `22=18, 23=10, 24=2, 25=3` (`33`) | `18, 10, 2, 3` (`33/33` exact parity in all 3 tiers; `0` `LORD`) | PASS |
| `H430` / `H136` / `H3069` / `H3050` | `H430: 10, 3, 2, 3`; others `0` | `10, 3, 2, 3` (`18`); `H136=0, H3069=0, H3050=0` | PASS |
| Prose / Lineation lock | `113/113` `is_poetry: false`, `0` `\n` | `113/113` `false`, `0` `\n` in translation tiers | PASS |
| Swete `LXX-B` (`1Ch`) coverage | `113/113` aligned | `113/113` `has_lxx_text: true`; Greek citations verified | PASS |
| Masoretic *Ketiv/Qere* (`4` vv / `4` pairs) | Follow *Qere*, cite both | `22:7`, `23:9`, `24:24`, `25:1` (Yathir Qere) | PASS |
| False `Sp2fs` (masculine pausal `2ms`) | `3/3` masculine | `22:9` (`לָךְ`), `22:11` (`עִמָּךְ`), `22:16` (`עִמָּךְ`) | PASS |
| Genuine `HTa` particle | `22:12` `אַךְ` (`H389`) | Verified restrictive-affirmative *Only / Above all* | PASS |
| Theological & lexical locks | `22:8,9,19`; `23:29`; `25:1,6`; `H4256` | Bloodshed (`22:8`), `שְׁלֹמֹה`↔`שָׁלוֹם` (`22:9`), `דָּרַשׁ` *seek* (`22:19`), `H4060` *measure/size* (`23:29`, not *tribute*), `H5035` *harps* (`25:1, 6`, not *skin-bottle*), `H4256` *divisions/courses* | PASS |
| Short verses (`<= 4` tok) ratio `[0.85, 4.20]` | `9` vv (`ch 23`: `4`; `ch 24`: `5`) | All 9 strictly inside `[1.75, 2.75]` across OAV/OLV/ODV | PASS |
| Qumran / DSS citations | `0` (no extant `1CH` scroll) | `0` | PASS |
| ASCII quotes / stray `[...]` / markdown italics | `0` | `0` (`“ ”` balanced across multi-verse speeches; `22:8–10` nested `‘ ’` balanced) | PASS |
| Public note hygiene (`WLC`, `locked`, `primary tiers`, tier acronyms) | `0` | Cleaned via surgical edits below (note: `oshb` substring check only hit proper name `Joshbekashah` in `25:24`) | PASS |

---

## 2. Spot-Verified High-Risk Items

- **Ketiv/Qere (`4/4`):**
  - `22:7`: *Ketiv* `בנו` (*his son*) / *Qere* `בְּנִי` (*“My son”* vocative) — followed across all tiers; both cited.
  - `23:9`: *Ketiv* `שלמות` (*Shelomoth*) / *Qere* `שְׁלוֹמִית` (*Shelomith*) — followed; both cited. Swete Greek citation tightened to verbatim `Ἀλωθεὶμ καὶ Εἱειὴλ καὶ Αἱδάν`.
  - `24:24`: *Ketiv* `שמור` (*Shamur*) / *Qere* `שָׁמִיר` (*Shamir*) — followed; both cited.
  - `25:1`: Yathir *Qere* — *Ketiv* `הנביאים` (*the prophets*) / *Qere* `הַנִּבְּאִים` (*who should prophesy*) — followed; both cited.
- **False `Sp2fs` (`3/3` masculine):** `22:9` (`לָךְ` → David), `22:11` (`עִמָּךְ` → Solomon), `22:16` (`עִמָּךְ` → Solomon). All translated masculine and explained clearly without exposing raw morph tags.
- **Short Verses (`9/9`):** `23:7` (3 tok: `2.00/2.67/2.67`), `23:15` (4 tok: `1.75/1.75/2.00`), `23:16` (4 tok: `1.75/1.75/2.75`), `23:18` (4 tok: `1.75/1.75/2.75`), `24:8–11` (4 tok each: `2.00/2.00/2.00`), `24:29` (4 tok: `1.75/1.75/2.00`).
- **Running `H3068` Note Counts:** Verified sequentially for every single verse containing `H3068` in chs. 22 (`1–18`), 23 (`1–10`), 24 (`1–2` in v. 19), and 25 (`1–3` in vv. 3, 6, 7).
- **Swete `LXX-B` Citations:** Cross-checked all Greek snippets against `data/ot/1CH/ch_22..25.json`. Cross-verse shift notes in `24:14–18` (Bilgah omitted in `LXX-B`, shifting courses 15–24 down by one slot to end at `ὁ τρίτος καὶ εἰκοστός`), `24:26–27` (`υἱοὶ αὐτοῦ` in `24:27`), and `25:18` (`Ἀζαραὴλ` in `25:4`, `Ἀζαριά` in `25:18`) all verified verbatim.

---

## 3. Itemized Surgical Edits Applied (`17` Total — `exegetical_note` Only)

Translation prose (`analytical`, `literary`, `dynamic`) required **zero** Pass 2A fidelity edits across all `113` verses; all edits address factual precision or public note hygiene:

### `ch_22.json` (`5` edits)
1. **`22:1`**: `307 WLC tokens` → `307 Hebrew words` (remove internal corpus code).
2. **`22:3`**: **Factual fix** — `recurring five times in ch. 22: vv. 3, 5 [2×], 14 [2×]` → `recurring six times in ch. 22: vv. 3, 5 [2×], 10, 14 [2×]` (`H3559` `וַהֲכִינוֹתִי` occurs in `22:10`!).
3. **`22:7`**: `Primary tiers strictly follow Qere,` → `The translation follows Qere,` (remove meta-language).
4. **`22:18`**: `locked ‘subdue’` → `‘subdue’` (remove meta-language).
5. **`22:19`**: `locked ‘seek’` → `‘seek’` (remove meta-language).

### `ch_23.json` (`6` edits)
6. **`23:1`**: `333 WLC tokens` → `333 Hebrew words` (remove internal corpus code).
7. **`23:4`**: `OLV frames vv. 4–5` → `the literary rendering frames vv. 4–5` (remove internal tier acronym).
8. **`23:6`**: `Locked Chronicles administrative noun` → `Recurring Chronicles administrative noun` (remove meta-language).
9. **`23:9`**: `primary tiers follow Qere` → `the translation follows Qere` (remove meta-language), and `Ἀλωθεὶμ, Εἱειὴλ, Αἱδάν` → `Ἀλωθεὶμ καὶ Εἱειὴλ καὶ Αἱδάν` (verbatim Swete Greek).
10. **`23:13`**: `locked ‘set apart / separate’` → `‘set apart / separate’` (remove meta-language).
11. **`23:26`**: `(v. 24, 27)` → `(vv. 24, 27)` (plural abbreviation fix).

### `ch_24.json` (`4` edits)
12. **`24:1`**: `270 WLC tokens` → `270 Hebrew words`; `Locked Chronicles term` → `Recurring Chronicles term`.
13. **`24:23`**: `(OLV/ODV supply Hebron naturally; OAV brackets the implied words)` → `(the literary and dynamic renderings supply Hebron naturally; the analytical rendering brackets the implied words)`.
14. **`24:24`**: `primary tiers follow Qere` → `the translation follows Qere`.
15. **`24:30`**: **Factual fix** — `(24 heads in total across vv. 20–30, matching the 24 priestly courses of vv. 7–18)` → `(omitting the Gershonite branch from 23:7–11; together with those houses, this register parallels the 24 priestly courses of vv. 7–18)` (`24:20–30` alone does not cleanly enumerate 24 active heads).

### `ch_25.json` (`2` edits)
16. **`25:1`**: `287 WLC tokens` → `287 Hebrew words`.
17. **`25:1`**: `primary tiers strictly follow Qere` → `the translation follows Qere`.

*(Note: Verified that curly quotes in `24:12` [`‘God restores’`] and `25:8` [`‘and they cast lots’`] were already properly closed; no edits made there.)*

---

## 4. Residual Notes for Pass 2B / Pass 3
- Translation cadence, lexical precision, and apparatus depth across all `113` verses of `1CH 22–25` are strong and ready for **Pass 2B (Originality / Cadence / Back-Translation)** and **Pass 3 (`auditor_model` stamp)**.
- Check `22:13` OLV (*“Fear not; do not be dismayed.”*) during Pass 2B originality screening if desiring a fresher cadence than traditional English idiom (*“Do not fear or be dismayed.”*).
