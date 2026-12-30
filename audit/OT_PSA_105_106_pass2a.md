# Pass 2A Fidelity & Apparatus Audit — Psalms (`PSA`) Batch B19: Chapters 105–106 (Closing Batch of Book IV!)

- **Scope:** `PSA 105–106` (`2` chapters, `93` MT verses, `625` WLC tokens; twin historical psalms closing Book IV — covenant-faithfulness recital `105` [`45` vv, `294` tok] & penitential-rebellion recital + Book IV closing doxology `106` [`48` vv, `331` tok])
- **Governance:** `CHARTER.md` v2.0 & `data\ot\PSA\brief_PSA.md` (§1, §2, §4–§7)
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on both chapters** (`ch_105.json`, `ch_106.json`; Pass 2A only — awaiting Pass 2B / Pass 3)
- **Primary Sources Verified:**
  - **MT / WLC:** `data/ot/PSA/ch_105..106.json` & `sources/morphhb/wlc/Ps.xml` (all `7` `x-paseq` markers, `3` Ketiv/Qere pairs, `1` `exegesis` note at `106:1`, `2` `n="c"` accent variance notes at `105:2; 106:39`, `1` `n="1"` note at `105:28`, all divine-name tallies, and `1Chr.xml` / `Exod.xml` / `Lev.xml` / `Num.xml` / `Deut.xml` / `1Kgs.xml` / `Dan.xml` cross-references)
  - **Swete LXX (1909–1930, `Psa 104–105`):** Direct lookup from `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`MT 105–106` → **`Swete 104–105`**, `(ch - 1, v)` — **zero reliance** on corrupted `data/ot/PSA/ch_*.json` `lxx_text`!), plus `Swete 106:1` check for `Ἁλληλουιά` migration
  - **BDB (1906) & Strong’s (1894):** `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral verification on all `48` distinct homonym/lemma citations) & `HebrewStrong.xml`
  - **WLC Frequency Audit:** All `39` canonical OT XML files in `sources/morphhb/wlc/*.xml` (excluding `x-ketiv` tokens and `VerseMap.xml` to avoid K/Q double counts)
  - **NT Citations:** `sources/SR/SR.tsv` (`Luke 1:72–73`, `Acts 7:10`, `Acts 7:41`, `Rom 1:23`, `Rom 4:3`, `1 Cor 10:6, 8, 20`)
  - **DSS Bounds:** Zero unverified Qumran/DSS fragment ink claims present in either chapter

---

## 1. Summary Verdict & Batch B19 Hard Locks

| Gate / Hard Lock | Expected (`brief_PSA.md`) | Verified Value | Status |
|---|---|---|---|
| Chapters / Verses / WLC Tokens | `2` / `93` / `625` | `2` (`45 + 48`) / `93` / `625` (`294 + 331`) | **PASS** |
| **`H3068` (`יְהֹוָה`)** | **`14`** (`OAV`: `14 YHWH`, `OLV/ODV`: `14 Yahweh`, `0` `LORD`) | `105`: `5` (`1, 3, 4, 7, 19`); `106`: `9` (`1, 2, 4, 16, 25, 34, 40, 47, 48`) = **`14`**; `0` all-caps `LORD` | **PASS** |
| **`H3069`** | `0` | `0` | **PASS** |
| **`H3050` (*Yah*)** | **`3`** (`105:45; 106:1; 106:48` `הַלְלוּ־יָהּ`) | `OAV`/`OLV`: **`Praise Yah!`** (`3/3`); `ODV`: **`Hallelujah!`** (`3/3`) | **PASS** |
| `Sheol` / `Selah` | `0` / `0` | `0` / `0` | **PASS** |
| **Prose vs. Poetry** | `0` prose / **`93` poetry** (`MT = EV`, Cat C untitled) | `0` prose / **`93` poetry** (`l_oav == l_olv == l_odv >= 2` exact parity on all `93` vv) | **PASS** |
| **Ketiv / Qere (`3/3`)** | `105:18` (`רגליו`/`רַגְלוֹ`), `105:28` (`דברוו`/`דְּבָרוֹ`), `106:45` (`חסדו`/`חֲסָדָיו`) | **`3/3`** — *Qere* in all main tiers (`his foot`, `his word`/`command`, `his acts of steadfast love`); both K & Q verbatim in `exegetical_note` | **PASS** |
| **`106:1` `exegesis` Note (`Ps.xml`)** | Sole `type="exegesis"` note in all of `Ps.xml` | Verified (`[('Ps.106.1', 'A single word in the text has been divided for exegesis.')]`); documented accurately in `106:1` `exegetical_note` | **PASS** |
| **False `HTa` (`106:40.2`)** | `אַף` = masculine noun `H639` *anger* | Verified (`וַיִּחַר־אַף יְהוָה` → `anger` ×3 tiers); mis-tag explicitly corrected in `exegetical_note` | **PASS** |
| **Book IV Closing Doxology (`106:48`)** | Mirror `41:14`, `72:18–19`, `89:53` | 4-line liturgical strophe closing Book IV with `Praise Yah!` / `Hallelujah!` inclusio with `106:1` | **PASS** |
| **`x-paseq` Apparatus (`Ps.xml`)** | `7` tokens across `7` vv (`105:3, 45; 106:1, 5, 7, 47, 48`) | **Enriched from `3/7` to `7/7` exact preceding words verified against `Ps.xml`** | **PASS (Edited)** |
| **BDB Roman-Numeral Homonyms** | Match `BrownDriverBriggs.xml` `mod=` | **`2` genuine errors fixed (`106:1; 106:47`: `יָדָה II` → `יָדָה`); all `48` other citations exact** | **PASS (Edited)** |
| **WLC Frequency & Cross-Refs** | Exact OT/NT texts & non-K/Q counts | **Fixed `106:43` (`H4355` vs. `H4134` in `Lev 25`!), `105:5`, `105:15`, and `106:6` (`1 Kgs 8:47`)** | **PASS (Edited)** |
| **Swete Greek (`Psa 104–105`)** | `100%` NFC, `0` bare OXIA, exact text | `93/93` exact (`105:45` omits closing `Ἁλληλουιά` → `Swete 105:1`; `106:48` omits closing `Ἁλληλουιά` → `Swete 106:1`; `106:26` cleanly omits `⸆`); `100%` NFC, `0` bare OXIA *(citation-form final acutes on isolated extracts e.g. `Ἀβραάμ`/`αὐτούς`/`πλησμονήν`/`αὐτόν`)* | **PASS** |
| **Hygiene Gates** | Balanced curly quotes, `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions | `0` hygiene issues across all `93` vv | **PASS** |
| **`auditor_model`** | Keep `""` on both chapters | `""` on `ch_105.json` & `ch_106.json` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`10` Replacements Across `2` Chapters)

### A. Critical Strong’s / Root Conflation & BDB Roman-Numeral Fixes (`3` Edits)
1. **`PSA 106:43` (`ch_106.json`, `exegetical_note`) — SERIOUS Strong’s/Root Conflation:**
   - **Before:** `rare Qal וַיָּמֹכּוּ (מָכַךְ, ‘sank low, were humiliated,’ H4355, elsewhere only Lev 25:25, 35, 39, 47; Eccl 10:18)`
   - **After:** `rare Qal וַיָּמֹכּוּ (מָכַךְ, ‘sank low, were humiliated,’ H4355, occurring elsewhere only in Eccl 10:18 and Job 24:24; distinct from מוּךְ H4134 ‘grow poor’ in Lev 25:25, 35, 39, 47)`
   - **Source Verification:** Across all `39` canonical WLC XML files (excluding `x-ketiv` & `VerseMap.xml`), **`H4355` (`מָכַךְ`) occurs exactly `3` times**: `Eccl.10.18` (`יִמַּךְ`), `Job.24.24` (`וְהֻמְּכוּ`), and `Ps.106.43` (`וַיָּמֹכּוּ`). By contrast, `Lev.xml` tags `Lev 25:25, 35, 39` (`יָמוּךְ`) and `25:47` (`וּמָךְ`) as **`H4134` (`מוּךְ`, *grow poor*)**.
2. **`PSA 106:1` (`ch_106.json`, `exegetical_note`) — False BDB Roman Numeral:**
   - **Before:** `Hiphil הוֹדוּ (יָדָה II, ‘give thanks,’ H3034—not ‘throw’)`
   - **After:** `Hiphil הוֹדוּ (יָדָה, ‘give thanks,’ H3034—not ‘throw’)`
3. **`PSA 106:47` (`ch_106.json`, `exegetical_note`) — False BDB Roman Numeral:**
   - **Before:** `Hiphil לְהֹדוֹת (יָדָה II, ‘give thanks,’ H3034—not ‘throw’)`
   - **After:** `Hiphil לְהֹדוֹת (יָדָה, ‘give thanks,’ H3034—not ‘throw’)`
   - **Source Verification (`#2–#3`):** In `BrownDriverBriggs.xml`, `id="j.at.aa"` (`יָדָה`) has **`mod=""`** (single root entry encompassing Qal *shoot*, Piel *cast*, and Hiphil *give thanks, laud, praise*; zero `יָדָה II` exists in BDB).

### B. OT Parallel Precision Fixes (`3` Edits)
4. **`PSA 105:5` (`ch_105.json`, `exegetical_note`):**
   - **Before:** `Parallels 1 Chr 16:12 closely, reading standard suffix פִיו (‘his mouth,’ H6310) where Chronicles preserves poetic פִיהוּ.`
   - **After:** `Parallels 1 Chr 16:12 closely, reading plene נִפְלְאוֹתָיו (Chr. נִפְלְאֹתָיו) and standard suffix פִיו (‘his mouth,’ H6310) where Chronicles preserves poetic פִיהוּ.`
   - **Source Verification:** `1Chr.16.12` reads `זִכְרוּ נִפְלְאֹתָיו אֲשֶׁר עָשָׂה מֹפְתָיו וּמִשְׁפְּטֵי פִיהוּ` (defective `נִפְלְאֹתָיו` + poetic `פִיהוּ`).
5. **`PSA 105:15` (`ch_105.json`, `exegetical_note`):**
   - **Before:** `whereas 1 Chr 16:22 (and Swete 104:15 ἐν τοῖς προφήταις μου) reads בְּ.`
   - **After:** `whereas 1 Chr 16:22 (and Swete 104:15 ἐν τοῖς προφήταις μου) reads וּבִנְבִיאַי (preposition בְּ).`
   - **Source Verification:** `1Chr.16.22` reads `אַל תִּגְּעוּ בִּמְשִׁיחָי וּבִנְבִיאַי אַל תָּרֵעוּ`.
6. **`PSA 106:6` (`ch_106.json`, `exegetical_note`):**
   - **Before:** `matches verbatim Solomon’s exilic repentance formula in 1 Kgs 8:47 (cf. Dan 9:5).`
   - **After:** `adapts Solomon’s exilic repentance formula in 1 Kgs 8:47 (חָטָאנוּ וְהֶעֱוִינוּ רָשָׁעְנוּ, with conjunction וְ and Qal רָשָׁעְנוּ) and Dan 9:5 (which shares Hiphil הִרְשַׁעְנוּ).`
   - **Source Verification:** `1Kgs.8.47` reads `חָטָאנוּ וְהֶעֱוִינוּ רָשָׁעְנוּ` (Qal `רָשָׁעְנוּ` + conjunction `וְ`); `Dan.9.5` reads `חָטָאנוּ וְעָוִינוּ והרשענו הִרְשַׁעְנוּ`.

### C. `Ps.xml` `x-paseq` Preceding-Word Precision (`4` Edits — Now `7/7` Exact!)

| # | Ref | Verified `Ps.xml` (`prev ׀ next`) | Status / Updated Note Phrase |
|---:|---|---|---|
| 7 | `105:3` | `לֵ֤ב ׀ מְבַקְשֵׁ֬י` | **Edited:** `WLC marks a Masoretic paseq after לֵב;` |
| — | `105:45` | `בַּ/עֲב֤וּר ׀ יִשְׁמְר֣וּ` | Already exact (`after purpose conjunction בַּעֲבוּר`) |
| — | `106:1` | `יָ֨הּ ׀ הוֹד֣וּ` | Already exact (`Codex L writes הַלְלוּיָהּ as a single undivided word (followed by a Masoretic paseq)`) |
| 8 | `106:5` | `לִ/רְא֤וֹת ׀ בְּ/ט֘וֹבַ֤ת` | **Edited:** `WLC marks a Masoretic paseq after לִרְאוֹת;` |
| 9 | `106:7` | `בְ/מִצְרַ֨יִם ׀ לֹא` | **Edited:** `WLC marks a Masoretic paseq after בְמִצְרַיִם;` |
| 10 | `106:47` | `הוֹשִׁיעֵ֨/נוּ ׀ יְה֘וָ֤ה` | **Edited:** `WLC marks a Masoretic paseq after הוֹשִׁיעֵנוּ;` |
| — | `106:48` | `הָ֤/עוֹלָ֨ם ׀ וְ/עַ֬ד` | Already exact (`after מִן־הָעוֹלָם`) |

---

## 3. Additional Primary-Source Verifications (No Edits Needed)

- **All `18` `1 Chr 16` Parallels Checked Word-for-Word Against `1Chr.xml`:**
  - `105:3` (`1Chr 16:10`), `105:4` (`16:11`), `105:7` (`16:14`), `105:10` (`16:17`) — **verbatim identical**.
  - `105:1` (`עֲלִילוֹתָיו`/`עֲלִילֹתָיו`), `105:2` (`נִפְלְאוֹתָיו`/`נִפְלְאֹתָיו`), `105:6` (`אַבְרָהָם`/`יִשְׂרָאֵל`), `105:8` (`זָכַר`/`זִכְרוּ`), `105:9` (`לְיִשְׂחָק`/`לְיִצְחָק`), `105:11` (`אֶת־אֶרֶץ`/`אֶרֶץ`), `105:12` (`בִּהְיוֹתָם`/`בִּהְיוֹתְכֶם`), `105:13` (`מִמַּמְלָכָה`/`וּמִמַּמְלָכָה`), `105:14` (`אָדָם`/`לְאִישׁ`), `106:1` (`16:34`), `106:47` (`16:35`), `106:48` (`16:36`) — all accurately documented *(note: `105:1` `בִּשְׁמוֹ` vs `16:8` `בִשְׁמוֹ` is cantillation-driven lenition; `106:48` `הָעוֹלָם` vs `16:36` `הָעֹלָם` is defective orthography)*.
- **All Rare-Word / Frequency Claims Verified Across All `39` Canonical WLC XMLs:**
  - `105:9` `לְיִשְׂחָק` (`H3446`, *sin*-orthography): **4 total** (`Amos 7:9, 16; Jer 33:26; Ps 105:9`) — **EXACT**.
  - `106:33` `בָּטָא` (`H981`): **4 total across 3 verses** (`Lev 5:4 [2×]; Prov 12:18; Ps 106:33`) — **EXACT**.
  - `106:37` `שֵׁדִים` (`H7700`): **2 total** (`Deut 32:17; Ps 106:37`) — **EXACT**.
  - `105:31` `כִּנִּים` (`H3654`, `BDB כֵּן IV`): verified (`Exod 8:12–14; Isa 51:6; Ps 105:31`).
- **All `8` NT Citations Verified Verbatim Against `sources/SR/SR.tsv`:**
  - `105:8–9` → `Luke 1:72` (`μνησθῆναι διαθήκης ἁγίας αὐτοῦ`) & `Luke 1:73` (`ὅρκον ὃν ὤμοσεν πρὸς Ἀβραὰμ, τὸν πατέρα ἡμῶν`) — **EXACT**.
  - `105:21` → `Acts 7:10` (`κατέστησεν αὐτὸν ἡγούμενον ἐπʼ Αἴγυπτον, καὶ ἐφʼ ὅλον τὸν οἶκον αὐτοῦ`) — **EXACT**.
  - `106:14` → `1 Cor 10:6` (`εἰς τὸ μὴ εἶναι ἡμᾶς ἐπιθυμητὰς κακῶν, καθὼς κἀκεῖνοι ἐπεθύμησαν`) — **EXACT**.
  - `106:19` → `Acts 7:41` (`Καὶ ἐμοσχοποίησαν`) — **EXACT**.
  - `106:20` → `Rom 1:23` (`καὶ ἤλλαξαν τὴν δόξαν τοῦ ἀφθάρτου ˚Θεοῦ ἐν ὁμοιώματι εἰκόνος`) — **EXACT** (`SR` siglum `˚` cleanly omitted).
  - `106:28` → `1 Cor 10:8` (allusion to Baal-Peor plague, 23,000 fallen) — **EXACT**.
  - `106:31` → `Rom 4:3` (`καὶ ἐλογίσθη αὐτῷ εἰς δικαιοσύνην`) — **EXACT**.
  - `106:37` → `1 Cor 10:20` (`ἃ θύουσιν τὰ ἔθνη, δαιμονίοις καὶ οὐ ˚Θεῷ θύουσιν`) — **EXACT** (`SR` siglum `˚` cleanly omitted).
- **WLC Non-KJV Notes Verified (`Ps.xml`):** `105:2` (`n="c"`), `105:28` (`n="1"` + K/Q `דברו/ו`/`דְּבָרֽ/וֹ`), `106:1` (`type="exegesis"` — sole occurrence in `Ps.xml`), `106:39` (`n="c"`), `105:18` (K/Q `רגלי/ו`/`רַגְל֑/וֹ`), `106:45` (K/Q `חסד/ו`/`חֲסָדָֽי/ו`) — **7/7 exact**.
- **Exodus / Numbers / Deuteronomy / 1 Kings Refs Verified:** `Exod 7:26–8:11 [EV 8:1–15]`, `Exod 8:12–13 [EV 8:16–17]`, `Exod 8:17 [EV 8:21]`, `Num 17:20 [EV 17:5]`, `Num 25:13` (`וַיְכַפֵּר`), `Deut 1:27`, `1 Kgs 8:50` — all **EXACT**.
- **All `Strong’s` IDs in `exegetical_note`:** 100% matched either verse tokens or verified cross-references (`105:1` `H3050`, `105:9` `H3327`, `105:42` `H854`).

---

## 4. Post-Edit Automated Verification

- **`verify_wisdom.verify_range("PSA", range(105, 107))`:**
  ```text
  {'book': 'PSA', 'chapters': 2, 'verses': 93,
   'issues': ['PSA 105: missing auditor_model', 'PSA 106: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 14, 'h3069': 0, 'h3050': 3,
   'oav_yhwh': 14, 'olv_yahweh': 14, 'odv_yahweh': 14,
   'poetry': 93, 'sheol_ok': 0,
   'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_105.json`: `auditor_model=''`, `errs=[]`, `warns=[]`
  - `ch_106.json`: `auditor_model=''`, `errs=[]`, `warns=[]`
- **Custom Full Hygiene & Swete Check (`check_details.py`):**
  - `0` ASCII quotes, `0` unbalanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions, `0` all-caps `LORD`, `0` `leprosy`/`leper`, `0` bare OXIA, `100%` NFC Greek, `93/93` exact `l_oav == l_olv == l_odv >= 2` poetic line parity.
  - Note: `105:22` `ODV` (`he=5, en=19, ratio=3.80`) is a crisp, faithful dynamic rendering of compressed Hebrew (`לֶאְסֹר שָׂרָיו בְּנַפְשׁוֹ וּזְקֵנָיו יְחַכֵּם`) and needs no trimming.
