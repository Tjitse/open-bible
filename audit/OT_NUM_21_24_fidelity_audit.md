# Pass 2A — Fidelity, Source-Text & Glossary Audit: Numbers 21–24

- **Scope:** `NUM 21–24` (`ch_21.json`–`ch_24.json`, 4 chapters, **131 verses**, **1,819 WLC/OSHB tokens**, **36 poetic verses**)
- **Governance:** `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/NUM/brief_13_24.md` (§§2–4, 5.7, 5.8, 6, 7)
- **`auditor_model`:** Kept `""` across all 4 chapters (stamped at Pass 3 only)
- **Automated Gate Status (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** across all 4 chapters (post-edit)
- **Surgical Edits Applied:** **6 replacements** across **5 verses** in 3 files (`ch_21.json`: 1, `ch_22.json`: 0, `ch_23.json`: 2, `ch_24.json`: 3)

---

## 1. Per-Chapter Quantitative Audit Summary

| Chapter | Verses | WLC Tokens | `H3068` (Src / OAV / OLV / ODV) | `H430` | `H410` | `H5945` | `H7706` | K/Q Pairs | Poetic vv (OAV=OLV=ODV) | `auditor_model` | `export_bible` Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NUM 21`** | 35 | 472 | **9 / 9 / 9 / 9** | 1 (`21:5`) | 0 | 0 | 0 | 1 (`21:32`) | **8** (`14–15, 17–18, 27–30`) | `""` | **0 err, 0 warn** |
| **`NUM 22`** | 41 | 652 | **16 / 16 / 16 / 16** | 7 (`9,10,12,18,20,22,38`) | 0 | 0 | 0 | 0 | **0** | `""` | **0 err, 0 warn** |
| **`NUM 23`** | 30 | 389 | **8 / 8 / 8 / 8** | 3 (`4,21,27`) | 4 (`8,19,22,23`) | 0 | 0 | 1 (`23:13`) | **11** (`7–10, 18–24`) | `""` | **0 err, 0 warn** |
| **`NUM 24`** | 25 | 306 | **5 / 5 / 5 / 5** | 1 (`24:2`) | 4 (`4,8,16,23`) | 1 (`24:16`) | 2 (`4,16`) | 0 | **17** (`3–9, 15–24`) | `""` | **0 err, 0 warn** |
| **TOTAL** | **131** | **1,819** | **38 / 38 / 38 / 38** | **12** | **8** | **1** | **2** | **2** | **36** | `""` | **0 err, 0 warn** |

- **Zero** `H3069` (`יְהוִה`), `H3050` (`יָהּ`), `H136` (`אֲדֹנָי`), or all-caps `LORD` across all tiers.
- **Zero** straight ASCII quotes (`'`/`"`), **100% balanced curly quotes** (`“...”`/`‘...’`) per chapter across all tiers and notes, **zero** single brackets `[...]` in `OLV`/`ODV`, **zero** stray markdown `*...*`/`_`, **zero** contractions or `\bshall\b` in `ODV`, **zero** doubled adjacent words, **all ratios within `0.85–4.2`**.
- **Exact `is_paragraph_start` parity** with WLC: ch. 21 (`1, 4, 17, 21`), ch. 22 (`1, 2`), ch. 23 (`1`), ch. 24 (`1`).
- **Exact `Qere Perpetuum` `הִוא` verification:** `21:16#3`, `21:26#7`, `22:4#23`.
- **Exact `Token N` & Swete LXX Greek quote verification:** 0 `Token N` index mismatches; all Swete LXX quotes match `data/ot/NUM/ch_21..24.json` verbatim (including `22:22–27, 32, 35` `τοῦ θεοῦ` vs. `22:31, 34` `Κυρίου`, `21:30` `πῦρ ἐπὶ Μωάβ`, `24:7` `Γώγ`, `24:17` `ἄνθρωπος`, `24:23` `Ὢγ`, `24:24` `Ἐβραίους`).
- **Exact `H3605` (`כֹּל`) & `H3808` (`לֹא`) parity** in `OAV`: 0 omissions.
- **Exact OSHB gloss-trap & stem verification:** All gloss claims and stem designations verified directly against source JSON tokens.

---

## 2. Itemized Surgical Edits Applied (6 Replacements / 5 Verses)

| # | Ref | Field | Before | After | Source / Fidelity Rationale |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **`NUM 21:14`** | `analytical` (`OAV`) | `“[And] Waheb in Suphah,` | `“Waheb in Suphah,` | MT `אֶת־וָהֵב בְּסוּפָה` has no prefixed `וְ` (`ו` is the first root consonant of `וָהֵב`); only untranslated accusative marker `אֶת־` precedes it. Removes spurious supplied conjunction `[And]`. |
| 2 | **`NUM 23:28`** | `literary` (`OLV`) | `which overlooks the wasteland of Jeshimon.` | `which overlooks the wasteland.` | Eliminates tautology (`יְשִׁימֹן` `H3452` itself means *wasteland*) and harmonizes verbatim with `NUM 21:20` `OLV` for identical Hebrew `עַל־פְּנֵי הַיְשִׁימֹן`. |
| 3 | **`NUM 23:29`** | `exegetical_note` | `Swete LXX swaps ἐνταῦθα for ὧδε ‘here’` | `Swete LXX replaces ἐνταῦθα of 23:1 with ὧδε ‘here’` | Removes directional ambiguity: Swete LXX `23:1` reads `ἐνταῦθα`, while `23:29` reads `ὧδε`. |
| 4 | **`NUM 24:8`** | `analytical` (`OAV`) | `and [with] his arrows he shall pierce [shatter].` | `and [with] his arrows he shall pierce [or: his arrows he shall shatter].` | Aligns `OAV` brackets with the direct-object reading discussed in the `exegetical_note`. Ratio remains `3.15` (`41w / 13t`, safe within `0.85–4.2`). |
| 5 | **`NUM 24:8`** | `exegetical_note` | `or as direct object (‘their arrows he shall shatter,’ referring to broken enemy weapons, noted in OAV brackets).` | `or as direct object (‘his [i.e., the foe’s] arrows he shall shatter,’ taking the 3ms suffix collectively for the adversary and referring to broken enemy weapons, noted in OAV brackets).` | Corrects false apparatus claim (previously `OAV` bracketed only `[shatter]`) and accurately reflects MT’s **3ms** suffix `חִצָּיו` (*his arrows*), not 3mp (`חִצֵּיהֶם`). |
| 6 | **`NUM 24:19`** | `dynamic` (`ODV`) | `A ruler will come from Jacob` | `One from Jacob will rule` | Preserves locked Pentateuch glossary verb **`H7287` `רָדָה`** (*rule*) directly as an active verb (`12w / 5t`, ratio `2.40`, 2 poetic lines preserved). |

---

## 3. Hard-Lock & Crux Verification Matrix

### 3.1 Poetry Hard Lock (`36` Verses — 100% `OAV = OLV = ODV` Parity)
- **Ch. 21 (`8` vv):** `21:14` (3), `21:15` (3), `21:17` (3), `21:18` (4), `21:27` (3), `21:28` (4), `21:29` (4), `21:30` (3) — **PASS**.
- **Ch. 22 (`0` vv):** All 41 verses `is_poetry: false` with 0 newlines — **PASS**.
- **Ch. 23 (`11` vv):** `23:7` (5), `23:8` (2), `23:9` (4), `23:10` (4), `23:18` (3), `23:19` (4), `23:20` (2), `23:21` (4), `23:22` (2), `23:23` (4), `23:24` (4) — **PASS**.
- **Ch. 24 (`17` vv):** `24:3` (3), `24:4` (3), `24:5` (2), `24:6` (4), `24:7` (4), `24:8` (5), `24:9` (4), `24:15` (3), `24:16` (4), `24:17` (6), `24:18` (3), `24:19` (2), `24:20` (3), `24:21` (3), `24:22` (2), `24:23` (2), `24:24` (3) — **PASS**.
- All poetic verses satisfy `>= 2` lines and match `brief_13_24.md` §2.4 exactly.

### 3.2 Ketiv / Qere Verification
- **`21:32`:** *Ketiv* `ויירש` / *Qere* **`וַיּוֹרֶשׁ`** — Primary tiers follow *Qere* (`dispossessed` / `drove out`); *Ketiv*/*Qere* documented in `exegetical_note` — **PASS**.
- **`23:13`:** *Ketiv* `לך` / *Qere* **`לְכָה`** — Primary tiers follow *Qere* (`Come [now]`); *Ketiv*/*Qere* documented in `exegetical_note` — **PASS**.

### 3.3 Key Cruces, Homographs & Morphological Mis-Tags
- **`21:1`:** `Atharim` locked (with *way of the spies* note); `מִמֶּנּוּ` (`21:1#15`, mis-tagged `Sp1cp`) correctly rendered 3ms (`from it` / `some of them`), NOT *from us* — **PASS**.
- **`21:3`:** `Hormah` locked (overriding `asylum`); `21:4–9`: `שָׂרָף` = `fiery serpent(s)` (0 `seraphim`), `נָחָשׁ` = `serpent`, `נְחַשׁ נְחֹשֶׁת` paronomasia & `John 3:14` noted — **PASS**.
- **`21:7#10` `וָבָךְ`, `22:9#9` `עִמָּךְ`, `22:37#10` `לָךְ`, `23:3#16` `לָךְ`:** All 4 pausal 2ms tokens mis-tagged `Sp2fs` translated masculine 2ms and flagged in notes — **PASS**.
- **`21:14–15`:** Wars of Yahweh / `Waheb in Suphah` (`[And]` removed in `OAV`!) / `אֶשֶׁד` slope — **PASS**.
- **`21:17–18`:** `עֱנוּ־לָהּ` = `sing to it` (NOT `dwell`); `21:18` `CD VI, 3–10` non-biblical citation & LXX `ἀπὸ φρέατος` noted — **PASS**.
- **`21:30`:** Dotted *resh* `אֲשֶׁרׄ` (`punctum extraordinarium`, U+05C4), SP `אש`, Swete LXX `πῦρ` (`ἐπὶ Μωάβ`), `וַנִּירָם`/`נִינָם`, `וַנַּשִּׁים`/`נָשִׁים` all accurately documented — **PASS**.
- **`22:3`:** `גּוּר` III *dread*; **`22:5`:** Deir Alla plaster inscription (`בלעם בר בער אש חזה אלהן`); **`22:8`:** `לוּן` I *spend the night / lodge*; **`22:22, 32`:** `שָׂטָן` lowercase **`adversary`** (**0 `Satan`**!); **`22:26`:** `צַר` II *narrow*; **`22:29#13`:** genuine `Sp2fs` `הֲרַגְתִּיךְ` + `הִתְעַלַּלְתְּ` *made a fool of me* — **PASS**.
- **`23:19`:** *God is not a man*; **`23:22, 24:8`:** `רְאֵם` = **`wild ox`** (**0 `unicorn`**!); **`23:23`:** `נַחַשׁ` / `קֶסֶם` + *What has God wrought!* — **PASS**.
- **`24:3, 15`:** `שְׁתֻם הָעָיִן` (*whose eye is opened* + closed-eye trance noted); **`24:4, 16`:** `אֵל`, `עֶלְיוֹן` (`Most High`), `שַׁדַּי` (`Almighty`); **`24:5–6`:** tents/aloes pun & *Ma Tovu* — **PASS**.
- **`24:7`:** MT `Agag` in main tiers + SP `מגוג` / Swete LXX `Γώγ` + messianic `24:7a` + **strict `4Q27` lacuna disclosure** (attests NEITHER `Agag` NOR `Gog`) — **PASS**.
- **`24:9` Harmonization with Genesis:**
  - vs. `GEN 49:9` (`כָּרַע רָבַץ כְּאַרְיֵה וּכְלָבִיא מִי יְקִימֶנּוּ`): `OAV` matches `He stooped, he [lay-down vs. crouched] like a lion,\nand like a lioness—who will rouse him?`; `OLV` matches `He crouches, he [lies down vs. stretches out] like a lion,\nand like a fierce lioness—who dares rouse him?`; `ODV` accurately captures `שָׁכַב` (`crouches and lies down like a mighty lion,\nand like a lioness—who would dare disturb him?`).
  - vs. `GEN 12:3; 27:29` (`מְבָרֲכֶיךָ בָרוּךְ וְאֹרְרֶיךָ אָרוּר`): Order properly matches `NUM 24:9` MT (bless first, curse second, inverting `27:29`), matching `OAV` (`Those blessing you [be] blessed,\nand those cursing you [be] cursed!”`), `OLV` (`Blessed be those who bless you,\nand cursed be those who curse you!”`), and `ODV` (`May everyone/anyone who blesses you be blessed,\nand may everyone/anyone who curses you be cursed!”`) — **PASS**.
- **`24:17`:** Star & Scepter; `4Q175` (line 13: `וקרקר`) vs. SP/`Jer 48:45` (`קדקד`, `Jer 48:45` verified against `data/ot/JER/ch_48.json`: `וַתֹּאכַל פְּאַת מוֹאָב וְקָדְקֹד בְּנֵי שָׁאוֹן`); `CD VII, 18–20` & `1QM XI, 6–7` strictly labeled as non-biblical Qumran quotations — **PASS**.
- **`24:19`:** `רָדָה` (*have dominion / rule* — tightened in `ODV`); **`24:22`:** `בָּעַר` (*consume / laid waste*, NOT *brutish*); **`24:23`:** Swete LXX `Og` (`καὶ ἰδὼν τὸν Ὢγ`); **`24:24`:** `צִים` *ships* / `Kittim` / `עָנָה` II *afflict* (NOT *be occupied*) / LXX `Ἐβραίους` — **PASS**.

### 3.4 Strict Anti-Lacuna Qumran Scroll Bounds Check (`brief_13_24.md` §6.1)
- **`4QNumᵇ` (`4Q27`, DJD XII):** Cited as extant **ONLY** at `21:1–2, 12–13, 20–21; 22:5–21, 31–34, 37–38, 41; 23:1–4, 13–15, 21–22, 27–30; 24:1–10` (with king’s name in **`24:7`** explicitly flagged as **lacunose** on Frag. 24 ii / Col. XVII!) — **PASS**.
- **`4QLev-Numᵃ` (`4Q23`, DJD XII):** Cited as extant **ONLY** at `22:5–6, 22–24` — **PASS**.
- **Non-biblical quotations:** `CD VI, 3–10` (`21:18`), `4Q175` lines 9–13 (`24:15–17`), `CD VII, 18–20` & `1QM XI, 6–7` (`24:17`), `1QpHab`/`1QM` (`24:24`) — all clearly distinguished from biblical scrolls — **PASS**.
- **Excluded scrolls (`4Q121`/`4QLXXNum`, `1Q3`, `2Q6–2Q9`, `Mur1`, `5/6Hev1a`, `XHev/Se2`):** **0 citations** anywhere in `NUM 21–24` — **PASS**.

---

## 4. Scope & Non-Interference Confirmation
- Modified files: `translations/ot/NUM/ch_21.json`, `translations/ot/NUM/ch_23.json`, `translations/ot/NUM/ch_24.json` (plus this report).
- Untouched: `translations/ot/NUM/ch_22.json`, `data/ot/glossary_pentateuch.json`, `data/ot/`, `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `DEU/`.
