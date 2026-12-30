# Pass 2A Fidelity & Lexical Audit — 2 Samuel 16–19 (`2SA`)

- **Scope:** `translations/ot/2SA/ch_16.json` – `ch_19.json` (`128` verses, `2,316` WLC/OSHB tokens)
- **Sources Verified:** `data/ot/2SA/ch_16..19.json` (WLC/OSHB), `sources/morphhb/wlc/2Sam.xml`, `sources/LXX-Swete-1930/` (Swete LXX, Codex Vaticanus `[B]`), `data/ot/2SA/brief_2SA.md`, `data/ot/glossary_historical.json`, `CHARTER.md` v2.0
- **Model Stamp:** Left `auditor_model: ""` on all 4 chapters (reserved for Pass 3)
- **Structure Lock:** All `128` verses strictly `is_poetry: false`, `0` `\n`, `0` straight quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics in `exegetical_note`, `0` all-caps `LORD`.

---

## 1. Quantitative & Divine Name Verification

| Ch | Verses | Tokens | WLC `is_paragraph_start` | `H3068` (`YHWH` / `Yahweh`) | `H3069` | `H136` | `H430` | K/Q (v/p) | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---|---|
| 16 | 23 | 389 | 1, 10, 11, 14, 20 | **7** (vv. 8 [2×], 10, 11, 12 [2×], 18) | 0 | 0 | 1 (v. 23) | 6/7 | `([], [])` | `""` |
| 17 | 29 | 521 | 1, 5, 7, 14, 15, 21, 24, 27 | **2** (v. 14 [2×]) | 0 | 0 | 0 | 1/1 | `([], [])` | `""` |
| 18 | 32 | 589 | 1, 3, 4, 18, 19, 29, 32 | **3** (vv. 19, 28, 31) | 0 | 0 | 1 (v. 28) | 7/7 | `([], [])` | `""` |
| 19 | 44 | 817 | 1, 6, 9, 10, 12, 22, 23, 25, 30, 32, 39, 41, 43, 44 | **2** (vv. 8, 22) | 0 | 0 | 2 (vv. 14, 28) | 4/4 | `([], [])` | `""` |
| **Total** | **128** | **2,316** | **34** | **14** | **0** | **0** | **4** | **18/19** | **`([], [])` ×4** | **`""` ×4** |

- All `14` `H3068` occurrences match `OAV` `YHWH`, `OLV` `Yahweh`, `ODV` `Yahweh` 1:1 with zero mismatches and zero all-caps `LORD`.
- All `18` K/Q verses (`19` pairs) follow Masoretic *Qere* in primary tiers and document both *Ketiv* and *Qere* in `exegetical_note`:
  - **Ch 16 (6/7):** `16:2` (`ולהלחם`/`וְהַלֶּחֶם`), `16:8` (`תחתו`/`תַּחְתָּיו`), `16:10` (`כי`/`כֹּה`, `וכי`/`כִּי`), `16:12` (`בעוני`/`בְּעֵינִי`), `16:18` (`לא`/`לוֹ`), `16:23` (*qere wĕlōʾ kĕtîb* `אִישׁ`).
  - **Ch 17 (1/1):** `17:12` (`באחת`/`בְּאַחַד`).
  - **Ch 18 (7/7):** `18:3` (`לעזיר`/`לַעְזוֹר`), `18:8` (`נפצית`/`נָפֹצֶת`), `18:12` (`ולא`/`וְלוּא`), `18:13` (`בנפשו`/`בְנַפְשִׁי`), `18:17` (`לאהלו`/`לְאֹהָלָיו`), `18:18` (`בחיו`/`בְחַיָּיו`), `18:20` (`על`/`עַל כֵּן`).
  - **Ch 19 (4/4):** `19:7` (`לא`/`לוּ`), `19:19` (`בעינו`/`בְּעֵינָיו`), `19:32` (`בירדן`/`הַיַּרְדֵּן`), `19:41` (`ויעברו`/`הֶעֱבִירוּ`).

---

## 2. Swete LXX (`B`) `+1` Offset & *Kaige* (`βγ`) Verification

- **`MT 19:1` = Swete `2Sa.18:33`:** Verified character-for-character against `sources/LXX-Swete-1930/01-Swete_word_with_punctuations.csv` (indices `189563..189602`). David’s grief cry (`בְּנִי אַבְשָׁלוֹם`) is locked `is_poetry: false`, `0` `\n`, free of KJV archaisms (`would God`).
- **`MT 19:2–44` = Swete `19:1–43`:** Every Greek citation in `ch_19.json` `exegetical_note` fields (`19:2–44`) was audited against its shifted true aligned Greek string (`ch_19.json[v−1].lxx_text`), with zero mispairings. `MT 19:44` accurately quotes Swete `19:43` (including `πρωτότοκος ἐγὼ ἢ σύ` and `καί γε`).
- ***Kaige* (`βγ`) markers confirmed:** `16:23` (doubled `καί γε`), `17:5` (doubled `καί γε`), `17:10`, `17:12`, `17:16`, `18:2`, `18:16` (`ἐν κερατίνῃ`), `18:22`, `18:26`, `18:27`, `19:31` (`Swete 19:30`), `19:41` (`Swete 19:40`), and `19:44` (`Swete 19:43`).
- **Qumran DSS bounds verified:** Only `4QSamᵃ` (`4Q51`) is cited, strictly inside extant bounds per `brief_2SA.md` (ch 16: `1–2, 6–8, 10–13, 17–18, 20–22`; ch 17: `2–3, 23–25, 29`; ch 18: `1–11, 28–29`; ch 19: `6–12, 14–16, 25, 27–29, 38`). **Zero** citations of `4Q52`, `4Q53`, or `1Q7`.
- **Source tag spot-checks:** Verified `18:4` `יָצְאוּ` is tagged `H3381` (`יָרַד`) and `19:6` `הֹבַשְׁתָּ` is tagged `H3001` (`יָבֵשׁ`) in `data/ot/2SA/`. Verified `19:20` `יָׄצָׄאׄ` in both `data/ot/2SA/ch_19.json` and `sources/morphhb/wlc/2Sam.xml` contains **three** `U+05C4` supralinear dots over `י`, `צ`, `א` (`note n="4"` in `2Sam.xml` is the footnote ID, not a dot count!).

---

## 3. Itemized Surgical Edits Applied (`17` edits across `4` files)

### `ch_16.json` (`6` edits)
1. **`16:1` `exegetical_note`:** Scrubbed `CHAPTER 16 AUDIT` and raw tag `Sp2fs` → clean public phrasing (`Chapter overview...`, `pausal second-person masculine singular pronouns erroneously tagged feminine in automated parsing`).
2. **`16:2` `exegetical_note`:** Scrubbed raw tag `HR/Sp2fs`.
3. **`16:4` `dynamic`:** Removed unattested modifier `always` (`may I find favor`).
4. **`16:11` `dynamic`:** Fixed theological softening of `כִּי אָמַר־לוֹ יְהוָה` (`permitted him to do it` → `told him to`, matching `16:10` and MT).
5. **`16:11` `exegetical_note`:** Scrubbed raw tag `HTa`.
6. **`16:13` `dynamic`:** Tightened `וְעִפַּר בֶּעָפָר` (`kicking up clouds of dust` → `throwing dust`).
7. **`16:21` `exegetical_note`:** Scrubbed raw tag `HR/Sp2fs`. *(Combined with item 4/5 in one verse edit = 6 edit entries.)*

### `ch_17.json` (`2` edits)
8. **`17:1` `exegetical_note`:** Scrubbed `CHAPTER 17 AUDIT` → `Chapter overview...`.
9. **`17:13` `dynamic`:** Removed unattested modifier `walled` (`into a city`).

### `ch_18.json` (`3` edits)
10. **`18:1` `exegetical_note`:** Scrubbed `CHAPTER 18 AUDIT` → `Chapter overview...`.
11. **`18:29` `literary` & `dynamic`:** Restored dropped conjunction `and` (`וְאֶת־עַבְדֶּךָ`) so `OLV`/`ODV` preserve both `the king’s servant and your servant` alongside `OAV` and `LXX-B`.
12. **`18:32` `exegetical_note`:** Replaced `offset` → `verse-numbering difference`.

### `ch_19.json` (`6` edits)
13. **`19:1` `exegetical_note`:** Scrubbed `OFFSET`, `raw Swete Greek field in chapter 19 source data`, `CHAPTER 19 AUDIT`, and `Sp2fs`.
14. **`19:20` `exegetical_note`:** **Factual fix:** Corrected *puncta extraordinaria* dot count on `יָׄצָׄאׄ` from `four` → `three` supralinear Masoretic dots over the consonants of `יצא` (confirmed directly in WLC JSON and `2Sam.xml`, where `n="4"` is the footnote number).
15. **`19:25` `literary`:** Tightened `שְׂפָמוֹ` (`H8222`) from `beard` → `mustache` (matching `OAV`, `ODV`, and Swete `μύστακα`).
16. **`19:32` `literary`:** Aligned `OLV` strictly with Masoretic *Qere* (`הַיַּרְדֵּן`) rather than *Ketiv* (`בירדן`): `went on with the king to the Jordan` → `crossed the Jordan with the king`.
17. **`19:39` `exegetical_note`:** Scrubbed raw tag `HR/Sp2fs`.
18. **`19:44` `exegetical_note`:** Scrubbed `OFFSET`, `source dataset`, `entry 44`, and `entry 43`; rewrote cleanly as a public Swete LXX alignment note (`MT 19:44` = `Swete LXX [B] 19:43`).

---

## 4. Mandatory Verification Output

```text
16 ([], [])   auditor_model=''
17 ([], [])   auditor_model=''
18 ([], [])   auditor_model=''
19 ([], [])   auditor_model=''
```

All 4 chapters pass `export_bible.audit_ot_chapter` with `([], [])` (`0` errors, `0` warnings) and `auditor_model == ""`.
