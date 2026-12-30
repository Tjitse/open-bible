# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Judges 1–5 (`JDG 1–5`)

> **Auditor Role:** Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Auditor
> **Scope:** `json/ot/JDG/ch_01.json` through `ch_05.json` (`5` chapters, `145` verses, `2,159` WLC tokens)
> **Governance:** `CHARTER.md` v2.0, `data\ot\JDG\brief_JDG.md`, `data\ot\glossary_historical.json`, `OT_JDG_01_05_fidelity_audit.md`, and `OT_JDG_01_05_literary_audit.md`
> **Stage 1 Blind Scratch File:** `<local-path>`
> **Final `auditor_model` Stamp (all 5 chapters):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
> **Final Gate Status:** **PASS — `0` errors, `0` warnings** across all `5` chapters (`export_bible.audit_ot_chapter`) and **exact `101 / 101 / 101` poetic cola parity** on `JDG 5:2–31`.

---

## 1. Per-Chapter Quantitative & Final Hard-Lock Verification

| Ch | Verses | `is_poetry` (prose / poetic) | Poetic Lines (`OAV`/`OLV`/`ODV`) | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` | K/Q (v/p) | ASCII / `[..]` (`OLV`/`ODV`) / MD notes / `ODV` `shall`+contr | `check_curly_balance` | `audit_ot_chapter` | Pass 3 Edits |
|---:|---:|---|---:|---:|---:|---:|---|---|---|---:|
| 1 | 36 | 36 / 0 | 0 | 5 / 5 / 5 | 0 | 1/1 (`1:27`) | `0 / 0 / 0 / 0` | `[]` (all 3 tiers) | `0 err / 0 warn` | 2 + stamp |
| 2 | 23 | 23 / 0 | 0 | 23 / 23 / 23 | 0 | 0/0 | `0 / 0 / 0 / 0` | `[]` (all 3 tiers) | `0 err / 0 warn` | 1 + stamp |
| 3 | 31 | 31 / 0 | 0 | 15 / 15 / 15 | 0 | 0/0 | `0 / 0 / 0 / 0` | `[]` (all 3 tiers) | `0 err / 0 warn` | 2 + stamp |
| 4 | 24 | 24 / 0 | 0 | 8 / 8 / 8 | 0 | 1/1 (`4:11`) | `0 / 0 / 0 / 0` | `[]` (all 3 tiers) | `0 err / 0 warn` | 1 + stamp |
| 5 | 31 | 1 / 30 | **101 / 101 / 101** | 14 / 14 / 14 | 0 | 0/0 | `0 / 0 / 0 / 0` | `[]` (all 3 tiers) | `0 err / 0 warn` | 2 + stamp |
| **Total** | **145** | **115 / 30** | **101 / 101 / 101** | **65 / 65 / 65** | **0** | **2/2** | **`0 / 0 / 0 / 0`** | **100% balanced** | **`0 err / 0 warn`** | **8 + 5 stamps** |

### Preserved Pass 2A/2B Hard Locks
- **`H3068` (`YHWH` / `Yahweh`):** `65 / 65 / 65` (`ch_01`: 5, `ch_02`: 23, `ch_03`: 15, `ch_04`: 8, `ch_05`: 14); `0` all-caps `LORD`.
- **`5:8` `H430` (`אֱלֹהִים חֲדָשִׁים`):** Strictly lowercase foreign **`new gods`** across all three tiers (`OAV`, `OLV`, `ODV`).
- **Poetry & 101-Line Cola Lock:** `ch_01..04` (`114` vv) and `5:1` (`1` v) strictly `is_poetry: false` with `0` `\n`; `5:2–31` (`30` vv) strictly `is_poetry: true` with exact `101 / 101 / 101` line parity matching `brief_JDG.md` §4.2 (`5:31` = `3` lines). Zero `\n` added or removed.
- ***Ketiv/Qere* (`2/2`):** `1:27` (*Qere* `inhabitants of Dor`) and `4:11` (*Qere* `Zaanannim`) follow *Qere* in primary tiers with both `Ketiv` and `Qere` retained in `exegetical_note`.
- **`3:16` `OLV`:** Retains `a short cubit long` (`גֹּמֶד`, `H1574`).
- **Note on `check_curly_balance` vs Ch 2 trailing apostrophes:** `export_bible.check_curly_balance` returns `[]` on all 15 chapter×tier strings. Ch 2 `literary` (`fathers’`, `enemies’`) and `dynamic` (`ancestors’`) contain standard plural possessive apostrophes (`2:12`, `2:18`), with exact paired inner quotes (`2:1–3`).

---

## 2. Stage 2 Surgical Edits Applied (`8` edits across `5` chapters)

| # | File | Ref & Field | Before | After | Blind Flag & Source-Verified Rationale |
|---:|---|---|---|---|---|
| 1 | `ch_01.json` | `1:4` `literary` (`OLV`) | `…ten thousand of their men.` | `…ten thousand men.` | Blind flag caught unattested possessive `"their"` creating mild pronoun clutter next to `"into their grasp"`. MT reads simply `עֲשֶׂרֶת אֲלָפִים אִישׁ` (*ten thousand men*). |
| 2 | `ch_01.json` | `1:36` `dynamic` (`ODV`) | `The Amorite boundary stretched from Scorpion Pass at Sela and ran northward from there.` | `The Amorite boundary stretched from Scorpion Pass, running upward from Sela.` | Blind flag caught `OLV`↔`ODV` directional drift. MT reads `מֵהַסֶּלַע וָמָעְלָה` (*from Sela and upward*), not `"at Sela"` or unambiguously `"northward"`. |
| 3 | `ch_02.json` | `2:10` `literary` (`OLV`) | `Every member of that generation too was gathered to their fathers;` | `That whole generation too was gathered to its fathers;` | Blind flag caught sg./pl. English mismatch (`"Every member … their"`). MT reads `כָּל־הַדּוֹר הַהוּא נֶאֶסְפוּ אֶל־אֲבוֹתָיו` (*all that generation … to its/his fathers*). |
| 4 | `ch_03.json` | `3:20` `literary` (`OLV`) | `At that, he rose from his throne.` | `At that, the king rose from his throne.` | Blind flag caught abrupt subject shift after `"Ehud"`. Clarifies `"the king"` (matching `ODV`) while retaining zero commercial echo. |
| 5 | `ch_03.json` | `3:26` `literary` (`OLV`) | `…beyond the sculpted stones…` | `…beyond the carved stones…` | Blind flag caught landmark inconsistency across `3:19` (`carved stones`) vs `3:26` (`sculpted stones`) for identical Hebrew `הַפְּסִילִים` (`H6456`). Harmonized to `carved stones`. |
| 6 | `ch_04.json` | `4:3` `exegetical_note` | *(ended with)* `…utter military helplessness. Contains H3068 #3 of 8 in ch. 4.` | *(inserted)* `Hebrew לוֹ (‘to him’) and הוּא (‘he’) are grammatically ambiguous: Jabin is the sovereign ruler, while Sisera is the immediately preceding proper name and field commander (cf. vv. 7, 13; reflected in ODV).` | Blind flag caught `OLV` (`he`) vs `ODV` (`Sisera`). Note now transparently accounts for the antecedent ambiguity in Hebrew syntax. |
| 7 | `ch_05.json` | `5:9` `literary` (`OLV`) line 2 | `to those among the people who volunteered freely—` | `with those among the people who volunteered freely—` | Blind flag caught broken Pass 2B preposition seam: `"My heart is with Israel’s commanders, / to those …"`. Restores grammatical poetic parallelism without altering line count (`3` lines). |
| 8 | `ch_05.json` | `5:16` `literary` (`OLV`) line 1 | `Why did you linger among the sheepfolds,` | `Why did you stay among the sheepfolds,` | Blind flag caught consecutive-verse repetition of `"linger"` (`5:16` `יָשַׁב` vs `5:17` `יָגוּר`). Distinguishes the two Hebrew roots without altering line count (`4` lines) or echoing ESV (`"sit still"`). |

---

## 3. Reconciled Blind Flags — No Change Needed (Verified Faithful / Documented)

- **`1:2` (`his hand` / `them`):** Collective sg. personification of Judah (`בְּיָדוֹ`) preserved in `OAV`/`OLV`; idiomatic pl. `"them"` natural in `ODV`.
- **`1:10–11` (`he` / `they`):** Faithful to MT singular `וַיֵּלֶךְ` in `1:11` (already explained in `1:11` note, noting Swete LXX `[B]` pluralizes).
- **`1:14–15` (`urged him`, `parting blessing`):** Matches `בְרָכָה` (`H1293` *parting gift/blessing*); genuine `2fs` `לָּךְ` noted.
- **`1:16` (`among the people`):** Faithful to MT `אֶת־הָעָם`; `ODV` `"Jericho,"` is a clean explanatory gloss for `City of Palms`.
- **`1:18` (affirmative capture):** Faithful to MT; `exegetical_note` documents Swete LXX `[B]` negative reading transparently.
- **`1:19` (`he`/`they`, `iron-fitted`):** Collective Judah sg. vs pl., accurate technical clarity in `ODV`.
- **`1:20` (`sons of Anak` / `Anakite clans`):** Explained in `1:20` note (referring to the three clans named in `1:10`).
- **`1:22` (`house` / `tribes`):** Collective `בֵּית יוֹסֵף` faithfully kept in `OAV`/`OLV`; clear `ODV` idiom.
- **`1:27` (object shift & K/Q):** Exact MT syntax (`Beth-shean… Taanach… inhabitants of Dor…`); *Qere* followed and both `Ketiv`/`Qere` cited in note.
- **`2:1, 3` (`forever`, `thorns` vs `adversaries`):** Both scholarly derivations of crux `לְצִדִּים` (`H6654`) explicitly documented in `2:3` note.
- **`2:13` vs `3:7` (`Ashtaroth` / `Asherahs`):** Reflects two distinct Hebrew nouns (`הָעַשְׁתָּרוֹת` in `2:13` vs `הָאֲשֵׁרוֹת` in `3:7`).
- **`2:17, 19, 23`:** All faithful to MT (`לֹא עָשׂוּ כֵן`, `מִמַּעַלְלֵיהֶם`, `מַהֵר`).
- **`3:1–2` (`OLV` appositive):** Faithful to MT structure; `ODV` clarifies antecedent (`Israelites`).
- **`3:10` (`Aram` vs `Aram-naharaim`):** Faithful to MT.
- **`3:16` (`short cubit` / `about eighteen inches`):** Hard lock preserved; `gōmed` range (~15–18 in.) documented in note.
- **`3:22–24` (`parshedonah`, `misderonah`, `covering his feet`):** Exact, dignified, documented.
- **`4:11` (`father-in-law` vs `brother-in-law`):** Intentional, documented in `4:11` note (`Num 10:29` Hobab son of Reuel/Jethro; *Qere* `Zaanannim`).
- **`4:21, 23` (`spent`/`exhausted`, `God`):** Accurate override of `H5774` (`וַיָּעַף` = `H5888`); `4:23` uses `אֱלֹהִים` (`H430`).
- **`5:1` (`Deborah sang, along with Barak`):** Preserves fem. sg. verb `וַתָּשַׁר` in `OAV`/`OLV`.
- **`5:2, 5, 7, 8, 10, 11, 13, 14, 23, 26, 27, 28, 30, 31`:** Every archaic Song of Deborah crux (`bi-pheroa' pera'ot`, `nazelu`, `perazon`, `'im yera'eh`, `mechatzetzim`, `yered sarid le-'addirim`, `shevet sofer`, `ba-gibborim`, `tishlachnah`, `shadud`, `raḥam raḥamatayim`, `le-tzawwe're shalal`, `your foes` / `those who love him`) verified accurate, unblinking, and thoroughly documented in `exegetical_note` with exact `101/101/101` cola parity locked.

---

## 4. Scope Compliance & Sign-Off
- **Modified files (strictly within scope):**
  - `json/ot/JDG/ch_01.json`
  - `json/ot/JDG/ch_02.json`
  - `json/ot/JDG/ch_03.json`
  - `json/ot/JDG/ch_04.json`
  - `json/ot/JDG/ch_05.json`
- **Artifacts written:**
  - `<local-path>`
  - `audit/BACKTRANS_JDG_01_05.md`
- **Untouched:** `glossary_pentateuch.json`, `glossary_historical.json`, `GEN–DEU`, `RUT`, `JOS`, `JDG/ch_06..21.json`, `1SA`, `data/nt/`, and `translations/nt/`.
- **Sign-Off:** **Judges 1–5 (`JDG 1–5`, 145 verses)** is **FINAL & APPROVED** across all 5 passes (`0` errors, `0` warnings).
