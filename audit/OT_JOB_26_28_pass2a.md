# Pass 2A Fidelity Audit — Job (`JOB`) Chapters 26–28

- **Scope:** `JOB 26–28` (`65` verses, `476` WLC/OSHB tokens; `2` prose intros, `63` poetic verses, incl. Ch. 28 Wisdom Hymn)
- **Role:** Pass 2A Fidelity Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Sources Verified:** `data/ot/JOB/ch_26..28.json`, `sources/morphhb/wlc/Job.xml`, `data/ot/JOB/brief_JOB.md`, `data/ot/glossary_wisdom.json`, `CHARTER.md` v2.0, full OT WLC Strong’s index (`data/ot/*`)
- **Result:** **PASS** — `6` surgical source-verified edits applied across `ch_26..28.json`; `0` structural, lexical, Swete Greek, or hygiene defects remaining.

---

## 1. Hard Locks & Automated Gate Verification

| Check | Expected | Verified | Status |
|---|---|---|:---:|
| Prose vs. poetry | `2` prose (`26:1, 27:1`, `0` `\n`, ratio `≥ 0.85`), `63` poetry (`\n` parity) | `2` prose (`26:1` ODV min ratio `1.00`), `63` poetry (100% 3-tier `\n` parity) | PASS |
| `H3068` / `H3069` / `H3050` / `LORD` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | PASS |
| Sole `H136` in Job (`28:28`) | `Lord` across all 3 tiers | `Lord` in OAV/OLV/ODV (`445×` OT, `1×` JOB at `28:28`) | PASS |
| `26:6` `Sheol` + `Abaddon` | Both present across all 3 tiers | Both present in OAV/OLV/ODV | PASS |
| `28:22` `Abaddon` | Present across all 3 tiers | Present in OAV/OLV/ODV | PASS |
| `26:12` `Rahab` / `26:13` `fleeing serpent` | Present across all 3 tiers | Both present in OAV/OLV/ODV | PASS |
| `26:5` `רְפָאִים` (`H7496`) | Glossary-aligned | OAV `shades`, OLV `shades`, ODV `spirits of the dead` (explicitly authorized in `glossary_wisdom.json`) | PASS |
| `27:5` `תֻּמָּה` (`H8538`) | `integrity` across all 3 tiers | `integrity` in OAV/OLV/ODV | PASS |
| Masoretic *Ketiv/Qere* | `3` vv / `4` pairs (`26:12`, `26:14 [2×]`, `27:15`), Qere in main tiers | `3/3` vv, `4/4` pairs; Qere in all 3 tiers, both forms documented | PASS |
| DSS extant bounds | `11Q10` (`17:14–42:11`) only; no Hebrew DSS cited | Verified in `26:1, 27:1, 28:1` notes | PASS |
| Swete `LXX-B` verbatim quotes | 100% match vs. `data/ot/JOB/ch_26..28.json` | All chapter-local Greek quotes match verbatim (`Ἀβαδδών` cites `Rev 9:11`; `ἐπιστήμης` cites `28:12`) | PASS |
| Hygiene gates | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in OLV/ODV, `0` doubled words, `0` `*`/`_`, `0` meta-language | Clean (`28:3` ODV `"locked"` is literal English for buried ore, not meta-language) | PASS |
| `export_bible.audit_ot_chapter` | `([], [])` for chs. `26, 27, 28` | `26: ([], [])`, `27: ([], [])`, `28: ([], [])` | PASS |
| `verify_wisdom.verify_range("JOB", range(26, 29))` | `0` non-auditor issues, `0` warnings, `auditor_model == ""` | `issues`: missing `auditor_model` ×3 only; `warnings: []`; `kq_ok: 3/3 (4 pairs)`; `sheol_ok: 1`; `poetry: 63` | PASS |

---

## 2. Programmatic OT Frequency & Cross-Reference Checks

Every hapax, rarity, divine-name count, and WLC marker claim in `exegetical_note` was verified against `data/ot/` and `sources/morphhb/wlc/Job.xml`:
- **Hapax (`1×` OT):** `H6576` (`פַּרְשֵׁז`, `26:9`), `H7322` (`רוּף`, `26:11`), `H8235` (`שִׁפְרָה`, `26:13`), `H2137` (`זְכוּכִית`, `28:17`), `H1378` (`גָּבִישׁ`, `28:18`), and `H1099` (`בְּלִי־מָה`, `2×` tokens = `1` compound at `26:7`).
- **Rare counts:** `H8102` (`שֵׁמֶץ`, `2×`: `JOB 4:12, 26:14`), `H7805` (`שָׁזַף`, `3×`: `JOB 20:9, 28:7; SNG 1:6`), `H7830` (`שַׁחַץ`, `2×`: `JOB 28:8, 41:26`), `H7215` (`רָאמוֹת`, `2×`: `JOB 28:18; EZK 27:16`), `H2385` (`חֲזִיז`, `3×`: `JOB 28:26, 38:25; ZEC 10:1`), `H11` (`אֲבַדּוֹן`, `5×`: `JOB 26:6, 28:22, 31:12; PSA 88:12; PRO 15:11`), `H7585` (`שְׁאוֹל`, `8×` in `JOB`, final at `26:6`).
- **Chapter divine-name counts:** Ch. `26`: `0` divine names; Ch. `27`: `H410=4` (`2,9,11,13`), `H7706=4` (`2,10,11,13`), `H433=3` (`3,8,10`); Ch. `28`: `H430=1` (`23`), `H136=1` (`28`). `H4725` (`מָקוֹם`) confirmed at `28:1,6,12,20,23`.
- **Quoted Hebrew cross-references:** All 35+ referenced verses verified verbatim in `data/ot/`.
- **Special WLC markers:** `26:14` (`x-paseq`, `n="k"`, `x-samekh`), `27:9` (`x-paseq`), `27:13` (`2× x-paseq`), `28:3` (`x-paseq`), `28:4` (`x-paseq`), `28:11` (`n="1"` on `וְתַעֲלֻמָהּ`, `x-pe`), `28:19` (`x-pe`), `28:24` (`n="c"`), `28:26` (`n="v"` on `בַּעֲשֹׂתוֹ`), `28:28` (`x-paseq`, `x-samekh`).

---

## 3. Itemized Surgical Edits Applied (`6` total)

| # | Ref | Field | Issue Found | Edit Applied |
|---:|---|---|---|---|
| 1 | `JOB 26:9` | `exegetical_note` | `פַּרְשֵׁז` (`H6576`) called *“rare”* and *“Pilel”* only, despite `1×` OT count and OSHB `HVia` tagging | Tightened to *“the hapax quadriliteral verbal form פַּרְשֵׁז (H6576, ‘spreading out,’ cognate with פָּרַשׂ; parsed as Pilel or quadriliteral infinitive absolute; Swete LXX ἐκπετάζων)”* |
| 2 | `JOB 26:14` | `exegetical_note` | Imprecise phrasing for `Job.xml` `<note n="k">` | Clarified to *“also carrying a Leningrad Codex vs. BHS consonantal notation”* |
| 3 | `JOB 27:9` | `exegetical_note` | **Factual error:** stated Masoretic `x-paseq` stands *“after אֵל”*; `Job.xml` places it **between `יִשְׁמַע` and `אֵל`** | Fixed to *“A Masoretic paseq stands between יִשְׁמַע and אֵל (before אֵל) in the Leningrad Codex.”* |
| 4 | `JOB 27:23` | `dynamic` | Unnecessarily gendered *“Men”* and interpolated *“at his ruin”* (Hebrew `עָלֵימוֹ` = *“at him”*) | Revised to `“People clap their hands in mockery at him,\nand hiss him out of his own home.”` |
| 5 | `JOB 28:26` | `exegetical_note` | Generic reference to `Job.xml` `<note n="v">` without naming the marked word | Specified *“Note a minor Leningrad Codex vs. BHS vowel notation on בַּעֲשֹׂתוֹ.”* |
| 6 | `JOB 28:28` | `exegetical_note` | **Factual error:** stated verse is *“closed ... by a paseq and a samekh section break”*; `Job.xml` places `<x-paseq>` **between `וַיֹּאמֶר` and `לָאָדָם`** at the opening | Fixed to *“(with a Masoretic paseq between וַיֹּאמֶר and לָאָדָם at the opening, and closed by a samekh section break)”* |

---

## 4. Word-Ratio Watchlist (All Within `[0.85, 4.20]`)

- `26:1` ODV: `3/3 = 1.00` (`Then Job replied:`) — safe above `0.85`.
- `27:7` OLV: `19/5 = 3.80`; ODV: `18/5 = 3.60` — safe below `4.20`.
- All other `192` tier cells fall cleanly inside `[1.20, 3.50]`.

**Ready for Pass 3 adversarial & back-translation sign-off (`auditor_model` remains `""`).**
