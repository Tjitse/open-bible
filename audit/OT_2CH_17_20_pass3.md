# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 17–20 (`B5`)

- **Scope:** `2CH` 17–20 (`101` prose verses, `1,559` WLC tokens)
- **Files Audited & Stamped:**
  - `translations/ot/2CH/ch_17.json` (`19` vv, `239` tokens)
  - `translations/ot/2CH/ch_18.json` (`34` vv, `558` tokens)
  - `translations/ot/2CH/ch_19.json` (`11` vv, `182` tokens)
  - `translations/ot/2CH/ch_20.json` (`37` vv, `580` tokens)
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit (Stage 1: English `analytical`/`literary`/`dynamic` extracted blindly prior to inspecting any source Hebrew/LXX/notes; Stage 2: MT/WLC token, morphology, Swete `LXX-B`, and `brief_2CH.md` verification)
- **Stamped `auditor_model`:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Gate Result:** **`([], [])` on all 4 chapters** via `export_bible.audit_ot_chapter`

---

## 1. Stage 1 — Blind Back-Translation Observations

English-only inspection of `OAV`, `OLV`, and `ODV` across `17:1–20:37` flagged the following candidates for Stage 2 source adjudication:

- **`20:1`** (*“sons of Ammon, and with them [some] of the Ammonites”*): Apparent redundancy — flagged to verify MT vs. `LXX` *Meunites*.
- **`20:2`** (*“from beyond the sea, from Aram”*): Geographically unexpected — flagged to verify MT `אֲרָם` vs. `אֱדוֹם`.
- **`20:25`** (*“goods and corpses and precious articles”* / `ODV` *“valuables on the corpses”*): Flagged to verify MT `פְּגָרִים` vs. `בְּגָדִים` and `LXX`.
- **`20:35`** (*“he acted-wickedly to do [so]”* vs. *“who acted wickedly”*): Flagged referent check (Ahaziah vs. Jehoshaphat).
- **`19:2`** (`OLV` *“wrath has gone out against you”*): Flagged potential over-translation of a verbless clause.
- **`20:16`** (`OLV` *“east of the wilderness of Jeruel”* vs. `OAV`/`ODV` *“facing”*): Flagged directional gloss.
- **`20:27`** (`OLV` *“returned ... returning”*): Flagged repetition to check against Hebrew cognate phrasing.
- **`20:37`** (`OLV` *“your work”* vs. `OAV` *“your works”*): Flagged number check on Hebrew noun.

---

## 2. Stage 2 — Quantitative, Lock & Hygiene Verification

| Check | 2CH 17 | 2CH 18 | 2CH 19 | 2CH 20 | Total / Status |
|---|---:|---:|---:|---:|---|
| Verses (`MT` = JSON) | 19 | 34 | 11 | 37 | **101 / 101** PASS |
| `H3068` (`OAV` `YHWH` / `OLV`+`ODV` `Yahweh` / `0` `LORD`) | 6 | 18 | 11 | 23 | **58 / 58** per-verse exact parity PASS |
| `H430` (`God`/`gods`) | 1 | 3 | 3 | 10 | **17 / 17** per-verse exact parity PASS |
| `H136` (`אֲדֹנָי`) | 0 | 0 | 0 | 0 | **0 / 0** PASS |
| `is_poetry: false` & `0` `\n` | 19/19 | 34/34 | 11/11 | 37/37 | **101 / 101** PASS (incl. `20:6–12, 15–17, 20, 21`) |
| Masoretic *Ketiv/Qere* (*Qere* followed; both cited) | `17:8` | `18:8, 18:33` | — | — | **3 / 3** PASS |
| False `Sp2fs` (rendered `2ms`) | — | `18:23` | `19:3` | — | **2 / 2** PASS |
| Qumran / DSS citations | 0 | 0 | 0 | 0 | **0** PASS (strictly disallowed outside `28:27–29:3`) |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | `([], [])` | **PASS** |

### Specific Crux & Apparatus Confirmations
- **`17:8` (K/Q #13):** Follows *Qere* `וּשְׁמִירָמוֹת` (*Shemiramoth*); cites *Ketiv* `ושמרימות` and Swete `LXX-B` `Σαμειραμώθ`.
- **`17:11`:** `אֵילִים` (`H352`) correctly rendered *rams* across all 3 tiers (not *leaders*); `LXX-B` omission of the second clause verified.
- **`18:8` (K/Q #14):** Follows *Qere* `מִיכָיְהוּ` (*Micaiah*); cites *Ketiv* `מיכהו` and `LXX-B` `Μειχαίαν`.
- **`18:13`:** `חַי־יְהוָה` correctly rendered *lives* across all 3 tiers.
- **`18:23` (false `Sp2fs`):** `אֹתָךְ` rendered masculine singular toward Micaiah; note accurately explains pausal `2ms` *-āk*.
- **`18:33` (K/Q #15):** Follows *Qere* `יָדְךָ` (*your hand*); cites *Ketiv* `ידיך` and `LXX-B` `τὴν χεῖρά σου`, plus `τοῦ πνεύμονος ... τοῦ θώρακος`.
- **`19:3` (false `Sp2fs`):** `עִמָּךְ` rendered masculine singular toward Jehoshaphat; note accurately explains pausal `2ms` *-āk*.
- **`19:8`:** `ODV` retains *wayyiqtol* narrative progression (*“Then they returned to Jerusalem.”*); note accurately cites `LXX-B` `καὶ κρίνειν τοὺς κατοικοῦντας ἐν Ἰερουσαλήμ`.
- **`20:1`:** Follows MT `מֵהָעַמּוֹנִים` (*some of the Ammonites*); note accurately documents Codex Leningradensis continuous `אחריכן` word division and Swete `LXX-B` `ἐκ τῶν Μειναίων` (*Meunites*, `מֵהַמְּעוּנִים`).
- **`20:2`:** Follows MT `מֵאֲרָם` (*from Aram*); note documents `LXX-B` `ἀπὸ Συρίας` and geographic `אֱדוֹם` dalet/resh interchange.
- **`20:10, 13`:** Swete `LXX-B` omissions (`and Moab` in `20:10`; `and their children` in `20:13`) verified verbatim against source JSON.
- **`20:16, 20, 24`:** `מִדְבָּר` (`H4057`) correctly rendered *wilderness* across all 3 tiers (not *mouth*).
- **`20:20`:** Deliberate `אָמַן` paronomasia (`הַאֲמִינוּ ... וְתֵאָמֵנוּ`) preserved across all 3 tiers and noted alongside `Isa 7:9` and `LXX-B` `ἐνπιστεύσατε ... καὶ ἐνπιστευθήσεσθε`.
- **`20:21`:** `לְהַדְרַת־קֹדֶשׁ` rendered *in holy splendor* across all 3 tiers; inline prose refrain with `H2617` (`חֶסֶד`) documented (`is_poetry: false`, `0` `\n`).
- **`20:25`:** MT `וּפְגָרִים` (*corpses*) preserved transparently (`OAV` *corpses*, `OLV` *fallen bodies*, `ODV` *valuables on the corpses*); `LXX-B` and Hebrew ms. variant `וּבְגָדִים` accurately cited in note.
- **`20:27`:** `OLV` *“returned ... returning”* confirmed as faithful mirror of MT `וַיָּשֻׁבוּ ... לָשׁוּב` — retained.
- **`20:28`:** `נְבָלִים` (`H5035`) rendered *harps* across all 3 tiers (not *skin-bottles*).
- **`20:35`:** Continuous `ואחריכן` division note, Aramaising Hithpael `אֶתְחַבַּר`, Ahaziah referent of `הוּא הִרְשִׁיעַ לַעֲשׂוֹת`, and `LXX-B` split of `ἐν τῷ ποιῆσαι` onto `20:36` all verified verbatim against source JSON.

### Public Hygiene & Quote Balance
- Zero all-caps `LORD`, zero straight ASCII quotes (`"` / `'`), zero stray `*` / `_`, zero XML/HTML tags, zero internal filenames or meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OSHB`), zero `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, zero doubled words.
- Chapter-level double curly quotes (`“`/`”`) 100% balanced across all 4 chapters × 3 tiers (`ch 17`: `0/0`; `ch 18`: `28/28`; `ch 19`: `3/3`; `ch 20`: `6/6`). Nested single curly quotes (`‘`/`’`) verified balanced (all remaining `’` are valid apostrophes such as `king’s`).

---

## 3. Itemized Surgical Edits Applied (`3` Fidelity Refinements)

| Ref | Tier | Before | After | Source Rationale |
|---|---|---|---|---|
| **`19:2`** | `OLV` | `Because of this, wrath has gone out against you from Yahweh.` | `Because of this, wrath is upon you from Yahweh.` | MT `וּבָזֹאת עָלֶיךָ קֶּצֶף מִלִּפְנֵי יְהוָה` is a verbless clause; removes unsupported motion verb (`has gone out`). |
| **`20:16`** | `OLV` | `...at the end of the valley, east of the wilderness of Jeruel.` | `...at the end of the valley, facing the wilderness of Jeruel.` | MT `פְּנֵי מִדְבַּר יְרוּאֵל` (*facing / before*); avoids imposing uncertain compass orientation and aligns with `OAV`/`ODV`. |
| **`20:37`** | `OLV` | `...Yahweh has shattered your work.` | `...Yahweh has shattered your works.` | MT `מַעֲשֶׂיךָ` is morphologically plural (`HNcmpc/Sp2ms`); aligns `OLV` with `OAV` (*your works*). |

*(No edits required to `ch_17.json` or `ch_18.json` text/notes beyond stamping `auditor_model`.)*
