# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 25–28

> **Scope:** `json/ot/EZK/ch_25.json` – `ch_28.json` (`4` chapters, `100` verses, `1,325` WLC tokens).
> **Governance:** `CHARTER.md` v2.0, `data\ot\EZK\brief_EZK.md`, `data\ot\glossary_major_prophets.json`.
> **Status:** Complete — **`5` surgical edits applied** (`ch_25`: `0`; `ch_26`: `1`; `ch_27`: `3`; `ch_28`: `1`). **`auditor_model: ""` preserved on all 4 chapters** (reserved for Pass 3).

---

## 1. Summary Metrics & Verified Ground Truth

| Check | Result | Verification Source |
|---|---|---|
| Chapters / Verses / Tokens | `4` ch / `100` vv (`17, 21, 36, 26`) / `1,325` tok | `sources/morphhb/wlc/Ezek.xml` & `data/ot/EZK/ch_25..28.json` |
| Divine Name Tokens (`H3068` / `H3069` / `H136`) | **`39/39/39`** (`H3068=15`, `H3069=24`, `H136=24`, `0` standalone `H136`, `0` `H3050`, `0` `LORD` / `Lord GOD`) | `Ezek.xml` — incl. Leningrad Codex holem spellings `יְהֹוִה` at `26:21` & `28:2` |
| Compound `אֲדֹנָי יְהוִה` Lock | `24/24/24` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | `glossary_major_prophets.json` |
| `בֶּן־אָדָם` (`H1121+H120`) | `6/6` (`25:2, 26:2, 27:2, 28:2, 28:12, 28:21`) — lowercase `son of man` (`OAV`/`OLV`), `mortal` (`ODV`) | `Ezek.xml` & glossary |
| Masoretic *Ketiv/Qere* | **`6/6`** (`25:7, 25:9, 27:3, 27:6, 27:15, 28:3`) — primary tiers follow *Qere*; both noted | `Ezek.xml` (`x-qere` tags) |
| Paragraph Markers (`petuchah` / `setumah`) | **`15/15`** (`3` `x-pe`: `25:14, 26:6, 28:19`; `12` `x-samekh`: `25:5, 7, 11, 17; 26:14, 18, 21; 27:36; 28:5, 10, 24, 26`) | `Ezek.xml` |
| `x-paseq` & WLC Notes | **`4/4`** `x-paseq` (`26:15, 26:16, 28:2, 28:25`); **`3/3`** `n="1"` (`25:7, 27:27 [בִדְקֵך], 27:29 [מֵאָנִיּוֹתֵיהֶם]`); **`1/1`** `n="a"` (`28:3 [מִדָּנִיֵּאל]`) | `Ezek.xml` |
| Poetry / Prose & Line Parity | **`27` poetic** (`27:3–9, 25–36; 28:12–19`) / **`73` prose**; 100% `\n` parity across `OAV`/`OLV`/`ODV` | `brief_EZK.md` §3 |
| Typography & Register Gates | `0` ASCII quotes, `0` unbalanced curly quotes, `0` stray `*` in notes, `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `word_ratio` within `[0.85, 4.20]` | Programmatic audit |
| BDB Roman-Numeral Homonyms | **`76/76` verified** (`1` error corrected at `28:13`: `II` → `III`; `0` remaining mismatches) | `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`) & `LexicalIndex.xml` |
| WLC OT/EZK Frequency & Hapax Claims | **`243/243` adjacent numeric claims verified** + `50+` hapax/sole-EZK/special-morph claims checked (K/Q double-count free) | Full 39-book `sources/morphhb/wlc/*.xml` scan |
| Swete LXX (`Eze` CSV) Citations | **`125/125` Greek quotes verified** (`0` mismatches), plus all omission/paraphrase notes checked (`27:31` confirmed blank `''` in Swete `LXX-B`; `28:13` confirmed 12 stones + `ἀργύριον καὶ χρυσίον`) | `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` |
| NT Citations (`SR.tsv`) | All cited verses verified (`Rev 18:3, 13, 15, 17–19, 21–22; 21:19–20; 2 Thess 2:4; Matt 11:21–22`); `1` precision edit at `27:33` | `sources/SR/SR.tsv` |

---

## 2. Key Cruces & Harmonization Audits

- **`EZK 25:4` `וְיִשְּׁבוּ` (`H3427`):** Verified sole Piel of `יָשַׁב` in the entire OT (`HC/Vpq3cp`).
- **`EZK 26:18` `הָאִיִּן` (`H339`):** Verified sole Aramaizing `-în` plural spelling of `אִי` in the OT.
- **`EZK 27:10–25` Trade Goods & Hapax Inventory:** All rare terms, hapax legomena, and geographic cruces (`27:6` `בַּת־אֲשֻׁרִים`/`בִּתְאַשּׁוּרִים`, `27:9` `גְבַל`, `27:11` `וְגַמָּדִים`, `27:14` `פָּרָשׁ II` `5× OT` equine sense, `27:15` K/Q `והובנים`/`וְהָבְנִים` + `דְדָן`/`Ῥοδίων`, `27:17` `פַּנַּג`, `27:18` `חֶלְבּוֹן`/`צַחַר`, `27:19` `וְדָן`/`עָשׁוֹת`, `27:20` `חֹפֶשׁ`/`רִכְבָּה`, `27:23` `כַּנֵּה`/`כִּלְמַד`, `27:24` fivefold hapax cluster) verified accurately against WLC XML and Swete `Eze` CSV.
- **`EZK 28:3` `מדנאל` / `מִדָּנִיֵּאל`:** Consistent with `EZK 14:14, 20` (`Daniel` in primary tiers following *Qere*; both biblical Daniel and Ugaritic Danel documented).
- **`EZK 28:8` `מְמוֹתֵי` (`H4463`):** Confirmed `strictly 2× OT` (`Jer 16:4; Ezek 28:8`) under *Qere* (the 3rd WLC XML tag on `Ketiv` `הממותתים` at `2 Kgs 11:2` is a `morphhb` mistag for `H4191`).
- **`EZK 28:13` Gemstone Harmonization (`EXO 28:17–20; 39:10–13`):** All 9 MT stones harmonize **9/9 verbatim** with Exodus (`אֹדֶם` carnelian, `פִּטְדָה` chrysolite, `יָהֲלֹם` quartz, `תַּרְשִׁישׁ` beryl, `שֹׁהַם` onyx, `יָשְׁפֵה` jasper, `סַפִּיר` lapis lazuli, `נֹפֶךְ` turquoise, `בָּרְקַת` emerald). Swete `LXX-B` verified to contain all 12 Exodus stones with `καὶ ἀργύριον καὶ χρυσίον` between rows 2 and 3.
- **`EZK 28:14, 16` Cherub Crux:** MT `אַתְּ־כְּרוּב מִמְשַׁח הַסּוֹכֵךְ` / `וָאַבֶּדְךָ כְּרוּב הַסֹּכֵךְ` vs. Swete LXX `σὺ μετὰ τοῦ χερούβ` / `καὶ ἤγαγέν σε τὸ χερούβ` verified exact; `28:15` pausal `הִבָּרְאָךְ` correctly identified as `2ms` in pause (despite OSHB `Sp2fs` tag).
- **`EZK 28:20` Egypt Sequence:** Verified **`7`** oracle headers in `EZK 29–32` (`29:1, 29:17, 30:1, 30:20, 31:1, 32:1, 32:17`).

---

## 3. Itemized Surgical Edits (`5` Total)

| # | Ref | Field | Before | After | Source / Rationale |
|---:|---|---|---|---|---|
| 1 | **`EZK 26:1`** | `exegetical_note` | `with the book’s sixth dated oracle:` | `with the book’s fifth dated oracle:` | `Ezek.xml` / `data/ot/EZK` has exactly **`5`** formal dated oracles in chs. 1–26 (`1:1–2`, `8:1`, `20:1`, `24:1`, `26:1`) |
| 2 | **`EZK 27:6`** | `dynamic` | `cypress wood inlaid with ivory` | `boxwood inlaid with ivory` | Botanical distinction from `27:5` `בְּרוֹשִׁים` (`cypress timber`) and harmonization with `27:6` `OAV`/`OLV`, `ISA 41:19`, and `ISA 60:13` (`תְּאַשּׁוּר` = `boxwood`) |
| 3 | **`EZK 27:16`** | `analytical` | `with turquoise [emerald],` | `with turquoise [carbuncle],` | Harmonizes `נֹפֶךְ` (`H5306`) bracket gloss with `EXO 28:18` and `EZK 28:13` (Swete LXX `ἄνθραξ`), avoiding collision with `בָּרְקַת`/`בָּרֶקֶת` (`emerald`) |
| 4 | **`EZK 27:33`** | `exegetical_note` | `(ἐπλούτησαν ‘grew rich’)` | `(ἐπλούτησαν / οἱ πλουτήσαντες ‘grew rich / who grew rich’)` | Verified against `sources/SR/SR.tsv`: `Rev 18:3, 19` = `ἐπλούτησαν`; `Rev 18:15` = `οἱ πλουτήσαντες` |
| 5 | **`EZK 28:13`** | `exegetical_note` | `BDB עֵדֶן II H5731b` | `BDB עֵדֶן III H5731b` | Verified in `BrownDriverBriggs.xml` (`mod=`): `I` = `H5730a` (*luxury/delight*), `II` = `H5731a` (Levite name), **`III` = `H5731b`** (district of the garden of YHWH) |

*(No edits needed in `ch_25.json`.)*

---

## 4. Post-Edit Verification Output

- `export_bible.audit_ot_chapter("EZK", ch, src, tr)` for `ch 25..28`:
  - `ch_25` (`auditor_model=''`, `17` vv): **`([], [])`**
  - `ch_26` (`auditor_model=''`, `21` vv): **`([], [])`**
  - `ch_27` (`auditor_model=''`, `36` vv): **`([], [])`**
  - `ch_28` (`auditor_model=''`, `26` vv): **`([], [])`**
- `audit_bdb_exact.py`: **`Checked 76 BDB citations; found 0 potential Roman-numeral mismatches.`**
- `verify_major_prophets.py EZK` (filtered to `EZK 25..28`): **0 errors and 0 warnings** except the 4 expected `missing auditor_model` notices:
  - `[ERR] EZK 25: missing auditor_model`
  - `[ERR] EZK 26: missing auditor_model`
  - `[ERR] EZK 27: missing auditor_model`
  - `[ERR] EZK 28: missing auditor_model`
