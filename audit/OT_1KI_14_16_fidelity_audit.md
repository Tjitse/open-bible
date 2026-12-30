# Pass 2A Fidelity & Lexical Audit — 1 Kings (`1KI`) Chapters 14–16

- **Scope:** `99` prose verses (`ch. 14`: 31 vv; `ch. 15`: 34 vv; `ch. 16`: 34 vv; `1,587` WLC tokens) — note caller prompt listed `89` in error.
- **Files Audited & Edited:**
  - `translations/ot/1KI/ch_14.json`
  - `translations/ot/1KI/ch_15.json`
  - `translations/ot/1KI/ch_16.json`
- **`auditor_model`:** Left `""` on all 3 chapters (reserved for Pass 3 stamp).
- **Mandatory Verification (`export_bible.audit_ot_chapter`):**
  - `14 ([], [])` — 0 errors, 0 warnings
  - `15 ([], [])` — 0 errors, 0 warnings
  - `16 ([], [])` — 0 errors, 0 warnings

## 1. Hard-Lock Verification Summary

| Chapter | Verses | `H3068` | `H3069` | `H3050` | `H430` | `H136` | *Ketiv/Qere* (v/p) | `is_poetry: false` / `0` `\n` | LXX Missing | Qumran/DSS Citations |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|---:|---:|
| 14 | 31 | **13** (`vv. 5, 7, 11, 13, 14, 15×2, 18, 21, 22, 24, 26, 28`) | 0 | 0 | 3 | 0 | **2/2** (`14:2, 25`) | 31/31 | 20 (`14:1–20`) | **0** |
| 15 | 34 | **11** (`vv. 3, 4, 5, 11, 14, 15, 18, 26, 29, 30, 34`) | 0 | 0 | 3 | 0 | **2/2** (`15:15, 18`) | 34/34 | 2 (`15:6, 32`) | **0** |
| 16 | 34 | **11** (`vv. 1, 7×2, 12, 13, 19, 25, 26, 30, 33, 34`) | 0 | 0 | 3 | 0 | **3/3** (`16:19, 26, 34`) | 34/34 | 0 | **0** |
| **Total** | **99** | **35** | **0** | **0** | **9** | **0** | **7/7** | **99/99** | **22** | **0** |

- **Divine Name:** Exact per-verse match across `OAV` (`YHWH`), `OLV` (`Yahweh`), `ODV` (`Yahweh`); `0` all-caps `LORD`.
- **All 7 *Ketiv/Qere* pairs verified (main tiers follow *Qere*; both documented in `exegetical_note`):**
  - `14:2`: `אתי` (K) / `אַתְּ` (Q)
  - `14:25`: `שושק` (K) / `שִׁישַׁק` (Q)
  - `15:15`: `וקדשו` (K) / `וְקָדְשֵׁי` (Q)
  - `15:18`: `מלך` (K) / `הַמֶּלֶךְ` (Q)
  - `16:19`: `חטאתו` (K) / `חַטֹּאתָיו` (Q)
  - `16:26`: `ובחטאתיו` (K) / `וּבְחַטָּאתוֹ` (Q)
  - `16:34`: `ובשגיב` (K) / `וּבִשְׂגוּב` (Q)
- **Swete LXX (`3 Kingdoms`, Codex Vaticanus [B]) Spot-Checks Verified Against Source Greek:**
  - `14:1–20`: Absence from `3 Kgs 14` and parallel in `3 Kgs 12:24g–n` verified (`12:24h` 60 yrs / `κολλύρια`, `12:24i` dim eyes, `12:24k` `σκληρὰ ἐγὼ ἐπαποστέλλω ἐπὶ σέ`, `12:24l, n` `Σαρειρά`, `12:24m` `οὐροῦντα πρὸς τοῖχον` & `Οὐαὶ κύριε`).
  - `14:21` `Μααχὰμ Ἀμμανεῖτις` and `12:24a` `Ναανάν`; `14:22` `Ῥοβοάμ`; `14:24` `σύνδεσμος`; `14:26` golden spears expansion; `14:27` `ἐπέθεντο ἐπ᾽ αὐτόν`.
  - `15:1` `Ἀβιοὺ υἱὸς Ἰεροβοάμ`; `15:6, 32` absent; `15:13` `τὰς καταδύσεις αὐτῆς`; `15:15` `τοὺς κίονας` & `αὐτοῦ`; `15:20` `Ἀίν, Ἀδελμάθ, Χεζράθ, ἐπάταξαν`; `15:22` `εἰς Αἰνακείμ` & `τὴν σκοπιάν`; `15:25` `Ναβάθ`; `15:27` `οἶκον Βελαάν`.
  - `16:1` `ἐν χειρὶ Εἰού`; `16:6` `Ἠλαάν` / 20th yr Asa; `16:11` omission; `16:15` `ἑπτὰ ἔτη`; `16:16–29` `Ζαμβρεί` for Omri; `16:22` Joram addition; `16:26` omission of divine title; `16:28` `3 Kgs 16:28a–h` Jehoshaphat displacement; `16:29` 2nd yr Jehoshaphat; `16:33` expansion.
- **Cross-Reference Harmonization:** `14:10` `מַשְׁתִּין בְּקִיר` / `עָצוּר וְעָזוּב` verified identical across `OAV`/`OLV`/`ODV` with `1KI 21:21` and `2KI 9:8`; `16:11` matches `14:10`.

## 2. Itemized Surgical Fidelity Edits (Main Tiers)

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `14:5` | `OLV` | `…speak to her.” When she came, she pretended to be another woman.` | `…speak to her. And it shall be, when she comes, that she will be pretending to be another woman.”` | Hebrew `וִיהִי` is simple *vav* + jussive (`Vqj3ms`, future sense in speech), not past *wayyiqtol* `וַיְהִי`. Updated `exegetical_note` to align. |
| `14:13` | `ODV` | `…because in the entire house of Jeroboam, he is the only one in whom anything pleasing to Yahweh, the God of Israel, has been found.` | `…because in him something pleasing to Yahweh, the God of Israel, has been found in the house of Jeroboam.` | Removes redundant unattested exclusivity (`he is the only one`) duplicating `לְבַדּוֹ` from the burial clause. |
| `14:15` | `OLV` | `…until it sways like a reed in the waters;` | `…as a reed sways in the water;` | Hebrew `כַּאֲשֶׁר` = *as / just as*, not `עַד` (*until*). |
| `14:15` | `ODV` | `…so that it sways like a reed in rushing water. … because they have set up Asherah poles…` | `…just as a reed sways in the water. … because they have made their Asherah poles…` | Removes unattested `rushing`, aligns `כַּאֲשֶׁר` (*just as*), and restores `עָשׂוּ` (*made*) + 3mp possessive `their` (`אֲשֵׁרֵיהֶם`). |
| `14:17` | `OLV` | `…the child died.` | `…the boy died.` | Hebrew `הַנַּעַר` (`H5288`, *boy*, cf. `14:3` and OAV/ODV) distinguished from `הַיָּלֶד` (`H3206`, *child*, `14:12`). |
| `15:18` | `ODV` | `…and sent them to Ben-hadad…` | `…and King Asa sent them to Ben-hadad…` | Explicitly preserves Masoretic *Qere* subject `הַמֶּלֶךְ אָסָא` (*King Asa*) across all 3 tiers. |
| `15:20` | `ODV` | `They attacked Ijon, Dan,…` | `They struck Ijon, Dan,…` | `וַיַּךְ` (`H5221`, Hiphil) denotes a decisive conquest strike, sharper than *attacked*. |
| `16:9` | `OLV` | `…commander of half his chariotry,` | `…commander of half the chariotry,` | Hebrew `הָרָכֶב` is articular (*the chariotry*), without possessive suffix. |

## 3. Public-Note Hygiene Cleanup (`exegetical_note`)

- Removed raw morphological tag **`Sp2fs`** (`14:8`), rewritten cleanly as public grammatical prose explaining the pausal 2ms suffix.
- Removed all 6 internal token indices (`token #12` in `14:3`, `token #7` in `14:8`, `token #19` in `15:18`, `token #2` in `16:19`, `token #7` in `16:26`, `token #11` in `16:34`).
- Removed internal pipeline/meta phrasing (`WLC`, `automated gloss`, `overriding corrupted automated gloss`, `Honors locked lemma(s)`, `Qumran`/`Dead Sea Scrolls` mentions in `14:1, 15:1, 16:1`) across all three chapters while keeping all scholarly Hebrew, LXX, K/Q, historical, and cross-reference notes intact.
- Post-edit regex verification confirms: **`0` `LORD`, `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` `\n`, `0` `Sp2fs`/`token #`/`WLC`/`OSHB`/`Qumran`/`DSS`/`brief_*`/`CHARTER`/`*.xml`**, and balanced curly quotes chapter-wide in all 3 tiers (`14:2–3`, `14:6–16`, `16:2–4` multi-verse speech pairs verified balanced).
