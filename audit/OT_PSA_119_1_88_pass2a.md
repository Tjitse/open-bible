# Pass 2A Word-by-Word Fidelity Audit — Psalms (`PSA`) 119:1–88 (*Aleph*–*Kaph*)

- **Target File (edited in place):** `json/ot/PSA/ch_119.json`
- **Strict Scope Guard:** **Verses `1–88` ONLY** (first 11 acrostic stanzas: *Aleph* `1–8` through *Kaph* `81–88`). Zero modifications to `vv.89–176`, `pericopes`, glossary, or any other file.
- **`auditor_model` Stamp:** Preserved as `""` (Pass 3 on `119:89–176` applies the final stamp).
- **Primary Sources Verified Against:**
  - `data\ot\PSA\ch_119.json` & `sources\morphhb\wlc\Ps.xml` (MT/WLC)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` (`mod=` Roman-numeral check)
  - `sources\LXX-Swete-1930\{00-Swete_versification,01-Swete_word_with_punctuations}.csv` (`PSA 119:1–88 → Swete 118:1–88`; JSON `lxx_text` NOT used)
  - `data\ot\PSA\brief_PSA.md` & `CHARTER.md` v2.0
  - All 39 OT book JSONs (`data/ot/*/*.json`) for corpus frequency / hapax verification

---

## 1. Executive Summary

- **Total Verses Audited Word-by-Word:** `88` (`119:1–88`, `533` WLC tokens)
- **Surgical Edits Applied:** **`6` edits across `6` verses** (`v.17`, `v.27`, `v.41`, `v.51`, `v.73`, `v.85`):
  - `1` `literary` (`OLV`) glossary-lock fix (`v.41`: `steadfast mercies` → `acts of steadfast love`)
  - `5` `exegetical_note` factual/cross-reference/morphological precision fixes (`v.17`, `v.27`, `v.51`, `v.73`, `v.85`)
- **Major Findings Fixed:**
  - `119:27` falsely listed `v.130` as an occurrence of Hiphil imperative `הֲבִינֵנִי`; `v.130` is actually Hiphil participle `מֵבִין`.
  - `119:51` mislabeled `ὅτι τὸ λόγιόν σου` as `119:50a` instead of `119:50bα`.
  - `119:41` (`OLV`) deviated from the `brief_PSA.md` `H2617` (`חֶסֶד`) lock (`steadfast love`).
  - `119:85` cited `Jer 18:20, 22` (`שׁוּחָה`, `H7745`) without noting `Ps 57:7` (the only other 39-book WLC occurrence of `שִׁיחָה`, `H7882`) or the syntactic ambiguity of `אֲשֶׁר`.
- **Byte-Exact Preservation Guard (`vv.89–176` & `pericopes`):** **PASS (identical SHA-256 before and after).**

---

## 2. Itemized Before / After Edit Table (`6` Surgical Edits)

| # | Ref | Field | Before | After | Source Rationale |
|---:|---|---|---|---|---|
| 1 | **`119:17`** | `exegetical_note` | `עַבְדְּךָ (‘your servant,’ H5650—used 13× in Ps 119)` | `עַבְדְּךָ (‘your servant,’ H5650—singular 13× in Ps 119; plural once in v. 91)` | WLC `PSA 119` contains `14×` `H5650`: `13×` sg. (`17, 23, 38, 49, 65, 76, 84, 122, 124, 125, 135, 140, 176`) + `1×` pl. `עֲבָדֶיךָ` (`v. 91`). Clarifies singular vs. total lemma count. |
| 2 | **`119:27`** | `exegetical_note` | `Hiphil imperative הֲבִינֵנִי (בִּין ‘cause to understand, give discernment,’ H995; recurring in vv. 34, 73, 125, 130, 144, 169).` | `Hiphil imperative הֲבִינֵנִי (בִּין ‘cause to understand, give discernment,’ H995; recurring in vv. 34, 73, 125, 144, 169; cf. participle מֵבִין in v. 130).` | Factual error fixed: WLC `119:130` reads `פֵּתַח דְּבָרֶיךָ יָאִיר מֵבִין פְּתָיִים` (Hiphil **participle** `מֵבִין`), NOT imperative `הֲבִינֵנִי` (`6×` total: `vv. 27, 34, 73, 125, 144, 169`). |
| 3 | **`119:41`** | `literary` (`OLV`) | `May your steadfast mercies reach me, Yahweh,` / `your salvation according to your promise;` | `May your acts of steadfast love reach me, Yahweh,` / `your salvation according to your promise;` | Enforces `brief_PSA.md` hard lock for `H2617` (`חֶסֶד` = `steadfast love` in `OAV`/`OLV`; matching `vv. 64, 76, 88`) while preserving the Hebrew plural `חֲסָדֶךָ`. |
| 4 | **`119:51`** | `exegetical_note` | `caused by scribal parablepsis fusing 119:50a (ὅτι τὸ λόγιόν σου) directly onto 119:51b (οὐκ ἐξέκλινα) inside Swete 118:50` | `caused by scribal parablepsis fusing 119:50bα (ὅτι τὸ λόγιόν σου) directly onto 119:51b (οὐκ ἐξέκλινα) inside Swete 118:50` | Factual error fixed: `ὅτι τὸ λόγιόν σου` translates `כִּי אִמְרָתְךָ` (`119:50bα`), NOT `119:50a`. |
| 5 | **`119:73`** | `exegetical_note` | `and Polel וַיְכוֹנְנוּנִי (כּוּן ‘establish, fashion, form,’ H3559; echoing Deut 32:6 and Job 10:8).` | `and Polel wayyiqtol וַיְכוֹנְנוּנִי (כּוּן ‘establish, fashion, form,’ H3559—tagged Voi in OSHB though pointed as wayyiqtol; echoing Deut 32:6 and Job 10:8).` | Morphological precision: WLC `Ps.xml` points `וַֽ/יְכוֹנְנ֑וּ/נִי` as *wayyiqtol* (`patah + meteg` before `יְ`), though OSHB tags it `HC/Voi3mp/Sp1cs`. |
| 6 | **`119:85`** | `exegetical_note` | `with plural שִׁיחוֹת (‘pitfalls, trapping pits,’ שִׁיחָה BDB H7882; cf. Jer 18:20, 22) indicts זֵדִים (‘the insolent/arrogant,’ H2086) as lawless hunters acting לֹא כְתוֹרָתֶךָ (‘not according to your law/instruction,’ H8451).` | `with plural שִׁיחוֹת (‘pitfalls, trapping pits,’ שִׁיחָה BDB H7882—elsewhere only Ps 57:7; cf. biform שׁוּחָה H7745 in Jer 18:20, 22) indicts זֵדִים (‘the insolent/arrogant,’ H2086) as lawless hunters acting לֹא כְתוֹרָתֶךָ (‘not according to your law/instruction,’ H8451; the relative אֲשֶׁר may also refer to pitfalls ‘not in accord with your law’).` | WLC 39-book corpus check: `H7882` (`שִׁיחָה`) occurs ONLY in `Ps 57:7` and `Ps 119:85`, whereas `Jer 18:20, 22` uses biform `שׁוּחָה` (`H7745`). Also notes the legitimate syntactic ambiguity of `אֲשֶׁר`. |

---

## 3. Hard Locks & Charter v2.0 Gate Audit (`119:1–88`)

| Check | Expected | Verified Result | Status |
|---|---|---|---|
| Verse count & poetry | `88` poetic (`prose=0`) | `88/88` `is_poetry: true`; exact line parity `l_oav == l_olv == l_odv >= 2` on `88/88` | **PASS** |
| Acrostic stanzas | `11` stanzas × `8` vv (*Aleph*–*Kaph*) | `P1` (`1–8`) through `P11` (`81–88`), all headers & acrostic notes accurate | **PASS** |
| `H3068` (`יְהֹוָה`) | `11` (`OAV`: `YHWH`, `OLV/ODV`: `Yahweh`) | `H3068 = 11`, `OAV YHWH = 11`, `OLV Yahweh = 11`, `ODV Yahweh = 11`; all 11 ordinal notes (`vv. 1, 12, 31, 33, 41, 52, 55, 57, 64, 65, 75`) verified exact | **PASS** |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | **PASS** |
| All-caps `LORD` | `0` | `0` across `OAV`, `OLV`, `ODV`, and `exegetical_note` | **PASS** |
| Single `[...]` in `OLV`/`ODV` | `0` | `0` | **PASS** |
| Straight ASCII quotes (`'`/`"`) | `0` | `0` across all 4 fields | **PASS** |
| Curly quote balance | `100%` balanced | `0` unbalanced double or single curly quotes across all 88 verses | **PASS** |
| Markdown italics/asterisks in notes | `0` | `0` | **PASS** |
| `ODV` `shall` / contractions | `0` / `0` | `0` / `0` | **PASS** |
| Doubled words | `0` (excluding false Hebrew consonant hits) | `0` genuine doubled English words (5 regex alerts in notes `vv. 16, 30, 46, 64, 80` were adjacent Hebrew letters `א`/`י`/`ה` across distinct words) | **PASS** |
| Ketiv / Qere (`119:79`) | `1/1` (`וידעו` / `וְיֹדְעֵי`) | Verified verbatim against WLC `Ps.xml`: primary tiers follow Qere `וְיֹדְעֵי`, note cites both `Ketiv וידעו` and `Qere וְיֹדְעֵי` + Swete `καὶ οἱ γινώσκοντες` | **PASS** |
| False `Sp2fs` tags (`119:11, 62`) | `2/2` translated `2ms` + noted | Both `לָךְ` pausal `2ms` forms translated addressing God (`2ms`) and accurately flagged in `exegetical_note` | **PASS** |
| `HTa` particles (`vv. 3, 23, 24`) | Genuine adverbial `אַף` / `גַּם` | Verified genuine (`אַף` in `v. 3`, `גַּם` in `vv. 23, 24`) | **PASS** |
| WLC `x-paseq` & special notes | `v.52`, `v.69`, `v.87` | `v.52`: `x-paseq` after `מֵעוֹלָם` (exact!); `v.69`: `x-paseq` after `לֵב` (exact!); `v.87`: `פִקֻּודֶיךָ` `n="1"` (exact!) | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** |

---

## 4. BDB (`BrownDriverBriggs.xml` `mod=`) & 39-Book WLC Corpus Verification

| Verse(s) | Lemma / Form | BDB Entry (`id` / `mod=`) | Verified Result |
|---|---|---|---|
| `v.8, 53, 87` | `עָזַב I` (`H5800`) | `p.bv.aa` `mod='I'` (*leave, forsake*) vs `p.bw.aa` `mod='II'` (*restore, repair*) | **EXACT** |
| `v.16, 47, 70` | `שָׁעַע II` (`H8173`) | `v.ez.aa` `mod='II'` (*sport, delight*) vs `v.ey.aa` `mod='I'` (*smear over, blind*) | **EXACT** |
| `v.22` | `גָּלַל II` (`H1556`) | `c.cd.aa` `mod='II'` (*roll, roll away*) | **EXACT** |
| `v.26, 42` | `עָנָה I` (`H6030`) | `p.dt.aa` `mod='I'` (*answer, respond*) | **EXACT** |
| `v.29, 58` | `חָנַן I` (`H2603`) | `h.dz.aa` `mod='I'` (*be gracious*) vs `h.ea.aa` `mod='II'` (*be loathsome*) | **EXACT** |
| `v.30` | `שָׁוָה II` (`H7737`) | `v.bq.aa` `mod='II'` (*set, place*) | **EXACT** |
| `v.33` | `יָרָה` (`H3384`) | `j.di.aa` `mod=''` (Hiphil *direct, teach, instruct*) | **EXACT** |
| `v.57` | `חֵלֶק I` (`H2506`) | `h.da.ab` `mod='I'` (*portion, share*) vs `h.db.ab` `mod='III'` (*smoothness*) | **EXACT** |
| `v.58` | `חָלָה II` (`H2470`) | `h.co.aa` `mod='II'` (*mollify, entreat favor*) vs `h.cn.aa` `mod='I'` (*be weak, sick*) | **EXACT** |
| `v.60` | `חוּשׁ I` (`H2363`) | `h.bn.aa` `mod='I'` (*haste, make haste*) vs `h.bo.aa` `mod='II'` (*feel, enjoy*) | **EXACT** |
| `v.61` | `חֶבֶל I` (`H2256`), `עוּד` (`H5749`) | `h.af.ab` `mod='I'` (*cord, rope*); `p.bc.aa` `mod=''` (Pi. *surround*) vs `p.bc.af` denom. (*bear witness*); Piel of `H5749` = **`1×` in 39-book WLC** | **EXACT** |
| `v.67, 71, 75` | `עָנָה III` (`H6031`) | `p.dv.aa` `mod='III'` (*be bowed down, afflicted*) vs `p.du.aa` `mod='II'` (*be occupied*) | **EXACT** |

**39-Book WLC Frequency Claims Verified (no K/Q double-counting):**
- `H305` `אַחֲלַי`: `2×` (`2 Kgs 5:3`, `Ps 119:5`) — **EXACT**
- `H1638` `גָּרַס`: `2×` (`Lam 3:16`, `Ps 119:20`) — **EXACT**
- `H8375` `תַּאֲבָה`: `1×` hapax (`Ps 119:20`) — **EXACT**
- `H8373` `תָּאַב`: `2×` (`Ps 119:40, 174`) — **EXACT**
- `H5165` `נֶחָמָה`: `2×` (`Job 6:10`, `Ps 119:50`) — **EXACT**
- `H2152` `זַלְעָפָה`: `3×` (`Ps 11:6`, `Ps 119:53`, `Lam 5:10`) — **EXACT**
- `H2950` `טָפַל`: `3×` (`Job 13:4`, `Job 14:17`, `Ps 119:69`) — **EXACT**
- `H2954` `טָפַשׁ`: `1×` hapax (`Ps 119:70`) — **EXACT**
- `H7882` `שִׁיחָה`: `2×` (`Ps 57:7`, `Ps 119:85`) — **CLARIFIED IN `v.85`** (distinguished from `H7745` `שׁוּחָה` in `Jer 18:20, 22`)
- `H6490` `פִּקּוּדִים`: `24×` total across OT (`0` singular!), `21×` in `Ps 119` — **EXACT**
- `H2086` `זֵדִים`: `6×` in `Ps 119` (`vv. 21, 51, 69, 78, 85, 122`) — **EXACT**
- `H2421` `חַיֵּנִי` (Piel impv.): `9×` in `Ps 119` (`vv. 25, 37, 40, 88, 107, 149, 154, 156, 159`) — **EXACT**
- `H3925` `לַמְּדֵנִי חֻקֶּיךָ`: `vv. 12, 26, 64, 68, 124, 135` — **EXACT**
- `He` stanza (`vv.33–40`): `7/8` open with Hiphil imperative (`vv. 33–39`; `v. 40` opens `הִנֵּה`) — **EXACT**
- `Teth` stanza (`vv.65–72`): `5/8` open with `טוֹב`/`טוּב` (`vv. 65, 66, 68, 71, 72`) — **EXACT**
- All `43` external OT cross-references in `exegetical_note` checked directly against `data/ot/*/*.json` — **43/43 EXACT**.

---

## 5. Swete LXX CSV Alignment (`PSA 119:1–88 → Swete 118:1–88`)

- **Verbatim Parenthetical Greek Quote Check:** **`87 / 87` populated verses match Swete `118:1–88` character-for-character (NFC)!**
- **`119:51` (`Swete 118:51`):** Confirmed genuinely **blank (`''`)** in Codex Vaticanus (`LXX-B`) via direct CSV lookup. Note accurately attributes blank to scribal parablepsis fusing **`119:50bα` (`ὅτι τὸ λόγιόν σου`)** directly onto **`119:51b` (`οὐκ ἐξέκλινα`)** inside `Swete 118:50` (fixed from `119:50a`).
- **Key LXX Divergences Accurately Noted:** `118:1` (`Ἁλληλουιά`), `118:3` (single negated clause), `118:7, 64, 68, 85` (added `Κύριε`), `118:26, 59` (`τὰς ὁδούς σου` 2nd pers.), `118:30` (`οὐκ ἐπελαθόμην`), `118:41` (`κατὰ τὸ ἔλεός σου`), `118:43` (pl. `τὰ κρίματά σου`), `118:47–48` (2nd pers. `ἠγάπησας`), `118:70` (`ὡς γάλα` reading `חָלָב`), `118:82` (`Παρεκάλεσάν με`), `118:83` (`ἐν πάχνῃ`), `118:85` (`ἀδολεσχίας` reading `שִׂיחוֹת`), `118:88` (pl. `τὰ μαρτύρια`).

---

## 6. Torah & Way Synonym Consistency Matrix (`119:1–88`)

| Hebrew Term | Strong’s | Hits (`1–88`) | `OAV` | `OLV` | `ODV` | Status |
|---|---|---:|---|---|---|---|
| `תּוֹרָה` | `H8451` | `13` | `instruction` (`v.1`: `[law]`) | `law` | `instruction` | **13/13 Locked** |
| `עֵדָה` / `עֵדוּת` | `H5713` / `H5715` | `6` / `4` | `testimony/ies` | `testimony/ies` | `testimony/ies` | **10/10 Locked** |
| `פִּקּוּדִים` | `H6490` | `10` | `precepts` | `precepts` | `precepts` | **10/10 Locked** |
| `חֹק` / `חֻקָּה` | `H2706` / `H2708` | `13` / `1` | `statutes` | `statutes` | `statutes` | **14/14 Locked** |
| `מִצְוָה` | `H4687` | `12` | `commandments` | `commandments` | `commands` | **12/12 Locked** |
| `מִשְׁפָּט` | `H4941` | `10` | `judgment(s)` (`v.7`: `ordinances [judgments]`) | `ordinance(s)` (`v.84`: `judgment`) | `ordinance(s)` (`v.84`: `justice`) | **10/10 Consistent** |
| `דָּבָר` | `H1697` | `13` | `word(s)` | `word(s)` | `word(s)` | **13/13 Locked** |
| `אִמְרָה` | `H565` | `8` | `utterance` (`vv.11, 38`: `[promise]`) | `utterance` / `promise` | `spoken word` / `promise(d)` | **8/8 Consistent** |
| `חֶסֶד` | `H2617` | `4` | `steadfast-love(s)` | `steadfast love` (**`v.41` fixed!**) | `unfailing love` | **4/4 Locked** |

*(Verses with none of the 8 Torah synonyms: `vv. 3, 37` — both carry `דֶּרֶךְ` `H1870`.)*

---

## 7. Byte-Exact Preservation Guard (`vv.89–176` & `pericopes`)

| Slice | Pre-Edit SHA-256 | Post-Edit SHA-256 | Match |
|---|---|---|---|
| `verses[88:]` (`sort_keys=True`) | `a090ba2dbb3ab1caffc98b5bbbe130e613c051fb544d621104d508fcd73248c1` | `a090ba2dbb3ab1caffc98b5bbbe130e613c051fb544d621104d508fcd73248c1` | **IDENTICAL** |
| `verses[88:]` (raw JSON dump) | `450c459642e316a220379d78fcb48b89d572678c4cf4a0ff139193c3d0491cb8` | `450c459642e316a220379d78fcb48b89d572678c4cf4a0ff139193c3d0491cb8` | **IDENTICAL** |
| Raw EOF tail from `"verse": 89` | `a322f012271dc113e1d3f898ec218f71a16a1ac64f6a99c6dbb13d1fb5821b9f` | `a322f012271dc113e1d3f898ec218f71a16a1ac64f6a99c6dbb13d1fb5821b9f` | **IDENTICAL** |
| `pericopes` (`sort_keys=True`) | `29ee60985fc50f59fa86c889b3f199eea8a40ef3352da0dddb215ec407d260ce` | `29ee60985fc50f59fa86c889b3f199eea8a40ef3352da0dddb215ec407d260ce` | **IDENTICAL** |

*Non-blocking note for Pass 3 (`119:89–176`, untouched here):* `PSA-119-P1` through `P11` format pericope titles with colons (`Aleph: ...`), whereas `PSA-119-P12` through `P22` use em-dashes (`Lamedh — ...`); Pass 3 may harmonize `P12–P22` when stamping `auditor_model`.

---

## 8. Post-Edit Official Verifier Output

```text
verify_wisdom.verify_range('PSA', [119]):
{'book': 'PSA', 'chapters': 1, 'verses': 176, 'issues': ['PSA 119: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 24, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 24, 'olv_yahweh': 24, 'odv_yahweh': 24, 'poetry': 176, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}

export_bible.audit_ot_chapter('PSA', 119, src, tr):
([], [])
```
