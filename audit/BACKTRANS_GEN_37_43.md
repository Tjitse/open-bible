# Wave 4 Pass 3 — Two-Stage Blind Back-Translation Audit: Genesis 37–43

- **Scope:** `GEN 37–43` (7 chapters, **241 verses**; `ch_37.json`–`ch_43.json`)
- **Governance:** `CHARTER.md` v2.0 & `data/ot/glossary_pentateuch.json`
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit
  - **Stage 1 (BLIND):** Extracted and read *only* `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 241 verses (`data/ot/`, `analytical`, and `exegetical_note` withheld during Stage 1).
  - **Stage 2 (WLC & Governance Verification):** Checked every Stage 1 flag against raw WLC Hebrew (`data/ot/GEN/ch_{37..43}.json`), OSHB morphology, Swete LXX, `OAV`, `exegetical_note`, `CHARTER.md` §5, and `glossary_pentateuch.json`.
- **Summary Result:** **9 genuine, WLC-verified surgical edits applied** across **5 chapter files** (8 main-text edits + 1 `exegetical_note` clarification; 0 edits required in `ch_38` or `ch_40`). Pass 2B clean-room originality gains preserved intact.
- **Verification Gate (`audit_ot_chapter`):** **0 errors, 0 warnings** across all 7 chapters.

---

## 1. Surgical Edits Applied (9 Total)

| # | Ref | Tier / Field | Issue Category (Stage 1 Blind) | WLC / Grammar Verification (Stage 2) | Before | After |
|---|---|---|---|---|---|---|
| 1 | `GEN 37:25` | `ODV` | Cross-tier botanical mismatch (`OLV` *ladanum* vs. `ODV` *myrrh*) | WLC `וָלֹט` (`לֹט`, `H3910`, rockrose resin *ladanum*, distinct from `מֹר` `H4753` *myrrh*) | `...aromatic gum, balm, and myrrh on their way down to Egypt.` | `...aromatic gum, balm, and ladanum on their way down to Egypt.` |
| 2 | `GEN 37:28` | `ODV` | Misplaced relative-clause antecedent (`silver, who...`) | Preserves MT’s exact unspecified 3mp subject openness while attaching `who` directly to `the Ishmaelites` | `...and sold him to the Ishmaelites for twenty pieces of silver, who brought him down to Egypt.` | `...and sold him for twenty pieces of silver to the Ishmaelites, who brought him down to Egypt.` |
| 3 | `GEN 39:9` | `exegetical_note` | Blind ambiguity on `OLV` *“He is no greater in this house than I am”* | MT `אֵינֶנּוּ גָדוֹל בַּבַּיִת הַזֶּה מִמֶּנִּי` admits both formal literal 3ms (`OAV`/`OLV`) and idiomatic impersonal *“no one”* (`ODV`; LXX `οὐχ ὑπερέχει ... οὐθὲν ἐμοῦ`). Clarified transparently in apparatus without overriding `OLV`’s literal MT alignment | *(no note on `אֵינֶנּוּ` crux)* | Added concise sentence documenting both formal 3ms (`OAV`/`OLV`) and idiomatic impersonal (`ODV`/Swete LXX) readings |
| 4 | `GEN 41:48` | `ODV` | Ungrounded narrowing (`surplus food` vs. `OLV` `all the food`) | WLC `וַיִּקְבֹּץ אֶת־כָּל־אֹכֶל` (`kol-ʾōkel`, *“all the food”*; matches `41:35` `ODV`). `41:34` specifies a one-fifth levy, not mere leftover *surplus* | `Joseph collected all the surplus food produced during those seven years in Egypt...` | `Joseph collected all the food produced during those seven years in Egypt...` |
| 5 | `GEN 42:19` | `OLV` | Awkward/misleading possessive collocation (`in your prison house`) | WLC `בְּבֵית מִשְׁמַרְכֶם` (*“in the house of your custody”*, i.e., where all the brothers were held in `42:17`). Eliminates reading “a prison you own” while preserving the 2mp suffix `-kem` | `...let one of your brothers remain confined in your prison house, while...` | `...let one of your brothers remain confined in the prison where you were held, while...` |
| 6 | `GEN 43:11` | `ODV` | Cross-tier botanical mismatch (`OLV` *ladanum* vs. `ODV` *myrrh*) | WLC `וָלֹט` (`לֹט`, `H3910`, *ladanum*, matching `37:25` and `43:11` `OLV`; distinct from `מֹר` `H4753` *myrrh*) | `...a little balm, a little honey, aromatic gum, myrrh, pistachio nuts, and almonds.` | `...a little balm, a little honey, aromatic gum, ladanum, pistachio nuts, and almonds.` |
| 7 | `GEN 43:12` | `OLV` | Singular/plural number clash (`in the mouth of your sacks`) | WLC `בְּפִי אַמְתְּחֹתֵיכֶם` (distributive singular `פִּי` + plural `אַמְתְּחֹתֵיכֶם`); natural English pluralizes distributive `mouths` (compare `43:21` distributive singular) | `...the silver that was returned in the mouth of your sacks; perhaps it was an oversight.` | `...the silver that was returned in the mouths of your sacks; perhaps it was an oversight.` |
| 8 | `GEN 43:14` | `OLV` | Mood clash (`May God Almighty grant... so that he releases`) | WLC `וְאֵל שַׁדַּי יִתֵּן ... וְשִׁלַּח` (optative/jussive `yiqtol` continued by `weqatal` prayer wish). Aligns `OLV` with `OAV` (`so that he may release`) | `May God Almighty grant you compassion before the man, so that he releases your other brother and Benjamin to you.` | `May God Almighty grant you compassion before the man, so that he may release your other brother and Benjamin to you.` |
| 9 | `GEN 43:18` | `OLV` | Ambiguous verb (`replaced` = substituted vs. returned) | WLC `הַכֶּסֶף הַשָּׁב בְּאַמְתְּחֹתֵינוּ` (root `שׁוּב`, `H7725`). Harmonizes motif cleanly with `42:25`, `42:28`, and `43:12` (`returned`) | `...It is because of the silver that was replaced in our sacks the first time that we are being brought in...` | `...It is because of the silver that was returned in our sacks the first time that we are being brought in...` |

### Edits by Chapter File
- `ch_37.json`: **2 edits** (`37:25` ODV, `37:28` ODV)
- `ch_38.json`: **0 edits** (clean)
- `ch_39.json`: **1 edit** (`39:9` `exegetical_note`)
- `ch_40.json`: **0 edits** (clean)
- `ch_41.json`: **1 edit** (`41:48` ODV)
- `ch_42.json`: **1 edit** (`42:19` OLV)
- `ch_43.json`: **4 edits** (`43:11` ODV, `43:12` OLV, `43:14` OLV, `43:18` OLV)

---

## 2. Stage 1 Blind Flags Reviewed & Retained (No Edit Required)

Every remaining Stage 1 flag was verified against WLC/OSHB/glossary/notes and confirmed intentional or fully faithful:

- **`37:2` (`OLV`/`ODV`)** — Final *toledot* (`אֵלֶּה תֹּלְדוֹת יַעֲקֹב`) matches `2:4; 6:9; 11:10; 25:12; 25:19; 36:1, 9` verbatim (`These are the generations of...` / `This is the account of the family line of...`).
- **`37:3, 23, 31–33` (`OLV`/`ODV`)** — *kethonet passim* (`ornate tunic` in `OLV`; `ornate, long-sleeved robe` / `ornate robe` in `ODV` vv. 3, 23, 32 explicitly harmonized per `37:3` exegetical note; `tunic` for bare `כְּתֹנֶת` in vv. 31, 33). Retained to preserve Pass 2B consistency and `37:3` note alignment.
- **`37:19` (`OLV`/`ODV`)** — `בַּעַל הַחֲלֹמוֹת הַלָּזֶה`: `this master of dreams` / `that grand dreamer` captures mocking irony crisply.
- **`37:36` (`OLV`/`ODV`)** — `Medanites` follows MT `וְהַמְּדָנִים` (`H4092`, vs. SP/LXX `Midianites`).
- **`38:5` (`OLV`)** — `He was at Chezib` follows MT 3ms `וְהָיָה` (`ODV` clarifies `Judah`; LXX shifts to feminine).
- **`38:14` (`OLV`/`ODV`)** — `wrapped herself tightly` accurately renders Hithpael `וַתִּתְעַלָּף` (`H5968`).
- **`38:18` vs. `38:25` (`OLV`/`ODV`)** — Singular `cord` (`38:18`, `פְּתִילְךָ`) vs. plural `these cords` (`38:25`, `הַפְּתִילִים`) accurately mirrors MT’s exact number shift.
- **`38:15, 24` vs. `38:21–22` (`OLV`/`ODV`)** — Correctly distinguishes `זוֹנָה` (`prostitute`) from `קְדֵשָׁה` (`cult prostitute`).
- **`39:14` (`OLV`/`ODV`)** — `OLV` preserves Potiphar’s wife’s contemptuous bare 3ms `He has brought`; `ODV` idiomatically conveys the attempted-assault accusation (`force himself on me`).
- **`39:16` (`OLV`)** — `until his master returned to his house` matches MT `אֲדֹנָיו אֶל־בֵּיתוֹ` clearly (`ODV` names Joseph).
- **`39:17` vs. `39:19` (`OLV`)** — `Hebrew slave` (`הָעֶבֶד הָעִבְרִי`) vs. `your servant` (`עַבְדֶּךָ`) both lie within `H5650` semantic range and fit direct-speech register.
- **`39:22` (`OLV`)** — `whatever was carried out there, he was the one who carried it out` faithfully reflects periphrastic `הוּא הָיָה עֹשֶׂה`.
- **`40:13, 19` (`OLV`)** — `In three days more` is dignified, grammatical formal cadence faithfully mirroring `בְּעוֹד שְׁלֹשֶׁת יָמִים`.
- **`40:15` vs. `41:14` (`OLV`/`ODV`)** — `pit` (`40:15`, echoing Dothan cistern) and `dungeon` (`41:14`, Pharaoh’s prison) both lie within `בּוֹר` (`H953`), documented in both notes.
- **`40:16` (`OLV`/`ODV`)** — `white bread` follows BDB `חֹרִי` (`H2751`) and Swete LXX `χονδριτῶν`.
- **`41:8` (`OLV`)** — Singular `his dream` followed by plural `interpret them` preserves MT’s exact number shift (`אֶת־חֲלֹמוֹ ... אוֹתָם`), explained in the note.
- **`41:16` (`OLV`)** — `It does not lie in me; God will answer for Pharaoh’s well-being` faithfully renders `בִּלְעָדָי אֱלֹהִים יַעֲנֶה אֶת־שְׁלוֹם פַּרְעֹה`.
- **`41:32` (`OLV`)** — `doubling of Pharaoh’s dream twice` mirrors MT `הִשָּׁנוֹת הַחֲלוֹם ... פַּעֲמָיִם`.
- **`41:36` (`OLV`)** — `cut off by the famine` preserves `וְלֹא־תִכָּרֵת` (`H3772`).
- **`41:40` (`OLV`)** — `order themselves` follows BDB `H5401b` and Swete LXX `ὑπακούσεται` (homage alternative noted in apparatus).
- **`41:43` (`ODV`)** — `Make way! Bow the knee!` conveys the dual Egyptological/Hebrew sense of hapax `אַבְרֵךְ` (`H86`), documented in note.
- **`41:56–57` (`OLV`/`ODV`)** — `OLV` keeps `whole earth` (`כָּל־הָאָרֶץ`); `ODV` idiomatically renders `entire region` / `every surrounding country` (cf. LXX `πᾶσαι αἱ χῶραι`).
- **`42:1` (`OLV`)** — Repeated `Jacob ... Jacob` mirrors MT’s exact repetition.
- **`42:25, 27–28, 35` & `43:12, 18, 21–23`** — `כְּלִי` (`vessels`/`bags`), `שַׂק` (`sack`), `אַמְתַּחַת` (`grain-bag` OAV / `sack` OLV / `sack`/`bag` ODV), and locked `צְרוֹר` (`pouch`, `42:35`) are consistent and clear.
- **`42:32` (`OLV`/`ODV`)** — `sons of our father` (`OLV`, WLC `בְּנֵי אָבִינוּ`) accurately distinguishes the brothers’ retelling to Jacob from `sons of one man` in `42:11, 13`.
- **`42:36` (`OLV`)** — `It is me whom you have left bereaved!` preserves MT’s fronted emphatic `אֹתִי`.
- **`43:24` (`OLV`)** — `the steward` resolves the antecedent of `הָאִישׁ` clearly after `43:19–23`.
- **`43:25` (`OLV`)** — `dine there` is natural formal prose for `יֹאכְלוּ לָחֶם` (while `43:32` retains `eat bread`).
- **`43:32` (`OLV`)** — `viewing it as an abomination` clearly refers to the Egyptians’ ritual taboo (`תּוֹעֵבָה`).
- **`43:34` (`OLV`/`ODV`)** — `drank freely and grew merry` / `celebrated` lies within `שָׁכַר` (`H7937`) semantic breadth (full range noted in apparatus).
- **Per-verse “unbalanced” curly double/single quotes** — All 88 per-verse double-quote flags (`37:6–7, 19–20, 26–27; 39:8–9, 14–15, 17–18; 40:9–12, 15–19; 41:9–13, 17–25, 36–40; 42:10–11, 14–16, 18–20, 30–34; 43:3–5, 8–11, 14, 20–22`) and 4 single-quote flags (`42:31–32, 42:33–34`) are standard multi-verse continuing speeches and balance **100%** at chapter level with zero nesting errors.

---

## 3. Hard-Lock & Charter Gate Matrix (Post-Edit Re-Verification)

| Gate / Lock | Status | Verified Result |
|---|---|---|
| `H3068` (`38:3×`, `39:8×` = `11/11`) | PASS | `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **0** all-caps `LORD` |
| `37:2` final *toledot* | PASS | Harmonized verbatim with `2:4; 6:9; 11:10; 25:12, 19; 36:1, 9` |
| `37:35` & `42:38` `Sheol` | PASS | `Sheol` in all 3 tiers (`OAV`/`OLV`/`ODV`) |
| `39:20` & `43:28` Masoretic *Qere* | PASS | Intact in all 3 tiers and documented in `exegetical_note` |
| `GEN 40` `5× כּוֹס` *cup* | PASS | `OAV: 5`, `OLV: 5`, `ODV: 5` (0 `owl` glosses) |
| `41:42` `fine linen` | PASS | `fine-linen` (`OAV`), `fine linen` (`OLV`/`ODV`) |
| `42:35` `pouch` | PASS | `pouch`/`pouches` in all 3 tiers |
| `43:14` `God Almighty` | PASS | `God Almighty` in all 3 tiers |
| Pass 2A locks (`41:27`, `43:23`) | PASS | `empty` (`41:27`) & steward reassurance (`43:23`) preserved |
| `is_poetry: false` (all 241v) | PASS | `0` verses flagged `is_poetry: true` |
| Single `[...]` in `OLV`/`ODV` | PASS | `0` occurrences |
| Straight ASCII quotes (`'`/`"`) | PASS | `0` occurrences |
| Balanced curly quotes (`“ ”`/`‘ ’`) | PASS | `100%` balanced across all 7 chapters (0 nesting errors) |
| Stray markdown italics in `exegetical_note` | PASS | `0` occurrences |
| `shall` / contractions in `ODV` | PASS | `0` occurrences |
| Punctuation / whitespace anomalies | PASS | `0` occurrences |

---

## 4. `audit_ot_chapter` Verification Output

Executed `pipeline/export_bible.py:audit_ot_chapter` against `data/ot/GEN/ch_{37..43}.json` and `translations/ot/GEN/ch_{37..43}.json`:

```text
GEN 37: ([], [])
GEN 38: ([], [])
GEN 39: ([], [])
GEN 40: ([], [])
GEN 41: ([], [])
GEN 42: ([], [])
GEN 43: ([], [])
TOTAL errors=0, warnings=0
```
