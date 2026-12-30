# Pass 2A: Fidelity & Lexical Audit — 2 Samuel (`2SA`) Chapters 8–11

- **Scope:** `2SA` chapters `8–11` (`77` verses, `1,240` WLC/OSHB tokens)
- **Files audited:** `translations/ot/2SA/ch_08.json` – `ch_11.json`
- **Sources verified:** `data/ot/2SA/ch_08.json` – `ch_11.json` (WLC/OSHB MT + Swete LXX Codex Vaticanus `[B]`), `data/ot/2SA/brief_2SA.md`, `data/ot/glossary_historical.json`
- **`auditor_model` status:** Retained `""` (Pass 3 stamps)
- **Mandatory `export_bible.audit_ot_chapter` result:** `(0, 0)` on all 4 chapters (`8, 9, 10, 11`)

---

## 1. Quantitative Ground-Truth Verification

| Ch | Vv | Tokens | `H3068` (Src / OAV / OLV / ODV) | `H3069` | `H430` | `H136` | `H3050` | K/Q (v/p) | LXX Aligned | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---:|---|---:|---|
| 8 | 18 | 262 | **3 / 3 / 3 / 3** (`8:6, 11, 14`) | 0 | 0 | 0 | 0 | 1/1 (`8:3`) | 18/18 | `""` |
| 9 | 13 | 222 | **0 / 0 / 0 / 0** | 0 | 1 (`9:3`) | 0 | 0 | 0/0 | 13/13 | `""` |
| 10 | 19 | 314 | **1 / 1 / 1 / 1** (`10:12`) | 0 | 1 (`10:12`) | 0 | 0 | 1/1 (`10:9`) | 19/19 | `""` |
| 11 | 27 | 442 | **1 / 1 / 1 / 1** (`11:27`) | 0 | 0 | 0 | 0 | 1/2 (`11:24`)* | 27/27 | `""` |
| **Total** | **77** | **1,240** | **5 / 5 / 5 / 5** | **0** | **2** | **0** | **0** | **3/4** | **77/77** | `""` |

*\*Plus WLC quiescent-aleph anomaly `הַמַּלְאֿכִים` at `11:1` (documented with marginal `Ketiv` `הַמַּלְאָכִים` vs `Qere` `הַמְּלָכִים` in `exegetical_note`; primary tiers follow `kings`).*

- Zero all-caps `LORD` across all tiers and notes.
- Zero straight ASCII quotes, zero stray markdown italics, zero `[...]` brackets in `OLV`/`ODV`.
- Multi-verse curly double quotes balanced across every chapter (`9:9–10`, `10:11–12`, `11:19–21`, `11:23–24`).
- Zero `4Q52` / `4QSamᵇ` citations; Qumran notes strictly stay within extant `4Q51` (`4QSamᵃ`) bounds per `brief_2SA.md`.

---

## 2. Key Cruces & Glossary Audit

- **`2SA 8`:**
  - `H5178` (`נְחֹשֶׁת`, `8:8, 10`): rendered `bronze` across all 3 tiers.
  - `H1116` (`בָּמָה`): `0×` in `2SA 8–11`.
  - `8:15` (`מִשְׁפָּט וּצְדָקָה`, `H4941` + `H6666`): `justice and righteousness` across all 3 tiers.
  - `8:16–18` royal titles: `over the army [host]` (`H6635`), `recorder`, `priests` (`H3548` — preserved literally on David’s sons in `8:18` without harmonization!), `scribe`/`secretary`.
- **`2SA 9`:**
  - `H2617` (`חֶסֶד`, `9:1, 3, 7`): consistently locked (`steadfast-love [kindness]` / `kindness` / `covenant kindness`).
  - `H7272` (`רֶגֶל`, `9:3, 13`; also `11:8`): dual `רַגְלָיִם` (`9:3`) and `שְׁתֵּי רַגְלָיו` (`9:13`) faithfully rendered as crippled/lame in both feet.
- **`2SA 10`:**
  - `H2617` (`חֶסֶד`, `10:2` 2×) properly locked.
  - `10:9` K/Q (`בישראל` / `יִשְׂרָאֵל`) follows *Qere* and documents both in `exegetical_note`.
  - `10:11` `Sp2fs` pausal mis-tag (`לָךְ`) and `Vqq3fs` mis-tag (`וְהָיִתָה`) correctly rendered masculine singular.
- **`2SA 11`:**
  - `11:1` `הַמַּלְאֿכִים` aleph anomaly documented accurately alongside `1 Chr 20:1` and Swete LXX (`B`).
  - `kaige` (`βγ`) recensional shift at `11:2` explicitly documented in `exegetical_note`; all 4 `καί γε` occurrences verified verbatim against Swete `LXX-B` (`11:12, 17, 21, 24`).
  - `11:4` `מִתְקַדֶּשֶׁת מִטֻּמְאָתָהּ` (`H6942` + `H2932`) accurately rendered as ritual purification.
  - `11:22` major Swete `LXX-B` plus verified character-for-character against source `lxx_text`.
  - `11:24` double K/Q (`ויראו`/`וַיֹּרוּ`, `המוראים`/`הַמּוֹרִים`) follows *Qere* and documents both pairs.
  - `11:27` `evil in the eyes of Yahweh` now preserved identically across all 3 tiers (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`).

---

## 3. Itemized Surgical Edits Applied

| Ref | Tier / Field | Before | After | Reason |
|---|---|---|---|---|
| `8:2` | `analytical` | `and [the] fullness of one cord to keep-alive.` | `and [the] fullness of the cord [one length] to keep-alive.` | Faithful to definite singular `הַחֶבֶל`; marks implicit `one length` in brackets. |
| `8:4` | `exegetical_note` | `(‘from him’ / ‘from it’; Swete τῶν αὐτοῦ)` | `(‘from him’ [Swete τῶν αὐτοῦ] and ‘from it’ [Swete ἑαυτῷ, ‘for himself’])` | Distinguishes Swete `LXX-B` rendering of the second `מִמֶּנּוּ`. |
| `8:11` | `literary` | `dedicated` (2×) | `consecrated` (2×) | Tightens lock to glossary `H6942` (`make holy / consecrate`). |
| `8:14` | `exegetical_note` | `...ἐν πάσῃ τῇ Ἰδουμαίᾳ).` | `...ἐν πάσῃ τῇ Ἰδουμαίᾳ, and reads δοῦλοι τῷ βασιλεῖ, ‘servants to the king’ for MT עֲבָדִים לְדָוִד).` | Records verified Swete `LXX-B` variant (`τῷ βασιλεῖ` vs `לְדָוִד`). |
| `9:2` | `analytical` | `“Your servant [is he].”` | `“[I am] your servant.”` | Fixes 3ms `[is he]` on Ziba’s 1cs self-identification `עַבְדֶּךָ` (cf. `LXX-B` `Ἐγὼ δοῦλος σός`). |
| `9:10` | `dynamic` | `to provide food for your master’s household.` | `to provide food for your master’s grandson to eat.` | Preserves singular `לְבֶן־אֲדֹנֶיךָ` and `וַאֲכָלוֹ`; removes unattested `household`. |
| `10:2` | `literary` | `So David sent messengers by the hand of his servants to console him concerning his father.` | `So David sent by the hand of his servants to console him concerning his father.` | Removes unattested addition `messengers` (absent in `2SA 10:2` MT/`LXX-B`; added in `1 Chr 19:2`). |
| `10:2` | `exegetical_note` | `Note WLC x-paseq divider` | `Note WLC paseq divider` | Public note hygiene: removes raw XML key `x-paseq`. |
| `11:2` | `exegetical_note` | `(note WLC x-paseq divider)` | `(note WLC paseq divider)` | Public note hygiene: removes raw XML key `x-paseq`. |
| `11:11` | `literary` | `and as your very life lives,` | `and as your soul lives,` | Removes tautological `life lives`; locks glossary `H5315` (`נֶפֶשׁ`: `life / soul`). |
| `11:25` | `dynamic` | `Speak warmly to encourage him.”` | `And be sure to encourage him.”` | Removes unattested softening `warmly` from bare `וְחַזְּקֵהוּ`. |
| `11:27` | `dynamic` | `But the thing David had done deeply displeased Yahweh.` | `But what David had done was evil in the eyes of Yahweh.` | Restores moral verdict `רַע` (`evil`) and exact `בְּעֵינֵי יְהוָה` reversal of `11:25`. |

---

## 4. Verification Output

Re-run of `export_bible.audit_ot_chapter` and `auditor_model` check after all edits — confirmed in session output (`(0, 0)` / `([], [])` on all 4 chapters, `auditor_model == ""`).
