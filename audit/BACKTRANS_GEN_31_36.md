# Wave 3 Pass 3 — Two-Stage Blind Back-Translation Audit: Genesis 31–36 (`GEN 31–36`)

- **Scope:** `GEN 31–36` (6 chapters, 210 verses: ch. 31 [54v], ch. 32 [33v], ch. 33 [20v], ch. 34 [31v], ch. 35 [29v], ch. 36 [43v])
- **Files Audited:** `json/ot/GEN\ch_{31..36}.json`
- **Source Witness (Stage 2 only):** `data\ot\GEN\ch_{31..36}.json` (WLC/OSHB morphhb + Swete LXX)
- **Governance:** `CHARTER.md` v2.0 (§5) + `data/ot/glossary_pentateuch.json`
- **Result:** **16 surgical edits applied across 14 verses** (6 in ch. 31, 6 in ch. 32, 1 in ch. 33, 0 in ch. 34, 1 in ch. 35, 2 in ch. 36). Post-edit `audit_ot_chapter` returns **0 errors, 0 warnings** on all 6 chapters.

---

## 1. Methodology

1. **Stage 1 (Strict Blind Read):** Extracted exclusively `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 210 verses (`blind_gen_31_36.txt`) with zero access to `data/ot/`, `analytical` (`OAV`), or `exegetical_note`. Read every verse end-to-end and ran automated mechanical scans (curly quote balance, straight ASCII quotes, single `[...]`, `LORD`, `shall` in `ODV`, doubled words, double punctuation/spacing) solely on the blind English text. Flagged **93** Stage 1 English candidates across the 6 chapters.
2. **Stage 2 (WLC & Governance Verification):** Inspected every Stage 1 flag against raw WLC Hebrew consonantal/pointed text, OSHB Strong’s/morphology, Swete LXX alignment, `OAV` (`analytical`), `exegetical_note`, `CHARTER.md` §5, and `glossary_pentateuch.json`. Also ran a cross-chapter structural sweep (proper noun alignment, `H3068`, `H4676`, `H441`, *Ketiv/Qere*, curly single-quote nesting, and length ratios across all 210 verses). Applied **only genuine, WLC-verified surgical fixes**, leaving Pass 2A/2B locks and deliberate MT-faithful idioms untouched.

---

## 2. Summary of Applied Surgical Edits (16 Edits / 14 Verses)

| # | Ref | Tier | Category | Before | After | WLC / English Rationale |
|---:|---|---|---|---|---|---|
| 1 | `31:24` | `ODV` | Repeated-quote drift | `do not say a single thing to Jacob, either good or bad.` | `do not say anything to Jacob, either good or bad.` | Harmonizes verbatim repeated divine warning with `31:29` `ODV` (`פֶּן־תְּדַבֵּר עִם־יַעֲקֹב מִטּוֹב עַד־רָע` ↔ `מִדַּבֵּר עִם־יַעֲקֹב מִטּוֹב עַד־רָע`); removes ungrounded `a single thing` padding. |
| 2 | `31:32` | `ODV` | Ungrounded narrowing | `anyone you find holding them will not live!` | `anyone you find with them will not live!` | WLC `עִם אֲשֶׁר תִּמְצָא אֶת־אֱלֹהֶיךָ` means “with whomever you find your gods.” Rachel hid the teraphim in a camel saddlebag and is not *holding* them; `with them` preserves both `תִּמְצָא` and narrative accuracy. |
| 3 | `31:41` | `OLV` | Cross-verse tense drift | `Twenty years I spent in your household:` | `Twenty years I have spent in your household:` | Identical Hebrew syntax `זֶה־לִּי עֶשְׂרִים שָׁנָה` as `31:38` (`זֶה עֶשְׂרִים שָׁנָה`), matching `31:38` `OLV` (`Twenty years I have spent with you`) for cumulative duration to the present moment. |
| 4 | `31:41` | `ODV` | Cross-verse tense drift | `For twenty years I stayed in your household—` | `For twenty years I have been in your household—` | Harmonizes tense with `31:38` `ODV` (`For twenty years I have been with you!`) for identical `זֶה ... עֶשְׂרִים שָׁנָה`. |
| 5 | `31:52` | `OLV` | Pleonasm | `will not cross past this heap toward you, and you will not cross past this heap and this pillar toward me,` | `will not pass beyond this heap toward you, and you will not pass beyond this heap and this pillar toward me,` | Removes redundant `cross past` (2×) for `עָבַר אֶת`; `pass beyond` fits boundary markers (cairn/pillar) cleanly. |
| 6 | `31:52` | `ODV` | Pleonasm | `will never cross past this heap toward you, and you will never cross past this heap and this pillar toward me,` | `will never pass beyond this heap toward you, and you will never pass beyond this heap and this pillar toward me,` | Removes redundant `cross past` (2×) for `עָבַר אֶת`, consistent with `OLV`. |
| 7 | `32:1` | `ODV` | Semantic softening | `Then he set out on his way back home.` | `Then he left and returned home.` | Restores completed `וַיֵּלֶךְ וַיָּשָׁב` (“went and returned to his place”); `set out on his way back` softened a completed return into a mere departure. |
| 8 | `32:5` | `ODV` | Tense mismatch | `I have been living as a foreigner with Laban and stayed there until now.` | `I have lived as a foreigner with Laban and have stayed there until now.` | Fixes awkward tense shift (`have been living ... and stayed`) for `גַּרְתִּי וָאֵחַר עַד־עָתָּה`. |
| 9 | `32:11` | `OLV` | Awkward collocation | `all the faithfulness you have carried out for your servant.` | `all the faithfulness you have extended to your servant.` | Fixes strained English collocation (`faithfulness you have carried out`) for `עָשִׂיתָ` governing the compound `הַחֲסָדִים ... הָאֱמֶת`. |
| 10 | `32:17` | `ODV` | Grammar error | `leave plenty of space between each herd.` | `leave plenty of space between one herd and the next.` | Fixes ungrammatical `between` + singular `each herd` and accurately reflects Hebrew distributive `בֵּין עֵדֶר וּבֵין עֵדֶר`. |
| 11 | `32:26` | `OLV` | Pronoun ambiguity | `he touched the socket of his hip; and the socket of Jacob’s hip was wrenched out of joint` | `he touched the socket of Jacob’s hip; and Jacob’s hip socket was wrenched out of joint` | Eliminates momentary blind-read ambiguity (`his` = the man or Jacob?) before the second clause clarifies Jacob (`בְּכַף־יְרֵכוֹ ... כַּף־יֶרֶךְ יַעֲקֹב`). |
| 12 | `32:32` | `OLV` | Pleonasm | `as he crossed past Penuel,` | `as he passed beyond Penuel,` | Removes redundant `crossed past` for `עָבַר אֶת־פְּנוּאֵל`, consistent with `31:52`. |
| 13 | `33:12` | `ODV` | Tier contradiction | `I will travel right alongside you.”` | `I will lead the way just ahead of you.”` | Resolves direct contradiction with `OLV` (`ahead of you`) and `OAV` (`in front of [alongside] you`) for `וְאֵלְכָה לְנֶגְדֶּךָ` (BDB H5048: *in front of, in sight of*); also clarifies why Jacob asks Esau to go ahead alone in vv. 13–14. |
| 14 | `35:3` | `OLV` | Lexical / motif drift | `let us rise and climb to Bethel, where I will build an altar to the God who answered me in my hour of distress,` | `let us rise and go up to Bethel, where I will build an altar to the God who answered me in my day of distress,` | Restores `עָלָה` cultic-ascent echo with `35:1` (`go up`) and exact `יוֹם` (`day`, not `hour`), matching `OAV` and `ODV`. |
| 15 | `36:4` | `ODV` | Verb-form unevenness | `Adah gave birth to Eliphaz for Esau, Basemath bore Reuel,` | `Adah bore Eliphaz for Esau, Basemath bore Reuel,` | Harmonizes mixed verbs (`gave birth to ... bore`) into clean triple parallel with `36:5` (`and Oholibamah bore...`). |
| 16 | `36:19` | `OLV` | Misplaced appositive | `These are the sons of Esau, and these are their chiefs—that is, Edom.` | `These are the sons of Esau—that is, Edom—and these are their chiefs.` | Fixes English antecedent attachment so singular `הוּא אֱדוֹם` unmistakably modifies `Esau` (not `their chiefs`), matching `36:1`, `36:8`, and `36:19` `ODV`. |

*Note on `GEN 34`:* All 31 verses passed both Stage 1 blind reading and Stage 2 WLC/apparatus checks with **zero edits needed**.

---

## 3. Notable Stage 1 Flags Verified & Intentionally Retained

Key blind-read flags that looked suspicious in isolation but proved faithful to MT/WLC, glossary locks, or intentional apparatus decisions:

- **`31:18` (`OLV`):** `all the possessions he had gained, the livestock in his possession` — intentionally preserves MT’s cognate pleonasm `כָּל־רְכֻשׁוֹ אֲשֶׁר רָכָשׁ מִקְנֵה קִנְיָנוֹ אֲשֶׁר רָכָשׁ` (echoing `12:5`).
- **`31:20, 26, 27` (`OLV`/`ODV`):** `outwitted` (`31:20, 26`) vs. `deceive me` (`31:27`) — mirrors MT’s explicit shortening from `גָּנַב לֵב` (`31:20, 26`) to elliptical `וַתִּגְנֹב אֹתִי` (`31:27`).
- **`31:33` (`OLV`/`ODV`):** `entered Leah’s tent... went out of Leah’s tent` — faithful to MT WLC word order (`וַיֵּצֵא מֵאֹהֶל לֵאָה`).
- **`31:47` (`OAV`/`OLV`/`ODV`):** Aramaic `Jegar-sahadutha` (`יְגַר שָׂהֲדוּתָא`, H3026) and Hebrew `Galeed` — preserved verbatim (sole 2 Aramaic tokens in Torah).
- **`31:51` (`OLV`/`ODV`):** `that I have set up` — faithful to MT `יָרִיתִי` (documented in `exegetical_note`).
- **`31:53` (`OLV`/`ODV`):** `the God of Abraham and the god of Nahor, the gods of their father, judge between us` — faithful to MT plural verb `יִשְׁפְּטוּ` (contrasted with monotheistic singular in Swete LXX).
- **`32:21` (`OLV`):** 4× `face` wordplay (`פָּנָיו ... לְפָנָי ... פָנָיו ... פָנָי`) — brilliantly preserved!
- **`32:29` (`OLV`):** Inverted word order `Not Jacob shall your name be spoken anymore` — faithful to fronted Hebrew negation `לֹא יַעֲקֹב יֵאָמֵר עוֹד`.
- **`32:31–32` (`OLV`/`ODV`):** `Peniel` (`פְּנִיאֵל`) vs. `Penuel` (`פְּנוּאֵל`) — faithfully tracks WLC spelling variation.
- **`33:11` (`OLV`/`ODV`):** `my blessing` (`OLV`) vs. `the gift` (`ODV`) — explicit translator lock documented in `exegetical_note` (`בִּרְכָתִי`).
- **`33:19` (`OLV`/`ODV`):** `a hundred pieces of silver` — explained in `OAV` (`qesitahs [pieces of silver]`) and `exegetical_note` (`H7192`).
- **`34:17` (`OLV`/`ODV`):** `our daughter` — faithful to MT `אֶת־בִּתֵּנוּ` (collective household voice; LXX pluralizes).
- **`34:24` (`OLV`):** `able-bodied man` — unpacks classic Hebraism `יֹצְאֵי שַׁעַר עִירוֹ` (public assembly / military age).
- **`34:27` (`OLV`/`ODV`):** `they had defiled` (`OLV`) vs. passive `had been defiled` (`ODV`) — MT plural `טִמְּאוּ` (collective city complicity) clearly preserved in `OAV`/`OLV`.
- **`36:2, 14` (`OLV`/`ODV`):** `daughter of Zibeon` (`OLV`) / `granddaughter of Zibeon` (`ODV`) — faithful to MT `בַּת־צִבְעוֹן` (SP/LXX variant `son` documented in notes).
- **`36:16` (`OLV`/`ODV`):** `Chief Korah` under Eliphaz — faithful to MT text.
- **`36:22` (`OLV`/`ODV`):** `Hemam` (`הֵימָם`) and **`36:39`** `Hadar` (`הֲדַר`) — faithful to MT (vs. 1 Chr 1:39/50).

---

## 4. Hard-Lock & Governance Verification Checklist

| Gate / Hard Lock | Result | Details |
|---|---|---|
| `H3068` (`יהוה`) `3/3` | **PASS** | `31:3` (1×), `31:49` (1×), `32:10` (1×): `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`; `0` all-caps `LORD`. |
| `31:47` Aramaic `Jegar-sahadutha` | **PASS** | Present across `OAV`, `OLV`, `ODV`. |
| `36:1, 9` harmonized *toledot* | **PASS** | Both read `Now these are the generations of Esau` (`OLV`) / `This is the account of the family line of Esau` (`ODV`). |
| `36:5, 14` Masoretic *Qere* (`Jeush`) | **PASS** | `Ketiv` `יעיש` / `Qere` `יְעוּשׁ` → `Jeush` across all three tiers in both `36:5` and `36:14`. |
| `36:24` `hot springs` | **PASS** | `hot-springs` (`OAV`), `hot springs` (`OLV`, `ODV`). |
| `אַלּוּף` (`H441`) × 43 | **PASS** | Exact count verified: **43** tokens in WLC `ch_36.json`, rendered `Chief`/`chiefs` consistently. |
| `H4676` (`מַצֵּבָה`) × 6 | **PASS** | `31:13, 45, 51, 52; 35:14, 20`: `pillar` across `OLV` and `ODV`. |
| Pass 2A fixes (`פ`/`ס` notes, `35:22` colon, `36:26` *atnaḥ* note) | **PASS** | `35:22` ends with `twelve:` (`OLV`) / `sons:` (`ODV`); `36:26` retains `atnaḥ` vocalization note; `35:23` retains `petuḥah / פ` note. |
| `is_poetry: false` on all 210v | **PASS** | `210/210` verified `false`. |
| Single `[...]` in `OLV`/`ODV` | **PASS** | `0` occurrences across all 6 chapters. |
| Straight ASCII quotes (`'` / `"`) | **PASS** | `0` occurrences across all 4 text fields (`analytical`, `literary`, `dynamic`, `exegetical_note`). |
| Balanced curly quotes (`“ ”` / `‘ ’`) | **PASS** | `100%` balanced chapter-wide across `OAV`, `OLV`, `ODV` (single inner quotes spanning `31:12–13` and `32:5–6` close cleanly). |
| Stray markdown italics in `exegetical_note` | **PASS** | `0` occurrences (only literal underscores in `ch_32.json` / `lxx_text` identifiers at `32:33`). |
| `shall` in `ODV` | **PASS** | `0` occurrences across all 210 verses. |

---

## 5. Official Pipeline Verification (`audit_ot_chapter`)

Ran `pipeline/export_bible.py:audit_ot_chapter` on `GEN 31`–`GEN 36` after all surgical edits:

```text
GEN 31: ([], [])
GEN 32: ([], [])
GEN 33: ([], [])
GEN 34: ([], [])
GEN 35: ([], [])
GEN 36: ([], [])
TOTAL: errors=0, warnings=0
```
