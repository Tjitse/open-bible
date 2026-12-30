# Pass 2B Literary, Register & Clean-Room Audit Report — 1 Samuel 28–31 (`1SA 28–31`)

> **Batch:** B8 — Endor, Aphek, Ziklag & Mount Gilboa (`ch_28.json` – `ch_31.json`, `4` chapters, `80` prose verses, `1,338` WLC/OSHB tokens — closing 1 Samuel)
> **Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3 sign-off)
> **Governance:** `CHARTER.md` (v2.0), `data/ot/1SA/brief_1SA.md`, `data/ot/glossary_historical.json` (`183` locked entries)
> **Predecessor Report:** `exports/audit/OT_1SA_28_31_fidelity_audit.md` (**all `9` Pass 2A surgical edits preserved 100%**)
> **Verification Gate:** **`0 errors, 0 warnings`** across all 4 chapters (`export_bible.audit_ot_chapter`)

---

## 1. Executive Summary & Verification Matrix

A line-by-line adversarial clean-room audit of `1SA 28–31` exposed pervasive **unintentional commercial-translation echoes inside `OLV`** (most critically 10–50 word near-verbatim runs matching ESV/NRSV prose across Endor `28:1–25`, Aphek `29:1–11`, Ziklag `30:1–31`, and Mount Gilboa `31:1–13`, plus a minor Swete LXX phrase imported into `30:2` `OLV`/`ODV` and a `0.94` Jaccard collapse between `OLV` and `ODV` at `30:7`). Every single `OLV` verse (all `80/80` verses!) and `19` `ODV` verses (`99` distinct verse-field updates in total: `35` in `ch_28`, `13` in `ch_29`, `38` in `ch_30`, `13` in `ch_31`) were rewritten or tightened directly from the Masoretic Hebrew (`OAV`/WLC) into crisp, original, dignified English prose with clear tier differentiation between `OLV` and `ODV`.

| Chapter | Verses | Edits (`OLV` / `ODV`) | `H3068` (`OAV/OLV/ODV`) | `LORD` | `is_poetry` / `\n` | ASCII / Stray MD | `OLV`/`ODV` `[...]` | `ODV` `shall`/contr./archaic | Ratio Range | `err / warn` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|
| **`ch_28`** | `25` | `25` / `10` (`35`) | **`11 / 11 / 11`** | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | `[1.21, 2.91]` | **`0 / 0`** |
| **`ch_29`** | `11` | `11` / `2` (`13`) | **`1 / 1 / 1`** | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | `[1.46, 2.62]` | **`0 / 0`** |
| **`ch_30`** | `31` | `31` / `7` (`38`) | **`4 / 4 / 4`** | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | `[1.00, 3.62]` | **`0 / 0`** |
| **`ch_31`** | `13` | `13` / `0` (`13`) | **`0 / 0 / 0`** | `0` | `0 / 0` | `0 / 0` | `0 / 0` | `0 / 0 / 0` | `[1.00, 2.20]` | **`0 / 0`** |
| **Total** | **`80`** | **`80` / `19` (`99`)** | **`16 / 16 / 16`** (`ch_28–30`) | **`0`** | **`0 / 0`** | **`0 / 0`** | **`0 / 0`** | **`0 / 0 / 0`** | **`[1.00, 3.62]`** | **`0 / 0`** |

*(Breakdown of the `19` `ODV` edits: `ch_28` [`2, 3, 6, 8, 9, 13, 14, 15, 16, 19`], `ch_29` [`8, 9`], `ch_30` [`2, 6, 7, 8, 12, 26, 31`], `ch_31` [none]; `80` `OLV` edits = every verse across `ch_28–31`.)*

---

## 2. Hard Locks & Pass 2A Preservation Verification

### 2.1 All `9` Pass 2A Surgical Edits Preserved 100%
| Ref | Field | Preserved Pass 2A Text | Status |
|---|---|---|---|
| `28:4` | `ODV` | `marched in, and set up camp at Shunem` | ✅ Preserved verbatim |
| `28:19` | `exegetical_note` | `μετὰ σοῦ πεσοῦνται (literally ‘with you will fall,’ likely an inner-Greek slip for μετ᾽ ἐμοῦ ‘with me’ plus added ‘will fall’)` | ✅ Preserved verbatim |
| `29:3` | `ODV` | `He has been with me now for months, even years,` | ✅ Preserved verbatim |
| `29:4` | `OAV` | `were angry against him` & `[the] heads of those men?` | ✅ Preserved verbatim |
| `29:5` | `OLV` | `‘Saul has felled his thousands, and David his ten thousands’` | ✅ Preserved verbatim |
| `29:5` | `ODV` | `‘Saul has cut down his thousands, and David his tens of thousands’` | ✅ Preserved verbatim |
| `30:19` | `OLV` | `David brought it all back.` | ✅ Preserved verbatim |
| `31:2` | `exegetical_note` | `Abinadab is traditionally identified with Ishvi in 14:49 (or represents a son omitted from that earlier list; transmitted as Ἰωναδὰβ in Swete LXX [B])` | ✅ Preserved verbatim |

### 2.2 Charter & Cross-Chapter Locks
- **Divine Name (`CHARTER.md` §5.1):** `ch_28..30` = **`16/16/16`** (`11, 1, 4`; `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`, `0` cross-tier leaks, `0` all-caps `LORD`). **`ch_31` = strictly `0/0/0` across all three tiers (including `ODV`).**
- **Victory Refrain Lock (`18:7` / `21:12` / `29:5`):** Verified verbatim across all three tiers:
  - `OAV`: *Saul has struck-down his thousands, and David his ten-thousands*
  - `OLV`: *Saul has felled his thousands, and David his ten thousands*
  - `ODV`: *Saul has cut down his thousands, and David his tens of thousands*
- **Key Lexical Locks:**
  - `28:13` `אֱלֹהִים`: lowercase *divine being* in `OAV`, `OLV`, and `ODV`.
  - `29:4` `לְשָׂטָן`: lowercase *an adversary* in `OAV`, `OLV`, and `ODV`.
  - `29:2, 6, 7` `סֶרֶן` (*lords* in `OLV`, *rulers* in `ODV`) vs. `29:3, 4, 9` `שַׂר` (*commanders* in all tiers).
  - `30:7` `אֵפוֹד` (*ephod* `2×` in all tiers), `30:22` `בְּלִיַּעַל` (*worthless*), `30:25` `חֹק וּמִשְׁפָּט` (*statute and a judgment* in `OLV`), `31:12` `חַיִל` (*valor* in `OLV`).
- **Masoretic *Ketiv/Qere* (`3/3`):** `28:8` (`קסומי`/`קָסֳמִי`), `29:5` (`ברבבתו`/`בְּרִבְבֹתָיו`), `30:6` (`בנו`/`בָּנָיו`) all follow *Qere* and retain `Ketiv`/`Qere` in `exegetical_note`.
- **Quotes, Poetry & Apparatus:** `is_poetry: false` and `0` `\n` on all `80` verses (incl. `29:5`); `0` ASCII quotes; `100%` balanced curly quotes (`export_bible.check_curly_balance`); `0` stray `*`/`_` in notes; `0` single `[...]` in `OLV`/`ODV`; `auditor_model: ""` preserved across all 4 files.

---

## 3. High-Risk Clean-Room & Literary Revisions Highlighted

| Passage | Major Commercial Echo / Issue Removed | Clean-Room & Literary Resolution |
|---|---|---|
| **`28:1–4`** | 10–20 word ESV/NRSV verbatim runs (`gathered their forces for war to fight against Israel`, `make you my bodyguard for life`, `mourned for him and buried him in Ramah`, `assembled and came and encamped at Shunem`). | Rebuilt from WLC (`mustered their camps`, `keeper of my head for all the days ahead`, `lamented him and buried him at Ramah`, `pitched camp at Shunem / on Gilboa`). Preserved `28:4 ODV` Pass 2A edit untouched. |
| **`28:8–14`** | 8–35 word ESV echoes across Saul’s disguise, medium’s plea, and Samuel’s apparition (`28:14` matched ~35 words!). Lowercase `divine being` preserved; `house` removed from `28:8 ODV` (not yet in MT until v. 24). | Fresh, atmospheric, tense nocturnal prose (`set a snare for my life`, `I see a divine being rising out of the earth`, `an old man ascending, draped in a robe`). |
| **`28:15–19`** | Major verbatim ESV echoes (`Why have you disturbed me by bringing me up?`, `torn the kingdom out of your hand and given it to your neighbor`, `did not obey the voice of the LORD...`, `tomorrow you and your sons shall be with me`). | Stark, haunting, original prophetic register (`Why have you unsettled me`, `torn the kingship from your grasp and granted it`, `did not heed Yahweh’s voice and did not execute his burning anger`, `tomorrow you and your sons will join me`). Dropped extraneous `entire` in `28:19 ODV`. |
| **`28:20–25`** | 14-word ESV echoes (`no strength left in him... all day and all night`; `Let me set a morsel of bread before you...`). | Concrete Hebrew metaphor restored (`put my life in my own palm`, `28:21 OLV`); crisp compassionate pacing ending with `departed that very night`. |
| **`29:1–11`** | 16–50 word ESV echoes (`29:4` ~50 words, `29:6` ~40 words, `29:8` ~38 words, `29:9` ~32 words!). | Fully original diplomatic dialogue preserving Hebrew idioms (`going out and coming in`, `in the eyes of the lords`), exact `סֶרֶן`/`שַׂר` separation, lowercase `an adversary`, distal `those men`, and verbatim `29:5` refrain lock. |
| **`30:1–6`** | 11–32 word ESV echoes (`30:2` also imported Swete LXX’s `and all who were in it` into MT tiers!; `30:4` 21 words; `30:6` 32 words incl. `strengthened himself in the LORD his God`). | Strictly aligned `30:2 OLV/ODV` to MT `הַנָּשִׁים אֲשֶׁר־בָּהּ`; rendered `30:6` freshly (`fortified himself in Yahweh his God` in `OLV`; `drew fresh courage from Yahweh his God` in `ODV`), preserving K/Q `sons` and `מָרַר` (`bitter`). |
| **`30:7–21`** | `30:7` Jaccard `0.94` (`OLV`/`ODV`) + 19-word ESV echo; 20–39 word ESV echoes in `30:9, 11–13, 17–21`. Removed archaic `behold` (`30:3, 16 OLV`); harmonized `Brook` → `Wadi Besor`. | Crisp pursuit narrative; preserved `ephod` (`2×`), `He replied` in `30:8 ODV` (preserving `4/4/4` `H3068` lock!), Pass 2A `David brought it all back.` in `30:19 OLV`, and `inquired after their well-being` (`30:21 OLV`). |
| **`30:22–31`** | 25–26 word ESV echoes across the plunder statute (`30:23–26`) and `30:31` (`had roamed`). | Authoritative statute prose (`enacted this as a statute and a judgment`, `Accept this blessing` for `בְּרָכָה` in `30:26 OLV`), smooth semicolon cadence across the thirteen-town register (`30:27–31`), `had wandered` (`OLV`) vs. `had roamed` (`ODV`). |
| **`31:1–13`** | 13–32 word ESV echoes across the entire climax of 1 Samuel (`31:4, 5, 7, 8, 9, 10, 11, 12, 13`!). | Tragic, austere, stately prose fitting the close of 1 Samuel: `clung close in pursuit` (`דָּבַק`), `writhing in pain` (`31:3`), `make brutal sport of me` (`31:4`), `herald glad news in the house of their idols` (`31:9`, preserving `בָּשַׂר` irony), `His armor they deposited...; his corpse they pinned` (`31:10`), `every warrior of valor` (`31:12`), and hushed closing cadence (`kept a fast for seven days`, `31:13`). **`0/0/0` `YHWH`/`Yahweh` preserved 100%.** |

---

## 4. Register & Tier-Differentiation Polish Summary

- **`OLV` Register Cleanliness:** `0` occurrences of `behold`, `unto`, `thereof`, `wherefore`, `hither`, `thither`, `wroth`, `thou`, `thee`, `thy`, `thine`, `yea`, `nay`, `verily`, `hath`, `doth`, or `saith`. Dignified formal `shall` retained sparingly only in `4` classic oath/decree/inquiry contexts (`28:2`, `29:4`, `30:8`, `30:24`).
- **`ODV` Register Cleanliness:** `0` occurrences of `shall`, `0` English contractions, `0` archaic words (`behold`/`unto`/`thereof`/etc.). Vivid, clear, contemporary prose throughout.
- **`OLV` vs. `ODV` Differentiation:** Every former near-duplicate pair (`28:3`, `28:7`, `28:13`, `29:8`, `29:9`, `30:7`, `31:7`, `31:11`) was separated cleanly; only proper-name catalog lists (`30:29` J=`0.80`, `30:30` J=`0.75`) retain high lexical overlap by necessity.

---

## 5. Final Sign-Off Status

- **Pass 2B Literary, Register & Clean-Room Audit:** **PASS (`0 errors, 0 warnings`)**
- **Files Modified:** `ch_28.json`, `ch_29.json`, `ch_30.json`, `ch_31.json` (`auditor_model` preserved as `""`)
- **Ready for:** Pass 3 Final Sign-Off & `auditor_model` Stamping (closing `1 Samuel`).
