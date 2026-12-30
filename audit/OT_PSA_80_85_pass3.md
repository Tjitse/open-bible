# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B15: Chapters 80–85

- **Scope:** `PSA 80–85` (`6` chapters, `91` MT verses: `5` prose superscriptions [`80:1, 81:1, 83:1, 84:1, 85:1`] / `86` poetic incl. Cat B `82:1`; Elohistic Psalter concludes at `Ps 83` → Yahwistic appendix begins at `Ps 84–85`)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Audits Preserved:**
  - `audit/OT_PSA_80_85_pass2a.md` (**all `17/17` Pass 2A edits verified intact**: `80:6` `BDB שָׁלִישׁ II`, `82:8 OLV` `yourself`, `83:12` `repeated on נְסִיכֵמוֹ`, `84:1` `3× יְהוָה צְבָאוֹת ... 1× יְהוָה אֱלֹהִים צְבָאוֹת`, and `15/15` `Ps.xml` `x-paseq` preceding words!)
  - `audit/OT_PSA_80_85_pass2b.md` (**de-echoing, threefold `80:4/8/20` refrain, vocative `O` removal, `OLV`/`ODV` register gate, and tier separation all preserved**)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Exact Final Certification Stamp Applied (`auditor_model` on all `6` chapters `ch_80..85.json`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Result:** **`0` errors, `0` warnings, `auditor_ok: 6`** (`5` minimal surgical edits applied across `ch_80.json` and `ch_81.json`; `0` `exegetical_note` edits; `0` hygiene issues; `NFC=True` on all `6` files)

---

## 1. Strict Two-Stage Protocol Confirmation

- **Stage 1 (Strictly Blind — English Only):** Extracted **solely** `verse`, `analytical`, `literary`, and `dynamic` from `translations/ot/PSA/ch_80..85.json` (`370` structured lines, `0` Hebrew, `0` Swete, `0` `exegetical_note`, `0` Pass 2A/2B reports opened). Read every verse straight through in English, ran a blind mechanical scan (`0` issues), and logged all semantic, mood/tense, pronoun/number, antecedent, and tier-drift flags (with heightened scrutiny on freshly de-echoed `Ps 80, 82, 84, 85`).
- **Stage 2 (Source Check & Surgical Fixes):** Loaded `data/ot/PSA/ch_80..85.json`, fetched **true Swete LXX `Psa 79–84`** directly from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`91/91` verses loaded, `NFC`-normalized, zero reliance on JSON `lxx_text`), read `OT_PSA_80_85_pass2a.md` and `OT_PSA_80_85_pass2b.md`, adjudicated every Stage 1 flag against Hebrew/Swete, applied `5` minimal surgical edits, verified cleanly (`0` errors / `0` warnings), stamped all `6` chapters with the exact `auditor_model` string, and re-verified post-stamp.

---

## 2. Final Hard-Lock Certification Matrix

| Gate / Hard Lock | Expected | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `6` / `91` | `6` (`20+17+8+19+13+14`) / `91` | **PASS** |
| Prose vs. Poetry (Line Parity) | `5` prose / `86` poetry (Cat B `82:1`) | Prose: `80:1, 81:1, 83:1, 84:1, 85:1` (`0` `\n`); Poetry: `86` vv incl. `82:1` (`l_oav == l_olv == l_odv >= 2`) | **PASS** |
| `H430` (`God` / `gods`) | `24` | `{80: 5, 81: 4, 82: 4, 83: 3, 84: 7, 85: 1}` = **`24`** (`82:1, 6` preserve `gods`; plus `7× H410`) | **PASS** |
| `H3068` (`יְהֹוָה`) | `17` | `{80: 2, 81: 2, 82: 0, 83: 2, 84: 7, 85: 4}` = **`17`** — `OAV`: **`17 YHWH`**, `OLV`: **`17 Yahweh`**, `ODV`: **`17 Yahweh`**, **`0` `LORD`** | **PASS** |
| `H3069` / `H3050` / `Sheol` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| `H5542` (*Selah*) | `6/6` dedicated `\nSelah` | `6/6`: `81:8, 82:2, 83:9, 84:5, 84:9, 85:3` (all `3` tiers end with `\nSelah`) | **PASS** |
| Ketiv / Qere (`85:2`) | `1/1` (`שבות` / `שְׁבִית`) | `1/1` (`kq_ok: 1, kq_total: 1, kq_pairs: 1`; *Qere* in main tiers, both forms in note) | **PASS** |
| False `Sp2fs` (`7×` pausal `2ms`) | `80:16, 80:18, 81:9, 83:2, 84:6, 84:13, 85:7` | **`7/7`** masculine `you`/`yourself` across all `3` tiers + flagged in `exegetical_note` | **PASS** |
| `80:6` `שָׁלִישׁ` (`H7991`) | *measure / bowl* (`0` `sistrum`) | `OAV`: `full-measure [bowl]`; `OLV`: `full measure`; `ODV`: `brimming bowlful`; note: `BDB שָׁלִישׁ II` | **PASS** |
| `80:4, 8, 20` Escalating Refrain | MT crescendo + `80:20` asyndeton + cohortative passive | **Harmonized across all `3` tiers** *(fixed `ODV` `and rescue us!` → `so we may be rescued!` to preserve Niphal `וְנִוָּשֵׁעָה`)* | **PASS (Edited)** |
| Pass 2A Edits Preserved | `17/17` | **`17/17` intact** (`15/15` `x-paseq` words, `80:6`, `82:8 OLV` `yourself`, `83:12`, `84:1`) | **PASS** |
| Quotes / Brackets / Register / Hygiene | `0` ASCII, balanced curly, `0` single `[...]` in `OLV`/`ODV`, `0` `OLV`/`ODV` `shall`/contractions/vocative `O`, `0` doubled words, `0` note `*`/`_` | **`0` issues** across all `91` vv and all `exegetical_note`s (`NFC=True` on all `6` files) | **PASS** |
| Exact `auditor_model` Stamp | Exact required string on all `6` chapters | Verified `auditor_ok: 6` across `ch_80..85.json` | **PASS** |

---

## 3. Itemized Stage 1 Blind Flags & Stage 2 Verdicts

| Ref | Stage 1 Blind Flag | Stage 2 Source Verification (MT/WLC + Swete `Psa 79–84`) | Verdict |
|---|---|---|---|
| **`80:4, 8, 20`** | `ODV` mood/voice shift (`and rescue us!` imperative vs. `OAV`/`OLV` passive result clause); `80:20` omits `and` | MT `וְנִוָּשֵׁעָה` (`VNh1cp` Niphal cohortative passive); Swete `καὶ σωθησόμεθα` (fut. pass.); MT `80:20` drops `וְ` before `הָאֵר` (asyndeton) | **FIX (3 edits on `ODV`)** |
| **`80:5`** | `OAV` past `have you smoked` vs. `OLV`/`ODV` future; `ODV` plural `prayers` vs. sg. `prayer` | MT Qal perfect `עָשַׁנְתָּ` (inchoative/ongoing); sg. construct `תְּפִלַּת עַמֶּךָ` (Swete sg. `τὴν προσευχὴν`) | **FIX (`ODV` `prayers` → `prayer`; `OAV` kept literal)** |
| `80:7` | `ODV` `You have turned us` tense; `לָמוֹ` `mock us` vs. `among themselves` | MT `תְּשִׂימֵנוּ` (yiqtol), poetic 3mp ethical dative `לָמוֹ` (Swete `ἐμυκτήρισαν ἡμᾶς`, Heb MSS `לָנוּ`) | **PASS** (noted clearly; `OAV`/`OLV` preserve `לָמוֹ`) |
| `80:10` | `OAV` `took-deep-root [in] its roots` redundant English | MT internal Hiphil + cognate accusative `וַתַּשְׁרֵשׁ שָׁרָשֶׁיהָ` | **PASS** (intentional OAV literalism) |
| `80:11` | Confirm `cedars of God` is covered, not a simile | MT Pual `כָּסּוּ ... וַעֲנָפֶיהָ אַרְזֵי־אֵל`; Swete `τὰς κέδρους τοῦ θεοῦ` | **PASS** |
| `80:12` | `ODV` adds `westward / Mediterranean / eastward / Euphrates` | MT `יָם` / `נָהָר` | **PASS** (accurate ODV clarification) |
| `80:13` | `walls` / `stone fences` / `strips its grapes` | MT `גְּדֵרֶיהָ` (`stone vineyard walls`) + `אָרוּהָ` (`H717`) | **PASS** |
| `80:16` | `and upon [the] son` abrupt prep; `[shoot]` omitted in `OLV`/`ODV` | MT `וְעַל־בֵּן אִמַּצְתָּה לָּךְ` (false `Sp2fs`); Swete `καὶ ἐπὶ υἱὸν ἀνθρώπου` | **PASS** (`OAV` notes `[shoot]`; masc. `yourself` 3/3) |
| `80:17` | Singular vine → plural `they perish!` | MT fs ptcps `שְׂרֻפָה ... כְּסוּחָה` → 3mp `יֹאבֵדוּ`; Swete `ἀπολοῦνται` | **PASS** (faithful MT number shift) |
| `81:6` | `ODV` `Then I heard` past vs. `I hear` | MT `אֶשְׁמָע` (yiqtol); Swete `ἤκουσεν` (aorist) | **PASS** (vivid present in OAV/OLV; narrative framing in ODV) |
| `81:7` | `ODV` plural `shoulders` vs. `shoulder` | MT sg. `שִׁכְמוֹ` | **PASS** (idiomatic ODV English) |
| `81:11` | `ODV` `out of Egypt` omits `up` and `the land of` | MT `הַמַּעַלְךָ מֵאֶרֶץ מִצְרָיִם` | **PASS** (acceptable ODV concision) |
| `81:13` | `OAV` `him ... their heart` shift | MT `וָאֲשַׁלְּחֵהוּ` (`3ms`) → `לִבָּם` (`3mp`) | **PASS** (OAV exact; OLV/ODV smooth plural) |
| **`81:16`** | **`OLV`/`ODV` divergence on `עִתָּם`** (`appointed time would never end` sounds unattested/positive vs. `doom would last forever`) | MT `וִיהִי עִתָּם לְעוֹלָם` (`עֵת` = `time/season`, `H6256`, NOT `מוֹעֵד`); Swete `ὁ καιρὸς αὐτῶν εἰς τὸν αἰῶνα` | **FIX (`OLV` `appointed time` → `time`)** |
| `81:17` | `3ms` `he/him` → `1cs` `I` → `2ms` `you` | MT `וַיַּאֲכִילֵהוּ ... אַשְׂבִּיעֶךָ` (Swete smooths to `3ms → 3mp`) | **PASS** (exact MT prophetic shift) |
| `82:4` | `OAV` bracketed `[them]` | MT `הַצִּילוּ` (no suffix) | **PASS** |
| `82:5` | `OLV` participial phrase for finite verbs | MT `לֹא יָדְעוּ וְלֹא יָבִינוּ` | **PASS** (faithful poetic compression) |
| `82:6–7` | Nested quotes & divine decree | MT `אֲנִי־אָמַרְתִּי אֱלֹהִים אַתֶּם` (John 10:34–35) | **PASS** (balanced nested curly quotes) |
| `82:8` | `OAV` `among all the nations` vs. `OLV`/`ODV` | MT `תִנְחַל בְּכָל־הַגּוֹיִם`; Pass 2A `yourself` intact in `OLV` | **PASS** |
| `83:2` | `OLV` `idle` for `תִּשְׁקֹט`; `OAV` repeats `quiet` | MT `דְּמִי ... תֶּחֱרַשׁ ... תִּשְׁקֹט` (false `Sp2fs`) | **PASS** (masc. `you` 3/3; accurate battle-cry sense) |
| `83:4` | `ODV` doublet `treasure and shelter` | MT `צְפוּנֶיךָ` (`צָפַן` hide/treasure/shelter) | **PASS** |
| `83:12` | `OAV` `Make them—their nobles—` | MT anticipatory `שִׁיתֵמוֹ נְדִיבֵמוֹ ... כָּל־נְסִיכֵמוֹ` | **PASS** |
| `83:14` | `OLV` `rolling wheels` vs. `tumbleweed` | MT `גַּלְגַּל` (`wheel/tumbleweed`); Swete `ὡς τροχόν` (`wheel`) | **PASS** |
| `84:2` | `ODV` `home` sg. vs. plural | MT `מִשְׁכְּנוֹתֶיךָ` (plural of majesty) | **PASS** |
| `84:6` | `OAV`/`OLV` sg. `human`/`traveler` → pl. `their` | MT `אָדָם ... לוֹ ... בִּלְבָבָם` (false `Sp2fs`) | **PASS** (exact MT collective shift; masc. `you` 3/3) |
| `84:7` | `early-rain` / `blessings` | MT `בְּרָכוֹת יַעְטֶה מוֹרֶה` (Swete `ὁ νομοθετῶν`) | **PASS** |
| `84:8` | `OAV` `[each] appears before [to] God` | MT Niphal `יֵרָאֶה אֶל־אֱלֹהִים` | **PASS** |
| `84:11` | `ODV` `stand guard` / `in comfort` | MT hapax `הִסְתּוֹפֵף` (Korahite gatekeeper allusion) | **PASS** |
| `85:9` | `OAV` `Let me hear` vs. `I will listen` | MT cohortative `אֶשְׁמְעָה` | **PASS** |
| `85:10` | `ODV` `his glory` vs. abs. `glory` | MT `לִשְׁכֹּן כָּבוֹד` | **PASS** (natural ODV pronoun clarification) |
| `85:14` | `ODV` `for us to walk` | MT `וְיָשֵׂם לְדֶרֶךְ פְּעָמָיו` (Swete `θήσει εἰς ὁδὸν τὰ διαβήματα αὐτοῦ`) | **PASS** (matches note; `OAV` stays literal) |

---

## 4. Surgical Edits Applied (`5` Replacements Across `2` Chapters)

| Ref | Tier | Before | After | Jaccard (`OAV/OLV`, `OLV/ODV`) |
|---|---|---|---|---|
| **`80:4`** | `dynamic` | `God, bring us back to favor;\nturn your radiant face our way, and rescue us!` | `God, bring us back to favor;\nturn your radiant face our way, so we may be rescued!` | `0.43`, `0.39` |
| **`80:5`** | `dynamic` | `Yahweh, God of Hosts,\nhow long will your anger smolder against the prayers of your people?` | `Yahweh, God of Hosts,\nhow long will your anger smolder against the prayer of your people?` | `0.39`, `0.58` |
| **`80:8`** | `dynamic` | `God of Hosts, bring us back to favor;\nturn your radiant face our way, and rescue us!` | `God of Hosts, bring us back to favor;\nturn your radiant face our way, so we may be rescued!` | `0.39`, `0.44` |
| **`80:20`** | `dynamic` | `Yahweh, God of Hosts, bring us back to favor!\nTurn your radiant face our way, and rescue us!` | `Yahweh, God of Hosts, bring us back to favor!\nTurn your radiant face our way, so we may be rescued!` | `0.32`, `0.46` |
| **`81:16`** | `literary` | `Those who despise Yahweh would cower before him,\nand their appointed time would never end.` | `Those who despise Yahweh would cower before him,\nand their time would never end.` | `0.29`, `0.33` |

*(Zero changes made to `exegetical_note` across all `6` chapters; `ch_82.json`–`ch_85.json` required zero verse-text edits beyond applying the final `auditor_model` stamp.)*

---

## 5. Exact Post-Stamp Verification Output

- **`verify_wisdom.verify_range("PSA", range(80, 86))`:**
  ```text
  {'book': 'PSA', 'chapters': 6, 'verses': 91, 'issues': [], 'warnings': [], 'info': [], 'h3068': 17, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 17, 'olv_yahweh': 17, 'odv_yahweh': 17, 'poetry': 86, 'sheol_ok': 0, 'kq_ok': 1, 'kq_total': 1, 'kq_pairs': 1, 'auditor_ok': 6}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  ```text
  PSA 80: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  PSA 81: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  PSA 82: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  PSA 83: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  PSA 84: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  PSA 85: errs=[], warns=[], translator='Gemini Neon (XHigh)', auditor='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'
  ```
- **Hygiene & Normalization Re-Scan:** `Hygiene issues: 0 (all 6 files NFC=True)`
