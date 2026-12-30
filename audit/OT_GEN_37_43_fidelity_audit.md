# Wave 4 Pass 2A — Lexical, Grammatical & Text-Critical Fidelity Audit: Genesis 37–43 (`GEN 37–43`)

- **Corpus Audited:** `json/ot/GEN/ch_37.json` – `ch_43.json` (**7 chapters, 22 pericopes, 241 verses**)
- **Primary Source Base:** `data\ot\GEN\ch_37.json` – `ch_43.json` (WLC Hebrew, OSHB `morphhb` CC BY 4.0, Swete LXX 1909–1930)
- **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (83 locked entries), `data/ot/GEN/brief_37_50.md`
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 7 chapters (`ch_37`: 36v; `ch_38`: 30v; `ch_39`: 23v; `ch_40`: 23v; `ch_41`: 57v; `ch_42`: 38v; `ch_43`: 34v)
- **Surgical Edits Applied:** **2** genuine, source-verified micro-fixes (`GEN 41:27` `OLV`, `GEN 43:23` `OLV`)
- **Overall Verdict:** **PASS — CLEAN & HIGH-FIDELITY.** Zero Charter violations, zero homograph leaks, zero lacunose DSS citations, zero Ketiv/Qere errors, zero pausal-gender errors, and zero all-caps `LORD` substitutions.

---

## 1. Divine Name (`H3068` / `H430` / `אֵל שַׁדַּי`) Verification

Every occurrence of the Tetragrammaton (`H3068`), `אֱלֹהִים` (`H430`), `אֵל` (`H410`), and `שַׁדַּי` (`H7706`) in `data/ot/GEN/ch_{37..43}.json` was counted against `OAV`, `OLV`, and `ODV`:

| Chapter | WLC `H3068` | Exact `H3068` Verses | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | All-Caps `LORD` | WLC `H430` | `H410`/`H7706` |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`GEN 37`** | **0×** | *none* | 0× | 0× | 0× | 0× | 0× | — |
| **`GEN 38`** | **3×** | `38:7` (2×), `38:10` (1×) | 3× | 3× | 3× | 0× | 0× | — |
| **`GEN 39`** | **8×** | `39:2` (1×), `39:3` (2×), `39:5` (2×), `39:21` (1×), `39:23` (2×) | 8× | 8× | 8× | 0× | 1× (`39:9`) | — |
| **`GEN 40`** | **0×** | *none* | 0× | 0× | 0× | 0× | 1× (`40:8`) | — |
| **`GEN 41`** | **0×** | *none* | 0× | 0× | 0× | 0× | 9× (`41:16, 25, 28, 32` bis, `38, 39, 51, 52`) | — |
| **`GEN 42`** | **0×** | *none* | 0× | 0× | 0× | 0× | 2× (`42:18, 28`) | — |
| **`GEN 43`** | **0×** | *none* | 0× | 0× | 0× | 0× | 3× (`43:23` bis, `29`) | `43:14` `אֵל שַׁדַּי` (`H410` + `H7706`) |
| **TOTAL** | **11×** | *`38` & `39` only* | **11×** | **11×** | **11×** | **0×** | **16×** | **1× `אֵל שַׁדַּי`** |

- **`43:14` `אֵל שַׁדַּי`:** Locked as `God Almighty [El Shaddai]` (`OAV`) and `God Almighty` (`OLV`/`ODV`), with Swete LXX `ὁ θεός μου` documented in `exegetical_note` (`4th of 5 Genesis occurrences [17:1; 28:3; 35:11; 43:14; 48:3]`).
- **`41:32` `H430` (2×):** Both `OAV` and `OLV` preserve both occurrences (`God ... God`); `ODV` idiomatically pronominalizes the second (`God has firmly decided this matter and will carry it out very soon`).

---

## 2. Locks, *Ketiv/Qere*, *Toledot*, *Puncta Extraordinaria* & `Sheol`

| Item | Verse(s) | Verification Result |
| :--- | :--- | :--- |
| **11th & final *toledot* (`H8435`)** | `37:2` | **PASS.** Harmonized verbatim with `2:4; 6:9; 11:10; 36:1, 9` (`OAV`: *These [are] the generations [account] of Jacob:*; `OLV`: *These are the generations of Jacob.*; `ODV`: *This is the account of the family line of Jacob.*). |
| **WLC *puncta extraordinaria* (`U+05C4`)** | `37:12` | **PASS.** Confirmed actual `U+05C4` twice on `אֶׄתׄ` in `data/ot/GEN/ch_37.json` (`וַיֵּלְכוּ אֶחָיו לִרְעוֹת אֶׄתׄ־צֹאן אֲבִיהֶם בִּשְׁכֶם`). Accurately documented in `exegetical_note`. |
| **`שְׁאוֹל` (`H7585`) — Charter Lock** | `37:35; 42:38` | **PASS.** Strictly transliterated **`Sheol`** across all three tiers (`OAV` `37:35`: *Sheol [the underworld]*). **Zero** occurrences of `hell` or noun `grave` anywhere in `GEN 37–43` (`39:9` `ODV` *"a grave evil"* is adjective *grave* = serious, not a tomb reference). |
| **K/Q #1 (`אסורי` / `אֲסִירֵי`)** | `39:20` | **PASS.** Follows Masoretic *Qere* noun `אֲסִירֵי` (*the king’s prisoners*) in all three tiers; notes *Ketiv* `אסורי` (*bound ones of*) and `בֵּית הַסֹּהַר` in `exegetical_note`. |
| **K/Q #2 (`וישתחו` / `וַיִּשְׁתַּחֲוּוּ`)** | `43:28` | **PASS.** Follows plural Masoretic *Qere* `וַיִּשְׁתַּחֲוּוּ` (*prostrated themselves* / *bowed low*) in all three tiers; notes defective *Ketiv* `וישתחו` and Swete LXX’s pious addition (*Blessed be that man to God!*) in `exegetical_note`. |
| **`צָדְקָה מִמֶּנִּי` (`H6663`)** | `38:26` | **PASS.** `OAV`: *She is more righteous than I [or: in the right against me]*; `OLV`: *She is more righteous than I*; `ODV`: *She is more in the right than I am*. Comparative judicial nuance documented cleanly. |
| **`נָשָׂא רֹאשׁ` triple pun** | `40:13, 19, 20` | **PASS.** All three tiers preserve **`lift up your head`** (`40:13`), **`lift up your head` … `from off you` / `off your body`** (`40:19`), and **`lifted up the head of`** (`40:20`). |
| **`41:40` `יִשַּׁק` (`H5401`)** | `41:40` | **PASS.** `OAV`: *submit [order themselves / or: kiss in homage]*; `OLV`: *order themselves at your command*; `ODV`: *obey your orders*; LXX `ὑπακούσεται` and `H5401a/b` noted. |
| **`41:43` `אַבְרֵךְ` (`H86`)** | `41:43` | **PASS.** `OAV`: *“Bow the knee [Heb. ʾAbrēk]!”*; `OLV`: *“Bow the knee!”*; `ODV`: *“Make way! Bow the knee!”*; `בָּרַךְ`, Egyptian *ỉb-rk*, Akkadian *abarakku*, and Swete LXX noted. |
| **`41:45` Egyptian names** | `41:45` | **PASS.** `Zaphenath-paneah`, `Asenath`, `Potiphera`, `On` transliterated faithfully; Egyptian etymologies (`ḏd-pꜣ-nṯr-ỉw.f-ꜥnḫ`, etc.) and LXX `Ψονθομφανήχ` / `Ἡλίου πόλεως` + LXX omission of closing clause documented. |
| **`41:51–52` Manasseh / Ephraim** | `41:51–52` | **PASS.** `Manasseh` / *made me forget* (`נַשַּׁנִי`) and `Ephraim` / *made me fruitful* (`הִפְרַנִי`) preserved with accurate etymological notes and `H1060` *firstborn* locked. |
| **`41:54` `וַתְּחִלֶּינָה` & LXX contradiction** | `41:54` | **PASS.** `H2490c` *began* (never *defile*); MT *there **was** bread* translated accurately across all three tiers; Swete LXX Codex A contradiction (`οὐκ ἦσαν ἄρτοι`, *no bread*) flagged explicitly. |
| **`43:33` `הַבְּכֹר כִּבְכֹרָתוֹ`** | `43:33` | **PASS.** Locked `H1060` + `H1062` as *the firstborn according to his birthright* across all three tiers. |
| **Other active locks** | `37–43` | **PASS.** `H2492` *dream* (never *healthy*), `H6622`/`H6623` *interpret*/*interpretation* (9× / 5×), `H2617` *steadfast love* (`39:21`) & *loyal kindness* (`40:14`), `H2580` *favor*, `H7965` *peace*/*well-being*, `H4503` *gift*/*present* (4× in ch. 43), `H4941` *former custom* (`40:13`), `H539` *verified* (`42:20`), `H6446` *ornate tunic* (`37:3, 23, 32`; **0** *coat of many colors*), `H4945` *cupbearer* (**0** *butler*), `H572` *grain-bag*/*sack* (15× in chs. 42–44). |

---

## 3. Critical OSHB Homograph & Pausal Suffix Overrides

All flagged OSHB/BDB gloss traps and `Sp2fs` tokens across `ch_37..43` were programmatically audited:

| Trap / Override | Strong’s / Morph | Verse(s) | Automated OSHB Gloss (Rejected) | Verified Translation | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **`הַחֲלוֹם` noun mis-tag** | `H2492` (for `H2472`) | `37:6` (idx=5) | *be healthy; strong* | *this dream* (tag defect noted in `exegetical_note`) | **PASS** |
| **`כּוֹס` (5×)** | `H3563a` | `40:11` (3×), `13`, `21` | ***owl*** (`H3563b`) | ***cup*** (**0** *owl*) | **PASS** |
| **Pausal 2ms `לָךְ` #1** | `HR/Sp2fs` (2ms pause) | `40:14` (idx=7) | 2fs tag | 2ms masculine *with you* (cupbearer); noted accurately with exact token index (`token 7`, matching `token 4` `אִתְּךָ`) | **PASS** |
| **Genuine `Sp2fs` (5×)** | `Sp2fs` | `38:11, 13, 16, 18; 39:9` | 2fs tag | All 5 genuinely address women (Tamar, Potiphar’s wife) | **PASS** |
| **`דַּלּוֹת`** | `H1803` (for `H1800`) | `41:19` | ***hair; thrum*** | ***poor [gaunt] / wretched / gaunt*** (**0** *thrum*) | **PASS** |
| **`שֵׁשׁ`** | `H8336a` | `41:42` | ***alabaster*** (`H8336b`) | ***fine linen*** (**0** *alabaster*) | **PASS** |
| **`צְרוֹר` / `צְרֹרוֹת` (2×)** | `H6872a` | `42:35` | ***Zeror*** (`H6872c`) | ***pouch [bundle] / pouches*** (**0** *Zeror*) | **PASS** |
| **Remaining active traps** | `H1004, H2416, H2490c, H2498, H2603, H2617, H2876, H3651, H3667, H3887, H4057, H5234, H5401, H5470, H5800, H5869, H6030, H6869, H6965, H7218, H7227, H7270, H7356, H7462, H7921, H8163` | `ch_37..43` | Corrupted homograph / proper-name glosses | **0** leaks across all 241 verses (`42:7b` Hithpael `וַיִּתְנַכֵּר` correctly rendered *acted as a stranger*; all 7 Hiphil `נָכַר` rendered *recognize/identify*; `41:5` ODV *healthy* translates `בְּרִיאוֹת`, not `חָלַם`) | **PASS** |

- All 9 infinitive-absolute constructions (`37:8 [2×], 10, 33; 40:15; 41:43, 49; 43:3, 7 [2×], 20`) verified accurately rendered across tiers.
- **0** missing proper names (`HNp`) in `OAV` across all 241 verses.

---

## 4. Verified DSS Bounds & Swete LXX Quote Verification

### 4.1 Qumran / DSS Bounds Audit (248 Scroll Mentions Checked)
- **Zero** banned or lacunose biblical manuscripts (`1Q1`, `2Q1`, `4Q2`, `4Q4`, `4Q6`, `4Q7`, `4Q8`, `4Q10`, `4Q11`, `4Q12`, `4Q576`, `6Q1`, `8Q1`, `Mur 1`, `Sdeir 1`, `MasGen`, `4QExodᵇ`, `4Q252`) are cited anywhere in `GEN 37–43`.
- **Zero** out-of-bounds verse-level extant claims (`bad_dss = 0`):
  - **`4QGen-Exodᵃ` (`4Q1`):** Strictly within `37:5–6, 22–27; 39:11–23; 40:1`.
  - **`4QGenᶜ` (`4Q3`):** Strictly within `40:12–13, 18–20, 23; 41:1–11`.
  - **`4QGenᵉ` (`4Q5`):** Strictly within `37:1–2, 27–30; 40:18–23; 41:1–8, 35–44; 42:17–19; 43:8–14`.
  - **`4QGenʲ` (`4Q9`):** Strictly within `41:15–18, 23–27, 29–36, 38–43; 42:15–22, 38; 43:1–2, 5–8`.
- **`GEN 38` lacuna:** Explicitly states **zero** biblical Qumran or Judean Desert scrolls survive in `GEN 38`.
- **`4Q364` (*`4QReworked Pentateuchᵇ`*):** Explicitly labeled **non-biblical** everywhere cited (`37:7–8` frg. 8b; `38:14–21` frg. 9).

### 4.2 Swete LXX Greek Verification
Every Greek quotation inside `exegetical_note` across all 241 verses was cross-checked directly against `data/ot/GEN/ch_{37..43}.json` (`lxx_text`), including all 10 explicit LXX omission claims (`37:5, 10, 24; 41:5, 11, 23, 44, 45, 56; 43:24`):
- **100% verified accurate.** Every omission claim matches the actual Greek verse in `data/ot/GEN/ch_{37..43}.json`.
- **12 non-exact substring hits** were manually inspected and ALL verified valid (citation-form lemmas such as `πρωτότοκος`/`μάρσιππος`; cross-verse references verified verbatim in `40:8` `διασάφησις`, `40:12/18` `σύγκρισις`, `41:12` `ἀρχιμαγείρου`; omitted postpositive particles `δέ`/`γάρ`; and `41:46`, where the note accurately flags Swete LXX Codex A’s orthographic slip `προσώτου` for `προσώπου`).

---

## 5. Itemized Surgical Edits Applied

Only **2** genuine, source-verified fidelity refinements were needed across all 241 verses:

| Ref | Tier | Before | After | Source / Rationale |
| :--- | :---: | :--- | :--- | :--- |
| **`GEN 41:27`** | `OLV` | `...scorched by the east wind—they are seven years of famine.` | `...scorched by the east wind—they will be seven years of famine.` | Restores MT’s deliberate verb-form shift from nominal present `הֵנָּה` (`are`, first half) to Qal Yiqtol **`יִהְיוּ`** (`will be`, second half), aligning `OLV` with `OAV` (`they will be`) and `ODV` (`there will be`). |
| **`GEN 43:23`** | `OLV` | `Your God, the God of your father, has placed hidden treasure in your sacks;` | `Your God and the God of your father has placed hidden treasure in your sacks;` | Restores MT’s explicit coordination `אֱלֹהֵיכֶם וֵאלֹהֵי אֲבִיכֶם` (`Your God and the God of your father`, matching Swete LXX `ὁ θεὸς ὑμῶν καὶ ὁ θεὸς τῶν πατέρων ὑμῶν`, `OAV`, `ODV`, and `43:23`’s own `exegetical_note`). |

*(No edits made to `data/ot/GEN/ch_{37..43}.json` or `glossary_pentateuch.json`. `auditor_model` metadata left for Wave 4 5-pass consolidation.)*

---

## 6. Charter v2.0 Hard-Gate Signoff (`GEN 37–43`, 241 Verses)

| Gate | Requirement | Result |
| :--- | :--- | :---: |
| **`is_poetry`** | `false` on all 241 verses | **PASS (241/241)** |
| **Single brackets `[...]` in `OLV`/`ODV`** | `0` | **PASS (0)** |
| **Straight ASCII quotes (`'` / `"`)** | `0` across all fields | **PASS (0)** |
| **Balanced curly quotes (`“ ”` / `‘ ’`)** | 100% balanced (chapter/speech-level for multi-verse speeches; per-note for `exegetical_note`; 2 apparent hits in `37:9` `v. 5’s` and `43:32` `46:34’s` verified as digit possessives) | **PASS (100%)** |
| **Stray markdown italics / `*` in `exegetical_note`** | `0` | **PASS (0)** |
| **`shall` in `ODV`** | `0` | **PASS (0)** |
| **Contractions in `ODV`** | `0` | **PASS (0)** |
| **Archaic diction (`thee`/`thou`/`thy`/`hath`/`verily`/`peradventure`)** | `0` in `OLV` and `ODV` | **PASS (0)** |
| **All-caps `LORD` / `Jehovah` in main text** | `0` | **PASS (0)** |
| **Pericope coverage & IDs** | 22 pericopes covering all 241 verses with 0 gaps/overlaps | **PASS** |
| **`export_bible.audit_ot_chapter`** | `0 errors, 0 warnings` on `ch_37..ch_43` | **PASS (7/7)** |
