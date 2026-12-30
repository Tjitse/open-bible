# Pass 2A Fidelity & Lexical Audit — 1 Kings (`1KI`) Chapters 8–10

**Scope:** `1KI 8:1–10:29` (`123` MT verses: `ch 8` = `66` vv, `ch 9` = `28` vv, `ch 10` = `29` vv; `2,080` WLC tokens)  
**Governance:** `CHARTER.md` v2.0, `data/ot/1KI/brief_1KI.md`, `data/ot/glossary_historical.json`  
**Status:** Pass 2A complete; `auditor_model` left `""` across `ch_08..10.json` for Pass 3 stamping.

---

## 1. Hard-Lock Verification Summary

| Lock / Metric | Ch 8 (`66` vv) | Ch 9 (`28` vv) | Ch 10 (`29` vv) | Total (`123` vv) | Status |
|---|---:|---:|---:|---:|:---:|
| `H3068` (`יְהוָה` → `YHWH` / `Yahweh`) | `35` | `10` | `5` | **`50`** | Exact per-verse match; `0` all-caps `LORD` |
| `H3069` (`אֲדֹנָי יְהוִה` at `8:53`) | `1` (`8:53`) | `0` | `0` | **`1`** | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` |
| `H430` (`אֱלֹהִים`) | `14` | `3` | `2` | **`19`** | Exact singular/plural context |
| `H136` (`אֲדֹנָי`) | `1` (`8:53`) | `0` | `0` | **`1`** | Compound with `H3069` at `8:53` |
| Locked Poetry (`8:12–13`) | `2` vv / `4` lines | `0` | `0` | **`2` vv / `4` lines** | `8:12`: `(2,2,2)`; `8:13`: `(2,2,2)`; all other `121` vv `is_poetry: false`, `0` `\n` |
| *Ketiv/Qere* (`Qere` in tiers; both in note) | `2` (`8:26, 48`) | `2` (`9:9, 18`) | `1` (`10:5`) | **`5`** | All 5 verified (`דבריך`/`דְּבָרְךָ`, `בנית`/`בָּנִיתִי`, `וישתחו`/`וַיִּשְׁתַּחֲווּ`, `תמר`/`תַּדְמֹר`, `משרתו`/`מְשָׁרְתָיו`) |
| `4Q54` (`4QKgs`) Extant Bounds | `8:1–9, 16–18` | None | None | **Bounded** | Zero `5Q2` or `6Q4` citations |
| `auditor_model` | `""` | `""` | `""` | **`""`** | Ready for Pass 3 |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** | `0` errors / `0` warnings |

---

## 2. Surgical Edits Applied

### `translations/ot/1KI/ch_08.json` (`17` targeted edits across `16` verses)
- **Fidelity / Lexical:**
  - **`8:31` (`analytical` + `exegetical_note`):** Adjusted `OAV` from `[and takes an] oath` to `[with an] oath` for `וּבָא אָלָה` (avoiding the unattested verb *takes*) and added literal syntax gloss in note.
  - **`8:48` (`literary`):** Restored dropped directional phrase `אֵלֶיךָ` (*“to you”*): `if they repent with all their heart...` → `if they turn back to you with all their heart...`.
  - **`8:51` (`dynamic`):** Tightened `וְנַחֲלָתְךָ` (`H5159`) from `your treasured possession` (`סְגֻלָּה` nuance) to `your inheritance`.
- **Public Note Hygiene (removed internal/pipeline tags & raw morph codes):**
  - **`8:1, 7, 20, 23, 31, 33, 35, 36, 40, 50, 57, 59`:** Replaced `avoid automated homograph gloss`, `avoid automated gloss error`, `avoid homograph gloss`, `avoid literal gloss`, and `OSHB` with crisp public-facing scholarly prose (*“distinct from the homograph…”*).
  - **`8:13, 33, 35, 46, 50`:** Replaced raw internal `token N` and `(mis-tagged Sp2fs in OSHB)` with plain philological explanation of pausal second-person masculine singular suffixes addressing Yahweh.

### `translations/ot/1KI/ch_09.json` (`0` edits)
- Clean across all `28` verses (`H3068` = `10`, K/Q `9:9` and `9:18` verified, `9:8` `עֶלְיוֹן` crux documented, `9:15–25` Swete relocation to `10:23–25` accurate, `0` DSS fragments asserted).

### `translations/ot/1KI/ch_10.json` (`2` targeted edits)
- **`10:26` (`exegetical_note`):** Added explicit cross-reference to **`MT 1 Kgs 5:6 [EV 4:26]`** (*‘forty thousand stalls’*) alongside Swete `10:29` (*four thousand mares for chariots*, verified directly against `01-Swete_word_with_punctuations.csv`) and `2 Chr 9:25` (*‘four thousand stalls’*).
- **`10:28` (`exegetical_note`):** Removed raw `OSHB` mention (`OSHB parsing` → `the morphological parsing`) while retaining `מִן` + `קְוֵה`, Vulgate `de Coa`, and Swete `3 Kgs 10:32` (`ἐκ Θεκοῦε`).

---

## 3. Verification Output

```text
8 ([], [])
9 ([], [])
10 ([], [])
```

- Chapter-wide quote nesting (`“/”` and `‘/’`): **OK** across all 9 chapter × tier streams (`ch 8–10` × `analytical`/`literary`/`dynamic`).
- Zero ASCII quotes, zero single `[...]` in `OLV`/`ODV`, zero stray `*`/`_`, zero doubled adjacent words, zero raw morph/pipeline tags (`OSHB`, `Sp2fs`, `HTa`, `HV*`, `brief_*`, `CHARTER`, `*.xml`, `5Q2`, `6Q4`).
- Swete `3 Kgs 10:23–33` verified directly against `sources/LXX-Swete-1930/00-Swete_versification.csv` and `01-Swete_word_with_punctuations.csv`.
