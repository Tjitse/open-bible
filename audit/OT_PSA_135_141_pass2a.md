# Pass 2A Word-by-Word Fidelity Audit — Psalms (`PSA`) Batch B24: Chapters 135–141

- **Scope:** `json/ot/PSA/ch_135.json` through `ch_141.json` (`7` chapters, `112` verses, `881` WLC tokens)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Auditor Stamp Guard:** `"auditor_model": ""` preserved on **all 7 chapters** (stamp deferred to Pass 3)
- **Primary Sources Verified:**
  - `data/ot/PSA/ch_135..141.json` & all 39-book WLC XML files (`sources/morphhb/wlc/*.xml`, excluding `x-ketiv` double-counting)
  - `sources/morphhb/wlc/Ps.xml` (`x-paseq` preceding words, `x-ketiv`/`variant` K/Q tags, `n="c"`/`n="k"` notes)
  - `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification)
  - `sources/LXX-Swete-1930/{00-Swete_versification,01-Swete_word_with_punctuations}.csv` (**direct CSV lookup**, map **`PSA 135–141 → Swete 134–140`**)
  - `data/nt/{REV,HEB,ROM}` (SR-GNT citations in `exegetical_note`)
  - `translations/ot/PSA/ch_115.json` (**READ-ONLY** cross-check for `135:15–18 ↔ 115:4–8`)
- **Total Surgical Edits Applied:** **`7` edits across `5` files** (`ch_135`: `1`, `ch_136`: `1`, `ch_137`: `0`, `ch_138`: `0`, `ch_139`: `3`, `ch_140`: `1`, `ch_141`: `1`)

---

## 1. Itemized Before / After Surgical Edit Table (`7` Edits)

| # | File / Ref | Field | Before | After | Primary Source Verification |
|---:|---|---|---|---|---|
| 1 | `ch_135.json` **`135:17`** | `exegetical_note` | `followed by the rare emphatic double-particle negation אֵין־יֶשׁ (‘there is not at all,’ H369 + H3426, paralleled only in 1 Sam 21:9)` | `followed by the rare emphatic double-particle negation אֵין־יֶשׁ (‘there is not at all,’ H369 + H3426, unique to Ps 135:17 in WLC; cf. the graphically identical but distinct interrogative וְאִין יֶשׁ [H371 + H3426] in 1 Sam 21:9 [EV 21:8])` | 39-book WLC scan: adjacent `H369 + H3426` occurs **`1×`** (`Ps.135.17`). `1Sam.21.9` [EV `21:8`] actually prints `וְאִין יֶשׁ` (`c/371` + `3426`, interrogative *if / is there?* — distinct lemma from `H369` negation!). (`Prov 13:7` and `Eccl 4:8` have `יֵשׁ ... וְאֵין` in separate clauses.) |
| 2 | `ch_136.json` **`136:16`** | `exegetical_note` | `‘mouth’ on בַּמִּדְבָּר (‘in/through the wilderness,’ BDB מִדְבָּר I, H4057)` | `‘mouth’ on בַּמִּדְבָּר (‘in/through the wilderness,’ BDB מִדְבָּר II, H4057)` | `BrownDriverBriggs.xml`: `d.ai.ao` `mod="I"` = `[מִדְבָּר] n.m. mouth, as organ of speech, Ct 4:3`; `d.ai.ap` `mod="II"` = `מִדְבָּר n.m. wilderness`. |
| 3 | `ch_139.json` **`139:11`** | `exegetical_note` | `BDB שׁוּף ‘bruise, crush, strike,’ H7779—occurring only 3× in the OT: Gen 3:15, Job 9:17, and here` | `BDB שׁוּף ‘bruise, crush, strike,’ H7779—occurring only 4× across 3 OT verses: Gen 3:15 [2×], Job 9:17, and here` | 39-book WLC scan of `H7779`: **`4` tokens across `3` verses** — `Gen.3.15` (`יְשׁוּפְךָ` + `תְּשׁוּפֶנּוּ`, **`2×`**), `Job.9.17` (`יְשׁוּפֵנִי`), `Ps.139.11` (`יְשׁוּפֵנִי`). |
| 4 | `ch_139.json` **`139:19`** | `exegetical_note` | `WLC marks a paseq divider after אִם־תִּקְטֹל.` | `WLC marks a paseq divider after אֱלוֹהַּ.` | `Ps.xml` `Ps.139.19`: `<seg type="x-paseq">׀</seg>` immediately follows `אֱל֥וֹהַּ`. |
| 5 | `ch_139.json` **`139:21`** | `exegetical_note` | `WLC marks a paseq divider after הֲלוֹא־מְשַׂנְאֶיךָ.` | `WLC marks a paseq divider after יְהוָה.` | `Ps.xml` `Ps.139.21`: `<seg type="x-paseq">׀</seg>` immediately follows `יְהוָ֥ה`. |
| 6 | `ch_140.json` **`140:14`** | `dynamic` | `and the upright will live forever in your presence.` | `and the upright will live in your presence.` | Ungrounded temporal addition: WLC `אַךְ צַדִּיקִים יוֹדוּ לִשְׁמֶךָ יֵשְׁבוּ יְשָׁרִים אֶת־פָּנֶיךָ` contains **zero** `עוֹלָם` (`H5769`), `עַד` (`H5703`), or `נֶצַח` (`H5331`). Removing `forever` restores strict MT fidelity matching `OAV`/`OLV`. |
| 7 | `ch_141.json` **`141:4`** | `exegetical_note` | `WLC marks two paseq dividers (after אַל־תַּט־לִבִּי and עֲלִלוֹת).` | `WLC marks two paseq dividers (after לְדָבָר and עֲלִלוֹת).` | `Ps.xml` `Ps.141.4`: first `<seg type="x-paseq">׀</seg>` immediately follows `לְ/דָבָ֪ר`; second follows `עֲלִל֨וֹת`. |

---

## 2. Hard Locks & Chapter-by-Chapter Checksum Verification (`PSA 135–141`)

| Chapter | Swete | Verses | Tokens | Prose / Poetry | `H3068` | `H3069` | `H3050` | `H7585` | `H5542` | K/Q | `x-paseq` | Edits |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`PSA 135`** | `134` | 21 | 167 | 0 / 21 | 15 | 0 | 4 | 0 | 0 | 0 | 4 | 1 |
| **`PSA 136`** | `135` | 26 | 166 | 0 / 26 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| **`PSA 137`** | `136` | 9 | 84 | 0 / 9 | 2 | 0 | 0 | 0 | 0 | 0 | 5 | 0 |
| **`PSA 138`** | `137` | 8 | 76 | 0 / 8 | 6 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| **`PSA 139`** | `138` | 24 | 177 | 0 / 24 | 3 | 0 | 0 | 1 | 0 | 2 | 3 | 3 |
| **`PSA 140`** | `139` | 14 | 116 | **1** (`v.1`) / 13 | 6 | **1** (`v.8`) | 0 | 0 | 3 | 3 | 2 | 1 |
| **`PSA 141`** | `140` | 10 | 95 | 0 / 10 | 2 | **1** (`v.8`) | 0 | 1 | 0 | 0 | 4 | 1 |
| **Total** | **`134–140`** | **`112`** | **`881`** | **`1` / `111`** | **`35`** | **`2`** | **`4`** | **`2`** | **`3`** | **`5/5`** | **`20`** | **`7`** |

- **`H3068` (`35`) + `H3069` (`2`) = `37`**: `OAV` `YHWH = 37`, `OLV` `Yahweh = 37`, `ODV` `Yahweh = 37`, all-caps `LORD = 0`.
- **Inverted `H3069 + H136` (`2/2`):** **`140:8`** & **`141:8`** — `OAV: YHWH my Lord`, `OLV: Yahweh my Lord`, `ODV: Yahweh my Sovereign` (**zero** brackets between `YHWH` and `Lord`). Non-compound adjacent `135:5` (`יְהוָה` / `וַאֲדֹנֵינוּ`) properly kept distinct.
- **`H3050` (*Yah*, `4/4`):** `135:1, 3, 21` imperative (`OAV/OLV: Praise Yah!`, `ODV: Hallelujah!`) + `135:4` standalone `Yah` across all 3 tiers.
- **`H7585` (*Sheol*, `2/2`):** `139:8`, `141:7` — `Sheol` locked across all 3 tiers.
- **`H5542` (*Selah*, `3/3`):** `140:4, 6, 9` — each on its own dedicated final line across all 3 tiers.
- **Defective `לְעֹלָם` check (`ch_136`):** Only `136:3` is defective; all other 25 verses (`136:1–2, 4–26`) are plene `לְעוֹלָם` — note exact.

---

## 3. Specialized Audit Checks

### 3.A All `20` `x-paseq` Dividers Verified Against `Ps.xml`
- **Verified exact (`17/20` before edit):** `135:1` (`יָהּ`), `135:9` (`שָׁלַח`), `135:11` (`לְסִיחוֹן`), `135:21` (`יְהוָה`), `137:1` (`נַהֲרוֹת`), `137:6` (`לְשׁוֹנִי`), `137:7` (`יְהוָה`, `עָרוּ`), `137:9` (`אַשְׁרֵי`), `138:1` (`לְדָוִד`), `138:7` (`אֵלֵךְ`), `139:16` (`גָּלְמִי`), `140:5` (`יְהוָה`), `140:6` (`גֵאִים`), `141:4` (2nd: `עֲלִלוֹת`), `141:5` (`צַדִּיק`), `141:8` (`אֵלֶיךָ`).
- **Corrected (`3/20`):** `139:19` (`אֱלוֹהַּ`), `139:21` (`יְהוָה`), `141:4` (1st: `לְדָבָר`).

### 3.B All `5/5` Masoretic *Ketiv / Qere* Pairs & WLC `n=` Notes
1. **`139:6`**: K `פלאיה` / Q `פְּלִיאָה` — verified verbatim, primary tiers follow Qere.
2. **`139:16`**: K `ו/לא` / Q `וְלוֹ` — verified verbatim, primary tiers follow Qere (`Swete 138:16` `καὶ οὐδεὶς ἐν αὐτοῖς` corroborating Ketiv noted!).
3. **`140:10`**: K `יכסו/מו` / Q `יְכַסֵּמוֹ` — verified verbatim, WLC `n="k"` (*consonants in L differ from BHS*) noted accurately, primary tiers follow Qere.
4. **`140:11`**: K `ימיטו` / Q `יִמּוֹטוּ` — verified verbatim, primary tiers follow Qere.
5. **`140:13`**: K `ידעת` / Q `יָדַעְתִּי` — verified verbatim, primary tiers follow Qere.
- Also verified `138:7` `note(n="c")` (*accents in L differ from BHS*) on `אֹיְבַי`.

### 3.C Swete LXX Direct CSV Verification (`PSA 135–141 → Swete 134–140`)
- All `112` verses checked directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`.
- **`136:23` (`Swete 135:23`):** Confirmed **genuine `LXX-B` blank (`''`)** — note accurately explains homoioteleuton across the 26× refrain.
- **`135:21` → `136:1`:** Confirmed Swete transfers closing `Ἁλληλουιά` from `134:21` to opening of `135:1`.
- **All quoted Swete Greek strings** across `ch_135..141` match CSV verbatim (`135:1`–`141:10`, including `135:1` `Ἁλληλουιά. Αἰνεῖτε...`, `138:1`, `138:7`, `140:4`, `140:9`, `141:5`).
- **All 4 SR-GNT NT citations verified verbatim** against `data/nt/`: `135:1` (`REV 19:5`), `135:14` (`HEB 10:30`), `137:8` (`REV 18:6`), `140:4` (`ROM 3:13`).

### 3.D BDB `mod=` Homonym Verification (`BrownDriverBriggs.xml`)
- **Verified correct (`18+` entries):** `135:1` `הָלַל II` (*praise*), **`135:7` `נָשִׂיא II`** (*rising mist, vapor* — 4× in WLC: `Jer 10:13; 51:16; Prov 25:14; Ps 135:7`), `135:16` `עַיִן I` (*eye*), `136:1` `חֶסֶד I` (*steadfast love*), `136:24` `צַר III` (*adversary*), `137:2` `עֲרָבָה II` (*poplar*), `138:3` `עָנָה I` (*answer*), `138:7` `אַף I` (*anger/wrath*), `139:2, 17` `רֵעַ III` (*purpose, aim*), `139:3` `רָבַע II` (*lie down*), `139:3` `סָכַן I` (*Hiphil: be familiar with*), `139:5` `צוּר II` (*confine*) vs `צוּר IV` (*fashion*), `139:12` `אוֹרָה I` (*light*), `139:13` `סָכַךְ II` (*weave together*), `139:17` `עָצַם I` (*be vast*), `139:20` `עָר II` (*adversary*), `139:24` `עֹצֶב I` (*pain*) vs `עֹצֶב II` (*idol*), `140:3` `גּוּר II` (*stir up strife*), `140:6` `חֶבֶל I` (*cord*), `140:8` `סָכַךְ I` (*cover*), `140:9` `פּוּק II` (*bring out/promote*), `140:12` `צוּד I` (*hunt*), `141:1` `חוּשׁ I` (*make haste*), `141:4` `עָלַל I` (*act severely*), `141:4` `לָחַם II` (*eat*).
- **Corrected (`1`):** **`136:16` `BDB מִדְבָּר I` → `BDB מִדְבָּר II`** (*wilderness*, `d.ai.ap`).

### 3.E `Sp2fs`, `HTa`, `Sp1cp` & 39-Book WLC Corpus Counts
- **Genuine `2fs` (`6` `Sp2fs` suffixes + `1` `2fs` verb):** `135:9` (`בְּתוֹכֵכִי`, Egypt), `137:5` (`אֶשְׁכָּחֵךְ`, Jerusalem), `137:6` (`אֶזְכְּרֵכִי`, Jerusalem), `137:8` (`לָךְ`, `גְּמוּלֵךְ`, plus `HVqp2fs` verb `שֶׁגָּמַלְתְּ`, Daughter Babylon), `137:9` (`עֹלָלַיִךְ`, Daughter Babylon) — all accurately rendered and noted!
- **False `Sp2fs` (pausal `2ms` addressing God):** `139:18` (`עִמָּךְ`), `141:1` (`לָךְ`) — both rendered as `2ms` and flagged accurately!
- **False `Sp1cp`:** `137:6` (`לְשׁוֹנִי`) — correctly rendered `1cs` (*my tongue*) and noted!
- **False `HTa`:** `138:7` (`אַף` `H639`, *wrath/anger*) — properly rendered noun *wrath/fury* (contrast `135:17` genuine `HTa` `H637` *indeed / nor*).
- **39-book WLC counts verified (excluding `x-ketiv`):** `H1506` (`2`: `Gen 15:17; Ps 136:13`), `H1564` (`1`), `H1817a` (`1`), `H2162` (`1`), `H376` `אִישִׁים` (`3`: `Isa 53:3; Prov 8:4; Ps 141:4`), `H3970` (`1`), `H4073` (`1`), `H4113` (`1`), `H4364b` (`1`), `H4516` (`1`), `H5266` (`1`), `H5387b` (`4`), `H5919` (`1`), `H6145` (`2`: `1 Sam 28:16; Ps 139:20`), `H6213` Pual (`1`), `H6329` (`7`), `H6991` (`3`: `Job 13:15; 24:14; Ps 139:19`), `H7252` (`1`), `H7454` (`2`: `Ps 139:2, 17`), **`H7779` (`4×` across `3` vv — fixed in `139:11`!)**, `H8108` (`1`), `H8216` (`2`: `Eccl 10:6; Ps 136:23`), `H8312` (`2`: `Ps 94:19; 139:23`), `H8437` (`1`), `H8618` (`1`), **`H369+H3426` (`1` — fixed in `135:17`!)**.

### 3.F Doublet Cross-Check: `135:15–18` ↔ `115:4–8` (`ch_115.json` READ-ONLY)
- **`135:16 ↔ 115:5`:** **EXACT** across all 3 tiers (`OAV`, `OLV`, `ODV`).
- **`135:18 ↔ 115:8`:** **EXACT** across all 3 tiers (`OAV`, `OLV`, `ODV`).
- **`135:15 ↔ 115:4`:** Genuine MT difference preserved (`עֲצַבֵּי הַגּוֹיִם` *the idols of the nations* vs `עֲצַבֵּיהֶם` *their idols*). **Unintentional `OLV` divergence flagged for Pass 2B:** `135:15` `OLV` reads `the handiwork of mortal hands.` whereas certified `115:4` `OLV` reads **`the craft of mortal hands.`** (identical Hebrew `מַעֲשֵׂה יְדֵי אָדָם`; `OAV` and `ODV` already match verbatim!).
- **`135:17 ↔ 115:6–7`:** Genuine MT differences faithfully preserved (`יַאֲזִינוּ` vs `יִשְׁמָעוּ`, plus `אַף אֵין־יֶשׁ־רוּחַ בְּפִיהֶם` replacing `115:6b–7`).

---

## 4. Recommendations Flagged for Pass 2B (Non-Blocking Polish)
1. **`135:15` `OLV`:** Harmonize `the handiwork of mortal hands.` → `the craft of mortal hands.` to match certified `ch_115.json` `115:4` (identical MT `מַעֲשֵׂה יְדֵי אָדָם`).
2. **`138:1` `ODV`:** `A psalm of David.` adds `A psalm` where MT has only `לְדָוִד` (`OAV`/`OLV` read `Of David.`). Consider aligning or noting dynamic heading supply.
3. **`139:16` `ODV`:** `when every single one belonged to him.` smooths Qere `וְלוֹ אֶחָד בָּהֶם` (`one among them` in `OAV`/`OLV`); verify clarity vs literalness in Pass 2B.
4. **Optional `[EV ch:v]` labels on secondary cross-references in `exegetical_note`:** e.g., `135:13` `Ps 102:13 [EV 102:12]`, `137:9` `Hos 14:1 [EV 13:16]`, `138:2` `Ps 5:8 [EV 5:7]`, `138:8` `Ps 57:3 [EV 57:2]`, `139:8` `Ps 6:6 [EV 6:5]`, `139:9` `Mal 3:20 [EV 4:2]`, `140:6` `Ps 142:4 [EV 142:3]`, `140:11` `Ps 18:13 [EV 18:12]`, `141:3` `Ps 39:2 [EV 39:1]`, `141:9` `Ps 140:5–6 [EV 140:4–5]`, `141:10` `Ps 7:16 [EV 7:15]`.

---

## 5. Post-Edit Verifier Outputs

```text
verify_wisdom.verify_range("PSA", range(135, 142)):
  book: PSA | chapters: 7 | verses: 112 | poetry: 111 | prose: 1 (140:1)
  h3068: 35 | h3069: 2 | h3050: 4 | oav_yhwh: 37 | olv_yahweh: 37 | odv_yahweh: 37
  sheol_ok: 2 | kq_ok: 5 | kq_total: 5 | kq_pairs: 5 | auditor_ok: 0
  warnings: [] | info: []
  issues: [
    'PSA 135: missing auditor_model',
    'PSA 136: missing auditor_model',
    'PSA 137: missing auditor_model',
    'PSA 138: missing auditor_model',
    'PSA 139: missing auditor_model',
    'PSA 140: missing auditor_model',
    'PSA 141: missing auditor_model'
  ]

export_bible.audit_ot_chapter (all 7 chapters, auditor_model == ''):
  ch_135: ([], [])
  ch_136: ([], [])
  ch_137: ([], [])
  ch_138: ([], [])
  ch_139: ([], [])
  ch_140: ([], [])
  ch_141: ([], [])
```

- Zero straight ASCII quotes, zero unbalanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero markdown `*`/`_`, zero all-caps `LORD`, zero `hell`/`grave` substitutions for `H7585`, and `auditor_model == ""` preserved on all 7 files.
