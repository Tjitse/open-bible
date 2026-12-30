# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B19: Chapters 105–106 (Completes Book IV `PSA 90–106`!)

- **Scope:** `PSA 105–106` (`2` chapters, `93` MT verses: `0` prose / `93` poetic, Cat C untitled twin historical psalms closing Book IV of the Psalter)
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md`
- **Prior Reports Verified Intact:**
  - Pass 2A Fidelity & Apparatus: [OT_PSA_105_106_pass2a.md](audit/OT_PSA_105_106_pass2a.md) (`10/10` `exegetical_note` edits verified verbatim intact)
  - Pass 2B Literary & Clean-Room: [OT_PSA_105_106_pass2b.md](audit/OT_PSA_105_106_pass2b.md) (`92` edits preserved minus `7` surgical Pass 3 refinements)
- **Pass 3 Surgical Edits Applied:** **`7`** (`PSA 105`: `4`, `PSA 106`: `3` | `OAV`: `0`, `OLV`: `5`, `ODV`: `2`, `exegetical_note`: `0`)
- **Final Certification Stamp (`auditor_model`):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
  - **Verified stamped on both** [ch_105.json](json/ot/PSA/ch_105.json) and [ch_106.json](json/ot/PSA/ch_106.json) **after** all post-edit hard-lock and hygiene gates passed cleanly.

---

## 1. Summary Verdict & Batch B19 Final Certification Matrix

| Gate / Hard Lock | Expected | Verified Post-Edit & Post-Stamp | Status |
|---|---|---|---|
| Chapters / Verses / Parity | `2` / `93` poetic (`0` prose), `l_oav == l_olv == l_odv >= 2` | `2` (`45 + 48`) / `93` poetic (`0` prose), exact parity on all `93` vv | **PASS** |
| **`H3068` (`יְהֹוָה`)** | **`14`** (`OAV: 14 YHWH`, `OLV/ODV: 14 Yahweh`, `0` `LORD`) | `105`: `5` (`1, 3, 4, 7, 19`); `106`: `9` (`1, 2, 4, 16, 25, 34, 40, 47, 48`) = **`14`**; `0` all-caps `LORD` | **PASS** |
| **`H3069` / `Sheol` / `Selah`** | `0` / `0` / `0` | `0` / `0` / `0` | **PASS** |
| **`H3050` (*Yah*)** | **`3`** (`105:45; 106:1; 106:48`) | **`3/3`** — `OAV`/`OLV`: `Praise Yah!`; `ODV`: `Hallelujah!` | **PASS** |
| **Ketiv / Qere (`3/3`)** | `105:18` (`רַגְלוֹ`), `105:28` (`דְּבָרוֹ`), `106:45` (`חֲסָדָיו`) | **`3/3`** — Qere in all primary tiers; K & Q verbatim in `exegetical_note` | **PASS** |
| **`106:40` `אַף` (`H639`, false `HTa`)** | *anger* ×3 tiers | **`anger` ×3 tiers** (`OAV`/`OLV`/`ODV`) | **PASS** |
| **`106:48` Book IV Closing Doxology** | Harmonized with `41:14, 72:18–19, 89:53` | Verified verbatim (`May Yahweh, the God of Israel, be blessed` in `ODV`, `And let all the people say, “Amen!”` in `OAV`/`OLV`, `Praise Yah!` / `Hallelujah!` inclusio with `106:1`) | **PASS** |
| **Tier Collisions** | `0` unintended | **`0` unintended** (only `4` locked liturgical rubrics: `105:45` L3 `Praise Yah!`, `106:1` L1 `Praise Yah!`, `106:48` L3 `And let all the people say, “Amen!”`, `106:48` L4 `Praise Yah!`) | **PASS** |
| **Pass 2A Apparatus Integrity** | `10/10` exact substrings | **`10/10` intact verbatim** | **PASS** |
| **Hygiene Gates** | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `OLV`/`ODV` `shall`/`lest`/contractions/vocative `O`/archaisms | **`0` issues across all `93` vv** | **PASS** |
| **`auditor_model` Stamp** | Exact committee string on both chapters | **Stamped & verified (`auditor_ok: 2`)** | **PASS** |

---

## 2. Stage 1 — Strictly Blind Back-Translation Audit (English Only)

Before opening `data/ot/PSA/`, WLC XML, Swete CSVs, `exegetical_note`, or Pass 2A/2B reports, only `verse`, `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) were extracted for all `93` verses (`45` in `PSA 105`, `48` in `PSA 106`). Every verse was read strictly blind and checked for dropped negations, shifted subjects/pronouns/possessives, awkward phrasing, ambiguous antecedents, mood/tense shifts, and tier drift.

**Summary of Stage 1 Blind Flags (`28` total across `PSA 105–106`):**
- **Psalm 105:** `105:1` (`ODV` “all/mighty” expansion), `105:8` (`[s]` on `generation[s]`), `105:10` (`ODV` “lasting decree”), `105:11` (sg. `you` → pl. `your`), `105:16` (`ODV` “their” supply of food), `105:18` (sg. `foot` / `neck` K/Q), `105:19` (ambiguous `his word`), `105:20` (`A king` vs. `The king`), `105:22` (ambiguous `his` ×3; `bind` vs. `direct`), `105:24` (`OAV` sg. `him/his`; **`OLV` awkward “raised them mightier”**), `105:25` (`OAV`/`OLV` ambiguous `their heart(s)`), `105:27` (`OAV`/`OLV` ambiguous `among them`), `105:28` (**`OLV` adversative “yet” vs. `OAV`/`ODV` “and”**; ambiguous `they` & negation check), `105:30` (pl. `kings`), `105:34` (**`ODV` redundant pleonasm “countless … without number”**), `105:36` (**`OLV` repeated “firstborn … firstborn yield”**), `105:38` (double `their/them`), `105:40` (`[singular collective]`), `105:42` (three-way `[with]` / `and` / `covenant he made with`).
- **Psalm 106:** `106:3` (pl. → sg. participle shift in `OAV`), `106:7` (**`OLV`/`ODV` singular “steadfast/unfailing love” vs. `OAV` plural “acts-of-steadfast-love” & `106:45` plural inclusio**), `106:9` (**`OLV` understatement “checked” vs. `OAV`/`ODV` “rebuked”**), `106:15` (`wasting-leanness`/`sickness`/`affliction`), `106:27` (`make-fall` vs. `scatter`), `106:28` (`ODV` “lifeless gods” vs. “the dead”), `106:29` (`OAV` implicit object), `106:33` (Moses vs. God pronoun; `embittered`/`soured`), `106:36` (`carved images` vs. `idols`), `106:41` (`OLV` “their haters”), `106:45` (plural K/Q check), `106:48` (Book IV closing doxology harmony).

---

## 3. Stage 2 — Source Check & Complete Verdict Log

All Stage 1 flags were checked against `data/ot/PSA/ch_105..106.json`, **direct Swete LXX lookup (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` for `Psa.104–105`, zero reliance on corrupted JSON `lxx_text`)**, `exegetical_note`, `OT_PSA_105_106_pass2a.md`, `OT_PSA_105_106_pass2b.md`, and locked Book I–III closing doxologies (`PSA 41:14, 72:18–19, 89:53`).

### A. Surgical Edits Applied (`7` Edits Across `2` Chapters)

| # | Ref | Tier | Before | After | Source / Stage 1–2 Rationale |
|---:|---|---|---|---|---|
| 1 | `105:24` | `OLV` | `and raised them mightier than their foes.` | `and strengthened them beyond their foes.` | Fixes awkward English phrasing (`raised them mightier`); crisp, idiomatic rendering of Hiphil `וַיַּעֲצִמֵהוּ מִצָּרָיו` (`BDB עָצֹם I`, Swete `ἐκραταίωσεν αὐτὸν ὑπὲρ τοὺς ἐχθροὺς αὐτοῦ`); zero ESV echo or collision |
| 2 | `105:28` | `OLV` | `yet they did not rebel against his command.` | `and they did not rebel against his command.` | Removes unwarranted adversative `yet` for plain `וְלֹא־מָרוּ`; harmonizes with `OAV`/`ODV` (`and`) and respects the documented textual crux vs. Swete 104:28 `καὶ παρεπίκραναν` |
| 3 | `105:34` | `ODV` | `countless hopping locusts without number.` | `and hopping locusts without number.` | Eliminates redundant pleonasm (`countless … without number`) for MT `וְיֶלֶק וְאֵין מִסְפָּר` (Swete `οὗ οὐκ ἦν ἀριθμός`); zero full-line collision with `OAV` (`young-locusts`) or `OLV` (`beyond counting`) |
| 4 | `105:36` | `OLV` | `the firstborn yield of all their vigor.` | `the first yield of all their vigor.` | Removes unnecessary `firstborn … firstborn` repetition where MT distinguishes `בְּכוֹר` vs. `רֵאשִׁית` (`firstfruits/beginning`, Swete `ἀπαρχήν`); stays distinct from ESV `firstfruits of all their strength` |
| 5 | `106:7` | `OLV` | `they did not recall the fullness of your steadfast love,` | `they did not recall the multitude of your acts of steadfast love,` | Restores plural Hebrew `חֲסָדֶיךָ` (`רֹב חֲסָדֶיךָ`), preserving the intentional plural inclusio with Qere `חֲסָדָיו` in `106:45` (explicitly noted in `106:7` & `106:45` notes); zero ESV echo |
| 6 | `106:7` | `ODV` | `they did not remember the greatness of your unfailing love,` | `they did not remember your many acts of steadfast love,` | Restores plural `חֲסָדֶיךָ` across all three tiers (harmonizing with `106:45` `ODV` `abundant acts of steadfast love`) and drops NIV trademark `unfailing love`; distinct from `OLV` (`recall the multitude`) |
| 7 | `106:9` | `OLV` | `He checked the Sea of Reeds, and it ran dry;` | `He rebuked the Sea of Reeds, and it ran dry;` | Corrects understatement `checked` for Divine Warrior verb `וַיִּגְעַר` (`גָּעַר`, H1605; Swete `ἐπετίμησεν`); harmonizes with `OAV`/`ODV` (`rebuked`) while remaining distinct from ESV (`and it became dry; / and he led them through the depths as through a desert`) |

### B. Stage 1 Flags Verified Faithful to Source (No Edit Required)

- **`105:1, 10, 16`** (`ODV` minor dynamic expansions): Accurate poetic realizations of `עֲלִילוֹתָיו`, `בְּרִית עוֹלָם` parallelism, and `כָּל־מַטֵּה־לֶחֶם`.
- **`105:8, 11, 20, 24 (OAV sg.), 25, 27, 30, 40`** (MT number, definiteness, & pronoun cues): All match Hebrew exactly (`דּוֹר` sg., `לְךָ`→`נַחֲלַתְכֶם`, anarthrous `מֶלֶךְ`, collective `עַמּוֹ / וַיַּעֲצִמֵהוּ`, implicit `לִבָּם` / `בָם` clarified in `ODV`, plural `מַלְכֵיהֶם`, collective 3ms `שָׁאַל`).
- **`105:18, 105:28, 106:45`** (K/Q `3/3`): All primary tiers follow *Qere* (`his foot`, `his word`/`command`, `his acts of steadfast love`); both *Ketiv* and *Qere* recorded verbatim in `exegetical_note`.
- **`105:19, 22, 38, 42`** (documented Hebrew ambiguities/MT-vs-LXX divergences): `105:19` `דְבָרוֹ` preserved; `105:22` follows MT `לֶאְסֹר` (not Swete `παιδεῦσαι`); `105:38` `פַּחְדָּם עֲלֵיהֶם` preserved (`ODV` clarifies); `105:42` reflects genuine second `אֶת־` ambiguity (`H854` vs. `H853`, documented in note).
- **`106:3, 15, 27, 28, 29, 33, 36, 41`** (MT poetic/lexical fidelity): `106:3` preserves pl.→sg. shift in `OAV`; `106:15` renders MT `רָזוֹן I` (contrasted with Swete `πλησμονήν`); `106:27` renders MT `לְהַפִּיל`; `106:28` `ODV` “lifeless gods” reflects documented interpretation; `106:29` `OAV` matches MT implicit divine object; `106:33` reflects Moses’s spirit / `הִמְרוּ` + `בָּטָא`; `106:36` `carved images` mirrors BDB `עָצָב`; `106:41` `their haters` preserves intentional lexical echo with `106:10` `hater’s grasp`.
- **`106:48` vs. Book I–III Closing Doxologies (`41:14, 72:18–19, 89:53`):** Verified harmonious across all three tiers (`ODV` `May Yahweh, the God of Israel, be blessed / from eternity past to eternity future! / Then let all the people respond, “Amen!” / Hallelujah!`).

---

## 4. Post-Stamp Automated Verification

- **`verify_wisdom.verify_range("PSA", range(105, 107))`:**
  ```text
  {'book': 'PSA', 'chapters': 2, 'verses': 93,
   'issues': [], 'warnings': [], 'info': [],
   'h3068': 14, 'h3069': 0, 'h3050': 3,
   'oav_yhwh': 14, 'olv_yahweh': 14, 'odv_yahweh': 14,
   'poetry': 93, 'sheol_ok': 0,
   'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 2}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_105.json`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'` → `([], [])`
  - `ch_106.json`: `auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'` → `([], [])`
- **Additional Hygiene Checks:**
  - `0` ASCII quotes, `100%` balanced double curly quotes, `0` `open > close` single curly quote issues in `exegetical_note`, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `shall`/`lest`/contractions/archaisms/vocative `O` in `OLV`/`ODV`, `0` all-caps `LORD`.
  - **Batch B19 (`PSA 105–106`) is hereby CERTIFIED complete, completing Book IV (`PSA 90–106`)!**
