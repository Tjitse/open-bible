# Pass 2A Fidelity Audit Report — Daniel (`DAN`) Chapters 10–12

- **Scope:** `DAN 10:1–12:13` (`3` chapters, `79` verses, `1,130` WLC/OSHB Hebrew tokens; final Daniel batch!)
- **Governance:** `CHARTER.md` v2.0, `data/ot/DAN/brief_DAN.md`, `data/ot/glossary_major_prophets.json`
- **Primary Sources Verified Against:**
  - `sources/morphhb/wlc/Dan.xml` (plus full OT WLC XML corpus for frequency/hapax/phrase counts)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` & `HebrewStrong.xml`
  - `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (**both** Old Greek `Dan` **and** Theodotion `Dat`)
  - `sources/SR/SR.tsv` (NT Greek echoes)
- **Status:** **`9` surgical edits applied across `ch_10.json`–`ch_12.json` (`3` per chapter).** `auditor_model` intentionally left `""` on all 3 chapters (reserved for Pass 3).

---

## 1. Quantitative Ground Truth & Hard-Lock Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `3` ch / `79` vv / `1,130` tok | `3` ch (`21` + `45` + `13` = `79`) / `1,130` tok (`342` + `611` + `177`) | PASS |
| Language | 100% Biblical Hebrew | 100% Hebrew (`0` Aramaic tokens) | PASS |
| Divine names (`H3068` / `H3069` / `H3050` / `H136`) | `0` / `0` / `0` / `0` | `0` / `0` / `0` / `0` (`0` `YHWH`/`Yahweh`/`LORD` in main text) | PASS |
| `H113` `אֲדֹנִי` (lowercase `my lord`) | `5×` | `5×`: `10:16`, `10:17` (`2×`), `10:19`, `12:8` — all lowercase `my lord` | PASS |
| `H430` `אֱלֹהִים` | `4×` | `4×`: `10:12`, `11:8`, `11:32`, `11:37` | PASS |
| `H410` `אֵל` | `3×` | `3×`: `11:36` (`3×`: `אֵל`, `אֵל`, `אֵלִים`) | PASS |
| `H433` `אֱלוֹהַּ` | `4×` | `4×`: `11:37`, `11:38` (`2×`), `11:39` | PASS |
| Masoretic *Ketiv/Qere* | `4` vv / `6` pairs | `11:10` (`3×`: `ובנו`/`וּבָנָיו`, `ויתגרו`/`וְיִתְגָּרֶה`, `מעזה`/`מָעֻזּוֹ`), `11:12` (`ירום`/`וְרָם`), `11:18` (`וישב`/`וְיָשֵׂם`), `11:39` (`הכיר`/`יַכִּיר`) — `Qere` in primary text, verbatim K/Q in `exegetical_note` | PASS |
| Paragraph markers (`Dan.xml`) | `pe`: `10:3, 21; 12:3, 8`; `samekh`: `12:2` | All `5` accurately noted | PASS |
| Prose / line-break lock | `79/79` `is_poetry: false`, `0` `\n` | `79/79` `false`, `0` `\n` | PASS |
| Typography & register | `0` ASCII quotes, balanced curly quotes, `0` `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` ASCII `->`, `0` bare OXIA, `0` stray `.` after `;`/`·` | All `0` violations across `ch 10–12`; word ratios inside `[0.85, 4.20]` on all `79` vv | PASS |
| Unverified DSS claims | `0` | `0` (`Dead Sea` in `11:45` and `scroll` in `12:4` only) | PASS |
| `auditor_model` | `""` (Pass 2A lock) | `""` on `ch_10.json`, `ch_11.json`, `ch_12.json` | PASS |

---

## 2. Swete `Dan` (OG) vs. `Dat` (Th) & `SR.tsv` Verification

- **Greek quote extraction:** `205` Greek spans extracted across `DAN 10–12` `exegetical_note` fields.
- **Exact NFC matches (ignoring punctuation, citation-form acute vs. contextual grave):** `200` direct single-verse matches; remaining `11` manually inspected against `swete_dan_dat_10_12.txt` and `sr_nt_refs.txt`:
  - `10:1` `τὸ πλῆθος τὸ ἰσχυρόν`, `10:7` `φόβος ἰσχυρός`, `10:13` `στρατηγός`, `11:4` `ἀλκήν`, `11:33` `οἱ συνετοί`, `11:38` `θεὸν μαωζείν` (`Dat` `μαωζεὶν`), `11:41` `ἀρχή`, `11:44` `ἀκοαὶ καὶ σπουδαί`, `11:45` `Ἐφαδανώ` (`Dat` `Ἐφαδανὼ`): all exact (standard Greek citation-form acute vs. contextual grave).
  - `11:22` `τῆς διαθήκης`: explicitly notes OG shifts it into `11:23` (`καὶ μετὰ τῆς διαθήκης...`), verified exact.
  - `12:7` `Rev 10:5–6`: spans the verse boundary (`Rev 10:5` ends `εἰς τὸν οὐρανόν,` and `Rev 10:6` begins `καὶ ὤμοσεν ἐν τῷ ζῶντι εἰς τοὺς αἰῶνας τῶν αἰώνων`), verified verbatim.
- **Deuterocanonical additions note (`12:13`):** Verified against `00-Swete_versification.csv`: `Sus` = `60` vv, `Sut` = `64` vv, `Bel` = `42` vv, `Bet` = `42` vv, `Dan`/`Dat 3` = `100` vv (`3:24–90` Prayer/Song).
- **Notable recensional contrasts verified:**
  - `10:5–6` vs. `Rev 1:13–15` (all quotes exact)
  - `11:30` OG `Ῥωμαῖοι` vs. Th `Κίτιοι` (exact)
  - `11:31` & `12:11` `הַתָּמִיד` / `βδέλυγμα ἐρημώσεως` / `τὸ βδέλυγμα τῆς ἐρημώσεως` (exact)
  - `12:1–3` vs. `Matt 24:21`, `Mark 13:19`, `John 5:28–29` (exact)
  - `12:7` vs. `Rev 10:5–6; 12:14` (refined in edit #9 below)
- **Errors detected & fixed:** `11:26` (OG wrongly grouped with Th as rendering `יִשְׁטוֹף` actively), `11:40` (Th orthography `συνκερατισθήσεται` vs. OG `συγκερατισθήσεται`), `12:2` (showed full OG split), `12:4` (noted Th `τοὺς λοιπούς`), `12:7` (`Rev 12:14` not strictly "verbatim").

---

## 3. OT Frequency, Hapax, Collocation & BDB Homonym Checks

All verified programmatically against the full `sources/morphhb/wlc/` XML corpus and `BrownDriverBriggs.xml`:

| Ref | Term / Phrase | Claim / Finding | WLC / BDB Ground Truth |
|---|---|---|---|
| `10:5` | `H210` `אוּפָז` / `כֶּתֶם אוּפָז` | Refined: `אוּפָז` occurs `2×` (`Dan 10:5`, `Jer 10:9` `וְזָהָב מֵאוּפָז`); exact collocation `כֶּתֶם אוּפָז` is `1×` | `H210`: `2×`; `כֶּתֶם אוּפָז`: `1×` |
| `10:7` | `H4759` `מַרְאָה` | Vision vs. mirror homograph | `11×` OT; BDB `מַרְאָה I` (`t.ab.ak`) |
| `10:12` | `H6031` `עָנָה` | **Fixed BDB Roman numeral `II` → `III`** | BDB `עָנָה II` = *be occupied*; `עָנָה III` = *be bowed down, afflicted* |
| `10:13` | `H4317` `מִיכָאֵל` | Clarified: *archangel Michael's* first appearance | `H4317`: `13×` OT (`10×` earlier for human men from `Num 13:13`) |
| `10:17` | `H1963` `הֵיךְ` | Elsewhere only `1 Chr 13:12` | `2×` OT: `1 Chr 13:12`, `Dan 10:17` |
| `10:21` | `H7559` `רָשַׁם` | Sole Hebrew occurrence | `1×` Hebrew (`Dan 10:21`; Aram. in `Dan 5–6`) |
| `11:8` | `H5257` `נָסִיךְ I` | Molten/cast image | `6×` OT; BDB `נָסִיךְ I` (`n.du.ac`) |
| `11:11` | `H4843` Hithpalpel | Only here and `Dan 8:7` | `2×` OT: `Dan 8:7`, `Dan 11:11` |
| `11:23` | `הִתְחַבְּרוּת` (`H2266` `HVtc`) | Hapax Hithpael verbal noun | `1×` OT: `Dan 11:23` |
| `11:27` | `H4827` `לְמֵרָע` | Cross-checked Strong's/data JSON | `H4827` `מֵרַע` (*wickedness*, from `H7489`, distinct from `H4828` *friend*) |
| `11:40` | `H8175` Hithpael | Hapax Hithpael `וְיִשְׂתָּעֵר` | `1×` OT: `Dan 11:40` (BDB `שָׂעַר II`) |
| `11:43` | `H4362` `מִכְמַנֵּי` | Hapax noun | `1×` OT: `Dan 11:43` |
| `11:45` | `H643` `אַפַּדְנוֹ` | Hapax Persian loanword | `1×` OT: `Dan 11:45` |
| `12:2` | `חַיֵּי עוֹלָם` & `H1860` `דֵּרָאוֹן` | `חַיֵּי עוֹלָם` unique in OT; `דֵּרָאוֹן` `2×` (`Isa 66:24`) | Exact: `1×` collocation; `H1860` = `2×` (`Dan 12:2`, `Isa 66:24`) |
| `12:4` | `H7751a` `שׁוּט` | BDB `שׁוּט I` (*go/rove about*) | Verified (`v.bs.aa mod=I`) |
| `12:12` | `H835` `אַשְׁרֵי` | Sole beatitude in Daniel | `1×` in `DAN` (`Dan 12:12`; `45×` OT) |

---

## 4. Itemized Surgical Edits Applied (`9` Edits)

### `translations/ot/DAN/ch_10.json` (`3` edits)
1. **`10:5` `exegetical_note`:** Refined collocation precision — `Jer 10:9` reads `וְזָהָב מֵאוּפָז` (*gold from Uphaz*), not `כֶּתֶם אוּפָז`; clarified that *the place-name `אוּפָז`* recurs elsewhere only in `Jer 10:9`.
2. **`10:12` `exegetical_note`:** Fixed BDB Roman numeral `עָנָה II H6031` → **`עָנָה III H6031`** (`עָנָה II` in BDB is *be occupied, busied with*; `עָנָה III` is *be bowed down, afflicted*).
3. **`10:13` `exegetical_note`:** Clarified `—his very first appearance in Scripture` → `—the archangel Michael’s very first appearance in Scripture` (distinguishing from 10 earlier human bearers of `H4317`).

### `translations/ot/DAN/ch_11.json` (`3` edits)
4. **`11:26` `exegetical_note`:** Fixed Swete OG error — replaced `OG and Th render actively of the northern conqueror` with `Theodotion Dat 11:26 renders actively as καὶ δυνάμεις κατακλύσει, whereas Old Greek Dan 11:26 paraphrases καὶ παρελεύσονται, καὶ κατασυριεῖ`.
5. **`11:39` `literary`, `dynamic`, `exegetical_note`:** Aligned `OLV` (`Upon those whom he acknowledges he will heap great honor`) and `ODV` (`He will lavish honor on those he acknowledges`) with MT 3ms `יַכִּיר` (no `-הוּ` object suffix), `OAV`, and OG `οὗ ἐὰν ἐπιγνῷ`; noted the missing object suffix while retaining the alternative reading transparently in `exegetical_note`.
6. **`11:40` `exegetical_note`:** Fixed Swete Th orthography — replaced `OG/Th συγκερατισθήσεται` with `OG συγκερατισθήσεται, Th συνκερατισθήσεται`.

### `translations/ot/DAN/ch_12.json` (`3` edits)
7. **`12:2` `exegetical_note`:** Expanded Swete OG quote to display the full two-clause split (`οἱ δὲ εἰς ὀνειδισμόν, οἱ δὲ εἰς διασπορὰν καὶ αἰσχύνην αἰώνιον`) and exact Theodotion clause (`εἰς ὀνειδισμὸν καὶ εἰς αἰσχύνην αἰώνιον`).
8. **`12:4` `exegetical_note`:** Added Swete Theodotion (`Dat 12:4`) variant note: `τοὺς λοιπούς` (*‘the rest’*) for `הַדְּבָרִים`.
9. **`12:7` `exegetical_note`:** Replaced `echoed verbatim in Rev 12:14` with `echoed in Rev 12:14, καιρὸν, καὶ καιροὺς, καὶ ἥμισυ καιροῦ` (reflecting the omitted `εἰς` and `SR.tsv` punctuation).

---

## 5. Post-Edit Verification Results

- **`export_bible.audit_ot_chapter("DAN", ch, src, tr)`:**
  - `DAN 10`: `([], [])` (`auditor_model=''`)
  - `DAN 11`: `([], [])` (`auditor_model=''`)
  - `DAN 12`: `([], [])` (`auditor_model=''`)
- **`python pipeline/verify_major_prophets.py DAN` (filtered to `DAN 10–12`):**
  - `0` warnings, `0` non-auditor issues.
  - Only the `3` expected `missing auditor_model` notices:
    - `[ERR] DAN 10: missing auditor_model`
    - `[ERR] DAN 11: missing auditor_model`
    - `[ERR] DAN 12: missing auditor_model`
  - Book-wide lock output: `Chapters: 12 | Verses: 357 | Divine Name tokens: H3068=8, H3069=0, H3050=0 | OAV YHWH=8, OLV Yahweh=8, ODV Yahweh=8 | Poetry: 18 | Sheol: 0/0 | K/Q noted: 80/80 (116 pairs)`.
- **Independent post-edit hygiene & Greek quote check:** `0` ASCII quotes, `0` `->`, `0` `\n`, `0` `*`/`_`, `0` bare OXIA, `0` stray `.` after `;`/`·`, `0` doubled words, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` all-caps `LORD`, all edited Greek quotes verified verbatim against Swete `Dan`/`Dat` and `SR.tsv`.
