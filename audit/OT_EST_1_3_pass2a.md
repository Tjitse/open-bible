# Pass 2A Exegetical Fidelity & Apparatus Audit — Esther (`EST`) Chapters 1–3

- **Scope:** `EST` `1:1–3:15` (`60` prose verses, `1,112` source WLC tokens: ch. 1 = `22` vv / `371` tok; ch. 2 = `23` vv / `438` tok; ch. 3 = `15` vv / `303` tok).
- **Files Audited & Surgically Patched:**
  - `json/ot/EST/ch_01.json` (`3` edits)
  - `json/ot/EST/ch_02.json` (`2` edits)
  - `json/ot/EST/ch_03.json` (`5` edits)
- **`auditor_model` Status:** Left `""` across all 3 files (reserved for Pass 3).

---

## 1. Automated Gate & Hard-Lock Results (Post-Edit)

| Check | Result | Detail |
|---|:---:|---|
| `export_bible.audit_ot_chapter('EST', 1..3)` | **PASS** | `([], [])` on ch. 1, ch. 2, and ch. 3 |
| **Divine-Name Zero Lock** (`H3068=0, H430=0, H136=0`) | **PASS** | **`0` hits** of `\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` across `analytical`, `literary`, and `dynamic` in all `60` verses |
| **Prose Lock** | **PASS** | `60/60` strictly `is_poetry: false`; `0` `\n` line breaks |
| **Masoretic *Ketiv/Qere* (`2` vv / `2` pairs)** | **PASS** | `1:16` (`מומכן` / `מְמוּכָן`, *Memucan*); `3:4` (`באמרם` / `כְּאָמְרָם`, *as they spoke*). Main tiers follow *Qere*; notes cite both *Ketiv* and *Qere* |
| **Swete `LXX-B` (`Est`) Additions A & B** | **PASS** | Notes only — zero bleed into main tiers. `1:1` **Add A** (`[1]–[17]`, `299` Greek words, prepended before MT `1:1` at `[18]`; `Ἀρταξέρξης`, `τὸν θεόν` / `ὁ θεὸς`, Gabatha & Tharra). `3:13` **Add B** (`[1]–[7]`, `245` Greek words, appended after MT `3:13`; `δευτέρου πατρὸς ἡμῶν`, `14 Adar`). All quoted Greek verified verbatim against `data/ot/EST/ch_01..03.json` (plus `9:10`, `9:24`, Add E `Μακεδών` cross-refs) |
| **Morph Traps & Locked Persian Vocabulary** | **PASS** | `3:11` FALSE `Sp2fs` `לָךְ` rendered masculine *you* (Ahasuerus → Haman; note explains pausal `2ms` confirmed by `בְּעֵינֶיךָ`); `H1002` (*Susa the citadel*), `H1881` (*decree/law*), `H323` (*satraps*), `H6346` (*governors*), `H6332`/`H1486` (*Pur / the lot*, now singular across all 3 tiers at `3:7`), `H6599` (`1:20` *edict/decree*), `H5631` (*eunuch*), `H6086`/`H8518` (`2:23` Achaemenid impalement note), `1:6` enlarged `ח` scroll tradition note (reception only) |
| **Zero Canonical Qumran / DSS Citations** | **PASS** | `0` canonical DSS witness citations; `0` mentions of `4Q550` / `1Q–11Q` / `Dead Sea` / `DSS`. Only `1:1` notes accurately (counting Ezra–Nehemiah as a single scroll) that Esther has zero surviving biblical manuscripts at Qumran |
| **Public Note Hygiene & Typography** | **PASS** | `0` internal filenames, `0` raw XML/OSHB tags, `0` markdown `*`/`_`, `0` meta-language (`locked`, `primary tiers`, `Overrides`, `WLC tokens`, `OAV`/`OLV`/`ODV`), `0` single `[...]` in `OLV`/`ODV`, `0` ASCII quotes, `100%` balanced curly quotes across all 3 chapters |

---

## 2. Itemized Surgical Edits Applied (`10` replacements across `3` files)

### `ch_01.json` (`3` edits)
1. **`1:1` (`exegetical_note`):** Removed internal meta-language (`3,045 WLC tokens; ... 371 tokens`) and clarified Qumran scope to `counting Ezra–Nehemiah as a single scroll, Esther is the sole canonical book of the Hebrew Bible with zero surviving biblical manuscripts at Qumran.`
2. **`1:3` (`literary`):** Changed `and the governors of the provinces before him,` → `and the officials of the provinces before him,` to preserve strict lexical distinction between `שָׂרֵי` (`H8269`, *officials*) and locked `הַפַּחוֹת` (`H6346`, *governors*, entering at `3:12`).
3. **`1:16` (`exegetical_note`):** Changed `Primary tiers follow the Qere.` → `This translation follows the Qere.`

### `ch_02.json` (`2` edits)
4. **`2:1` (`exegetical_note`):** Removed internal meta-language `(438 WLC tokens)`.
5. **`2:6` (`exegetical_note`):** Changed `OAV and OLV preserve the Hebrew syntax while ODV clarifies the generational referent.` → `The more literal renderings preserve the Hebrew syntax, while the dynamic rendering clarifies the generational referent.`

### `ch_03.json` (`5` edits)
6. **`3:1` (`exegetical_note`):** Removed internal meta-language `(303 WLC tokens)`.
7. **`3:4` (`literary`):** Changed `When they spoke to him day after day` → `As they spoke to him day after day` for crisp alignment with the Masoretic *Qere* `כְּאָמְרָם` (*as they spoke*) rather than the *Ketiv* `בְּאָמְרָם` (*when they spoke*).
8. **`3:4` (`exegetical_note`):** Changed `Primary tiers follow the Qere.` → `This translation follows the Qere.`
9. **`3:7` (`dynamic`):** Changed `lots called Pur were cast in Haman’s presence` → `a lot called Pur was cast in Haman’s presence` to preserve singular `פּוּר הוּא הַגּוֹרָל` (matching `The lot fell` in the next sentence).
10. **`3:13` (`exegetical_note`):** Changed `and all primary translation tiers follow MT strictly.` → `and this translation follows MT strictly.`

---

## 3. Ready-for-Pass-3 Summary

No theological, text-critical, or structural defects remain in `EST 1–3`. All `60` verses strictly honor MT canonical silence (zero divine names in main tiers), both *Ketiv/Qere* pairs are accurately implemented and documented, Swete Additions A and B are verified verbatim and confined to `exegetical_note`, `3:11` correctly treats `לָךְ` as masculine pausal `2ms`, and all automated gates return clean passes. Ready for Pass 3 back-translation / originality audit.
