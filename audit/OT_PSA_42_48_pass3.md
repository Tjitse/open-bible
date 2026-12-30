# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Psalms 42–48 (`B8`)

- **Scope:** `translations/ot/PSA/ch_42.json` through `ch_48.json` (`7` chapters, `99` MT verses: `6` prose [`42:1, 44:1, 45:1, 46:1, 47:1, 48:1`] / `93` poetic incl. Cat C untitled `43`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `data/ot/glossary_wisdom.json`
- **Prior Audits Preserved:**
  - `exports/audit/OT_PSA_42_48_pass2a.md` — **`6/6` Pass 2A edits preserved verbatim** (`45:10` note, `45:13` `ODV`, `46:1` note, `46:9` note, `48:3` `ODV`, `48:15` `ODV`)
  - `exports/audit/OT_PSA_42_48_pass2b.md` — de-echoing, register separation, Elohistic `H430`/`H410` precision, and refrain harmonization preserved intact
- **Exact `auditor_model` Stamp Applied (All `7` Chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Pass 3 Surgical Edits:** **`6` replacements** across `4` chapters (`ch_42`: `2`; `ch_44`: `2`; `ch_46`: `1`; `ch_47`: `1`). All `99` `exegetical_note` fields and all `6` prose superscriptions remain 100% untouched.

---

## 1. Two-Stage Blind Back-Translation Protocol

- **Stage 1 (Strictly Blind — English Only):** Extracted and read *only* `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) English text for all `99` verses (`ch_42`–`ch_48`) prior to opening `data/ot/PSA/`, `sources/morphhb/wlc/Ps.xml`, Swete CSVs, `exegetical_note`, or Pass 2A/2B audit reports. Logged `47` blind flags (`S1-1`–`S1-47`) scrutinizing negations, subjects/pronouns/possessives, number/gender, tense/mood shifts, poetic cadence, ambiguous antecedents, and tier drift (with extra scrutiny on freshly de-echoed `Ps 42, 43, 45, 46, 47`).
- **Stage 2 (Primary-Source Verification & Surgical Edits):** Opened `OT_PSA_42_48_pass2a.md`, `OT_PSA_42_48_pass2b.md`, `data/ot/PSA/ch_42..48.json`, `sources/morphhb/wlc/Ps.xml`, and true Swete LXX `Psa 41–47` (`MT 42–48`) parsed directly from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (bypassing JSON `lxx_text`). Verified every Stage 1 flag against Hebrew/Swete; applied `6` minimal, high-value surgical fixes and rejected churn.

---

## 2. Exact Pass 3 Surgical Edits Applied (`6` Replacements)

| File | Verse | Tier | Before | After | Source Rationale |
|---|---|---|---|---|---|
| `ch_42.json` | `42:4` | `OLV` | `while all day long they ask me, “Where is your God?”` | `while all day long they say to me, “Where is your God?”` | MT `בֶּאֱמֹר אֵלַי` / Swete `41:4` `ἐν τῷ λέγεσθαί μοι` (‘say to me’); removes overly neutral/polite `ask` while preserving `42:11` `taunt` for `חֵרְפוּנִי`. |
| `ch_42.json` | `42:9` | `OLV` | `Each day Yahweh sends forth his steadfast love;` | `By day Yahweh sends forth his steadfast love;` | Restores exact diurnal merism contrast `יוֹמָם ... וּבַלַּיְלָה` (‘by day ... through the night’), matching `42:4` `OLV` and `42:9` `OAV`/`ODV`. |
| `ch_44.json` | `44:22` | `OLV` | `would not God discover this?` | `would not God search this out?` | Sharpens weak `discover` (which can imply chance finding) to match MT `יַחֲקָר` / Swete `43:22` `ἐκζητήσει` (‘search out / investigate thoroughly’). |
| `ch_44.json` | `44:24` | `ODV` | `Wake up, Lord! Why do you seem to be asleep?` | `Wake up, Lord! Why are you sleeping?` | Removes apologetic hedging `seem to be` that blunts the daring Hebrew lament question `לָמָּה תִישַׁן` / Swete `43:24` `ἵνα τί ὑπνοῖς`. |
| `ch_46.json` | `46:4` | `ODV` | `and the mountains shudder as the tides swell high.` | `and the mountains shudder as its waters swell high.` | Replaces lunar-tide term `tides` with faithful chaotic-sea referent `its waters`, preserving singular 3ms suffix `בְּגַאֲוָתוֹ` (‘at its swelling’). |
| `ch_47.json` | `47:9` | `OLV` | `God has claimed kingship over the nations;` | `God has assumed kingship over the nations;` | Replaces faint contested-claim nuance of `claimed` with unambiguous royal ingressive `assumed` for `מָלַךְ אֱלֹהִים`. |

*Zero tier collisions or commercial echoes introduced by any of the 6 edits.*

---

## 3. Complete Stage 1 Blind Flag Adjudication (`47` Flags)

| ID | Ref | Blind Stage 1 Observation | Stage 2 Source Check & Verdict |
|---|---|---|---|
| `S1-1` | `42:2` | `over channels` (`OAV`) vs `craves brooks` (`OLV`) / `desperately seeks` (`ODV`) | `עַל־אֲפִיקֵי־מָיִם` (`תַּעֲרֹג`); poetic `craves`/`seeks` faithful. **Accept.** |
| `S1-2` | `42:3` | `ODV` `come back and stand` vs `come and appear` | Exiled pilgrim remembering `42:5` processions; valid dynamic nuance. **Accept.** |
| `S1-3` | `42:4` | `OLV` `ask me` softens taunt vs `say`/`taunt` | MT `בֶּאֱמֹר אֵלַי` / Swete `λέγεσθαί μοι`. **FIXED → `say to me`.** |
| `S1-4` | `42:5` | `OLV` `moved` vs habitual `used to`; `ODV` drops `with them` | `אֶדַּדֵּם` (`H1718`) in habitual context; `walking slowly with them` preserves sense. **Accept.** |
| `S1-5` | `42:6` | Differs from `42:12/43:5` (`his face`, omits 2nd `why`) | Matches MT verbatim (`וַתֶּהֱמִי ... יְשׁוּעוֹת פָּנָיו` 3ms vs `וּמַה־תֶּהֱמִי ... פָּנַי וֵאלֹהָי` 1cs). **Accept.** |
| `S1-6` | `42:6` | `OLV` `Wait expectantly on God`; `sunken low` phrasing | Accurate for `הוֹחִילִי לֵאלֹהִים` and links `שָׁחַח` to `42:7` `sunk low`. **Accept.** |
| `S1-7` | `42:7` | Plural `Hermons` / `ridges` / `peaks` | Matches MT plural `חֶרְמוֹנִים`. **Accept.** |
| `S1-8` | `42:8` | `OLV` swaps `breakers and waves` → `surging waves and breakers`; `answers` | Rhythmic cadence for `מִשְׁבָּרֶיךָ וְגַלֶּיךָ`; `answers` crisp poetic idiom for `קוֹרֵא אֶל`. **Accept.** |
| `S1-9` | `42:9` | `OLV` `Each day` flattens diurnal contrast vs `By day` | MT `יוֹמָם ... וּבַלַּיְלָה`. **FIXED → `By day`.** |
| `S1-10` | `42:12/43:5` | `OLV` `deliverance of my face` literal/opaque; `ODV` omits `face` | Exact literal/dynamic tier gradient for `יְשׁוּעֹת פָּנַי וֵאלֹהָי`. **Accept.** |
| `S1-11` | `43:1` | `ODV` plural `people` vs singular `man` (`OAV`/`OLV`) | Collective dynamic rendering of `אִישׁ־מִרְמָה וְעַוְלָה`. **Accept.** |
| `S1-12` | `43:3` | `ODV` singular `place where you dwell` vs plural `dwellings` | Unpacks plural of amplification `מִשְׁכְּנוֹתֶיךָ` (`OAV`/`OLV` keep plural). **Accept.** |
| `S1-13` | `44:2` | `ODV` plural `great deeds` vs singular `deed` (`OAV`/`OLV`) | Collective singular `פֹּעַל`; `OAV`/`OLV` keep singular. **Accept.** |
| `S1-14` | `44:3` | Ambiguous `them` in `OAV` resolved in `OLV`/`ODV` | Accurately resolves `ancestors` vs `nations/peoples` (`וַתְּשַׁלְּחֵם` noted). **Accept.** |
| `S1-15` | `44:4` | `OLV` `your glowing face` vs `light of your face` | Fresh clean-room rendering of `אוֹר פָּנֶיךָ`. **Accept.** |
| `S1-16` | `44:5` | `ODV` `You alone` adds exclusivity vs `You—he` / `You yourself` | Monotheistic dynamic emphasis of emphatic `אַתָּה־הוּא`; `OAV`/`OLV` stay literal. **Accept.** |
| `S1-17` | `44:7` | `OLV` `nor can` vs `will not` | Captures gnomic imperfect `לֹא תוֹשִׁיעֵנִי`. **Accept.** |
| `S1-18` | `44:9` | `OAV` `boasted [praised]` | Exact BDB `הָלַל II` (`הִלַּלְנוּ`). **Accept.** |
| `S1-19` | `44:10` | `OLV`/`ODV` add `now` (`Yet now`) | Reflects adversative pivot `אַף` (`νυνὶ δέ` in Swete `43:10`). **Accept.** |
| `S1-20` | `44:14–15` | `OLV` perfect `have turned` / `have set up` vs `OAV` `make` | Valid resultative rendering of ongoing `תְּשִׂימֵנוּ` (Swete aorist `ἔθου`). **Accept.** |
| `S1-21` | `44:17` | `ODV` plural `mock and blaspheme` vs sg `taunter and reviler` | Valid collective rendering of `מְחָרֵף וּמְגַדֵּף` (`H1442` = reviler/blasphemer). **Accept.** |
| `S1-22` | `44:20` | `jackals` in all 3; `ODV` `desolate` + `shadow of death` | `תַּנִּים` (`H8577a` = jackals); `צַלְמָוֶת` dual sense cleanly represented. **Accept.** |
| `S1-23` | `44:22` | `OLV` `discover` weakens `search out` | MT `יַחֲקָר` / Swete `ἐκζητήσει`. **FIXED → `search this out`.** |
| `S1-24` | `44:24` | `ODV` `seem to be asleep` hedges bold lament + swaps verb order | MT `לָמָּה תִישַׁן` / Swete `ἵνα τί ὑπνοῖς`. **FIXED → `Why are you sleeping?`.** |
| `S1-25` | `45:2` | `OAV` `to a king` vs `OLV`/`ODV` `for the king` | MT `לְמֶלֶךְ` anarthrous poetic; Swete `τῷ βασιλεῖ`. **Accept.** |
| `S1-26` | `45:3` | `OLV` stative `God’s blessing rests` vs active `has blessed` | Poetic cadence for `בֵּרַכְךָ אֱלֹהִים לְעוֹלָם` (`OAV`/`ODV` active). **Accept.** |
| `S1-27` | `45:5` | Construct `humility-of righteousness` unpacked as triad in `OLV`/`ODV` | Matches Swete `44:5` (`ἀληθείας καὶ πραύτητος καὶ δικαιοσύνης`); documented in note. **Accept.** |
| `S1-28` | `45:13` | `ODV` `people of Tyre will bring you lavish gifts` | Pass 2A edit (`the wealthiest among the people`) preserved verbatim; `will` aligns with `יְחַלּוּ`. **Accept.** |
| `S1-29` | `45:14` | `OLV`/`ODV` add `her chamber` for `פְּנִימָה` | Natural contextual completion (`OAV` keeps `within`). **Accept.** |
| `S1-30` | `45:15` | English `you` unmarked for gender; verify king referent | MT `לָךְ` = pausal `2ms` addressing the king (follows `to the king`); noted. **Accept.** |
| `S1-31` | `46:2` | `OLV` `abundantly proven` | Crisp original rendering of `נִמְצָא מְאֹד`. **Accept.** |
| `S1-32` | `46:4` | `ODV` `as the tides swell high` introduces lunar tides | MT `בְּגַאֲוָתוֹ` (3ms suffix, sea’s swelling surge). **FIXED → `as its waters swell high`.** |
| `S1-33` | `46:5` | `ODV` `divides into streams` unpacks `casus pendens` | Accurate dynamic rendering of `נָהָר פְּלָגָיו`. **Accept.** |
| `S1-34` | `46:7` | `OAV` past/present shift vs `OLV`/`ODV` all present | Classic MT qatal/yiqtol dramatic shift smoothed cleanly in `OLV`/`ODV`. **Accept.** |
| `S1-35` | `46:9` | `ODV` sg `devastation` vs pl `desolations` (`שַׁמּוֹת`) | Valid collective English for `שַׁמּוֹת` (`OAV`/`OLV` keep plural). **Accept.** |
| `S1-36` | `46:11` | `OLV` `High will I rise` vs passive `be exalted` | Exact Qal force of `אָרוּם` (`רוּם`) while clearing commercial echo. **Accept.** |
| `S1-37` | `47:2` | `in applause` / `applaud` register check | `תִּקְעוּ־כָף` = royal coronation applause (2 Kgs 11:12). **Accept.** |
| `S1-38` | `47:3` | `OLV` adds `sovereign` before `great King` | Natural royal emphasis for `מֶלֶךְ גָּדוֹל`. **Accept.** |
| `S1-39` | `47:5` | `OAV` `loved` vs `OLV`/`ODV` `loves` | Classic stative `אָהֵב` = ongoing love. **Accept.** |
| `S1-40` | `47:6` | `ODV` adds `his throne` | Contextual explication of enthronement `עָלָה`. **Accept.** |
| `S1-41` | `47:9` | `OLV` `has claimed kingship` sounds faintly contested | MT `מָלַךְ אֱלֹהִים`. **FIXED → `has assumed kingship`.** |
| `S1-42` | `47:10` | `OLV` `to be the people` vs `as the people` | Accurately renders predicate apposition `עַם אֱלֹהֵי אַבְרָהָם`. **Accept.** |
| `S1-43` | `48:3` | `northern flanks/heights of Zaphon` bilingual pleonasm | Functions as appositive gloss (`צָפוֹן` = north/Zaphon); Pass 2A `48:3` `ODV` preserved verbatim (`in the far northern heights of Zaphon,`). **Accept (logged).** |
| `S1-44` | `48:5` | `ODV` adds `their armies` and `against her` | Dynamic explication of coalition siege `נוֹעֲדוּ עָבְרוּ יַחְדָּו`. **Accept.** |
| `S1-45` | `48:6` | `OLV`/`ODV` supply `her` (Zion) | Valid contextual object for `רָאוּ`. **Accept.** |
| `S1-46` | `48:8` | Sudden `2nd` person `you shatter` after `3rd` person v. 7 | Authentic Hebrew sudden apostrophe (`תְּשַׁבֵּר`). **Accept.** |
| `S1-47` | `48:14` | `ODV` `fortified palaces` (`48:4` `citadels`), pl `ramparts` | Valid dynamic synonym for `אַרְמְנוֹתֶיהָ` / `חֵילָה`. **Accept.** |

---

## 4. Final Hard-Lock & Hygiene Verification

| Gate | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `7` ch / `99` vv | `7` ch / `99` vv | PASS |
| Prose / Poetry Parity | `6` prose (`42:1, 44:1, 45:1, 46:1, 47:1, 48:1`, `0` `\n`) / `93` poetic (`OAV==OLV==ODV >= 2`) | `6` prose / `93` poetic (exact parity) | PASS |
| `H3068` (`יְהוָה`) | `8` (`42`: 1, `46`: 3, `47`: 2, `48`: 2) | `OAV: 8 YHWH`, `OLV: 8 Yahweh`, `ODV: 8 Yahweh`, `0` `LORD` | PASS |
| Elohistic `H430` (`God`) | `49` (`42`: 10, `43`: 7, `44`: 5, `45`: 4, `46`: 7, `47`: 8, `48`: 8) | **`49/49` `God`** across all 3 tiers (`+4` `H410` cap `God` in `42:3, 9, 10; 43:4` = `53` total; `44:21` `H410` lowercase `foreign god/deity`) | PASS |
| `H5542` (*Selah*) | `6/6` (`44:9; 46:4, 8, 12; 47:5; 48:9`) | **`6/6`** dedicated `\nSelah` lines across all 3 tiers | PASS |
| Ketiv/Qere | `1/1` (`42:9`: `שירה`/`שִׁירוֹ`) | *Qere* in main tiers; both forms verbatim in `exegetical_note` | PASS |
| `44:8` `LXX-B` Blank | Confirmed empty in Swete CSV (`Psa 43:8 = ''`) | Confirmed `''` directly from `00-Swete_versification.csv` & documented in note | PASS |
| `45:7–8` Messianic Crux | Verbatim `Your throne, O God, [is] / is forever and ever;` | Exact match across `OAV`/`OLV`/`ODV` | PASS |
| `45:11–13` vs `45:15` | Genuine `2fs` bride (`11–13`) vs pausal `2ms` king (`15`) | Exact match & morphology note confirmed | PASS |
| `44:20` Lexical Trap | `תַּנִּים` (`H8577a`) = `jackals` | `jackals` across all 3 tiers | PASS |
| Refrains | `42:12 == 43:5` & `46:8 == 46:12` | **`100%` verbatim** across all 3 tiers | PASS |
| Pass 2A Edits | `6/6` preserved verbatim | **`6/6`** confirmed verbatim (`45:10, 45:13, 46:1, 46:9, 48:3, 48:15`) | PASS |
| Tier Separation | `0` `OAV==OLV`; minimal `OLV==ODV` | **`0`** `OAV==OLV`; **`1`** `OLV==ODV` (locked `45:7 L1`) | PASS |
| Formatting Hygiene | Balanced curly quotes, `0` ASCII quotes, `0` `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` `ODV` `shall`/contractions, `0` doubled words, `0` `leprosy` | **`0` issues** across all `99` verses | PASS |

---

## 5. Exact Certification Stamp & Post-Stamp Verifier Output

- **`auditor_model` Confirmed Identical on All `7` Files (`ch_42.json`–`ch_48.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **`verify_wisdom.verify_range("PSA", range(42, 49))`:**
  `{'book': 'PSA', 'chapters': 7, 'verses': 99, 'issues': [], 'warnings': [], 'info': [], 'h3068': 8, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 8, 'olv_yahweh': 8, 'odv_yahweh': 8, 'poetry': 93, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 7}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 42`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 43`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=5`, `errs=[]`, `warns=[]`
  - `PSA 44`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=27`, `errs=[]`, `warns=[]`
  - `PSA 45`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=18`, `errs=[]`, `warns=[]`
  - `PSA 46`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=12`, `errs=[]`, `warns=[]`
  - `PSA 47`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=10`, `errs=[]`, `warns=[]`
  - `PSA 48`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`, `vv=15`, `errs=[]`, `warns=[]`

**CERTIFICATION STATUS:** **PASS — FINAL CERTIFIED (`0` errors, `0` warnings, `auditor_ok: 7/7`).**
