# OT Batch P08 (`EXO 21–30`) — ODV Polish Audit Report

**Scope:** `json/ot/EXO/ch_21.json` through `ch_30.json` (10 chapters, 343 verses, 0 poetry verses).  
**Field Modified:** `dynamic` (`ODV`) only (171 of 343 verses edited).  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Source Hebrew:** `data\ot\EXO\ch_21.json`–`ch_30.json`  
**Editorial Focus:** Book of the Covenant legal code (`EXO 21–23`), covenant ratification (`EXO 24`), and Tabernacle/priesthood blueprints (`EXO 25–30`, including `25:17–22` `atonement cover`). Dignified, uncontracted modern English throughout; crisp legal and technical clarity; all Charter/glossary locks preserved.

---

## Section 1: Before/After Non-`dynamic` SHA-256

Computed over all 10 chapters (`ch_21.json`–`ch_30.json`) with `dynamic` stripped from every verse object and canonical key sorting (`json.dumps(..., ensure_ascii=False, sort_keys=True)`):

- **Before SHA-256:** `4325cdb72fd222bfa74749fa5a4c610b445ac31dcd640eebe57db74c79f03541`
- **After SHA-256:** `4325cdb72fd222bfa74749fa5a4c610b445ac31dcd640eebe57db74c79f03541`
- **Integrity Match:** **PASS** (`100% identical` — zero modifications to `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, or chapter metadata)

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta (ODV) | ODV vs. OLV | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 21 | 37 | 900 | 917 | 772 | −145 | −128 | 3→0 | 2→0 | 6→0 | 1.00–3.00 | `errs=[], warns=[]` |
| 22 | 30 | 729 | 751 | 623 | −128 | −106 | 3→0 | 4→0 | 1→0 | 1.00–2.88 | `errs=[], warns=[]` |
| 23 | 33 | 836 | 830 | 754 | −76 | −82 | 1→0 | 1→0 | 3→0 | 1.30–3.00 | `errs=[], warns=[]` |
| 24 | 18 | 458 | 439 | 400 | −39 | −58 | 3→0 | 3→0 | 2→0 | 1.07–2.23 | `errs=[], warns=[]` |
| 25 | 40 | 845 | 786 | 692 | −94 | −153 | 6→0 | 7→0 | 3→0 | 1.06–2.80 | `errs=[], warns=[]` |
| 26 | 37 | 903 | 835 | 761 | −74 | −142 | 5→0 | 1→0 | 3→0 | 1.00–2.33 | `errs=[], warns=[]` |
| 27 | 21 | 545 | 506 | 440 | −66 | −105 | 1→0 | 2→0 | 2→0 | 1.09–2.36 | `errs=[], warns=[]` |
| 28 | 43 | 1,114 | 1,053 | 924 | −129 | −190 | 4→0 | 0→0 | 7→0 | 1.07–2.60 | `errs=[], warns=[]` |
| 29 | 46 | 1,277 | 1,142 | 1,039 | −103 | −238 | 4→0 | 2→0 | 7→0 | 1.00–2.83 | `errs=[], warns=[]` |
| 30 | 38 | 886 | 844 | 753 | −91 | −133 | 4→0 | 6→0 | 2→0 | 0.90–2.50 | `errs=[], warns=[]` |
| **Total** | **343** | **8,493** | **8,103** | **7,158** | **−945 (−11.7%)** | **−1,335 (−15.7%)** | **34→0** | **28→0** | **36→0** | **0.90–3.00** | **10/10 PASS** |

*(Note: `EXO 21` and `EXO 22`, which previously ran `+17` and `+22` words longer than `OLV`, are now `−128` and `−106` words tighter than `OLV`. Every single chapter is now crisper than `OLV` while staying well above the `0.85` ratio floor.)*

---

## Section 3: Notable Before / After Samples

- **`EXO 21:19`** (removed `;`, `39w` sentence, filler `completely`):
  - **Before:** if the injured man gets up and walks around outside with his staff, the attacker will not be held liable for his life; however, he must compensate him for his lost time and see that he is completely healed.
  - **After:** then if he gets up and walks outside with his staff, the attacker is cleared of liability. Still, he must pay for his lost time and see him healed.
- **`EXO 21:36`** (removed `—` pair and `43w` sentence):
  - **Before:** However, if it was known that the ox had a habit of goring in the past and its owner failed to keep it penned up, the owner must surely pay full restitution—an ox for the ox—and the dead animal will belong to him.
  - **After:** Yet if the ox was known to gore and its owner failed to pen it up, he must pay full restitution: ox for ox. The dead animal becomes his.
- **`EXO 22:8`** (removed `—` pair, tightened legal phrasing):
  - **Before:** In every dispute over misappropriated property—whether an ox, a donkey, a sheep, a garment, or any lost item that someone claims, “That is mine!”—both parties must bring their case before God. The one whom God declares guilty must pay double to his neighbor.
  - **After:** In every dispute over an ox, donkey, sheep, garment, or any lost item someone claims, “That is mine,” both parties must appear before God. Whoever God declares guilty must pay double.
- **`EXO 23:16`** (removed `39w` sentence, split cleanly):
  - **Before:** Also celebrate the Festival of Harvest with the firstfruits of the crops you plant in your fields, and celebrate the Festival of Ingathering at the end of the agricultural year, when you gather in your harvest from the fields.
  - **After:** Celebrate the Festival of Harvest with the firstfruits of your fields. Also celebrate the Festival of Ingathering at the year’s end, when you gather your harvest.
- **`EXO 24:8`** (split `32w` sentence, retained `This is` per `exegetical_note`):
  - **Before:** Then Moses took the blood, splashed it over the people, and declared, “This is the blood of the covenant that Yahweh has made with you on the basis of all these terms.”
  - **After:** Then Moses took the blood and splashed it over the people. He declared, “This is the blood of the covenant Yahweh has made with you on all these terms.”
- **`EXO 25:22`** (removed `—` pair and `35w` sentence; retained `atonement cover` and `covenant tablets`):
  - **Before:** There I will meet with you, and from above the atonement cover—between the two cherubim on the ark of the covenant tablets—I will speak with you concerning everything I will command you for the Israelites.
  - **After:** There I will meet with you. Above the atonement cover, between the two cherubim on the ark of the covenant tablets, I will give you all my commands for the Israelites.
- **`EXO 25:35`** (removed `—` and `38w` sentence):
  - **Before:** There is to be a bud of one piece with the lampstand beneath the first pair of branches, a bud beneath the second pair, and a bud beneath the third pair—supporting all six branches extending from the lampstand.
  - **After:** Place one bud of the same piece beneath each pair of branches: one under the first pair, one under the second, and one under the third. That supports all six branches extending from the lampstand.
- **`EXO 26:5`** (tightened `36w` blueprint instruction):
  - **Before:** Make fifty loops on the edge of the panel in the first set and fifty loops on the edge of the panel in the second set, so that the loops line up directly opposite one another.
  - **After:** Make fifty loops on the first panel’s edge and fifty on the second, aligned directly opposite each other.
- **`EXO 27:21`** (split `33w` sentence; retained `inner curtain`, `covenant tablets`, `Yahweh`):
  - **Before:** In the tent of meeting, just outside the inner curtain that shields the covenant tablets, Aaron and his sons are to tend the lamp from evening until morning in the presence of Yahweh. This is to be a lasting statute for the Israelites throughout all their generations.
  - **After:** In the tent of meeting, outside the inner curtain shielding the covenant tablets, Aaron and his sons must tend the lamp from evening to morning before Yahweh. This is a lasting statute throughout all their generations.
- **`EXO 28:34`** (removed redundant repetition while keeping noun-phrase continuation after `28:33` colon):
  - **Before:** a gold bell and a pomegranate, alternating with a gold bell and a pomegranate, all around the lower hem of the robe.
  - **After:** a gold bell and a pomegranate, alternating all around the lower hem.
- **`EXO 28:43`** (trimmed `32w` sentence to `30w` while preserving `in the Holy Place`):
  - **Before:** Aaron and his sons must wear them whenever they enter the tent of meeting or approach the altar to minister in the Holy Place, so that they will not incur guilt and die. This is to be a lasting statute for Aaron and his descendants after him.
  - **After:** Aaron and his sons must wear them when entering the tent of meeting or approaching the altar to serve in the Holy Place, so they do not incur guilt and die. This is a lasting statute for Aaron and his descendants.
- **`EXO 29:28`** (removed `—` and `37w` sentence; retained `fellowship sacrifices`):
  - **Before:** These portions will belong to Aaron and his sons as a lasting due from the Israelites, because they are a sacred offering—a sacred offering given by the Israelites from their fellowship sacrifices as their contribution to Yahweh.
  - **After:** These portions belong to Aaron and his sons as a lasting due from the Israelites. They are a sacred offering from Israel’s fellowship sacrifices, their contribution to Yahweh.
- **`EXO 30:12`** (removed `37w` sentence; kept `Yahweh` and uncontracted register):
  - **Before:** “Whenever you take a census of the Israelites to register them, each man must pay Yahweh a ransom for his life at the time he is counted, so that no plague will strike them during the census.
  - **After:** “Whenever you count the Israelites in a census, each man must pay Yahweh a ransom for his life when registered. Then no plague will strike them.
- **`EXO 30:33`** (tightened closing penalty clause; preserved nested `‘`…`’”` quote order):
  - **Before:** Anyone who blends perfume like it or applies any of it to an unauthorized person must be cut off from his people.’”
  - **After:** Anyone who blends such perfume or applies it to an unauthorized person must be cut off from his people.’”

---

## Section 4: Verifier & Gate Results

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("EXO", ch, src, tr)` (ch. 21–30) | **PASS** — `errs=[], warns=[]` on all 10 chapters |
| Non-`dynamic` SHA-256 identical (before vs. after) | **PASS** — `4325cdb72fd222bfa74749fa5a4c610b445ac31dcd640eebe57db74c79f03541` |
| Ratio band `[0.85, 4.20]` across all 343 verses | **PASS** — range `0.90–3.00` |
| Semicolons (`;`) in `ODV` | **PASS** — `0` (down from `34`) |
| Em-dashes (`—`) in `ODV` | **PASS** — `0` (down from `28`) |
| Sentences `>= 32` words in `ODV` | **PASS** — `0` (down from `36`) |
| Filler words (`completely`, `actually`, `really`, `very`, `entirely`, etc.) | **PASS** — `0` |
| Contractions in legal code / divine speeches / ritual blueprints | **PASS** — `0` |
| OT curly quote balance & strict nesting (`“ ”` outer, `‘ ’` nested) | **PASS** — 0 stack errors across all 10 chapters (verified `EXO 30:33` ends `’”`: `0x2019 0x201d`) |
| Straight ASCII quotes (`'` / `"`) | **PASS** — `0` |
| Single square brackets (`[...]`) | **PASS** — `0` |
| Markdown italics (`*` / `_`) | **PASS** — `0` |
| Unicode NFC clean | **PASS** — `0` non-NFC strings |
| Poetry `\n` parity | **PASS** — `0` poetry verses in batch (`0` mismatches) |
| Divine Name lock (`H3068`/`H3069` → `Yahweh`) | **PASS** — `0` missing |
| Forbidden all-caps `LORD` | **PASS** — `0` |
| UTF-8, `indent=2`, LF line endings, trailing newline | **PASS** — verified on all 10 files |
| Note-vs.-ODV quoted phrase parity check | **PASS** — `0` mismatches |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| `EXO 21:6` | before God | אֶל־הָאֱלֹהִים | before the judges | Traditional judicial reading (cf. Targums, KJV); Charter locks `God` (`H430`) to reflect a local sanctuary/oath setting. |
| `EXO 21:22` | gives birth prematurely with no serious injury | וְיָצְאוּ יְלָדֶיהָ ... אָסוֹן | miscarries with no further harm | Famous legal crux: whether `וְיָצְאוּ יְלָדֶיהָ` denotes premature live birth (keeping `אָסוֹן` referring to either child or mother) or miscarriage (referring `אָסוֹן` to the mother). |
| `EXO 22:27` | revile God or curse a leader | אֱלֹהִים לֹא תְקַלֵּל וְנָשִׂיא בְעַמְּךָ | revile the judges or curse a ruler | Consistent with `21:6` and `22:7–8`, `H430` is kept as `God`; LXX renders `θεούς` (`gods`). |
| `EXO 24:10` | pavement of lapis lazuli | לִבְנַת הַסַּפִּיר | pavement of sapphire | Ancient `סַפִּיר` almost certainly refers to deep blue lapis lazuli flecked with pyrite rather than modern transparent sapphire. |
| `EXO 25:5` | fine leather | וְעֹרֹת תְּחָשִׁים | sea-cow / dugong hides; blue-dyed skins | Celebrated crux on `תַּחַשׁ` (`H8476`); Charter locks `fine leather` (matching Egyptian `tḥs` and Ezek 16:10), while LXX reads `ὑακίνθινα` (hyacinth-blue skins). |
| `EXO 25:17` | atonement cover | כַּפֹּרֶת | mercy seat | Traditional Tyndale/KJV `mercy seat` echoes Luther’s *Gnadenstuhl* and LXX `ἱλαστήριον` (Rom 3:25; Heb 9:5); Charter locks `atonement cover` (`H3727`, from `כָּפַר`). |
| `EXO 28:15` | breastpiece for making decisions | חֹשֶׁן מִשְׁפָּט | breastpiece of judgment | `מִשְׁפָּט` points to judicial/oracular rulings via the Urim and Thummim (v. 30); Charter locks `breastpiece for making decisions` in `ODV`. |
| `EXO 29:28` | fellowship sacrifices | זִבְחֵי שַׁלְמֵיהֶם | peace offerings / sacrifices of well-being | `OLV` keeps traditional `peace offerings`; `ODV` follows the glossary lock `fellowship sacrifices` (`H8002`, echoing LXX `σωτηρίων`). |

---

## Note-vs.-ODV Flags

None. (All `exegetical_note` citations of `ODV` wording across `EXO 21–30` — including `22:22` `them/their`, `24:8` `This is`, `25:5`/`26:14` `fine leather`, `26:15` `upright frames`, `26:19` `bases`, `26:26` `crossbars`, `26:31` `inner curtain`, `26:34`/`30:6` `atonement cover`, `28:6` `finely twisted linen`, `28:15` `breastpiece for making decisions`, `29:14` `purification offering`, `29:18`/`30:20` `food offering`, `29:28` `fellowship sacrifices`, and `29:39` `at twilight` — remain 100% aligned with the polished `dynamic` text.)
