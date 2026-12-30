# Pass 2A Audit Report — Proverbs (`PRO`) Chapters 25–27

- **Scope:** `translations/ot/PRO/ch_25.json` – `ch_27.json` (`3` chapters, `83` verses: `28 + 28 + 27`; `1` prose [`25:1`], `82` poetic)
- **Pass:** 2A — Exegetical, Morphological, Lexical & Apparatus Fidelity Audit
- **Charter:** `CHARTER.md` v2.0 (clean-room sources only)
- **Primary Sources Verified Against:**
  - `sources/morphhb/wlc/Prov.xml` and full WLC XML corpus (`sources/morphhb/wlc/*.xml`)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`) & `LexicalIndex.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Pro.25:1–27:27`, incl. `[1]` additions)
  - `sources/SR/SR.tsv` (`Luke 14:8–10`, `Rom 12:20`, `2 Pet 2:22`, `Jas 4:13–14`, `Rev 9:11`)
  - `data/ot/PRO/ch_25.json`–`ch_27.json`, `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`
- **`auditor_model`:** Preserved as `""` on all three chapters (Pass 3 stamps it).

---

## 1. Summary of Quantitative Checks

| Check | Result | Detail |
|---|---|---|
| Verses / Prose vs. Poetry | **PASS (`83` vv: `1` prose / `82` poetic)** | `25:1` `is_poetry: false` (0 `\n`); `82` poetic with exact `OAV`/`OLV`/`ODV` `\n` parity |
| Divine Name (`H3068`) | **PASS (`1/1/1`, `0` `LORD`)** | `25:22`: `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); `0` in chs. 26–27 |
| `H430` / `H7585` / `H113` | **PASS** | `25:2` `God` (`H430`); `27:20` `Sheol` + `Abaddon` (`H7585` + `H10` Qere); `25:13; 27:18` human `master` (`H113`) |
| Masoretic *Ketiv/Qere* | **PASS (`8/8`)** | `25:24; 26:2; 26:21; 26:24; 27:10; 27:15; 27:20` (`ואבדה`/`וַאֲבַדּוֹ`); `27:24` — all follow Qere in primary tiers & explain both forms |
| False `Sp2fs` Note | **PASS (`1/1`)** | `25:22` `לָךְ` tagged `HR/Sp2fs` in `ch_25.json` and `Prov.xml`; correctly flagged as pausal `2ms` |
| Masoretic Paragraphing | **PASS** | `is_paragraph_start`: `25:1, 14, 21; 26:1, 22; 27:1, 23`; closing `x-pe` (`petuchah`): `25:13, 20; 26:21; 27:22` |
| Masoretic `paseq` Locations | **5 FIXED (`25:1, 26:1, 27:14, 27:22, 27:27`)** | `25:13` (`שֶׁלֶג`) & `25:20` (`בֶּגֶד`) were correct; 5 other notes cited the wrong preceding word (see §2) |
| Cantillation Accents Cited | **PASS** | Verified `ole-weyored` (`25:7, 8`), `revia` (`25:13; 27:10, 27`), `atnach` (`25:7, 8, 13, 20; 27:10, 22, 27`) |
| BDB Roman-Numeral Homonyms | **PASS** | All `40+` `BDB` homonym citations checked against `BrownDriverBriggs.xml` (`mod=`) — incl. `כָּבוֹד II`, `כּוּן I`, `בֶּגֶד II`, `חֶבֶר I`, `חֲלִי I`, `צִיר II/III`, `צִנָּה II`, `נָשִׂיא II`, `חָסַד II`, `עָדָה I`, `שָׁנָה III`, `תִּקְוָה II`, `דְּרוֹר II`, `סוּס II`, `גֵּו I`, `זֵק I`, `רָמָה II`, `צָפָה II`, `חָנַן I`, `גָּלַל II`, `כָּרָה I`, `עָנָה I`, `שָׁוָה I`, `קָצָה I`, `צָרַר I`, `הָלַל II`, `עָזַב I`, `חָרַף I`, `חָבַל I`, `חָדָה I`, `עָתַר II`, `זוּר I`, `חָצִיר II`, `רַב III`, `נָדַד I` |
| WLC OT/PRO Counts & Hapax | **1 FIXED (`25:19`)** | All `~90` exact counts, OT hapax claims, and `Nithpael` (`VD`) refs (`Deut 21:8; Ezek 23:48; Prov 27:15`) verified; `25:19` clarified (see §2) |
| OSHB Gloss Traps Flagged | **PASS** | Confirmed raw `data/ot/PRO/ch_25..27.json` glosses at `25:14, 18, 20; 26:3, 4, 5, 14, 18, 25; 27:1, 10, 12, 13, 27` |
| Swete LXX (`Pro` CSV) | **PASS** | All Greek citations & all 5 `[1]` additions (`25:10, 20; 26:11; 27:20, 21`) verified verbatim against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` |
| NT Citations (`SR.tsv`) | **PASS (1 precision tweak at `25:21`)** | Verified `Luke 14:8–10` (`25:6–7`), `Rom 12:20` (`25:21–22`), `2 Pet 2:22` (`26:11`), `Jas 4:13–14` (`27:1`), `Rev 9:11` (`27:20`) |
| DSS Bounds (`4Q102`/`4Q103`) | **PASS (`0` cited)** | All 3 chapter overviews accurately note zero surviving Qumran fragments (`4Q103` ends at `15:31`) |
| Formatting / Charter Gates | **PASS (`0` defects)** | `0` straight ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/`LORD`, `0` `hell`/`grave`/`leprosy`, `0` stray markdown `*` in notes |

---

## 2. Exact Surgical Edits Applied (`9` Edits in `exegetical_note` Only)

No primary-tier English text (`analytical`, `literary`, `dynamic`), `is_poetry` flag, `\n` line break, pericope header, or `auditor_model` field required alteration.

### `translations/ot/PRO/ch_25.json` (`4` edits)
1. **`PRO 25:1`** — Fixed `x-paseq` position (`Prov.xml` lines 6541–6542): `WLC marks paseq after שְׁלֹמֹה` → `WLC marks paseq after אַנְשֵׁי`.
2. **`PRO 25:19`** — Corrected imprecise “two Old Testament hapax legomena” claim: clarified that `H7465` (`רֹעָה`) and `H4154` (`מוּעָדֶת`) are Strong’s hapax entries (`1×` each in WLC) representing rare forms of **BDB `רָעַע II` (`H7489b`, `8×` elsewhere in the OT)** and **`מָעַד` (`H4571`, `6×` elsewhere in the OT)**, and specified `Qal passive participle` (`HVQsfsa`) on `מוּעָדֶת`.
3. **`PRO 25:21`** — Added precision to `Rom 12:20` comparison against `SR.tsv`: `word-for-word in Rom 12:20` → `word-for-word (with introductory Ἀλλὰ) in Rom 12:20`.
4. **`PRO 25:24`** — Distinguished `6:14` inside the K/Q cross-reference (`Prov.xml`): `same K/Q pattern as 6:14; 18:19; 21:19; 23:29; 26:21; 27:15` → `same Qere pattern as 6:14 [defective Ketiv מדנים, Qere tagged H4066]; 18:19; 21:19; 23:29; 26:21; 27:15`.

### `translations/ot/PRO/ch_26.json` (`2` edits)
5. **`PRO 26:1`** — Fixed `x-paseq` position (`Prov.xml` lines 6807–6808): `WLC marks paseq after בַּקָּצִיר` → `WLC marks paseq after כַּשֶּׁלֶג`.
6. **`PRO 26:17`** — Noted WLC/OSHB tagging discrepancy on `עֹבֵר` (`Prov.xml` tags `עֹבֵר` as `5674 b` rather than `5674 a`): `Qal participle עֹבֵר (‘a passerby,’ lexically H5674a, though WLC/OSHB tags it H5674b by assimilation to the following verb—...)`.

### `translations/ot/PRO/ch_27.json` (`3` edits)
7. **`PRO 27:14`** — Fixed `x-paseq` position (`Prov.xml` lines 7171–7172): `WLC marks paseq after גָּדוֹל` → `WLC marks paseq after רֵעֵהוּ`.
8. **`PRO 27:22`** — Fixed `x-paseq` position (`Prov.xml` lines 7243–7244): `WLC marks paseq after בְּתוֹךְ` → `WLC marks paseq after הָאֱוִיל`.
9. **`PRO 27:27`** — Fixed `x-paseq` position & clause order (`Prov.xml` lines 7288–7289): `revia on עִזִּים, paseq after לְלַחְמְךָ, and atnach on בֵּיתֶךָ` → `paseq after וְדֵי, revia on עִזִּים, and atnach on בֵּיתֶךָ`.

---

## 3. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PRO", range(25, 28))`:**
  ```text
  {'book': 'PRO', 'chapters': 3, 'verses': 83,
   'issues': ['PRO 25: missing auditor_model', 'PRO 26: missing auditor_model', 'PRO 27: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 1, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 1, 'olv_yahweh': 1, 'odv_yahweh': 1,
   'poetry': 82, 'sheol_ok': 1, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 8, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)`:**
  - `CH 25` (`auditor_model=''`): `([], [])`
  - `CH 26` (`auditor_model=''`): `([], [])`
  - `CH 27` (`auditor_model=''`): `([], [])`
