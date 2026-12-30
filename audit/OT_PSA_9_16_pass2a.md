# Pass 2A Audit Report — Psalms 9–16 (`PSA`, Batch `B2`)

> **Scope:** `translations/ot/PSA/ch_09.json` – `ch_16.json` (`8` chapters, `84` MT verses, `754` WLC tokens).  
> **Primary Sources Verified:** `sources/morphhb/wlc/Ps.xml` (+ full WLC OT XML corpus for frequency counts), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` homonyms), `sources/HebrewLexicon/LexicalIndex.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (true aligned Swete `Psa 9:1–15:11`, bypassing corrupted `data/ot/PSA/ch_09..16.json` `lxx_text`), `sources/SR/SR.tsv` (NT citations), `data/ot/PSA/brief_PSA.md`, and `data/ot/glossary_wisdom.json`.  
> **Stamp:** `auditor_model` left **`""`** on all `8` chapters (Pass 3 only).

---

## 1. Hard-Lock & Structural Verification Matrix

| Gate / Metric | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / MT Verses / WLC Tokens | `8` / `84` / `754` | `8` / `84` / `754` | PASS |
| Prose Standalone Superscriptions (`is_poetry: false`, `0` `\n`) | `3` (`9:1, 12:1, 13:1`) | `3` (`9:1, 12:1, 13:1`) | PASS |
| Poetic Verses (`is_poetry: true`, `l_oav == l_olv == l_odv >= 2`) | `81` | `81` | PASS |
| `H3068` (`יְהֹוָה` / Tetragrammaton) | `37` (`OAV: YHWH`, `OLV/ODV: Yahweh`) | `37` / `37` / `37` (`0` `LORD`) | PASS |
| Per-chapter `H3068` lists | `9:9, 10:5, 11:5, 12:5, 13:3, 14:4, 15:2, 16:4` | Exact match | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`שְׁאוֹל` → `Sheol` across all 3 tiers) | `2/2` (`9:18, 16:10`) | `2/2` | PASS |
| `H5542` (`סֶלָה` → dedicated line across all 3 tiers) | `2/2` (`9:17` `Higgaion. Selah`; `9:21` `Selah`) | `2/2` | PASS |
| Masoretic *Ketiv/Qere* (`6v/7p`, Qere in tiers, K & Q in note) | `#3–#9` (`9:13, 9:19, 10:5, 10:10 [2×], 10:12, 11:1`) | `6v/7p` (`kq_ok: 6/6, kq_pairs: 7`) | PASS |
| `16:2` non-compound `H3068 + H136` | Distinct Indirect Object + Predicate | Verified (`l/3068` + `136`) | PASS |
| `16:10` `חֲסִידְךָ` (`n="v"`) & `שַׁחַת` | Singular in L (`חֲ֝סִידְ/ךָ֗`), `the Pit` vs. LXX `διαφθοράν` | Verified | PASS |
| `13:6` [`EV 13:5–6`] split | `4` poetic lines, exact parity, noted | Verified (`KJV:Ps.13.5` / `13.6`) | PASS |
| Charter formatting (`[...]`, ASCII quotes, balanced curly quotes, markdown `*`/`_`, `ODV shall`/contractions, doubled words, `leper`/`leprosy`) | `0` errors | `0` errors (multi-verse quote `11:1–11:3` and possessives `10:3, 11:4, 14:7` valid) | PASS |
| `auditor_model` | `""` on all `8` files | `""` on all `8` files | PASS |

---

## 2. Primary-Source Apparatus & Philological Checks

- **BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml` `mod=` + `LexicalIndex.xml`):** Every `BDB <lemma> I/II/III` citation across all `8` chapters verified directly against `BrownDriverBriggs.xml` `mod=` attributes and `"distinct from ..."` cross-checks (including `עֶלְיוֹן II`, `מָחָה I–III`, `עִיר II`, `תִּקְוָה II`, `הָלַל II`, `חָצֵר II`, `חֶלְקָה II`, `יֶתֶר II`, `גּוּר I–III`, `עַד III`, `צַר III`, `מָהַר I/III`, `כָּבוֹד II`, `שָׁוָה II`, `אֵת I/II`). **100% match** except the `H2426` vs `H2428` conflation noted in §3.
- **Morphology & Verb Stems (`Ps.xml`):** Programmatic cross-check of all stem/tense/form labels (`Qal`, `Niphal`, `Piel`, `Pual`, `Hiphil`, `Hithpael`, `Polel`, `qatal`, `yiqtol`, `cohortative`, `jussive`, `imperative`, `participle`, `infinitive`) in `exegetical_note` returned **`0` mismatches**.
- **Word-Frequency & Hapax Claims (Full WLC OT XML Corpus):** Verified all hapax claims (`12:2` `פָּסַס II` `H6461`, `12:7` `עֲלִיל` `H5948`, `12:9` `זֻלּוּת` `H2149`, `16:6` `שָׁפְרָה` `H8231` — all `1×` OT, `0` ketiv) and rare-word counts (`H1790`, `H7913`, `H8496`, `H2414`, `H8356`, `H1584`, `H444`, `H4387`, `H603`, `H2152`, `H1902`, `H5520`, `H5970`, `H2167`, `H1605`, `H4869`, `H2883`, `H2098`, `H5367`, `H5810`, `H4172`, `H1814`, `H6315`, `H3993`, `H4565`, `H6206`, `H652`, `H6079`, `H1614`, `H4521`, `H7701`, `H2212`, `H7659`, `H3015`, `H5036`, `H8259`, `H4268`, `H4171`, `H5392`, `H6094`, `H4490`, `H2506`, `H5273`, `H7845`, `H7648`). Three K/Q-sensitive precision items fixed in `10:10` and `11:2` (§3).
- **WLC `x-paseq` Locations:** All `24` verses with `x-paseq` in `Ps 9–16` (`9:7, 17, 21; 10:2, 3, 5, 8, 9, 13 [2×], 14 [3×]; 11:1, 4; 12:3, 5, 8; 13:2, 3, 6; 14:5; 15:3, 4, 5; 16:9, 10`) match `Ps.xml` verbatim.
- **Swete LXX (`00-Swete_versification.csv` / `01-Swete_word_with_punctuations.csv`):** Every Greek citation verified directly against `Swete Psa 9:1–15:11` (noting `MT 9:1–21 = Swete 9:1–21`, `MT 10:1–18 = Swete 9:22–39`, `MT 11–16 = Swete 10–15`, `14:3` = `Swete 13:3` 8-line catena, and `16:2` = `Swete 15:2` omitting colon 2). `0` mismatches.
- **NT Citations (`sources/SR/SR.tsv`):** Verified verbatim against `SR.tsv`: `Acts 17:31` (`9:9`), `Rom 3:14` (`10:7`), `Rom 3:11` (`14:2`), `Rom 3:10–12` (`14:3`), `Acts 2:25` (`16:8`), `Acts 2:26` (`16:9`), `Acts 2:27, 31` & `Acts 13:35` (`16:10`), `Acts 2:28` (`16:11`). `0` mismatches.
- **DSS Bounds:** `0` Qumran / `5/6ḤevPs` citations present in `PSA 9–16`.
- **Other Cross-References Verified Against WLC XML:** `Dan 3:32; 4:24; 6:2` (`16:6`), `1 Chr 12:34` (`12:3`), `1 Kgs 8:48; Job 42:2; Ps 140:13` (`16:2`), `Job 20:23; 27:23` (`11:7`), `Ps 53:2–7` doublet (`14:1–7`), `Ps 9–10` acrostic initials.

---

## 3. Surgical JSON Edits Applied (`2` Files, `2` Verses)

1. **`translations/ot/PSA/ch_10.json` — `PSA 10:10` (`exegetical_note`):**
   - **Strong’s / BDB Correction:** Changed `חֵיל H2426 ‘host, band’` → **`construct חֵיל of חַיִל, H2428, ‘host, band, force’ [BDB h.bg.ab; distinct from BDB חֵל/חֵיל ‘rampart, fortress,’ H2426, though Strong’s conflates ‘army’ under H2426]`**. (Verified: in `BrownDriverBriggs.xml` & `LexicalIndex.xml`, `h.bf.ae` `H2426` = *rampart, fortress*; `h.bg.ab` `H2428` = *strength, efficiency, wealth, army / force*.)
   - **Token Count Precision:** Changed `within six tokens` → **`within five Masoretic Ketiv tokens (six Qere words)`**.
   - **K/Q Corpus-Count Transparency:** Clarified `H1794` (`דָּכָה`) as **`4× non-ketiv in WLC [Ps 38:9; 44:20; 51:10, 19] plus this K/Q = 5× OT, all in Psalms`**, and `H3512` (`כָּאִים`) as **`adj. כָּאֶה H3512b ‘cowed, disheartened, crushed,’ sole adjective occurrence in BDB/WLC; verbal root כָּאָה H3512a occurs 3× non-ketiv in WLC [Ezek 13:22; Ps 109:16; Dan 11:30], giving 4× OT, 2× Psalms incl. this Qere`**.
2. **`translations/ot/PSA/ch_11.json` — `PSA 11:2` (`exegetical_note`):**
   - **K/Q Corpus-Count Transparency:** Clarified `H1119` (`בְּמוֹ`) as **`8× non-ketiv in WLC plus Isa 25:10 Qere בְּמוֹ = 9× OT, sole Psalms occurrence; Job 9:30 reads Ketiv במו / Qere בְּמֵי`**.

*(All `analytical`, `literary`, and `dynamic` tier texts required **0** changes; all `16:10` and `9–16` translations are faithful to MT/WLC and Charter v2.0.)*

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(9, 17))`:**
  - `chapters: 8`, `verses: 84`, `poetry: 81`, `h3068: 37`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 37`, `olv_yahweh: 37`, `odv_yahweh: 37`, `sheol_ok: 2`, `kq_ok: 6`, `kq_total: 6`, `kq_pairs: 7`, `auditor_ok: 0`
  - `warnings: []`, `info: []`
  - `issues`: **only** the `8` expected `missing auditor_model` notices (`PSA 9` – `PSA 16`).
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch 9..16`):**
  - `ch_09` – `ch_16`: **`errors=[] warnings=[]`** on all `8` chapters (`auditor_model=''` preserved).
