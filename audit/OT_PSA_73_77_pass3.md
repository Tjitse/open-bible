# Pass 3 Strict Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B13: Chapters 73–77

> **Governance:** Strictly audited against `CHARTER.md` (v2.0) and `data\ot\PSA\brief_PSA.md`.
> **Protocol:** Strict Two-Stage Blind Back-Translation — **Stage 1** read *only* English `analytical`/`literary`/`dynamic` strings (zero source data, zero `exegetical_note`, zero Pass 2A/2B reports). **Stage 2** cross-checked every Stage 1 flag against `data/ot/PSA/ch_73..77.json`, `sources/LXX-Swete-1930/` (`Psa 72–76` CSVs), `BrownDriverBriggs.xml`, and Pass 2A/2B reports.
> **Status:** **CERTIFIED & STAMPED.** `8` minimal, source-verified surgical edits applied (`ch_73.json`: 3; `ch_74.json`: 2; `ch_75.json`: 1; `ch_76.json`: 1; `ch_77.json`: 1). **ALL `5/5` Pass 2A apparatus edits and Pass 2B clean-room de-echoing preserved.** `auditor_model` stamped across all `5` chapter files *after* clean verification.

---

## 1. Executive Summary & Hard-Lock Certification Matrix

| Metric / Hard Lock | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters certified | `5` (`73–77`) | `5` (`73–77`) | PASS |
| Total verses (MT) | `96` | `96` (`28+23+11+13+21`) | PASS |
| Prose / Poetry split | `3` prose / `93` poetry | `3` prose (`75:1, 76:1, 77:1`, `0` `\n`) / `93` poetry (incl. Cat B `73:1, 74:1`, exact line parity) | PASS |
| `H3068` (`יְהֹוָה`) | `3` | `3` (`74:18; 75:9; 76:12`) | PASS |
| `H3069` (`יְהוִה`) | `1` | `1` (`73:28`, `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| `YHWH` / `Yahweh` tier totals | `4 / 4 / 4` | `4 / 4 / 4` (`0` all-caps `LORD`) | PASS |
| `H3050` (`77:12` *Yah*) | `1` (all 3 tiers) | `1` (`Yah` in `OAV`/`OLV`/`ODV`) | PASS |
| `H5542` (*Selah*) | `6 / 6` | `6 / 6` (`75:4; 76:4, 10; 77:4, 10, 16`, dedicated `\nSelah` line in all 3 tiers) | PASS |
| *Ketiv/Qere* | `8` vv / `9` pairs | `8 / 9` exact (*Qere* in main tiers) | PASS |
| `73:22–23` false `Sp2fs` (`2ms`) | masculine `you` | Verified intact (`0` feminine pronouns) | PASS |
| `74:13` `H8577b` (`תַנִּינִים`) | `sea monsters / dragons` | `sea-monsters` (`OAV`) / `sea monsters` (`OLV`) / `sea dragons` (`ODV`); `0` jackals | PASS |
| True Swete CSV (`Psa 72–76`) | `96 / 96` | `96 / 96` verbatim NFC match (`0` bare OXIA) | PASS |
| Balanced curly quotes (chapter & note) | `100%` | `100%` (`0` unbalanced quotes, `0` ASCII quotes) | PASS |
| Single `[...]` in `OLV` / `ODV` | `0 / 0` | `0 / 0` | PASS |
| Markdown `*`/`_` anywhere | `0` | `0` | PASS |
| `OLV` / `ODV` `shall` / contractions / vocative `O` | `0 / 0` | `0 / 0` | PASS |
| Doubled words / tier collisions | `0 / 0` | `0 / 0` | PASS |
| Pass 2A apparatus edits intact | `5 / 5` | `5 / 5` (`73:3, 73:20, 74:10, 75:5, 77:1`) | PASS |
| `auditor_ok` | `5` | `5` (exact stamp confirmed on all 5 files) | PASS |

---

## 2. Itemized Surgical Edits Applied (`8` Edits Across `5` Files)

All `8` edits originated directly from blind Stage 1 flags verified against the Hebrew MT (`data/ot/PSA/ch_73..77.json`), `sources/HebrewLexicon/BrownDriverBriggs.xml`, and direct Swete CSV (`sources/LXX-Swete-1930/`, `Psa 72–76`):

| # | File | Ref | Tier / Field | Stage 1 Flag & Stage 2 Source Evidence | Before | After |
|---:|---|---|---|---|---|---|
| 1 | `ch_73.json` | **`73:12`** | `ODV` | **S1-8:** Clunky doubled verb (`Look ... look like`); weakens demonstrative `הִנֵּה־אֵלֶּה`. | `Look at what the wicked look like:\nuntroubled year after year, they pile up riches.` | `Here is what the wicked are like:\nuntroubled year after year, they pile up riches.` |
| 2 | `ch_73.json` | **`73:27`** | `OLV` | **S1-15:** Semantic drift (`you silence`) for Hiphil `הִצְמַתָּה` (`H6789`). `BrownDriverBriggs.xml` defines `צָמַת` as *‘put an end to, exterminate’* (Hiph. *‘exterminate, annihilate’*); Swete `72:27` reads `ἐξωλέθρευσας`. Clean-room replacement avoids ESV/NIV/NASB/CSB/BSB echoes. | `you silence all who turn unfaithfully away from you.` | `you blot out all who turn unfaithfully away from you.` |
| 3 | `ch_73.json` | **`73:27`** | `exegetical_note` | Aligns apparatus gloss with `BrownDriverBriggs.xml` (removes unsupported `silence` gloss). | `‘put an end to, silence, destroy,’ H6789` | `‘put an end to, exterminate, destroy,’ H6789` |
| 4 | `ch_74.json` | **`74:1`** | `ODV` | **S1-17:** Temporal key motif `לָנֶצַח` (`H5331`, *forever*, `4×` in Ps 74: vv. 1, 3, 10, 19) softened to degree (`so completely`). Replacement restores `forever` while avoiding NIV/CSB/BSB echo `rejected us forever`. | `Why, God, have you rejected us so completely?` | `Why, God, have you shut us out forever?` |
| 5 | `ch_74.json` | **`74:19`** | `ODV` | **S1-26:** Restores species nuance `turtledove` for `תּוֹרֶךָ` (`H8449`). | `Do not surrender your vulnerable dove to the jaws of wild beasts;` | `Do not surrender your defenseless turtledove to the jaws of wild beasts;` |
| 6 | `ch_75.json` | **`75:10`** | `ODV` | **S1-34:** Removes unwarranted addition `of his deeds` on objectless Hiphil `אַגִּיד` (`H5046`, echoing vv. 3–9 oracle). | `As for me, I will tell of his deeds forever;` | `As for me, I will proclaim it forever;` |
| 7 | `ch_76.json` | **`76:6`** | `OLV` | **S1-37:** Semantic shift (`stripped of their spoil` implies captured loot) for Hithpolel `אֶשְׁתּוֹלְלוּ` (`H7997`, `שָׁלַל II`: *‘be spoiled, plundered, stripped’*). Clean-room replacement avoids ESV `stripped of their spoil` and NIV `lie plundered`. | `The stouthearted warriors have been stripped of their spoil;` | `The stouthearted warriors have been stripped bare;` |
| 8 | `ch_77.json` | **`77:8`** | `ODV` | **S1-47:** Tense/aspect shift (`Has ... rejected`) flattened Hebrew *yiktol* `יִזְנַח` (future rhetorical question; Swete `ἀπώσεται` future) into the *qatal* pattern of vv. 9–10 (`אָפֵס`, `גָּמַר`, `שָׁכַח`, `קָפַץ`). | `“Has the Lord rejected us for all eternity?` | `“Will the Lord reject us for all eternity?` |

---

## 3. Stage 1 Blind Flag Disposition Summary (`53` Flags Evaluated)

| Chapter | Flagged Refs (Stage 1 Blind) | Fixed in Stage 2 | Cleared as Accurate / Idiomatic / Source-Justified |
|---|---|---:|---|
| **PSA 73** | `3, 4, 6, 7, 8, 9, 10, 12, 14, 17, 18, 20, 23, 24, 26, 27, 28` | **`3` edits (`73:12, 73:27 ×2`)** | `73:3` (`שָׁלוֹם` ease), `73:4` (`חַרְצֻבּוֹת`/`אוּלָם`), `73:6` (`collar` valid), `73:7` (dual `עֵינֵמוֹ` rendered pl. in OLV/ODV; sg. verb `יָצָא`), `73:8–9` (dynamic register), `73:10` (Qere `יָשׁוּב`, Niphal `יִמָּצוּ` & ambiguous `עַמּוֹ` accurately preserved in OAV/OLV, validly resolved in ODV), `73:14` (ongoing state `וָאֱהִי... כָּל־הַיּוֹם`), `73:17` (plural of extension `מִקְדְּשֵׁי־אֵל` = sanctuary), `73:18, 23, 24, 26` (idiomatic aspect & concessive `כָּלָה`), `73:20` (syncopated Hiph. inf. `בָּעִיר`), `73:28` (`H3069` compound lock intact). |
| **PSA 74** | `1, 3, 4, 5, 6, 11, 12, 13, 14, 16, 18, 19, 22, 23` | **`2` edits (`74:1, 74:19`)** | `74:3` (`and see` smooths dynamic), `74:4` (polysemy `אוֹתֹתָם אֹתוֹת`), `74:5` (crux `יִוָּדַע כְּמֵבִיא`), `74:6` (Qere `וְעַתָּה` ‘and now / and then’), `74:11` (Qere `חֵיקְךָ` + pregnant `כַלֵּה`), `74:12` (1cs `מַלְכִּי`, intensive pl. `יְשׁוּעוֹת`), `74:13` (`H8577b` locked), `74:14` (poetic `לְעָם לְצִיִּים` = animal bands), `74:16` (`מָאוֹר`), `74:18` (`H3068` lock), `74:22` (generic sg. `נָבָל` → ODV `fools`), `74:23` (`קוֹל`/`שְׁאוֹן`). |
| **PSA 75** | `2, 4, 5, 6, 9, 10, 11` | **`1` edit (`75:10`)** | `75:2` (`וְקָרוֹב שְׁמֶךָ` + impersonal `סִפְּרוּ`), `75:4` (gnomic `תִכַּנְתִּי` + `\nSelah`), `75:5` (performative `אָמַרְתִּי`), `75:6` (`בְצַוָּאר עָתָק`), `75:9` (`H3068` lock + cup of wrath), `75:11` (1cs `אֲגַדֵּעַ`). |
| **PSA 76** | `2, 3, 5, 6, 7, 8, 11, 12, 13` | **`1` edit (`76:6`)** | `76:2` (Niphal tolerative/reflexive `נוֹדָע`), `76:3` (`סֻכּוֹ`/`מְעוֹנָתוֹ`), `76:5` (comparative `מֵהַרְרֵי־טָרֶף`), `76:7–8` (`נִרְדָּם`, `מֵאָז אַפֶּךָ`), `76:11` (`חֲמַת`/`תַּחְגֹּר` crux), `76:12` (`H3068` lock + `כָּל־סְבִיבָיו`), `76:13` (vintner `יִבְצֹר`). |
| **PSA 77** | `3, 5, 6, 7, 8, 10, 11, 12, 14, 18, 21` | **`1` edit (`77:8`)** | `77:3` (`נִגְּרָה`), `77:5` (`שְׁמֻרוֹת`), `77:6–7` (`חִשַּׁבְתִּי`/`נְגִינָתִי`), `77:10` (personified `בְּאַף` + `\nSelah`), `77:11` (crux `חַלּוֹתִי` / `שְׁנוֹת` HVqc), `77:12` (`Yah` lock + Qere `אֶזְכּוֹר` + collective sg. `פִּלְאֶךָ`), `77:14` (`בַּקֹּדֶשׁ`), `77:18` (`חֲצָצֶיךָ`), `77:21` (shepherd simile `כַצֹּאן`). |

---

## 4. Pass 2A Apparatus & Pass 2B Preservation Check

All `5/5` Pass 2A source-verified edits verified **100% verbatim intact**:
1. `PSA 73:3`: `BDB הָלַל II` — **PASS**
2. `PSA 73:20`: `after בָּעִיר (following אֲדֹנָי` — **PASS**
3. `PSA 74:10`: `BDB צַר III, H6862—not homograph צַר IV` — **PASS**
4. `PSA 75:5`: `BDB הָלַל II` — **PASS**
5. `PSA 77:1`: `Ps 62:1 reads עַל־יְדוּתוּן without K/Q` — **PASS**

All `41` Pass 2B clean-room/literary edits remain preserved except the `2` surgical semantic-accuracy refinements (`73:27` `OLV` `silence` → `blot out`; `76:6` `OLV` `stripped of their spoil` → `stripped bare`), both of which maintain clean-room distinctness from all commercial English versions.

---

## 5. Final Certification Stamp Confirmation

Applied *only after* clean pre-stamp verification passed with `0` errors and `0` warnings across all `5` files:

```json
"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"
```

Confirmed identical byte-for-byte on:
- `json/ot/PSA/ch_73.json`
- `json/ot/PSA/ch_74.json`
- `json/ot/PSA/ch_75.json`
- `json/ot/PSA/ch_76.json`
- `json/ot/PSA/ch_77.json`

---

## 6. Post-Stamp Automated Verifier Outputs

### `verify_wisdom.verify_range("PSA", range(73, 78))`
```python
{'book': 'PSA', 'chapters': 5, 'verses': 96, 'issues': [], 'warnings': [], 'info': [],
 'h3068': 3, 'h3069': 1, 'h3050': 1,
 'oav_yhwh': 4, 'olv_yahweh': 4, 'odv_yahweh': 4,
 'poetry': 93, 'sheol_ok': 0, 'kq_ok': 8, 'kq_total': 8, 'kq_pairs': 9, 'auditor_ok': 5}
```

### `export_bible.audit_ot_chapter("PSA", ch, src, tr)`
- `ch_73 (auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)')`: `errs=[], warns=[]`
- `ch_74 (auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)')`: `errs=[], warns=[]`
- `ch_75 (auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)')`: `errs=[], warns=[]`
- `ch_76 (auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)')`: `errs=[], warns=[]`
- `ch_77 (auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)')`: `errs=[], warns=[]`

### Pass 3 Custom Hygiene & Hard-Lock Suite
```
prose=3, poetry=93, selah_ok=6, swete_ok=96/96
Issues (0):
```
