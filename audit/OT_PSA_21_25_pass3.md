# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification Audit — Psalms 21–25 (`B4`)

- **Scope:** `translations/ot/PSA/ch_21.json` through `ch_25.json` (`5` chapters, `84` MT verses: `2` prose [`21:1, 22:1`] / `82` poetic incl. Cat. B inline-heading verses `23:1, 24:1, 25:1`)
- **Governance:** `CHARTER.md` v2.0, `data/ot/PSA/brief_PSA.md`, `exports/audit/OT_PSA_21_25_pass2a.md`, `exports/audit/OT_PSA_21_25_pass2b.md`
- **Protocol:** Strict Two-Stage Blind Back-Translation —
  - **Stage 1 (Strictly Blind):** Read ONLY English `analytical`, `literary`, and `dynamic` strings for all `84` verses (`Ps 21–25`) prior to opening any Hebrew data, Swete CSV, `exegetical_note`, or Pass 2A/2B reports.
  - **Stage 2 (Source Check & Surgical Fixes):** Cross-checked every Stage 1 flag against `data/ot/PSA/ch_21..25.json` (WLC Hebrew + Strong’s + morphology), true Swete LXX `Psa 20–24` directly from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (bypassing JSON `lxx_text`), `OT_PSA_21_25_pass2a.md`, and `OT_PSA_21_25_pass2b.md`.
- **Surgical Edits Applied:** **`2` replacements** in `ch_24.json` (`24:7 ODV`, `24:9 ODV`). Zero changes to `OAV`, `OLV`, `exegetical_note`, `22:17` lock, `7/7` Pass 2A edits, or Pass 2B clean-room work.
- **Final Stamp:** All `5` chapters stamped verbatim with `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`.

---

## 1. Hard Locks & Structural Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `5` ch / `84` vv (`21:14, 22:32, 23:6, 24:10, 25:22`) | `5` ch / `84` vv | PASS |
| Prose / Poetry Parity | `2` prose (`21:1, 22:1`, `0` `\n`) / `82` poetic (Cat. B `23:1, 24:1, 25:1`, exact `\n` parity) | `2` prose / `82` poetic (`OAV == OLV == ODV >= 1` `\n`) | PASS |
| `H3068` (`יְהוָה`) | `28` (`21`: 4, `22`: 6, `23`: 2, `24`: 6, `25`: 10) | `OAV: 28 YHWH`, `OLV: 28 Yahweh`, `ODV: 28 Yahweh`, `0` `LORD` | PASS |
| `H3069` / `H3050` / `Sheol` | `0` / `0` / `0` | `0` / `0` / `0` | PASS |
| `Selah` (`H5542`) | `3/3` dedicated `\nSelah` lines (`21:3, 24:6, 24:10`) | `3/3` across all `3` tiers | PASS |
| Masoretic *Ketiv/Qere* | `2/2` (`21:2` `יגיל`/`יָּגֶל`; `24:6` `דרשו`/`דֹּרְשָׁיו`) | `2/2` Qere followed in tiers; both K & Q documented in `exegetical_note` | PASS |
| `22:17` Lock & DSS Bound | `OAV`: `like a lion [they are at] my hands and my feet`; `OLV`/`ODV`: `they have pierced my hands and my feet`; `5/6ḤevPs` ONLY | Exact lock intact across all `3` tiers; note cites `5/6ḤevPs` (`XḤev/Se 4`), explicitly bounds `4QPsᶠ` and `1QPs` | PASS |
| `25:20` False `Sp2fs` | Pausal `2ms` `בָךְ` → masculine `you` | Masculine `you` across all `3` tiers; explained in `exegetical_note` | PASS |
| Pass 2A Edits Intact | `7/7` (`22:1, 22:16 [2×], 22:19, 24:8, 25:8, 25:12`) | `7/7` verbatim intact (confirmed `22:16` `BDB כֹּחַ II` with exact Unicode vowel order) | PASS |
| Swete LXX (`Psa 20–24`) | Direct CSV audit (all `84` vv) | `77/77` parenthetical Greek quotes match CSV verbatim (`22:11/12` differs only by CSV versification boundary; `21:1, 22:1, 23:1, 24:1, 25:1` use inline headings) | PASS |
| Formatting & Quotes Hygiene | `0` ASCII quotes, balanced single & double curly quotes (`84 × 4` fields), `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` `ODV` `shall`/contractions/vocative `O`, `0` doubled words | `0` violations | PASS |
| Exact `auditor_model` Stamp | Verbatim required string on all `5` files | `5/5` exact (`stamp_exact=True`) | PASS |

---

## 2. Stage 1 Blind Back-Translation Flags & Stage 2 Source Verdicts

| Ref | Stage 1 Blind Flag (English Only) | Stage 2 Source Check (MT / Swete CSV) | Verdict |
|---|---|---|---|
| `21:7` | `OAV` plural `blessings` vs `ODV` singular `enduring channel of blessing` | MT `תְּשִׁיתֵהוּ בְרָכוֹת לָעַד` (`H1293` pl. + `H5703` `forever`). `enduring` faithfully carries `לָעַד`; singular collective `blessing` is idiomatic English. | **HOLD** (faithful) |
| `21:9` | `OLV` `with your right hand you will seize` shifts subject from `your right hand` | MT `יְמִינְךָ תִּמְצָא` (`H3225` + `H4672`). Minor poetic voice shift preserves agency and breaks `OLV`/`ODV` & ESV overlap. | **HOLD** (clean literary variation) |
| `21:10` | Metaphor makes `them` the furnace; 2ms→3ms shift (`your face` → `his anger`) | MT `תְּשִׁיתֵמוֹ כְּתַנּוּר אֵשׁ לְעֵת פָּנֶיךָ יְהוָה בְּאַפּוֹ יְבַלְּעֵם`. Exact fidelity to MT (Swete `20:10` harmonizes to 2ms `Κύριε, ἐν ὀργῇ σου`). | **HOLD** (exact MT) |
| `21:12` | `OAV` `Though [For]` concessive vs causal | MT `כִּי` (`H3588`) admits concessive/causal sense; transparently glossed in `OAV` and noted in `exegetical_note`. | **HOLD** (exact) |
| `21:13` | `OLV` `across your bowstrings` phrasing check | MT `בְּמֵיתָרֶיךָ תְּכוֹנֵן עַל־פְּנֵיהֶם` (`H4340` + Polel `H3559`). Vivid, accurate archery imagery (`level your aim across your bowstrings`). | **HOLD** (faithful poetic) |
| `22:2` | Elliptical interrogative in colon 2 across tiers | MT `רָחוֹק מִישׁוּעָתִי דִּבְרֵי שַׁאֲגָתִי` lacks second `לָמָה`; `OAV` brackets `[Why are you]`, `OLV`/`ODV` smooth naturally and preserve `roaring` ↔ `22:14`. | **HOLD** (exact) |
| `22:6` | `ODV` `never disappointed` vs `not put-to-shame` | MT `וְלֹא־בוֹשׁוּ` (`H954`). Note explicitly documents `‘not put to shame / disappointed’`; accurate dynamic register. | **HOLD** (valid dynamic) |
| `22:7` | `ODV` `treated like a worm` softens ontology `am a worm` | MT `וְאָנֹכִי תוֹלַעַת`. `OAV`/`OLV` keep stark metaphor; `ODV` idiomatically renders social degradation. | **HOLD** (clean tier separation) |
| `22:8` | `OLV` `part their lips` mildness check | MT `יַפְטִירוּ בְשָׂפָה` (`פָּטַר`, `H6362`, split/open wide/part the lip in a sneer). Exact lexical match! | **HOLD** (exact) |
| `22:9` | Person/tense split: `OAV` imperative `Roll` vs `OLV`/`ODV` past `He rolled` / `He relied` | MT `גֹּל` (`H1556`) is ambiguous between Qal 2ms impv. (WLC `HVqv2ms`) and Qal inf. abs. as 3ms finite past; Swete `21:9` reads `Ἤλπισεν` (`he trusted`), echoed in Matt 27:43. Fully explained in `exegetical_note`. | **HOLD** (exemplary) |
| `22:13` / `22:17` | Lexical echo (`close in` / `hem in`) between vv. 13 and 17 | Mirrors MT’s own reprise `סְבָבוּנִי` (`22:13`, `22:17`) + `כִּתְּרוּנִי` / `הִקִּיפוּנִי`. Keeps `22:17` lock 100% untouched. | **HOLD** (intentional inclusio) |
| `22:14` | `OLV`/`ODV` supply `prey` | MT `אַרְיֵה טֹרֵף וְשֹׁאֵג` (tearing implies prey; Swete `21:14` supplies `ὡς`). Natural poetic completion. | **HOLD** (faithful) |
| `22:15`–`16` | Tense & idiom (`potsherd` → `broken/baked clay`; `jaws` → `roof of my mouth`) | MT `יָבֵשׁ כַּחֶרֶשׂ` / `מַלְקוֹחָי` (`H4455`, dual hapax) / `תִּשְׁפְּתֵנִי` (`H8239`). Sharp, accurate rendering across all tiers; Pass 2A `22:16` edits intact. | **HOLD** (verified) |
| `22:17` | `ODV` drops initial `For` (`כִּי`) | Hard lock preserved verbatim (`OAV` lion / `OLV` & `ODV` pierced + `5/6ḤevPs` DSS bound). Dropping initial `For` in `ODV` flows naturally after v. 16. | **HOLD** (locked) |
| `22:21` | `ODV` plural `jaws of these dogs` vs MT sg. `יַד־כֶּלֶב` | MT `מִיַּד־כֶּלֶב` (singular collective recalling v. 17 `כְּלָבִים`). `OAV`/`OLV` keep sg. `dog`; `ODV` naturally unpacks collective referent. | **HOLD** (valid dynamic) |
| `22:22` | `OAV` `from [the] horns` vs `OLV` `Amid the horns` vs `ODV` `Even as ... closed in` | MT `וּמִקַּרְנֵי רֵמִים עֲנִיתָנִי` (abrupt shift to qatal `you have answered me!`). `OLV` `Amid` deliberately avoids re-echoing ESV *from the horns of the wild oxen* while keeping the abrupt pivot faithful. | **HOLD** (intentional Pass 2B) |
| `22:23` | `ODV` `brothers and sisters` vs `OAV`/`OLV` `brothers` | MT `לְאֶחָי` (inclusive congregation `קָהָל`). Valid `ODV` register; `OAV`/`OLV` preserve literal masculine pl. | **HOLD** (valid tier split) |
| `22:25`–`26` | 3rd→2nd→3rd person shift (`he` → `From you` → `him`) | Mirrors exact MT enallage (`מֵאִתְּךָ` → `יְרֵאָיו`). | **HOLD** (exact MT) |
| `22:27` | `OAV`/`OLV` sg. `heart` vs `ODV` pl. `hearts` | MT `לְבַבְכֶם` (`H3824` sg. w/ 2mp suffix). `OAV`/`OLV` preserve literal sg.; `ODV` uses natural English pl. | **HOLD** (exact) |
| `22:29` | `ODV` adds `alone` (`belongs to Yahweh alone`) | MT `כִּי לַיהוָה הַמְּלוּכָה`. Fronted dative carries exclusivity; natural dynamic emphasis. | **HOLD** (valid dynamic) |
| `22:30` | Tense (`have eaten` vs `ODV` `will feast`) & negation (`לֹא חִיָּה`) | MT `אָכְלוּ וַיִּשְׁתַּחֲוּוּ` (prophetic qatal + wayyiqtol) & `וְנַפְשׁוֹ לֹא חִיָּה`. Negation 100% preserved across all `3` tiers (contrasting Swete `21:30` `αὐτῷ ζῇ`). | **HOLD** (exact) |
| `22:32` | `ODV` `saving righteousness` & `what he has accomplished` | MT `צִדְקָתוֹ` (`H6666`) & objectless `כִּי עָשָׂה`. Faithful dynamic clarity. | **HOLD** (valid dynamic) |
| `23:3` | `ODV` adds `weary` (`my weary soul`) | MT `נַפְשִׁי יְשׁוֹבֵב` (`H5315` + Polel `H7725`). Natural dynamic nuance of restoration. | **HOLD** (valid dynamic) |
| `23:4` | `OAV` `deep-darkness [death-shadow]`, `OLV` `deep gloom`, `ODV` `darkest, deadliest gorge` | MT `בְּגֵיא צַלְמָוֶת` (`H1516` + `H6757`, *ṣalmût* vs *ṣēl-māwet*). Both traditions cleanly represented and explained. | **HOLD** (exact) |
| `23:5` | `OAV` `brimming-saturation` stiffness check | MT `כּוֹסִי רְוָיָה` (`H7310`, `2× OT`). Appropriately hyper-literal for `OAV`; `OLV` (`brimming full`) and `ODV` (`brims over with abundance`) sing naturally. | **HOLD** (exact tiering) |
| `23:6` | `OAV` `return [or: dwell]` vs `OLV`/`ODV` `abide` / `make my home` | MT vocalizes `wĕšabtî` (`שׁוּב`, `H7725`), while WLC tags `c/3427` (`יָשַׁב`) & Swete `22:6` reads `καὶ τὸ κατοικεῖν με` (`dwell`). Thoroughly documented in `exegetical_note`. | **HOLD** (exemplary) |
| `24:2` | `OAV` `founded ... establishes` vs `OLV`/`ODV` both past | MT `יְסָדָהּ` (qatal) + `יְכוֹנְנֶהָ` (Polel yiqtol). `OAV` preserves tense shift; `OLV`/`ODV` smooth poetic parallelism. | **HOLD** (clean) |
| `24:4` | `OAV` `my soul [or: his soul]` vs `OLV` `his soul` | Codex Leningradensis prints 1cs `נַפְשִׁי` (`HNcbsc/Sp1cs`, no `x-ketiv` tag); Qere tradition & Swete `23:4` read `נַפְשׁוֹ` / `τὴν ψυχὴν αὐτοῦ`. Fully transparent! | **HOLD** (exemplary) |
| `24:5` | `ODV` `vindicating righteousness` | MT `וּצְדָקָה` (`H6666`). Crisp dynamic gloss for covenantal vindication. | **HOLD** (valid dynamic) |
| `24:6` | Vocative `your face, [O] Jacob` across all `3` tiers | MT `מְבַקְשֵׁי פָנֶיךָ יַעֲקֹב` (`H3290`); Swete `23:6` reads `τοῦ θεοῦ Ἰακώβ`. All `3` tiers follow MT + Qere `דֹּרְשָׁיו`; both K/Q and Swete documented. | **HOLD** (exact MT) |
| **`24:7`** | **`ODV` `Rise up wide, ancient doorways,` mixes vertical (`Rise up`) and horizontal (`wide`)** | MT `וְהִנָּשְׂאוּ פִּתְחֵי עוֹלָם` (Niphal passive/reflexive imperative of `נָשָׂא`, `H5375` = **vertical** elevation, not horizontal width). | **FIXED (`ODV`)** |
| **`24:9`** | **`ODV` `Throw them wide open, ancient doorways,` — broken antecedent (`them` → `lintels`!) and horizontal verb instead of vertical `נָשָׂא`** | MT `וּשְׂאוּ פִּתְחֵי עוֹלָם` (active Qal imperative of `נָשָׂא`, `H5375`, intensifying Niphal of v. 7 — vertical raising, NOT throwing lintels open!). | **FIXED (`ODV`)** |
| `25:8` | `OLV` `equitable` for `יָשָׁר` | MT `טוֹב־וְיָשָׁר` (`H3477` = straight/upright/level/equitable). Dignified, echo-free literary choice; Pass 2A edit intact. | **HOLD** (clean) |
| `25:12` | `ODV` `God will teach him` clarifies antecedent `He` | MT `יוֹרֶנּוּ` (subject `יְהוָה` from line 1). Eliminates pronoun ambiguity with `the person`. Pass 2A edit intact. | **HOLD** (clean) |
| `25:17` | `ODV` `into freedom` dynamic addition | MT `מִמְּצוּקוֹתַי הוֹצִיאֵנִי` (`from my narrow straits bring me out`). Faithful spatial dynamic clarity. | **HOLD** (valid dynamic) |
| `25:20` | Pronoun check (`in you`) | WLC falsely tags pausal `2ms` `בָךְ` as `Sp2fs`; rendered masculine `you` across all `3` tiers and explained in `exegetical_note`. | **HOLD** (verified) |
| `25:22` | `ODV` `your people ... their troubles` vs sg. `its distresses` | MT `אֶת־יִשְׂרָאֵל מִכֹּל צָרוֹתָיו`. Natural collective dynamic rendering. | **HOLD** (valid dynamic) |

---

## 3. Exact Surgical Edits Applied (`2` Replacements in `ch_24.json`)

1. **`ch_24.json` — `PSA 24:7` (`dynamic`):**
   - **Before:** `Lift high your lintels, gates!\nRise up wide, ancient doorways,\nso the King of Glory may come inside!`
   - **After:**  `Lift high your lintels, gates!\nRise up tall, ancient doorways,\nso the King of Glory may come inside!`
   - **Basis:** Preserves strictly vertical elevation for Niphal `וְהִנָּשְׂאוּ` (`H5375`), removes awkward vertical/horizontal collision `Rise up wide`, keeps `0` commercial echoes and exact `3`-line parity.

2. **`ch_24.json` — `PSA 24:9` (`dynamic`):**
   - **Before:** `Lift high your lintels, gates!\nThrow them wide open, ancient doorways,\nso the King of Glory may come inside!`
   - **After:**  `Lift high your lintels, gates!\nRaise yourselves up, ancient doorways,\nso the King of Glory may come inside!`
   - **Basis:** Fixes broken pronoun antecedent (`them` → `lintels`), preserves strictly vertical active Qal intensification (`וּשְׂאוּ` vs. v. 7 Niphal `וְהִנָּשְׂאוּ`), keeps `0` commercial echoes, exact `3`-line parity, and clean separation from `OLV` (`Yes, heave them high`).

*(Max `OLV`/`ODV` contiguous word run on both `24:7` and `24:9` unchanged: `6` words — `'so the king of glory may'`.)*

---

## 4. Final Certification Stamp Confirmation

All `5` chapter files stamped verbatim after passing pre-stamp verification cleanly:

- `translations/ot/PSA/ch_21.json` → `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`stamp_exact=True`)
- `translations/ot/PSA/ch_22.json` → `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`stamp_exact=True`)
- `translations/ot/PSA/ch_23.json` → `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`stamp_exact=True`)
- `translations/ot/PSA/ch_24.json` → `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`stamp_exact=True`)
- `translations/ot/PSA/ch_25.json` → `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` (`stamp_exact=True`)

---

## 5. Post-Stamp Automated Verification Output

- **`verify_wisdom.verify_range("PSA", range(21, 26))`:**
  ```python
  {'book': 'PSA', 'chapters': 5, 'verses': 84, 'issues': [], 'warnings': [], 'info': [],
   'h3068': 28, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 28, 'olv_yahweh': 28, 'odv_yahweh': 28,
   'poetry': 82, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 5}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 21`: `stamp_exact=True | errs=[] | warns=[]`
  - `PSA 22`: `stamp_exact=True | errs=[] | warns=[]`
  - `PSA 23`: `stamp_exact=True | errs=[] | warns=[]`
  - `PSA 24`: `stamp_exact=True | errs=[] | warns=[]`
  - `PSA 25`: `stamp_exact=True | errs=[] | warns=[]`

- **FINAL CERTIFICATION:** **PASS — `0` errors, `0` warnings, `auditor_ok: 5/5`.** Psalms `21–25` (`B4`) are certified complete.
