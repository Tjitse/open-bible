# Pass 3 — Two-Stage Blind Back-Translation Audit: Deuteronomy 12–15 (`DEU 12–15`)

- **Scope:** `translations/ot/DEU/ch_12.json` – `ch_15.json` (**4 chapters, 102 verses**, 1,553 WLC tokens)
- **Protocol:** Strict **Two-Stage Blind Back-Translation**
  - **Stage 1 (Blind):** Extracted **ONLY `OLV` (`literary`) and `ODV` (`dynamic`)** English text for all 102 verses (`stage1_blind_extract.txt`). Reconstructed implied Hebrew grammar, lexical echoes, number/tense shifts, and potential ambiguities solely from English and locked blind notes (`stage1_blind_locked.md`) **before** inspecting WLC Hebrew, `OAV`, `exegetical_note`, `glossary_pentateuch.json`, `brief_12_26.md`, `LEV/ch_11.json`, or prior Pass 2A/2B audits.
  - **Stage 2 (Adversarial Comparison):** Compared every Stage 1 blind reconstruction and flag against `data/ot/DEU/ch_12..15.json` (WLC/OSHB Hebrew + Swete LXX + K/Q), `glossary_pentateuch.json` (146 locked entries — untouched), `brief_12_26.md`, `translations/ot/LEV/ch_11.json`, and prior audits (`OT_DEU_12_15_fidelity_audit.md`, `OT_DEU_12_15_literary_audit.md`).
- **Surgical Edits Applied:** **18 source-verified text edits across 14 verses** (`ch_12`: 6, `ch_13`: 4, `ch_14`: 2, `ch_15`: 6) + **4 `auditor_model` stamps** (22 JSON replacements total).
- **`auditor_model` Stamp (All 4 Files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Machine Audit:** `export_bible.audit_ot_chapter('DEU', ch, src, tr)` → **`0 errors, 0 warnings`** on all 4 chapters (`12, 13, 14, 15`).

---

## 1. Per-Chapter Verification Matrix

| Chapter | Verses | Text Edits (`OLV` / `ODV`) | `H3068` (`OAV` / `OLV` / `ODV`) | `LORD` | Foreign `Gods` / `gods` | Poetry / `\n` | K/Q (`Note Verified`) | Swete LXX Offset | Straight Quotes / `[...]` (`OLV`/`ODV`) | Balanced `“ ”` (`OAV`/`OLV`/`ODV`) | `auditor_model` Stamped | `export_bible` Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 12`** | 31 | **6** (`1` / `5`) | **26** (`26` / `26` / `26`) | 0 | 0 / 18 | 0 / 0 | 0 | `31/31` (`1:1`) | 0 / 0 | `2/2`, `2/2`, `2/2` | ✓ | `0 errors, 0 warnings` |
| **`DEU 13`** | 19 | **4** (`1` / `3`) | **11** (`11` / `11` / `11`) | 0 | 0 / 17 | 0 / 0 | **1** (`13:16`: *Qere* `הַהִיא` ✓) | `18/19` (`-1` whole ch.) | 0 / 0 | `4/4`, `4/4`, `4/4` | ✓ | `0 errors, 0 warnings` |
| **`DEU 14`** | 29 | **2** (`1` / `1`) | **11** (`11` / `11` / `11`) | 0 | 0 / 0 | 0 / 0 | 0 (`14:28` Qere Perpetuum) | `28/29` (`-1` `14:14–29`) | 0 / 0 | `0/0`, `0/0`, `0/0` | ✓ | `0 errors, 0 warnings` |
| **`DEU 15`** | 23 | **6** (`2` / `4`) | **15** (`15` / `15` / `15`) | 0 | 0 / 0 | 0 / 0 | 0 | `23/23` (`1:1`) | 0 / 0 | `3/3`, `3/3`, `3/3` | ✓ | `0 errors, 0 warnings` |
| **TOTAL** | **102** | **18** (`5` / `13`) | **63** (`63` / `63` / `63`) | **0** | **0 / 35** | **0 / 0** | **1** | **`100/102`** | **0 / 0** | **100%** | **4/4 ✓** | **`0 errors, 0 warnings`** |

- **`ODV` Style Gates:** `0` `\bshall\b`, `0` English contractions, `0` stray markdown `*`/`_` (tiers or `exegetical_note`), `0` doubled adjacent words, `0` residual `, saying:` / `, saying,` in `OLV`/`ODV`, `0` ratio flags across all 102 verses.
- **Short-Verse Word-Count Ratios (`0.85–4.20` Gate):**
  - `12:4` (5 tok): OAV `11w (2.20)`, OLV `9w (1.80)`, ODV `12w (2.40)` — **PASS**
  - `14:3` (4 tok): OAV `8w (2.00)`, OLV `6w (1.50)`, ODV `7w (1.75)` — **PASS**
  - `14:11` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `6w (1.50)` — **PASS**
  - `14:13` (5 tok): OAV `14w (2.80)`, OLV `11w (2.20)`, ODV `9w (1.80)` — **PASS**
  - `14:14` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `4w (1.00)` — **PASS**
  - `14:16` (5 tok): OAV `10w (2.00)`, OLV `9w (1.80)`, ODV `9w (1.80)` — **PASS**
  - `14:17` (5 tok): OAV `11w (2.20)`, OLV `8w (1.60)`, ODV `8w (1.60)` — **PASS**
  - `14:18` (5 tok): OAV `16w (3.20)`, OLV `13w (2.60)`, ODV `11w (2.20)` — **PASS**
  - `14:20` (4 tok): OAV `8w (2.00)`, OLV `7w (1.75)`, ODV `7w (1.75)` — **PASS**
  - `15:1` (5 tok): OAV `13w (2.60)`, OLV `12w (2.40)`, ODV `14w (2.80)` — **PASS**

---

## 2. Itemized Surgical Edits Caught by Blind Back-Translation (18 Edits)

Every edit below originated from a **Stage 1 blind flag** verified against WLC Hebrew in Stage 2:

### 2.1 Deuteronomy 12 (`ch_12.json` — 6 edits: 1 `OLV`, 5 `ODV`)
| # | Ref | Tier | Before | After | Blind Flag & Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `12:3` | `ODV` | `wiping out their very memory from that place.` | `wiping out their very name from that place.` | WLC `אֶת־שְׁמָם` (`name`, NOT `memory`); restores the thematic `שֵׁם` echo linking pagan deities’ *name* (`12:3`) directly to Yahweh placing his *name* (`12:5`). |
| 2 | `12:7` | `ODV` | `celebrate everything you have accomplished, because Yahweh your God has blessed you.` | `celebrate everything you put your hand to—all that Yahweh your God has blessed.` | Fixes past-tense drift (`have accomplished`) for ongoing `מִשְׁלַח יֶדְכֶם` (`undertaking`, harmonized with `12:18`) and restores relative `אֲשֶׁר` nuance (keeping `Yahweh` 2/2 exact). |
| 3 | `12:18` | `OLV` | `your male and female servants,` | `your male and female servant,` | Fixes mixed-number error flagged blind: WLC `וּבִנְךָ וּבִתֶּךָ וְעַבְדְּךָ וַאֲמָתֶךָ` has **all four** nouns singular (contrast plural `12:12`). |
| 4 | `12:18` | `ODV` | `your male and female servants,` | `your male and female servant,` | Aligns singular number with `"your son and daughter"` and WLC `וְעַבְדְּךָ וַאֲמָתֶךָ`. |
| 5 | `12:21` | `ODV` | `eat the meat in your own towns whenever you wish.` | `eat the meat in your own towns as much as you desire.` | Fixes temporal drift (`whenever`) for the degree/appetite phrase `בְּכֹל אַוַּת נַפְשְׁךָ` (`to the full desire of your appetite`). |
| 6 | `12:27` | `ODV` | `poured out beside the altar of Yahweh your God,` | `poured out against the altar of Yahweh your God,` | Resolves direct contradiction with `OLV` (`upon the altar`) and fixes preposition drift: WLC reads `עַל־מִזְבַּח` (unlike `LEV` `אֶל־יְסוֹד`), matching `exegetical_note` (`against/upon the altar`). |

### 2.2 Deuteronomy 13 (`ch_13.json` — 4 edits: 1 `OLV`, 3 `ODV`)
| # | Ref | Tier | Before | After | Blind Flag & Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 7 | `13:2` | `ODV` | `someone who claims to receive dreams arises among you and announces a miraculous sign or wonder to you,` | `a dreamer of dreams arises among you and gives you a sign or wonder,` | Removes skeptical editorializing (`claims to`) absent from WLC `חֹלֵם חֲלוֹם`, aligns `dreamer` with `13:4, 6`, and restores `gives` for `וְנָתַן אֵלֶיךָ`. |
| 8 | `13:17` | `ODV` | `completely burn the town and all its plunder as a whole burnt offering to Yahweh your God.` | `completely burn the town and all its plunder with fire as a whole burnt offering to Yahweh your God.` | Restores dropped `בָאֵשׁ` (`with fire`), matching `OAV`/`OLV` and WLC `וְשָׂרַפְתָּ בָאֵשׁ`. |
| 9 | `13:19` | `OLV` | `observing all his commandments that I give you today,` | `observing all his commandments that I command you today,` | Restores `מְצַוְּךָ` (softened to `give` in Pass 2B) and its exact Hebrew paronomasia with `מִצְוֺתָיו`. |
| 10 | `13:19` | `ODV` | `keeping all the commands I am giving you today` | `keeping all the commands I am commanding you today` | Same restoration of `מְצַוְּךָ` root play with `מִצְוֺתָיו`. |

### 2.3 Deuteronomy 14 (`ch_14.json` — 2 edits: 1 `OLV`, 1 `ODV`)
| # | Ref | Tier | Before | After | Blind Flag & Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 11 | `14:26` | `OLV` | `or anything your heart asks of you—` | `or anything your appetite asks of you—` | Fixes lexical drift flagged blind: WLC uses `נַפְשְׁךָ` (`H5315`) **twice**, NOT `לֵב` (`heart`); harmonizes with `12:15, 20, 21` and `14:26a`. |
| 12 | `14:26` | `ODV` | `or anything else your heart wishes—` | `or anything else your appetite craves—` | Removes misleading `heart` (`לֵב`) for WLC `נַפְשְׁךָ` (`appetite`). |

### 2.4 Deuteronomy 15 (`ch_15.json` — 6 edits: 2 `OLV`, 4 `ODV`)
| # | Ref | Tier | Before | After | Blind Flag & Source-Verified Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 13 | `15:2` | `ODV` | `every creditor must cancel the loan made to a fellow Israelite. He must not demand repayment from his neighbor or kinsman, because Yahweh’s time of debt release has been proclaimed.` | `every creditor must cancel the loan made to his neighbor. He must not demand repayment from his neighbor or his brother, because a debt release honoring Yahweh has been proclaimed.` | Restores repeated WLC `רֵעֵהוּ` (`neighbor`, 2×), aligns `אָחִיו` (`brother`), and restores cultic dative force of `שְׁמִטָּה לַיהוָה` without unattested `time of` (keeping `Yahweh` 1/1 exact). |
| 14 | `15:4` | `ODV` | `Indeed, there should be no poor people among you,` | `Indeed, there will be no needy people among you,` | Fixes critical modal weakening (`should be` → indicative future `will be` for WLC `לֹא יִהְיֶה`, conditional on v. 5!) and aligns `אֶבְיוֹן` (`needy`) directly with `15:11`. |
| 15 | `15:5` | `OLV` | `taking care to perform all this commandment I give you today.` | `taking care to perform all this commandment that I command you today.` | Restores `מְצַוְּךָ` (softened to `give` in Pass 2B) and its exact Hebrew paronomasia with `הַמִּצְוָה`, matching `13:19`. |
| 16 | `15:11` | `OLV` | `to the poor and the needy in your land.”` | `to your poor and your needy in your land.”` | Restores dropped covenantal possessive suffixes on WLC `לַעֲנִיֶּךָ וּלְאֶבְיֹנְךָ` (`your poor and your needy`). |
| 17 | `15:11` | `ODV` | `the poor and needy in your land.”` | `your poor and needy in your land.”` | Restores dropped covenantal possessive (`your poor and needy`). |
| 18 | `15:19` | `ODV` | `and do not shear the firstborn of your sheep.` | `and do not shear the firstborn of your flock.` | Fixes narrowing of WLC `צֹאנֶךָ` (`flock` — sheep and goats, both shorn in ANE pastoralism) and harmonizes with sentence 1 (`herds and flocks`) and `15:14`. |

---

## 3. Hard Locks, Cross-References & Blind False-Positives Cleared

| Required Check / Blind Flag | Status & Finding |
| :--- | :--- |
| **`12:5` centralization & `לְשִׁכְנוֹ`** | **PASS** — `OAV`: `his dwelling-place`; `OLV`: `as his dwelling`; `ODV`: `as his dwelling place`; MT future `will choose` vs. SP `has chosen` documented. |
| **`12:15, 22; 15:22` `gazelle` (`צְבִי`)** | **PASS** — All 3 tiers render `gazelle` across all 3 verses (OSHB `beauty; honour` overridden). |
| **`13:1` `from it` (`מִמֶּנּוּ`)** | **PASS** — Exact 3ms `from it` across all 3 tiers (`Eng 12:32 = MT 13:1` documented). |
| **`13:16` K/Q `that city` (*Ketiv* `ההוא` / *Qere* `הַהִיא`)** | **PASS** — All 3 tiers follow *Qere* (`that city` / `that town`); both *Ketiv* and *Qere* explicitly documented in `exegetical_note`. |
| **`14:2` `treasured possession` (`סְגֻלָּה`)** | **PASS** — Exact Pentateuchal glossary lock across all 3 tiers. |
| **`14:4–20` ↔ `LEV/ch_11.json` animal harmonization** | **PASS** — Verified directly against `LEV/ch_11.json` vv. 1–23: `camel`, `hare`, `rock hyrax` (order swap vs. `LEV 11:5–6` documented), `pig`, `eagle`, `bearded vulture`, `black vulture`, `buzzard`/`falcon`/`kite` (`14:13` `ד`/`ר` doublet), `raven` (`14:14` Codex `B` omission), `ostrich`, `nighthawk`, `seagull`, `hawk`, `little owl`, `great owl`, `barn owl` (`OAV` `[water-hen]`), `desert owl`, `carrion vulture`, `cormorant`, `stork`, `heron`, `hoopoe`, `bat`. |
| **`14:5` blind flag (`OLV` `roebuck` vs. `ODV` `fallow deer`)** | **CLEARED** — Intentional alternate zoological gloss documented in `brief_12_26.md` §3.1 (`roebuck [fallow deer]`). |
| **`14:21` `young goat in its mother’s milk`** | **PASS** — Harmonized across all 3 tiers; `גֵּר` (`resident alien`) vs. `נָכְרִי` (`foreigner`) distinct. |
| **`15:1` `שְׁמִטָּה`** | **PASS** — `OAV`: `remission [release]`; `OLV`: `release`; `ODV`: `cancellation of debts` (exact glossary lock). |
| **`15:4` vs. `15:11` ideal/reality tension** | **PASS (STRENGTHENED)** — Edit #14 fixes `ODV` `15:4` (`should be` → `will be`, `poor` → `needy`), restoring full indicative promise vs. `15:11` historical reality (`Acts 4:34` / `Matt 26:11`). |
| **`15:12–18` equal female release & `הַעֲנֵיק`** | **PASS** — Equal emancipation (`Hebrew man or woman`; `15:17` `Do the same for your female servant`) and `הַעֲנֵיק תַּעֲנִיק` (`furnish him liberally` / `equip him lavishly` / `Send them off well supplied`) preserved. |
| **`15:15` blind flag (`OLV` `give you this command`)** | **CLEARED** — `command` is explicitly present, preserving `מְצַוְּךָ` cleanly in natural English. |
| **`12:22` blind flag (`OLV` `dine on it`)** | **CLEARED** — Stylistic choice breaking triple `eat it` repetition without genuine meaning drift. |
| **Swete LXX `-1` offsets (`ch_13`, `ch_14:14–29`)** | **PASS** — Preserved untouched from Pass 2A (`13:19` & `14:29` unpopulated slots documented). |
| **Qumran DSS bounds (`4Q45`, `4Q30`, `1Q4`, `1Q5`)** | **PASS** — Zero lacunose scroll citations across all 102 verses. |
| **Scope Lock** | **PASS** — Only `translations/ot/DEU/ch_12..15.json` modified and `exports/audit/BACKTRANS_DEU_12_15.md` created. `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..11, 16..34.json`, and `glossary_pentateuch.json` untouched. |

---

## 4. Final Sign-Off

**Wave D2 Pass 3 (Two-Stage Blind Back-Translation Audit) for `DEU 12–15` is COMPLETE.**  
All 4 chapters (`ch_12.json`–`ch_15.json`) carry the exact final 5-Pass Committee `auditor_model` stamp and pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**.
