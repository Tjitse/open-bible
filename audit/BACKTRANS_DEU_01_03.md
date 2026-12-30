# Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 1–3 (`DEU 1–3`, 112 Verses)

> **Audit Protocol:** Exact Two-Stage Blind Back-Translation (`CHARTER.md` v2.0 §5 Old Testament Governance).
> - **Stage 1 (Blind — Locked prior to opening Hebrew, `OAV`, `exegetical_note`, glossary, brief, or prior audits):** Extracted strictly `literary` (`OLV`) and `dynamic` (`ODV`) English texts for all 112 verses of `DEU 1–3`, reconstructed implied Hebrew syntax/lexicon/tense/number, and locked blind observations to scratch file `deu_01_03_stage1_blind_locked.md`.
> - **Stage 2 (Adversarial Comparison):** Compared locked Stage 1 blind reconstructions against WLC/OSHB Hebrew (`data/ot/DEU/ch_01.json`–`ch_03.json`), `OAV`, `exegetical_note`, Swete LXX, SP, verified DJD I/III/XIV DSS bounds, `glossary_pentateuch.json` (146 entries — unmodified), `brief_01_11.md`, and prior audits (`OT_DEU_01_03_fidelity_audit.md`, `OT_DEU_01_03_literary_audit.md`).
> - **Auditor Stamp Applied (All 3 Chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> - **Result Summary:** **9 surgical content/note edits across 6 verses** (**8 tier-edits** + **1 `exegetical_note` edit**) + **3 `auditor_model` stamps** (`12` JSON replacements total). **`export_bible.audit_ot_chapter('DEU', ch, src, tr)`** returns **`0 errors, 0 warnings`** on all 3 chapters.

---

## 1. Quantitative Gate & Machine Verification Summary

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | Double Quotes (`“…”`) | Nested Single (`‘…’`) | Ratios (`min`–`max`) | `auditor_model` | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 1`** | 46 | 654 | 24 | 0 | 24 | 24 | 24 | `13/13` (all tiers) | `2/2` (all tiers) | `1.27`–`3.50` | Stamped | `0 err / 0 warn` |
| **`DEU 2`** | 37 | 532 | 16 | 0 | 16 | 16 | 16 | `7/7` (all tiers) | `1/1` (all tiers) | `1.25`–`3.00` | Stamped | `0 err / 0 warn` |
| **`DEU 3`** | 29 | 461 | 11 | **1** (`3:24`) | 12 | 12 | 12 | `5/5` (all tiers) | `0/0` (all tiers) | `1.25`–`2.69` | Stamped | `0 err / 0 warn` |
| **Total** | **112** | **1,647** | **51** | **1** | **52** | **52** | **52** | **`25/25` (all tiers)** | **`3/3` (all tiers)** | **`1.25`–`3.50`** | **3 / 3** | **`0 err / 0 warn`** |

### Hard-Lock & Formatting Verification
- **Divine Name & `LORD` Ban:** **52 / 52** Tetragrammaton occurrences match exactly per verse (`OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh`); **0** all-caps `LORD`.
- **`DEU 3:24` Compound Lock (`אֲדֹנָי יְהוִה`, `H136 + H3069`):** PASS — `OAV` = **`Lord YHWH`**, `OLV` = **`Lord Yahweh`**, `ODV` = **`Sovereign Yahweh`**; `H410` `אֵל` = lowercase **`god`** in all 3 tiers; **0** unflagged `only`.
- **`DEU 2:33` Ketiv/Qere Lock (`בנו` / `בָּנָיו`):** PASS — **`his sons`** in all 3 tiers + explicit `Ketiv` and `Qere` documentation in `exegetical_note` (alongside SP, Swete LXX `τοὺς υἱοὺς αὐτοῦ`, and LXX 3ms `ἐπάταξεν`).
- **All 7 Torah Occurrences of `יְרֻשָּׁה` (`H3425`: `2:5, 9 bis, 12, 19 bis; 3:20`):** PASS — **7 / 7** rendered **`possession`** across all 3 tiers.
- **`חָרַם` (`H2763`: `2:34; 3:6 bis` — 3×):** PASS — `OAV` `devoted-to-destruction [placed-under-the-ban]` / `devoting-to-destruction`; `OLV` `devote(d/ing) to complete destruction`; `ODV` `completely destroyed` / `wiping out`.
- **Key Target Checks:**
  - `DEU 1:36`: `OLV` retains `wholly followed Yahweh` (`NUM 32:12` cross-Pentateuch lock); `ODV` `followed Yahweh wholeheartedly`.
  - `DEU 2:31`: `OLV` retains doubled `יָרַשׁ` lock `begin now to take possession, that you may possess his land.`
  - `DEU 3:11`: All 3 `H520a` `אַמָּה` tokens render **`cubits` / `cubit`** (overriding OSHB `foundation`); tightened `was of iron` and `cubit of a man` / `common cubit of a man` (see edit #5–6).
  - `DEU 3:20`: `OLV` retains `take possession of the land that Yahweh your God is giving them` + `his possession`.
- **Poetry Hard Lock:** `is_poetry: false` and `0` `\n` line breaks across all 112 verses.
- **Mechanics Gates:** `0` straight ASCII quotes (`'`/`"`), `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown (`*`/`_`) in tiers or `exegetical_note`, `0` doubled adjacent words, `0` `\bshall\b` or contractions in `ODV`, `112/112` non-empty `exegetical_note`.

---

## 2. Itemized Surgical Edits Applied (`9` Content/Note Edits Across `6` Verses)

| # | Ref | Field | Blind Stage 1 Observation / Defect | Before | After | Source-Verified Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **`DEU 1:41`** | `literary` | Blind read ambiguity: `"fight ourselves"` could imply fighting against each other / self-sabotage | `We will go up and fight ourselves, just as Yahweh our God commanded us.` | `We ourselves will go up and fight, just as Yahweh our God commanded us.` | Fronted emphatic Hebrew pronoun `אֲנַחְנוּ נַעֲלֶה וְנִלְחַמְנוּ` modifies the subject, not a reflexive object; aligns directly with `OAV` (`We ourselves will go-up and fight`). |
| 2 | **`DEU 2:11`** | `analytical` | Blind tense inconsistency between `2:11` (`were counted`) and `2:20` (`is counted`) | `[As] Rephaim they also were reckoned [counted], like the Anakim, though the Moabites call them Emim.` | `[As] Rephaim they also are reckoned [counted], like the Anakim, though the Moabites call them Emim.` | Identical Niphal yiqtol (`יֵחָשְׁבוּ` `2:11` // `תֵּחָשֵׁב` `2:20`) paired with present-tense `יִקְרְאוּ` (`call`); matches `2:20` `OAV` (`it also is reckoned [counted]`). |
| 3 | **`DEU 2:11`** | `literary` | Blind tense inconsistency between `2:11` (`were counted`) and `2:20` (`is counted`) | `Like the Anakim, they too were counted among the Rephaim, though the Moabites call them Emim.` | `Like the Anakim, they too are counted among the Rephaim, though the Moabites call them Emim.` | Harmonizes habitual classification tense with `2:20` `OLV` (`That too is counted`) and present `call` in the same sentence. |
| 4 | **`DEU 2:11`** | `exegetical_note` | Internal note alignment with edits #2–3 | `‘were reckoned / counted’` | `‘are reckoned / counted’` | Keeps apparatus quotation aligned with updated `OAV`/`OLV` tiers. |
| 5 | **`DEU 3:11`** | `literary` | Passive `"was made of iron"` adds manufacturing verb absent from MT construct; `"standard"` implies official royal cubit | `Look—his bedstead was made of iron; is it not still in Rabbah of the Ammonites? It measured nine cubits long and four cubits wide, by the standard cubit of a man.` | `Look—his bedstead was of iron; is it not still in Rabbah of the Ammonites? It measured nine cubits long and four cubits wide, by the cubit of a man.` | MT reads verbless construct `עַרְשׂוֹ עֶרֶשׂ בַּרְזֶל` (*his bedstead was of iron* — neutral regarding wrought iron vs. basalt sarcophagus noted in apparatus) and `בְּאַמַּת־אִישׁ` (*by the cubit of a man*, common forearm measure). |
| 6 | **`DEU 3:11`** | `dynamic` | `"standard"` implies official standard rather than ordinary/common cubit | `nine cubits long and four cubits wide by the standard cubit of a man.` | `nine cubits long and four cubits wide by the common cubit of a man.` | Matches `3:11` `exegetical_note` (`‘the common cubit of a man’`) for `בְּאַמַּת־אִישׁ`. |
| 7 | **`DEU 3:13`** | `literary` | Blind geographical mismatch: `"—that is, the entire region of Argob—"` equated rest of Gilead + all Bashan with Argob alone; `"All that part"` narrowed `לְכָל־הַבָּשָׁן` | `The rest of Gilead and all Bashan, the kingdom of Og—that is, the entire region of Argob—I gave to the half-tribe of Manasseh. All that part of Bashan is called the land of Rephaim.` | `The rest of Gilead and all Bashan, the kingdom of Og—along with the entire region of Argob—I gave to the half-tribe of Manasseh. All of that Bashan is called the land of Rephaim.` | Argob (`כֹּל חֶבֶל הָאַרְגֹּב`) is included within Og’s Bashan domain rather than coextensive with Gilead + Bashan; `לְכָל־הַבָּשָׁן הַהוּא` denotes *all of that Bashan*, not merely *that part*. |
| 8 | **`DEU 3:14`** | `literary` | Blind dangling apposition (`after himself, Havvoth-jair`) + sg/pl mismatch (`those settlements ... it is called`) | `and named those settlements—that is, Bashan—after himself, Havvoth-jair, as it is called to this day.` | `and named those settlements—that is, Bashan—Havvoth-jair after himself, as they are called to this day.` | Untangles `וַיִּקְרָא אֹתָם עַל־שְׁמוֹ אֶת־הַבָּשָׁן חַוֺּת יָאִיר` unambiguously while keeping clear plural reference (`those settlements ... they`) and preserving `אֶת־הַבָּשָׁן`. |
| 9 | **`DEU 3:25`** | `literary` | Near demonstrative `הַזֶּה` weakened to far demonstrative `that` | `that good hill country and Lebanon.”` | `this good hill country and Lebanon.”` | Restores MT near demonstrative `הָהָר הַטּוֹב הַזֶּה` (*this good hill country*), matching `OAV` and `3:25` `exegetical_note` (`‘this good hill country,’ the near demonstrative`). |

*(Plus `3` `auditor_model` stamp edits on `ch_01.json`, `ch_02.json`, and `ch_03.json` = `12` total JSON replacements.)*

---

## 3. Notable Blind Checks Confirmed Accurate (No Edit Needed)

| Ref | Blind Stage 1 Question | Stage 2 WLC / Witness Verdict |
| :--- | :--- | :--- |
| **`1:3`** | `ODV` opens with `"Yet"` | PASS — Captures intentional discourse contrast between `1:2` (eleven days) and `1:3` (fortieth year). |
| **`1:15`** | Omission of `"discerning"` (`נְבֹנִים`) vs `1:13` | PASS — MT genuinely omits `נְבֹנִים` in `1:15` (unlike Swete LXX harmonistic addition). |
| **`1:33`** | Clause attachment of `"to show you the road"` | PASS — `OLV` preserves exact WLC clause order (`בָּאֵשׁ לַיְלָה לַרְאֹתְכֶם ... וּבֶעָנָן יוֹמָם`). |
| **`1:36`** | `wholly followed Yahweh` (`מִלֵּא אַחֲרֵי יְהוָה`) | PASS — Exact cross-Pentateuch lock matching `NUM 32:12` `OLV`. |
| **`2:6`** | Dual purchase verbs `תִּשְׁבְּרוּ` / `תִּכְרוּ` | PASS — `OLV` preserves distinct `buy` / `purchase` (`כָּרָה II`, overriding `give a feast`). |
| **`2:21`** | `OLV` `"before the Ammonites"` for `מִפְּנֵיהֶם` | PASS — Disambiguates two competing 3mp referents (Zamzummim vs. Ammonites). |
| **`2:31`** | Doubled `יָרַשׁ` (`רָשׁ לָרֶשֶׁת`) | PASS — `OLV` retains `begin now to take possession, that you may possess his land.` |
| **`2:33`** | K/Q `בנו` / `בָּנָיו` | PASS — `his sons` across all 3 tiers + explicit `Ketiv`/`Qere` apparatus. |
| **`2:37`** | `OLV` `"forbidden us"` for elliptical `צִוָּה` | PASS — Accurately carries over governing negation `לֹא` (`OAV` notes `[us not to touch]`). |
| **`3:3`** | `OLV` `"him"` vs `ODV` `"them"` | PASS — MT has 3ms `וַנַּכֵּהוּ` (Og); `ODV` naturally widens to Og and his army. |
| **`3:20`** | `OLV` `"take possession of"` + `"may return"` | PASS — Locked `יָרַשׁ` + `יְרֻשָּׁה` #7 (`possession`); permissive `"may"` suits `עַד אֲשֶׁר`. |
| **`3:24`** | Compound title + lowercase `god` + zero `only` | PASS — `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`, lowercase `god`, `0` unflagged `only`. |

---

## 4. Untouched Scope Confirmed
- `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, and `data/ot/glossary_pentateuch.json` (**146 entries**) were **not modified**.
- Wave D1 `DEU 1–3` is **Pass 3 complete and stamped** (`0 errors, 0 warnings` across all 3 chapters).
