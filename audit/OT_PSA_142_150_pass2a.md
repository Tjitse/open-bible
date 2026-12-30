# Pass 2A Word-by-Word Fidelity Audit — Psalms (`PSA`) Batch B25 (`142–150`)

> **Scope:** `json/ot/PSA/ch_142.json` through `ch_150.json` (`9` chapters, `115` verses, `912` WLC tokens — the **final 9 chapters of the 66-book Bible**).
> **Governance:** Strictly bound by `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Auditor Stamp Guard:** `"auditor_model": ""` preserved on **all 9 chapters** (Pass 3 applies the stamp).
> **Sources Verified Directly:** `sources/morphhb/wlc/Ps.xml` (+ 39-book WLC corpus), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=`), `sources/HebrewLexicon/HebrewStrong.xml`, `sources/LXX-Swete-1930/{00-Swete_versification,01-Swete_word_with_punctuations}.csv` (direct CSV — **never** JSON `lxx_text`!), `data/nt/*` (`SR-GNT`).

---

## 1. Executive Summary

All **`115` verses** (`912` WLC tokens) of **Psalms 142–150** were audited word-by-word across `OAV` (`analytical`), `OLV` (`literary`), `ODV` (`dynamic`), and `exegetical_note`. The draft translation tiers (`OAV`, `OLV`, `ODV`) required **`0` main-text changes** — every Hebrew lemma, stem, person/number/gender, preposition, negation, poetic colon break, divine-name lock, `H3050` split, *Selah* line, *Ketiv/Qere* Qere reading, false/genuine `Sp2fs` suffix, and Charter formatting gate passed **100% clean**.

Six **genuine, source-verified surgical edits** were applied exclusively to **`exegetical_note`** fields across `ch_142.json` (`2`), `ch_143.json` (`2`), `ch_144.json` (`1`), and `ch_145.json` (`1`), catching **two wrong BDB Roman numerals** (`חֵלֶק II → III` in `142:6`; `חַיָּה II → I` in `143:3`), **one MT/EV verse-reference shift** (`1 Sam 24:3 → 24:4 [EV 24:3]` in `142:1`), **one BDB homonym precision tag** (`כָּסָה Pi. → כָּסָה I Pi.` in `143:9`), **one contextual cross-reference clarification** (`Jer 11:19 [‘tame’]` in `144:14`), and **one stray SR-GNT punctuation mark** (`ὅσιος! → ὅσιος` in `145:17`).

---

## 2. Itemized Before / After Edit Table (`6` Surgical Edits)

| # | Ref | Field | Before | After | Primary Source Verification |
|---:|---|---|---|---|---|
| 1 | **`PSA 142:1`** | `exegetical_note` | `or En-gedi (1 Sam 24:3; cf. Ps 57:1).` | `or En-gedi (1 Sam 24:4 [EV 24:3]; cf. Ps 57:1).` | `1Sam.xml`: `1Sam.24.3` = Saul taking 3,000 men; **`1Sam.24.4` (`EV 24:3`)** = `וְשָׁם מְעָרָה` (*and there was a cave*). |
| 2 | **`PSA 142:6`** | `exegetical_note` | `‘smoothness; seductiveness’ (homograph חֵלֶק II) on חֶלְקִי` | `‘smoothness; seductiveness’ (homograph חֵלֶק III) on חֶלְקִי` | `BrownDriverBriggs.xml`: `h.da.ab` `mod='I'` (*portion*), `h.da.ac` `mod='II'` (*Helek*, proper name), **`h.db.ab` `mod='III'`** (*smoothness, seductiveness*). |
| 3 | **`PSA 143:3`** | `exegetical_note` | `(BDB חַיָּה II ‘my life,’ H2416c; Swete τὴν ζωήν μου).` | `(BDB חַיָּה I ‘my life,’ H2416c; Swete τὴν ζωήν μου).` | `BrownDriverBriggs.xml`: `h.cd.ae` `mod='II'` (*community*); **`h.cd.ad` `mod='I'`** (*living thing, animal; sub-sense: **life, only in late poetry***). |
| 4 | **`PSA 143:9`** | `exegetical_note` | `(BDB כָּסָה Pi.); contrast Swete 142:9` | `(BDB כָּסָה I Pi.); contrast Swete 142:9` | `BrownDriverBriggs.xml`: **`k.cg.aa` `mod='I'`** (`כָּסָה` *cover*) vs. `k.ch.aa` `mod='II'` (`כסה`). |
| 5 | **`PSA 144:14`** | `exegetical_note` | `cognate with אֶלֶף ‘cattle,’ cf. Jer 11:19 and Swete οἱ βόες ‘the oxen’` | `cognate with אֶלֶף ‘cattle,’ cf. Jer 11:19 [‘tame’] and Swete οἱ βόες ‘the oxen’` | `Jer.xml`: `Jer.11.19` reads `כְּכֶבֶשׂ אַלּוּף` (*gentle/tame lamb*); clarifies why `Jer 11:19` is cited under `H441` (`a.ds.ac mod='I'`). |
| 6 | **`PSA 145:17`** | `exegetical_note` | `SR Greek: Δίκαιος εἶ... ὅσιος!).` | `SR Greek: Δίκαιος εἶ... ὅσιος).` | `data/nt/REV/ch_16.json` (`SR.tsv`): `REV 16:5` has `“Δίκαιος εἶ, ὁ ὢν, καὶ ὁ ἦν, ὅσιος, ὅτι ταῦτα ἔκρινας.` (comma, no `!`). |

*Chapters with `0` edits: `ch_146.json`, `ch_147.json`, `ch_148.json`, `ch_149.json`, `ch_150.json`.*

---

## 3. Hard Locks & Text-Critical Audit Matrix

| Lock / Audit Item | Expected | Verified Result | Status |
|---|---|---|---|
| Chapter / Verse / Token Totals | `9` ch, `115` vv, `912` tok | `9` ch (`142–150`), `115` vv, `912` WLC tok (`8:75, 12:117, 15:130, 21:152, 10:85, 20:141, 14:111, 9:64, 6:37`) | **PASS** |
| Prose vs. Poetry | `1` prose (`142:1`), `114` poetry | `prose=1` (`142:1`), `poetry=114`, exact `OAV`/`OLV`/`ODV` line parity (`0` mismatches, `0` monocola) | **PASS** |
| **`H3068` (`יְהֹוָה`)** | `40` (`0` `LORD`) | `40` tok: `OAV: 40× YHWH`, `OLV: 40× Yahweh`, `ODV: 40× Yahweh`, `0` all-caps `LORD` (per-verse exact parity) | **PASS** |
| **`H3069` (`יְהוִה`)** | `0` | `0` | **PASS** |
| **`H3050` (`יָהּ`)** | `11` (`10×` impv. + `1×` non-impv.) | **`10×`** imperative `הַלְלוּ־יָהּ` (`146:1, 10; 147:1, 20; 148:1, 14; 149:1, 9; 150:1, 6` tok 6 → `OAV/OLV: Praise Yah!`, `ODV: Hallelujah!`) + **`1×`** non-imperative `150:6` tok 4 `תְּהַלֵּל יָהּ` → `Yah` across all 3 tiers | **PASS** |
| **`H5542` (*Selah*)** | `1` (`143:6`) | `1` (`143:6`, dedicated `\nSelah` line in all 3 tiers; 71st & final *Selah* in `PSA`) | **PASS** |
| **Masoretic `K/Q` (`3/3`)** | `145:6; 147:19; 148:2` | **3/3 exact parity vs. `Ps.xml` & primary tiers follow *Qere*:** `145:6` `וגדולתיך`/`וּגְדוּלָּתְךָ`, `147:19` `דברו`/`דְּבָרָיו`, `148:2` `צבאו`/`צְבָאָיו` | **PASS** |
| **`PSA 145` missing *nun* stanza** | Notes-only (`11QPsᵃ` + `Swete 144:14a`) | Canonical MT `21` vv translated (`א–מ` `1–13`, `ס–ת` `14–21`, no fake verse inserted); `11QPsᵃ` (`11Q5` col. 17) + `Swete 144:14a` (`πιστὸς Κύριος ἐν τοῖς λόγοις αὐτοῦ, καὶ ὅσιος ἐν πᾶσι τοῖς ἔργοις αὐτοῦ`) accurately documented in `145:13` & `145:14` notes | **PASS** |
| **False `Sp2fs` (pausal `2ms`)** | `144:9` `לָּךְ` (`2×`) | Tokens 5 & 9 in `144:9` translated strictly `2ms` (`to you`, addressing `אֱלֹהִים`) and flagged in `exegetical_note` | **PASS** |
| **Genuine `Sp2fs` (Zion/Jerusalem)** | `146:10` (`1×`), `147:12–14` (`6×`!) | **Verified `7×` total across Batch B25:** `146:10` (`אֱלֹהַיִךְ`, tok 4) + `147:12` (`אֱלֹהַיִךְ`, tok 6), `147:13` (`שְׁעָרָיִךְ` tok 4, `בָּנַיִךְ` tok 6, `בְּקִרְבֵּךְ` tok 7), `147:14` (`גְּבוּלֵךְ` tok 2, `יַשְׂבִּיעֵךְ` tok 6) — **exact `6×` in `147:12–14`** (matching `brief_PSA.md` §5.D!) | **PASS** |
| **`148:7` `תַּנִּינִים`** | *sea monsters / dragons* | `OAV: sea-monsters [dragons]`, `OLV: great sea monsters`, `ODV: sea monsters`; `Ps.xml` `lemma='8577 b'` (vs. `44:20` `8577 a` `תַּנִּים`), `BrownDriverBriggs.xml` `w.be.ac` `תַּנִּין` (`serpent, dragon, sea-monster`), `Swete 148:7` `δράκοντες` | **PASS** |
| **`149:7` `בַּל־אֻמִּים`** | `בְּ + לְאֻמִּים` (*among peoples*) | Correctly catches WLC maqqef / OSHB `HTn` false `not` tag; matches `Swete 149:7` `ἐν τοῖς λαοῖς` | **PASS** |
| **`150:6` `Swete Ps 151`** | Notes-only (zero main-text addition) | Extra-canonical `Swete 151:1–7` + `11QPsᵃ` col. 28 (`151A`+`151B`) documented verbatim in `150:6` note only; `0` main-text additions | **PASS** |
| **Charter Formatting Gates** | Clean across all 115 vv | `0` ASCII quotes, `0` unbalanced double curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_` in notes, `0` `ODV` `shall`, `0` doubled words, `0` suspect OSHB gloss leaks | **PASS** |
| **Swete LXX Direct CSV Map** | `142–146 → 141–145`, `147:1–11 → 146:1–11`, `147:12–20 → 147:1–9`, `148–150 → 148–150` | **`115 / 115` exact NFC verbatim Greek matches** (`0` mismatches!) | **PASS** |
| **MT/EV Cross-References** | Exact MT (+ `[EV]` where shifted) | All `35` `Ps X:Y` Category A1/A2 cross-refs verified exact MT in `Ps.xml`; `1 Sam 24:3 → 1 Sam 24:4 [EV 24:3]` fixed at `142:1` | **PASS** |
| **Auditor Stamp** | `""` on all 9 files | Confirmed `auditor_model == ""` on `ch_142.json` .. `ch_150.json` | **PASS** |

---

## 4. Direct `Ps.xml` `x-paseq` Verification (`33` Markers across `32` Verses)

Every verse flagged as carrying a Masoretic *paseq* in `exegetical_note` matches `sources/morphhb/wlc/Ps.xml` (`0` false claims, `0` omissions):

| Ref | Count | Exact Preceding Word(s) in `Ps.xml` | Next Word |
|---|---:|---|---|
| `142:4` | 1 | `עָלַ֨י` | `רוּחִ֗י` |
| `142:5` | 1 | `יָמִ֨ין` | `וּרְאֵה֮` |
| `142:7` | 1 | `הַקְשִׁ֤יבָה` | `אֶֽל` |
| `142:8` | 1 | `מִמַּסְגֵּ֨ר` | `נַפְשִׁי֮` |
| `143:1` | 1 | `יְהוָ֤ה` | `שְׁמַ֬ע` |
| `143:3` | 1 | `אוֹיֵ֨ב` | `נַפְשִׁ֗י` |
| `143:5` | 1 | `יָמִ֨ים` | `מִקֶּ֗דֶם` |
| `143:6` | 1 | `נַפְשִׁ֓י` | `כְּאֶֽרֶץ` |
| `143:7` | 1 | `עֲנֵ֨נִי` | `יְהוָה֮` |
| `143:8` | 1 | `בַבֹּ֨קֶר` | `חַסְדֶּךָ֮` |
| `143:9` | 1 | `מֵאֹיְבַ֥י` | `יְהוָ֗ה` |
| `143:10` | 1 | `לַמְּדֵ֤נִי` | `לַֽעֲשׂ֣וֹת` |
| `143:11` | 1 | `בְּצִדְקָתְךָ֓` | `תוֹצִ֖יא` |
| `144:1` | **2** | `לְדָוִ֨ד` / `יְהוָ֨ה` | `בָּ֘ר֤וּךְ` / `צוּרִ֗י` |
| `144:12` | 1 | `בָּנֵ֨ינוּ` | `כִּנְטִעִים֮` |
| `145:12` | 1 | `לְהוֹדִ֤יעַ` | `לִבְנֵ֣י` |
| `146:3` | 1 | `אָדָ֓ם` | `שֶׁ֤אֵֽין` |
| `146:6` | 1 | `עֹשֶׂ֤ה` | `שָׁ֘מַ֤יִם` |
| `146:7` | 1 | `מִשְׁפָּ֨ט` | `לָעֲשׁוּקִ֗ים` |
| `146:8` | 1 | `יְהוָ֤ה` | `פֹּ֘קֵ֤חַ` |
| `146:9` | 1 | `יְהוָ֤ה` | `שֹׁ֘מֵ֤ר` |
| `146:10` | 1 | `יְהוָ֨ה` | `לְעוֹלָ֗ם` |
| `147:1` | 1 | `יָ֨הּ` | `כִּי` |
| `147:8` | 1 | `שָׁמַ֨יִם` | `בְּעָבִ֗ים` |
| `147:20` | 1 | `כֵ֨ן` | `לְכָל` |
| `148:1` | 1 | `יָ֨הּ` | `הַֽלְל֣וּ` |
| `148:4` | 1 | `אֲשֶׁ֤ר` | `מֵעַ֬ל` |
| `148:13` | 1 | `יְהַלְל֤וּ` | `אֶת` |
| `148:14` | 1 | `קֶ֨רֶן` | `לְעַמּ֡וֹ` |
| `149:1` | 1 | `יָ֨הּ` | `שִׁ֣ירוּ` |
| `149:9` | 1 | `בָּהֶ֨ם` | `מִשְׁפָּ֬ט` |
| `150:1` | 1 | `יָ֨הּ` | `הַֽלְלוּ` |

---

## 5. Key BDB (`mod=`) & WLC 39-Book Corpus Verifications

- **Confirmed Exact BDB `mod=` Citations (after 3 fixes above):**
  - `142:2` `חָנַן I` (`h.dz.aa`, *implore favor*) vs. `חָנַן II` (`h.ea.aa`, *be loathsome*) — **OK**.
  - `142:4; 143:4` `עָטַף III` (`p.cg.aa`, *be feeble, faint*) vs. `עָטַף II` (`p.cf.aa`, *envelop oneself*) — **OK**.
  - `142:5` `נָכַר I` (`n.dn.aa`, *regard, recognize*) — **OK**.
  - `142:6` **`חֵלֶק I` (`h.da.ab`) vs. `חֵלֶק III` (`h.db.ab`, FIXED from `II`)**.
  - `143:1, 7` `עָנָה I` (`p.dt.aa`, *answer*); `147:7` `עָנָה IV` (`p.dw.aa`, *sing*) — **OK**.
  - `143:3` **`חַיָּה I` (`h.cd.ad`, FIXED from `II`)**; `148:10` `חַיָּה I` (`h.cd.ad`, *wild animals*) — **OK**.
  - `143:8, 12; 144:2; 145:8; 147:11` `חֶסֶד I` (`h.ed.ab`, *goodness, kindness*) vs. `חֶסֶד II` (`h.ee.ab`, *shame*) — **OK**.
  - `143:9` **`כָּסָה I` (`k.cg.aa`, FIXED from bare `כָּסָה`)**.
  - `144:2` `מְצוּדָה II` (`r.ax.aj`, *fastness, stronghold*) vs. `מְצוּדָה I` (`r.ax.ah`, *net, prey*) — **OK**.
  - `144:9; 150:3` `נֵבֶל II` (`n.am.ac`, *harp/lute*) vs. `נֵבֶל I` (`n.am.ab`, *skin-bottle*) — **OK**.
  - `144:12` `חָטַב I` (`h.bv.aa`, *Pu. perhaps hewn*) — **OK**.
  - `144:13` `פּוּק II` (`q.at.aa`, *Hiph. furnish, supply*) — **OK**.
  - `145:2–3; 146:1` `הָלַל II` (`e.bp.aa`, *praise*) vs. `הָלַל I` (`e.bo.aa`, *shine*) — **OK**.
  - `145:4; 147:12` `שָׁבַח II` (`v.aq.aa`, *laud, praise*) vs. `שָׁבַח I` (`v.ap.aa`, *soothe, still*) — **OK**.
  - `145:7; 149:5` `רָנַן` (`t.de.aa`, `mod=''`) — **OK**.
  - `146:9; 147:6` `עוּד` Polel (`p.bc.aa`, *restore, relieve*) vs. denom. `עוּד` (`p.bc.af`, *testify*) — **OK**.
  - `147:5` `כֹּחַ II` (`k.bd.ab`, *strength*) vs. `כֹּחַ I` (`k.bb.ae`, *chameleon*) — **OK**.
  - `147:16` `כְּפוֹר II` (`k.cw.ac`, *hoar frost*) vs. `כְּפוֹר I` (`k.cw.ab`, *bowl*) — **OK**.
  - `148:5` `בָּרָא I` (`b.cw.aa`, *create*) vs. `בָּרָא II` (`b.cx.aa`, *be fat*) — **OK**.
  - `148:7` `תַּנִּין` (`w.be.ac`, *dragon, sea-monster*) vs. `תַּן` (`w.be.ab`, *jackal*) — **OK**.
  - `149:4` `פָּאַר I` (`q.ac.aa`, *beautify, glorify*) vs. denom. `פִּאֵר` (`q.ad.ad`, *go over boughs*) — **OK**.
  - `149:8` `זֵק II` (`g.cg.ab`, *fetter*) vs. `זֵק I` (`g.cc.af`, *missile, spark*) — **OK**.
  - `150:4` `מֵן I` (`m.ck.aw`, *string of harp*) — **OK**.
  - `150:5` `צֶלְצְלִים` (`r.cg.af`, *cymbals*) vs. `צְלָצַל` (`r.ca.ad`, *whirring locust*) — **OK**.
- **Confirmed WLC 39-Book Corpus Counts (Qere / non-Ketiv):**
  - True *hapax legomena* (`1×` each): `H1299` `בְּרוֹק` (`144:6`), `H4200` `מְזָוֵינוּ` (`144:13`), `H503` `מַאֲלִיפוֹת` (`144:13`), `H6250` `עֶשְׁתֹּנֹתָיו` (`146:4`), `H7319` `רוֹמְמוֹת` (`149:6`), `H8629` `תֵּקַע` (`150:3`).
  - Verified `2×` words: `H2210` `זוֹקֵף` (`145:14; 146:8`), `H7664` `שֵׂבֶר` (`119:116; 146:5`), `H2106` `זָוִית` (`144:12; Zech 9:15`), `H6374` `פִּיפִיּוֹת` (`149:6; Isa 41:15`), `H4482` `מֵן` (`45:9; 150:4`).
  - `H4905` `מַשְׂכִּיל`: `13×` in `Ps.xml` (`142:1` = 13th/final).
  - `H835` `אַשְׁרֵי`: `26` tok / `25` vv (`144:15` has `2×`; `146:5` = 26th/final).
  - `H8416` `תְּהִלָּה`: `145:1` = **only** psalm titled `תְּהִלָּה`.
  - `H2623` `חָסִיד`: `32` tok (`25` in `Ps`, `7` non-`Ps`); `145:17` & `Jer 3:12` = **only 2 OT verses** calling God `חָסִיד`.
  - `H1984` `הָלַל` in `Ps 150`: `13×` exact.
  - `H5542` `סֶלָה`: `71×` in `Ps.xml` (`143:6` = 71st/final).

---

## 6. Post-Edit Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(142, 151))`
```python
{
  'book': 'PSA', 'chapters': 9, 'verses': 115,
  'issues': [
    'PSA 142: missing auditor_model', 'PSA 143: missing auditor_model',
    'PSA 144: missing auditor_model', 'PSA 145: missing auditor_model',
    'PSA 146: missing auditor_model', 'PSA 147: missing auditor_model',
    'PSA 148: missing auditor_model', 'PSA 149: missing auditor_model',
    'PSA 150: missing auditor_model'
  ],
  'warnings': [], 'info': [],
  'h3068': 40, 'h3069': 0, 'h3050': 11,
  'oav_yhwh': 40, 'olv_yahweh': 40, 'odv_yahweh': 40,
  'poetry': 114, 'sheol_ok': 0,
  'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0
}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`
```python
[(142, ([], [])), (143, ([], [])), (144, ([], [])), (145, ([], [])),
 (146, ([], [])), (147, ([], [])), (148, ([], [])), (149, ([], [])), (150, ([], []))]
```
