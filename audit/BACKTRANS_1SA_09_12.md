# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off — 1 Samuel 9–12 (`1SA 9–12`)

- **Scope:** `json/ot/1SA/ch_09.json` – `ch_12.json` (`4` chapters, **`94` prose verses**, **`1,618` WLC/OSHB tokens**)
- **Governance:** `CHARTER.md` v2.0, `data\ot\1SA\brief_1SA.md`, `data\ot\glossary_historical.json`
- **Stage 1 Blind Scratch File:** `<local-path>` *(completed strictly from `literary` [OLV] and `dynamic` [ODV] only — zero Hebrew, zero OAV, zero notes, zero briefs, zero prior audit reports)*
- **Prior Pass Reports Reconciled:**
  - `audit/OT_1SA_09_12_fidelity_audit.md` (Pass 2A)
  - `audit/OT_1SA_09_12_literary_audit.md` (Pass 2B)
- **Final `auditor_model` Stamp (all 4 chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Surgical Edits Applied in Pass 3:** **`15` field edits across `14` verses** (`6` `OLV`, `9` `ODV`; `OAV` and `exegetical_note` left byte-identical)
- **Final Automated Gate:** `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` for `c in (9, 10, 11, 12)` → **`0 errors, 0 warnings`** on ALL 4 chapters (`FINAL_PASS3_ALL_OK=True`)

---

## 1. Per-Chapter Final Sign-Off Matrix

| Ch | Vv | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | `LORD` | `ascii_q` | Curly Balance (Tiers / Notes) | `ODV` `shall` / Contr. | Single `[...]` (`OLV`/`ODV`) | Markdown in Notes | Ident. `OLV==ODV` | `auditor_model` Stamp | Gate Result |
|---:|---:|---:|---:|---|---:|---:|---|---|---:|---:|---:|---|---|
| `9` | 27 | 0 | 0 | **`2 / 2 / 2 / 2`** | 0 | 0 | `True / 0 err` | `0 / 0` | 0 | 0 | 0 | Verified | **`0 / 0`** |
| `10` | 27 | 0 | 0 | **`9 / 9 / 9 / 9`** | 0 | 0 | `True / 0 err` | `0 / 0` | 0 | 0 | 0 | Verified | **`0 / 0`** |
| `11` | 15 | 0 | 0 | **`4 / 4 / 4 / 4`** | 0 | 0 | `True / 0 err` | `0 / 0` | 0 | 0 | 0 | Verified | **`0 / 0`** |
| `12` | 25 | 0 | 0 | **`32 / 32 / 32 / 32`** | 0 | 0 | `True / 0 err` | `0 / 0` | 0 | 0 | 0 | Verified | **`0 / 0`** |
| **Total** | **94** | **0** | **0** | **`47 / 47 / 47 / 47`** | **0** | **0** | **100% balanced** | **`0 / 0`** | **0** | **0** | **0** | **4 / 4 stamped** | **PASS (`0 / 0`)** |

---

## 2. Hard-Lock & Prior-Pass Preservation Check

| Lock | Status | Verified Detail |
|---|---|---|
| `H3068` Tetragrammaton (`2, 9, 4, 32`) | **PASS** | `47 / 47 / 47 / 47` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`) |
| `9:9` `רֹאֶה` (`H7203`) *seer* | **PASS** | Locked across `OAV`, `OLV`, `ODV` (`9:9 [2×], 11, 18, 19`) |
| `9:16; 10:1` `נָגִיד` (`H5057`) *ruler/prince* | **PASS** | Locked across all 3 tiers (`ruler [prince]` in `OAV`, `ruler` in `OLV`/`ODV`) |
| `9:24` Qal imperative 2ms `שִׂים` | **PASS** | `Set [it] before you` (`OAV`), `Set it before you` (`OLV`), `Put it in front of you` (`ODV`) |
| `12:3, 5` `מָשִׁיחַ` (`H4899`) *anointed one* | **PASS** | `anointed-one` (`OAV`), `anointed one` (`OLV`/`ODV`) |
| `12:11` `בְּדָן` (`H917`) *Bedan* | **PASS** | Retained in all 3 tiers (`Barak` LXX/Peshitta variant noted) |
| All `7` Masoretic *Ketiv/Qere* vv (`9:1, 9:26, 10:7, 10:21, 11:6, 11:9, 12:10`) | **PASS** | Primary tiers strictly follow *Qere*; both `Ketiv` and `Qere` documented in `exegetical_note` |
| Prose formatting (`is_poetry: false`, `0` `\n`) | **PASS** | Verified on all `94 / 94` verses |
| Glossary alignment (`peace offerings` / `fellowship offerings` for `שְׁלָמִים`) | **PASS** | Matches `glossary_historical.json` lock verbatim |

---

## 3. Itemized Surgical Edits Applied in Pass 3 (`15` Field Edits)

Every edit below was triggered directly by a **Stage 1 blind back-translation flag**, then verified against the WLC/OSHB Hebrew base text and Swete LXX (`B`) in Stage 2:

| # | Ref | Tier | Stage 1 Blind Flag & Hebrew Basis | Before → After |
|---:|---|---|---|---|
| 1 | **`9:6`** | `OLV` | Aspect drift: `אֲשֶׁר־הָלַכְנוּ עָלֶיהָ` is Qal *qatal* (`have gone / set out on`), not future obligation (`should take`). | `perhaps he will show us the course we should take on our errand.”` → `perhaps he will tell us the way for the journey we have set out on.”` |
| 2 | **`9:7`** | `OLV` | False implication: `left` implied they once carried a gift. MT `וּתְשׁוּרָה אֵין־לְהָבִיא` simply states none is available to bring. | `and we have no gift left for the man of God.` → `and we have no gift to bring the man of God.` |
| 3 | **`9:9`** | `OLV` | Lexical distinction: `לְכוּ וְנֵלְכָה` is `הָלַךְ` (*go*), not *seek* (which blurs `לִדְרוֹשׁ` *inquire* in the same sentence). | `“Come, let us seek the seer”` → `“Come, let us go to the seer”` |
| 4 | **`9:13`** | `OLV` | Volitional drift: `כִּי לֹא־יֹאכַל הָעָם` is simple future/customary (*will not eat*), not defiant *refuse*. | `The people refuse to eat until he arrives` → `The people will not eat until he arrives` |
| 5 | **`10:5`** | `OLV` | Spatial ambiguity: *prophesying behind a harp…* could read as hiding behind instruments. MT `וְלִפְנֵיהֶם נֵבֶל וְתֹף וְחָלִיל וְכִנּוֹר וְהֵמָּה מִתְנַבְּאִים` places the instruments ahead of them in procession. | `prophesying behind a harp, a tambourine, a flute, and a lyre.` → `with a harp, a tambourine, a flute, and a lyre ahead of them as they prophesy.` |
| 6 | **`10:9`** | `ODV` | Dropped motif: `לֵב אַחֵר` (*another heart*) echoes `10:6` (*another/different person*). Restored without commercial cliché. | `God transformed his heart,` → `God transformed his heart into another,` |
| 7 | **`10:16`** | `OLV` | Register/sense drift: `אָמַר שְׁמוּאֵל` was a private word (`9:27–10:1`), not a public *announcement*. | `which Samuel had announced,` → `which Samuel had spoken of,` |
| 8 | **`10:19`** | `ODV` | Dropped adversative `כִּי`: `כִּי־מֶלֶךְ תָּשִׂים עָלֵינוּ` (*Rather / Instead, set a king over us*). Restored contrastive force without importing LXX `לֹא` (*No!*). | `‘Set a king over us.’` → `‘Instead, set a king over us.’` |
| 9 | **`11:2`** | `ODV` | Euphemistic softening: `בִּנְקוֹר` (`נָקַר` H5365; Swete LXX `ἐξορύξαι`) specifically denotes physically *gouging out* the right eye, not merely *blinding*. | `that I blind the right eye of every man among you,` → `that I gouge out the right eye of every man among you,` |
| 10 | **`11:15`** | `ODV` | Harmonization drift: Hiphil `וַיַּמְלִכוּ` means *made Saul king*, not merely *confirmed* (harmonizing back to ch. 10). | `where they confirmed Saul as king before Yahweh.` → `where they made Saul king before Yahweh.` |
| 11 | **`12:5`** | `ODV` | Forensic polarity shift: Samuel invoked Yahweh as witness *against you* (`בָּכֶם`), and the people answered `עֵד` (*[He is] witness*), NOT *our witness*. | `“He is our witness,” they replied.` → `“He is a witness,” they replied.` |
| 12 | **`12:14`** | `ODV` | Number precision: `אֶת־פִּי יְהוָה` (*the mouth/command of Yahweh*) is singular, matching `OLV`. | `rebel against Yahweh’s commands,` → `rebel against Yahweh’s command,` |
| 13 | **`12:15`** | `OLV` | Temporal/logical ambiguity: Blind read of `against you and against your ancestors` implied Yahweh would strike already-dead ancestors. Aligned with our own `exegetical_note` comparative sense (`OAV` retains literal `and against your [pl.] fathers`, and Swete LXX *and against your king* remains noted). | `then Yahweh’s hand will be turned against you and against your ancestors.` → `then Yahweh’s hand will be against you, as it was against your ancestors.` |
| 14 | **`12:15`** | `ODV` | Number precision: `אֶת־פִּי יְהוָה` singular (matches `12:14`). | `rebel against Yahweh’s commands,` → `rebel against Yahweh’s command,` |
| 15 | **`12:23`** | `ODV` | Redundant idiom: conflation of *As for me* + *For my part*. | `As for my part, I would never sin against Yahweh` → `As for me, I would never sin against Yahweh` |

---

## 4. Notable Stage 1 Flags Verified Faithful (No Edit Required)

- **`9:4` (`he → they → he`):** Faithfully mirrors MT WLC singular `וַיַּעֲבֹר` (3×) alternating with plural `וַיַּעַבְרוּ` and `מָצָאוּ` (documented in `exegetical_note` alongside LXX harmonization).
- **`9:19` (`you and your companion/servant`):** Faithfully reflects plural `וַאֲכַלְתֶּם` (documented against singular Swete LXX `φάγε`).
- **`9:20` (`everything Israel prizes belong` vs. `all the desire of Israel turned`):** Both valid facets of `כָּל־חֶמְדַּת יִשְׂרָאֵל`, explicitly explained in `exegetical_note`.
- **`9:24` (`ODV` omission of `I said`):** Acceptable dynamic compression; Qal imperative `Put it in front of you and eat` intact.
- **`9:26` (`They awakened early` before Samuel calls Saul up):** Faithfully mirrors MT `וַיַּשְׁכִּמוּ` (Swete LXX omission documented in `exegetical_note`).
- **`10:1` (`OLV` rhetorical question vs. `ODV` emphatic statement):** Intentional tier contrast; `ODV` covenantal rendering of `נַחֲלָה` matches `glossary_historical.json`.
- **`10:22` (`OLV`/`ODV` `the man`):** Previously cleared in Pass 2A (`OAV` retains anarthrous `a man`; both MT and Swete LXX `ὁ ἀνὴρ` documented).
- **`11:10` (`OLV` omits addressee):** Faithfully reflects MT (addressee *to Nahash the Ammonite* is supplied in Swete LXX `B`, documented in note).
- **`11:13` (`ODV` `won a great victory`):** Previously reviewed and accepted in Pass 2A §3.4.
- **`12:18` (`ODV` `deep awe`) & `12:21` (`ODV` `empty idols`):** Natural dynamic renderings faithfully anchored beside more formal `OLV` (`profound fear`, `empty things`).

---

## 5. Final Sign-Off

**1 Samuel 9–12 (`1SA 9–12`, 94 prose verses, 1,618 tokens) is SIGNED OFF as Pass 3 Complete (`0 errors, 0 warnings` across all 4 chapters).**
