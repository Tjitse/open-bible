# Pass 2A Word-by-Word Fidelity Audit — Psalms (`PSA`) Batch B23: Chapters 120–134

> **Collection:** All `15` *Songs of Ascents* (`PSA 120–134`, `101` poetic verses, `810` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`  
> **File Scope:** `translations/ot/PSA/ch_120.json` – `ch_134.json` (in-place surgical edits only; **`"auditor_model": ""` preserved on ALL `15` files** for Pass 3 stamping)  
> **Sources Verified Directly:** WLC/OSHB (`sources/morphhb/wlc/Ps.xml`, `data/ot/PSA/ch_120..134.json`), BDB (`sources/HebrewLexicon/BrownDriverBriggs.xml`), Swete LXX (`sources/LXX-Swete-1930/{00-Swete_versification,01-Swete_word_with_punctuations}.csv`, map **`PSA 120–134 → Swete 119–133`**), `translations/ot/2CH/ch_06.json` & `data/ot/2CH/ch_06.json` (`2CH 6:41–42`), and `sources/SR/SR.tsv` (NT Greek quotes).

---

## 1. Executive Summary & Edit Count

- **Total Verses Audited Word-by-Word:** **`101` / `101`** (`OAV`, `OLV`, `ODV`, and `exegetical_note`)
- **Total Surgical Edits Applied:** **`24` edits across `9` chapters** (`ch_120, 121, 122, 125, 126, 129, 130, 132, 134`)
  - **`2`** `OAV` (`analytical`) hyper-literal transparency refinements (`132:11, 132:12` — `לְכִסֵּא־לָךְ`)
  - **`22`** `exegetical_note` factual/precision fixes:
    - **`3`** wrong WLC chapter-overview token counts fixed (`121:1` `55→56`, `122:1` `61→62`, `132:1` `134→131`; sum verified **`810`**)
    - **`1`** wrong WLC `<note n="c">` target word fixed (`126:6`: `הַזָּרַע` → **`בֹּא־יָבוֹא`** / immediately after `יָבוֹא`)
    - **`1`** factual lexical error fixed (`132:16`: `2 Chr 6:41` uses cognate `תְשׁוּעָה` `H8668`, NOT identical noun `יֶשַׁע` `H3468`)
    - **`1`** `2 Chr 6:42` suffix comparison added (`132:10`: `מְשִׁיחֶךָ` sg. vs. `2 Chr 6:42` `מְשִׁיחֶיךָ`)
    - **`1`** Swete `LXX-B` mood variant added (`121:7`: `Swete 120:7` aorist optative `φυλάξαι` vs. MT `yiqtol` `יִשְׁמֹר`)
    - **`1`** BDB headword spelling precision (`122:7`: `BDB חֵל`, here *plene* `חֵיל`)
    - **`1`** hapax vs. by-form precision (`129:7`: `H2683` `חֵצֶן` form-hapax vs. `H2684` `חֹצֶן` in `Isa 49:22; Neh 5:13`)
    - **`1`** number precision (`130:2`: plural `קַשֻּׁבוֹת` in `2 Chr 6:40; 7:15` vs. singular `קַשֶּׁבֶת` in `Neh 1:6, 11`)
    - **`12`** missing `[EV ch:v]` tags added for MT-shifted cross-references (`120:1, 120:6, 125:1, 126:4, 129:1, 129:5, 130:1, 130:3, 132:6, 132:11, 132:12, 134:2`)
- **Zero edits** needed in `OLV` or `ODV` (all `101` verses clean, idiomatic, faithful, and Charter-compliant).
- **Verifier Status:** **`verify_wisdom.verify_range("PSA", range(120, 135))`** reports **ONLY** the `15` expected `missing auditor_model` notices (`0` other issues, `0` warnings); **`export_bible.audit_ot_chapter`** reports **`([], [])` on `15/15` chapters**.

---

## 2. Hard Locks & Charter Compliance Check (`PSA 120–134`)

| Hard Lock / Check | Expected | Verified Result | Status |
|---|---|---|---|
| Prose / Poetry split | `prose=0, poetry=101` | `prose=0, poetry=101` (all `15` Cat B `v.1` headings poetic) | PASS |
| `H3068` (`יְהֹוָה`) | `51` (`OAV`: `YHWH`, `OLV/ODV`: `Yahweh`, `0` `LORD`) | `51 / 51 / 51` (`{120:2, 121:5, 122:3, 123:2, 124:4, 125:4, 126:4, 127:3, 128:3, 129:3, 130:4, 131:2, 132:6, 133:1, 134:5}`), `0` `LORD` | PASS |
| `H3069` (`יְהוִה`) | `0` | `0` | PASS |
| `H3050` (`יָהּ` → `Yah`) | `2` (`122:4, 130:3`) | `2` (`122:4, 130:3`), locked `Yah` across all 3 tiers | PASS |
| `H7585` (*Sheol*) | `0` | `0` | PASS |
| Masoretic `K/Q` | `2/2` (`126:4`, `129:3`) | `2/2` verified verbatim against `Ps.xml` | PASS |
| WLC `n="q"` / `n="1"` / `n="c"` | `123:4`, `124:4`, `126:6` | Verified in `Ps.xml`; fixed `126:6` target (`בֹּא־יָבוֹא`) | PASS |
| `x-paseq` count & placement | `16` markers / `13` vv | `16/16` matched verbatim (`122:5; 126:6; 127:1[3×], 2; 128:3; 129:8; 131:1[2×], 2; 132:11, 12; 133:2, 3; 134:1`) | PASS |
| `auditor_model` guard | `""` on all `15` files | `""` on all `15` files | PASS |
| Line parity / ASCII quotes / `[...]` / `*` / `ODV` `shall` & contractions | `0` violations | `0` violations across all `101` verses (`100%` balanced multi-verse curly quotes in `124:1–5`, `129:1–3`, `132:3–5, 11–12, 14–18`) | PASS |
| Total WLC tokens | `810` (`brief_PSA.md`) | `51+56+62+41+57+49+50+60+47+54+54+33+131+40+25 = 810` | PASS |

---

## 3. Complete Itemized Before / After Edit Table (`24` Edits)

| # | Ref | Field | Before | After | Source / Reason |
|---:|---|---|---|---|---|
| 1 | `120:1` | `exegetical_note` | `cf. Jonah 2:3—override` | `cf. Jonah 2:3 [EV 2:2]—override` | MT/EV versification clarity (`Jonah 2:3` MT = `2:2` EV) |
| 2 | `120:6` | `exegetical_note` | `cf. Ps 65:10).` | `cf. Ps 65:10 [EV 65:9]).` | Category A1 shifted Psalm (`Ps 65:10` MT = `65:9` EV) |
| 3 | `121:1` | `exegetical_note` | `8 poetic verses (55 WLC tokens)` | `8 poetic verses (56 WLC tokens)` | Actual `data/ot/PSA/ch_121.json` token sum = **`56`** |
| 4 | `121:7` | `exegetical_note` | `gathers the whole person under Yahweh’s care.` | `gathers the whole person under Yahweh’s care (note Swete 120:7 shifts the second verb from future φυλάξει to aorist optative φυλάξαι, ‘may he guard’).` | Direct Swete CSV `120:7` mood check |
| 5 | `122:1` | `exegetical_note` | `9 poetic verses (61 WLC tokens)` | `9 poetic verses (62 WLC tokens)` | Actual `data/ot/PSA/ch_122.json` token sum = **`62`** |
| 6 | `122:7` | `exegetical_note` | `(BDB חֵיל ‘outer rampart, fortification wall,’ H2426` | `(BDB חֵל, here plene חֵיל, ‘rampart, fortress,’ H2426` | `BrownDriverBriggs.xml` `id=h.bf.ae` (`w=חֵל`, `def=rampart; fortress`) |
| 7 | `125:1` | `exegetical_note` | `cf. Ps 46:6)` | `cf. Ps 46:6 [EV 46:5])` | Category A1 shifted Psalm (`Ps 46:6` MT = `46:5` EV) |
| 8 | `126:4` | `exegetical_note` | `in Ps 85:2)—` | `in Ps 85:2 [EV 85:1])—` | Category A1 shifted Psalm (`Ps 85:2` MT = `85:1` EV) |
| 9 | `126:6` | `exegetical_note` | `and accent note n=c on הַזָּרַע (Codex L accent differing from BHS).` | `and accent note n=c after בֹּא־יָבוֹא (immediately following יָבוֹא, Codex L accent differing from BHS).` | **Critical WLC `Ps.xml` fix:** `<note n="c">` follows `<w id="19Qnt">יָב֥וֹא</w>`, NOT `הַזָּרַע` |
| 10 | `129:1` | `exegetical_note` | `(cf. Hos 2:17; Jer 2:2).` | `(cf. Hos 2:17 [EV 2:15]; Jer 2:2).` | MT/EV versification clarity (`Hos 2:17` MT = `2:15` EV) |
| 11 | `129:5` | `exegetical_note` | `cf. Ps 35:4; 40:15)` | `cf. Ps 35:4; 40:15 [EV 40:14])` | Category A1 shifted Psalm (`Ps 40:15` MT = `40:14` EV) |
| 12 | `129:7` | `exegetical_note` | `OT hapax חֵצֶן (‘bosom / fold of a garment’ used to carry gathered grain, H2683; Swete τὸν κόλπον αὐτοῦ)` | `OT form-hapax חֵצֶן (‘bosom / fold of a garment’ used to carry gathered grain, H2683; cf. by-form חֹצֶן H2684 in Isa 49:22; Neh 5:13; Swete τὸν κόλπον αὐτοῦ)` | WLC check: `H2683` = `1×` (`Ps 129:7`), by-form `H2684` = `2×` (`Isa 49:22; Neh 5:13`) |
| 13 | `130:1` | `exegetical_note` | `Ps 69:3, 15; Isa 51:10;` | `Ps 69:3, 15 [EV 69:2, 14]; Isa 51:10;` | Category A1 shifted Psalm (`Ps 69:3, 15` MT = `69:2, 14` EV) |
| 14 | `130:2` | `exegetical_note` | `matching locked 2 Chr 6:40; 7:15; Neh 1:6, 11!)` | `matching plural קַשֻּׁבוֹת in locked 2 Chr 6:40; 7:15 and singular קַשֶּׁבֶת in Neh 1:6, 11!)` | WLC morphology precision (`H7183`: `5×` total across OT) |
| 15 | `130:3` | `exegetical_note` | `cf. Ps 1:5; 76:8; Nah 1:6).` | `cf. Ps 1:5; 76:8 [EV 76:7]; Nah 1:6).` | Category A1 shifted Psalm (`Ps 76:8` MT = `76:7` EV) |
| 16 | `132:1` | `exegetical_note` | `18 poetic verses (134 WLC tokens—by far the longest Song of Ascents!)` | `18 poetic verses (131 WLC tokens—by far the longest Song of Ascents!)` | Actual `data/ot/PSA/ch_132.json` token sum = **`131`** |
| 17 | `132:6` | `exegetical_note` | `Ruth 4:11; Mic 5:1)` | `Ruth 4:11; Mic 5:1 [EV 5:2])` | MT/EV versification clarity (`Mic 5:1` MT = `5:2` EV) |
| 18 | `132:10` | `exegetical_note` | `and unambiguous singular מְשִׁיחֶךָ (‘your anointed one,’ H4899; Swete τοῦ χριστοῦ σου—referring` | `and unambiguous singular מְשִׁיחֶךָ (‘your anointed one,’ H4899, vs. plural-looking מְשִׁיחֶיךָ in 2 Chr 6:42, which Swete omits; Swete 131:10 τοῦ χριστοῦ σου—referring` | Verified MT divergence vs. `2CH 6:42` |
| 19 | `132:11` | `analytical` | `I will set [one] upon your throne.` | `I will set [one] upon [a] throne for you.` | Hyper-literal `OAV` transparency for `לְכִסֵּא־לָךְ` (indefinite + pausal `2ms` `לָךְ`) |
| 20 | `132:11` | `exegetical_note` | `and Ps 89:4, 36).` | `and Ps 89:4, 36 [EV 89:3, 35]).` | Category A1 shifted Psalm (`Ps 89:4, 36` MT = `89:3, 35` EV) |
| 21 | `132:12` | `analytical` | `will sit upon your throne.”` | `will sit upon [a] throne for you.”` | Hyper-literal `OAV` transparency for `לְכִסֵּא־לָךְ` (indefinite + pausal `2ms` `לָךְ`) |
| 22 | `132:12` | `exegetical_note` | `Ps 89:31–38).` | `Ps 89:31–38 [EV 89:30–37]).` | Category A1 shifted Psalm (`Ps 89:31–38` MT = `89:30–37` EV) |
| 23 | `132:16` | `exegetical_note` | `יֶשַׁע (‘salvation/deliverance,’ H3468—the very word 2 Chr 6:41 retrospectively weaves into Solomon’s adaptation of v. 9!)` | `יֶשַׁע (‘salvation/deliverance,’ H3468—from the same root ישׁע as תְשׁוּעָה, H8668, which 2 Chr 6:41 weaves into Solomon’s adaptation of v. 9!)` | **Factual fix:** `2 Chr 6:41` reads `תְשׁוּעָה` (`H8668`), NOT `יֶשַׁע` (`H3468`) |
| 24 | `134:2` | `exegetical_note` | `Ps 28:2; 63:5)` | `Ps 28:2; 63:5 [EV 63:4])` | Category A1 shifted Psalm (`Ps 63:5` MT = `63:4` EV) |

---

## 4. Detailed Philological & Apparatus Verification

### 4.1 BDB `mod=` Roman-Numeral Verification (`BrownDriverBriggs.xml`)
All homonym distinctions cited in `PSA 120–134` were checked directly against `BrownDriverBriggs.xml` (`id=` & `mod=`):
- **`120:1`** `מַעֲלָה II` (`id=p.cs.ao`, `mod='II'`, *step; stair*) — PASS; `עָנָה I` (`id=p.dt.aa`, `mod='I'`, *answer; respond*) — PASS
- **`120:5`** `גּוּר I` (`id=c.bf.aa`, `mod='I'`, *sojourn*) vs. `גּוּר III` (*dread*) — PASS
- **`122:7`** `חֵל` (`id=h.bf.ae`, `mod=''`, *rampart; fortress*, here *plene* `חֵיל`) — **Updated** headword spelling
- **`123:2–3`** `חָנַן I` (`id=h.dz.aa`, `mod='I'`, *shew favour; be gracious*) vs. `חָנַן II` (*be loathsome*) — PASS
- **`126:1`** `שִׁיבָה II` (`id=v.bn.ac`, `mod='II'`, *restoration*) — PASS; `חָלַם II` (`id=h.cv.aa`, `mod='II'`, *dream*) vs. `חָלַם I` (*be healthy*) — PASS
- **`126:5; 129:7`** `קָצַר II` (`id=s.cx.aa`, `mod='II'`, *reap; harvest*) vs. `קָצֵר I` (*be short*) — PASS
- **`126:6`** `מֶשֶׁךְ I` (`id=m.du.ab`, `mod='I'`, *a drawing; drawing up; a trail*) vs. `מֶשֶׁךְ II` (*the Moschi*) — PASS
- **`129:1–2`** `צָרַר II` (`id=r.ea.aa`, `mod='II'`, *shew hostility toward; vex*) vs. `צָרַר I` (*bind; tie up*) — PASS
- **`129:3`** `חָרַשׁ I` (`id=h.gk.aa`, `mod='I'`, *cut in; engrave; plough*) vs. `חָרֵשׁ II` (*be silent*) — PASS
- **`129:7`** `עִמֵּר` (`id=p.dn.ae`, *bind sheaves*, distinct from `עָמַר II` *deal tyrannically*) — PASS
- **`130:7`** `חֶסֶד I` (`id=h.ed.ab`, `mod='I'`, *goodness; kindness; mercy*) vs. `חֶסֶד II` (*shame; reproach*) — PASS
- **`131:2`** `שָׁוָה I` (`id=v.bp.aa`, `mod='I'`, *be even; smooth*) — PASS; `דָּמַם I` (`id=d.bu.aa`, `mod='I'`, *be silent; still*) vs. `דָּמַם II` (*wail*) — PASS
- **`132:1`** `עָנָה III` (`id=p.dv.aa`, `mod='III'`, *be bowed down; afflicted*) vs. `עָנָה II` (*be occupied*) — PASS
- **`132:6`** `יַעַר I` (`id=j.cl.ab`, `mod='I'`, *wood; forest; thicket*) vs. `יַעַר II` (*honeycomb*) — PASS
- **`132:9, 16`** `רָנַן` (`id=t.de.aa`, `mod=''`, *give a ringing cry*) vs. OSHB false `רוּן` (*overcome*) — PASS
- **`132:15`** `צַיִד II` (`id=r.ay.ab`, `mod='II'`, *provision; food*) vs. `צַיִד I` (*hunting; game*) — PASS
- **`133:1`** `נָעִים I` (`id=n.ed.ad`, `mod='I'`, *pleasant; delightful*) vs. `נָעִים II` (*musical*) — PASS
- **`133:2`** `מִדָּה I` (`id=m.al.ac`, `mod='I'`, *measure; garment*) vs. `מִדָּה II` (*tribute*) — PASS

### 4.2 Direct Swete LXX CSV (`PSA 120–134 → Swete 119–133`) & Superscriptions
- Every single one of the `101` verses was read directly against Swete `119–133` from `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`. All `101` Greek quotes inside `exegetical_note` match Swete CSV verbatim (including `121:4` `ἐξυπνώσει` slip in B, `122:6` colon inversion, `122:7` `δυνάμει`, `122:9` omission of `טוֹב`, `126:1` `παρακεκλημένοι`, `127:1` omission of `לִשְׁלֹמֹה`, `127:4` `ἐκτετιναγμένων`, `129:3–4` moral paraphrase / `αὐχένα`, `129:8` `ἐφ᾽ ἡμᾶς`, `130:4–5` boundary shift & `νόμον`, `130:6` `μέχρι νυκτός`, `130:7` omission of opening clause, `131:2` `ἀνταποδώσεις`, `132:4` 3rd colon, `132:8` `ἁγιάσματός`, `132:15` `τὴν χήραν`, `132:17` `τῷ χριστῷ σου`, `132:18` `τὸ ἁγίασμά μου`, `134:1–2` `ἐν αὐλαῖς οἴκου θεοῦ ἡμῶν` & `ἐν ταῖς νυξίν` shift).
- **Superscriptions (`v.1` Cat B, all poetic):**
  - `120, 122–134`: `שִׁיר הַמַּעֲלוֹת` (`A song of ascents.`) — PASS
  - `121:1`: `שִׁיר לַמַּעֲלוֹת` (`A song for the ascents.`) — **`לְ` distinction preserved!**
  - `122:1, 124:1, 131:1, 133:1`: `לְדָוִד` (*of David*) — PASS
  - `127:1`: `לִשְׁלֹמֹה` (*of Solomon*; verified `1/2` Psalms attributed to Solomon alongside `Ps 72:1`) — PASS

### 4.3 WLC 39-Book Corpus Counts (Excluding `x-ketiv`)
- `H190` (`אוֹיָה`, `120:5`): **`1`** — PASS
- `H1349` (`גַּאֲיוֹן`, `123:4`): **`1`** — PASS
- `H233` (`אֲזַי`, `124:3–5`): **`3`** (`Ps 124:3, 4, 5` only) — PASS
- `H2121` (`זֵידוֹן`, `124:5`): **`1`** — PASS
- `H6128` (`עֲקַלְקַל`, `125:5`): **`2`** (`Judg 5:6; Ps 125:5`) — PASS
- `H7870` (`שִׁיבָה II`, `126:1`): **`1`** — PASS
- `H4901` (`מֶשֶׁךְ I`, `126:6`): **`2`** (`Job 28:18; Ps 126:6`) — PASS
- `H8363` (`שָׁתִיל`, `128:3`): **`1`** — PASS
- `H2683` (`חֵצֶן`, `129:7`): **`1`** (by-form `H2684` `חֹצֶן`: **`2`**, `Isa 49:22; Neh 5:13`) — **Updated `129:7`**
- `H6014` (`עָמַר` Piel, `129:7`): **`3`** total (`Deut 21:14; 24:7` Hithpael *tyrannize*, `Ps 129:7` Piel *bind sheaves* — `1×` in this sense) — PASS
- `H5547` (`סְלִיחָה`, `130:4`): **`3`** (`Dan 9:9; Neh 9:17; Ps 130:4`) — PASS
- `H7183` (`קַשָּׁב`, `130:2`): **`5`** (`2 Chr 6:40; 7:15` pl. `קַשֻּׁבוֹת`; `Neh 1:6, 11` sg. `קַשֶּׁבֶת`; `Ps 130:2` pl.) — **Updated `130:2`**
- `H8153` (`שְׁנָת`, `132:4`): **`1`** — PASS

### 4.4 `Ketiv/Qere`, Special WLC Notes & `Sp2fs` Audit
- **`123:4`** (`<note n="q">`): Codex L / WLC prints single word `לִגְאֵיוֹנִים` (`H1349`) without K/Q tag vs. BHS two-word K/Q `לִגְאֵי יוֹנִים` — accurately documented.
- **`124:4`** (`<note n="1">`): Attached directly to `נַחְלָה` (`id=19kv1`) — accurately documented.
- **`126:4`** (`K/Q 1/2`): `Ketiv שבותנו` (`שבות/נו`) vs. `Qere שְׁבִיתֵנוּ` (`שְׁבִיתֵ֑/נוּ`, `H7622`) — primary tiers follow Qere; matches `Ps.xml` verbatim.
- **`126:6`** (`<note n="c">`): **Fixed** — `<note n="c">` follows **`בֹּא־יָבוֹא`** (`יָב֥וֹא`), NOT `הַזָּרַע`.
- **`129:3`** (`K/Q 2/2`): `Ketiv למענותם` (`ל/מענות/ם`, pl.) vs. `Qere לְמַעֲנִיתָם` (`לְ/מַעֲנִיתָֽ/ם`, sg., `H4618`) — primary tiers follow singular Qere (`their furrow`); matches `Ps.xml` verbatim.
- **False `Sp2fs` (pausal `2ms` — ALL `4` translated as `2ms` & accurately noted):** `120:3` (`לָךְ`), `128:2` (`לָךְ`), `132:11` (`לָךְ`), `132:12` (`לָךְ`).
- **Genuine `2fs` (Lady Jerusalem — ALL `6` preserved):** `122:2` (`בִּשְׁעָרַיִךְ`), `122:6` (`אֹהֲבָיִךְ`), `122:7` (`בְּחֵילֵךְ`, `בְּאַרְמְנוֹתָיִךְ`), `122:8` (`בָּךְ`), `122:9` (`לָךְ`).

### 4.5 `PSA 132:8–10` ↔ `2CH 6:41–42` Cross-Check
- **`132:8` vs. `2CH 6:41a`:** MT `PSA 132:8` omits `וְעַתָּה`, uses bare `יְהוָה` (vs. `יְהוָה אֱלֹהִים`), and reads `לִמְנוּחָתֶךָ` (`H4496`, vs. `לְנוּחֶךָ` `H5118`).
- **`132:9` vs. `2CH 6:41b`:** MT `PSA 132:9` reads `צֶדֶק` (`H6664`, vs. `תְשׁוּעָה` `H8668`, cognate to `PSA 132:16` `יֶשַׁע` `H3468` — **fixed in `132:16`!**) and `יְרַנֵּנוּ` (`H7442`, vs. `יִשְׂמְחוּ בַטּוֹב`).
- **`132:10` vs. `2CH 6:42`:** MT `PSA 132:10` reverses clause order, uses `בַּעֲבוּר דָּוִד עַבְדֶּךָ` (vs. `זָכְרָה לְחַסְדֵי דָּוִיד עַבְדֶּךָ`), and reads unambiguous sg. `מְשִׁיחֶךָ` (vs. plural-looking `מְשִׁיחֶיךָ` — **added in `132:10`!**).

### 4.6 NT `SR.tsv` Greek Quote Verification
All `6` NT quotes verified **verbatim** against `sources/SR/SR.tsv`:
- `130:8` → `Matt 1:21` (`αὐτὸς γὰρ σώσει τὸν λαὸν αὐτοῦ ἀπὸ τῶν ἁμαρτιῶν αὐτῶν`) & `Titus 2:14` (`ἵνα λυτρώσηται ἡμᾶς ἀπὸ πάσης ἀνομίας`) — EXACT
- `132:5` → `Acts 7:46` (`ὃς εὗρεν χάριν ἐνώπιον τοῦ Θεοῦ, καὶ ᾐτήσατο εὑρεῖν σκήνωμα τῷ οἴκῳ Ἰακώβ`) — EXACT
- `132:11` → `Acts 2:30` (`Προφήτης οὖν ὑπάρχων, καὶ εἰδὼς ὅτι ‘ὅρκῳ ὤμοσεν αὐτῷ ὁ Θεὸς’, ‘ἐκ καρποῦ τῆς ὀσφύος αὐτοῦ, καθίσαι ἐπὶ τὸν θρόνον αὐτοῦ’`) — EXACT
- `132:17` → `Luke 1:69` (`καὶ ἤγειρεν κέρας σωτηρίας ἡμῖν, ἐν οἴκῳ Δαυὶδ, παιδὸς αὐτοῦ`) — EXACT
- `134:2` → `1 Tim 2:8` (`ἐπαίροντας ὁσίους χεῖρας`) — EXACT

---

## 5. Final Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(120, 135))`
```python
{'book': 'PSA', 'chapters': 15, 'verses': 101,
 'issues': [
   'PSA 120: missing auditor_model', 'PSA 121: missing auditor_model',
   'PSA 122: missing auditor_model', 'PSA 123: missing auditor_model',
   'PSA 124: missing auditor_model', 'PSA 125: missing auditor_model',
   'PSA 126: missing auditor_model', 'PSA 127: missing auditor_model',
   'PSA 128: missing auditor_model', 'PSA 129: missing auditor_model',
   'PSA 130: missing auditor_model', 'PSA 131: missing auditor_model',
   'PSA 132: missing auditor_model', 'PSA 133: missing auditor_model',
   'PSA 134: missing auditor_model'
 ],
 'warnings': [], 'info': [],
 'h3068': 51, 'h3069': 0, 'h3050': 2,
 'oav_yhwh': 51, 'olv_yahweh': 51, 'odv_yahweh': 51,
 'poetry': 101, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)` (`ch = 120..134`)
```text
ch_120: ([], [])  ch_121: ([], [])  ch_122: ([], [])  ch_123: ([], [])  ch_124: ([], [])
ch_125: ([], [])  ch_126: ([], [])  ch_127: ([], [])  ch_128: ([], [])  ch_129: ([], [])
ch_130: ([], [])  ch_131: ([], [])  ch_132: ([], [])  ch_133: ([], [])  ch_134: ([], [])
Clean chapters: 15/15
```
