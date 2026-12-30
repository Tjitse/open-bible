# Pass 2A Fidelity Audit — Ecclesiastes (`ECC`), Chapters 5–8

- **Scope:** `ECC 5–8` (`4` chapters, `77` verses, `1,047` WLC/OSHB tokens: ch. 5 = `19 vv / 266 tok`, ch. 6 = `12 vv / 170 tok`, ch. 7 = `29 vv / 330 tok`, ch. 8 = `17 vv / 281 tok`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\ECC\brief_ECC.md`, `data\ot\glossary_wisdom.json`
- **Primary Sources Verified Against:**
  - `sources\morphhb\wlc\Eccl.xml` + all `39` OT WLC XML files (frequency/hapax verification)
  - `sources\HebrewLexicon\BrownDriverBriggs.xml` (Roman-numeral homonym verification)
  - `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (book code `Ecc`)
- **Auditor Stamp:** `auditor_model: ""` intentionally preserved on all 4 chapters (Pass 3 stamps `auditor_model`).

---

## 1. Hard-Lock & Hygiene Verification Summary

| Gate | Requirement | Verified Result |
|---|---|---|
| **ZERO-YHWH Hard Lock** | `H3068=0, H3069=0, H3050=0`; `0` `YHWH`/`Yahweh`/`Yah`/`LORD` | **PASS** (`0` in WLC & `0` in `OAV`/`OLV`/`ODV`/notes) |
| **`H430` (`אֱלֹהִים`)** | `21×` in `ECC 5–8` (`9+2+5+5`: `16` articular, `5` anarthrous at `5:3, 18b; 7:18; 8:2, 13`), rendered `God` | **PASS** (`21/21` in all 3 tiers; `8:13` confirmed 8th & final anarthrous `H430` in `ECC`!) |
| **`H1892` (`הֶבֶל`)** | `12×` in `11` vv of `ECC 5–8` (`2+5+2+3`: `5:6, 9; 6:2, 4, 9, 11, 12; 7:6, 15; 8:10, 14 [×2]`), locked `vapor` / `fleeting vapor` | **PASS** (`0/33` failures after restoring `vapor` in `6:12`, `7:15`, and `8:14` `ODV`!) |
| **Other Leitworte** | `קֹהֶלֶת` (`H6953`, `7:27`), `יִתְרוֹן` (`H3504`, `5:8, 15; 7:12`), `עָמָל` (`H5999`), `רְעוּת רוּחַ` (`H7469`, `6:9` 7th & final) | **PASS** across all 77 vv (`Qoheleth` spelling consistent across `ECC 1–8` & `glossary_wisdom.json`) |
| **Ketiv/Qere (`5/5`)** | `5:8` (`היא`/`הוּא`), `5:10` (`ראית`/`רְאוּת`), `5:17` (`חיו`/`חַיָּיו`), `6:10` (`שהתקיף`/`שֶׁתַּקִּיף`), `7:22` (`את`/`אַתָּה`) — Qere in primary text, both cited in note | **PASS** (`kq_ok: 5/5`, `kq_pairs: 5`) |
| **EV Versification Shift** | `MT 5:1–19 = EV 5:2–20` flagged on every verse of ch. 5 | **PASS** (`19/19`) |
| **Poetry / Prose Lock** | `12` poetic (`7:1–12`, exact `\n` parity across 3 tiers) + `65` prose (`0` `\n`) | **PASS** (`12/12` poetic, `65/65` prose; line counts `2,4,2,2,2,3,2,2,2,2,2,2`) |
| **Swete LXX CSV (`Ecc`)** | All Greek quotes verified verbatim vs. `01-Swete_word_with_punctuations.csv`; `0` bare OXIA; `0` stray `.` after `;`/`·`; `-1` shift verified across `6:11b–12 = Ecc.7:1`, `MT 7:1–29 = Ecc.7:2–30a`, `8:1a → Ecc.7:30b`, `8:3a → Ecc.8:2b`, `9:1a → Ecc.8:17b` | **PASS** (`0` spelling/wording mismatches; `15` script flags were strictly grave/acute sandhi, lexical lemma `περισπάω`, cross-ref `λογισμόν`, or English colon; `U+1FBD` koronis matches Swete) |
| **DSS Extant Bounds** | Cite Qumran ONLY inside `4Q109` (`4QQohᵃ`, `5:13–17; 6:1; 6:3–8; 6:12–7:6; 7:7–10; 7:19–20`) | **PASS** (100% scoped; explicit disclaimers for `5:1–12`, `5:18–19`, `6:2`, `6:9–11`, `7:11–18`, `7:21–12:14`, `8:1–17`) |
| **Word Ratios & Hygiene** | Ratios in `[0.85, 4.20]`; curly quotes (`7:27–29` valid multi-verse speech quote); `0` ASCII quotes; `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` meta-language; `0` ASCII `->` | **PASS** (100% clean) |

---

## 2. Itemized Surgical Edits Applied (`8` Edits across `ch_05.json`–`ch_08.json`)

Every edit below was verified directly against `BrownDriverBriggs.xml` and `sources/morphhb/wlc/Eccl.xml` (+ full 39-book WLC corpus).

| # | Ref | Field | Issue Found | Fix Applied | Source Evidence |
|---:|---|---|---|---|---|
| 1 | `ECC 5:5` | `exegetical_note` | Non-BDB homonym `חָבַל III (H2254)` and split `חָבַל II ‘writhe in labor’` | `from homograph חָבַל II (H2254b, ‘destroy/ruin,’ Swete διαφθείρῃ—distinct from חָבַל I ‘bind, take in pledge; Piel: writhe in labor’).` | `BrownDriverBriggs.xml` `h.af.aa` (`חָבַל I` = *bind, pledge; Pi. writhe/travail*), `h.ag.aa` (`חָבַל II` = *act corruptly; Pi. ruin/destroy*); `Eccl.xml` `c/2254 b` |
| 2 | `ECC 5:19` | `exegetical_note` | Swapped BDB homonym numeral `עָנָה III` (2×) for `עָנָה II` | `(1) עָנָה II (H6031a, ‘keep occupied/preoccupied’) ... (using the exact verb περισπάω that renders עָנָה II in 1:13 and 3:10!),` | `BrownDriverBriggs.xml` `p.du.aa` (`עָנָה II` = *be occupied*), `p.dv.aa` (`עָנָה III` = *be afflicted*); `Eccl.xml` `6031 a` |
| 3 | `ECC 6:12` | `dynamic` | `ODV` dropped concrete `vapor` *Leitwort* (`יְמֵי־חַיֵּי הֶבְלוֹ`) | `during the few fleeting days of a life like vapor, spent like a passing shadow?` (ratio `1.95`) | `Eccl 6:12` MT `הֶבְלוֹ`; `glossary_wisdom.json` `H1892` lock |
| 4 | `ECC 7:7` | `exegetical_note` | Non-BDB homonym `הָלַל III (H1984c)` (BDB has no `הָלַל III`) | `Polel yiqtol יְהוֹלֵל derives from הָלַל II (H1984b; BDB groups Poel ‘make foolish,’ Qal ‘be boastful,’ and Poal ‘be mad’ alongside Piel ‘praise’ under הָלַל II, cognate with הוֹלֵלוֹת ‘madness’ in 1:17; 7:25; Swete περιφέρει ‘bewilders’—distinct from הָלַל I ‘shine’).` | `BrownDriverBriggs.xml` `e.bo.aa` (`I` = *shine*), `e.bp.aa` (`II` = *boastful/mad/praise*); `Eccl.xml` `1984 b` |
| 5 | `ECC 7:15` | `dynamic` | `ODV` dropped concrete `vapor` *Leitwort* (`בִּימֵי הֶבְלִי`) | `In the fleeting vapor of my days I have seen it all:` (ratio `2.62`) | `Eccl 7:15` MT `הֶבְלִי`; `glossary_wisdom.json` `H1892` lock |
| 6 | `ECC 7:24` | `exegetical_note` | Undercounted `מָצָא` (`H4672`) recurrence in `7:24–29` (`7-fold` → `8-fold`) | `initiating an 8-fold recurrence of verb מָצָא ‘find’ across vv. 24–29: 1× v. 24, 1× v. 26, 2× v. 27, 3× v. 28, 1× v. 29!).` | `Eccl.xml` (`7:24 יִמְצָאֶנּוּ; 7:26 וּמוֹצֶא; 7:27 מָצָאתִי, לִמְצֹא; 7:28 מָצָאתִי ×3; 7:29 מָצָאתִי`) |
| 7 | `ECC 8:14` | `dynamic` | `ODV` dropped concrete `vapor` *Leitwort* on 1st of 2 `הֶבֶל` occurrences (`a maddening absurdity`) | `Still, there is a baffling, vapor-like puzzle that takes place on earth:` (ratio `1.71`) | `Eccl 8:14` MT `יֶשׁ־הֶבֶל`; `glossary_wisdom.json` `H1892` lock |
| 8 | `ECC 8:15` | `exegetical_note` | Swapped BDB homonym numerals for `שָׁבַח` (`I` ↔ `II`) | `(1) Piel qatal וְשִׁבַּחְתִּי comes from שָׁבַח II (H7623b, ‘praise, commend,’ matching 4:2 and Swete LXX καὶ ἐπῄνεσα ἐγώ—distinct from שָׁבַח I ‘soothe/still’);` | `BrownDriverBriggs.xml` `v.ap.aa` (`I` = *soothe, still*), `v.aq.aa` (`II` = *laud, praise*); `Eccl.xml` `c/7623 b` |

---

## 3. Verified BDB Homonyms (Confirmed Exact — No Change Needed)

- `ECC 6:5`: `נַחַת I` (`n.by.ae`, *quietness, rest*) vs. `נַחַת II` (`n.cy.ab`, *descent*) — exact
- `ECC 7:6`: `סִיר I` (`o.az.as`, `H5518a`, *pot*) vs. `סִיר II` (`o.az.at`, `H5518b`, *thorn, hook*) — exact
- `ECC 7:26`: `חֵרֶם I` (`h.fv.ab`, *devoted thing, ban*) vs. `חֵרֶם II` (`h.fw.ab`, `H2764b`, *net*) — exact
- `ECC 8:15`: `לָוָה I` (`l.as.aa`, `H3867a`, *join, attend*) vs. `לָוָה II` (`l.at.aa`, *borrow, Hiph. lend*) — exact

---

## 4. Verified Numeric Frequency & Exclusivity Claims (All Confirmed Exact)

Checked programmatically against all `39` WLC XML files:
- `H430` (`אֱלֹהִים`): `40×` in `ECC` (`32` articular, `8` anarthrous: `1:13; 3:10, 13; 5:3, 18b; 7:18; 8:2, 13`) — `8:13` confirmed 8th & final anarthrous!
- `H1892` (`הֶבֶל`): `12×` in `ECC 5–8` (`2+5+2+3`)
- `H4592` (`מְעַט` pl. `מְעַטִּים`): `2×` OT (`Eccl 5:1; Ps 109:8`)
- `H3788` (`כִּשְׁרוֹן`): `3×` OT, exclusive to `ECC` (`2:21; 4:4; 5:10` — final!)
- `H7207` (`רְאוּת` Qere) / `H7212` (`ראית` Ketiv): `1×` each at `Eccl 5:10`
- `H5980` (`כָּל־עֻמַּת`): `1×` OT (`Eccl 5:15`)
- `H5309` (`נֵפֶל`): `3×` OT (`Eccl 6:3; Job 3:16; Ps 58:9`)
- `H432` (`אִלּוּ`): `2×` OT (`Eccl 6:6; Esth 7:4`)
- `H7469` (`רְעוּת`): `7×` OT, exclusive to `ECC` (`1:14; 2:11, 17, 26; 4:4, 6; 6:9` — final!)
- `H8623` (`תַּקִּיף`): `1×` OT Hebrew adj. (`Eccl 6:10` Qere; Aram. `H8624` = `5×`)
- `H5490` (`סוֹף`): `5×` OT (`2 Chr 20:16; Eccl 3:11; 7:2; 12:13; Joel 2:20`)
- `H2808` (`חֶשְׁבּוֹן`): `3×` OT, exclusive to `ECC` (`7:25, 27; 9:10`)
- `H2810` (`חִשָּׁבוֹן`): `2×` OT (`2 Chr 26:15; Eccl 7:29`)
- `H4685` (`מָצוֹד`): `7:26` = `4685 b` (*nets/snares*), distinct from `9:14` `4685 a` (*siege-works*)
- `H6953` (`קֹהֶלֶת`): `7×` OT (`1:1, 2, 12; 7:27; 12:8, 9, 10`) — `7:27` confirmed sole occurrence in chs. `2–11`!
- `H6592` (`פֵּשֶׁר`): `1×` OT Hebrew (`Eccl 8:1`; Aram. `H6591` = `32×`)
- `H7983` (`שִׁלְטוֹן`): `2×` OT (`Eccl 8:4, 8`)
- `H7989` (`שַׁלִּיט`): `4×` OT (`Gen 42:6; Eccl 7:19; 8:8; 10:5`)
- `H4917` (`מִשְׁלַחַת`): `2×` OT (`Eccl 8:8; Ps 78:49`)
- `וּבְכֵן` (`b/3651`): `2×` OT (`Eccl 8:10; Esth 4:16`)
- `H6599` (`פִתְגָם`): `2×` OT Hebrew (`Eccl 8:11; Esth 1:20`); `H6600` Aramaic: `6×` (`Dan 3:16; 4:14; Ezra 4:17; 5:7, 11; 6:11`)
- `H7945` (`בְּשֶׁל`): `Eccl 8:17; Jonah 1:12` (plus `2 Kgs 6:11` `מִשֶּׁלָּנוּ` and `Jonah 1:7` `בְּשֶׁלְּמִי` tagged under `4310`)
- `ECC 8:17` verse length: `31` JSON tokens (tied with `4:8` at `31` JSON tokens; `32` raw `<w>` elements in `4:8` incl. K/Q)

---

## 5. Word-by-Word MT + OSHB Morph Audit Notes

All `77` verses (`1,047` tokens) were read side-by-side (`MT`, `tokens/strong/morph`, `OAV`, `OLV`, `ODV`). Aside from the `3` `ODV` `H1892` (`vapor`) restorations (`6:12`, `7:15`, `8:14`), **zero** tense/aspect, stem/voice, pronominal suffix (OSHB `Sp1cp` traps on `מִמֶּנּוּ` in `5:18`, `6:2`, and `6:3` were all correctly rendered `3ms`!), sg/pl, negation polarity, preposition, connector, omission, or addition defects were found across all three tiers. All `5` K/Q pairs (`5:8, 5:10, 5:17, 6:10, 7:22`), the `EV 5:2–20` shift, the Swete `Ecc.7:1` / `7:2–30` / `8:1–3` / `8:17` alignment shifts, and the `7:1–12` poetic lineation are faithfully rendered and transparently annotated.

---

## 6. Post-Edit Automated Verifier Output

- `export_bible.audit_ot_chapter("ECC", ch, src, tr)` for `ch = 5..8`:
  - `ch 05: ([], [])` (`auditor_model=''`)
  - `ch 06: ([], [])` (`auditor_model=''`)
  - `ch 07: ([], [])` (`auditor_model=''`)
  - `ch 08: ([], [])` (`auditor_model=''`)
- `verify_wisdom.verify_range("ECC", range(5, 9))`:
  - `{'book': 'ECC', 'chapters': 4, 'verses': 77, 'issues': ['ECC 5: missing auditor_model', 'ECC 6: missing auditor_model', 'ECC 7: missing auditor_model', 'ECC 8: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 12, 'sheol_ok': 0, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5, 'auditor_ok': 0}`
  - **`0` warnings**, **`0` non-auditor issues** (only the 4 expected `missing auditor_model` notices).
- `H1892` (`vapor`) check across all 3 tiers (`33` slots): **`0 / 33` failures**.
