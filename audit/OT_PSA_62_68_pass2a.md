# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B11: Chapters 62–68

- **Scope:** `PSA 62–68` (`7` chapters, `114` MT verses, `918` WLC tokens; Book II Elohistic Psalter, featuring archaic Sinai hymn `Ps 68`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `7` chapters** (Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_62..68.json` & `sources/morphhb/wlc/Ps.xml` (all `37` `x-paseq` markers, `62:4` `n="1"` note, `66:7` K/Q, divine-name tallies)
  - **Swete LXX (1909–1930, `Psa 61–67`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 62–68` → **`Swete 61–67`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!)
  - **BDB (1906):** `sources/HebrewLexicon/BrownDriverBriggs.xml` & `LexicalIndex.xml` (`mod=` Roman-numeral verification on every citation)
  - **WLC Frequency / Hapax Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (excluding `x-ketiv` tokens to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`45002006` **Rom 2:6** at `62:13`; `49004008` **Eph 4:8** at `68:19`)
  - **DSS Bounds:** Zero unverified Qumran/Judean Desert scroll citations in `PSA 62–68`

---

## 1. Summary Verdict & Batch B11 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `7` / `114` / `918` | `7` / `114` / `918` | **PASS** |
| Elohistic Psalter `H430` | Keep `God` (no harmonization to `Yahweh`) | `62`: `7`, `63`: `2`, `64`: `3`, `65`: `3`, `66`: `8`, `67`: `6`, `68`: `26` (`55` total) | **PASS** |
| `H3068` (`יְהֹוָה`) | `3` (`64:11; 68:17; 68:27`) | `3` (`YHWH` / `Yahweh` / `Yahweh`) | **PASS** |
| `H3069` (`יְהוִה`, inverted `וְלֵיהוִה אֲדֹנָי`) | `1` (`68:21`) | `1` — `OAV`: `and to YHWH Lord` (per `verify_wisdom.py:284`, no brackets inside `YHWH Lord`), `OLV`: `and to Yahweh the Lord`, `ODV`: `and to Yahweh our Sovereign` | **PASS** |
| Total `YHWH` / `Yahweh` (`OAV`/`OLV`/`ODV`) | `4 / 4 / 4` | `4 / 4 / 4` (`0` all-caps `LORD`) | **PASS** |
| `H3050` (`יָהּ` / *Yah*) | `2` (`68:5; 68:19`) | `2` — **`Yah`** across ALL 3 tiers | **PASS** |
| Prose vs. Poetry | `6` prose (`62:1, 63:1, 64:1, 65:1, 67:1, 68:1`, `0` `\n`) / `108` poetry (`66:1` Cat B `MT = EV`) | `6` prose / `108` poetry, `l_oav == l_olv == l_odv >= 2` on all `108` poetic vv | **PASS** |
| `H5542` (*Selah*) | `10` (`62:5, 9; 66:4, 7, 15; 67:2, 5; 68:8, 20, 33`) | `10` — dedicated `\nSelah` line across ALL 3 tiers | **PASS** |
| Ketiv / Qere | `1/1` (`66:7` `ירימו` / `יָרוּמוּ`) | `1/1` — *Qere* in all 3 main tiers; both `ירימו` and `יָרוּמוּ` verbatim in `exegetical_note` | **PASS** |
| `64:3` = `Swete 63:3` `LXX-B` blank | Genuine Codex Vaticanus omission | Confirmed empty `''` in `Swete 63:3`; explicitly documented | **PASS** |
| `68:19` MT vs. `Eph 4:8` | MT `received gifts among humanity` (contrast `Eph 4:8` in note) | Verified in all 3 tiers; exact `SR.tsv` `49004008` Greek verbatim in note | **PASS** |
| False `Sp2fs` (`2ms` pausal) | `3` (`63:7` `בָּךְ`; `66:4` `לָךְ`; `66:15` `לָּךְ`) | All 3 rendered masculine `you` and clearly noted | **PASS** |
| `x-paseq` Apparatus (`Ps.xml`) | `37` tokens across `33` vv | **Fixed from `11/33` exact to `33/33` (`37/37`, `0` mismatches!)** | **PASS (Edited)** |
| BDB Roman-Numeral Homonyms | All citations match `BrownDriverBriggs.xml` `mod=` | **`1` genuine error fixed (`65:7` `כֹּחַ I` → `כֹּחַ II`)** | **PASS (Edited)** |
| Swete Greek NFC & Bare OXIA | `100%` NFC, `0` bare OXIA | `100%` NFC, `0` bare OXIA, verbatim match across `Psa 61–67` *(editorial `⸆` omitted in `65:12`)* | **PASS** |
| Formatting / Hygiene | Zero ASCII quotes, balanced curly quotes, zero single `[...]` in `OLV`/`ODV`, zero `*`/`_`, zero doubled words, zero `ODV` `shall`/contractions | `0` hygiene issues across all `114` vv | **PASS** |
| `auditor_model` | Keep `""` on all `7` chapters | `""` on `ch_62..68.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`26` Replacements Across `6` Chapters)

No edits were required in `ch_67.json` (all 3 `x-paseq` positions `67:4, 5, 6`, Swete Greek, BDB `חָנַן I`, divine-name count, and all 3 tiers passed clean).

### A. Critical BDB Roman-Numeral Error (`1` Edit)
1. **`PSA 65:7` (`ch_65.json`, `exegetical_note`):**
   - **Before:** `BDB כֹּחַ I H3581—never automated homograph ‘chameleon’`
   - **After:** `BDB כֹּחַ II H3581—never automated homograph כֹּחַ I ‘chameleon’`
   - **Source Verification:** In `BrownDriverBriggs.xml`, `k.bb.ae` (`mod="I"`) is *chameleon*, while **`k.bd.ab` (`mod="II"`)** is *strength, power*.

### B. Hebrew Fidelity & Swete Vorlage Precision (`4` Edits)
2. **`PSA 64:6` (`ch_64.json`, `literary` & `exegetical_note`):**
   - **Before:** `OLV` `saying, “Who can ever see us?”` (note: `as reflected in OLV ‘us’ and Swete αὐτούς`)
   - **After:** `OLV` `saying, “Who can ever see them?”` (note: `matching Swete αὐτούς`)
   - **Source Verification:** MT reads 3mp `לָמוֹ` (`to/at them`), matching `OAV` `them`, `ODV` `them`, and `Swete 63:6` `αὐτούς`.
3. **`PSA 64:8` (`ch_64.json`, `exegetical_note`):**
   - **Before:** `and attaching פְּתָאִים/עוֹלְלִים (‘infants’) to yield βέλος νηπίων (‘an arrow of infants became their wounds’).`
   - **After:** `and reading פְּתָאִים (‘simple/immature ones,’ H6612) for adverb פִּתְאוֹם (‘suddenly’) to yield βέλος νηπίων (‘an arrow of infants became their wounds’).`
   - **Source Verification:** MT reads `חֵץ פִּתְאוֹם`; no `עוֹלְלִים` stands in MT or underlies `βέλος νηπίων`.
4. **`PSA 64:9` (`ch_64.json`, `literary`):**
   - **Before:** `He brings them to ruin, their own tongues turned against them;`
   - **After:** `They bring themselves to ruin, their own tongues turned against them;`
   - **Source Verification:** MT `וַיַּכְשִׁילוּהוּ` is **3mp Hiphil** (with `עָלֵימוֹ לְשׁוֹנָם`), not 3ms `He`.

### C. `Ps.xml` `x-paseq` & `n="1"` Apparatus Fixes (`22` Verses / `23` Misplaced Words Corrected!)

Programmatic comparison against `sources/morphhb/wlc/Ps.xml` revealed that while the translator tracked the **exact verse set (`33` vv) and total count (`37` `x-paseq` markers)**, **`22` verses** either misidentified the preceding word or omitted exact placement:

| Ref | Before (`exegetical_note`) | Verified `Ps.xml` (`prev ׀ next`) | After (`exegetical_note`) |
|---|---|---|---|
| `62:4` | `marks a paseq and carries a Codex L note (n=1) on תְּרָצְּחוּ` | `אָנָה ׀ תְּהוֹתְתוּ` (`n="1"` after `עַל`, before `אִישׁ`) | `marks a paseq after אָנָה and places a Codex L note (n=1) after עַל (before אִישׁ, where Codex L lacks maqqef); on the following verb תְּרָצְּחוּ...` |
| `62:5` | `after שְׂאֵתוֹ` | `מִשְּׂאֵתוֹ ׀ יָעֲצוּ` | `after מִשְּׂאֵתוֹ` *(exact surface prefix)* |
| `62:9` | `after עָם` | `עֵת ׀ עָם` | `after עֵת` |
| `62:10` | `after אָדָם` | `אַךְ ׀ הֶבֶל` | `after אַךְ` |
| `62:12` | `after כִּי` | `אַחַת ׀ דִּבֶּר` | `after אַחַת` |
| `63:2` | `after אֱלֹהִים and after צִיָּה` | `אֱלֹהִים ׀ אֵלִי`; `לְךָ ׀ נַפְשִׁי` | `after אֱלֹהִים and after לְךָ` |
| `64:6` | `after רָע` | `לָמוֹ ׀ דָּבָר` | `after לָמוֹ` |
| `65:8` | `after יַמִּים` | `מַשְׁבִּיחַ ׀ שְׁאוֹן` | `after מַשְׁבִּיחַ` |
| `65:10` | `after אֱלֹהִים` | `הָאָרֶץ ׀ וַתְּשֹׁקְקֶהָ` | `after הָאָרֶץ` |
| `65:14` | `after יִתְרוֹעֲעוּ` | `כָרִים ׀ הַצֹּאן` | `after כָרִים` |
| `66:4` | `after שִׁמְךָ` | `הָאָרֶץ ׀ יִשְׁתַּחֲווּ` | `after הָאָרֶץ` |
| `66:6` | `after שָׁם` | `יָם ׀ לְיַבָּשָׁה` | `after יָם` |
| `66:7` | `after עוֹלָם and after הַסּוֹרְרִים` | `בִּגְבוּרָתוֹ ׀ עוֹלָם`; `הַסּוֹרְרִים ׀ אַל` | `after בִּגְבוּרָתוֹ and after הַסּוֹרְרִים` |
| `66:18` | `after לֹא` | `יִשְׁמַע ׀ אֲדֹנָי` | `after יִשְׁמַע` |
| `68:5` | `after שְׁמוֹ` | `שִׁירוּ ׀ לֵאלֹהִים` | `after שִׁירוּ` |
| `68:7` | `after אֱלֹהִים and after בַּכּוֹשָׁרוֹת` | `אֱלֹהִים ׀ מוֹשִׁיב`; `יְחִידִים ׀ בַּיְתָה` | `after אֱלֹהִים and after יְחִידִים` |
| `68:9` | `after אֱלֹהִים` | `רָעָשָׁה ׀ אַף` | `after רָעָשָׁה` |
| `68:19` | `after עָלִיתָ and after לָקַחְתָּ` | `לַמָּרוֹם ׀ שָׁבִיתָ`; `לִשְׁכֹּן ׀ יָהּ` | `after לַמָּרוֹם and after לִשְׁכֹּן` |
| `68:20` | `after אֲדֹנָי` | `יוֹם ׀ יוֹם` | `after יוֹם` |
| `68:24` | `after מֵאֹיְבִים` | `לְמַעַן ׀ תִּמְחַץ` | `after לְמַעַן` |
| `68:28` | `after שָׂרֵי (of Zebulun)` | `בִּנְיָמִן ׀ צָעִיר` | `after בִּנְיָמִן` |
| `68:31` | `after בִּזַּר` | `אַבִּירִים ׀ בְּעֶגְלֵי` | `after אַבִּירִים` |
| `68:36` | `after יִשְׂרָאֵל` | `נֹתֵן ׀ עֹז` | `after נֹתֵן` |

*(Already-exact `11` verses left unchanged: `62:11, 65:5, 65:6, 65:9, 66:8, 67:4, 67:5, 67:6, 68:17, 68:21`, plus 1st paseq of `63:2, 68:7` and 2nd paseq of `66:7`.)*

---

## 3. Verified Apparatus & Lexical Checks (No Edits Needed)

- **Swete LXX `Psa 61–67`:** All `113` populated verses matched verbatim (`1` genuine `LXX-B` blank confirmed: **`MT 64:3` = `Swete 63:3`**). In `65:12` (`Swete 64:12`), the CSV contains Swete’s inline critical dagger `⸆` (`U+2E06`) before `σου`, cleanly omitted in the readable quote. Cross-verse quotes (`65:6` Hexaplaric/MSS `καὶ τῶν ἐν θαλάσσῃ μακράν`, `68:19` `Swete 67:20` `Κύριος ὁ θεὸς εὐλογητός`) verified accurately.
- **NT Citations (`sources/SR/SR.tsv`):**
  - `62:13` → **Rom 2:6** (`45002006`): `ὃς ἀποδώσει ἑκάστῳ κατὰ τὰ ἔργα αὐτοῦ` — exact verbatim match.
  - `68:19` → **Eph 4:8** (`49004008`): `Διὸ λέγει, “Ἀναβὰς εἰς ὕψος, ᾐχμαλώτευσεν αἰχμαλωσίαν, ἔδωκεν δόματα τοῖς ἀνθρώποις.”` — exact verbatim match.
- **All Other BDB Roman-Numeral Citations Verified Against `BrownDriverBriggs.xml`:**
  - `62:6` `דָּמַם I` (`d.bu.aa`, `mod="I"`) vs. `II` (`d.bv.aa`) — **EXACT**
  - `63:4` `שָׁבַח II` (`v.aq.aa`, `mod="II"`) vs. `I` (`v.ap.aa`) — **EXACT**
  - `63:12` `סָכַר I` (`o.bg.aa`, `mod="I"`) — **EXACT**
  - `65:6` `עָנָה I` (`p.dt.aa`, `mod="I"`) — **EXACT**
  - `65:8` `שָׁבַח I` (`v.ap.aa`, `mod="I"`) — **EXACT**
  - `65:10` `שׁוּק II` (`v.by.aa`, `mod="II"`) — **EXACT**
  - `65:11` `גְּדוּדָה II` (`c.ao.ac`, `mod="II"`, headword `[גְּדוּד, גְּדוּדָה]`) — **EXACT**
  - `65:14` `כַּר II` (`k.cx.af`, `mod="II"`), `עָטַף II` (`p.cf.aa`, `mod="II"`) vs. `III` (`p.cg.aa`), `בַּר III` (`b.dg.ac`, `mod="III"`) — **EXACT**
  - `66:11` `מְצוּדָה I` (`r.ax.ah`, `mod="I"`) vs. `II` (`r.ax.aj`) — **EXACT**
  - `66:14` `צַר II` (`r.dz.ac`, `mod="II"`) — **EXACT**
  - `67:2` `חָנַן I` (`h.dz.aa`, `mod="I"`) vs. `II` (`h.ea.aa`) — **EXACT**
  - `68:11` `חַיָּה II` (`h.cd.ae`, `mod="II"`) — **EXACT**
  - `68:13` `נָוֶה II` (`n.bx.ad`, `mod="II"`) — **EXACT**
  - `68:14` `שְׁפַתַּיִם I` (`v.fe.ad`, `mod="I"`) vs. `II` (`v.fm.ak`); `חָרוּץ V` (`h.gd.ab`, `mod="V"`) — **EXACT**
  - `68:24` `מֵן II` (`m.co.ab`, `mod="II"`) — **EXACT**
  - `68:28` `רָדָה I` (`t.az.aa`, `mod="I"`) vs. `II` (`t.ba.aa`) — **EXACT**
  - `68:31` `חַיָּה I` (`h.cd.ad`, `mod="I"`) — **EXACT**
- **All Hapax / Frequency Claims Verified Across All `39` WLC XML Files (excluding `x-ketiv`):**
  - `62:4` `H2050` = `1`; `63:2` `H3642` = `1`; `64:7` `H2665` = `1`; `65:10` `H7783` = `3`; `65:11` `H1418` = `1`; `66:11` `H4157` = `1`; `66:12` `H7310` = `2` (`Ps 23:5; 66:12`); `66:15` `H4220` = `2` (`Isa 5:17; Ps 66:15`); `66:17` `H7318` = `1`; `68:6` `H1781` = `2` (`1 Sam 24:16; Ps 68:6` in Hebrew OT; Aram `H1782` = `1` in `Ezra 7:25`); `68:7` `H3574` = `1`, `H6707` = `1`; `68:15` `H7706` = `2` in Psalms (`68:15; 91:1`), `H7949` = `1`; `68:16` `H1386` = `2` (`Ps 68:16–17`); `68:17` `H7520` = `1`; `68:18` `H8136` = `1`; `68:21` `H4190` = `1`; `68:27` `H4721` = `2` (`Ps 26:12; 68:27`); `68:28` `H7277` = `1`; `68:30` `H7862` = `3` (`Ps 68:30; 76:12; Isa 18:7`); `68:31` `H7518` = `1`; `68:32` `H2831` = `1`; `68:36` `H8592` = `1`. (**100% exact!**)
- **All `v.1` Divine-Name Tallies Verified:**
  - `Ps 62`: `H430 = 7`, `H136 = 1` (`v.13`), `H3068 = 0` — **EXACT**
  - `Ps 63`: `H430 = 2`, `H410 = 1` (`v.2`), `H3068 = 0` — **EXACT**
  - `Ps 64`: `H430 = 3` (`vv.2, 8, 10`), `H3068 = 1` (`v.11`) — **EXACT**
  - `Ps 65`: `H430 = 3` (`vv.2, 6, 10`), `H3068 = 0` — **EXACT**
  - `Ps 66`: `H430 = 8`, `H136 = 1` (`v.18`), `H3068 = 0` — **EXACT**
  - `Ps 67`: `H430 = 6`, `H3068 = 0` — **EXACT**
  - `Ps 68`: `H430 = 26`, `H410 = 5`, `H136 = 6`, `H3068 = 2` (`vv.17, 27`), `H3069 = 1` (`v.21`), `H3050 = 2` (`vv.5, 19`), `H7706 = 1` (`v.15`) — **EXACT**
  - Also verified `Ps 65:1, 66:1, 67:1, 68:1` all contain `שִׁיר` (`H7892`).

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(62, 69))`:**
  - `chapters: 7 | verses: 114 | poetry: 108 | H3068: 3 | H3069: 1 | H3050: 2 | YHWH/Yahweh: 4 / 4 / 4 | KQ: 1/1 (1) | auditor_ok: 0`
  - **Issues (`7` expected only):** `PSA 62..68: missing auditor_model`
  - **Warnings:** `0` | **Info:** `0`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_62..68`: `errs=[]`, `warns=[]`, `auditor_model=''` on **all `7` chapters**.
- **Post-edit `x-paseq` check:** `37/37` verified, **`0` mismatches**.
- **Post-edit note hygiene:** `0` non-NFC, `0` bare OXIA, `0` ASCII quotes, `0` markdown `*`/`_`, `0` unbalanced curly double quotes.
