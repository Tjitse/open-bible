# Pass 2A Fidelity & Lexical Audit — 2 Samuel 1–3 (`2SA 1–3`)

> **Governance:** Strictly bound by `CHARTER.md` (v2.0), `data/ot/2SA/brief_2SA.md`, and `data/ot/glossary_historical.json` (183 locked terms). Clean-room sources only: **MT/WLC** (`data/ot/2SA/ch_01..03.json`), **Swete LXX (Codex Vaticanus [B], Old Greek `ββ` section)**, **BDB (1906) / Strong’s (1894)**, and verified **`4QSamᵃ` (`4Q51`, *DJD XVII*)** extant bounds.
>
> **Scope:** `translations/ot/2SA/ch_01.json` through `ch_03.json` (**3 chapters, 98 verses, 1,539 WLC tokens**). `auditor_model` intentionally preserved as `""` (stamped only at Pass 3).

---

## 1. Executive Summary & Hard-Lock Scorecard

| Verification Gate | Required Lock | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `3` ch / `98` vv (`27 + 32 + 39`) | `3` ch / `98` vv (`27 + 32 + 39`) | **PASS** |
| WLC Tokens | `1,539` (`367 + 516 + 656`) | `1,539` (`367 + 516 + 656`) | **PASS** |
| Divine Name (`H3068`) | `11 / 11 / 11` (`ch_01`: 3, `ch_02`: 4, `ch_03`: 4) | `OAV` YHWH `11`, `OLV` Yahweh `11`, `ODV` Yahweh `11`; `0` all-caps `LORD` | **PASS** |
| `H3069` / `H136` / `H430` | `0 / 0 / 3` (`2:27, 3:9, 3:35`) | `0 / 0 / 3` verified against token tags | **PASS** |
| Poetry Lock `1:19–27` | `9` vv, `OAV = OLV = ODV = [2,4,3,3,4,3,2,3,2] = 26` lines | Exact `[2,4,3,3,4,3,2,3,2] = 26` lines (`is_poetry: true`) | **PASS** |
| Poetry Lock `3:33–34` | `2` vv, `OAV = OLV = ODV = [2,4] = 6` lines | Exact `[2,4] = 6` lines (`is_poetry: true`) | **PASS** |
| Non-Poetic Verses | All other `87` vv `is_poetry: false`, `0` `\n` | `87 / 87` `is_poetry: false`, `0` `\n` | **PASS** |
| `3:29` `H6879` Hard Lock | `skin disease` in all 3 tiers; `0` `leper*` | Present in `OAV`, `OLV`, `ODV`; `0` `leper`/`lepers`/`leprous`/`leprosy` anywhere | **PASS** |
| *Ketiv/Qere* Registry | `9 / 9` (`1:8, 11, 16; 2:23; 3:2, 3, 12, 15, 25`) | `9 / 9` follow *Qere* in main tiers & document both `Ketiv` and `Qere` in notes | **PASS** |
| `3:12` `Sp2fs` Mis-Tag | Pausal `2ms` override (`עִמָּךְ`) | Masculine singular in all 3 tiers; OSHB `Sp2fs` mis-tag documented | **PASS** |
| Swete LXX Alignment | `98 / 98` (`27 + 32 + 39`, OG `ββ` section) | `98 / 98` aligned; Greek citations verified against `lxx_text` | **PASS** |
| Qumran / DSS Bounds | `4Q51` extant only; `0` `4Q52` / `1Q7` / `4Q53` | `4Q51` cited only within extant spans (`1:19–27` marked lacunose); `0` forbidden scrolls | **PASS** |
| Glossary Compliance | `glossary_historical.json` (`183` locked terms) | All `38` occurring Strong’s lemmas checked across `OAV`/`OLV`/`ODV` | **PASS** |
| Hygiene & Formatting | `0` ASCII quotes, balanced curly quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` `shall`/contractions in `ODV`, ratios `[0.85, 4.20]` | All clean; ratios `[1.54–3.00]` (`ch_01`), `[1.29–2.88]` (`ch_02`), `[1.46–3.50]` (`ch_03`) | **PASS** |
| Internal Metadata Leak | `0` `brief_*.md`, `has_lxx_text`, `CHARTER.md`, `JSON`, `offset` | `0` hits across all `98` `exegetical_note` fields | **PASS** |
| `export_bible.audit_ot_chapter` | `0` errors, `0` warnings on `ch_01..03` | `ch_01`: `(0, 0)`, `ch_02`: `(0, 0)`, `ch_03`: `(0, 0)` | **PASS** |
| `auditor_model` Field | Strictly `""` | `""` on `ch_01`, `ch_02`, `ch_03` | **PASS** |

---

## 2. Itemized Surgical Edits Applied (`4` Fixes Across `3` Chapters)

Every edit below was verified directly against WLC/MT morphology, Swete LXX (B), BDB, and *DJD XVII* (`4Q51`). No speculative or stylistic churn was introduced.

| # | Ref | File & Field | Before | After | Source Rationale |
|---:|---|---|---|---|---|
| 1 | `2SA 1:21` | `ch_01.json` — `literary` & `dynamic` (colon 3) | `OLV`: `the shield of Saul, anointed with oil no more.`<br>`ODV`: `even the shield of Saul, never again anointed with oil.` | `OLV`: `the shield of Saul, left unanointed with oil.`<br>`ODV`: `even Saul’s own shield, not anointed with oil.` | MT `בְּלִי מָשִׁיחַ בַּשָּׁמֶן` (*not anointed with oil*; Swete LXX `οὐκ ἐχρίσθη ἐν ἐλαίῳ`) negates state without temporal `עוֹד` (*no more / never again*). Removes temporal over-translation while preserving locked `H4899` root (`anointed`) and exact `3`-line colon count. |
| 2 | `2SA 2:13` | `ch_02.json` — `literary` | `There they sat down facing one another—one side on this side of the pool, and the other on that side of the pool.` | `There they sat down together—one group on this side of the pool, and the other on that side.` | Eliminates awkward lexical echo (`one side on this side`) and restores literal rendering of `יַחְדָּו` (`together`) while keeping crisp formal cadence for `אֵלֶּה עַל־הַבְּרֵכָה מִזֶּה וְאֵלֶּה עַל־הַבְּרֵכָה מִזֶּה`. |
| 3 | `2SA 3:3` | `ch_03.json` — `exegetical_note` | `‘Daluia’—reflecting a shared graphic link with ‘Daniel’ and/or 4QSamᵃ’s preservation of the alternative form).` | `‘Daluia’—directly corroborated by 4QSamᵃ [4Q51], which preserves the opening consonants דל before a lacuna, and graphically close to ‘Daniel’ in Chronicles).` | Replaces vague hedging (`and/or`) with exact *DJD XVII* witness precision: `4Q51` preserves initial `דל[...]` directly corroborating Swete LXX (B) `Δαλουιά` against MT `כִלְאָב`. |
| 4 | `2SA 3:34` | `ch_03.json` — `dynamic` (line 1) | `Your hands were never tied behind you,` | `Your hands were never tied,` | Removes unattested visual expansion (`behind you`) lacking any counterpart in MT `יָדֶךָ לֹא־אֲסֻרוֹת` or Swete LXX (B) `αἱ χεῖρές σου οὐκ ἐδέθησαν`; sharpens poetic parallelism with line 2 and keeps exact `4`-line count. |

---

## 3. Token-Level & Crux Verification Highlights

### Chapter 1 (`2SA 1:1–27`, `367` tokens, `3× H3068`, `3/3` K/Q, `1:19–27` Poetry)
- **WLC Paragraph Starts (`[1, 13, 17]`):** Verified exact match to `data/ot/2SA/ch_01.json`.
- **`1:1–16` Narrative & OSHB Overrides:** Verified collective `הָעֲמָלֵק` (`1:1`), `אֲדָמָה` vs `אֶרֶץ` (`1:2`), `H7586` `Saul` / `H3083` `Jonathan` / `H5971` `people` / `H5921` `upon/over/for` / `H7218` `head` overrides across all verses.
- **`1:9` Hapax `הַשָּׁבָץ` (`H7661`):** Verified accurately rendered (`OAV` *convulsion [agony]*, `OLV` *deadly agony*, `ODV` *terrible dizziness*), OSHB gloss bleed-over flagged, and Swete LXX (B) `σκότος δεινόν` accurately cited.
- **`1:18` Superscription:** *Song of the Bow* (`קָשֶׁת`) and *Book of Jashar* (`סֵפֶר הַיָּשָׁר`) accurately rendered; `OAV` transparently brackets `[the]` and `[Jashar]`; Swete LXX (B) omission of `קָשֶׁת` and `βιβλίου τοῦ εὐθοῦς` verified.
- **`1:19–27` David’s Lament (`9` vv / `26` lines `[2,4,3,3,4,3,2,3,2]`):** Every colon boundary verified against Masoretic *atnah* and parallelism. Verified `1:19` `הַצְּבִי` (*glory/gazelle* wordplay) & `בָּמוֹתֶיךָ` (*heights*, not cultic *high places*); `1:20` double bicolon & `ἀλλόφυλοι`; `1:21` `שְׂדֵי תְרוּמֹת` & `בְּלִי מָשִׁיחַ` (**edited in `OLV`/`ODV`**); `1:22–25` gender shift (`הַמַּלְבִּשְׁכֶם`/`לְבוּשְׁכֶן`) & refrain; `1:26` `נִפְלְאַתָה` & Jonathan’s covenantal love; `1:27` closing *qinah* bicolon. Explicitly notes `1:19–27` is lacunose in `4Q51`.

### Chapter 2 (`2SA 2:1–32`, `516` tokens, `4× H3068`, `1× H430`, `1/1` K/Q, `0` Poetry)
- **WLC Paragraph Starts (`[1, 5, 8, 10, 12]`):** Verified exact match.
- **`2:1–7` Hebron Anointing & Jabesh-gilead:** Verified `H3068` (`2:1 [2×], 2:5, 2:6`), `H2617` `חֶסֶד` (`2:5–6`), `H3651` `כֵן` override (`2:1`), and Swete LXX (B) `2× καί γε` (`2:6–7`) inside the OG `ββ` section.
- **`2:8–11` *Ish-bosheth* vs *Eshbaal*:** `Ish-bosheth` consistently retained in primary tiers; *Eshbaal* dysphemism parallel (`1 Chr 8:33; 9:39`) and `2:9` geographical crux (`הָאֲשׁוּרִי`) + `אֶל`/`עַל` (`3×`/`3×`) verified.
- **`2:12–16` Pool of Gibeon & *Helkath-hazzurim*:** `2:13` `OLV` tightened (**Edit #2**); `2:16` `חֶלְקַת הַצֻּרִים` and Swete LXX (B) `Μερὶς τῶν ἐπιβούλων` verified.
- **`2:17–32` Asahel, Pursuit & Return:** Verified `2:23` K/Q (`תחתו`/`תַּחְתָּיו`), `2:27` sole `H430` (`הָאֱלֹהִים`) and both syntactic readings of Joab’s counterfactual oath, `2:28` `שׁוֹפָר` (`σάλπιγγι`), `2:29` `עֲרָבָה`/`הַבִּתְרוֹן` & Swete `εἰς δυσμάς`, `2:30` split-token `עֲשָׂה־אֵל` (`H6214 + H410`) and Swete `2:30–31` displacement of `καὶ Ἀσαήλ`, and `2:32` `H6913` `tomb` (distinct from `Sheol`).

### Chapter 3 (`2SA 3:1–39`, `656` tokens, `4× H3068`, `2× H430`, `5/5` K/Q, `3:33–34` Poetry, `3:29` `skin disease` Lock)
- **WLC Paragraph Starts (`[1, 2, 6, 12, 14, 31, 33, 38]`):** Verified exact match.
- **`3:1–5` Hebron Sons:** Verified K/Q `3:2` (`וילדו`/`וַיִּוָּלְדוּ`) & `3:3` (`לאביגל`/`לַאֲבִיגַיִל`); tightened `4Q51` `דל` note (**Edit #3**); Swete `Δαλουιά` (`3:3`) and `Ὀρνείλ` (`3:4`) verified.
- **`3:6–21` Abner’s Defection & Michal:** Verified `3:7` implicit MT subject (`OAV` `[Ish-bosheth]`) + `4Q51` explicit *Ish-bosheth* + Swete `Μεμφιβόσθε`; `3:8` `H2617` `חֶסֶד`; `3:9` `H430` + `H3068`; `3:12` K/Q (`תחתו`/`תַּחְתָּיו`) + **`Sp2fs` pausal `2ms` override (`עִמָּךְ`)**; `3:15` K/Q (`לוש`/`לָיִשׁ`); `3:18` `H3068` + `הוֹשִׁיעַ`/`אוֹשִׁיעַ` crux transparently handled in `OAV`.
- **`3:22–30` Assassination & Curse:** Verified `3:25` K/Q (`מבואך`/`מוֹבָאֶךָ`), `3:27` hapax `בַּשֶּׁלִי` (`H7987`), `3:28` `H3068`, and **`3:29` `H6879` `וּמְצֹרָע` hard lock (`skin disease` in all 3 tiers; `0` `leper*`; Swete LXX `λεπρός` noted transparently)**.
- **`3:31–39` Burial, Lament & Royal Epilogue:** **`3:33–34` exact `[2,4] = 6` line parity** (`3:34` `ODV` line 1 tightened — **Edit #4**); Swete `Ναβάλ` (`3:33, 3:34`) verified; `3:35` `H430` + `לְהַבְרוֹת`; `3:38` `H8269` `שַׂר`; `3:39` `H3068` + `2× H7451` + `רַךְ` (Swete `συγγενής`).

---

## 4. *Ketiv/Qere* Compliance Table (`9 / 9`)

| # | Ref | *Ketiv* | *Qere* (Main Tiers) | Tiers Follow *Qere*? | Both Noted in `exegetical_note`? |
|---:|---|---|---|:---:|:---:|
| 1 | `1:8` | `ויאמר` | `וָאֹמַר` | YES (`I said / replied / told`) | YES |
| 2 | `1:11` | `בבגדו` | `בִּבְגָדָיו` | YES (`his garments / clothes`) | YES |
| 3 | `1:16` | `דמיך` | `דָּמְךָ` | YES (`Your blood`) | YES |
| 4 | `2:23` | `תחתו` | `תַּחְתָּיו` | YES (`in-his-place / on the spot`) | YES |
| 5 | `3:2` | `וילדו` | `וַיִּוָּלְדוּ` | YES (`were born`) | YES |
| 6 | `3:3` | `לאביגל` | `לַאֲבִיגַיִל` | YES (`Abigail`) | YES |
| 7 | `3:12` | `תחתו` | `תַּחְתָּיו` | YES (`in-his-place / on his behalf`) | YES |
| 8 | `3:15` | `לוש` | `לָיִשׁ` | YES (`Laish`) | YES |
| 9 | `3:25` | `מבואך` | `מוֹבָאֶךָ` | YES (`your coming-in / movements`) | YES |

---

## 5. Final Verification Output

Post-edit execution of `export_bible.audit_ot_chapter('2SA', c, src_ch, tr_ch)` and independent Python gate checks:

```text
2SA ch_01: errs=0 warns=0 auditor_model='' poet=[(19, 2, 2, 2), (20, 4, 4, 4), (21, 3, 3, 3), (22, 3, 3, 3), (23, 4, 4, 4), (24, 3, 3, 3), (25, 2, 2, 2), (26, 3, 3, 3), (27, 2, 2, 2)] non_poet_nl=[]
  word ratios range across all 3 tiers: [1.54, 3.00]
2SA ch_02: errs=0 warns=0 auditor_model='' poet=[] non_poet_nl=[]
  word ratios range across all 3 tiers: [1.29, 2.88]
2SA ch_03: errs=0 warns=0 auditor_model='' poet=[(33, 2, 2, 2), (34, 4, 4, 4)] non_poet_nl=[]
  word ratios range across all 3 tiers: [1.46, 3.50]
```

- **Status:** **PASS 2A APPROVED — READY FOR PASS 2B / PASS 3.**
- **Files Modified:** Only `translations/ot/2SA/ch_01.json`, `ch_02.json`, `ch_03.json`, plus this report (`exports/audit/OT_2SA_01_03_fidelity_audit.md`).
