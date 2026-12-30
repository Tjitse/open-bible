# Pass 2A Fidelity Audit Report — Hosea (`HOS`) 1–7

- **Scope:** `HOS 1:1–7:16` (`100` verses across `ch_01.json`–`ch_07.json`)
- **Auditor Role:** Pass 2A Fidelity Auditor (Masoretic WLC / OSHB morph / BDB XML / Swete `LXX-B` CSV)
- **Base Text & Witnesses Checked:**
  - `data\ot\HOS\ch_01.json`–`ch_07.json` (WLC + OSHB morph)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` (BDB homonym verification)
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (used directly for `HOS ch_02` = Swete `Hos.1:10–11, 2:1–23`, and cross-checked against JSON for `ch 1, 3–7`)
  - `data\ot\glossary_minor_prophets.json` & `data\ot\HOS\brief_HOS.md`
- **`auditor_model` Status:** Left **`""`** on all `7` files (`ch_01.json`–`ch_07.json`) for Pass 3.

---

## 1. Quantitative & Hard-Lock Verification

| Chapter | Verses | `is_poetry` | `H3068` (WLC) | `YHWH` (`OAV`) | `Yahweh` (`OLV`) | `Yahweh` (`ODV`) | `LORD` | `K/Q` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---|---:|---:|---:|---:|---:|---|---|---|
| 1 | 9 | `false` (`0` `\n`) | 6 | 6 | 6 | 6 | 0 | 0/0 | `([], [])` | `""` |
| 2 | 25 | `true` (exact parity) | 4 | 4 | 4 | 4 | 0 | 0/0 | `([], [])` | `""` |
| 3 | 5 | `false` (`0` `\n`) | 4 | 4 | 4 | 4 | 0 | 0/0 | `([], [])` | `""` |
| 4 | 19 | `true` (exact parity) | 5 | 5 | 5 | 5 | 0 | 0/0 | `([], [])` | `""` |
| 5 | 15 | `true` (exact parity) | 3 | 3 | 3 | 3 | 0 | 0/0 | `([], [])` | `""` |
| 6 | 11 | `true` (exact parity) | 2 | 2 | 2 | 2 | 0 | 1/1 (`6:10`) | `([], [])` | `""` |
| 7 | 16 | `true` (exact parity) | 1 | 1 | 1 | 1 | 0 | 0/0 | `([], [])` | `""` |
| **Total** | **100** | **14 prose / 86 poetry** | **25** | **25** | **25** | **25** | **0** | **1/1** | **All `([], [])`** | **All `""`** |

### Additional Hard-Lock Results
- **`K/Q` at `6:10`:** Ketiv `שעריריה` / Qere `שַׁעֲרוּרִיָּה` (`H8186`). All three tiers follow the Qere (`horrifying-thing` / `horrifying thing` / `something appalling`), and `exegetical_note` records both Ketiv and Qere plus Swete `φρικώδη` and the LXX placement of `καὶ Ἰουδά`.
- **Chapter 2 `[EV ...]` tags:** All `25/25` notes in `ch_02.json` open with exact `[EV 1:10]`–`[EV 2:23]` tags, and all internal `[EV X:Y]` cross-references across `ch 1–7` check exact.
- **Locked Lemmas:**
  - `H2617` (`חֶסֶד`, `2:21; 4:1; 6:4; 6:6`): locked `steadfast-love` / `steadfast love` (ODV `unfailing covenant love` / `steadfast love` / `covenant loyalty` / `steadfast covenant love`).
  - `H1847+H430` (`דַּעַת אֱלֹהִים`, `4:1; 6:6`): locked `knowledge of God` across all 3 tiers (`3×` total OT verified: `HOS 4:1`, `HOS 6:6`, `PRO 2:5`).
  - `H530` (`בֶּאֱמוּנָה`, `2:22`): locked `faithfulness` across all 3 tiers (`2×` in Twelve verified: `HOS 2:22`, `HAB 2:4`).
  - `H3819` (`לֹא רֻחָמָה`, `1:6, 8; 2:25`) & `H3818` (`לֹא עַמִּי`, `1:9; 2:25`): locked per glossary (`Lo-Ruhamah [Not-Shown-Compassion]` / `Lo-Ruhamah` / `No Compassion (Lo-Ruhamah)`; `Lo-Ammi [Not-My-People]` / `Lo-Ammi` / `Not My People (Lo-Ammi)`).
  - `H2181`/`H2183`/`H2184` (`זָנָה` / `זְנוּנִים` / `זְנוּת`): blunt marital/cultic infidelity imagery retained throughout (`HOS 1:2, 2:4, 2:6, 2:7, 4:10, 4:11, 4:12, 4:13, 4:14, 4:15, 4:18, 5:3, 5:4, 6:10`).
- **Poetic Line Ratios:** Every poetic verse (`86/86`) satisfies `0.85 <= word_ratio <= 4.2` with `0` empty lines and exact `\n` parity across `OAV`/`OLV`/`ODV`.

---

## 2. Independent Source Verification (Swete CSV, WLC Counts, BDB Homonyms)

### Swete LXX CSV Verification (`ch 1–7`)
- Every quoted Swete Greek phrase in `exegetical_note` across `ch 1–7` (including all shifted `ch 2` citations verified directly against `Hos.1:10–11, 2:1–23` in CSV) matches verbatim (differences limited solely to monotonic tonos vs. polytonic oxia/varia encoding).
- Boundary citations verified: `4:10` note → `τοῦ φυλάξαι πορνείαν` (spanning `Hos.4:10–11`); `5:15` note → `λέγοντες` (`Hos.6:1`); `6:10` note → `καὶ Ἰουδά` (`Hos.6:10`).
- `2:10` note cites `αἰσχύνη` explicitly as the Jewish *qere perpetuum* explanation for `בֹּשֶׁת` (distinct from Swete `Hos.2:8` `τῇ Βάαλ`).

### WLC Hapax & Frequency Claims Verified (`data/ot/`)
All frequency claims checked directly against WLC/OSHB JSON across all 39 OT books:
- `H5005` (`נַאֲפוּפֶיהָ`, `2:4`): OT `1×` (verified hapax).
- `H5040` (`נַבְלֻתָהּ`, `2:12`): OT `1×` (verified hapax).
- `H866` (`אֶתְנָה`, `2:14`): OT `1×` (verified hapax).
- `H5002` (`נְאֻם`, `2:15`): HOS `4×` (`2:15, 2:18, 2:23, 11:11`, verified).
- `H2617` (`חֶסֶד`, `2:21`): HOS `6×` (`2:21, 4:1, 6:4, 6:6, 10:12, 12:7`, verified).
- `H530` (`אֱמוּנָה`, `2:22`): Twelve `2×` (`HOS 2:22, HAB 2:4`, verified).
- `H3963` (`לֵתֶךְ`, `3:2`): OT `1×` (verified hapax).
- `H1847+H430` (`דַּעַת אֱלֹהִים`, `4:1`): OT `3×` (`HOS 4:1, 6:6; PRO 2:5`, verified).
- `H2184` (`זְנוּת`, `4:11`): HOS `2×` (`4:11, 6:10`, verified).
- `H3832` (`לָבַט`, `4:14`): OT `3×` (`HOS 4:14; PRO 10:8, 10`, verified).
- `H669` (`אֶפְרַיִם`, `4:17`): HOS `37×` (verified).
- `H6673` (`צָו`, `5:11`): OT `9×` (`HOS 5:11; ISA 28:10 [4×], 28:13 [4×]`, verified).
- `H1455` (`גָּהָה`, `5:13`): OT `1×` (verified hapax).
- `H3377` (`יָרֵב`, `5:13`): HOS `2×` (`5:13, 10:6`, verified).
- `H8111` (`שֹׁמְרוֹן`, `7:1`): HOS `6×` (`7:1, 8:5, 8:6, 10:5, 10:7, 14:1`, verified).
- **`H188` (`אוֹי`, `7:13`): HOS `2×` (`7:13, 9:12`) — DEFECT FOUND & FIXED** (note erroneously claimed `"its sole occurrence in Hosea"`).

### BDB Homonym Roman Numerals (`BrownDriverBriggs.xml`)
- **20/21** exact matches (`עָנָה I/III/IV`, `כָּרָה I/II/III`, `דָּמָה I/II`, `מָאַס I`, `עָזַב I`, `חֵלֶק I`, `צַר II`, `בָּעַר I`, `בָּלַל I`, `גּוּר II`).
- **`כֹּחַ` (`7:9` note): `mod="I"` is `chameleon` (`k.bb.ae`), `mod="II"` is `strength, power` (`k.bd.ab`) — DEFECT FOUND & FIXED.**

---

## 3. Itemized Surgical Edits Applied (`6` Edits across `4` Files)

| Ref | Field | Issue (Source-Verified) | Before | After |
|---|---|---|---|---|
| `HOS 1:6` | `dynamic` | Inserted `Yahweh` absent from MT `וַיֹּאמֶר לוֹ` (`0` `H3068`, breaking `25` count parity); also redundant `"no longer ... any longer"`. | `Yahweh told Hosea, … or pardon them any longer.` | `He told Hosea, … or pardon them at all.` |
| `HOS 1:9` | `dynamic` | Inserted `Yahweh` absent from MT `וַיֹּאמֶר` (`0` `H3068`, breaking `25` count parity); also doubled `"no longer"` where MT has stark `לֹא` (no `עוֹד`). | `Then Yahweh said, “Name him Not My People (Lo-Ammi), because you are no longer my people, and I will no longer be your God.”` | `Then he said, “Name him Not My People (Lo-Ammi), because you are not my people, and I will not be your God.”` |
| `HOS 2:25` | `dynamic` | `וְהוּא יֹאמַר` is `3ms` (`he`) with `אָמַר` (`say`), echoing symbolic child `Lo-Ammi`; `ODV` switched to plural `they` and `answer` (blurring `עָנָה` in vv. 23–24). | `and they will answer, “You are my God!”` | `and he will say, “You are my God!”` |
| `HOS 5:13` | `dynamic` | `ODV` silently adopted the consonantal redivision `מֶלֶךְ רַב` (`the great king`) in place of MT `מֶלֶךְ יָרֵב` (`King Jareb`) without alignment to `OAV`/`OLV` or disclosure in note. | `and sent envoys to the great king.` | `and sent envoys to King Jareb.` |
| `HOS 7:9` | `exegetical_note` | Misnumbered BDB homonym: `כֹּחַ I` (`k.bb.ae`) = `chameleon`; `strength/power` is `כֹּחַ II` (`k.bd.ab`). | `כֹּחַ I H3581` | `כֹּחַ II H3581` |
| `HOS 7:13` | `exegetical_note` | False uniqueness claim: `H188` (`אוֹי`) occurs **twice** in Hosea (`7:13` and `9:12`: `כִּי־גַם־אוֹי לָהֶם בְּשׂוּרִי מֵהֶם`). | `its sole occurrence in Hosea` | `the first of two occurrences in Hosea; cf. 9:12` |

---

## 4. Hygiene & Post-Edit Gate Check

- **Straight ASCII quotes (`"` / `'`):** `0` across all `100` verses (`OAV`, `OLV`, `ODV`, `exegetical_note`).
- **Curly quote balance:** `100%` balanced across chapter-level speech spans (`1:4–5`, `1:6–7`, `6:1–3` multi-verse speeches verified; `max_depth=1`).
- **`behold` / `shall` / contractions / `[...]` in `OLV` & `ODV`:** `0`.
- **Archaic diction / KJVisms in `OLV` & `ODV`:** `0` (only match is Hebrew name prefix `Lo-`).
- **Doubled words / stray `*` or `_`:** `0`.
- **Internal filenames / meta-language in `exegetical_note`:** `0`.
- **Post-edit `export_bible.audit_ot_chapter("HOS", ch, src, tr)`:** `([], [])` for all `ch` in `1..7`.
- **Post-edit `H3068` / `YHWH` / `Yahweh` parity:** Exact `25/25/25/25` across `ch 1–7`.
- **`auditor_model`:** `""` preserved across all `7` chapters for Pass 3.

**Verdict:** **PASS 2A COMPLETE — CLEAN FOR PASS 3.**
