# Wave L2 Pass 3 — Two-Stage Blind Back-Translation Audit: Leviticus 16–21

- **Corpus & Scope:** `LEV 16–21` (6 chapters, **168 verses**, **2,343 WLC/OSHB tokens**)
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit
  - **Stage 1 (BLIND):** Read strictly `verse`, `is_poetry`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 168 verses (`ch_16.json`–`ch_21.json`), with zero access to WLC/OSHB Hebrew, Swete LXX, `analytical` (`OAV`), `exegetical_note`, or prior audit reports.
  - **Stage 2 (UNBLIND):** Cross-checked every Stage 1 observation and ran a full-corpus cross-tier parity scan against `data/ot/LEV/ch_16..21.json`, `OAV`, `exegetical_note`, `brief_16_27.md`, `glossary_pentateuch.json`, `CHARTER.md` v2.0, `OT_LEV_16_21_fidelity_audit.md` (Pass 2A), and `OT_LEV_16_21_literary_audit.md` (Pass 2B).
- **Files Modified:** `translations/ot/LEV/ch_16.json`, `ch_18.json`, `ch_19.json`, `ch_21.json` (**7 minimal surgical edits total**: `4` `OLV`, `3` `ODV`; `0` `OAV`; `0` `exegetical_note`; `ch_17.json` and `ch_20.json` required zero edits)
- **Zero Collateral Changes:** No edits to any other chapters, `GEN`, `EXO`, `NUM`, `DEU`, glossary files, or NT files
- **`auditor_model` Sign-Off:** Set across all 6 chapter JSONs (`ch_16.json`–`ch_21.json`) to:
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 6 chapters (`LEV 16–21`)

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses | `OAV` | `OLV` | `ODV` | `exegetical_note` | Total Edits | `auditor_model` | Gate (`err / warn`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`LEV 16`** | 34 | 0 | 2 | 1 | 0 | **3** | Set | **`0 / 0`** |
| **`LEV 17`** | 16 | 0 | 0 | 0 | 0 | **0** | Set | **`0 / 0`** |
| **`LEV 18`** | 30 | 0 | 1 | 0 | 0 | **1** | Set | **`0 / 0`** |
| **`LEV 19`** | 37 | 0 | 1 | 1 | 0 | **2** | Set | **`0 / 0`** |
| **`LEV 20`** | 27 | 0 | 0 | 0 | 0 | **0** | Set | **`0 / 0`** |
| **`LEV 21`** | 24 | 0 | 0 | 1 | 0 | **1** | Set | **`0 / 0`** |
| **TOTAL** | **168** | **0** | **4** | **3** | **0** | **7** | **6 / 6 Set** | **`0 / 0`** |

---

## 2. Itemized Surgical Edits Applied

| # | Ch. | Ref | Tier | Stage 1 Trigger / Category | Before | After | Stage 2 Source-Verified Rationale |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `ch_16` | `16:2` | `OLV` | English-only semantic inversion + accidental ESV echo | `that he must not come at any time into the Holy Place behind the curtain,` | `that he must not come at any time he pleases into the Holy Place behind the curtain,` | Pass 2B’s edit (`at just any time` → `at any time`) inadvertently made the clause read as an absolute ban (*“never enter”*), contradicting `16:34` (*“once a year”*), and reintroduced the verbatim ESV cadence *“come at any time into the Holy Place.”* Adding `he pleases` accurately renders MT `בְכָל־עֵת` (Swete LXX `πᾶσαν ὥραν`) and restores clarity and clean-room originality. |
| 2 | `ch_16` | `16:26` | `OLV` | Lexical / cross-verse echo (`הַמְשַׁלֵּחַ`) | `The one who leads the goat away to Azazel shall wash his clothes and bathe his body in water,` | `The one who sends the goat away to Azazel shall wash his clothes and bathe his body in water,` | Aligns `OLV` with Piel participle `הַמְשַׁלֵּחַ` (`שִׁלַּח` `H7971`), `OAV` (`sends-away`), and the identical `send away` motif in `16:10, 21`. |
| 3 | `ch_16` | `16:26` | `ODV` | Preposition & verb drift (`לַעֲזָאזֵל` / `הַמְשַׁלֵּחַ`) | `The man who released the goat for Azazel must wash his clothes and bathe his body in water;` | `The man who sent the goat away to Azazel must wash his clothes and bathe his body in water;` | Fixes directional drift (`for Azazel` → **`to Azazel`**) to match MT `לַעֲזָאזֵל`, `16:10` `ODV` (`sent away to Azazel`), and `16:26` `OAV`/`OLV`, and restores the exact verbal link to `16:10`. |
| 4 | `ch_18` | `18:26` | `OLV` | Cognate tautology / cross-chapter consistency | `neither the native-born nor the resident alien who sojourns among you—` | `neither the native-born nor the resident alien who lives among you—` | Eliminates the lone remaining `resident alien ... sojourns` cognate tautology in `LEV 16–21` (Pass 2B already updated `19:33`, `19:34`, and `20:2` `OLV` to `lives`/`live`). Preserves `native-born`, `resident alien`, and MT `הַגֵּר הַגָּר`. |
| 5 | `ch_19` | `19:7` | `ODV` | Meaning narrowing & stem repetition (`פִּגּוּל`) | `If any of it is eaten at all on the third day, it is spoiled and unacceptable; the offering will not be accepted.` | `If any of it is eaten at all on the third day, it is tainted and unfit; the offering will not be accepted.` | `“spoiled”` reduced technical cultic noun `פִּגּוּל` (`H6292`, Swete LXX `ἄθυτον` *unfit for sacrifice*) to food-safety spoilage, and `unacceptable; ... will not be accepted` repeated the same stem adjacently. `tainted and unfit` aligns with `OAV`/`OLV` (`tainted`), Swete LXX (`ἄθυτον`), and the `exegetical_note` (`tainted / foul / rejected meat`). |
| 6 | `ch_19` | `19:16` | `OLV` | Register / awkward mixed idiom (`דַּם`) | `and you shall not stand against the lifeblood of your neighbor. I am Yahweh.` | `and you shall not stand against the blood of your neighbor. I am Yahweh.` | Removes the sole outlier rendering `lifeblood` for `דָּם` (`H1818`) in `LEV 16–21`, aligning `OLV` with `OAV` (`[the] blood of your neighbor`) and the literal gloss in `exegetical_note` (`over/against the blood of your neighbor`). |
| 7 | `ch_21` | `21:7` | `ODV` | **Omission / collapsed legal categories (`זֹנָה וַחֲלָלָה`)** | `Priests must not marry a woman defiled by prostitution or a woman divorced from her husband, because a priest is holy to his God.` | `Priests must not marry a prostitute, a woman who has been defiled, or a woman divorced from her husband, because a priest is holy to his God.` | **Highest-impact Stage 1 blind catch:** `ODV` had collapsed two distinct Hebrew legal categories—`אִשָּׁה זֹנָה` (*a prostitute*, `H2181`) and `חֲלָלָה` (*a defiled/profaned woman*, `H2491`; Swete LXX `πόρνην καὶ βεβηλωμένην`)—into a single phrase (*“a woman defiled by prostitution”*), contradicting `OAV`, `OLV`, the `21:7` `exegetical_note` (*“barring three categories”*), and `21:14` `ODV` (*“a woman who has been defiled, or a prostitute”*). Restores all three categories cleanly. |

---

## 3. Key Stage 1 Blind Probes Investigated & Verified Faithful (No Edit Required)

| Ref | Stage 1 Blind Question | Stage 2 Verification | Disposition |
| :--- | :--- | :--- | :---: |
| `16:14–15` | `eastward` / `over` (`OLV`) vs. `east side` / `on` (`ODV`) | Faithfully reflects MT `קֵדְמָה` (`H6924`) and `עַל־הַכַּפֹּרֶת` | Keep |
| `16:22` | `ODV` double adjective `solitary, barren land` | Idiomatic rendering of OT hapax `אֶרֶץ גְּזֵרָה` (`H1509`; LXX `γῆν ἄβατον`) | Keep |
| `16:33` | `holy sanctuary` (`OLV`) vs. `Most Holy Place` (`ODV`) | Authorized in `exegetical_note` for `מִקְדַּשׁ הַקֹּדֶשׁ` | Keep |
| `16:34` | Implicit `he` in `And he did just as Yahweh commanded Moses` | Intentionally preserves MT’s ambiguous 3ms `וַיַּעַשׂ` (Aaron or Moses), documented in note | Keep |
| `17:4`, `17:10` | `that person ... his` pronoun shift | Grammatically natural rendering of `הָאִישׁ הַהוּא` (`17:4`) and feminine `נֶפֶשׁ` (`17:10`) | Keep |
| `17:11` | `by the life` (`OLV`) vs. `because of the life in it` (`ODV`) | Accurate `beth instrumenti` rendering; `beth pretii` & LXX `ἀντὶ τῆς ψυχῆς` fully noted | Keep |
| `17:14` | `ODV` `is bound up in its blood` | Directly grounded in MT `דָּמוֹ בְנַפְשׁוֹ הוּא` (`beth` of accompaniment, noted) | Keep |
| `18:7` | `father and ... mother` in `OLV` | Preserves epexegetical *waw* (`עֶרְוַת אָבִיךָ וְעֶרְוַת אִמְּךָ`) as documented in note | Keep |
| `18:17` | Singular `her nakedness` (`OLV`) vs. plural `them` (`ODV`) | Matches MT singular distributive suffix `עֶרְוָתָהּ` (LXX pluralizes `αὐτῶν`), noted | Keep |
| `18:20` | `lie with` (`OLV`) vs. Hebrew `give your lying for seed` | Properly preserved literally in `OAV` and euphemized cleanly in `OLV`/`ODV` | Keep |
| `18:21` | `pass over to Molech` (`OLV`) vs. `be sacrificed to Molech` (`ODV`) | Accurate reflection of elliptical Hiphil `לְהַעֲבִיר`, explained in note | Keep |
| `19:17` | `ODV` `when he wrongs you` | Clear dynamic unpacking of restorative confrontation (`הוֹכֵחַ תּוֹכִיחַ`, cf. `exegetical_note`) | Keep |
| `19:20` | `judicial penalty` (`OLV`) vs. `judicial inquiry and penalty` (`ODV`) | Both senses of OT hapax `בִּקֹּרֶת` (`H1244`) documented in note | Keep |
| `19:26` | `ODV` `any meat with the blood still in it` | Dynamic clarity faithful to `1 Sam 14:32–34` idiom (`עַל־הַדָּם`), LXX `ἐπὶ τῶν ὀρέων` noted | Keep |
| `19:35` | `in judgment` (`OLV`) alongside measures | Mirrors MT’s verbatim echo of `19:15` (`עָוֶל בַּמִּשְׁפָּט`), noted | Keep |
| `20:10` | `OLV` double relative `commits adultery` | Mirrors MT’s deliberate emphatic double relative clause | Keep |
| `20:19` | `you` → `they` shift inside `OLV` | Reflects MT’s own shift from 2ms `לֹא תְגַלֵּה` to 3ms/3mp `הֶעֱרָה / עֲוֺנָם יִשָּׂאוּ` | Keep |
| `20:20` | `his aunt` (`OLV`) vs. `his uncle’s wife` (`ODV`) | Accurately glosses `דֹּדָתוֹ` (`H1733`), paired with `דֹּדוֹ` | Keep |
| `20:21` | `impurity` (`OLV`) / `impure act` (`ODV`) | Extended moral sense of locked `נִדָּה` (`H5079`), documented in note | Keep |
| `20:25` | Relative clause `which I have set apart...` | Faithful to MT `אֲשֶׁר־הִבְדַּלְתִּי לָכֶם לְטַמֵּא` | Keep |
| `21:1` | `No one` (`OLV`) vs. `A priest` (`ODV`) | Follows MT anarthrous 3ms `לְנֶפֶשׁ לֹא־יִטַּמָּא` inside speech to priests | Keep |
| `21:4` | **`as a husband` (`OLV`) vs. `As a leader` (`ODV`)** | **Deliberate, fully annotated lexical crux (`בַּעַל`, `H1167`):** `OAV` notes `[being] a husband [or: leader]`, `exegetical_note` documents both classical readings plus LXX `ἐξάπινα` | Keep |
| `21:12` | `consecration of the anointing oil` (`OLV`) | Faithful to `נֵזֶר שֶׁמֶן מִשְׁחַת` (`H5145`), explained in note | Keep |
| `21:20` | Eye & skin terms (`təballul`, `gārāb`, `yallepet`) | Accurate across all three tiers and thoroughly detailed in note | Keep |
| `21:23` | Plural `my sanctuaries` / `my sacred precincts` | Exact match to MT plural `מִקְדָּשַׁי` (vs. LXX singular) | Keep |

---

## 4. Final Hard-Lock & Gate Verification Matrix (`LEV 16–21`)

| Hard Lock / Gate | Verification Result | Status |
| :--- | :--- | :---: |
| **`export_bible.audit_ot_chapter`** (post-sign-off) | `LEV 16: 0/0`, `17: 0/0`, `18: 0/0`, `19: 0/0`, `20: 0/0`, `21: 0/0` (**Total: `0 / 0`**) | **PASS** |
| **`H3068` Divine Name Parity** (`OAV`=`YHWH`, `OLV`/`ODV`=`Yahweh`) | `63 / 63 / 63` exact; `0` all-caps `LORD` / `Jehovah` | **PASS** |
| **Hard Vocabulary Locks** | `Azazel` `4/4/4` (`ch. 16`); `atonement cover` `7/7/6` (`ch. 16`, anaphoric `it` on 2nd ref in `16:15` `ODV`); `17:7` `goat-demons`; `19:4#5` `cast metal gods`; `20:17` `disgrace`/`shameful act`; `21:18` `disfigured face`; `20:23` `the nation` | **PASS** |
| **Iconic Love Commands** (`19:18`, `19:34`) | `love your neighbor as yourself` / `love him as yourself` intact verbatim | **PASS** |
| **All 5 Pass 2A Fixes Preserved** | `16:4` (`6× in ch. 16`), `16:21` (`TEN OSHB OVERRIDES`), `17:4` (`28 words in Swete LXX`), `20:23` (`the nation`), `21:17` (`First of 5×`) — all intact | **PASS** |
| **Masoretic K/Q Apparatus & Poetry Lock** | `16:21` & `21:5` K/Q notes intact; `is_poetry: false` on all `168 / 168` vv (`0` newlines) | **PASS** |
| **Formatting, Quotes & Register** | `0` single `[...]` in `OLV`/`ODV`, `0` ASCII quotes, `100%` balanced curly double & single quotes per chapter/tier, `0` stray markdown `*`/`_`, `0` `shall` or contractions in `ODV`, `0` doubled words, `0` double spaces, `0` archaisms / `saying:` in `OLV`/`ODV` | **PASS** |
| **`auditor_model` Field** | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` set on all 6 chapters (`ch_16.json`–`ch_21.json`) | **PASS** |
