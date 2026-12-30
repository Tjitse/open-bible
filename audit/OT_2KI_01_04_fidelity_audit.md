# Pass 2A Fidelity & Lexical Audit Report — 2 Kings (`2KI`) 1–4

- **Scope:** `json/ot/2KI/ch_01.json` – `ch_04.json` (`114` prose verses)
- **Sources Checked:** MT/WLC (`data/ot/2KI/ch_01..04.json`), Swete LXX (`4 Kingdoms`, Codex Vaticanus `[B]`, *kaige* recension), `brief_2KI.md`, `glossary_historical.json`, `CHARTER.md` v2.0
- **Status:** **PASS** — `export_bible.audit_ot_chapter` returned `(0, 0)` / `([], [])` on all 4 chapters; `auditor_model` left `""` for Pass 3 stamping.

---

## 1. Hard Locks & Quantitative Verification

| Chapter | Verses | WLC Tokens | `H3068` (Src / OAV / OLV / ODV) | `H3069` | `H136` | `H430` | `H7585` / `tzaraat` | K/Q (vv / pairs) | Poetry / `\n` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | 18 | 359 | `6 / 6 / 6 / 6` | 0 | 0 | 13 | 0 / 0 | `0 / 0` | `0 / 0` | `""` |
| `2` | 25 | 427 | `13 / 13 / 13 / 13` | 0 | 0 | 1 | 0 / 0 | `1 / 1` | `0 / 0` | `""` |
| `3` | 27 | 435 | `11 / 11 / 11 / 11` | 0 | 0 | 0 | 0 / 0 | `1 / 1` | `0 / 0` | `""` |
| `4` | 44 | 671 | `6 / 6 / 6 / 6` | 0 | 0 | 11 | 0 / 0 | `7 / 9` | `0 / 0` | `""` |
| **Total** | **114** | **1,892** | **`36 / 36 / 36 / 36`** | **0** | **0** | **25** | **0 / 0** | **`9 / 11`** | **`0 / 0`** | **`""`** |

- *(Note: substring check caught `H1366` `גְּבוּל` *border* at `3:21`; exact token-level check confirms `H136 = 0` and `H3069 = 0` across `2KI 1–4`.)*
- **All `11` *Ketiv/Qere* pairs across `9` verses verified** (`2:16`, `3:24`, `4:2`, `4:3`, `4:5`, `4:7 [2×]`, `4:16`, `4:23 [2×]`, `4:34`): primary tiers follow *Qere* and `exegetical_note` explicitly documents both `Ketiv` and `Qere`.
- **Qumran/DSS check:** Zero Qumran scroll citations (`6Q4`, `4Q54`, `5Q2`, `1QIsaᵃ` all absent; chapter-opener notes accurately state no Qumran fragments survive for `2KI 1–4`).
- **Divine Name & Typography:** `0` all-caps `LORD`, `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `0` stray `*`/`_`, `0` doubled adjacent words, `0` internal filenames, `0` raw `OSHB`/`Sp2fs`/`Sp1cp`/`HTa`/`HV*` tags. (Multi-verse open quotes at `1:3–4`, `1:13–14`, `3:14–15`, `3:16–19`, `4:3–4`, `4:9–10`, `4:25–26` balance cleanly across verse boundaries.)

---

## 2. `Sp2fs` vs Pausal `2ms` Audit

- **False `Sp2fs` (pausal `2ms` addressing men — rendered masculine/neutral across all 3 tiers):**
  - `2:9` (`2×`: `לָּךְ`, `מֵעִמָּךְ` — Elijah → Elisha) — **PASS**
  - `2:10` (`מֵאִתָּךְ` — Elijah → Elisha) — **PASS**
  - `3:13` (`וָלָךְ` — Elisha → King of Israel) — **PASS**
  - `4:24` (`לָךְ` — Shunammite woman → male servant `נַעֲרָהּ`) — **PASS**
- **Genuine `2fs` (addressing women — all `13` tokens verified):**
  - `4:2 (2×)`, `4:3 (2×)`, `4:4 (2×)`, `4:7 (2×)` (Elisha → widow) — **PASS**
  - `4:13 (2×)`, `4:26 (2×)`, `4:36 (1×)` (Elisha/Gehazi → Shunammite woman) — **PASS**
- **False `Sp1cp` (actually `3ms` — rendered masculine singular across all 3 tiers):**
  - `3:26` (`מִמֶּנּוּ` *for him*), `4:29` (`תְבָרְכֶנּוּ` *greet him*, `תַעֲנֶנּוּ` *answer him*), `4:39` (`מִמֶּנּוּ` *from it*) — **PASS**

---

## 3. Key Cruces Verified

- `1:2, 3, 6, 16`: *Baal-zebub* locked across all 3 tiers (`god of Ekron` lowercase vs Israel’s `God`).
- `2:12`: *“My father, my father! The chariots of Israel and its horsemen!”* verbatim in all 3 tiers (`is_poetry: false`).
- `2:14`: Genuine adverbial `אַף` (`H637`) reflected in `OAV` (*Even he—*), tightened in `OLV` (*And when he too had struck the water*), and explained alongside LXX `ἀφφώ` in `exegetical_note`.
- `2:23–25`: `נְעָרִים קְטַנִּים` rendered *young boys* (`2:23`), *boys*/*youths* (`2:24`) — zero *toddlers*.
- `3:27`: *“and there came great wrath against Israel”* (`H7110 qēṣep`) locked verbatim across all 3 tiers.

---

## 4. Itemized Surgical Edits Applied (`26` Edits Across `4` Chapters)

### Chapter 1 (`ch_01.json` — `3` edits)
1. **`1:3` `exegetical_note`:** Fixed typo `from a utter lack` → `from an utter lack`.
2. **`1:13` `exegetical_note`:** Corrected Swete omission description (`omits ‘fifty’ in the first clause` → `omits ‘fifty’ in both the first and final clauses`).
3. **`1:15` `exegetical_note`:** Scrubbed raw `OSHB` reference (`although OSHB tags אוֹתוֹ` → `although sometimes parsed as`).

### Chapter 2 (`ch_02.json` — `6` edits)
4. **`2:1` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags from chapter overview.
5. **`2:9` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags; replaced with public-facing grammatical note on pausal `2ms`.
6. **`2:10` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags; replaced with public-facing grammatical note on pausal `2ms`.
7. **`2:14` `OLV`:** Added `too` (`And when he had struck` → `And when he too had struck`) to reflect genuine adverbial `אַף־הוּא`.
8. **`2:19` `OLV`:** Locked `H2896` `טוֹב` (`pleasant` → `good`) and harmonized `מְשַׁכָּלֶת` with `2:21` (`is unfruitful` → `causes miscarriage`).
9. **`2:19` `ODV`:** Locked `H2896` `טוֹב` (`favorably situated` → `in a good location`).

### Chapter 3 (`ch_03.json` — `7` edits)
10. **`3:1` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags from chapter overview.
11. **`3:3` `OLV`:** Fixed ambiguous relative clause (`by which he made Israel to sin` → `who made Israel to sin`, matching `אֲשֶׁר־הֶחֱטִיא` referencing Jeroboam).
12. **`3:4` `OLV`:** Restored live lambs in tribute clause (`the wool of a hundred thousand lambs and a hundred thousand rams` → `a hundred thousand lambs and the wool of a hundred thousand rams`, matching Hebrew `כָּרִים וּמֵאָה אֶלֶף אֵילִים צָמֶר`).
13. **`3:11` `exegetical_note`:** Scrubbed raw `OSHB` reference.
14. **`3:13` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags; replaced with public-facing grammatical note on pausal `2ms`.
15. **`3:21` `OLV`:** Tightened military-age clause (`from the youngest to the oldest` → `and upward`, matching `וָמַעְלָה`).
16. **`3:26` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp1cp` tags; replaced with public-facing grammatical note on `מִמֶּנּוּ` (`3ms`) and `אוֹתוֹ` (`with him`).

### Chapter 4 (`ch_04.json` — `10` edits)
17. **`4:1` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags from chapter overview.
18. **`4:3` `exegetical_note`:** `Sp2fs` → `2fs`.
19. **`4:4` `exegetical_note`:** `Sp2fs` → `2fs`.
20. **`4:7` `exegetical_note`:** `Sp2fs` → `2fs`.
21. **`4:13` `exegetical_note`:** `Sp2fs` → `2fs`.
22. **`4:24` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp2fs` tags; replaced with public-facing grammatical note on pausal `2ms`.
23. **`4:26` `exegetical_note`:** `Sp2fs` → `2fs`.
24. **`4:29` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp1cp` tags and internal `automated gloss` wording.
25. **`4:36` `exegetical_note`:** `Sp2fs` → `2fs`.
26. **`4:39` `exegetical_note`:** Scrubbed raw `OSHB` / `Sp1cp` tags; replaced with public-facing grammatical note on `מִמֶּנּוּ` (`3ms`).

---

## 5. Verification Output

```text
1 ([], [])
2 ([], [])
3 ([], [])
4 ([], [])
CH 1: OK | vv=18 | H3068=6 | KQ=0 | auditor_model=''
CH 2: OK | vv=25 | H3068=13 | KQ=1 | auditor_model=''
CH 3: OK | vv=27 | H3068=11 | KQ=1 | auditor_model=''
CH 4: OK | vv=44 | H3068=6 | KQ=9 | auditor_model=''
```
