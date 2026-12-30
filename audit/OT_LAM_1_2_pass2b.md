# Pass 2B Literary & Clean-Room Audit Report — Lamentations (`LAM`) 1–2

> **Scope:** `LAM 1–2` (`44` poetic verses, `756` WLC tokens: `ch_01` `375`, `ch_02` `381`).  
> **Governance:** `CHARTER.md` v2.0 | `brief_LAM.md` | `glossary_major_prophets.json`.  
> **Status:** Complete. **`34` surgical edits applied** (`19` in `ch_01.json`, `15` in `ch_02.json`). `auditor_model` left **`""`** for Pass 3.

---

## 1. Automated Gate & Hard-Lock Verification

| Gate | `LAM 1` | `LAM 2` | Status |
|---|---:|---:|:---:|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | **PASS** |
| `is_poetry: true` | `22 / 22` | `22 / 22` | **PASS** |
| Exact `\n` line-break parity (`OAV`/`OLV`/`ODV`) | `22 / 22` | `22 / 22` | **PASS** |
| Word-ratio range (`[0.85, 4.20]`) | `[1.62, 2.81]` | `[1.83, 2.93]` | **PASS** |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `7×` (`5, 9, 11, 12, 17, 18, 20`) | `7×` (`6, 7, 8, 9, 17, 20, 22`) | **PASS** |
| `H136` (standalone `Lord`) | `3×` (`14, 15 bis`) | `7×` (`1, 2, 5, 7, 18, 19, 20`) | **PASS** |
| Masoretic *Ketiv/Qere* (`Qere` in text, both in note) | `3 / 3` (`1:6, 1:11, 1:18`) | `3 / 3` (`2:2, 2:14, 2:19`) | **PASS** |
| `1:1` LXX prose superscription | Notes-only (`Codex Vaticanus`) | N/A | **PASS** |
| ASCII quotes / unbalanced curly quotes | `0 / 0` | `0 / 0` | **PASS** |
| `behold` / `shall` / contractions / `[...]` (`OLV`/`ODV`) | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS** |
| Doubled words / stray `*` or `_` / meta-language | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| All-caps `LORD` in primary tiers | `0` | `0` | **PASS** |

### Pass 2A Fixes & Hard Locks Preserved
- `1:13` `OLV`: **`he overpowered`** — preserved.
- `1:16` `OLV` / `ODV`: **`prevailed`** — preserved.
- `1:19` `OLV`: **`restore their lives`** — preserved.
- `2:11` `OAV` / `OLV`: **`liver`** — preserved.
- `2:14` `OAV`: **`turn-back your captivity`** — preserved.
- `2:15` `OAV`: **`used-to-say`** — preserved.
- `2:16` `OLV` / `ODV`: **`grind their teeth`** — preserved.

### External Witness Spot-Check
- Verified `4QLam` (`4Q111`) genuinely attests transposed `Pe–Ayin` order in Lamentations chapter 1 (`1:17` and `2:16` notes accurate).
- Verified Swete `LXX-B` CSV prints `Ἄιν.` on `2:16`, `Φή.` on `2:17`, and the secondary prose superscription before `Ἄλεφ.` on `1:1`.

---

## 2. Itemized Surgical Edits — `LAM 1` (`19` edits)

| Ref | Tier | Key Change | Rationale |
|---|:---:|---|---|
| `1:1` | `ODV` | `city now sits` → `city sits`; `queen` → `princess` | Removes doubled `now`; aligns `שָׂרָתִי` with `princess` rather than `מַלְכָּה`. |
| `1:2` | `OLV`, `ODV` | `OLV`: `there is no one to comfort her` → `she has no comforter`; `ODV`: `uncontrollably` → `relentlessly` | Breaks ESV/NIV phrasing; initiates unified `comforter` refrain (`1:2, 9, 16, 17, 21`). |
| `1:3` | `ODV` | `lives scattered among the nations` → `lives among the nations` | Removes added word not in `יָשְׁבָה בַגּוֹיִם`. |
| `1:5` | `OAV`, `ODV` | `OAV`: `afflicted-with-grief her` → `afflicted her with-grief`; `ODV`: `countless` → `many` | Fixes awkward `OAV` word order; brings `ODV` closer to `רֹב`. |
| `1:6` | `OLV` | `all of her splendor.` → `all her splendor.` | Tightens *qînāh* cadence. |
| `1:7` | `OLV` | Recrafted all 4 bicola (`cherished treasures`, `enemy’s grip`, `no helper came to her aid`, `laughed at her ruin`) | Eliminates close ESV overlap while preserving solemn 8-line rhythm. |
| `1:8` | `OLV` | `object of derision`, `hold her in contempt`, `looked upon her nakedness`, `turns back in shame` | Breaks ESV cadence overlap (`turns her face away`); honors `נִידָה` and `וַתָּשָׁב אָחוֹר`. |
| `1:9` | `OLV` | `defilement`, `did not remember what her end would be`, `she has no comforter`, `enemy exalts himself!` | Restores `טֻמְאָה`/`זָכַר`, unifies refrain, breaks ESV `triumphed`. |
| `1:10` | `OLV` | `cherished treasures`; `your sacred assembly` → `your assembly` | Links `מַחְמָד` triad (`1:7, 10, 11`); trims unattested `sacred`. |
| `1:11` | `OLV` | `treasures` → `cherished goods` | Completes `1:7, 10, 11` lexical chain (`מַחֲמַדֵּיהֶם`). |
| `1:12` | `OLV` | Recrafted (`all who walk this road`, `any pain like my pain`, `dealt to me so harshly`, `burning anger`) | Breaks iconic KJV/ESV overlap; aligns `מַכְאוֹב` (`pain`) with `1:18`. |
| `1:14` | `OLV` | `broken my strength` → `made my strength falter` | More faithful to `הִכְשִׁיל` (`stumble/falter`). |
| `1:15` | `OLV` | `tossed aside` → `spurned`; `set assembly` → `appointed assembly` | Elevates elegiac register for `סִלָּה`; links `מוֹעֵד` to `1:4`. |
| `1:16` | `OLV` | `anyone to revive my soul.` → `anyone to restore my life.` | Aligns `שׁוּב` + `נֶפֶשׁ` triad (`1:11, 16, 19`); preserves `prevailed`. |
| `1:17` | `OLV`, `ODV` | `OLV`: trims `in appeal`, `yet she has no comforter.`; `ODV`: `in their sight.` → `among them.` | Tighter Hebrew fidelity (`בֵּינֵיהֶם`) and unified `OLV` refrain. |
| `1:18` | `OLV` | `my sorrow:` → `my pain:` | Matches `מַכְאוֹב` (`1:12`) and avoids ESV `suffering`. |
| `1:19` | `OLV`, `ODV` | `OLV`: `betrayed me` → `deceived me`; `ODV`: `deceived and abandoned me` → `only deceived me` | Distinguishes `רָמָה` from `בָּגַד` (`1:2`); preserves `restore their lives`. |
| `1:21` | `OLV` | `yet I have no comforter.`; `that it was your doing.` | Completes unified refrain; sharpens emphatic `אַתָּה`. |
| `1:22` | `OLV` | `just as you dealt severely with me`; `my heart grows faint.` | Mirrors Hebrew `עוֹלֵל ... עוֹלַלְתָּ` echo; crisper *qînāh* dying fall. |

---

## 3. Itemized Surgical Edits — `LAM 2` (`15` edits)

| Ref | Tier | Key Change | Rationale |
|---|:---:|---|---|
| `2:1` | `OLV` | `wrapped in dark cloud / Daughter Zion in his anger!`, `forgetting even his footstool` | Smooths bumped opening line break; eliminates ESV overlap while keeping `anger` inclusio. |
| `2:2` | `OLV` | `habitations` → `dwellings` | Warmer poetic diction for `נְאוֹת`. |
| `2:3` | `OLV` | `all the horn of Israel` → `every horn of Israel` | Clearer English and closer to `כֹּל קֶרֶן`. |
| `2:4` | `ODV` | `like liquid fire.` → `like fire.` | Removes slight anachronism; starker closing line. |
| `2:5` | `ODV` | `has acted like an enemy` → `has become like an enemy` | Preserves full theological force of `הָיָה כְּאוֹיֵב`. |
| `2:8` | `OLV` | `resolved to destroy`, `stretched tight the measuring cord`, `from devouring`, `waste away` | Eliminates heavy ESV overlap; restores `בָּלַע` devouring motif (`2:2, 5, 8, 16`). |
| `2:12` | `ODV` | `breathe out their last breath` → `breathe their last` | Removes tautology (`breathe ... breath`). |
| `2:13` | `OLV` | `who can possibly heal you?` → `who can heal you?` | Sharper, starker *qînāh* closing fall. |
| `2:14` | `OLV` | `false and deceptive` → `empty and deceptive` | Mirrors repeated `שָׁוְא` in line 6; preserves `OAV` `turn-back your captivity`. |
| `2:16` | `OLV` | `we have lived to find it and see it!` → `we have found it; we have seen it!` | Restores staccato asyndeton `מָצָאנוּ רָאִינוּ`; preserves `grind their teeth`. |
| `2:17` | `OLV` | `accomplished what he purposed`, `fulfilled his word / commanded`, `exult over you`, `raised high` | Eliminates ESV overlap while keeping elevated cadence and `horn` image. |
| `2:19` | `OLV` | Recrafted all 4 bicola (`Rise up and wail`, `before the face of the Lord`, `Lift up your palms`, `at every street corner`) | Eliminates near-verbatim ESV overlap; restores concrete Hebrew `כַּפַּיִךְ` and `פְּנֵי`. |
| `2:20` | `OLV` | `tenderly nursed?` → `tenderly cradled?` | Captures `טִפֻּחִים` (carried on the palms); pairs directly with `2:22`. |
| `2:21` | `OLV` | `without pity.` → `without sparing.` | Unifies `לֹא חָמַל` leitmotif across `2:2, 17, 21`. |
| `2:22` | `OLV` | `tenderly nursed and reared` → `tenderly cradled and reared` | Completes `טִפֻּחִים`/`טִפַּחְתִּי` inclusio with `2:20`. |

---

## 4. Handoff for Pass 3
Both `json/ot/LAM/ch_01.json` and `ch_02.json` pass every automated, structural, clean-room, and literary gate with zero errors and zero warnings (`auditor_model: ""`). Ready for Pass 3 final blind audit and sign-off.
