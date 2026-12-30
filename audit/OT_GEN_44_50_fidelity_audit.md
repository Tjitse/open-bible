# Wave 4 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit: Genesis 44–50 (`GEN 44–50`)

- **Corpus Audited:** `json/ot/GEN/ch_44.json` – `ch_50.json` (**7 chapters, 19 pericopes, 208 verses** — completing Genesis’s canonical **1,533 verses**)
- **Primary Source Base:** `data\ot\GEN\ch_44.json` – `ch_50.json` (WLC Hebrew, OSHB `morphhb` CC BY 4.0, Swete LXX 1909–1930)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (83 locked entries), `data/ot/GEN/brief_37_50.md`
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`ch_44`: 34v; `ch_45`: 28v; `ch_46`: 34v; `ch_47`: 31v; `ch_48`: 22v; `ch_49`: 33v; `ch_50`: 26v)
- **Surgical Edits Applied:** **4** genuine, source-verified apparatus/text-critical fixes (`GEN 46:21`, `GEN 46:22`, `GEN 46:27`, `GEN 49:25` — all in `exegetical_note`; **0** edits needed in `OAV`/`OLV`/`ODV` main translation text!)
- **Overall Verdict:** **PASS — CLEAN & HIGH-FIDELITY.** Zero Charter violations, zero homograph leaks, zero lacunose DSS citations, zero Ketiv/Qere errors, zero pausal-gender errors, and zero all-caps `LORD` substitutions.

---

## 1. Divine Name (`H3068` / `H430` / `אֵל שַׁדַּי` / `שַׁדַּי`) Verification

Every occurrence of the Tetragrammaton (`H3068`), `אֱלֹהִים` (`H430`), `אֵל` (`H410`), `שַׁדַּי` (`H7706`), and `אֲבִיר` (`H46`) in `data/ot/GEN/ch_{44..50}.json` was audited against `OAV`, `OLV`, and `ODV`:

| Chapter | WLC `H3068` | Exact `H3068` Verses | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | All-Caps `LORD` | WLC `H430` | Other Divine Epithets |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`GEN 44`** | **0×** | *none* | 0× | 0× | 0× | 0× | 1× (`44:16`) | — |
| **`GEN 45`** | **0×** | *none* | 0× | 0× | 0× | 0× | 4× (`45:5, 7, 8, 9`) | — |
| **`GEN 46`** | **0×** | *none* | 0× | 0× | 0× | 0× | 3× (`46:1, 2, 3`) | `46:3` `H410` `הָאֵל` |
| **`GEN 47`** | **0×** | *none* | 0× | 0× | 0× | 0× | 0× | — *(total divine-name silence)* |
| **`GEN 48`** | **0×** | *none* | 0× | 0× | 0× | 0× | 6× (`48:9, 11, 15` bis, `20, 21`) | `48:3` `H410`+`H7706` `אֵל שַׁדַּי` |
| **`GEN 49`** | **1×** | **`49:18`** *(final `H3068` of Genesis!)* | 1× | 1× | 1× | 0× | 0× | `49:24` `H46` `אֲבִיר יַעֲקֹב`; `49:25` `H410` `אֵל אָבִיךָ`, standalone `H7706` `שַׁדַּי` |
| **`GEN 50`** | **0×** | *none* | 0× | 0× | 0× | 0× | 5× (`50:17, 19, 20, 24, 25`) | — |
| **TOTAL** | **1×** | **`49:18` only** | **1×** | **1×** | **1×** | **0×** | **19×** | **`3× H410`, `2× H7706`, `1× H46`** |

- **`49:18` `H3068` (Final Occurrence in Genesis):** Rendered `YHWH` in `OAV` (`For your salvation I have waited, O YHWH!`) and `Yahweh` in `OLV`/`ODV` (`For your salvation I wait, O Yahweh!` / `O Yahweh, I long for your saving deliverance!`). `exegetical_note` accurately marks Genesis’s exact total (`163× H3068`, plus `2× H3069` in `15:2, 8`), the first occurrence of `יְשׁוּעָה` (`H3444`), and Swete LXX’s 3rd-person flattening (`τὴν σωτηρίαν περιμένων Κυρίου`).
- **`48:3` `אֵל שַׁדַּי`:** Locked as `God Almighty [El Shaddai]` (`OAV`) and `God Almighty` (`OLV`/`ODV`), with Swete LXX `ὁ θεός μου` documented (5th and final compound occurrence in Genesis).
- **`49:25` Standalone `שַׁדַּי`:** Rendered `[the] Almighty [Shaddai]` (`OAV`) and `the Almighty` (`OLV`/`ODV`), with SP `ואל שדי`, Peshitta, and Swete LXX `ὁ θεὸς ὁ ἐμός` documented (**surgically refined** to note LXX renders only one divine title and omits `‘of your father’` — see §5).
- **Zero** `H3069`, **zero** `H136`, **zero** `LORD`, **zero** `Jehovah` anywhere in `GEN 44–50`.

---

## 2. Poetry, *Ketiv/Qere*, `Sheol`, & Crux Verification

| Item | Verse(s) | Verification Result |
| :--- | :--- | :--- |
| **`is_poetry: true` with `\n` cola** | `48:15–16; 49:1–27` | **PASS.** Strictly **29** verses flagged `is_poetry: true` (`2 + 27`), every multi-colon verse carrying balanced `\n` line breaks across `OAV`, `OLV`, and `ODV` (`49:18` is a single-line liturgical monocolon). All remaining **179** verses have `is_poetry: false` and **0** stray `\n` characters. |
| **`שְׁאוֹל` (`H7585`) — Charter Lock** | `44:29, 31` | **PASS.** Strictly transliterated **`Sheol`** across all three tiers (completing Genesis’s 4× `שְׁאוֹל`: `37:35; 42:38; 44:29, 31`). **Zero** occurrences of `hell`, `grave`, or `graves` anywhere in `GEN 44–50`. |
| **K/Q #1 (`שילה` / `שִׁילוֹ`)** | `49:10` (tok 11) | **PASS.** Follows Masoretic *Qere* (`H7886`: `until he comes to whom [it belongs] [Heb. Šîlōh; Ketiv šylh]` in `OAV`; `until he comes to whom it belongs` in `OLV`; `until the one comes to whom it belongs` in `ODV`). All four philological readings (`שֶׁלּוֹ`, `שַׁי לוֹ`, geographic *Shiloh*, personal title *Shiloh*), `Ezek 21:32`, Swete LXX `τὰ ἀποκείμενα αὐτῷ` + `προσδοκία ἐθνῶν`, and non-biblical `4Q252` col. V documented. |
| **K/Q #2 & #3 (`עירה`/`עִירוֹ`, `סותה`/`סוּתוֹ`)** | `49:11` (toks 3, 12) | **PASS.** Both follow *Qere* (`his donkey-colt` / `his foal`, `his vesture [robe]` / `his mantle` / `his outer robe`), noting both archaic `-h` *Ketiv* forms and the triple `-h` cluster across `49:10–11`. |
| **`70` vs. `75` variant & `Exod 1:5` DSS** | `46:20, 22, 27` | **PASS (after surgical fixes to `46:21, 22, 27` notes).** Primary tiers follow MT `70` (`46:22` `14`, `46:26` `66`, `46:27` `2` & `70`). Early Hebrew `75` is cited **strictly at parallel `Exod 1:5`** in `4QExodᵇ` (`4Q13`) and `4QGen-Exodᵃ` (`4Q1`), with explicit lacuna statement that `GEN 46:27` is **not** extant in Qumran or Masada manuscripts. **Fixed** arithmetic slip in `46:21`/`46:22` notes (see §5). |
| **Swete LXX `47:5–6` transposition** | `47:5–6` | **PASS.** Follows MT order; notes explicitly that Swete LXX transposes MT `47:6b` upward into `47:5a` (NOT an omission!). |
| **MT *cities* vs. SP/LXX *enslaved*** | `47:21` | **PASS.** Follows MT `הֶעֱבִיר אֹתוֹ לֶעָרִים` (*transferred/removed/relocated them to the cities*) across all three tiers; documents SP `העביד אתו לעבדים` and Swete LXX `κατεδουλώσατο αὐτῷ εἰς παῖδας` (`ר`↔`ד` interchange). |
| **MT *bed* vs. LXX/`HEB 11:21` *staff*** | `47:31` | **PASS.** Follows MT `הַמִּטָּה` (*head of the/his bed*) across all three tiers; documents Swete LXX `ἐπὶ τὸ ἄκρον τῆς ῥάβδου αὐτοῦ` (`הַמַּטֶּה`) and `Heb 11:21`. |
| **`48:14` `שִׂכֵּל` (Piel crux)** | `48:14` | **PASS.** Overrides OSHB *be prudent*; renders `he crossed his hands [or: guided his hands knowingly]` (`OAV`), `crossing his hands` (`OLV`), `deliberately crossing his hands` (`ODV`); cites Swete LXX `ἐναλλὰξ τὰς χεῖρας`. |
| **`48:19` `מִמֶּנּוּ` comparative 3ms** | `48:19` (tok 18) | **PASS.** Overrides OSHB `HR/Sp1cp` (`from us`) mis-tag; renders `greater than he` (`OAV`/`OLV`), `surpass him in greatness` (`ODV`), matching Swete LXX `μείζων αὐτοῦ ἔσται`. |
| **`48:22` `שְׁכֶם אַחַד`** | `48:22` | **PASS.** Renders `one mountain-slope [ridge / Heb. šĕkem, pun on Shechem]` (`OAV`), `one mountain slope` (`OLV`), `one extra portion—the ridge of Shechem` (`ODV`); documents Swete LXX `σίκιμα ἐξαίρετον`, `Josh 24:32`, and the Amorite sword/bow crux. |
| **`49:1–27` tribal cruxes & wordplays** | `49:1–27` | **PASS.** `49:3–4` `יֶתֶר`/`אַל־תּוֹתַר` (`preeminence`/`surpassing`/`foremost`) + 2→3ms shift; `49:5` `מְכֵרֹתֵיהֶם` *swords* + 3 views; `49:6` `כְּבֹדִי` vs. LXX `τὰ ἥπατά μου`; `49:7` SP `אדיר`; `49:8` `יְהוּדָה`/`יוֹדוּךָ`; `49:10` `שִׁילוֹ`; `49:14` `חֲמֹר גָּרֶם` + `הַמִּשְׁפְּתָיִם` *sheepfolds* (with *saddlebags* in `OAV`); `49:16` `דָּן יָדִין`; `49:19` quadruple `g-d` pun (`raiding-band … raid … raid`) + `עֲקֵבָם`/`אָשֵׁר` note; `49:21` MT *doe let loose / words of beauty* vs. LXX *spreading terebinth*; `49:22–26` `בֵּן פֹּרָת`, `עֲלֵי־עָיִן` (*spring*), `אֲבִיר יַעֲקֹב`, `מִשָּׁם רֹעֶה אֶבֶן יִשְׂרָאֵל`, `שַׁדַּי`/`שָׁדַיִם`, `הוֹרַי` vs. SP/LXX `הַרְרֵי עַד` (`Deut 33:15`), `נְזִיר אֶחָיו`; `49:27` `עַד` (*prey*) & `יְחַלֵּק` (*divides*). |
| **`50:20` double `חָשַׁב` (`15:6` echo)** | `50:20` | **PASS.** Identical verb preserved in both clauses (`OAV`: `reckoned [planned] … reckoned [planned]`; `OLV`: `intended … intended`; `ODV`: `planned … planned`); `exegetical_note` ties `חָשַׁב` (`H2803`) back to `GEN 15:6` and notes feminine object suffix `-āh` referring back to `רָעָה` (*the evil*). |
| **`50:24–25` `פָּקֹד יִפְקֹד`** | `50:24–25` | **PASS.** Both emphatic infinitive absolutes preserved (`OAV`: `visiting, will surely visit`; `OLV`: `will surely visit`; `ODV`: `will surely come to your aid`). |
| **`50:26` `אָרוֹן` & `4QpaleoGen-Exodˡ`** | `50:26` | **PASS.** Renders `coffin [sarcophagus]` (`OAV`), `coffin` (`OLV`), `sarcophagus` (`ODV`); links `אָרוֹן` (`H727`) to the Ark of the Covenant and notes `4Q11` bridging into Exodus 1. |

---

## 3. Homograph Overrides, Pausal Suffixes & Infinitive Absolutes

- **Pausal 2ms `Sp2fs` Mis-Tags (Both Verified):**
  - **`45:10`** token 15 `לָךְ` (`HR/Sp2fs` in OSHB) — masculine singular *to you* (Jacob). **PASS.**
  - **`45:11`** token 15 `לָךְ` (`HR/Sp2fs` in OSHB) — masculine singular *to you* (Jacob). **PASS.**
- **Critical Homograph / Gloss Overrides Checked Across All 208 Verses (`0` leaks):**
  - **`46:2` `מַרְאָה` (`H4759a`)** = `visions` (**0** *mirror*). **PASS.**
  - **`46:17` `שֶׂרַח` (`H8294`)** = `Serah` (**0** *Sarah* for Asher’s daughter). **PASS.**
  - **`46:28` `לְהוֹרֹת` (`H3384b`)** = `to direct / show the way` (**0** *shoot with arrows*). **PASS.**
  - **`47:4` `לָגוּר` (`H1481a`)** = `to sojourn` (**0** *dread*). **PASS.**
  - **`47:29` `חֶסֶד` (`H2617a`)** = `loyal-kindness [steadfast-love]` / `steadfast love` / `loyal kindness` (**0** *shame*). **PASS.**
  - **`48:15; 49:24` `רֹעֶה` (`H7462`)** = `shepherd` (**0** *binding-house*). **PASS.**
  - **`48:16` `הַגֹּאֵל` (`H1350`)** = `who redeems [has redeemed] / rescued` (**0** noun *redemption*). **PASS.**
  - **`49:3` `כֹּחִי` (`H3581a`)** = `my strength` (**0** *chameleon*). **PASS.**
  - **`49:7, 27` `חָלַק` (`H2505b`)** = `divide / split` (**0** *be smooth*). **PASS.**
  - **`49:8` `יוֹדוּךָ` (`H3034b`)** = `praise` (**0** *throw/cast*). **PASS.**
  - **`49:22` `עָיִן` (`H5869b`)** = `spring` (sole valid `spring` use in `GEN 37–50`). **PASS.**
  - **`49:26` `הוֹרַי` (`H2029`)** = `my progenitors [ancestors]` (**0** *conceive*). **PASS.**
  - **`49:32` `מִקְנֵה` (`H4735`)** = `purchase / purchased` (**0** *cattle*). **PASS.**
  - **`50:11` `אָבֵל מִצְרַיִם` (`H67`)** = `Abel-mizraim` (**0** *meadow* leaked into `OLV`/`ODV`). **PASS.**
  - All `H1004a` (*house*), `H2416` (*life/alive*), `H2490c` (`44:12` *began*), `H3423` (`45:11` Niphal *become destitute*), `H3667a` (*Canaan*), `H5401a` (`45:15; 48:10; 50:1` *kiss*), `H5800a` (*leave*), `H5971a` (*people/peoples*), `H6087a` (`45:5` *distressed*), `H7218` (*head*) vs. `H7220` (`46:21` *Rosh*), `H7227a` (*enough / numerous / many*), `H7356` (`49:25` *womb*), and `H176` (`44:8, 19` *or*) verified clean.
- **Note on `49:33` `OAV`:** `gathered to his people [kinsfolk]` harmonizes with `GEN 35:29` `OAV` (`people [kinsfolk]`), while `OLV` keeps `his people` and `ODV` renders `his ancestors` (consistent with `25:8, 17; 35:29; 49:29`).
- **Infinitive Absolutes (All 7 Checked):** `44:5, 15, 28; 46:4; 50:15, 24, 25` — all faithfully reflected in `OAV` and idiomatically rendered in `OLV`/`ODV`.
- **Token-Index Verification:** Every single `Token N` citation inside `exegetical_note` across `ch_44..ch_50` (including `45:10–11` tok 15, `47:16` tok 7, `49:3, 7, 8, 9, 10, 11, 12, 13, 14, 16, 22, 24, 25, 26, 27, 29, 30, 32`, `50:5` toks 14 & 21) verified exact 1-based match against `data/ot/GEN/ch_{44..50}.json`.
- **Missing Proper Names (`HNp`) in `OAV`:** `0`.

---

## 4. Verified DSS/Masada Scroll Bounds & Swete LXX Verification

### 4.1 Qumran & Masada Scroll Bounds Audit (66 Verses Mentioning Scrolls)
- **Zero** banned or lacunose biblical manuscripts cited anywhere in `GEN 44–50`.
- **Verified extant biblical witnesses only:**
  - **`4QGen-Exodᵃ` (`4Q1`):** `45:23; 47:13–14; 48:2–4, 15–22; 49:1–4, 6` (plus parallel **`Exod 1:5`** `[שבעים] וחמש` cited strictly at `46:27` as an Exodus parallel).
  - **`4QGenʲ` (`4Q9`):** `45:14–22, 26–28`.
  - **`4QGenᶠ` (`4Q6`):** `48:1–11`.
  - **`4QGenᵉ` (`4Q5`):** `49:6–8` (explicitly states `4QGenᵉ` begins at v. 6 and ends at v. 8).
  - **`4QGenⁿ` (`4Q576`):** `50:3`.
  - **`4QpaleoGen-Exodˡ` (`4Q11`):** `50:26`.
  - **`MasGen` (`Mas 1`, non-Qumran):** `46:7–11` (explicitly distinguished from Qumran Cave 1–11 scrolls and explicitly lacunose at `46:27`).
  - **`4QExodᵇ` (`4Q13`):** Cited **strictly** as a parallel **`Exod 1:5`** witness at `46:27`.
- **Strict lacuna compliance:** Explicitly states **zero** biblical DSS survive in **`GEN 44`**, **`GEN 46:27`**, and **`GEN 49:9–33`** (`49:5` explicitly notes `4QGen-Exodᵃ` skips v. 4→6 and `4QGenᵉ` begins at v. 6).
- **Non-biblical witnesses (`4Q364` & `4Q252`):** **100% (23/23 mentions)** explicitly labeled **non-biblical** (*Reworked Pentateuch* / *Commentary on Genesis A*).

### 4.2 Swete LXX Greek Verification
All **336** Greek fragments across `ch_44..ch_50` `exegetical_note`s were checked directly against `data/ot/GEN/ch_{44..50}.json` (`lxx_text`):
- **322** matched verbatim in the exact same verse.
- **14** non-exact substring hits were manually verified — ALL valid (ellipsis-joined quotes in `47:5, 9, 22; 48:2`; comma-separated name lists omitting `καί` in `46:16, 21`; cross-verse references `46:21`→`46:22` `δέκα ὀκτώ`, `46:32`→`46:34`, `49:19`→`49:20` `Ἀσήρ`; lexical/NT parallels `48:19` `Rom 11:25`, `49:5` `μάχαιρα`, `49:10` Codex C `ᾧ ἀπόκειται`, `50:20` lemma `βουλεύομαι`).
- All **6** explicit LXX omission claims (`45:4; 47:1, 5, 24; 48:6; 50:5`) verified accurate.

---

## 5. Itemized Surgical Edits Applied

| Ref | Field | Before | After | Source / Rationale |
| :--- | :---: | :--- | :--- | :--- |
| **`GEN 46:21`** | `exegetical_note` | `...yielding only nine Benjaminite descendants instead of ten, so that adding the five extra Josephites from v. 20 raises Rachel’s tally in v. 22 from 14 to 18 rather than 19.` | `...still naming ten Benjaminite descendants in total (3 + 6 + 1 = 10; 11 counting Benjamin himself). Combined with the eight Josephites implied by v. 20 (Joseph + 2 sons + 5 added descendants), the list names 19 Rachelite individuals, leaving Swete LXX’s tally of δέκα ὀκτώ (‘eighteen’) in v. 22 one short of the named total.` | Factual/arithmetic correction: Swete LXX `46:21` names `Βάλα, Χόβωρ, Ἀσβήλ` (3) + `Γηρά, Νοεμάν, Ἀγχείς, Ῥώς, Μαμφείν, Ὁφιμίν` (6) + `Ἄραδ` (1) = **10** descendants, NOT 9. |
| **`GEN 46:22`** | `exegetical_note` | `Reflecting its five added Josephite descendants in v. 20 and one fewer Benjaminite in v. 21, Swete LXX reads δέκα ὀκτώ (‘eighteen’) here instead of MT/SP אַרְבָּעָה עָשָׂר (‘fourteen’).` | `Reflecting its five added Josephite descendants in v. 20 (8 including Joseph; plus Benjamin and his 10 named descendants in v. 21 = 19 individuals), Swete LXX reads δέκα ὀκτώ (‘eighteen’) here instead of MT/SP אַרְבָּעָה עָשָׂר (‘fourteen’)—a classic internal LXX arithmetic discrepancy of one (33 + 16 + 18 + 7 = 74, whereas vv. 26–27 give 66 + 9 = 75).` | Propagated arithmetic fix aligning `46:22` accurately with `46:20–21` and `46:26–27`. |
| **`GEN 46:27`** | `exegetical_note` | `Swete LXX reads ψυχαὶ ἐννέα (‘nine persons’ for Joseph’s Egypt-born descendants, expanding from the five added grandchildren/great-grandchildren in v. 20) and totals ἑβδομήκοντα πέντε...` | `Swete LXX reads ψυχαὶ ἐννέα (‘nine persons’—reflecting Joseph’s 2 sons plus the 5 added descendants in v. 20 = 7 Egypt-born descendants, counted alongside Joseph and Jacob as 9 to reconcile 66 + 9 = 75) and totals ἑβδομήκοντα πέντε...` | Clarifies exact arithmetic (`2 + 5 = 7`, plus Joseph and Jacob = `9`, so `66 + 9 = 75`). |
| **`GEN 49:25`** | `exegetical_note` | `...Swete LXX (ὁ θεὸς ὁ ἐμός, standard Genesis LXX rendering of El Shaddai)...` | `...Swete LXX (ὁ θεὸς ὁ ἐμός, standard Genesis LXX rendering of El Shaddai, appearing only once here while omitting ‘of your father’)...` | Aligns precisely with Swete LXX `49:25` (`καὶ ἐβοήθησέν σοι ὁ θεὸς ὁ ἐμός, καὶ εὐλόγησέν σε`), which omits a separate `‘of your father’` title. |

*(Zero edits made to `data/ot/GEN/ch_{44..50}.json`, `glossary_pentateuch.json`, or any `OAV`/`OLV`/`ODV` verse text.)*

---

## 6. Charter v2.0 Hard-Gate Signoff (`GEN 44–50`, 208 Verses)

| Gate | Requirement | Result |
| :--- | :--- | :---: |
| **`is_poetry`** | `true` strictly on `48:15–16; 49:1–27` (29v); `false` on remaining 179v | **PASS (208/208)** |
| **Single brackets `[...]` in `OLV`/`ODV`** | `0` | **PASS (0)** |
| **Straight ASCII quotes (`'` / `"`)** | `0` across all fields | **PASS (0)** |
| **Balanced curly quotes (`“ ”` / `‘ ’`)** | 100% balanced across all 21 chapter-tier streams and all 208 `exegetical_note` entries (all single-quote regex alerts verified as plural possessives or quotes closing after plural nouns) | **PASS (100%)** |
| **Stray markdown italics / `*` in `exegetical_note`** | `0` | **PASS (0)** |
| **`shall` in `ODV`** | `0` | **PASS (0)** |
| **Contractions in `ODV`** | `0` | **PASS (0)** |
| **Archaic diction in `OLV`/`ODV`** | `0` | **PASS (0)** |
| **All-caps `LORD` / `Jehovah` in main text** | `0` | **PASS (0)** |
| **Pericope coverage & IDs** | 19 pericopes covering all 208 verses with 0 gaps/overlaps | **PASS** |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` on `ch_44..ch_50` | **PASS (7/7)** |
