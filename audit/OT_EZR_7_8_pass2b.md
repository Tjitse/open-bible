# Pass 2B Audit Report — Ezra (`EZR`) Chapters 7–8

- **Scope:** `EZR 7–8` (`64` prose verses, `899` WLC/OSHB tokens: `436` in ch. 7, `463` in ch. 8; `15` Imperial Aramaic verses at `7:12–26`)
- **Stage:** Pass 2B (Literary Polish, 3-Tier Register Separation & Clean-Room Audit)
- **Target files polished:**
  - `translations/ot/EZR/ch_07.json` (`28` vv — `auditor_model` left `""` for Pass 3)
  - `translations/ot/EZR/ch_08.json` (`36` vv — `auditor_model` left `""` for Pass 3)
- **Governance:** `CHARTER.md` v2.0, `data/ot/EZR/brief_EZR.md`, `data/ot/glossary_historical.json`

---

## 1. Automated Gate Verification (Post-Edit)

| Check | `EZR 7` | `EZR 8` | Result |
|---|---:|---:|:---:|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | PASS |
| Verses / `is_poetry: false` / `\n` | `28 / 28 / 0` | `36 / 36 / 0` | PASS |
| `H3068` (`OAV` `YHWH` / `OLV`+`ODV` `Yahweh` / `LORD`) | `7 / 7 / 0` | `4 / 4 / 0` | PASS |
| `H430` (*ʾĕlōhîm*) / `H426` (Aram. *ʾĕlāh*) / `H136` | `5 / 16 / 0` | `12 / 0 / 0` | PASS |
| Imperial Aramaic block (`is_aramaic`) | `15` vv (`7:12–26`) | `0` vv | PASS |
| Ketiv/Qere (*Qere* followed; both cited in note) | `3` vv / `4` pairs (`7:18 [2], 25, 26`) | `3` vv / `4` pairs (`8:14, 17 [2], 25`) | PASS |
| Word-count ratio `[0.85, 4.20]` across all tiers | `28/28` | `36/36` | PASS |
| `OLV`/`ODV` zero `behold`, `shall`, contractions, `[...]` | `0` hits | `0` hits | PASS |
| Curly quotes only, 0 straight quotes, 0 stray `*`/`_`, 0 doubled words | `0` issues | `0` issues | PASS |
| Chapter-level double-quote balance (`OAV`/`OLV`/`ODV`/`note`) | `1/1` (`7:12–26`), `0/0` note | `2/2` (`8:22, 28–29`), `0/0` note | PASS |
| Zero Qumran/DSS citations & zero internal meta-language | `0` hits | `0` hits | PASS |
| `auditor_model` left unstamped for Pass 3 | `""` | `""` | PASS |

### Pass 2A Lock Verification
- **`7:10` (*study, do, teach*):** Preserved across all three tiers (`OAV`: *seek [study] … do … teach*; `OLV`: *study … do … teach*; `ODV`: *studying … doing … teaching*).
- **`7:12` & `7:27` language-switch notes:** Present and accurate (`7:12` marks Imperial Aramaic resumption through `7:26`; `7:27` marks Hebrew resumption and Ezra’s first-person memoir).
- **`7:24` `OAV` *as for*:** Retained verbatim (`[as for] all the priests and the Levites…`).
- **`8:5` `LXX-B` omission note:** Retained verbatim (documents Codex Vaticanus blank slot and *homoeoteleuton*, plus `LXX-A` / `1 Esdras 8:32` comparison).
- **`8:22` *anger* (`H639`):** Retained in all three tiers.
- **`8:36` *satraps* (`H323`):** Retained in all three tiers.
- **Persian/Aramaic glossary locks (`H1882/H1881, H2942, H6346, H323, H5411/H5412`):** Verified across all 3 tiers (`H6347` and `H6600` do not occur in chs. 7–8; `H6346` *governors* occurs once at `8:36`, `H2942` twice at `7:13, 21`, `H2941` once at `7:23`, `H1882` six times in ch. 7, `H1881` once at `8:36`).

---

## 2. Summary of Surgical Pass 2B Edits

### `translations/ot/EZR/ch_07.json` (`11` edits, `14` lines modified)
| Ref | Tier | Change | Rationale |
|---|:---:|---|---|
| `7:6` | `ODV` | `the gracious hand of Yahweh his God` → `the hand of Yahweh his God` | Removed unattested adjective *gracious* (MT lacks `טוֹבָה` here, unlike `7:9` and `8:18`) and eliminated NIV cliché echo |
| `7:8` | `OLV` | `which was in the seventh year` → `which was the seventh year` | Removed double `in … in` preposition; tighter match to nominal clause |
| `7:9` | `OLV` | `he set the beginning of the journey up from Babylon` → `the journey up from Babylon began` | Faithful to nominal `הוּא יְסֻד הַמַּעֲלָה` (no active verb “set”) and smoother cadence |
| `7:9` | `ODV` | `gracious hand` → `kind hand` (also trimmed `ascent` / `arrived safely` → `journey up` / `reached`) | Eliminated NIV `"gracious hand"` echo; closer to MT `הַטּוֹבָה` |
| `7:10` | `OLV` | `to practice it` → `to do it` | Restored locked *study, do, teach* verb (`עָשָׂה`) and crisp tricolon rhythm |
| `7:10` | `ODV` | `to putting it into practice himself, and to teaching … throughout` → `to doing what it says, and to teaching … across` | Tightened locked *study, do, teach* cadence and removed wordy/flat paraphrase |
| `7:11` | `ODV` | `a scholar devoted to` → `an expert in` | Tighter match to `סֹפֵר דִּבְרֵי מִצְוֺת` without mild over-interpretation |
| `7:17` | `ODV` | `be careful to purchase … and present them` → `promptly buy … and offer them` | Sharper rendering of Persian loanword `אָסְפַּרְנָא` (*diligently/promptly*) |
| `7:21` | `ODV` | `issue a binding order` → `issue a decree` | Strict alignment with locked glossary rendering of `טְעֵם` (`H2942`) and removed unattested *binding* |
| `7:23` | `ODV` | `carried out faithfully` → `carried out in full` | Sharper rendering of `אַדְרַזְדָּא` (`H149`, *thoroughly/exactly*) |
| `7:24` | `ODV` | `custom tax` → `customs tax` | Idiomatic contemporary English |
| `7:25` | `OLV` | `across Beyond the River` → `throughout the province Beyond the River` | Eliminated awkward stacked prepositions (`across Beyond`) |
| `7:25` | `ODV` | `to administer justice for all the people across` → `to oversee justice for all the people in` | Differentiated `ODV` register from `OLV` |
| `7:27` | `ODV` | `moved the heart of the king` → `moved the king’s heart` | More natural contemporary English flow |

### `translations/ot/EZR/ch_08.json` (`10` edits, `10` lines modified)
| Ref | Tier | Change | Rationale |
|---|:---:|---|---|
| `8:15` | `ODV` | `I found not a single Levite among them.` → `I found no Levites at all among them.` | Natural contemporary negation (no elevated inversion, no contraction) |
| `8:17` | `OLV` | `placing in their mouths exact words … at the settlement of Casiphia` → `placing words in their mouths … at Casiphia` | Trimmed unattested *exact* and reduced duplicate phrasing |
| `8:18` | `ODV` | `gracious hand` → `kind hand` | Removed NIV `"gracious hand"` echo; aligned with `7:9` `ODV` |
| `8:19` | `ODV` | `together with Jeshaiah` → `joined by Jeshaiah` | Eliminated `together with … along with` repetition |
| `8:20` | `ODV` | `David and his officials` → `David and the officials` | Exact match to MT `הַשָּׂרִים` (definite article, no possessive suffix) |
| `8:22` | `ODV` | `The gracious hand of our God watches over everyone who seeks him, while his power and fierce anger stand` → `The hand of our God works for the good of everyone who seeks him, but his power and anger stand` | Removed NIV `"gracious hand"` echo, restored MT `לְטוֹבָה` (*for good*), trimmed unattested *fierce*, preserved `anger` (`H639`) |
| `8:27` | `ODV` | `that were valued as highly as gold` → `that were just as precious as gold` | Differentiated `ODV` diction from `OLV` (`prized as highly as gold`) |
| `8:31` | `OLV` | `hostile raiders and highway ambushers` → `enemies and ambushers` | Trimmed added qualifiers; tighter match to MT `אוֹיֵב וְאוֹרֵב` |
| `8:35` | `ODV` | `—presenting the entire sacrifice as a burnt offering to Yahweh.` → `—all offered as a burnt offering to Yahweh.` | Eliminated repeated `presented … presenting` in one sentence |
| `8:36` | `ODV` | `the king’s royal decrees` → `the royal decrees` | Removed `king’s royal` tautology and `king’s … king’s` repetition |

---

## 3. Clean-Room & Register Assessment
- **Three-tier separation:** Distinct throughout all `64` verses — `OAV` mirrors Hebrew/Aramaic morphology and clause structure transparently with bracketed supplied words; `OLV` reads with dignified, speakable public-reading cadence; `ODV` delivers vivid, natural contemporary prose free of Hebraisms, Aramaisms, and commercial translation clichés.
- **Note on `exegetical_note` hygiene:** All single curly quotes verified 100% balanced (the 3 apostrophe hits at `7:10` *Moses’*, `7:12` *Artaxerxes’*, and `8:34` *Artaxerxes’* are legitimate possessives). Occurrences of *scroll* at `7:14` and `7:25` refer strictly to Ezra’s written Torah scroll — zero Qumran/DSS references appear anywhere in chs. 7–8.
- **Pass 3 readiness:** Ready for final adversarial review and `auditor_model` stamping.
