# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 12–15 (`DEU 12–15`)

- **Scope:** `translations/ot/DEU/ch_12.json` – `ch_15.json` (**4 chapters, 102 verses**, 1,553 WLC tokens)
- **Primary Base Text:** Masoretic Text (Westminster Leningrad Codex via `openscriptures/morphhb`, CC BY 4.0)
- **Secondary Witnesses Audited:** Henry Barclay Swete Septuagint (1909–1930, Codex Vaticanus `B` base), Samaritan Pentateuch (`SP`), verified Qumran DSS fragments (`4Q45`, `4Q30`, `1Q4`, `1Q5`)
- **Governance & Locks Checked:** `CHARTER.md` v2.0 §5, `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md` (§§3.1, 5, 6.1–6.4, 7.1–7.2, 8), `translations/ot/LEV/ch_11.json` (animal harmonization)
- **`auditor_model` Status:** Left strictly `""` on all 4 chapters (to be stamped only at Pass 3)
- **Surgical Edits Applied:** **7** source-verified edits across 4 files (`ch_12`: 3, `ch_13`: 2, `ch_14`: 1, `ch_15`: 1)
- **Final Machine Audit:** `export_bible.audit_ot_chapter('DEU', ch, src, tr)` → **`0 errors, 0 warnings`** on all 4 chapters (`12, 13, 14, 15`)

---

## 1. Per-Chapter Quantitative & Governance Verification Matrix

| Chapter | Verses | `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `LORD` | `H430` (`God` / `gods`) | Poetry / `\n` | K/Q Pairs (`Note Verified`) | `Sp2fs` Pausal (`2ms`) | Swete LXX Alignment | Straight Quotes / Brackets in OLV–ODV | Balanced Curly `“ ”` | `auditor_model` | `export_bible` Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 12`** | 31 | **26** (`26` / `26` / `26`) | 0 | **26** (`20` / `6`) | 0 / 0 | 0 | 2 (`12:9#14, 20#9`) | `31/31` (`1:1`) | 0 / 0 | 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 13`** | 19 | **11** (`11` / `11` / `11`) | 0 | **14** (`10` / `4`) | 0 / 0 | **1** (`13:16`: *Ketiv* `ההוא`, *Qere* `הַהִיא` ✓) | 0 | `18/19` (**`-1` whole ch.**; `13:19` empty) | 0 / 0 | 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 14`** | 29 | **11** (`11` / `11` / `11`) | 0 | **10** (`10` / `0`) | 0 / 0 | 0 *(1 Qere Perpetuum: `14:28#10` `הַהִוא`)* | 2 (`14:27#11, 29#8`) | `28/29` (**`-1` across `14:14–29`**; `14:29` empty) | 0 / 0 | 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 15`** | 23 | **15** (`15` / `15` / `15`) | 0 | **11** (`11` / `0`) | 0 / 0 | 0 | 7 (`15:6, 7, 12, 13, 16[2×], 18`) | `23/23` (`1:1`) | 0 / 0 | 100% | `""` | `0 errors, 0 warnings` |
| **TOTAL** | **102** | **63** (`63` / `63` / `63`) | **0** | **61** (`51` / `10`) | **0 / 0** | **1** | **11** | **`100/102`** | **0 / 0** | **100%** | **`""`** | **`0 errors, 0 warnings`** |

- **`H3069`/`H3050`/`H136`/`H113`/`H410`/`H5945`:** Strictly `0` across all 4 chapters.
- **Foreign `gods` lowercase verification (all 10×):** Confirmed lowercase `gods` across all 3 tiers at `12:2, 3, 30 [2×], 31 [2×]; 13:3, 7, 8, 14`.
- **`ODV` style gates:** `0` occurrences of `\bshall\b`, `0` English contractions, `0` stray markdown `*`/`_`, `0` doubled adjacent words across all 102 verses.
- **Short-verse word-count ratios (`0.85–4.20` gate):**
  - `DEU 12:4` (5 tok): OAV `11w (2.20)`, OLV `10w (2.00)`, ODV `12w (2.40)` — PASS.
  - `DEU 14:3` (4 tok): OAV `8w (2.00)`, OLV `6w (1.50)`, ODV `7w (1.75)` — PASS.
  - `DEU 14:11` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `6w (1.50)` — PASS.
  - `DEU 14:13` (5 tok): OAV `14w (2.80)`, OLV `11w (2.20)`, ODV `9w (1.80)` — PASS.
  - `DEU 14:14` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `4w (1.00)` — PASS.
  - `DEU 14:16` (5 tok): OAV `10w (2.00)`, OLV `9w (1.80)`, ODV `9w (1.80)` — PASS.
  - `DEU 14:17` (5 tok): OAV `11w (2.20)`, OLV `8w (1.60)`, ODV `8w (1.60)` — PASS.
  - `DEU 14:18` (5 tok): OAV `16w (3.20)`, OLV `13w (2.60)`, ODV `11w (2.20)` — PASS.
  - `DEU 14:20` (4 tok): OAV `8w (2.00)`, OLV `7w (1.75)`, ODV `7w (1.75)` — PASS.
  - `DEU 15:1` (5 tok): OAV `13w (2.60)`, OLV `12w (2.40)`, ODV `14w (2.80)` — PASS.

---

## 2. Itemized Surgical Edits Applied (7 Edits)

| # | Ref | Field | Before | After | Source-Verified Rationale |
| :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | `DEU 12:5` | `analytical` | `...and you [sg.] shall come there.` | `...and you [sg.] shall come there,` | `DEU 12:6` `analytical` begins lowercase `and you [pl.] shall bring there...`; period→comma fixes the cross-verse handoff and aligns `OAV` with `OLV`/`ODV`. |
| 2 | `DEU 12:17` | `exegetical_note` | `shifts two pronouns to 2mp.` | `shifts one verb (εὔξησθε) and one pronoun (ὑμῶν) to 2mp.` | Actual Swete LXX `12:17` reads `ὅσας ἂν εὔξησθε` (2mp **verb**) and `τὰς ὁμολογίας ὑμῶν` (2mp **pronoun**), while keeping `σου` elsewhere. |
| 3 | `DEU 12:31` | `exegetical_note` | `Swete LXX omits Κύριος on the first occurrence` | `Swete LXX omits Κυρίῳ on the first occurrence` | MT reads `לַיהוָה אֱלֹהֶיךָ` (dative, matching `12:4` `Κυρίῳ τῷ θεῷ ὑμῶν`), so the omitted Greek token is dative `Κυρίῳ`, not nominative `Κύριος`. |
| 4 | `DEU 13:4` | `exegetical_note` | `shifts תִשְׁמַע to 2mp ἀκούσεσθε and omits Κύριον before the second ‘your God’ (τὸν θεὸν ὑμῶν).` | `shifts תִשְׁמַע to 2mp ἀκούσεσθε, shifts the first ‘your God’ and ‘your heart’ from 2mp to 2ms σου, and omits Κύριον before the second ‘your God’ (τὸν θεὸν ὑμῶν).` | Actual Swete LXX `13:3` (slot `13:3` under `-1` offset) reads `κύριος ὁ θεός σου` and `ἐξ ὅλης τῆς καρδίας σου` (both 2ms `σου` vs. MT 2mp). |
| 5 | `DEU 13:6` | `exegetical_note` | `whose personal Greek rendering Paul echoes in 1 Cor 5:13!` | `; compare Paul’s citation of the same personal rendering τὸν πονηρὸν ἐξ ὑμῶν αὐτῶν in 1 Cor 5:13, using ἐξάρατε from the parallel LXX verses such as 17:7; 21:21; 22:21!` | Swete LXX `13:5` reads `ἀφανιεῖς τὸν πονηρὸν ἐξ ὑμῶν αὐτῶν`, whereas `1 Cor 5:13` reads `ἐξάρατε` (matching LXX `17:7; 21:21; 22:21`, etc.); clarifies the exact verbal match. |
| 6 | `DEU 14:16` | `analytical` | `and the barn-owl [white-owl];` | `and the barn-owl [water-hen];` | Aligns `OAV` bracketed alternate verbatim with `LEV 11:18` (`barn-owl [water-hen]`) and `brief_12_26.md` §3.1 (`OAV: barn-owl [water-hen]`). |
| 7 | `DEU 15:22` | `exegetical_note` | `with disjunctive ἤ (‘as a gazelle or a deer’)` | `with disjunctive ἢ (‘as a gazelle or a deer’)` | Matches exact grave accent in Swete LXX `15:22` (`ὡς δορκάδα ἢ ἔλαφον·`). |

---

## 3. Key Crux, Text-Critical & Offset Verification

### 3.1 `DEU 12` (Centralization, Slaughter & Boundary)
- **`12:5`:** MT/LXX `יִבְחַר` (`will choose`) vs. SP `בחר` (`has chosen` — Mount Gerizim) and OT hapax `לְשִׁכְנוֹ` (`H7933`, `his dwelling-place`) accurately translated and documented; LXX `ἐν μιᾷ τῶν πόλεων ὑμῶν` / `ἐπικληθῆναι` verified against `data/ot/DEU/ch_12.json`.
- **`12:6, 27`:** Swete LXX Codex `B` homoioteleuton minuses verified verbatim against `lxx_text`.
- **`12:15, 22`:** `צְבִי` (`H6643b`) rendered `gazelle` (OSHB `beauty; honour` overridden).
- **`12:23`:** `כִּי הַדָּם הוּא הַנָּפֶשׁ` preserved (`the blood is the life`).
- **`Eng 12:32 = MT 13:1`:** Chapter-division boundary documented at both `12:1`, `12:31`, and `13:1`.
- **`12:30`:** Nested direct speech quotes properly balanced; foreign `gods` lowercase.

### 3.2 `DEU 13` (Whole-Chapter `-1` Swete LXX Offset Verified!)
- Every single `exegetical_note` in `ch_13.json` (`13:1`–`13:19`) was cross-checked directly against `data/ot/DEU/ch_13.json` `lxx_text`. **ZERO misattributed Swete LXX notes!** `13:19` unpopulated slot (`has_lxx_text: false`) properly explained (`LXX 13:18`).
- **`13:1#16`:** `מִמֶּנּוּ` (`Sp3ms`) correctly rendered `from it`.
- **`13:3#15`:** `וְנָעָבְדֵם` OSHB `HC/VHi1cp/Sp3mp` tag anomaly verified and explained.
- **`13:6`:** `וּבִעַרְתָּ` rendered `purge` (OSHB `be brutish` overridden); `1 Cor 5:13` note sharpened (Edit #5).
- **`13:7`:** LXX `13:6` (`ἐκ πατρός σου ἢ ἐκ μητρός σου`), SP, and `4Q30` expansion accurately documented.
- **`13:10`:** MT `killing you [sg.] shall surely kill him` / `surely kill him` / `put him to death` faithfully rendered; major Swete LXX `13:9` variant `ἀναγγέλλων ἀναγγελεῖς περὶ αὐτοῦ` (`report`) verified and documented.
- **`13:14`:** Inner nested curly single quotes (`‘Let us go and serve other gods’`) verified balanced in `OAV`.
- **`13:16` (*Eng `13:15`*):** Source `ketiv_qere: [{'ketiv': 'ההוא', 'qere': 'הַהִיא'}]`; all 3 primary tiers follow *Qere* (`that city`), both *Ketiv* and *Qere* documented in `exegetical_note`.
- **`13:18`:** `רַחֲמִים` rendered `compassion [mercy]` / `mercy ... compassion` (OSHB `womb` overridden).

### 3.3 `DEU 14` (`LEV 11` Animal Harmonization & `14:14–29` `-1` Swete LXX Offset Verified!)
- **`14:2`:** `סְגֻלָּה` (`H5459`) locked as `treasured-possession` / `treasured possession`.
- **`14:4–20` ↔ `LEV 11`:** Every shared animal verified word-for-word against `translations/ot/LEV/ch_11.json`: `camel`, `hare`, `rock hyrax` (order swap vs. `LEV 11:5–6` documented), `pig`, `eagle`, `bearded vulture`, `black vulture`, `buzzard`/`falcon`/`kite` (`14:13` `ד`/`ר` doublet + SP/LXX 2-bird variant documented), `raven` (`14:14` Codex `B` omission!), `ostrich`/`nighthawk`/`seagull`/`hawk` (`14:15#9` OSHB `flower` overridden), `little owl`/`great owl`/`barn owl` (`14:16`, Edit #6 harmonized `OAV` `[water-hen]`; OSHB `strident` & `chameleon` overridden), `desert owl`/`carrion vulture`/`cormorant`, `stork`/`heron`/`hoopoe`/`bat`.
- **`14:14–29` Swete LXX `-1` Offset:** Every single Greek citation and offset claim (`14:14`→`14:29`) cross-checked verbatim against `data/ot/DEU/ch_14.json` `lxx_text`. **ZERO misattributed Swete LXX notes!** `14:29` empty slot (`has_lxx_text: false`) properly documented.
- **`14:21`:** `young goat` in its mother’s milk (`גְּדִי` vs. LXX `ἄρνα` *lamb* documented); `גֵּר` (`resident alien`) vs. `נָכְרִי` (`foreigner`) sharp.
- **`14:28`:** `14:28#10` `הַהִוא` *Qere Perpetuum* verified and documented.

### 3.4 `DEU 15` (Sabbatical Release, Poor Laws & Servant Liberation)
- **`15:1`:** `שְׁמִטָּה` (`H8059`) rendered `remission [release]` / `release` / `cancellation of debts`.
- **`15:4` vs. `15:11`:** Ideal/reality tension (`Acts 4:34` / `Matt 26:11; Mark 14:7; John 12:8`) accurately documented.
- **`15:6, 7, 12, 13, 16 [2×], 18`:** All 7 `Sp2fs` pausal forms accurately rendered as `2ms` (`you`) and documented.
- **`15:12–18`:** Equal female emancipation (`הָעִבְרִי אוֹ הָעִבְרִיָּה`; `15:17` `וְאַף לַאֲמָתְךָ תַּעֲשֶׂה־כֵּן`) and `15:14` `הַעֲנֵיק תַּעֲנִיק` (`furnishing-liberally` / `furnish him liberally` / `Supply them generously`) preserved accurately.
- **`15:22`:** `צְבִי` rendered `gazelle` (OSHB `beauty; honour` overridden); LXX accent fixed (`ἤ`→`ἢ`, Edit #7).

---

## 4. Strict Anti-Lacuna Qumran DSS Audit (`brief_12_26.md` §7.1)

Every scroll citation across all 102 `exegetical_note` fields was checked automatically and manually:

| Scroll | Verified Bounds (`DEU 12–15`) | Actual Verses Cited in `ch_12..15.json` | Status |
| :--- | :--- | :--- | :---: |
| **`4QpaleoDeutʳ` (`4Q45`)** | `12:1–3, 5, 10–12, 22–23`; `13:19`; `14:1–2, 4–5, 19, 21–22, 26–29`; `15:4–6, 8–10` | `12:1–3, 5, 10–12, 22–23`; `13:19`; `14:1–2, 4–5, 19, 21–22, 26–29`; `15:4–6, 8–10` | **PASS (100% exact)** |
| **`4QDeutᶜ` (`4Q30`)** | `12:18–19, 26, 30–31`; `13:5–7, 11–12, 16`; `15:1–5, 15–19` | `12:18–19, 26, 30–31`; `13:5–7, 11–12, 16`; `15:1–5, 15–19` | **PASS (100% exact)** |
| **`1QDeutᵃ` (`1Q4`)** | `13:1–6, 13–14`; `14:21–26` | `13:1–6, 13–14`; `14:21–26` | **PASS (100% exact)** |
| **`1QDeutᵇ` (`1Q5`)** | `15:14–15` | `15:14–15` | **PASS (100% exact)** |
| **Excluded / Lacunose Scrolls** (`4Q28, 4Q29, 4Q31, 4Q32, 4Q33, 4Q34, 4Q35, 4Q36, 4Q37, 4Q38a, 4Q41, 4Q43, 4Q44, 4Q46, 4Q122, 4QPhyl, Nash, 2Q10, 2Q11, 2Q12, 5Q1, Mas1c`) | **ZERO** extant text in `DEU 12–15` | **ZERO** citations anywhere in `ch_12..15.json` | **PASS (0 violations)** |

---

## 5. Final Clean-Room & Scope Sign-Off
- **Untouched files:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..11.json`, `DEU/ch_16..34.json`, `data/ot/glossary_pentateuch.json`.
- **Modified files:** `translations/ot/DEU/ch_12.json`, `ch_13.json`, `ch_14.json`, `ch_15.json` (`auditor_model: ""` preserved on all 4).
- **Pass 2A Verdict:** **PASS — READY FOR PASS 2B (Literary / Clean-Room Audit) & PASS 3 (Blind Back-Translation + Stamp).**
