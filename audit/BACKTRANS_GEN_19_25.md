# Wave 2 Pass 3 — Two-Stage Blind Back-Translation Audit: Genesis 19–25 (`GEN 19–25`)

- **Corpus Audited:** `json/ot/GEN/ch_19.json` – `ch_25.json` (**7 chapters, 19 pericopes, 235 verses**: `38 + 18 + 34 + 24 + 20 + 67 + 34`)
- **Methodology:** Strict **Two-Stage Blind Back-Translation Protocol**
  - **Stage 1 (Blind):** Read ONLY `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 235 verses (zero access to `data/ot/`, `OAV`, or `exegetical_note`), plus blind mechanical checks (`LORD`, `[...]`, straight quotes, curly quote balance, `shall` in `ODV`, doubled words, punctuation).
  - **Stage 2 (WLC & Governance Verification):** Verified every Stage 1 flag against raw WLC Hebrew / OSHB morphology (`data/ot/GEN/ch_19.json` – `ch_25.json`), `OAV`, `exegetical_note`, `CHARTER.md` v2.0 (§5), `data/ot/glossary_pentateuch.json`, `GEN 2:4` (*toledot*), `GEN 16:12` (Ishmael parallel), and prior Pass 2A/2B audit reports so no Pass 2B clean-room originality gains or locked notes were reverted.
- **Total Surgical Edits Applied:** **20 replacements across 19 distinct verses** (`ch_19`: 3; `ch_20`: 1; `ch_21`: 1; `ch_22`: 1; `ch_23`: 2; `ch_24`: 6 [5 verse-tier + 1 `exegetical_note` alignment at `24:49`]; `ch_25`: 6) — `100%` WLC-verified and Pass-2B-preserving.
- **Final Automated Audit (`pipeline/export_bible.py:audit_ot_chapter`):** **`PASS` — 7/7 chapters, `0 errors, 0 warnings`**

---

## 1. Hard-Lock & Clean-Room Gate Summary

| Hard Gate | Requirement | Final Result |
| :--- | :--- | :---: |
| **`audit_ot_chapter` (`GEN 19–25`)** | `0 errors, 0 warnings` | **PASS (`0 / 0`)** |
| **Divine Name (`H3068`)** | `39/39` WLC → `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`) | **PASS (`39/39/39/39`)** |
| **All-Caps `LORD`** | `0` in main tiers | **PASS (`0`)** |
| **Single `[...]` in `OLV`/`ODV`** | `0` | **PASS (`0`)** |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all fields & notes | **PASS (`0`)** |
| **Balanced Curly Quotes (`“ ”` / `‘ ’`)** | `100%` balanced per chapter & tier | **PASS (`100%`)** |
| **Stray Markdown `*italic*` in notes** | `0` | **PASS (`0`)** |
| **`is_poetry: true` with `\n`** | Strictly `24:60` and `25:23` | **PASS (`['24:60', '25:23']`)** |
| **`shall` in `ODV`** | `0` | **PASS (`0`)** |
| **`ODV` Contractions** | `0` (preserving Pass 2B register) | **PASS (`0`)** |
| **Duplicate Consecutive Words** | `0` | **PASS (`0`)** |
| **`24:33` & `25:23` *Qere* Locks** | Followed verbatim across all 3 tiers | **PASS** |
| **`25:12, 19` *Toledot* Harmonization** | Harmonized with `GEN 2:4` | **PASS** |
| **Pass 2A Note Locks (`23:15, 23:16, 24:27`)** | Exact Swete LXX precision preserved | **PASS (`3/3 INTACT`)** |
| **`OLV`/`ODV` ≥10w Overlaps** | Pass 2B baseline preserved (`≤4`) | **PASS (`4`: `19:8, 19:15, 20:16, 22:21`)** |

---

## 2. Stage 1 Blind Mechanical Scan

Ran strictly on `literary` and `dynamic` prior to viewing WLC, `OAV`, or `exegetical_note`:
- `0` all-caps `LORD` / `GOD`
- `0` brackets `[` / `]` in `OLV` / `ODV`
- `0` straight ASCII quotes
- `0` `shall` in `ODV`
- `0` doubled words, double spaces, double hyphens, or stacked punctuation
- `0` unbalanced double curly quotes at chapter end; all `‘` nested quotes balanced across multi-verse spans (`20:5, 11, 13, 16; 24:7, 14, 37–41, 42–47`).

---

## 3. Itemized Surgical Edits Applied (20 Replacements / 19 Verses)

| # | Ref & Tier | Before | After | Stage 1 Blind Flag & Stage 2 WLC Rationale |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **`19:8` `ODV`** | `two virgin daughters who have never slept with a man.` | `two daughters who have never slept with a man.` | Redundant tautology; WLC reads `שְׁתֵּי בָנוֹת אֲשֶׁר לֹא־יָדְעוּ אִישׁ` (no `בְּתוּלָה`). |
| 2 | **`19:12` `ODV`** | `anyone else here—sons-in-law, sons, daughters, or anyone else belonging to you` | `anyone else here—sons-in-law, sons, daughters, or anyone belonging to you` | Doubled `else` in one short question; WLC `וְכֹל אֲשֶׁר־לְךָ` has no second `else`. |
| 3 | **`19:26` `OLV`** | `But Lot’s wife behind him looked back, and she became a pillar of salt.` | `But behind him Lot’s wife looked back, and she became a pillar of salt.` | Misplaced modifier (`Lot’s wife behind him looked back`); faithfully renders `וַתַּבֵּט אִשְׁתּוֹ מֵאַחֲרָיו` in natural literary English. |
| 4 | **`20:12` `ODV`** | `born to my father, though not to my mother` | `my father’s daughter, though not my mother’s` | Broken English idiom (“born *to* my mother”); WLC `בַת־אָבִי הִוא אַךְ לֹא בַת־אִמִּי`. Preserves ≤3w overlap with `OLV`. |
| 5 | **`21:14` `OLV`** | `gave them to Hagar, placing them on her shoulder, along with the boy, and sent her away.` | `gave them to Hagar—placing them on her shoulder—along with the boy, and sent her away.` | Eliminates classic syntactic misread (putting the ~16-yr-old boy on her shoulder). Mirrors parenthetical WLC `שָׂם עַל־שִׁכְמָהּ`. |
| 6 | **`22:2` `ODV`** | `on a mountain I will show you.”` | `on a mountain I will tell you.”` | Lexical precision: WLC `אֲשֶׁר אֹמַר אֵלֶיךָ` (`H559`, *tell/name*), not `רָאָה` (*show*, as in `12:1`). Preserves Pass 2B overlap break. |
| 7 | **`23:17` `ODV`** | `in Machpelah, near Mamre—` | `in Machpelah, just east of Mamre—` | Harmonizes directional phrase `לִפְנֵי מַמְרֵא` with `25:9` `ODV` (`just east of Mamre`) and `OAV` (`[east of] Mamre`). |
| 8 | **`23:19` `ODV`** | `in the field of Machpelah, near Mamre—` | `in the field of Machpelah, just east of Mamre—` | Harmonizes `עַל־פְּנֵי מַמְרֵא` with `25:9` `ODV` (`just east of Mamre`) and `23:17` `ODV`. |
| 9 | **`24:2` `ODV`** | `“Place your hand under my thigh and take an oath:` | `“Place your hand under my thigh.` | Eliminates back-to-back `take an oath … take an oath` across `24:2–3`; WLC `24:2` lacks `שבע` (which opens `24:3`). |
| 10 | **`24:49` `OLV`** | `show loyal kindness and faithfulness to my master,` | `show steadfast love and faithfulness to my master,` | Restores audible echo of `24:27` `OLV` (`steadfast love and his faithfulness`), yielding `4/4` `steadfast love` across ch. 24 `OLV` (`24:12, 14, 27, 49`) per Pentateuch glossary (`H2617a`). Zero overlap added with `ODV`. |
| 11 | **`24:49` `note`** | `—חֶסֶד וֶאֱמֶת (‘loyal kindness and faithfulness,’ H2617a + H571;` | `—חֶסֶד וֶאֱמֶת (‘steadfast love / loyal kindness and faithfulness,’ H2617a + H571;` | Aligns parenthetical gloss with updated `24:49` `OLV` and `OAV`. |
| 12 | **`24:57` `OLV`** | `“Let us call the young woman and ask her own mind.”` | `“Let us call the young woman and ask for her own word.”` | Fixes awkward English collocation (“ask her own mind”); preserves both `וְנִשְׁאֲלָה` (*ask*) and `פִּיהָ` (*her mouth / word*). |
| 13 | **`24:60` `ODV`** | `“Our sister, may you become the mother of countless thousands,` | `“Our sister, may you become the mother of countless millions,` | Corrects numeric understatement of poetic hyperbole `לְאַלְפֵי רְבָבָה` (*thousands of ten thousands*). `is_poetry: true` and `\n` preserved intact. |
| 14 | **`24:61` `ODV`** | `Then Rebekah and her attendant maids got ready,` | `Then Rebekah and her young attendants got ready,` | Replaces archaic `attendant maids` in contemporary `ODV` (aligned with Pass 2B removing `maidservant` from `25:12` `ODV`); faithful to `נַעֲרֹתֶיהָ`. |
| 15 | **`25:16` `ODV`** | `and these were the names of the twelve tribal chiefs over their respective clans, listed by their villages and camps.` | `and these were their names as preserved in their villages and camps—twelve tribal chiefs over their respective clans.` | Fixes misleading apposition/word order (`names` were given in vv. 13–15 in birth order, not listed by camps); matches WLC clause structure. |
| 16 | **`25:17` `ODV`** | `one hundred thirty-seven years; then his breath failed him; he died and was gathered to his ancestors.` | `one hundred thirty-seven years. Then his breath failed him; he died and was gathered to his ancestors.` | Fixes choppy double-semicolon splice; matches clean two-sentence structure of `25:17` `OLV`. |
| 17 | **`25:18` `ODV`** | `living in defiance alongside all their relatives.` | `living in hostility toward all their relatives.` | Fixes oxymoron (`defiance alongside`) and harmonizes directly with `GEN 16:12` `ODV` (`live in hostility toward all his relatives`). |
| 18 | **`25:22` `ODV`** | `and she cried out, “Why is this happening to me?”` | `and she cried out, “If it is going to be like this, why is this happening to me?”` | Restores omitted conditional protasis `אִם־כֵּן` (*If it is so…*), preserving Rebekah’s elliptical outcry. |
| 19 | **`25:25` `OLV`** | `The first came out ruddy, covered all over like a hairy cloak;` | `The first came out ruddy, all of him like a cloak of hair;` | Fixes awkward simile (“covered all over like a hairy cloak”) and mirrors WLC `כֻּלּוֹ כְּאַדֶּרֶת שֵׂעָר` verbatim. |
| 20 | **`25:27` `ODV`** | `an expert hunter who loved the wild outdoors, while Jacob was a calm, home-loving man` | `an expert hunter, a man of the wild outdoors, while Jacob was a quiet, settled man` | Trims ungrounded `who loved` and misleading `home-loving` (WLC `אִישׁ שָׂדֶה` / `אִישׁ תָּם יֹשֵׁב אֹהָלִים`, a pastoral tent-dweller). |

---

## 4. Notable Stage 1 Flags Audited & Intentionally Retained (WLC-Verified)

- **`19:5` `ODV` (`have sex with them`)**: Faithful dynamic rendering of carnal `וְנֵדְעָה אֹתָם` (confirmed by `19:8` and `Judg 19:22`; `OLV` preserves euphemistic `know them`).
- **`19:16` `OLV` (`brought him out and set him outside`)**: Faithful to MT singular suffixes `וַיֹּצִאֻהוּ וַיַּנִּחֻהוּ` (documented in `exegetical_note`).
- **`19:18` `OLV`/`ODV` (`my Lord` / `Lord`)**: Locked `H136` `אֲדֹנָי` (contrasted with `19:2` `H113` `אֲדֹנַי` *my lords*).
- **`19:28` `OLV` (`Gazing down … he looked`)**: Mirrors two distinct WLC verbs (`וַיַּשְׁקֵף` + `וַיַּרְא`) and preserves Pass 2B originality break.
- **`20:16` `ODV` (`your ‘brother’`)**: Intentional royal irony reflecting Abimelech’s `לְאָחִיךְ` (documented in `exegetical_note`).
- **`21:9` `OLV` (`laughing in mockery`)**: Intentionally crafted in Pass 2B to restore `צָחַק` wordplay while honoring the `מְצַחֵק` spectrum (`OAV` exposes `laughing [playing / mocking]`).
- **`21:31` `ODV` (`Beersheba—Well of the Oath and Well of Seven—`)**: Intentional double-etymology unpacking of `בְּאֵר שָׁבַע`.
- **`22:13` (`behind him was a ram`)**: Faithful to MT `אַיִל אַחַר` (SP/LXX `אֶחָד` variant and `1QGen` caution documented in note).
- **`22:14` `OLV` (`Upon Yahweh’s mountain it shall be provided.`)**: Preserves Pass 2B originality break and Niphal `יֵרָאֶה` ambiguity noted in apparatus.
- **`24:27` & `24:49` `ODV` (`unfailing love` / `genuine kindness and loyalty`)**: Retained `24:49` `ODV` as revised in Pass 2B (inside glossary `H2617a` bounds, keeping zero overlap with `OLV`).
- **`24:30` (`and behold, he was standing`)**: Faithful to MT resumptive flashback and `הָאִישׁ` referent.
- **`24:32` (`Laban unloaded`)**: Clarifies standard implicit host subject shift for `וַיְפַתַּח` (documented in note; `OAV` retains ambiguity).
- **`25:8` (`old and full of days`)**: Idiomatic complement matching SP/LXX `ימים` / `πλήρης ἡμερῶν` (`OAV` brackets `[of days]`).
- **`25:30` `OLV` (`that red—that red stew—for I am spent!`)**: Intentional Pass 2B rendering preserving raw `הָאָדֹם הָאָדֹם` stutter and echoing `25:29` `spent`.
- **`25:31, 33` (`first` / `right now`)**: Faithful idiomatic rendering of `כַּיּוֹם`.

---

## 5. Final Verification Output

```text
=== audit_ot_chapter ===
GEN 19: 0 errors, 0 warnings
GEN 20: 0 errors, 0 warnings
GEN 21: 0 errors, 0 warnings
GEN 22: 0 errors, 0 warnings
GEN 23: 0 errors, 0 warnings
GEN 24: 0 errors, 0 warnings
GEN 25: 0 errors, 0 warnings
TOTAL audit_ot_chapter: 0 errors, 0 warnings

=== HARD LOCKS ===
H3068 OAV=39 OLV=39 ODV=39 (target 39 each; raw_key_cnt=39)
LORD=0 BRACKET_OLV_ODV=0 STRAIGHT=0 NOTE_ASTERISK=0
SHALL_ODV=0 CONTRACTION_ODV=0 DUP=0
is_poetry=['24:60', '25:23']
OLV/ODV >=10w overlaps (4): ['19:8 (10w)', '19:15 (10w)', '20:16 (10w)', '22:21 (11w)']
Pass 2A lock 23:15: INTACT
Pass 2A lock 23:16: INTACT
Pass 2A lock 24:27: INTACT
```

### Chapter Curly-Quote Verification (Double Quotes Open/Close, Nested Single Open)
- **`GEN 19`:** `OAV` 14/14 (`S=0`), `OLV` 14/14 (`S=0`), `ODV` 19/19 (`S=0`)
- **`GEN 20`:** `OAV` 10/10 (`S=4`), `OLV` 10/10 (`S=4`), `ODV` 9/9 (`S=5`)
- **`GEN 21`:** `OAV` 11/11 (`S=1`), `OLV` 11/11 (`S=0`), `ODV` 12/12 (`S=0`)
- **`GEN 22`:** `OAV` 15/15 (`S=0`), `OLV` 16/16 (`S=0`), `ODV` 19/19 (`S=0`)
- **`GEN 23`:** `OAV` 6/6 (`S=0`), `OLV` 6/6 (`S=0`), `ODV` 6/6 (`S=0`)
- **`GEN 24`:** `OAV` 28/28 (`S=11`), `OLV` 28/28 (`S=11`), `ODV` 33/33 (`S=11`)
- **`GEN 25`:** `OAV` 6/6 (`S=0`), `OLV` 6/6 (`S=0`), `ODV` 8/8 (`S=0`)
