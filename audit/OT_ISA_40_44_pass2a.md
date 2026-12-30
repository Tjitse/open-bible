# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 40–44 (`B9`)

- **Scope:** `ISA 40–44` — Book of Consolation opening (`40:1–31`), courtroom trials & salvation oracles (`41:1–29`), **First Servant Song (`42:1–9`)** & blind-servant indictment (`42:10–25`), New Exodus & witnesses (`43:1–28`), Spirit outpouring, anti-idol satire & naming of Cyrus (`44:1–28`)
- **Size:** `5` chapters | `141` verses (`31 + 29 + 25 + 28 + 28`) | `1,699` MT tokens (excl. Ketiv duplicate elements; `Isa.xml` raw `<w>` count `1,705` incl. `6` `x-ketiv` tags)
- **Sources Verified:** `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`, `data/ot/ISA/ch_40..44.json`, `translations/ot/ISA/ch_40..44.json`, `sources/morphhb/wlc/Isa.xml` (+ all 39 WLC XMLs for OT frequency checks), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/LXX-Swete-1930/` (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`), `sources/SR/SR.tsv`
- **Charter Compliance:** `CHARTER.md` v2.0 strictly enforced
- **`auditor_model` Status:** Left `""` on all 5 chapters per Pass 2A rule (stamped only in Pass 3)

---

## 1. Quantitative Ground-Truth & Hard-Lock Verification

| Chapter | Verses | `is_poetry` | MT Tokens (`Isa.xml` non-Ketiv) | `H3068` | `H3069` | `H3050` | `H430` | `H136` | `OAV YHWH` / `OLV Yahweh` / `ODV Yahweh` | K/Q Pairs | Special Markings | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **40** | 31 | 31/31 | 357 | 9 | **1** (`40:10`) | 0 | 6 | 1 | `10 / 10 / 10` | 0 | `7` samekh, `1` pe | `([], [])` |
| **41** | 29 | 29/29 | 351 | 7 | 0 | 0 | 4 | 0 | `7 / 7 / 7` | **1** (`41:23`) | `2` samekh, `3` pe | `([], [])` |
| **42** | 25 | 25/25 | 288 | 9 | 0 | 0 | 1 | 0 | `9 / 9 / 9` | **2** (`42:20, 24`) | `2` samekh, `3` pe | `([], [])` |
| **43** | 28 | 28/28 | 314 | 8 | 0 | 0 | 1 | 0 | `8 / 8 / 8` | 0 | `6` samekh | `([], [])` |
| **44** | 28 | 28/28 | 389 | 9 | 0 | 0 | 1 | 0 | `9 / 9 / 9` | **2** (`44:17, 24`) | `44:9` *puncta extraordinaria*; `44:14` `x-small` *nun* | `([], [])` |
| **Total** | **141** | **141/141** | **1,699** | **42** | **1** | **0** | **13** | **1** | **`43 / 43 / 43`** | **5/5** | **All verified** | **`([], [])` × 5** |

### Locked Divine Titles
- **`H3068` (`42×`) + `H3069` (`1×`, `40:10`) = `43 / 43 / 43`** exact across `OAV` (`YHWH`), `OLV` (`Yahweh`), `ODV` (`Yahweh`); **`0` all-caps `LORD`** in main text.
- **`40:10` (`אֲדֹנָי יְהוִה`, `H136+H3069`):** Locked accurately as `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`).
- **`44:6` (`יְהוָה צְבָאוֹת`, `H3068+H6635`):** Locked accurately as `YHWH of hosts` (`OAV`) / `Yahweh of hosts` (`OLV`) / `Yahweh of armies` (`ODV`).
- **`קְדוֹשׁ יִשְׂרָאֵל` (`41:14, 16, 20; 43:3, 14`):** Locked accurately as `Holy-One of Israel` (`OAV`) / `Holy One of Israel` (`OLV`/`ODV`).
- **`H3050` (`יָהּ`):** `0` occurrences in `ISA 40–44` (verified).

### Hygiene & Formatting Gates
- **Poetry lineation & parity:** `141/141` `is_poetry: true`, every verse `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV`.
- **Word ratios:** All `141 × 3 = 423` tier renderings inside `[0.85, 4.20]`.
- **Quotes & Typography:** `0` straight ASCII quotes (`"`, `'`), `100%` balanced curly quotes (`“`/`”` and `‘`/`’`, verified across continuous multi-verse speech streams `40:3–5`, `40:6–8`, `41:1–4`, `41:8–13`, `41:14–16`, `41:17–20`, `41:22–29`, `42:1–4`, `42:6–9`, `42:14–17`, `42:18–20`, `43:1–7`, `43:8–13`, `43:14–15`, `43:18–21`, `43:22–24`, `43:25–28`, `44:1–5`, `44:6–8`, `44:21–22`, `44:24–28` and all `141` `exegetical_note` entries). Note: `U+02BC` (`ʼ`) appears exactly once (`42:1` note `ἐπʼ αὐτόν`), copied verbatim from `SR.tsv` (`Matt 12:18`).
- **Forbidden tokens & artifacts:** `0` `LORD`, `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` unintended doubled words (only intentional Hebrew gems: `40:1` *“Comfort, comfort”*, emphatic `I—I`/`you—you` in `OAV`), `0` stray `*`/`_`, `0` ASCII `->`, `0` bare Greek OXIA, `0` stray `.` after `;`/`·`. One dataset meta-reference (`in WLC datasets` in `44:24`) removed during surgical editing.

---

## 2. Ketiv/Qere (`5/5`) & Special Masoretic Markings (`2/2`)

| Ref | MT Ketiv / Qere (`Isa.xml`) | Status | Notes |
|---|---|---|---|
| `41:23` | Ketiv `ונרא` / Qere `וְנִרְאֶה` | **PASS** | Main text follows Qere (`see together`); note covers both Ketiv readings (`וְנִירָא` / `וְנֵרֶא`) & Swete LXX `καὶ ὀψόμεθα ἅμα`. |
| `42:20` | Ketiv `ראית` / Qere `רָאוֹת` | **PASS** | `OAV` follows Qere inf. abs. (`Seeing`); note accurately notes `ראית` (`2ms` matching `תִשְׁמֹר` & Swete `εἴδετε`) vs. Qere `רָאוֹת` (matching `פָּקוֹחַ`). |
| `42:24` | Ketiv `למשוסה` / Qere `לִמְשִׁסָּה` | **PASS** | Main text follows Qere (`for spoil`, matching `v. 22`); note documents plene `מְשׁוֹסָה` vs. `מְשִׁסָּה` & Swete `εἰς διαρπαγήν`. |
| `44:17` | Ketiv `יסגוד` / Qere `יִסְגָּד` | **PASS** | Main text follows Qere (`falls down`); note documents plene `יִסְגּוֹד` vs. maqqef-shortened `יִסְגָּד־לוֹ`. |
| `44:24` | Ketiv **`מי אתי`** / Qere `מֵאִתִּי` | **PASS (edited)** | Main text follows Qere (`by myself`); note documents full two-word Ketiv `מי אתי` (*‘who was with me?’*). Removed dataset meta-clause (`indexed on the second element אתי in WLC datasets`). |
| `44:9` | `הֵׄמָּׄהׄ` (`\u05c4` *puncta extraordinaria*) | **PASS** | Verified in `Isa.xml` (`<note n="4">Puncta extraordinaria</note>`); 1 of 15 standard Masoretic *puncta extraordinaria* passages (10 Torah, 4 Prophets, 1 Writings). |
| `44:14` | `אֹרֶן` (`<seg type="x-small">ן</seg>`) | **PASS** | Verified in `Isa.xml` as the sole `x-small` letter in Isaiah (`nun zeira`). |

---

## 3. Key Cruces, `1QIsaᵃ`, Swete LXX CSV & `SR.tsv` Verification

- **`40:3` (`zaqef qatan`):** Verified `קוֹרֵ֔א` (`U+0594`) in `Isa.xml` — MT binds `בַּמִּדְבָּר` to `פַּנּוּ` across all 3 tiers; note accurately contrasts Swete `Isa 40:3` and `Matt 3:3`, `Mark 1:3`, `Luke 3:4`, `John 1:23`.
- **`40:6–8` (`1QIsaᵃ` homoioteleuton):** Verified strictly per `brief_ISA.md` (`vv. 7–8a` originally omitted by *homoioteleuton* in `1QIsaᵃ` and supplied interlinearly by a second hand; Swete LXX omits `7b–8a` matching `1 Pet 1:24–25`).
- **`41:4; 43:10, 13, 25` (`אֲנִי הוּא`):** Consistently rendered *“I am he”* (`OAV`/`OLV`; *“still the same”* idiomatically in `ODV 41:4`) with clear notes linking to `Deut 32:39`, Swete `ἐγώ εἰμι`, and John `8:24, 28, 58; 13:19`.
- **`42:1–9` (First Servant Song):** Verified Swete `Isa 42:1` insertion of `Ἰακὼβ` / `Ἰσραὴλ` vs. unnamed MT followed by `Matt 12:18`; verified Swete `Isa 42:6` omission of `εἰς φῶς ἐθνῶν` (confirmed `42:7` opens directly at `ἀνοῖξαι`); `42:9` defective `אַשְׁמִיע` verified in `Isa.xml`.
- **`44:9–20` (Anti-Idol Satire) & `44:28` (Cyrus):** Verified `44:12` Swete phrasing, `44:13–14` hapax terms, `44:15–17, 19` `סָגַד` (`4×` Hebrew OT: `Isa 44:15, 17, 19; 46:6`), and `44:28` `כּוֹרֶשׁ` / Swete `Κύρῳ φρονεῖν`.
- **Greek Quote Verification (`120 / 120` verbatim):**
  - `117/120` matched byte-for-byte after punctuation stripping against `01-Swete_word_with_punctuations.csv` and `sources/SR/SR.tsv` (`Matt 3:3; Mark 1:3; Luke 3:4–6; John 1:23; 1 Pet 1:24–25; Rom 11:34; 1 Cor 2:16; Matt 12:18–21; Luke 2:32; Acts 13:47; Jas 2:23; Rev 1:17; 2:8; 22:13`).
  - Remaining `3` (`42:24` `εἰς διαρπαγήν`, `44:2` `ὁ ἠγαπημένος Ἰσραήλ`, `44:12` `ὤξυνεν τέκτων σίδηρον, σκεπάρνῳ εἰργάσατο αὐτό`) differ solely by standard phrase-final acute vs. connected-speech grave accent in Swete (`διαρπαγὴν`, `Ἰσραὴλ`, `αὐτὸ`) — **100% verbatim lexical/spelling match**.

---

## 4. Programmatic Frequency, Hapax & BDB Homonym Verification

All numeric OT claims and hapax legomena checked programmatically against `sources/morphhb/wlc/*.xml` and `sources/HebrewLexicon/BrownDriverBriggs.xml`:

- **Verified exact `1×` OT hapax claims (`20/20`):** `40:4` `H7406` (`הָרְכָסִים`), `40:15` `H4752` (`מַר`), `40:19` `H7577` (`רְתֻקוֹת`), `40:22` `H1852` (`דֹּק`) & `H4969` (`מָתַח`), `41:12` `H4695` (`מַצּוּת`), `41:21` `H6110` (`עֲצֻמוֹתֵיכֶם`), `41:24` `H659` (`אֵפַע`), `42:11` `H6681` (`יִצְוָחוּ`), `42:14` `H6463` (`פָּעָה`) & `H5395` (`נָשַׁם`), `42:16` `H4625` (`מַעֲקַשִּׁים`), `42:22` `H6351` (`פָּחַח`), `44:8` `H7297` (`רָהָה`), `44:13` `H8279` (`שֶׂרֶד`), `H4741` (`מַקְצֻעוֹת`), `H4230` (`מְחוּגָה`), `44:14` `H8645` (`תִּרְזָה`) & `H766` (`אֹרֶן`), `44:27` `H6683` (`צוּלָה`).
- **Verified exact stem/book/multi-occurrence claims:**
  - `40:24` `H5398` (`נָשַׁף`): `2×` OT (`Exod 15:10; Isa 40:24`) ✓
  - `41:14` `גֹּאֵל` Qal ptcp (`H1350`): **`13×` in `Isa 41–63`** (`41:14; 43:14; 44:6, 24; 47:4; 48:17; 49:7, 26; 54:5, 8; 59:20; 60:16; 63:16`) ✓
  - `41:19` `H8410` (`תִּדְהָר`) & `H8391` (`תְּאַשּׁוּר`): `2×` OT each (`Isa 41:19; 60:13`) ✓
  - `42:13` `H6873` (`צָרַח`): `2×` OT (`Isa 42:13; Zeph 1:14`) ✓
  - `42:21` `H142` (`אָדַר`): `3×` OT (`Exod 15:6, 11` Niphal; `Isa 42:21` sole Hiphil `יַאְדִּיר`) ✓
  - `43:2` `H3554` (`כָּוָה`): `2×` OT (`Isa 43:2; Prov 6:28`) ✓
  - `44:2` `H3484` (`יְשֻׁרוּן`): `4×` OT (`Deut 32:15; 33:5, 26; Isa 44:2`) ✓
  - `44:8` `H433` (`אֱלוֹהַּ`): `1×` in Isaiah (`44:8`) ✓
  - `44:15` `H5456` (`סָגַד`): `4×` in Hebrew OT (`Isa 44:15, 17, 19; 46:6`) ✓
  - `44:19` `H944` (`בּוּל`): `2×` OT (`Isa 44:19; Job 40:20`) ✓
- **BDB Roman-numeral homonym mismatches caught & fixed (`4` errors!):** See §5 below. All other homonym citations (`40:16`, `41:2`, `41:9`, `41:16`, `41:17` ×2, `42:4`, `42:14`, `42:16`, `42:17`, `42:25`, `43:2`, `43:20`, `43:25`, `44:15`, `44:22`, `44:23` ×2, `44:25` `פָּרַר I`) verified exact against `BrownDriverBriggs.xml`.

---

## 5. Itemized Surgical Edits Applied (`6` Edits across `5` Files)

| # | Ref | Field | Category | Before | After | Source Basis |
|---:|---|---|---|---|---|---|
| 1 | `ISA 40:26` | `exegetical_note` | BDB homonym | `comes from עָדַר I (H5737, ‘be missing / lacking’, ...), not the homograph ‘be hoed’` | `comes from עָדַר III (H5737, ‘be missing / lacking’, ...), not the homographs ‘help’ (עָדַר I) or ‘hoe’ (עָדַר II)` | `BrownDriverBriggs.xml`: `p.ax.aa` = `עָדַר I` (*help?*), `p.ay.aa` = `עָדַר II` (*hoe*), **`p.az.aa` = `עָדַר III` (*be lacking, fail*)** |
| 2 | `ISA 41:29` | `exegetical_note` | BDB homonym | `נֶסֶךְ II H5262, derived from נָסַךְ ‘pour / cast metal’ rather than homonym ‘drink offering’` | `נֶסֶךְ H5262, derived from נָסַךְ I ‘pour / cast metal’ in its sense ‘molten image’ rather than ‘drink offering’` | `BrownDriverBriggs.xml`: **`n.du.ab`** is a single noun entry `נֶ֫סֶךְ` under `נָסַךְ I` (sense 1: *drink-offering*; sense 2: *molten image*); no `נֶסֶךְ II` exists |
| 3 | `ISA 42:25` | `analytical` | MT apposition fidelity | `So he poured-out upon him [the] fury of his anger` | `So he poured-out upon him fury, [even] his anger,` | `Isa.xml`: `חֵמָה` is absolute (not construct `חֲמַת`) in apposition with `אַפּוֹ` (already noted in `42:25` `exegetical_note`) |
| 4 | `ISA 43:3` | `exegetical_note` | BDB homonym | `כֹּפֶר II (H3724, ‘ransom / redemption price’, ...), not homograph ‘pitch’:` | `כֹּפֶר I (H3724, ‘ransom / redemption price’, ...), not homograph כֹּפֶר II (‘pitch’, Gen 6:14):` | `BrownDriverBriggs.xml`: **`k.ct.ab` = `כֹּפֶר I` (*the price of a life, ransom*)**; `k.cu.ab` = `כֹּפֶר II` (*pitch*, Gen 6:14); `k.cv.ac` = `כֹּפֶר III` (*henna*) |
| 5 | `ISA 44:24` | `exegetical_note` | Meta-jargon cleanup | `two-word Ketiv מי אתי (‘who was with me?’; indexed on the second element אתי in WLC datasets),` | `two-word Ketiv מי אתי (‘who was with me?’),` | Clean-room apparatus hygiene (eliminates pipeline/dataset jargon while preserving full two-word Ketiv `מי אתי` / Qere `מֵאִתִּי`) |
| 6 | `ISA 44:25` | `exegetical_note` | BDB homonym | `Poel יְהוֹלֵל (הָלַל III H1984, ‘make foolish / drive mad’)` | `Poel יְהוֹלֵל (הָלַל II H1984, ‘make foolish / make a fool of’)` | `BrownDriverBriggs.xml`: `e.bo.aa` = `הָלַל I` (*shine*); **`e.bp.aa` = `הָלַל II`** (*be boastful; Pi. praise; **Po‛el make into a fool, make a fool of***); no `הָלַל III` exists in BDB |

---

## 6. Post-Edit Verification Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ISA 40`: `auditor_model=''` | **`errs=[]` | `warns=[]`**
  - `ISA 41`: `auditor_model=''` | **`errs=[]` | `warns=[]`**
  - `ISA 42`: `auditor_model=''` | **`errs=[]` | `warns=[]`**
  - `ISA 43`: `auditor_model=''` | **`errs=[]` | `warns=[]`**
  - `ISA 44`: `auditor_model=''` | **`errs=[]` | `warns=[]`**
- **`verify_major_prophets.py ISA` (filtered to `ISA 40–44`):**
  - `0` warnings and `0` non-auditor issues in `ISA 40–44` (only the `5` expected `[ERR] ISA 40..44: missing auditor_model` notices awaiting Pass 3).

**Pass 2A Verdict:** `ISA 40–44` (`B9`) passes fidelity, textual criticism, Swete LXX/SR-GNT Greek verification, BDB homonym verification, and Charter v2.0 hard locks. Ready for Pass 2B / Pass 3.
