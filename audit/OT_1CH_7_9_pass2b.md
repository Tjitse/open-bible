# Pass 2B Audit Report — 1 Chronicles (`1CH`) Chapters 7–9

> **Scope:** `1CH` ch. 7–9 (`124` prose verses, `1,218` WLC tokens)  
> **Governance:** `CHARTER.md` v2.0 & `brief_1CH.md` (clean-room MT/WLC + Swete LXX-B only; zero Qumran/DSS citations)  
> **Status:** **PASS — READY FOR PASS 3** (`auditor_model` intentionally left `""` across all three JSON files)

---

## 1. Automated Gate & Lock Summary

| Chapter | Verses | Tokens | `audit_ot_chapter` | `H3068` (`YHWH`/`Yahweh`) | `H430` | `H136` | K/Q (vv/pairs) | Short vv (`<=4` tok) & Ratio Range | `is_poetry` / `\n` | `auditor_model` |
|---:|---:|---:|---|---:|---:|---:|---:|---|---|---|
| **7** | `40` | `426` | `([], [])` | `0` | `0` | `0` | `4 / 5` (`1, 10, 31, 34 [×2]`) | `1` (`7:27`, `[1.50, 1.75]`) | `0` / `0` | `""` |
| **8** | `40` | `301` | `([], [])` | `0` | `0` | `0` | `1 / 1` (`25`) | `14` (`[1.25, 2.33]`) | `0` / `0` | `""` |
| **9** | `44` | `491` | `([], [])` | `3` (`19, 20, 23`) | `4` (`11, 13, 26, 27`) | `0` | `3 / 3` (`4 [word-split], 33, 35`) | `1` (`9:37`, `[1.25, 2.00]`) | `0` / `0` | `""` |
| **Total** | **`124`** | **`1,218`** | **`([], [])` × 3** | **`3`** (`0 / 0 / 3`) | **`4`** (`0 / 0 / 4`) | **`0`** | **`8 / 9`** | **`16`** (`[1.25, 2.33]` — inside `[0.85, 4.20]`) | **`0` / `0`** | **`""`** |

### Preserved Pass 2A Locks & Hygiene Checks
- **Tetragrammaton & Divine Titles:** Exact `H3068` parity (`9:19, 20, 23`: `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`); zero all-caps `LORD`; `H430 = 4` (`9:11, 13, 26, 27`); `H136 = 0`.
- **Ketiv/Qere (`8` vv / `9` pairs):** All `9` pairs follow Masoretic *Qere* in main tiers with both `Ketiv` and `Qere` documented in `exegetical_note` (`7:1, 10, 31, 34 [double], 8:25, 9:4 [word-split], 9:33, 9:35`).
- **Key Exegetical Locks:**
  - `7:40`: plural `chiefs of the princes` preserved verbatim in `OLV`.
  - `8:7`: `הֶגְלָם` rendered as finite verb (`carried them into exile` in `OLV`, `exiled them` in `OAV`, `relocated them` in `ODV`).
  - `9:1`: `unfaithfulness` locked across all three tiers (`מַעַל`, `H4604`).
  - `7:28` (`Ayyah` / Swete `Γαιὰν`) and `8:38` (`Bocheru` / Swete `πρωτότοκος αὐτοῦ`) preserved faithfully.
  - `9:31`: EV cross-references (`Lev 2:5; 6:14 [EV 6:21]`; `Lev 6:13–15 [EV 6:20–22]`) intact.
- **Typography, Register & Clean-Room Hygiene:**
  - Zero `behold` in `OLV`/`ODV` (retained strictly in `OAV` `9:1`).
  - Zero `shall`, zero contractions, zero single `[...]` in `OLV`/`ODV`.
  - Zero straight ASCII quotes, zero stray `*`/`_`, zero doubled words, and balanced curly quotes across all `124` verses and notes.
  - Zero Qumran/DSS citations, zero internal filenames, zero raw XML/OSHB tags, zero `"locked"` meta-language, and zero `"primary tiers"` phrasing.

---

## 2. Itemized Pass 2B Surgical Edits Applied

### `translations/ot/1CH/ch_07.json` (`14` edits)
- **Literary cadence & ESV-echo removal (`OLV`):**
  - `7:3`: `five, all of them chiefs.` → `five chiefs in all.` (harmonizes with `7:1` `four in all` and `7:6` `three in all`).
  - `7:4`: `by their generations, according to their ancestral houses, were troops of the army for war, 36,000,` → `by their generations and ancestral houses, were units of the army ready for war—36,000 strong—`.
  - `7:5`: `belonging to all the clans of Issachar were mighty warriors, 87,000, enrolled by genealogy in all.` → `across all the clans of Issachar were mighty warriors—87,000 in all, enrolled by genealogy.`
  - `7:12`: `and Hushim was the son of Aher.` → `and Hushim belonged to the sons of Aher.` (faithful to plural `בְּנֵי אַחֵר`).
  - `7:15`: smoothed `And Machir… The name of his sister was Maacah. And the name of the second was Zelophehad…` → `Machir… His sister’s name was Maacah. The second was named Zelophehad…`.
  - `7:22`: `And Ephraim their father mourned many days, and his brothers came to comfort him.` → `Ephraim their father mourned many days, and his kinsmen came to comfort him.` (breaks `OAV == OLV`, unifies `kinsmen` across `ch 7–9`).
  - `7:28`: tightened east/west cadence (`Their holdings and settlements were Bethel and its towns, Naaran to the east, Gezer and its towns to the west, and Shechem and its towns as far as Ayyah and its towns.`).
  - `7:40`: polished closing cadence (`All these were descendants of Asher—heads of ancestral houses, chosen men, mighty warriors, chiefs of the princes. Enrolled by genealogy for military service in war, they numbered 26,000 men.`).
- **Register separation (`ODV`):**
  - `7:19`, `7:34`, `7:35`: shifted `The sons of X were…` to possessive `X’s sons were…` (`Shemida’s`, `Shemer’s`, `His brother Helem’s`), eliminating unnecessary `OLV == ODV` collisions. *(Only the bare list continuation `7:37` remains `OLV == ODV`, and bare pedigree `7:26` remains `OAV == OLV`.)*
- **Public note hygiene (`exegetical_note`):**
  - Removed `"overview:"` (`7:1`), `"lemma tag"` (`7:28`), and all `"primary tiers follow…"` phrasing (`7:1, 10, 28, 31, 34`) in favor of reader-facing wording (`this translation follows…`).

### `translations/ot/1CH/ch_08.json` (`11` edits + `8:9` ratio fix)
- **Literary cadence & ESV-echo removal (`OLV`):**
  - `8:6`: `These are the sons of Ehud (they were heads of ancestral houses of the inhabitants of Geba, and they were carried into exile to Manahath):` → `These were the sons of Ehud—heads of ancestral houses among those who dwelt in Geba, who were carried into exile to Manahath:` (unifies past narrative tense, breaks ESV echo).
  - `8:8`: `after he had sent away Hushim and Baara his wives.` → `after sending away his wives Hushim and Baara.`
  - `8:9`: `And he fathered by Hodesh his wife these sons: Jobab, Zibia, Mesha, Malcam,` → `And by his wife Hodesh he fathered Jobab, Zibia, Mesha, Malcam,` *(adjusted to retain `And` after `audit_ot_chapter` flagged `10/12 = 0.83`; now `11/12 = 0.92`, zero warnings).*
  - `8:11`: `He also fathered by Hushim: Abitub and Elpaal.` → `By Hushim he also fathered Abitub and Elpaal.`
  - `8:13`: `who were heads of ancestral houses of the inhabitants of Aijalon, who put to flight the inhabitants of Gath;` → `heads of ancestral houses among the people of Aijalon, who put the inhabitants of Gath to flight;`.
  - `8:28`: `These were the heads of ancestral houses, according to their generations, chief men. These dwelt in Jerusalem.` → `These were heads of ancestral houses by their generations, leading men; they dwelt in Jerusalem.` (mirrored at `9:34`).
- **Roster rhythm (`ODV`):**
  - `8:25`: `Iphdeiah, and Penuel—all these were the sons of Shashak.` → `Iphdeiah, and Penuel—these were the sons of Shashak.` (matches `8:16, 18, 21, 27`).
- **Public note hygiene (`exegetical_note`):**
  - Removed `"overview:"` (`8:1`), `"primary tiers follow…"` (`8:7, 10, 12, 25`), and internal `"Overrides…"` phrasing (`8:6, 10`). Corrected `"Benjamite"` → `"Benjaminite"` in `8:12`.

### `translations/ot/1CH/ch_09.json` (`21` edits)
- **Literary cadence & ESV-echo removal (`OLV`):**
  - `9:1`: `and these are written in the Book of the Kings of Israel. And Judah was carried into exile…` → `and they are recorded in the Book of the Kings of Israel. Judah was carried into exile…` (preserves `unfaithfulness` lock).
  - `9:3`: `And in Jerusalem dwelt some of the people of Judah, some of the people of Benjamin, and some of the people of Ephraim and Manasseh:` → `In Jerusalem dwelt descendants of Judah, of Benjamin, and of Ephraim and Manasseh:`.
  - `9:13`: `1,760, very able men for the work of the service of the house of God.` → `—1,760 capable men, fit for the work of serving the house of God.`
  - `9:23`: `as guards.` → `on guard watch.` (echoes `לְמִשְׁמָרוֹת`, breaks ESV echo).
  - `9:25`: `who lived in their villages were obliged to come in every seven days, in turn, to serve with these;` → `in their villages came in every seven days, in rotation, to serve alongside them;`.
  - `9:26`: `were held in trust and were in charge of the chambers and the treasuries of the house of God.` → `held an office of trust over the chambers and treasuries of the house of God.` (harmonizes with `9:22`).
  - `9:28`: `had charge of the utensils of service, for they were required to count them when they were brought in and when they were taken out.` → `were assigned the vessels of service, counting them both when they were brought in and when they were taken out.`
  - `9:29`: `Others of them were appointed` → `Others were appointed` (tighter parallel with `9:30`).
  - `9:30`: `Others, of the sons of the priests, prepared the mixing of the spices.` → `Others, from the sons of the priests, compounded the ointment of spices.`
  - `9:32`: `Also some of their kinsmen of the Kohathites were in charge of the bread of the arrangement, to prepare it every Sabbath.` → `Some of their Kohathite kinsmen were in charge of the bread of the arrangement, preparing it every Sabbath.`
  - `9:33`: `Now these are the singers, the heads of ancestral houses of the Levites, dwelling in the chambers of the temple free from other service, for they were on duty day and night.` → `Now these were the singers, heads of Levitical ancestral houses, who remained in the chambers exempt from other duties, for their work claimed them day and night.` (removes unsourced `of the temple`, unifies past tense, breaks ESV echo).
  - `9:34`: aligned verbatim with `8:28` (`These were heads of Levitical ancestral houses by their generations, leading men; they dwelt in Jerusalem.`).
  - `9:42`: dropped opening `And` to match parallel `8:36` (`Ahaz fathered Jarah…`).
  - *Zero `OLV == ODV` or `OAV == OLV` collisions remain in ch. 9.*
- **Public note hygiene (`exegetical_note`):**
  - Removed `"overview:"` (`9:1`), all `"primary tiers follow…"` phrasing (`9:1, 4, 33, 35`), and all internal `"Overrides…"` / `"while overriding…"` workflow phrasing (`9:9, 17, 19, 20, 23, 26, 27, 28, 29, 31, 32, 33`), rewriting cleanly as reader-facing Hebrew lexical notes.

---

## 3. Verification Sign-Off
- `export_bible.audit_ot_chapter("1CH", 7)` → `([], [])`
- `export_bible.audit_ot_chapter("1CH", 8)` → `([], [])`
- `export_bible.audit_ot_chapter("1CH", 9)` → `([], [])`
- `auditor_model` left `""` in `ch_07.json`, `ch_08.json`, and `ch_09.json` for Pass 3 final certification.
- Only `translations/ot/1CH/ch_07..09.json` and this report were modified.
